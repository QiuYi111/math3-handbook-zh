---
title: 练习
---

::: exercise exr:ahier-place {level=1}
把每一个集合尽可能放到层次中较低的位置。

1. 质数的集合。
2. 由所有满足“$W_e$是无限集”的$e$组成的集合。
3. 由所有满足$\varphi_e(0) = 7$的$e$组成的集合。
:::

::: exercise exr:ahier-one-quantifier {level=1}
设$R$是可判定的。用一个量词写出$\forall x \, \forall y \, R(x, y, z)$。尽可能少地使用量词写出$\exists x \, \forall y \, \forall z \, \exists w \, R(x, y, z, w)$，并注明其层级。
:::

::: exercise exr:ahier-sigma-two {level=1}
每个$\Sigma_1$集合都是$\Sigma_2$的吗？每个$\Sigma_2$集合都是$\Sigma_1$的吗？
:::

::: exercise exr:ahier-both {level=1}
编写一个预言程序，当$x \in A$和$x + 1 \in A$成立时输出$1$，否则输出$0$。
:::

::: exercise exr:ahier-rec {level=2}
利用@thm:cenum-complement证明：$\{ e : W_e \text{ is decidable} \}$是$\Sigma_3$。
:::

::: exercise exr:ahier-eq {level=2}
设$\mathrm{Eq} = \{ \pi(a, b) : \varphi_a = \varphi_b \}$如第7章中那样。利用$\mathrm{Tot} \le_m \mathrm{Eq}$证明$\mathrm{Eq}$是$\Pi_2$-完备的。
:::

::: exercise exr:ahier-empty {level=2}
证明 $E = \{ e : W_e = \emptyset \}$ 是 $\Pi_1$-完备的。
:::

::: exercise exr:ahier-delta-two {level=2}
设$A = \{ 2x : x \in K \} \cup \{ 2x + 1 : x \notin K \}$。证明$A$是$\Delta_2$，并且$A$既不是可枚举的，也不是余可枚举的。
:::

::: exercise exr:ahier-once {level=2}
证明$A$是可枚举的，当且仅当存在一个全计算可实现的$g$，满足$g(x, 0) = 0$，$\chi_A(x) = \lim_s g(x, s)$，且对每个$x$，在$s$中最多只改变一次$g(x, s)$。
:::

::: exercise exr:ahier-pairs-jump {level=2}
设 $A'_0 = \{ \pi(e, x) : \varphi^A_e(x) \downarrow \}$。证明 $A' \le_1 A'_0$ 和 $A'_0 \le_1 A'$，如 @prop:rice-k-k0 所示。
:::

::: exercise exr:ahier-tot-jump {level=2}
证明 $\mathrm{Tot} \equiv_T \emptyset''$。
:::

::: exercise exr:ahier-two-changes {level=3}
证明$A$有猜测$g$，如@exr:ahier-once所述，但对每个$x$最多改动两次，当且仅当$A = C \setminus D$对 c.e. 集$C$和$D$成立。证明这样的$A$是$\Delta_2$。
:::

::: exercise exr:ahier-low {level=3}
一个集合$A$是低的，如果$A' \le_T \emptyset'$。证明每一个可判定集合都是低的，每一个低集合都是$\Delta_2$，且$\emptyset'$不是低的。
:::

::: exercise exr:ahier-limit-direct {level=3}
不用波斯特定理证明@thm:ahier-limit中的$3 \Rightarrow 2$：已知对$A$的猜测$g$，借助谕示$K$计算$\chi_A$。依次向$K$提出$s = 0, 1, 2, \dots$的$\Sigma_1$问题。
:::

::: exercise exr:ahier-kleene1943 {level=4 source=kleene1943}
克林的方法不用谕示。对每个$n \ge 1$，找到一个$\Sigma_n$关系$U_n(e, x)$，使得每个$\Sigma_n$集都是某个$e$的$\{ x : U_n(e, x) \}$。用$\{ x : \neg U_n(x, x) \}$证明$\Sigma_n \neq \Pi_n$。
:::

::: exercise exr:ahier-shoenfield1959 {level=4 source=shoenfield1959}
肖恩菲尔德极限引理：证明 $A \le_T B'$ 当且仅当存在一个关于 $B$ 可计算的全函数 $g$，使得 $\chi_A(x) = \lim_s g(x, s)$ 成立。由此推得 $A \le_T \emptyset''$ 当且仅当存在一个关于 $h$ 可计算的全函数 $\chi_A(x) = \lim_s \lim_t h(x, s, t)$。
:::

::: exercise exr:ahier-compute {level=2 compute=true}
使用 Go 包 `examples/F5/hier`。

1. 运行 `KStats(500, 100000)`。有多少次对 $K$ 的猜测达到 $1$，有多少次发生变化，最后一次变化发生在何时？
2. 哪个程序做出最后一次修改？解释它的停止时间。
3. 运行`GuessTot`于$P_{1298}$上，持续$s \le 60$步；运行`Three`于$s \le 20$上。统计猜测值为$1$的阶段，以及变化量`Changes`。
:::

::: exercise exr:ahier-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，利用`ComputablePred.halting_problem_re`和`ComputablePred.halting_problem`证明：代码`c : Nat.Partrec.Code`满足`(c.eval 0).Dom`时构成一个 c.e. 集，且该集合不可计算。这个集合在层级中位于何处？
:::

::: lean exr:ahier-lean
:::
