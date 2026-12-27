---
title: 练习
---

::: exercise exr:univ-nat-prop {level=1}
用 @def:univ-imax 的规则求 `ℕ → Prop` 与 `ℕ → ℕ → Prop` 的宇宙。Lean 会为 `#check ℕ → Prop` 打印哪一个？
:::

::: exercise exr:univ-poly-id {level=1}
求 `∀ α : Type, α → α` 的宇宙。然后求 `∀ α : Sort u, α → α` 的宇宙，把它写成层级表达式，并用 @prop:univ-imax-prop 化简。
:::

::: exercise exr:univ-imax-1-0 {level=1}
计算 $\mathrm{imax}\,1\,0$ 和 $\mathrm{imax}\,0\,1$。对每个结果，给出一个 Lean 中的 Π-类型，其宇宙为该层级的 `Sort`。
:::

::: exercise exr:univ-constraint-fails {level=2}
判断每一个约束条件是否成立，使用@alg:univ-levels。对于每一个不成立的约束条件，给出一个使其不成立的赋值。

1. $2 \le \max\,1\,(u + 1)$.
2. $\max\,u\,(v + 1) \le \mathrm{imax}\,u\,(v + 1)$.
3. $\mathrm{imax}\,u\,(\mathrm{imax}\,v\,w) \le \mathrm{imax}\,(\mathrm{imax}\,u\,v)\,w$.
:::

::: exercise exr:univ-ulift {level=2}
给出 `ULift.{2} Bool`、`ULift.{0} (Type 1)` 和 `PLift (2 + 2 = 4)` 的宇宙。写出 `Bool` 与 `ULift.{2} Bool` 之间两个方向的映射，并说明在 `rfl` 下哪个规则使每个往返都成立。
:::

::: exercise exr:univ-or-large {level=2}
设 `Ev : ℕ → Prop` 有构造子 `zero : Ev 0` 和 `add_two : (n : ℕ) → Ev n → Ev (n + 2)`，如第 8 章那样。说明为什么 @thm:univ-no-large-or 的证明不能用于 `Ev 4`。Lean 会给 `Ev.rec` 一个指向 `Sort u` 的动机（motive）吗？
:::

::: exercise exr:univ-subsingleton-test {level=2}
对每条声明应用 @def:univ-subsingleton-elim，并说明理由。

1. `inductive Box : Prop | mk : (p : Prop) → Box`
2. `inductive Wrap (a : Prop) : Prop | mk : (h : a) → Wrap a`
3. `inductive Pt (α : Type) : α → Prop | mk : (x : α) → Pt α x`
4. `inductive Sq (α : Type) : α → Prop | mk : (x : α) → (y : α) → Sq α x`
:::

::: exercise exr:univ-pand {level=2}
仿照 @prop:univ-prop-impredicative 中的 `PAnd` 定义 `POr (a b : Prop) : Prop`，并证明 `POr a b ↔ a ∨ b`。`POr a b` 的证明能否用来计算一个 `Bool`，以判断哪一边成立？
:::

::: exercise exr:univ-compute-levels {level=2 compute=true}
声明 `def Arr.{w, z} (α : Type w) (β : Type z) : Type (max w z) := α → β`、`def Fam.{w} : Type (w + 1) := Type w → Type w` 和 `def Pred.{w} (α : Sort w) : Type := α → Prop` 各自要求定义体的宇宙就是所声明的宇宙。把每个要求写成层级方程，并在该方程上对两个方向分别运行 `univ -leq l -than m`。Lean 会拒绝哪条声明，给出什么层级？
:::

::: exercise exr:univ-compute-hurkens {level=2 compute=true}
运行 `univ -hurkens 20000 -every 1000`。在开始时以及每经过千步时，报告项的大小。每次报告时，项的大小是否都在增加？输出结果对 λC 中的项说了什么，原因是什么？
:::

::: exercise exr:univ-lean-prop {level=2 lean=true}
检查 Lean 中的 `example : (∀ p : Prop, p → p) = (∀ p : Prop, p → p) := rfl` 和 `#check (∀ α : Type, α → α)`。解释为何第一条语句是 `Prop` 类型项之间的等式，而第二条语句的类型不在 `Type` 中。
:::

::: lean exr:univ-lean-prop
:::

::: exercise exr:univ-lean-lift {level=2 lean=true}
在 Lean 中，`example (α : Type) : Type 1 := α` 不成立。用 `ULift` 修正它，并证明 `∀ (p : Prop) (h₁ h₂ : p), h₁ = h₂`：一次用 `proof_irrel`，一次用 `rfl`。
:::

::: lean exr:univ-lean-lift
:::

::: exercise exr:univ-imax-prop-proof {level=3}
证明 @prop:univ-imax-prop。然后说明 $\mathrm{imax}$ 不满足结合律：找出自然数 $a$、$b$ 和 $c$，使 $\mathrm{imax}\,a\,(\mathrm{imax}\,b\,c) \ne \mathrm{imax}\,(\mathrm{imax}\,a\,b)\,c$。还要证明：对所有 $a$、$b$ 和 $c$，都有 $\mathrm{imax}\,a\,(\max\,b\,c) = \max\,(\mathrm{imax}\,a\,b)\,(\mathrm{imax}\,a\,c)$。
:::

::: exercise exr:univ-level-decidable-proof {level=3}
完整证明 @thm:univ-level-decidable。通过对 $l$ 归纳，说明在 $Z$ 情形下，@alg:univ-levels 的第 2 步形式在情形的每个赋值处都取 $l$ 的值。然后给出第 3 步失败时否定 $l \le m$ 的赋值。
:::

::: exercise exr:univ-subsingleton-proof {level=3}
证明 @thm:univ-subsingleton。然后说明对于 `h : a = a` 和 `x : C a`，传输 `h ▸ x` 按定义等于 `x`，并指出该证明所使用的两条规则。
:::

::: exercise exr:univ-hurkens-steps {level=3}
逐步跟随 @thm:univ-hurkens。检查 @eq:univ-sigma-tau 背后的四个 β 步骤，并给出 $\ell_1$ 中每个子项的类型。λU⁻ 的哪条规则给 $U$ 定类型？哪条规则给 $\mathcal{P}\mathcal{P}U \to U$ 定类型？
:::

::: exercise exr:univ-girard1972 {level=4 source=girard1972}
Girard 1972 年的论文在他的系统 U 中形式化了 Burali-Forti 悖论；该系统有 λU⁻ 的范畴、公理和规则，另加一条规则 $(\triangle, *)$。阅读论文中关于该悖论的部分，说明它展示的是哪个序小于自身。为什么 Hurkens 的项不需要规则 $(\triangle, *)$？
:::

::: exercise exr:univ-hurkens1995 {level=4 source=hurkens1995}
Hurkens 1995 年的论文构建了一个宇宙 $U$，带有满足一个方程的映射 $\sigma$ 和 $\tau$，然后证明又反驳了 $U$ 中某个点具有良基性。用集合记号写出这个方程，并说明 @eq:univ-hurkens-defs 中的各项直到 β 都满足它。
:::
