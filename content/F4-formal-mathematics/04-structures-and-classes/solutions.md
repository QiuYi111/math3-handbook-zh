---
title: 答案与解法
---

## 检查题的答案

::: answer chk:cls-structures
1. `F4.Point.mk 2 3`、`⟨2, 3⟩`和`{ x := 2, y := 3 }`，每一项的类型都是`F4.Point`，这从上下文中可以知道。
2. 项`⟨1, 2⟩`就是`F4.Point.mk 1 2`，而构造器的投影`y`计算后得到对应的字段：`F4.Point.y (F4.Point.mk 1 2)`归约为`2`。两边按计算相等，所以`rfl`是一个证明。
3. 不对。构造器需要第三个类型为`0 < 0`的参数，而这个命题为假，所以没有任何策略能证明它，也没有任何项具有这个类型。
:::

::: answer chk:cls-subtypes
1. `F4.seven : {n : ℕ // n.Prime}`，Lean 打印为`{ n // Nat.Prime n }`；还有`F4.seven.val : ℕ`。
2. 不是。这个子类型是一个类型，是`Type`的一个项。集合`{n : ℕ | n.Prime}`是`Set ℕ`是`ℕ`上的一个谓词。该集合的元素是一个自然数，而属于关系是关于它的一个命题。该子类型的元素是一个自然数与一个证明组成的对。
3. 结果的类型是`{k : ℕ // Even k}`，而`m.val + n.val`的类型是`ℕ`。Lean 没有从`ℕ`到该子类型的转换（coercion），因为转换无法给出这个数是偶数的证明。函数必须自己提供这个证明。
:::

::: answer chk:cls-classes
1. 调用者给出`a`。Lean 通过统一从`a`的类型得到`α`，并通过实例搜索找到参数`[Double α]`。
2. 错误是`failed to synthesize instance of type class Double Float`。Lean 根据`1.5 : Float`把`α`设为`Float`，然后在表中搜索`Double Float`。只有`ℕ`和`String`有实例，所以搜索失败。
3. `ℕ`。没有任何东西确定`x`的类型，所以数字`3`和`1`采用默认实例`ℕ`，乘法使`x`成为自然数。Lean 打印`fun x => x * 3 + 1 : ℕ → ℕ`。
:::

::: answer chk:cls-search
1. 先为`Pi.module`查找，再为它的三个需求查找：`Semiring ℝ`需要`Ring.toSemiring`、`CommRing.toRing`、`Field.toCommRing`和`Real.instField`；`AddCommMonoid ℝ`需要`AddCommGroup.toAddCommMonoid`和`Ring.toAddCommGroup`，其中`Ring ℝ`来自表格；`Module ℝ ℝ`需要`Semiring.toModule`，其中`Semiring ℝ`来自表格。
2. `AddCommMonoid ℕ`的第一条规则要求`AddCommGroup ℕ`，它又要求`Ring ℕ`，而这次搜索在`Field ℕ`处失败。下一条规则要求`Semiring ℕ`，它的第一条规则又要求`Ring ℕ`。表格只保存已经解决的目标，所以`Ring ℕ`的失败不会被记住。
3. 用其中一个实例陈述的引理不适用于用另一个实例陈述的目标。要应用这个引理，Lean 必须统一这两个实例，而统一使用的是定义相等性，不是证明。错误信息显示了两个打印出来相同、却无法统一的项。
:::

::: answer chk:cls-hierarchy
1. 一个实例`DivInvMonoid G`，包含乘法、单位元、逆元、除法、幂及其公理，以及对每个$a$成立的证明`inv_mul_cancel`，即$a^{-1} a = 1$。
2. `Module R M`只需要一个半环`R`，所以一个类就覆盖了环上的模、作为`ℤ`上的模的加法群，以及向量空间（其中`R`是域）。关于模的每个引理只证明一次，就能在所有情况下成立。向量空间是`Module K V`加上`Field K`。
3. 从父类的投影出发进行实例搜索。从`AddCommGroup V`走到`AddCommMonoid V`，再到`AddCommSemigroup V`，最后到`AddCommMagma V`。每一步都是一个实例，例如`AddCommGroup.toAddCommMonoid`。
:::

::: answer chk:cls-coercions
1. 两个转换：`Nat.cast`从`ℕ`到`ℤ`，然后`Int.cast`从`ℤ`到`ℚ`。Lean 打印`↑↑n`。
2. Mathlib 为线性映射提供了`CoeFun`的实例，通过类`FunLike`实现。当需要函数时，Lean 会插入`DFunLike.coe f`，这是结构体的字段`toFun`。
3. 恰好当$a \le b$时。如果$a \le b$，两边都是$b - a$。如果$a > b$，左边是$0$的转换，等于$0$，右边是$b - a < 0$。
:::

::: answer chk:cls-decidable
1. 一个布尔值 `decide`，以及一个证明 `reflects_decide`，说明该布尔值在 `p` 成立时为 `true`，而在 `p` 不成立时为 `false`。
2. 限定量词有一个实例，会逐个检验满足$n < 20$的二十个数。对全部`ℕ`的量词需要无限多次检验，Lean 没有它的实例。
3. 检验`x = 0`需要一个`Decidable (x = 0)`的实例，而唯一的实例是`Real.decidableEq`，它来自选择公理，没有代码。Lean 无法编译`F4.f`，所以会报错。用了`noncomputable`，Lean 不生成代码：这个定义在逻辑中仍然是一个函数，你可以证明关于它的事实，但不能用`#eval`求值。
:::

## 练习的解答

::: solution exr:cls-point-frac
```lean
namespace F4
structure Interval where
  lo : ℝ
  hi : ℝ
  lo_le : lo ≤ hi
def I01 : Interval := ⟨0, 1, by norm_num⟩
def Interval.length (I : Interval) : ℝ := I.hi - I.lo
theorem Interval.length_nonneg (I : Interval) : 0 ≤ I.length := by
  unfold Interval.length
  linarith [I.lo_le]
structure PFrac where
  num : ℕ
  den : ℕ
  num_pos : 0 < num
  den_pos : 0 < den
def a₁ : PFrac := PFrac.mk 3 4 (by norm_num) (by norm_num)
def a₂ : PFrac := ⟨3, 4, by norm_num, by norm_num⟩
def a₃ : PFrac := { num := 3, den := 4, num_pos := by norm_num, den_pos := by norm_num }
end F4
```

`length_nonneg`的证明将字段`I.lo_le`从区间中移出，交给`linarith`。每个区间都携带这个证明，因此该引理无需假设。
:::

::: solution exr:cls-add-zero
```lean
namespace F4
structure IVec where
  x : ℤ
  y : ℤ
deriving Repr
instance : Add IVec := ⟨fun v w => ⟨v.x + w.x, v.y + w.y⟩⟩
instance : Zero IVec := ⟨⟨0, 0⟩⟩
#eval (⟨1, 2⟩ + ⟨3, 4⟩ : IVec)
theorem IVec.add_zero' (v : IVec) : v + 0 = v := by
  show (⟨v.x + 0, v.y + 0⟩ : IVec) = v
  simp
theorem IVec.add_comm' (v w : IVec) : v + w = w + v := by
  show (⟨v.x + w.x, v.y + w.y⟩ : IVec) = ⟨w.x + v.x, w.y + v.y⟩
  rw [Int.add_comm v.x, Int.add_comm v.y]
end F4
```

```text
{ x := 4, y := 6 }
```

每个`show`都把实例展开到匿名构造器，因为这些实例按定义就是匿名构造器。之后，证明就只涉及整数。在第一个证明中，`simp`消去`+ 0`，然后 η 规则闭合`⟨v.x, v.y⟩ = v`。
:::

::: solution exr:cls-synth-five
```lean
#synth Mul ℤ
#synth LinearOrder ℝ
#synth CommRing ℤ
#synth Fintype Bool
#synth DecidableEq String
```

```text
Int.instMul
Real.linearOrder
Int.instCommRing
Bool.fintype
instDecidableEqString
```

`Int.instMul` 给出了整数的乘法，整数之间的`*`都用它。`Real.linearOrder` 给出了实数的顺序及其公理，以及任意两个数都可比较的引理；`linarith` 需要它。`Int.instCommRing` 给出了 `ℤ` 的环公理，`ring` 需要它。`Bool.fintype` 给出了 `Bool` 的取值的有限列表，`decide` 用它来陈述 `∀ b : Bool, ...`。`instDecidableEqString` 给出了字符串相等的检验，`if s = "a" then ... else ...` 需要它。
:::

::: solution exr:cls-read-print
(a) 数据是 `One.one`、`Mul.mul` 和 `NPow.npow`。其余五个字段是证明：它们的类型是命题。(b) `NPow.npow` 有默认的 `npowRecAuto`，即重复相乘的乘方；两个证明 `npow_zero` 和 `npow_succ` 有默认的 `by intros; rfl`。(c) 这些证明分别是 `mul_assoc`、`one_mul` 和 `mul_one`。`NPow M` 的实例通过搜索找到，`Monoid` 从默认值得到一个实例；最后两个证明由各自的策略填入。(d) 一个类型的乘方可以比重复相乘更快，例如核心库中自然数的乘方。如果有一个字段，该类型的实例就把自己的函数放入该字段，两条公理保证它与定义一致。这就是 @exr:cls-forgetful 的模式。
:::

::: solution exr:cls-subtype
```lean
def F4.double (n : ℕ) : {k : ℕ // Even k} := ⟨2 * n, even_two_mul n⟩
#eval (F4.double 21).val
```

```text
42
```

定义`F4.bad`需要证明`Even 3`，而`decide`计算了`Decidable (Even 3)`到`false`的实例。因此它报告该命题为假：

```text
error: Tactic `decide` proved that the proposition
  Even 3
is false
```
:::

::: solution exr:cls-complex
```lean
@[ext] structure F4.Complex' where
  re : ℝ
  im : ℝ
namespace F4.Complex'
instance : Zero Complex' := ⟨⟨0, 0⟩⟩
instance : One Complex' := ⟨⟨1, 0⟩⟩
instance : Add Complex' := ⟨fun z w => ⟨z.re + w.re, z.im + w.im⟩⟩
instance : Neg Complex' := ⟨fun z => ⟨-z.re, -z.im⟩⟩
instance : Mul Complex' := ⟨fun z w => ⟨z.re * w.re - z.im * w.im, z.re * w.im + z.im * w.re⟩⟩
def i : Complex' := ⟨0, 1⟩
example : i * i = -1 := by
  ext
  · show (0 : ℝ) * 0 - 1 * 1 = -1
    norm_num
  · show (0 : ℝ) * 1 + 1 * 0 = -0
    norm_num
end F4.Complex'
```

`ext`把方程分成两部分，依据是该属性生成的引理。每个 `show` 写出实例展开后的那一部分，`norm_num` 再对它进行计算。
:::

::: solution exr:cls-zmod5
```lean
structure F4.Z5 where
  val : Fin 5
deriving DecidableEq, Fintype
namespace F4.Z5
instance : Mul Z5 := ⟨fun a b => ⟨a.val + b.val⟩⟩
instance : One Z5 := ⟨⟨0⟩⟩
instance : Inv Z5 := ⟨fun a => ⟨-a.val⟩⟩
instance : Group Z5 := Group.ofLeftAxioms (by decide) (by decide) (by decide)
end F4.Z5
#eval ((⟨3⟩ : F4.Z5) * ⟨4⟩).val
```

```text
2
```

每个公理都是关于一个带相等检验的有限类型的陈述`∀ a b c : Z5, ...`。实例`Fintype Z5`给出五个值的列表，`DecidableEq Z5`给出相等检验，所以该陈述可判定；`decide`检验了结合律的$125$种情况，以及其余每个公理的$5$种情况。`⟨3⟩`与`⟨4⟩`的乘积在`Fin 5`中是$3 + 4 = 7 = 2$。
:::

::: solution exr:cls-push-cast
```lean
example (n : ℕ) : (n : ℝ) * 2 = ((2 * n : ℕ) : ℝ) := by push_cast; ring
example (n : ℕ) : (((n + 1) ^ 2 : ℕ) : ℝ) = (n : ℝ) ^ 2 + 2 * n + 1 := by push_cast; ring
```

`push_cast`把乘积、和与幂中的转换移到外面，变成转换后的乘积、和与幂，`ring`再把剩下的部分消去。对`((n - 1 : ℕ) : ℝ) = n - 1`没有这样的引理，因为该命题在$n = 0$时不成立：左边是$0$，右边是$-1$。加上假设`h : 1 ≤ n`后，`push_cast [h]`就可行。
:::

::: solution exr:cls-decidable-pred
`List.filter`将一个函数映射到`Bool`。Lean 使用`decide`将谓词转换为这样的函数，但仅当它找到`Decidable`的一个实例时才如此。如果没有实例，它会报告类型不匹配：

```text
def F4.IsSmall (n : ℕ) : Prop := n < 10
#eval (List.range 15).filter F4.IsSmall
```

```text
error: Application type mismatch: The argument
  F4.IsSmall
has type
  ℕ → Prop
but is expected to have type
  ℕ → Bool
in the application
  List.filter F4.IsSmall
```

实例搜索不会展开`F4.IsSmall`的定义，因此它看不到`n < 10`。这个实例告诉它：

```lean
def F4.IsSmall (n : ℕ) : Prop := n < 10
instance : DecidablePred F4.IsSmall := fun n => inferInstanceAs (Decidable (n < 10))
#eval F4.IsSmall 7
example : F4.IsSmall 7 := by decide
#eval (List.range 15).filter F4.IsSmall
```

```text
true
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

`inferInstanceAs`搜索`Decidable (n < 10)`的一个实例，并赋予它类型`Decidable (F4.IsSmall n)`；这两个类型在展开后相同。
:::

::: solution exr:cls-coefun
```lean
structure F4.Affine where
  a : ℝ
  b : ℝ
instance : CoeFun F4.Affine (fun _ => ℝ → ℝ) := ⟨fun f x => f.a * x + f.b⟩
example : (⟨2, 1⟩ : F4.Affine) 3 = 7 := by
  show (2 : ℝ) * 3 + 1 = 7
  norm_num
set_option pp.coercions false in
#check fun (f : F4.Affine) => f 3
```

```text
fun f => (fun x => f.a * x + f.b) (OfNat.ofNat 3) : F4.Affine → ℝ
```

`CoeFun`的第二个参数给出每个值对应的函数类型；这里所有值的类型都是`ℝ → ℝ`。Lean 把实例中的函数放在`3`前面，并在输出中把它展开，因为这个实例是普通函数，而不是像`DFunLike.coe`那样的投影。
:::

::: solution exr:cls-search-fails
另一个表存放失败的目标。搜索在尝试规则之前先查看这个表，并在所有规则都不奏效时把目标加入其中：

```go file=examples/F4/instances/fails.go region=fails
// Search finds a derivation of goal. It remembers the goals that fail.
func (s *FailSearcher) Search(goal *Term) (*Node, bool) {
    if s.solved == nil {
        s.solved = map[string]bool{}
        s.failed = map[string]bool{}
    }
    return s.search(goal, 0)
}

func (s *FailSearcher) search(goal *Term, depth int) (*Node, bool) {
    key := goal.String()
    if s.solved[key] {
        return &Node{Goal: goal, Again: true}, true
    }
    if s.failed[key] {
        return nil, false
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
            s.solved[key] = true
            return node, true
        }
    }
    s.failed[key] = true
    return nil, false
}
```

```go file=examples/F4/instances/fails_test.go region=fails-run
s := &FailSearcher{Searcher: Searcher{Rules: table}}
node, _ := s.Search(C("AddCommMonoid", nat))
node.Print(os.Stdout)
fmt.Println("rules tried:", s.Tried)
```

```text
AddCommMonoid ℕ  by Semiring.toAddCommMonoid
  Semiring ℕ  by CommSemiring.toSemiring
    CommSemiring ℕ  by Nat.instCommSemiring
rules tried: 8
```

搜索现在用$8$条规则代替$10$：第二次访问`Ring ℕ`不再耗时，因此规则`CommRing.toRing`和`Field.toCommRing`不会再次尝试。测试`TestFailSame`检查六个目标的答案是否保持不变。

是的，会。存在环时，搜索可以沿着环绕行，直到达到深度上限，并在那里第一次遇到某个目标 $G$。如果 $G$ 所需的目标位于上限之下，这条分支会被截断，$G$ 会被标记为失败，尽管 $G$ 具有推导。此后，对 $G$ 的任何搜索，无论深度如何，都会失败。普通搜索不会犯这个错误，因为它会重新搜索 $G$。对环而言，Lean 4 不需要深度上限。它保存一张已开始目标的表。当某条分支回到一个已开始的目标时，它等待该目标的答案，而不是再绕环一周 [@selsam2020]。
:::

::: solution exr:cls-monoid-class
```lean
class F4.MonoidC (α : Type) where
  op : α → α → α
  e : α
  op_assoc : ∀ a b c, op (op a b) c = op a (op b c)
  e_op : ∀ a, op e a = a
  op_e : ∀ a, op a e = a
instance (β : Type) : F4.MonoidC (List β) where
  op := List.append
  e := []
  op_assoc := List.append_assoc
  e_op := List.nil_append
  op_e := List.append_nil
theorem F4.MonoidC.e_unique {α : Type} [F4.MonoidC α] (f : α) (h : ∀ a, F4.MonoidC.op f a = a) :
    f = F4.MonoidC.e := by
  calc f = F4.MonoidC.op f F4.MonoidC.e := (F4.MonoidC.op_e f).symm
    _ = F4.MonoidC.e := h _
#check F4.MonoidC.e_unique (α := List ℕ)
```

```text
F4.MonoidC.e_unique : ∀ (f : List ℕ), (∀ (a : List ℕ), F4.MonoidC.op f a = a) → f = F4.MonoidC.e
```

证明就是纸上的那一个：$f = f e = e$。它只用到类的字段，所以对每个实例都成立；对列表，Lean 会自己找到实例。
:::

::: solution exr:cls-module-q2
```lean
@[instance_reducible]
def F4.myModule : Module ℚ (Fin 2 → ℚ) where
  smul c v := fun i => c * v i
  one_smul v := by funext i; exact one_mul (v i)
  mul_smul c d v := by funext i; exact mul_assoc c d (v i)
  smul_zero c := by funext i; exact mul_zero c
  smul_add c v w := by funext i; exact mul_add c (v i) (w i)
  add_smul c d v := by funext i; exact add_mul c d (v i)
  zero_smul v := by funext i; exact zero_mul (v i)
example : F4.myModule = Pi.Function.module (Fin 2) ℚ ℚ := rfl
```

每个公理都是函数的等式，所以 `funext` 把它化为在每个 `i` 处的有理数等式，这是域 `ℚ` 的公理。两个值由 `rfl` 相等。Mathlib 的标量乘法是同一个函数 `fun i => c * v i`，而两个证明相等，因为命题的任意两个证明按定义都相等。所以，实例搜索通过 `Pi.Function.module` 构建的 Mathlib 实例，就是 A1 的模，其运算逐分量相同。
:::

::: solution exr:cls-diamond
```lean
example : (AddCommGroup.toIntModule ℤ) = Semiring.toModule := by rfl
#check (inferInstance : Subsingleton (Module ℤ ℤ))
```

```text
inferInstance : Subsingleton (Module ℤ ℤ)
```

`rfl`成立，因为两个标量乘法都化为`ℤ`的乘法。无需计算：因为$1 \cdot x = x$，`ℤ`上的模由它的加法决定；且对$n > 0$，由分配律和$(-n) \cdot x = -(n \cdot x)$可得$n \cdot x$是$x + \dots + x$。所以，同一个加法群上的任意两个`ℤ`-模结构都相等，Mathlib 把它作为实例`Subsingleton (Module ℤ M)`。这是相等性的证明，不是定义相等性，而 Lean 需要后者来进行统一；这就是为什么这些实例的构建方式能让`rfl`成立。
:::

::: solution exr:cls-bundled
```lean
example (f g : ℝ → ℝ) (hf : IsLinearMap ℝ f) (hg : IsLinearMap ℝ g) :
    IsLinearMap ℝ (fun x => f x + g x) := by
  constructor
  · intro x y
    rw [hf.map_add, hg.map_add]
    ring
  · intro c x
    rw [hf.map_smul, hg.map_smul, smul_add]
example (f g : ℝ →ₗ[ℝ] ℝ) : ℝ →ₗ[ℝ] ℝ := f + g
example (f g : ℝ →ₗ[ℝ] ℝ) (x : ℝ) : (f + g) x = f x + g x := rfl
```

非捆绑形式需要对和的两条规则都给出证明。在捆绑形式中，`f + g`已经是线性映射：Mathlib 有`Add (ℝ →ₗ[ℝ] ℝ)`的实例，两条规则的证明就在这个实例里，对所有模只写一次。和在`x`处的值由`rfl`成立，因为该实例把`f + g`的函数定义为`fun x => f x + g x`。
:::

::: solution exr:cls-forgetful
每个加法交换幺半群`M`都是`ℕ`上的模，其运算为$n \cdot x = x + \dots + x$。当`M = ℤ`时，还存在一个`ℕ`上的模：环`ℤ`是它自身的模，而`ℕ`通过转换作用，即$n \cdot x = \uparrow n \cdot x$。两个实例都在 Mathlib 中，每个关于`ℕ`上的模的引理都可能用到其中任意一个。因此按定义它们必须相等。

如果倍数是从加法出发、按$n$递归定义的，那么第一个实例会计算出$x + \dots + x$，而第二个实例会计算出一个乘积。两者由归纳法证明相等，而不是按定义相等。字段`nsmul`解决了这个问题。`AddMonoid ℤ`的实例把整数的乘法放入该字段，而`ℕ`上的模使用这个字段。这样两条路径给出同一个函数：

```lean
#check @NSMul.nsmul
example (n : ℕ) (x : ℤ) : n • x = n * x := nsmul_eq_mul n x
example : (AddCommMonoid.toNatModule : Module ℕ ℤ) = Semiring.toModule.compHom ℤ (Nat.castRingHom ℤ) := by
  exact Subsingleton.elim _ _
```

```text
@NSMul.nsmul : {M : Type u_1} → [self : NSMul M] → ℕ → M → M
```

最后一个例子说明，因为`Subsingleton.elim`，两个实例相等，原因是`ℕ`上的模只有一个值。类的公理`nsmul_zero`和`nsmul_succ`使该字段的每个值都与重复相加一致。这就是遗忘继承@affeldt2020：从环到加法幺半群的投影忘掉结构、保留数据，不构建新内容。Mathlib 对`zsmul`、`npow`以及转换`natCast`和`intCast`也采用同样的模式@mathlib2020。
:::

::: solution exr:cls-outparam
```lean
class F4.Container (C : Type) (E : outParam Type) where
  elems : C → List E
instance : F4.Container String Char := ⟨String.toList⟩
#eval F4.Container.elems "abc"
```

```text
['a', 'b', 'c']
```

没有`outParam`时，相同的`#eval`不成立：

```text
class F4.Container2 (C : Type) (E : Type) where
  elems : C → List E
instance : F4.Container2 String Char := ⟨String.toList⟩
#eval F4.Container2.elems "abc"
```

```text
error: typeclass instance problem is stuck
  F4.Container2 String ?m.3

Note: Lean will not try to resolve this typeclass instance problem because the second type argument to `F4.Container2` is a metavariable. This argument must be fully determined before Lean will try to resolve the typeclass.

Hint: Adding type annotations and supplying implicit arguments to functions can give Lean more information for typeclass resolution. For example, if you have a variable `x` that you intend to be a `Nat`, but Lean reports it as having an unresolved type like `?m`, replacing `x` with `(x : Nat)` can get typeclass resolution un-stuck.
```

Lean 会等到类的每个参数都已知后才开始搜索，除非该参数是输出参数。使用`outParam`时，搜索开始时`E`未知，实例把它确定为`Char`。不用它时，结果的类型必须来自别处，如`(F4.Container2.elems "abc" : List Char)`所示，它可行。在`HAdd α β γ`中，和的类型`γ`也是出于同样的原因作为输出参数。在`a + b`中，`a`和`b`的类型已知，由实例说明和的类型。
:::
