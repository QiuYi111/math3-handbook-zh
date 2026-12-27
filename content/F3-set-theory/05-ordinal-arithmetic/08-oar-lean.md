---
title: Lean 中的序数运算
---

本节展示本章算术运算在Mathlib中的表述方式。如同F1所示，你无需运行Lean即可阅读内容，文本会逐行解释。所有代码均已使用Lean 4和Mathlib进行验证。

Mathlib 中的序数是同构意义下的良序，如@sec:wo-lean所示。Mathlib 将是序类型@def:oar-ordered-sum与@def:oar-ordered-product的序分别定义为和与积，并把@def:oar-addition与@def:oar-multiplication的递推方程作为定理证明。因此，它从序的图示走向递推，这与我们通常的顺序相反。Mathlib 将$\omega$写作`ω`，这是`Ordinal.omega0`的记号，第`open Ordinal in`行使其可用。

## 加法

```lean
open Ordinal in
example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] :
    type (Sum.Lex r s) = type r + type s :=
  type_sum_lex r s

open Ordinal in
example : (1 : Ordinal) + ω = ω := one_add_omega0

open Ordinal in
example : (1 : Ordinal) + ω ≠ ω + 1 := by
  rw [one_add_omega0]
  exact (Order.lt_add_one_iff.mpr le_rfl).ne

example (a b c : Ordinal) (h : a + b = a + c) : b = c :=
  add_left_cancel h
```

类型`α ⊕ β`包含`α`的一个副本和`β`的一个副本。序`Sum.Lex r s`在第一个副本上使用`r`，在第二个副本上使用`s`，并将第一个副本的每个元素置于第二个副本的每个元素之下。因此，第一个例子是@prop:oar-add-type。第二和第三个例子是$1 + \omega = \omega \ne \omega + 1$。在第三个例子中，`rw`将$1 + \omega$变为$\omega$，目标变为$\omega \ne \omega + 1$。引理`Order.lt_add_one_iff`说明$a < b + 1$当且仅当$a \le b$。结合`le_rfl`，可证明$\omega \le \omega$，从而得到$\omega < \omega + 1$，而`.ne`将严格不等式转化为$\ne$。最后一个例子是左消去，是@prop:oar-add-laws的第4部分。Mathlib 对这整类序结构统一证明了它，因此名称前没有`Ordinal.`。

## 乘法

```lean
open Ordinal in
example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] :
    type (Prod.Lex s r) = type r * type s :=
  type_prod_lex r s

open Ordinal in
example : (2 : Ordinal) * ω = ω :=
  mul_omega0 (by norm_num) (ofNat_lt_omega0 2)

open Ordinal in
example : ω * 2 = ω + ω := Ordinal.mul_two ω

example (a b c : Ordinal) : a * (b + c) = a * b + a * c := mul_add a b c
```

`β × α`中数对的序`Prod.Lex s r`先用`s`比较第一个坐标，再用`r`比较第二个坐标。它的类型是$\operatorname{type}(r) \cdot \operatorname{type}(s)$，其中各因子的顺序与坐标顺序相反。这就是@prop:oar-mul-type，其中$A \otimes B$还先比较$B$中的坐标。引理`mul_omega0`说明，对$0 < a < \omega$，有$a \cdot \omega = \omega$，其中$a = 2$的两个假设来自`norm_num`和`ofNat_lt_omega0`。第三个例子是$\omega \cdot 2 = \omega + \omega$，它不成立为$\omega$。最后一个是左分配律，是@prop:oar-mul-laws的第3部分。Mathlib 没有序数的右分配律，因为它是错误的。

## 指数运算

```lean
open Ordinal in
example (a : Ordinal) : a ^ (0 : Ordinal) = 1 := opow_zero a

open Ordinal in
example (a b : Ordinal) : a ^ (b + 1) = a ^ b * a := opow_add_one a b

open Ordinal in
example {a b : Ordinal} (ha : a ≠ 0) (hb : Order.IsSuccLimit b) :
    a ^ b = ⨆ x : Set.Iio b, a ^ x.1 :=
  opow_limit ha hb

open Ordinal in
example : (2 : Ordinal) ^ ω = ω := ofNat_opow_omega0 2

open Ordinal in
example (a b c : Ordinal) : a ^ (b + c) = a ^ b * a ^ c := opow_add a b c

open Ordinal in
example (a b c : Ordinal) : a ^ (b * c) = (a ^ b) ^ c := opow_mul a b c
```

前三个例子是@def:oar-exponentiation的三种情形。后继情形是`opow_add_one`。Mathlib 也将其表述为`Ordinal.opow_succ`，其中用`Order.succ b`代替了`b + 1`，但现已将这一名称标记为弃用。在极限情形中，`Set.Iio b`是小于`b`的所有序数的集合，而`⨆ x : Set.Iio b, a ^ x.1`是在所有这些$x$上对$a^x$取上确界。之所以有假设$a \ne 0$，是因为$0^\lambda = 0$不是值$0^x$的上确界，而这些值包括$0^0 = 1$。第四个例子是$2^\omega = \omega$，最后两个例子分别是@prop:oar-exp-laws的第2部分和第3部分。

## 除法与正规形式

```lean
open Ordinal in
example (a b : Ordinal) : b * (a / b) + a % b = a := div_add_mod a b

open Ordinal in
example (a b : Ordinal) (hb : b ≠ 0) : a % b < b := mod_lt a hb

open Ordinal in
example (b o : Ordinal) :
    (CNF b o).foldr (fun p r ↦ b ^ p.1 * p.2 + r) 0 = o :=
  CNF.foldr b o

open Ordinal in
example : CNF ω (ω ^ (2 : Ordinal) * 2 + 3) = [(2, 2), (0, 3)] := by
  have h3 : (3 : Ordinal) < ω := ofNat_lt_omega0 3
  rw [CNF.opow_mul_add one_lt_omega0 (by norm_num) (ofNat_lt_omega0 2)
      (h3.trans_le (left_le_opow ω (by norm_num)))]
  rw [CNF.of_lt (by norm_num) h3]
```

前两个例子是@thm:oar-division：`a / b`是商$q$，`a % b`是$a = b \cdot q + r$的余数$r$。函数`CNF b o`以数对$(\beta_i, c_i)$的列表形式返回$o$的以$b$为底的正规形，这些数对就是@def:oar-normal-form在指数和系数上的项。第三个例子说明该列表能还原$o$：`foldr`从右向左遍历列表，并把$b^{\beta_i} \cdot c_i$加到目前的和前面。这是@thm:oar-cantor-normal-form的存在性部分。

最后一个例子计算了$\omega^2 \cdot 2 + 3$的正规形。引理`CNF.opow_mul_add`说明，当$0 < c < b$和$r < b^e$成立时，$b^e \cdot c + r$的形式是$(e, c)$乘以$r$的形式。该引理有四个前提条件：$1 < \omega$、$2 \ne 0$、$2 < \omega$和$3 < \omega^2$。引理`CNF.of_lt`则给出了数$3 < \omega$的形式$[(0, 3)]$。指数写作`(2 : Ordinal)`；若写成普通的`2`，则为自然数，引理将不匹配。

## Mathlib 中没有的内容是什么？

Mathlib 包含艾普西隆数，如文件里 Veblen 函数中的`Ordinal.epsilon`，其中`ε₀`对应于$\varepsilon_0$。它还提供了类型`NONote`，表示小于$\varepsilon_0$的序数的康托正常形式记号，包含@sec:oar-computing的比较、加法和乘法。它没有以$b$为底的遗传进制表示法，也没有古德斯坦序列，因此@thm:oar-goodstein不在 Mathlib 中。
