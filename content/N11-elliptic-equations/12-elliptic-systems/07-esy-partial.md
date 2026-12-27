---
title: 几乎处处正则
---

## 标度后的能量

设$u \in H^1(U; \mathbb{R}^N)$和$B_r(x) \subset U$。我们通过小球来测量能量。
$$ E(x, r) = r^{2 - n} \int_{B_r(x)} |\nabla u|^2 \, dy . $$ {#eq:esy-scaled-energy}
这个数值与长度单位无关：对于$v(y) = u(x + ry)$它等于$\int_{B_1} |\nabla v|^2 \, dy$。由庞加莱不等式可知，它界定了$u - u_{x,r}$的均方值，其中$u_{x,r}$是$u$在$B_r(x)$上的平均值：
$$ \frac{1}{|B_r|} \int_{B_r(x)} |u - u_{x,r}|^2 \, dy \le C_P \, E(x, r) , \qquad C_P = C_P(n) . $$ {#eq:esy-poincare}
对于刺猬 $E(0, r) = 8\pi$ 对所有 $r$ 成立。在其他所有点上 $E(x, r) \to 0$。这就是一般情形。如果 $E(x, r)$ 对某个半径很小，那么它会像半径的幂一样趋近于 $0$，并且只能在一小部分区域远离 $0$。

本节中$A(x, z)$依赖于$x \in U$和$z \in \mathbb{R}^N$。我们假设满足带有$a_0$的Legendre条件，有界性$a_1$，且系数在$U \times \mathbb{R}^N$上一致连续。则存在一个递增的凹函数$\chi \colon [0, \infty) \to [0, 2 a_1]$，其在$t \to 0$处取值为$\chi(t) \to 0$。
$$ |A(x, z) - A(y, w)| \le \chi \big( |x - y|^2 + |z - w|^2 \big) . $$ {#eq:esy-modulus}
为了求得它，设$\chi_0(t)$为所有满足$|x - y|^2 + |z - w|^2 \le t$的点对左侧部分的上确界。它会增大，至多为$2 a_1$，当$t \to 0$时趋近于$0$。设$\chi$为所有满足$\alpha, \beta \ge 0$且位于$\chi_0$之上的函数$\alpha + \beta t$的下确界。若$\chi_0 \le \alpha$在$[0, \delta]$上成立，则$\alpha + \frac{2 a_1}{\delta} t$是其中之一。因此$\chi(t) \to 0$。

## 小能量就足够了

::: lemma lem:esy-meyers (系统中的更高可积性)
设函数$A$在$B_R$上可测，满足Legendre条件及常数$a_0$、$a_1$。存在仅依赖于$n$、$N$、$a_0$和$a_1$的常数$p > 2$与$C$，使得对每个在$B_R$内的弱解$u \in H^1(B_R; \mathbb{R}^N)$ of $\operatorname{div}(A \nabla u) = 0$，有
$$ \Big( \frac{1}{|B_{R/2}|} \int_{B_{R/2}} |\nabla u|^p \, dx \Big)^{1/p} \le C \Big( \frac{1}{|B_R|} \int_{B_R} |\nabla u|^2 \, dx \Big)^{1/2} . $$ {#eq:esy-meyers}
:::

::: proof
至于@thm:ecz-meyers，我们可以取$R = 1$。对于球$B_{2r}(x) \subset B_1$，使用@lem:esy-caccioppoli(a)，其中$m$是$u$在$B_{2r}(x)$上的平均值。然后对每个分量应用@cor:esm-sobolev-poincare，条件为$s = \frac{2n}{n+2}$。结果得到反霍尔德不等式@eq:ecz-meyers-reverse，其中$f = 0$；而@lem:ecz-gehring对于$g = |\nabla u|^s$、$q = \frac2s$和$h = 0$给出结论。
:::

::: lemma lem:esy-small-energy (小能量衰减)
设$A(x, z)$如上所述，设$u \in H^1(U; \mathbb{R}^N)$为$\operatorname{div}(A(x, u) \nabla u) = 0$在$U$中的弱解，且设$0 < \gamma < 1$。存在仅依赖于$n$、$N$、$a_0$、$a_1$、$\chi$和$\gamma$的$\varepsilon > 0$、$R_0 \in (0, 1]$和$C$，具有如下性质：若$B_R(x_0) \subset U$、$R \le R_0$和$E(x_0, R) \le \varepsilon$，则
$$ E(x_0, r) \le C \Big( \frac rR \Big)^{2\gamma} E(x_0, R) \qquad \text{for } 0 < r \le R . $$ {#eq:esy-small-energy}
:::

*计划。* 在$x_0$和$u$的平均值处固定系数。误差仅出现在$u$远离其平均值的地方，而由@eq:esy-poincare可知，这种情况仅发生在球体的小部分区域。一个平方可积函数仍可能将全部能量集中在该区域。但$|\nabla u|$在$L^p$中与$p > 2$相关，这排除了这种可能性。

::: proof
所有球的中心都是$x_0$和$E(r) = E(x_0, r)$。系数$\tilde A(x) = A(x, u(x))$是可测的。设$m$为$u$在$B_R$上的平均值，且设$A_0 = A(x_0, m)$。则$-\operatorname{div}(A_0 \nabla u) = -\operatorname{div} F$满足$F = (A_0 - \tilde A) \nabla u$。

*误差。* 设 $g(x) = |x - x_0|^2 + |u(x) - m|^2$。由 @eq:esy-modulus $|F| \le \chi(g) |\nabla u|$。取 $p$ 减去 @lem:esy-meyers。由指数为 $\frac p2$ 和 $\frac{p}{p-2}$ 的霍尔德不等式
$$ \int_{B_{R/2}} |F|^2 \, dx \le \Big( \int_{B_{R/2}} |\nabla u|^p \, dx \Big)^{\frac2p} \Big( \int_{B_{R/2}} \chi(g)^{\frac{2p}{p-2}} \, dx \Big)^{\frac{p-2}{p}} . $$
由@eq:esy-meyers可知，第一个因子至多为$C R^{n (\frac2p - 1)} \int_{B_R} |\nabla u|^2 \, dx$。在第二个因子$\chi^{\frac{2p}{p-2}} \le C \chi$中，因为$\chi \le 2 a_1$且指数大于$1$。函数$\chi$是凹函数且在$x \ne x_0$上满足$g > 0$。由詹森不等式（@prop:lsp-jensen）对$-\chi$，并结合@eq:esy-poincare。
$$ \frac{1}{|B_R|} \int_{B_R} \chi(g) \, dx \le \chi \Big( \frac{1}{|B_R|} \int_{B_R} g \, dx \Big) \le \chi \big( R^2 + C_P E(R) \big) . $$
$R$的幂次相互抵消。对于$\kappa = \chi \big( R^2 + C_P E(R) \big)^{\frac{p-2}{p}}$我们有
$$ \int_{B_{R/2}} |F|^2 \, dx \le C \kappa \int_{B_R} |\nabla u|^2 \, dx . $$ {#eq:esy-small-error}
一步。由@eq:esy-comparison-size在$B_{R/2}$和@eq:esy-small-error上可知存在常数$K \ge 1$，使得
$$ \int_{B_r} |\nabla u|^2 \, dx \le K \Big( \Big( \frac rR \Big)^n + \kappa \Big) \int_{B_R} |\nabla u|^2 \, dx \qquad \text{for } r \le R . $$
对于$r > \frac R2$，若$K \ge 2^n$成立，则显然成立。乘以$r^{2-n}$，其中$r = \tau R$：$E(\tau R) \le K ( \tau^2 + \tau^{2-n} \kappa ) \, E(R)$。选取第一个$\tau \in (0, \frac12)$满足$2K \tau^2 \le \tau^{2\gamma}$。这可行是因为$\gamma < 1$。然后选取$\varepsilon$和$R_0$，使其足够小，使得$\chi(R_0^2 + C_P \varepsilon)^{\frac{p-2}{p}} \le \tau^n$成立。现在$E(R) \le \varepsilon$和$R \le R_0$意味着
$$ E(\tau R) \le 2 K \tau^2 E(R) \le \tau^{2\gamma} E(R) . $$
*所有半径。* 右边再次至多为$\varepsilon$。因此，我们可以对$\tau R$、$\tau^2 R$等重复这一步，进而得到$E(\tau^k R) \le \tau^{2\gamma k} E(R)$。对于$\tau^{k+1} R < r \le \tau^k R$，我们有$E(r) \le \tau^{2 - n} E(\tau^k R) \le \tau^{2 - n - 2\gamma} (\frac rR)^{2\gamma} E(R)$。
:::

## 高密度的集合

::: lemma lem:esy-density-set (高密度的集合)
设$g \in L^1(U)$非负且$0 \le s < n$。则
$$ S = \Big\{ x \in U : \limsup_{r \to 0} \, r^{-s} \int_{B_r(x)} g \, dy > 0 \Big\} \qquad \text{satisfies} \quad \mathcal{H}^s(S) = 0 . $$ {#eq:esy-density-set}
:::

这里$\mathcal{H}^s$是N6的豪斯多夫测度。对于$s = 0$，集合$S$为空集。

::: proof
将$g$由$0$扩展至$\mathbb{R}^n$。对于$\eta > 0$，设$S_\eta$为上界高于$\eta$的点的集合。根据勒贝格定理（@thm:ldiff-lebesgue-differentiation），对几乎所有的$x$，当$r$充分小时，积分至多为$C_x r^n$。由于$s < n$，这些点不在$S$中。因此$|S_\eta| = 0$。

设 $\delta, \kappa > 0$。由于 $|S_\eta| = 0$，存在一个开集 $V$，满足 $S_\eta \subset V \subset U$ 和 $\int_V g \, dx < \kappa$。对每个 $x \in S_\eta$，存在一个球 $B_r(x) \subset V$，满足 $10 r \le \delta$ 和 $\int_{B_r(x)} g \, dy > \eta r^s$。由 Vitali 引理（@thm:ldiff-vitali-lemma的第2部分）可知，其中可数多个球 $B_{r_k}(x_k)$是互不相交的，而这些球 $B_{5 r_k}(x_k)$覆盖了 $S_\eta$。所以
$$ \mathcal{H}^s_\delta(S_\eta) \le \sum_k (10 r_k)^s \le \frac{10^s}{\eta} \sum_k \int_{B_{r_k}(x_k)} g \, dy \le \frac{10^s}{\eta} \int_V g \, dy \le \frac{10^s \kappa}{\eta} . $$
设 $\kappa \to 0$，然后 $\delta \to 0$：$\mathcal{H}^s(S_\eta) = 0$。集合 $S$是集合 $S_{1/j}$、$j = 1, 2, \dots$的并集。
:::

## 定理

::: theorem thm:esy-partial (部分正则性)
设$U \subset \mathbb{R}^n$为开集。设$A(x, z)$满足Legendre条件，其中常数为$a_0$，并设其系数在$U \times \mathbb{R}^N$上有界且一致连续。设$u \in H^1(U; \mathbb{R}^N)$是$\operatorname{div}(A(x, u) \nabla u) = 0$在$U$中的弱解，且
$$ S = \Big\{ x \in U : \limsup_{r \to 0} \, r^{2 - n} \int_{B_r(x)} |\nabla u|^2 \, dy > 0 \Big\} . $$ {#eq:esy-singular-set}
则$S$在$U$中是闭集，并且$\mathcal{H}^{n-2}(S) = 0$。在某零测集上改变之后，$u$在$U \setminus S$的每个紧子集上都是Hölder连续的，指数为任意$\gamma < 1$。
:::

::: proof
*大小。* 这就是@lem:esy-density-set，其中取$g = |\nabla u|^2$和$s = n - 2$。

*其余部分。* 设$x_0 \in U \setminus S$和$0 < \gamma < 1$，从@lem:esy-small-energy中取$\varepsilon$和$R_0$。由于$E(x_0, r) \to 0$，存在$R \le R_0$，使得$\bar B_R(x_0) \subset U$且$E(x_0, R) < \varepsilon$。对固定的$R$，由@thm:mct-dominated可知，$|\nabla u|^2$在$B_R(y)$上的积分关于$y$连续。因此存在$\rho > 0$，使得对所有$y \in B_\rho(x_0)$，$B_R(y) \subset U$且$E(y, R) < \varepsilon$。该引理给出
$$ E(y, r) \le C \varepsilon \Big( \frac rR \Big)^{2\gamma} \qquad \text{for all } y \in B_\rho(x_0) , \ 0 < r \le R . $$
特别地，$B_\rho(x_0)$中任何一点都不在$S$中，因此$S$在$U$中是闭集。由@eq:esy-poincare
$$ \int_{B_r(y)} |u - u_{y,r}|^2 \, dx \le \omega_n r^n \, C_P \, E(y, r) \le C \varepsilon R^{-2\gamma} \, r^{n + 2\gamma} . $$
对每个分量而言，这是@thm:esc-campanato的假设，其中$V = B_\rho(x_0)$。因此$u$在$x_0$附近以指数$\gamma$Hölder连续。$U \setminus S$的任一紧子集能被有限多个这样的球覆盖。
:::

这种结果称为**部分正则性**：解在一个小的闭集之外是正则的。集合$S$是$u$的**奇点集**。它也是所有这样的点组成的集合：这些点没有邻域使$u$在其中连续。事实上，若$u$在$x$附近连续，则@lem:esy-caccioppoli(a)取$m = u(x)$可给出$E(x, r) \le C \sup_{B_{2r}(x)} |u - u(x)|^2 \to 0$。@fig:esy-density比较了正则点与奇点。

::: figure fig:esy-density {fig=n11-esy-density width=0.95}
$n = 3$的对数坐标轴上的缩放能量。(a) 刺猬$\frac{x}{|x|}$：在奇点$E(0, r) = 8\pi$处，对所有$r$成立；而在$x$处（其中$|x| = 1$），它按$r^2$下降。(b) De Giorgi场$x |x|^{-\gamma}$在$0$处：这里$E(0, r) = 34.86 \, r^{2 - 2\gamma}$按$r \to 0$增长。
:::

对于刺猬，$S = \{0\}$，并且当$n \ge 3$时$\mathcal{H}^{n-2}(\{0\}) = 0$。De Giorgi场也有$S = \{0\}$，但该定理不涵盖它的方程组，因为$A(x)$不连续。对于系数连续的线性方程组，$g$中没有$u$项，$\kappa$的小仅仅关于$R$，而$S$为空。

::: remark rem:esy-partial-better (进一步的结果)
1. 若$u$有界，则只需$A$在$\bar U \times \mathbb{R}^N$上连续，且$U$有界。$|z|$很大时$A$的取值不起作用。
2. 若系数关于$x$和$z$Hölder连续，则$A(x, u(x))$在$U \setminus S$的紧子集上Hölder连续。由@thm:esy-linear，$\nabla u$在该处Hölder连续。若$A$光滑，则$u$在$U \setminus S$中光滑，可逐步推出。
3. 这个集合比定理所得的要小一些。对@lem:esy-meyers中满足$p$的情形，Hölder不等式给出$E(x, r) \le C \big( r^{p - n} \int_{B_r(x)} |\nabla u|^p \, dy \big)^{2/p}$，而$|\nabla u|^p$在紧子集上可积。若$p < n$，则由@lem:esy-density-set得$\mathcal{H}^{n-p}(S) = 0$。若$p \ge n$，则$S$为空集。
:::

::: check chk:esy-partial
1. 设 $n = 3$。$S$ 能否是一条长度为 $1$ 的曲线？能否是一个维度为 $\frac12$ 的康托集？
2. 在常数矩阵$M$的情形下，对$u(x) = Mx$计算$E(0, r)$。
3. @lem:esy-small-energy的证明在哪里用到了$p > 2$？
4. 为何需要在$z$中使用$A$的均匀连续性，而不仅仅是一般连续性？
:::
