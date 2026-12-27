---
title: 内核检查的内容
---

Lean 是一个大型程序，它的策略程序更大。`simp`、`linarith`和`omega`是由许多人编写的长程序，这么大的程序会有错误。那么，为什么能相信一个策略找到的证明？答案是：Lean 也不相信策略。本节说明信任落在哪里：它落在内核和三个公理上。内核检查每个证明项。

## 从源头到项

证明的文字经历几个阶段，最终才成为定理。@fig:tac-pipeline展示了这些阶段。

::: figure fig:tac-pipeline {fig=f4-tac-pipeline width=1.0}
从源文本到定理的路径。解析器把文本变成语法，精化器把语法变成项：它填入隐式参数、查找实例并运行策略。内核检查项的类型，通过后定理才进入环境。只有内核是可信的。
:::

::: definition def:tac-elaboration (精化) {lean="none: a stage of the Lean system, not a declaration"}
**精化**是 Lean 的一个阶段，它把声明的语法变成类型理论中的项。它通过合一填入隐式参数，查找类型类实例，插入强制转换，展开记法，并运行策略。对定理来说，它的输出是不含元变量的证明项。
:::

精化器完成大部分工作，Lean 的大部分代码也是精化器。本章的所有策略都在它里面运行。策略有错误时，它的输出可能是一个错误的项，或者类型与命题不符的项。精化器不必发现这一点，因为它的输出会交给内核。

::: definition def:tac-proof-kernel (核函数) {lean="none: a part of the Lean system, not a declaration"}
Lean 的**内核**是一个程序，它在每个声明进入环境之前检查该声明。对定理来说，它按第二章类型理论的规则计算证明项的类型，并检查这个类型在定义相等的意义下就是该陈述。它知道项的各种形式、带递归子的归纳类型、商类型和环境中的声明的规则。它不知道策略、记法或类型类。
:::

内核是 Lean 的一小部分，用 C++ 编写，不常改动。它的规则就是@alg:typ-type-check的规则，另外加上了依赖类型、宇宙、归纳类型和定义展开。一个名为`lean4checker`的工具会从编译后的文件中把项目的声明再交给内核检查一遍，其他人也为同样的项编写了独立的检查器。策略构建的错误项通不过检查，Lean 会在该声明处报告错误。

::: remark rem:tac-de-bruijn (de Bruijn 准则)
如果证明助手接受的每个证明都能由一个独立于系统其余部分的小程序检查，它就满足**de Bruijn 准则**。Barendregt 和 Wiedijk 以 de Bruijn 的名字命名了这个准则，因为他在20世纪60年代末的 Automath 系统已经这样工作了[@barendregt2005; @debruijn1970]。Lean 满足这个准则，那个小程序就是内核。这样，用户只需信任内核和公理，而不必信任精化器、策略或自动化。新增策略不会危及已有的证明。
:::

## 一个不需要信任的小型引擎

第二章所述小型语言的策略引擎展示了这个准则如何起作用。程序`examples/F4/goals`保存一个目标列表，每个目标有它的假设、它的目标和编号的孔。它的策略像第3.1节那样用项的片段填孔，而@alg:typ-type-check的类型检查器就是它的内核。

::: algorithm alg:tac-goal-engine (策略引擎)
1. 从一个目标开始：空上下文，目标为命题$B$，孔为$0$；项就是孔$0$
2. 对每个策略，作用于第一个目标$\Gamma \vdash A$，其孔为$n$：
3. | `intro x`: 若$A$是$A_1 \to A_2$，用`fun (x : A₁) => ?m`填$n$，得到新孔$m$，并把目标换成$\Gamma, x : A_1 \vdash A_2$，其孔为$m$
4. | `apply f`: 若$f : A_1 \to \dots \to A_k \to A$在$\Gamma$中，用$f\,?m_1 \dots ?m_k$填$n$，并把目标换成$k$个目标$\Gamma \vdash A_i$
5. | `exact t`: 若$t$在$\Gamma$中有类型$A$，用$t$填$n$，并删除该目标
6. 没有目标剩下时，从孔$0$开始把各个片段填进对应的孔，返回这个项
7. 用类型检查器检验该项的类型，并将其类型与$B$比较
:::

改变目标形状的两个策略各只有几行。`Intro`把箭头左边移进上下文。`Apply`从`f`的类型上逐层去掉箭头，直到剩下的部分就是目标，并为每个参数生成一个目标。

```go file=examples/F4/goals/goals.go region=intro-apply
// Intro turns a goal A -> B into the goal B with x : A in the context.
// The hole gets fun (x : A) => ?new.
func (s *State) Intro(x string) error {
    g, err := s.first()
    if err != nil {
        return err
    }
    if g.Target.Kind != "->" {
        return fmt.Errorf("intro: the target %s is not an implication", g.Target)
    }
    hyps := append(append([]Hyp{}, g.Hyps...), Hyp{x, g.Target.Left})
    ng, h := s.newGoal(hyps, g.Target.Right)
    s.fill[g.Hole] = stlc.Fun(x, g.Target.Left, h)
    s.Goals = append([]Goal{ng}, s.Goals[1:]...)
    return nil
}

// Apply uses a hypothesis f : A1 -> ... -> An -> B on a goal B. The hole
// gets f ?1 ... ?n, and the goals A1, ..., An take the place of the goal.
func (s *State) Apply(f string) error {
    g, err := s.first()
    if err != nil {
        return err
    }
    t, ok := g.lookup(f)
    if !ok {
        return fmt.Errorf("apply: unknown hypothesis %s", f)
    }
    term := stlc.Var(f)
    var goals []Goal
    for !stlc.Equal(t, g.Target) {
        if t.Kind != "->" {
            return fmt.Errorf("apply: %s does not end in %s", f, g.Target)
        }
        ng, h := s.newGoal(g.Hyps, t.Left)
        goals = append(goals, ng)
        term = stlc.App(term, h)
        t = t.Right
    }
    s.fill[g.Hole] = term
    s.Goals = append(goals, s.Goals[1:]...)
    return nil
}
```

这是在引擎中运行@fig:tac-opening的证明。它先打印三次引入之后的状态，然后打印项，最后打印检查结果。

```go file=examples/F4/goals/goals_test.go region=run
target := stlc.Arrow(stlc.Arrow(p, q), stlc.Arrow(stlc.Arrow(q, r), stlc.Arrow(p, r)))
s := Start(target)
s.Intro("hpq")
s.Intro("hqr")
s.Intro("hp")
fmt.Println(s)
s.Apply("hqr")
s.Apply("hpq")
s.Exact(stlc.Var("hp"))
term, _ := s.Term()
fmt.Println(Show(term))
a, err := stlc.Check(stlc.Context{}, term)
fmt.Println(a, err, stlc.Equal(a, target))
```

```text
hpq : (p -> q)
hqr : (q -> r)
hp : p
⊢ r
fun hpq => fun hqr => fun hp => hqr (hpq hp)
((p -> q) -> ((q -> r) -> (p -> r))) <nil> true
```

状态看起来像信息视图，项就是 Lean 中的项。引擎还有一个策略`Trust`，它用假设关闭目标，什么也不检查。这是故意留下的错误。在目标`r`上使用假设`hq : q`时，它得到一个类型正确的项，但该类型的命题不是原来的陈述：

```go file=examples/F4/goals/goals_test.go region=trust
target := stlc.Arrow(p, stlc.Arrow(q, r))
s := Start(target)
s.Intro("hp")
s.Intro("hq")
s.Trust("hq") // closes the goal r with hq : q, a bug
term, _ := s.Term()
a, err := stlc.Check(stlc.Context{}, term)
accepted := err == nil && stlc.Equal(a, target)
```

该项是`fun hp => fun hq => hq`，类型为$p \to q \to q$。检查找出这个类型，把它与$p \to q \to r$比较，然后拒绝这个证明。检查的两部分都很重要。如果内核只问项的类型是否正确，就会接受这一项，因为错误造出了错误陈述的证明。

## 三个公理

内核按规则和环境检查项。环境中是被内核检查过的定义，以及被内核信任的公理。Mathlib 使用三个公理，Lean 在核心库中声明了它们：

```lean
#check @propext
#check @Quot.sound
#check @Classical.choice
```

```text
@propext : ∀ {a b : Prop}, (a ↔ b) → a = b
@Quot.sound : ∀ {α : Sort u_1} {r : α → α → Prop} {a b : α}, r a b → Quot.mk r a = Quot.mk r b
@Classical.choice : {α : Sort u_1} → Nonempty α → α
```

::: definition def:tac-standard-axioms (标准公理) {lean="none: three declarations of Lean core, checked by #check above"}
Lean 的**标准公理**是 Mathlib 使用的三个公理。`propext`说两个等价的命题相等。`Quot.sound`说被$r$关联的两个项在$r$给出的商中属于同一个类。`Classical.choice`接受一个类型非空的证明，并给出该类型的一个项。
:::

前两个在把类型看成集合时成立，它们让等式的行为与集合论中一致。函数外延性（@sec:tac-rewrite用到过）是从`Quot.sound`证明的定理。第三个是强形式的选择公理：它为每个非空类型选出一个元素，没有其他信息。它是 Lean 中所有经典逻辑的来源。

::: proposition prop:tac-em-from-choice (迪亚科内斯库) {lean="none: Lean core proves it as Classical.em; the proof is in F7"}
由`Classical.choice`、`propext`和函数外延性可推出排中律：对每个命题$p$，$p \vee \neg p$。
:::

证明用选择公理，从依赖于$p$的两个命题集合中各选一个元素，再比较这两个选取。F7 完整地给出这个证明，@exr:tac-diaconescu在 Lean 中跟着它。Lean 用这种方式证明`Classical.em`，所以排中律不是 Lean 的公理：它是三个公理的定理。

## 阅读 #print axioms

命令`#print axioms t`列出定理`t`在其证明用到的所有引理中用到的公理。F1 的@sec:what-lean-checks用这个命令找到了`sorry`。下面是在本章和 Mathlib 的一些定理上运行的结果：

```lean
theorem F4.and_swap2 (p q : Prop) (h : p ∧ q) : q ∧ p := ⟨h.2, h.1⟩
#print axioms F4.and_swap2
theorem F4.funext_use : (fun x : ℕ => 0 + x) = (fun x => x) := by
  funext x
  simp
#print axioms F4.funext_use
#print axioms Nat.add_comm
#print axioms Nat.Prime.two_le
#print axioms Classical.em
#print axioms irrational_sqrt_two
```

```text
'F4.and_swap2' does not depend on any axioms
'F4.funext_use' depends on axioms: [propext, Quot.sound]
'Nat.add_comm' does not depend on any axioms
'Nat.Prime.two_le' depends on axioms: [propext]
'Classical.em' depends on axioms: [propext, Classical.choice, Quot.sound]
'irrational_sqrt_two' depends on axioms: [propext, Classical.choice, Quot.sound]
```

@fig:tac-axioms把这些结果放在一张表里。`F4.funext_use`的证明通过`funext`用到了`Quot.sound`，并通过一个引理用到了`propext`，该引理由`simp`使用。不用任何公理的证明在严格意义上是构造性的：它是一次计算。Mathlib 的大部分内容三个公理都用，因为 Mathlib 自由地使用排中律，F1 也一样。这个列表说明哪些证明是构造性的，并显示`sorry`和证明引入的其他公理。它不说明这个陈述是不是你想表达的那个。

::: figure fig:tac-axioms {fig=f4-tac-axioms width=1.0}
八个定理所用的公理，与`#print axioms`报告的一致。实心点表示该定理用到了这个公理。有两个证明不用的公理，四个证明三个都用。最后一行是用`native_decide`的证明，它还用到一个代表编译代码的公理。
:::

## decide 和 native_decide

有些命题可以通过计算来判断，例如关于小数值或有限集合的命题。策略`decide`找到该命题的`Decidable`实例，内核将其求值为`true`。内核处理这项任务较慢，因为它用项进行计算，而且只适用于小输入。策略`native_decide`把相同的计算编译成机器码并运行。

```lean
theorem F4.prime_97 : Nat.Prime 97 := by decide
theorem F4.prime_big : Nat.Prime 1000003 := by native_decide
theorem F4.prime_norm : Nat.Prime 1000003 := by norm_num
#print axioms F4.prime_97
#print axioms F4.prime_big
#print axioms F4.prime_norm
```

```text
'F4.prime_97' depends on axioms: [propext, Classical.choice, Quot.sound]
'F4.prime_big' depends on axioms: [propext, Classical.choice, Quot.sound, F4.prime_big._native.native_decide.ax_1_1]
'F4.prime_norm' depends on axioms: [propext, Classical.choice, Quot.sound]
```

用`native_decide`得到的证明含有一个新公理。内核无法运行机器码，所以 Lean 添加了一条公理，说明编译后的计算返回了`true`，证明便使用这条公理。这条公理把编译器及其调用的代码纳入了@fig:tac-pipeline的可信部分。用`norm_num`得到的证明不含这种公理：它构造一个由内核检查的证书，因此只需要三条标准公理。Mathlib 不允许在证明中使用`native_decide`。

::: check chk:tac-kernel
1. 一个新策略有缺陷，会生成错误的证明项。使用它时会发生什么？
2. 为什么引擎要把项的类型与命题作比较，而不只检查该项是否有类型？
3. 一个定理使用了`Classical.choice`。能否由此断定它的证明不是构造性的？
:::
