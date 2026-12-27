---
title: 练习
---

::: exercise exr:cls-point-frac {level=1 lean=true}
（a）为$\mathbb{R}$中的闭区间定义一个结构`F4.Interval`：两个实数域`lo`和`hi`，以及一个证明`lo ≤ hi`。构造区间$[0, 1]$。定义区间的长度`hi - lo`，并证明它永不为负。

（b）为正分数定义一个结构`F4.PFrac`：两个自然数`num`和`den`，并附有证明二者均为正数。将分数$3/4$以第 4.1 节中的三种方式表示。
:::

::: exercise exr:cls-add-zero {level=1 lean=true}
定义平面向量（整数坐标`x`和`y`）的结构`F4.IVec`，并附加`deriving Repr`。为它提供`Add`和`Zero`的实例，并用`#eval`计算$(1, 2)$与$(3, 4)$的和。然后证明对所有向量都有`v + 0 = v`和`v + w = w + v`。
:::

::: exercise exr:cls-synth-five {level=1 lean=true}
对`Mul ℤ`、`LinearOrder ℝ`、`CommRing ℤ`、`Fintype Bool`和`DecidableEq String`运行`#synth`。对每个实例，说明它给出的结果，并指出本书中需要它的策略或命令。
:::

::: exercise exr:cls-read-print {level=1}
以下是`#print Monoid`的输出。

```text
class Monoid.{u_2} (M : Type u_2) : Type u_2
number of parameters: 1
parents:
  Monoid.toOne : One M
  Monoid.toMul : Mul M
  Monoid.toSemigroup : Semigroup M
  Monoid.toMulOneClass : MulOneClass M
  Monoid.toNPow : NPow M
fields:
  One.one : M
  Mul.mul : M → M → M
  Semigroup.mul_assoc : ∀ (a b c : M), a * b * c = a * (b * c)
  MulOneClass.one_mul : ∀ (a : M), 1 * a = a
  MulOneClass.mul_one : ∀ (a : M), a * 1 = a
  NPow.npow : ℕ → M → M :=
    npowRecAuto
  Monoid.npow_zero : ∀ (x : M), x ^ 0 = 1 := by
    intros; rfl
  Monoid.npow_succ : ∀ (n : ℕ) (x : M), x ^ (n + 1) = x ^ n * x := by
    intros; rfl
constructor:
  Monoid.mk.{u_2} {M : Type u_2} [toOne : One M] [toMul : Mul M] (mul_assoc : ∀ (a b c : M), a * b * c = a * (b * c))
    (one_mul : ∀ (a : M), 1 * a = a) (mul_one : ∀ (a : M), a * 1 = a) [toNPow : NPow M]
    (npow_zero : ∀ (x : M), x ^ 0 = 1 := by intros; rfl)
    (npow_succ : ∀ (n : ℕ) (x : M), x ^ (n + 1) = x ^ n * x := by intros; rfl) : Monoid M
field notation resolution order:
  Monoid, One, Mul, Semigroup, MulOneClass, NPow, MulOne
```

（a）哪些字段是数据，哪些是证明？（b）哪些字段有默认值，默认值是什么？（c）用`One M`和`Mul M`构造实例时，必须给`Monoid.mk`提供哪些参数？（d）为什么幂$x^n$是一个字段，而它可以从乘法定义？
:::

::: exercise exr:cls-subtype {level=1 lean=true}
定义一个函数`F4.double : ℕ → {k : ℕ // Even k}`，把$n$映射到$2n$，并求`F4.double 21`的值。然后解释为什么`def F4.bad : {k : ℕ // Even k} := ⟨3, by decide⟩`被拒绝。
:::

::: exercise exr:cls-complex {level=2 lean=true}
定义一个结构`F4.Complex'`，包含两个实数域`re`和`im`，并带有属性`@[ext]`。为它提供`Zero`、`One`、`Add`、`Neg`和`Mul`的实例，其中乘法为$(a + bi)(c + di) = (ac - bd) + (ad + bc)i$。定义`i`并证明`i * i = -1`。
:::

::: exercise exr:cls-zmod5 {level=2 lean=true}
把`F4.Z5`定义为一个只有一个字段`val : Fin 5`的结构，并带有`deriving DecidableEq, Fintype`。把`Fin 5`的加法作为`Z5`的乘法，单位元是`⟨0⟩`，逆元是`⟨-a.val⟩`。提供`Group Z5`的实例，含`Group.ofLeftAxioms`，并用`decide`证明三个公理。为什么`decide`在这里成立？
:::

::: exercise exr:cls-push-cast {level=2 lean=true}
对每个`n : ℕ`证明，使用`push_cast`：

```lean
example (n : ℕ) : (n : ℝ) * 2 = ((2 * n : ℕ) : ℝ) := sorry
example (n : ℕ) : (((n + 1) ^ 2 : ℕ) : ℝ) = (n : ℝ) ^ 2 + 2 * n + 1 := sorry
```

然后说明为什么同样的方法对`((n - 1 : ℕ) : ℝ) = n - 1`失败。
:::

::: exercise exr:cls-decidable-pred {level=2 lean=true}
定义`F4.IsSmall (n : ℕ) : Prop := n < 10`。项`(List.range 15).filter F4.IsSmall`起初会被拒绝。给出`DecidablePred F4.IsSmall`与`inferInstanceAs`的实例，使过滤器能运行，并用`decide`证明`F4.IsSmall 7`。
:::

::: exercise exr:cls-coefun {level=2 lean=true}
定义一个结构`F4.Affine`，包含两个实数域`a`和`b`，表示映射$x \mapsto ax + b$。给出`CoeFun`的实例，使`f 3`对`f : F4.Affine`有意义，并证明当$a = 2$和$b = 1$时该映射把$3$映到$7$。用`pp.coercions false`展示强制转换。
:::

::: exercise exr:cls-search-fails {level=2 compute=true}
兰兰的搜索`examples/F4/instances`维护一张已解决目标的表，但不维护失败目标的表，因此搜索`AddCommMonoid ℕ`时会重复尝试`Ring ℕ`。请添加一张失败目标的表。现在搜索`AddCommMonoid ℕ`时会尝试多少条规则？当规则表有循环时，失败表会给出错误答案吗？
:::

::: exercise exr:cls-monoid-class {level=3 lean=true}
定义一个类`F4.MonoidC`，包含操作`op`、单位`e`，以及幺半群的三条公理。为`List β`给出实例，包含`List.append`和空列表。然后对每种有该实例的类型一次性证明单位唯一：若对每个`a`都有`op f a = a`，则`f = e`。把该引理用于自然数列表。
:::

::: exercise exr:cls-module-q2 {level=3 lean=true}
从类的字段用标量乘法`fun i => c * v i`构造一个`Module ℚ (Fin 2 → ℚ)`的值。然后与 Mathlib 的实例比较：两个值能否用`rfl`证明相等？这说明 Mathlib 的实例如何？
:::

::: exercise exr:cls-diamond {level=3 lean=true}
类型`ℤ`以两种方式获得`Module ℤ ℤ`的实例：从其加法群用`AddCommGroup.toIntModule`，以及从其环用`Semiring.toModule`。用`rfl`证明二者一致。然后给出一个理由，说明对每个加法群它们必然一致，而无需计算。
:::

::: exercise exr:cls-bundled {level=3 lean=true}
证明`ℝ`的两个线性映射之和两次是线性的。在未打包形式中，对`f g : ℝ → ℝ`、`IsLinearMap ℝ f`和`IsLinearMap ℝ g`，证明`IsLinearMap ℝ (fun x => f x + g x)`。在打包形式中，对`f g : ℝ →ₗ[ℝ] ℝ`，写出和并证明`(f + g) x = f x + g x`。哪种形式需要更多工作，工作量转移到哪里了？
:::

::: exercise exr:cls-forgetful {level=4 lean=true source=affeldt2020}
类`AddMonoid`有一个字段`nsmul : ℕ → M → M`，表示倍数$n \cdot x$，其默认值会把$x$自身相加$n$次。以`Module ℕ ℤ`为例解释 Mathlib 为什么把这个函数放进类中。使用引理`nsmul_eq_mul`以及`Module ℕ ℤ`只有一个值这一事实。Affeldt 等人的论文把这种模式称为“遗忘继承”。
:::

::: exercise exr:cls-outparam {level=4 lean=true source=avigad2024tpil}
定义一个类`F4.Container (C : Type) (E : outParam Type)`，含字段`elems : C → List E`。为`String`给出实例，元素为`Char`，并求值`F4.Container.elems "abc"`。然后去掉`outParam`再求值。用`HAdd`的第三个参数解释这一差别，该参数也是一个`outParam`。
:::
