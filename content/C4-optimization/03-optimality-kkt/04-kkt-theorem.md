---
title: KKT 定理
---

可行域由函数给出，如@eq:kkt-problem所示，条件@thm:kkt-variational需用它们的梯度来表示。所用工具是第一章的Farkas引理。本节中$f$、$g_i$和$h_j$在$\mathbb{R}^n$上属于类$C^1$，$S$是可行域。

## 活动约束与线性化锥

::: definition def:kkt-active (活动约束)
设 $x \in S$。约束 $g_i(x) \le 0$在 $x$处是一个**活跃约束**，当且仅当 $g_i(x) = 0$，此时**活跃集**为 $\mathcal{A}(x) = \{ i : g_i(x) = 0 \}$。在 $x$处的*线性化锥*为
$$ \mathcal{F}(x) = \{ d : \langle \nabla g_i(x), d \rangle \le 0 \text{ for } i \in \mathcal{A}(x) , \ \langle \nabla h_j(x), d \rangle = 0 \text{ for all } j \} . $$
:::

::: lean def:kkt-active
:::

一个非活跃约束满足 $g_i(x) < 0$，由连续性可知，它在 $x$ 附近仍然成立，因此对 $S$ 的局部形状没有影响。线性化锥把每个活跃约束替换为它的切半空间。它是一个多面体锥，与 $T_S(x)$ 不同，它只由梯度算出。在开问题的角点 $(2, 1)$ 处，两个约束都活跃，且 $\mathcal{F}(2, 1) = \{ d : 4d_1 + 2d_2 \le 0 , \ d_2 \le 0 \}$，即 @fig:kkt-tangent-cone 的锥。

::: proposition prop:kkt-tangent-linearized (切向方向是线性化方向) {lean="none: the equality under LICQ needs the implicit function theorem in a form that Mathlib does not give directly"}
设 $x \in S$。则 $T_S(x) \subseteq \mathcal{F}(x)$。如果梯度 $\nabla g_i(x)$ 对于 $i \in \mathcal{A}(x)$ 和 $\nabla h_j(x)$ 对于所有 $j$ 线性无关，则 $T_S(x) = \mathcal{F}(x)$。
:::

::: proof
设 $d \in T_S(x)$，其中 $x_k = x + t_k d_k \in S$ 和 $d_k \to d$。对于 $i \in \mathcal{A}(x)$，
$$ 0 \ge g_i(x_k) = g_i(x) + t_k \langle \nabla g_i(x), d_k \rangle + o(t_k) = t_k \langle \nabla g_i(x), d_k \rangle + o(t_k) . $$
除以$t_k$，令$k \to \infty$趋于得$\langle \nabla g_i(x), d \rangle \le 0$。同样的论证对$h_j(x_k) = 0$成立可得$\langle \nabla h_j(x), d \rangle = 0$。因此得$d \in \mathcal{F}(x)$。第二个结论是@exr:kkt-licq-proof。已知$d \in \mathcal{F}(x)$，它通过@lem:lag-tangent-curves在$S$中构造速度为$d + \varepsilon u$的曲线，并让$\varepsilon \to 0$。
:::

包含关系可以是严格的。取约束条件$-y \le 0$和$y - x^3 \le 0$，使得$S$是区域$0 \le y \le x^3$中的@fig:kkt-cusp，以及点$(0, 0)$。两个约束都是活跃的，其梯度为$(0, -1)$和$(0, 1)$。因此$\mathcal{F}(0, 0)$是整个$x$轴。但$S$位于半平面$x \ge 0$内，而$T_S(0, 0)$仅是射线$\{ (s, 0) : s \ge 0 \}$。线性化丢失了尖点。

::: figure fig:kkt-cusp {fig=c4-kkt-cusp width=0.7}
可行域$0 \le y \le x^3$，以原点为尖点的阴影区域。两个活跃约束的梯度$(0, -1)$和$(0, 1)$分别指向下方和上方，因此它们的所有线性组合都位于$y$轴上。目标函数$f(x, y) = x$的向量$-\nabla f = (-1, 0)$指向左侧，位于其张成空间之外。
:::

## 约束资格条件

**约束资格条件**是在某点处对约束提出的条件，它使线性化足够忠实，从而保证乘子存在。它不涉及 $f$。最常用的两个约束资格条件如下。

::: definition def:kkt-licq (LICQ（线性独立约束条件）)
**线性无关约束资格**，或称 **LICQ**，在 $x \in S$ 处成立，当且仅当 $\nabla g_i(x)$ 对 $i \in \mathcal{A}(x)$ 和 $\nabla h_j(x)$ 对 $j = 1, \dots, p$ 的梯度线性无关。
:::

::: lean def:kkt-licq
:::

::: definition def:kkt-mfcq (MFCQ（Mangasarian–Fromovitz 约束规范）)
**Mangasarian-Fromovitz 约束资格条件**，或称 **MFCQ**，在 $x \in S$ 处成立，当且仅当梯度 $\nabla h_j(x)$ 线性无关，并且存在一个 $d$ 使得
$$ \langle \nabla g_i(x), d \rangle < 0 \text{ for } i \in \mathcal{A}(x) , \qquad \langle \nabla h_j(x), d \rangle = 0 \text{ for all } j . $$
:::

::: lean def:kkt-mfcq
:::

MFCQ 中的方向 $d$ 严格指向每个活跃的不等式约束内部，并沿等式约束方向。对于只有不等式的约束，MFCQ 要求不存在活跃梯度的线性组合 $\sum \lambda_i \nabla g_i(x) = 0$，满足 $\lambda \ge 0$ 且 $\lambda \ne 0$，这是戈尔丹定理（@cor:cvxs-gordan）给出的。在尖点处，$(0, -1) + (0, 1) = 0$，因此两个条件都不成立。在开问题的角点 $(2, 1)$ 处，梯度 $(4, 2)$ 和 $(0, 1)$ 线性无关，因此 LICQ 成立。

## 定理

::: theorem thm:kkt-licq (库奇-库恩-塔克定理) {lean="none: Mathlib has Lagrange multipliers only for equality constraints, with no sign result for inequality constraints"}
设$x^*$是@eq:kkt-problem在满足LICQ条件下的局部极小点，则存在唯一的$\lambda \in \mathbb{R}^m$和$\nu \in \mathbb{R}^p$，使得
$$ \begin{aligned} & \nabla f(x^*) + \textstyle\sum_{i=1}^m \lambda_i \nabla g_i(x^*) + \sum_{j=1}^p \nu_j \nabla h_j(x^*) = 0 , \\ & g_i(x^*) \le 0 , \quad h_j(x^*) = 0 , \quad \lambda_i \ge 0 , \quad \lambda_i \, g_i(x^*) = 0 \quad \text{for all } i, j . \end{aligned} $$ {#eq:kkt-conditions}
:::

::: proof
证明分为四个步骤。

1. *没有切向方向是下坡方向。* 由@thm:kkt-variational的第一部分，$\langle \nabla f(x^*), d \rangle \ge 0$ 对所有 $d \in T_S(x^*)$ 成立。
2. 切向方向是线性化的方向。由LICQ和@prop:kkt-tangent-linearized，得$T_S(x^*) = \mathcal{F}(x^*)$。因此，没有$d$满足$\langle \nabla g_i(x^*), d \rangle \le 0$对$i \in \mathcal{A}(x^*)$，满足$\langle \nabla h_j(x^*), d \rangle = 0$对所有$j$，且满足$\langle \nabla f(x^*), d \rangle < 0$。
3. *Farkas 引理。* 设 $A$ 是以 $-\nabla g_i(x^*)$（$i \in \mathcal{A}(x^*)$）、$-\nabla h_j(x^*)$（$\nabla h_j(x^*)$，对所有 $j$）为列的矩阵，并设 $b = \nabla f(x^*)$。系统 $A^{\mathsf T} d \ge 0$，$b^{\mathsf T} d < 0$ 就是第 2 步中的系统，它无解。由@thm:cvxs-farkas，另一个系统有解：存在数 $\lambda_i \ge 0$（$i \in \mathcal{A}(x^*)$）和 $\alpha_j, \beta_j \ge 0$，使得
$$ \nabla f(x^*) = - \textstyle\sum_{i \in \mathcal{A}(x^*)} \lambda_i \nabla g_i(x^*) - \sum_j (\alpha_j - \beta_j) \nabla h_j(x^*) . $$
4. *不活跃的约束。* 将$\nu_j = \alpha_j - \beta_j$和$\lambda_i = 0$代入$i \notin \mathcal{A}(x^*)$。则@eq:kkt-conditions的第一行成立。可行性成立，因为$x^* \in S$，且因为$g_i(x^*) = 0$或$\lambda_i = 0$而成立$\lambda_i g_i(x^*) = 0$。若两种$(\lambda, \nu)$的选择都可行，则它们的差值给出LICQ梯度的线性组合为零，因此该组合为零。
:::

::: definition def:kkt-point (KKT 点)
条件@eq:kkt-conditions是 KKT 条件。若某点 $x^*$ 使得某个 $(\lambda, \nu)$ 满足这些条件，则称它为**KKT 点**。数 $\lambda_i$ 和 $\nu_j$ 是它的乘子。最后一个条件 $\lambda_i g_i(x^*) = 0$ 是**互补松弛性**：对每个 $i$，要么约束是活跃的，要么它的乘子为零。
:::

::: lean def:kkt-point
:::

使用拉格朗日函数
$$ \mathcal{L}(x, \lambda, \nu) = f(x) + \sum_{i=1}^m \lambda_i g_i(x) + \sum_{j=1}^p \nu_j h_j(x) , $$ {#eq:kkt-lagrange-function}
@eq:kkt-conditions的第一行说$\nabla_x \mathcal{L}(x^*, \lambda, \nu) = 0$。对于仅含等式约束的情况，这便是N2（@thm:lagrange-several-constraints）的拉格朗日定理，只是乘子的符号相反。新增的部分是符号$\lambda_i \ge 0$和互补松弛性。该定理实现了N2第9.5节（@rem:lag-kkt）的承诺，并且只需满足$x^*$处的LICQ条件。

标牌上有图片。只有不等式约束时，该条件表示为$-\nabla f(x^*) = \sum_{i \in \mathcal{A}} \lambda_i \nabla g_i(x^*)$，其中$\lambda_i \ge 0$。因此$-\nabla f(x^*)$位于活跃约束的外法向量张成的锥内，如图@fig:kkt-gradient-cone所示。该锥就是线性化集合的法锥。若$-\nabla f(x^*)$在该锥之外，则Farkas引理会给出一个$\mathcal{F}(x^*)$中的方向，该方向是下降方向。在约束资格成立时，这样的方向与$S$相切。

::: figure fig:kkt-gradient-cone {fig=c4-kkt-gradient-cone width=0.7}
开口区域的角点$(2, 1)$。两个活跃约束的梯度$(4, 2)$和$(0, 1)$张成着色锥，而$-\nabla f = (1, 2)$位于该锥内，如$\frac14 (4, 2) + \frac32 (0, 1)$所示。
:::

乘子也衡量价格。把约束$g_i(x) \le 0$放宽为$g_i(x) \le \varepsilon$。若最优点随$\varepsilon$可微变化，且活跃集不变，则N2中@prop:lag-multiplier-rate的论证表明，最优值的变化率为$-\lambda_i$。在开口问题$\lambda = (\frac14, \frac32)$中，把切口放宽到$y \le 1 + \varepsilon$的价值，是把圆盘放宽到$x^2 + y^2 \le 5 + \varepsilon$的六倍，而@exr:kkt-price恰好验证了第一个变化率。非活跃约束的价格为$0$，这又是互补松弛性。

## 没有约束资格时

在尖点处，最小化$f(x, y) = x$。最优点是$(0, 0)$，而@eq:kkt-conditions需要$(1, 0) + \lambda_1 (0, -1) + \lambda_2 (0, 1) = 0$，这不可能。仍有一些结论成立，只是$f$的乘子可以为零。

::: theorem thm:kkt-fritz-john (Fritz John（弗里茨·约翰）条件) {lean="none: Mathlib has Lagrange multipliers only for equality constraints, with no sign result for inequality constraints"}
设$x^*$是@eq:kkt-problem的局部极小点。则存在$\lambda_0 \ge 0$、$\lambda \in \mathbb{R}^m$和$\nu \in \mathbb{R}^p$，不全为零，满足$\lambda \ge 0$、$\lambda_i g_i(x^*) = 0$对所有$i$成立，且
$$ \lambda_0 \nabla f(x^*) + \textstyle\sum_{i=1}^m \lambda_i \nabla g_i(x^*) + \sum_{j=1}^p \nu_j \nabla h_j(x^*) = 0 . $$
:::

::: proof
如果$\nabla h_j(x^*)$线性相关，则存在非零的$\nu$，满足$\sum_j \nu_j \nabla h_j(x^*) = 0$和$\lambda_0 = 0$，且$\lambda = 0$成立。假设它们线性无关。首先，不存在满足下式的$d$：
$$ \langle \nabla f(x^*), d \rangle < 0 , \qquad \langle \nabla g_i(x^*), d \rangle < 0 \text{ for } i \in \mathcal{A}(x^*) , \qquad \langle \nabla h_j(x^*), d \rangle = 0 \text{ for all } j . $$
事实上，对这样的$d \ne 0$，有$p < n$，而@lem:lag-tangent-curves给出$\{ h = 0 \}$中的一条$C^1$曲线$\gamma$，满足$\gamma(0) = x^*$和$\gamma'(0) = d$。当$p = 0$时，取$\gamma(t) = x^* + t d$。当$t > 0$足够小时，活跃的$g_i(\gamma(t)) = t \langle \nabla g_i(x^*), d \rangle + o(t)$为负，非活跃的仍为负，并且$f(\gamma(t)) < f(x^*)$。这与$x^*$的极小性矛盾。

设$V = \{ d : \langle \nabla h_j(x^*), d \rangle = 0 \text{ for all } j \}$，并设$P$是到$V$的正交投影。它是对称的，所以$\langle a, P d \rangle = \langle P a, d \rangle$，且对每个$d$有$P d \in V$。因此不存在$d \in \mathbb{R}^n$，使得对所有满足$i \in \mathcal{A}(x^*)$的$a = \nabla f(x^*)$和$a = \nabla g_i(x^*)$都有$\langle P a, d \rangle < 0$。由Gordan定理（@cor:cvxs-gordan）可知，存在$\lambda_0 \ge 0$和$\lambda_i \ge 0$（$i \in \mathcal{A}(x^*)$），不全为零，使得对$w = \lambda_0 \nabla f(x^*) + \sum_{i \in \mathcal{A}} \lambda_i \nabla g_i(x^*)$有$P w = 0$。于是$w$与$V$正交，所以它是$-\sum_j \nu_j \nabla h_j(x^*)$的组合。对非活跃的$i$，令$\lambda_i = 0$。
:::

@thm:kkt-fritz-john的条件就是**Fritz John条件**。如果$\lambda_0 > 0$，除以它便得到KKT条件。如果$\lambda_0 = 0$，这些条件对$f$没有给出任何信息。在尖点处，$\lambda_0 = 0$和$\lambda_1 = \lambda_2 = 1$是唯一的取法（至多相差一个因子）。约束资格正好排除了$\lambda_0 = 0$的情形。

::: proposition prop:kkt-mfcq (MFCQ保证乘子存在) {lean="none: the main part needs the KKT theorem under a constraint qualification, which Mathlib does not have"}
1. $x \in S$处满足LICQ，则$x$处满足MFCQ。
2. 若局部极小点$x^*$处满足MFCQ，则$x^*$是KKT点。
:::

::: proof
1. 由LICQ，以$\nabla g_i(x)$（$i \in \mathcal{A}(x)$）和$\nabla h_j(x)$为行的矩阵具有满行秩。因此，方程组$\langle \nabla g_i(x), d \rangle = -1$、$\langle \nabla h_j(x), d \rangle = 0$有解$d$，而这个$d$满足MFCQ。
2. 取@thm:kkt-fritz-john的乘子，并假设$\lambda_0 = 0$。用MFCQ的$d$与方程作内积。$\nu$的项为零，非活跃的$\lambda_i$也为零，所以$\sum_{i \in \mathcal{A}} \lambda_i \langle \nabla g_i(x^*), d \rangle = 0$。每一项都$\le 0$，所以每个$\lambda_i = 0$。于是$\sum_j \nu_j \nabla h_j(x^*) = 0$，再由线性无关得$\nu = 0$。所有乘子都为零，矛盾。所以$\lambda_0 > 0$。
:::

在MFCQ下，乘子不必唯一。对原点处的约束$-x \le 0$、$-y \le 0$和$-x - y \le 0$，三个梯度线性相关，所以LICQ不成立，但$d = (1, 1)$满足MFCQ（@exr:kkt-mfcq-not-licq）。

::: check chk:kkt-theorem
用KKT条件求解“最小化$x^2 + y^2$，满足$x + y \ge 2$”。先把约束写成$g(x, y) \le 0$。然后分别讨论$\lambda = 0$的情形和约束为活跃的情形。
:::
