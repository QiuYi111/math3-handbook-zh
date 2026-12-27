---
title: Fatou引理
---

当一个序列不收敛时，我们仍可以询问其下极限的积分与其积分之间的关系。@fig:mct-fatou展示了一个在两个正方形之间跳跃的序列：$f_n = \mathbf{1}_{[0, 1]}$适用于奇数$n$，$f_n = \mathbf{1}_{[1, 2]}$适用于偶数$n$。

::: figure fig:mct-fatou {fig=n6-mct-fatou width=0.85}
函数$f_n$在$\mathbf{1}_{[0, 1]}$（左方）和$\mathbf{1}_{[1, 2]}$（右方）之间交替。每个函数都有整数$1$。其下限$\liminf_n f_n$仅在点$1$（该点为两个方形的交点）处等于$1$，其余地方为$0$，因此其积分值为$0$。
:::

每一项$\int f_n = 1$。在点$x \ne 1$处，序列$f_n(x)$取值$0$无限次，因此$\liminf_n f_n(x) = 0$，且$\int \liminf_n f_n = 0 < 1 = \liminf_n \int f_n$。

## 引理

::: theorem thm:mct-fatou (Fatou引理)
设$f_1, f_2, \dots$为可测函数$X \to [0, \infty]$。则
$$ \int \liminf_{n \to \infty} f_n \, d\mu \le \liminf_{n \to \infty} \int f_n \, d\mu . $$ {#eq:mct-fatou}
:::

这个不等式是**Fatou引理**。它不需要收敛：对每一列序列，极限下确界都存在。

::: proof
放入$g_k = \inf_{n \ge k} f_n$。这些可被@thm:mfn-limits测量，并趋于$\liminf_n f_n$。对每一个$n \ge k$，都有$g_k \le f_n$，所以$\int g_k \le \int f_n$，因而$\int g_k \le \inf_{n \ge k} \int f_n$。由@thm:mct-monotone，
$$ \int \liminf_n f_n = \lim_k \int g_k \le \lim_k \inf_{n \ge k} \int f_n = \liminf_n \int f_n . $$
:::

用文字表述：在极限情况下，质量可以减少，但不能增加。三个序列@sec:mct-escape给出严格的不等式，$0 < 1$，序列@fig:mct-fatou也给出严格的不等式，且该序列甚至不收敛。

## 两种用途

这个引理常以这种形式使用。

::: corollary cor:mct-fatou-bound
设$f_n \ge 0$和$f$可测，且$f_n \to f$几乎处处成立，且$\int f_n \le C$对所有$n$成立。则$\int f \le C$。
:::

::: proof
几乎处处$f = \liminf_n f_n$，所以$\int f = \int \liminf_n f_n \le \liminf_n \int f_n \le C$由@prop:lint-zero-ae和@thm:mct-fatou。
:::

例如，概率密度在几乎处处的极限是$f_n$在$\mathbb{R}$上具有$\int f \le 1$。它可能更小：密度$\frac1n \mathbf{1}_{[0, n]}$趋于$0$。

这个不等式无法反转，且条件$f_n \ge 0$不能被省略。对于$f_n = -t_n = -n \mathbf{1}_{(0, 1/n)}$，我们有$\liminf_n f_n = 0$，但没有$\int f_n = -1$，因此$\int \liminf_n f_n = 0 > -1$。而对于尖峰$t_n$本身，有$\int \limsup_n t_n = 0 < 1 = \limsup_n \int t_n$。失去的质量无法通过$\limsup$恢复。

::: check chk:mct-fatou
1. 设$f_n = \mathbf{1}_{[0, 1]}$当$n$为偶数时，设$f_n = 2 \cdot \mathbf{1}_{[0, 1/2]}$当$n$为奇数时。计算@eq:mct-fatou两边的值。
2. 在证明中，为何$g_k$是可测的，即使$f_n$不收敛？
3. 给出一个序列$f_n \ge 0$，它在每一点都收敛于$0$，且具有$\int f_n = n$。
:::
