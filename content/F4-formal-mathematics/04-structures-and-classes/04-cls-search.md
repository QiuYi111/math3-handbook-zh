---
title: 实例搜索
---

方括号里的参数缺失时，Lean 会去寻找它。本节说明搜索如何进行，以及可能出什么问题。命令 `#synth` 运行搜索，并打印找到的值。

```lean
#synth Add ℕ
#synth Add ℝ
#synth Field ℚ
#synth Module ℝ (Fin 3 → ℝ)
#synth Ring (Matrix (Fin 2) (Fin 2) ℝ)
```

```text
instAddNat
Real.instAdd
Rat.instField
Pi.Function.module (Fin 3) ℝ ℝ
Matrix.instRing
```

前三个是表中的实例，每个只针对一种类型。第四个不是：没有为`Fin 3 → ℝ`声明实例。Lean 用一个带参数的实例`Pi.Function.module`构造出它，这个实例由值的模块构造出函数模块。项`inferInstance`在项内执行同样的搜索，例如在`(inferInstance : Add ℕ)`中。

## 搜索

实例本身也可以有实例参数。当`Pi.Function.module`得到 `Semiring R`、`AddCommMonoid M` 和 `Module R M` 时，它对每个`R`、`I` 和`M`都给出`Module R (I → M)`。所以实例就是一条规则：它的类型说明它能给出什么、需要什么，**实例搜索**就是把这些规则连起来。

::: definition def:cls-instance-search (实例搜索) {lean="none: a procedure of the elaborator, not a declaration"}
为了找到类型类$G$的实例，Lean 先按优先级，从最后声明的实例到最先声明的实例，尝试那些结果能和$G$统一的实例。对于带实例参数的实例，它依次搜索每个参数。如果某个参数找不到实例，Lean 就回溯，尝试$G$的下一个实例。Lean 维护一张表，记录已解决和已开始的目标，使每个目标只求解一次。
:::

选项`trace.Meta.synthInstance`显示搜索过程。对于`Add ℕ`，它很短：

```lean
set_option trace.Meta.synthInstance true in
#synth Add ℕ
```

```text
instAddNat
[Meta.synthInstance] ✅️ Add ℕ
  [Meta.synthInstance] ✅️ new goal Add ℕ
    [Meta.synthInstance.instances] #[@AddZero.toAdd, @Lean.Grind.AddCommMonoid.toAdd, @Lean.Grind.Semiring.toAdd, @AddSemigroup.toAdd, @AddCommMagma.toAdd, @Distrib.toAdd, instAddNat]
  [Meta.synthInstance.apply] ✅️ apply instAddNat to Add ℕ
    [Meta.synthInstance.tryResolve] ✅️ Add ℕ ≟ Add ℕ
    [Meta.synthInstance.answer] ✅️ Add ℕ
  [Meta.synthInstance] result instAddNat
```

七个实例可产生`Add ℕ`。其中六个是来自更大类别的投影，例如`AddSemigroup.toAdd`，每一个都会启动对更大类别的实例搜索。Lean 从列表末尾开始尝试，因此`instAddNat`最先出现，且无需额外条件。对于更难的目标，追踪过程可能延伸至数百行。

目标表是Lean 4对这一搜索过程所做的改进@selsam2020。没有它，多个路径都达到的目标会在每条路径上被重复求解，而像两个类相互提供的情形就会导致搜索陷入循环。

`examples/F4/instances`的程序在一组小型规则表上进行这种搜索。一个术语是带参数的头，而以`?`开头的头是规则中的变量。

::: algorithm alg:cls-instance-search (实例搜索)
1. 如果目标$G$在已解目标表中，则返回它
2. 对每条规则$r$依次进行：
3. | 将$r$的头部与$G$匹配；若无匹配，则进入下一规则
4. | 每当$r$需要一个目标时，将比赛中的变量代入，按此步骤搜索它
5. | 若每次搜索均成功，则将$G$填入表格，并返回$r$及其目标的推导过程
6. 报告$G$无实例
:::

测试用的规则是一张小而全的示例表，名称沿用 Mathlib 的风格：

```go file=examples/F4/instances/instances_test.go region=table
var table = []Rule{
    {"Real.instField", C("Field", real), nil},
    {"Rat.instField", C("Field", rat), nil},
    {"Int.instCommRing", C("CommRing", ints), nil},
    {"Field.toCommRing", C("CommRing", r), []*Term{C("Field", r)}},
    {"CommRing.toRing", C("Ring", r), []*Term{C("CommRing", r)}},
    {"Nat.instCommSemiring", C("CommSemiring", nat), nil},
    {"Ring.toSemiring", C("Semiring", r), []*Term{C("Ring", r)}},
    {"CommSemiring.toSemiring", C("Semiring", r), []*Term{C("CommSemiring", r)}},
    {"Ring.toAddCommGroup", C("AddCommGroup", r), []*Term{C("Ring", r)}},
    {"AddCommGroup.toAddCommMonoid", C("AddCommMonoid", m), []*Term{C("AddCommGroup", m)}},
    {"Semiring.toAddCommMonoid", C("AddCommMonoid", r), []*Term{C("Semiring", r)}},
    {"Semiring.toModule", C("Module", r, r), []*Term{C("Semiring", r)}},
    {"Pi.module", C("Module", r, Arrow(V("I"), m)),
        []*Term{C("Semiring", r), C("AddCommMonoid", m), C("Module", r, m)}},
}
```

搜索本身是一个遍历规则的循环，每当一个规则需要某个目标时，就进行一次递归调用：

```go file=examples/F4/instances/instances.go region=search
// Search finds a derivation of goal, or returns false when none exists.
func (s *Searcher) Search(goal *Term) (*Node, bool) {
    if s.solved == nil {
        s.solved = map[string]bool{}
    }
    return s.search(goal, 0)
}

func (s *Searcher) search(goal *Term, depth int) (*Node, bool) {
    if s.solved[goal.String()] {
        return &Node{Goal: goal, Again: true}, true
    }
    if depth > MaxDepth {
        return nil, false
    }
    for _, r := range s.Rules {
        sub := map[string]*Term{}
        if !match(r.Head, goal, sub) {
            continue
        }
        s.Tried++
        node := &Node{Goal: goal, Rule: r.Name}
        ok := true
        for _, need := range r.Needs {
            kid, found := s.search(subst(need, sub), depth+1)
            if !found {
                ok = false
                break
            }
            node.Kids = append(node.Kids, kid)
        }
        if ok {
            s.solved[goal.String()] = true
            return node, true
        }
    }
    return nil, false
}
```

为实现函数模块的目标，它打印出@fig:cls-instance-chain的树状结构：

```go file=examples/F4/instances/instances_test.go region=run
s := &Searcher{Rules: table}
node, ok := s.Search(C("Module", real, Arrow(fin3, real)))
if ok {
    node.Print(os.Stdout)
}
```

```text
Module ℝ (Fin 3 → ℝ)  by Pi.module
  Semiring ℝ  by Ring.toSemiring
    Ring ℝ  by CommRing.toRing
      CommRing ℝ  by Field.toCommRing
        Field ℝ  by Real.instField
  AddCommMonoid ℝ  by AddCommGroup.toAddCommMonoid
    AddCommGroup ℝ  by Ring.toAddCommGroup
      Ring ℝ  (found before)
  Module ℝ ℝ  by Semiring.toModule
    Semiring ℝ  (found before)
```

::: figure fig:cls-instance-chain {fig=f4-cls-instance-chain width=1.0}
玩具表中`Module ℝ (Fin 3 → ℝ)`的推导。每个方框是一个目标，框里写着解决它的规则。浅色方框里的两个目标此前已解决，已解目标表会直接给出它们。Lean 自身的搜索以同样的方式找到`Pi.Function.module (Fin 3) ℝ ℝ`，只是中间经过更多类型类。
:::

对于`AddCommMonoid ℕ`，第一条规则要求一个群，而自然数不是群。搜索沿着这条路径向下进行到`Field ℕ`，失败后返回：

```go file=examples/F4/instances/instances_test.go region=backtrack
s := &Searcher{Rules: table}
node, _ := s.Search(C("AddCommMonoid", nat))
node.Print(os.Stdout)
fmt.Println("rules tried:", s.Tried)
```

```text
AddCommMonoid ℕ  by Semiring.toAddCommMonoid
  Semiring ℕ  by CommSemiring.toSemiring
    CommSemiring ℕ  by Nat.instCommSemiring
rules tried: 10
```

三条步骤的导出有十条规则。途中，搜索尝试了`Ring ℕ`两次，一次在群之下，一次在半环之下。一个失败目标表可以保存第二次尝试；@exr:cls-search-fails增加了这一功能。

## 菱形

在@fig:cls-instance-chain中，目标`AddCommMonoid ℝ`有两条推导路径：一条是通过群，即搜索所经之路；另一条是通过半环。这两条路径构成一个菱形。Mathlib 中充满了这样的菱形，而@fig:cls-diamond展示了整数上的一个例子。

::: figure fig:cls-diamond {fig=f4-cls-diamond width=0.85}
一个菱形。从`ℤ`的环结构来看，有两种投影路径可到达`AddCommMonoid ℤ`：通过加法群，以及通过半环。由`rfl`可知两者相等，因此每个引理均可任选其一使用。
:::

两条路径必须给出相同的值，而且要求更强：在定义相等意义上相同。假设一个关于交换幺半群的引理用的是来自群的实例，而目标用的是来自半环的实例。要应用该引理，Lean 必须把两个实例统一。如果它们只是可证明相等，统一就会失败，报错会说类型不匹配，而显示的两个项看起来一样。在 Mathlib 中，两条路径通过 `rfl` 一致：

```lean
example : @AddCommGroup.toAddCommMonoid ℤ _ = @NonUnitalNonAssocSemiring.toAddCommMonoid ℤ _ := rfl
example : (AddCommGroup.toIntModule ℤ) = Semiring.toModule := by rfl
```

第二行是一个模块菱形。每个加法群都是`ℤ`上的模，其标量乘法为$n \cdot x = x + \dots + x$；每个环都是自身的模。对于环`ℤ`，两者都适用，两条路径的标量乘法由 `rfl` 一致。这不是巧合。类型类`AddMonoid`有一个字段`nsmul`，用于$n \cdot x$的标量乘法，因此`ℤ`的实例可以把`ℤ`的乘法放进去。这样，来自群的模和来自环的模使用同一个函数。这种设计叫遗忘继承[@affeldt2020]，@exr:cls-forgetful 问为什么需要它。

::: check chk:cls-search
1. `#synth Module ℝ (Fin 3 → ℝ)`在玩具表格中使用了哪些实例？按照搜索使用的顺序，给出这些规则。
2. 为什么对`AddCommMonoid ℕ`的搜索会尝试`Ring ℕ`两次？
3. 两个`Add T`的实例通过证明相等，但不通过`rfl`。哪里出了问题？
:::
