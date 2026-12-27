---
title: 商
---

F1 第6.5节构建了等价关系（@def:quotient-set）的商集$A/{\sim}$，其元素是等价类。在该商集上定义一个函数时，要求它在等价元素上给出相同的值（@prop:well-defined-quotient-map）。在Lean中，等价类并不是元素的集合。商集是一个新的类型，由核给出，并带有四个常量。本节介绍这些常量，并利用它们构建模$n$的整数和有理数。

## 集oids和商类型

::: definition def:sfq-setoid (等价类集合) {lean="none: the class Setoid of Lean core"}
一个类型`α`上的**等价类**是项`s : Setoid α`。它包含一个关系`s.r : α → α → Prop`，以及一个证明`s.iseqv`，说明该关系是等价关系。对于`a b : α`，符号`a ≈ b`表示`s.r a b`。
:::

::: definition def:sfq-quotient-type (商类型) {lean="none: the constants Quot and Quotient of Lean core"}
对于`α`上的集合类`s`，**商类型**`Quotient s`是一种带映射`Quotient.mk s : α → Quotient s`的类型。对于`a b : α`，规则`Quotient.sound`由`a ≈ b`给出`Quotient.mk s a = Quotient.mk s b`。
:::

项`Quotient.mk s a`扮演 F1 的类$[a]$的角色，也写作`⟦a⟧`。规则`Quotient.sound`说等价元素给出相等的类。其逆命题`Quotient.exact`也成立：由`⟦a⟧ = ⟦b⟧`可得`a ≈ b`。在这些定义下，`Quotient s`就是`Quot s.r`，而类型`Quot`是核的原始概念之一：

```lean
#print Quot
#check @Quot.mk
#check @Quot.ind
#print Quot.lift
#check @Quot.sound
```

```text
Quotient primitive Quot.{u} : {α : Sort u} → (α → α → Prop) → Sort u
@Quot.mk : {α : Sort u_1} → (r : α → α → Prop) → α → Quot r
@Quot.ind : ∀ {α : Sort u_1} {r : α → α → Prop} {β : Quot r → Prop}, (∀ (a : α), β (Quot.mk r a)) → ∀ (q : Quot r), β q
Quotient primitive Quot.lift.{u, v} : {α : Sort u} →
  {r : α → α → Prop} → {β : Sort v} → (f : α → β) → (∀ (a b : α), r a b → f a = f b) → Quot r → β
@Quot.sound : ∀ {α : Sort u_1} {r : α → α → Prop} {a b : α}, r a b → Quot.mk r a = Quot.mk r b
```

前四个是具有计算规则的常量，Lean 通过商类型将其相加。第五个，`Quot.sound`，是一个公理：它是第3.7节中的三个公理之一（@def:tac-standard-axioms）。`Quot.ind`说明商类型的每个项都是一个类`Quot.mk r a`，因此所有类的性质可由所有元素的性质推导出来。

## 定义在商集上的函数

::: definition def:sfq-quotient-lift (商提升) {lean="none: the constant Quotient.lift of Lean core"}
设`s`是`α`上的一个集合商，设`f : α → β`的取值为：设`h`证明`∀ a b, a ≈ b → f a = f b`。**商提升** `Quotient.lift f h : Quotient s → β` 是满足对所有`a`都有`Quotient.lift f h ⟦a⟧ = f a`的映射。
:::

证明`h`是`f`在类上良定义的条件。Lean在给出映射之前就要求这个条件，因此，一个在商集上不满足良定义的函数根本无法被写出。@fig:sfq-quotient-lift展示了三个映射构成的三角图。

::: figure fig:sfq-quotient-lift {fig=f4-sfq-quotient-lift width=1.0}
一个商上的函数。类型`α`被划分为集合族`s`的三个类，映射`Quotient.mk`将每个元素映射到其所属的类。映射`f`在每一类上是常量。提升将每个类映射到共同的值，且三角形交换：先应用`Quotient.mk`，再应用提升，结果为`f`。
:::

::: theorem thm:sfq-lift (商的普遍性质)
设`f : α → β`在`s`的各个类上为常数。那么恰有一个`g : Quotient s → β`使得对所有`a : α`都有`g ⟦a⟧ = f a`。
:::

::: proof
存在性：`g = Quotient.lift f h`，而`g ⟦a⟧ = f a`由提升的计算规则成立。唯一性：设`g`具有该性质。由函数外延性，只需证明`g q`与提升在每个`q`处一致，由`Quot.ind`，只需在每个`⟦a⟧`处证明这一点。在这两处它们都是`f a`。 ∎
:::

在Lean中，唯一性的证明只有三行：

```lean
theorem F4.lift_unique {α β : Type} (s : Setoid α) (f : α → β)
    (h : ∀ a b, a ≈ b → f a = f b) (g : Quotient s → β)
    (hg : ∀ a, g (Quotient.mk s a) = f a) : g = Quotient.lift f h := by
  funext q
  induction q using Quotient.ind with
  | _ a => exact hg a
```

`#print axioms F4.lift_unique`报告了`[Quot.sound]`。该公理源自`funext`，第八章第7节有说明。

## 模 n 的整数

下面是Lean中F1的@ex:rel-integers-mod-n。该关系是余数相等，也就是按@prop:pc-same-remainder同余：

```lean
def F4.modRel (n : ℤ) : Setoid ℤ where
  r a b := a % n = b % n
  iseqv := ⟨fun _ => rfl, fun h => h.symm, fun h1 h2 => h1.trans h2⟩

def F4.Mod (n : ℤ) : Type := Quotient (F4.modRel n)

def F4.Mod.mk (n : ℤ) (a : ℤ) : F4.Mod n := Quotient.mk (F4.modRel n) a
```

证明`iseqv`给出了自反性、对称性和传递性，每种性质都来自`=`的同一性质。@fig:sfq-zmod画出了$n = 5$的等价类。

::: figure fig:sfq-zmod {fig=f4-sfq-zmod width=0.6}
从$-5$到$9$的整数排在一个螺旋上，每五个数转一圈。同一条射线上的数有相同的模 5 余数，因此每条射线都是`F4.modRel 5`的一个类。类`⟦2⟧`包含$-3$、$2$和$7$。
:::

一个类的相反数是它的相反数所在的类。要提升`fun a => F4.Mod.mk n (-a)`，需证明：同余的数的相反数也同余：

```lean
def F4.Mod.neg {n : ℤ} : F4.Mod n → F4.Mod n :=
  Quotient.lift (fun a => F4.Mod.mk n (-a)) (by
    intro a b h
    apply Quotient.sound
    exact Int.ModEq.neg h)

example : F4.Mod.neg (F4.Mod.mk 5 2) = F4.Mod.mk 5 3 := Quotient.sound rfl
example (n a : ℤ) : F4.Mod.neg (F4.Mod.mk n a) = F4.Mod.mk n (-a) := rfl
```

在`apply Quotient.sound`之后，目标是`-a ≈ -b`，即`-a % n = -b % n`。由`Int.ModEq`的定义它是`Int.ModEq n (-a) (-b)`，所以引理`Int.ModEq.neg`完成了证明。第一个例子需要`Quotient.sound`，因为`⟦-2⟧`和`⟦3⟧`只在这个关系下相等。第二个例子由`rfl`成立：提升在一个类上计算。对于两个类的函数，例如加法，Lean 有`Quotient.lift₂`，而@exr:sfq-mod-add要求给出它。

并非每个函数都是良定义的。映射`fun a => a`在`ℤ`上不是在每个类上取同一个值，而证明`Quotient.lift`需要证明`a % n = b % n → a = b`，但这是假的。这就是F1中@ex:rel-not-well-defined的情形。在每一类中选一个元素的映射，必须对类中所有成员都选同一个元素。取余函数`fun a => a % n`做到了这一点，因此可以提升。

Mathlib 并不是这样定义模 $n$ 的整数的。它用分情况的方式定义`ZMod n`：

```lean
#print ZMod
```

```text
def ZMod : ℕ → Type :=
fun x =>
  match x with
  | 0 => ℤ
  | n.succ => Fin (n + 1)
```

所以`ZMod 5`就是模5运算下的`Fin 5`，而且它可以计算：`#eval (3 : ZMod 5) + 4`输出`2`。商构造和类型`ZMod n`通过一个等价联系起来：Mathlib 有`Int.quotientZMultiplesNatEquivZMod`，它把`ℤ`模$n$的倍数所得的商与`ZMod n`建立对应。从我们的商到`ZMod n`的映射也是一个提升：

```lean
def F4.Mod.toZMod (n : ℕ) : F4.Mod n → ZMod n :=
  Quotient.lift (fun a => (a : ZMod n)) (by
    intro a b h
    exact (ZMod.intCast_eq_intCast_iff' a b n).2 h)
```

## 有理数

F1 把有理数构造为对（@def:rat-pair）的等价类。在 Lean 中，第二个分量非零的对是一个结构，关系是交叉积：

```lean
structure F4.Frac where
  num : ℤ
  den : ℤ
  den_ne : den ≠ 0

def F4.fracRel : Setoid F4.Frac where
  r p q := p.num * q.den = q.num * p.den
  iseqv := by
    refine ⟨fun p => rfl, fun h => h.symm, ?_⟩
    intro p q r h1 h2
    have hq := q.den_ne
    have : (p.num * r.den) * q.den = (r.num * p.den) * q.den := by
      linear_combination r.den * h1 + p.den * h2
    exact mul_right_cancel₀ hq this

def F4.Q : Type := Quotient F4.fracRel
```

传递性的证明与F1中的证明相同：相乘、合并，再用`mul_right_cancel₀`消去非零的`q.den`。“合并”这一步用一次`linear_combination`（第7.3节）。@fig:sfq-rationals把等价类画成直线。

::: figure fig:sfq-rationals {fig=f4-sfq-rationals width=0.6}
把`F4.Frac`的点对`⟨a, b, _⟩`画在点$(b, a)$处。当两个点对对应的点在同一条过原点的直线上时，它们满足关系`F4.fracRel`，所以每条直线是`F4.Q`的一个类。图中画出了$1/2$、$2$和$-1$对应的直线。没有点对落在虚线竖直轴上，因为`den_ne`排除了$b = 0$。
:::

分数作为数学库中有理数的值是明确定义的，其证明通过消去分母来完成：

```lean
def F4.Q.toRat : F4.Q → ℚ :=
  Quotient.lift (fun p => (p.num : ℚ) / p.den) (by
    intro p q h
    have h' : p.num * q.den = q.num * p.den := h
    have hp : (p.den : ℚ) ≠ 0 := by exact_mod_cast p.den_ne
    have hq : (q.den : ℚ) ≠ 0 := by exact_mod_cast q.den_ne
    rw [div_eq_div_iff hp hq]
    exact_mod_cast h')
```

分子不是良定义的。点对$(1, 2)$和$(2, 4)$相关，但它们的分子不同：

```lean
example : ¬ ∀ p q : F4.Frac, F4.fracRel.r p q → p.num = q.num := by
  intro h
  have := h ⟨1, 2, by norm_num⟩ ⟨2, 4, by norm_num⟩
    (by show (1 : ℤ) * 4 = 2 * 2; norm_num)
  norm_num at this
```

Mathlib 中的 `ℚ` 类型并非这种商类型。它是一个保存最简形式分数的结构，分母为正数，因此每个有理数都有唯一表示（F1 中的 @prop:nq-lowest-terms）。此类类型的相等性是字段的相等性，程序可以对其进行测试。商类型是用于证明构造存在性的合适工具，而正规形式通常更适合计算。

## 多重集

第8.4节给出了`Multiset α`的定义，即`Quotient (List.isSetoid α)`：该关系是`List.Perm`，“是同一种排列”。所以多重集上的函数就是与顺序无关的列表函数。求和就是这样一个函数：

```lean
def F4.msum : Multiset ℕ → ℕ :=
  Quotient.lift (fun l : List ℕ => l.sum) (by
    intro l₁ l₂ h
    exact List.Perm.sum_eq h)

example : F4.msum ([3, 1, 4] : Multiset ℕ) = 8 := rfl
example : ([3, 1, 4] : Multiset ℕ) = [4, 3, 1] := by decide
```

证明`List.Perm.sum_eq`说明排列不改变总和。第一个例子用`rfl`计算，因为提升在等价类上按代表元计算。第二个例子是可判定的，因为Mathlib能判定两个列表是否互为排列。

::: check chk:sfq-quotients
1. `Quotient.sound`与`Quotient.exact`之间的差异是什么？
2. 为什么`Quotient.lift (fun a => a)`不能给出映射`F4.Mod 5 → ℤ`？哪个映射`ℤ → ℤ`可以提升，并把每一类送到它的一个元素？
3. 分母`fun p : F4.Frac => p.den`在`F4.Q`上是良定义的吗？说明理由。
:::
