---
title: 对功率谱进行因式分解
---

我们想要一个有限长度的滤波器，使其平方增益为$R(\omega) = 5 + 4\cos\omega$。尝试两个抽头，$H(z) = h_0 + h_1/z$，其中系数是实数。则$|H(e^{i\omega})|^2 = h_0^2 + h_1^2 + 2h_0h_1\cos\omega$，所以需要$h_0^2 + h_1^2 = 5$和$h_0h_1 = 2$。解是$(2, 1)$和$(1, 2)$，以及它们同时取相反符号的两组解。是否总有解？哪一个解最好？

## 费耶尔–里斯定理

::: theorem thm:ztrf-fejer-riesz (费耶尔–里斯定理) {lean="none: Mathlib has no Fejer-Riesz theorem for nonnegative trigonometric polynomials"}
设$R(\omega) = \sum_{k=-M}^{M} r_k e^{-ik\omega}$是三角多项式，对所有实数$\omega$有$R(\omega) \ge 0$，且$r_M \ne 0$。

（a）存在关于$\frac1z$的多项式$H(z) = \sum_{k=0}^{M} h_k z^{-k}$，满足$h_0 \ne 0$和$h_M \ne 0$，使得对所有$\omega$都有$R(\omega) = |H(e^{i\omega})|^2$。

（b）可以选取$H$，使其所有零点都在闭单位圆盘$|z| \le 1$内。这个$H$在相差一个模为$1$的常数因子下是唯一的。

（c）如果所有$r_k$都是实数，则（b）中的$H$可以选为实抽头，此时除符号外唯一。
:::

当$r_M = 0$时应用**费耶尔–里斯定理**：设$M$是满足$r_M \ne 0$的最大指标。当$R = 0$时，该因子为$H = 0$。

::: proof
将$R$看作关于$z = e^{i\omega}$的多项式，说明其零点成对出现，并把每对中的一个零点给$H$。

*成对的零点。* 因为$R$是实数，所以$r_{-k} = \bar r_k$。多项式$G(z) = \sum_{k=-M}^{M} r_k z^{M-k}$的次数是$2M$，且$G(0) = r_M \ne 0$。在单位圆上，$G(e^{i\omega}) = e^{iM\omega} R(\omega)$。由关系$r_{-k} = \bar r_k$得$z^{2M}\, \overline{G(1/\bar z)} = G(z)$。因此，若$\zeta$是零点，则点$1/\bar\zeta$也是同阶零点。当$|\zeta| \ne 1$时，这两个点一个是零点，一个在圆内，一个在圆外。

*单位圆上的零点是偶数阶的。* 设$\zeta = e^{i\omega_1}$是$m$阶零点。则$R(\omega) = (\omega - \omega_1)^m g(\omega)$，其中$g$连续，且$g(\omega_1) \ne 0$，因为$\frac{e^{i\omega} - e^{i\omega_1}}{\omega - \omega_1}$的极限是$i\zeta \ne 0$。若$m$是奇数，则$g(\omega) = R(\omega) (\omega - \omega_1)^{-m}$在$\omega_1$右侧为$\ge 0$，左侧为$\le 0$。所以$g(\omega_1) = 0$，矛盾。

*因子。* 取$G$在开圆盘内的所有零点，各算其阶数；圆上的每个零点算其阶数的一半。这样共得到$M$个数$\zeta_1, \dots, \zeta_M$，且没有一个是$0$。$G$的所有零点就是$\zeta_i$和$1/\bar\zeta_i$，首项系数为$r_{-M} = \bar r_M$。当$|z| = 1$时，有$|z - 1/\bar\zeta| = |\bar\zeta z - 1| / |\zeta| = |z - \zeta| / |\zeta|$。因此
$$ R(\omega) = |G(e^{i\omega})| = c^2 \prod_{i=1}^{M} |e^{i\omega} - \zeta_i|^2 , \qquad c^2 = \frac{|r_M|}{\prod_i |\zeta_i|} , $$
且$H(z) = c \prod_i (1 - \zeta_i/z)$就是（a）和（b）中的因子。

唯一性。设$H$为（a）中的任意因子。恒等式$z^{-M} G(z) = H(z)\, \overline{H(1/\bar z)}$在单位圆上成立。两边在$z \ne 0$上全纯，因此在整个平面上成立。故$H$的零点及其镜像点是$G$的零点。若$H$的所有零点都在闭盘内，则它们就是$\zeta_i$。常数仅相差模$1$的因子，由$R$确定。

（c）对于实数$r_k$，$\zeta_i$及其阶在共轭变换下不变。因此该乘积具有实系数。
:::

从每一对圆上的点中，我们可以任取一个点。如果$2M$个零点不同且在圆外，则有$2^M$个因式，至模长为$1$的常数倍（@fig:ztrf-factor）。

::: figure fig:ztrf-factor {fig=c6-ztrf-factor width=1}
$H(z) = (1 - 0.5/z)(1 - 0.8/z + 0.64/z^2)$ 的 $R(\omega) = |H(e^{i\omega})|^2$ 因子。 (a) $G$ 的六个零点。连接每个零点与其镜像点，因子取位于内部的零点（填充）。(b) $R(\omega)$。 (c) 该增益下四个实滤波器前几级的能量。实线：所有零点在内部。其余三条曲线在最后一级之前均低于它。
:::

::: example ex:ztrf-factor ($5 + 4\cos\omega$的因素)
这里 $r_0 = 5$ 和 $r_1 = r_{-1} = 2$，所以 $G(z) = 2z^2 + 5z + 2 = 2(z + \frac12)(z + 2)$。零点 $-\frac12$ 和 $-2$ 是一对。选择 $\zeta_1 = -\frac12$ 得到 $c^2 = 4$ 和 $H(z) = 2(1 + \frac{1}{2z}) = 2 + \frac1z$。选择 $-2$ 得到 $1 + \frac2z$。
:::

::: algorithm alg:ztrf-spectral-factor (正幂谱的因子)
1. 实数 $r_0, \dots, r_M$ 满足 $r_M \ne 0$ 和 $r_0 + 2\sum_{k \ge 1} r_k \cos k\omega > 0$，对所有 $\omega$ 成立。
2. 求 $G(z) = \sum_{k=-M}^{M} r_{|k|} z^{M-k}$ 的 $2M$ 个根。
3. 展开$\prod_i (1 - \zeta_i/z)$，在$M$根号下乘以$|\zeta_i| < 1$。
4. 将阀门乘以一个常数，使得 $\sum_k h_k^2 = r_0$。
5. 出水口 $h_0, \dots, h_M$。
:::

第4步利用$R$在一个周期内的平均值为$r_0$，以及$|H(e^{i\omega})|^2$的平均值为$\sum_k |h_k|^2$。第3步需要$R > 0$。取整将圆上的重根分裂为两个距离约为$10^{-8}$的根，此后选择半边就不再安全了。

## 能量最早的滤波器

::: definition def:ztrf-minimum-phase (最小相位)
一个有限滤波器$H(z) = \sum_{k=0}^{M} h_k z^{-k}$带有$h_0 \ne 0$被称为**最小相位**，当且仅当它的所有零点位于闭单位圆盘$|z| \le 1$内。
:::

::: lean def:ztrf-minimum-phase
:::

根据该定理，有限滤波器的每一增益都属于某一最小相位滤波器，至多相差一个模常数 $1$。若没有零点位于圆上，则 $\frac1H$ 的极点位于内部，因此 $H$ 具有因果且稳定的逆滤波器。回声 $1 + az^{-D}$ 在 $|a| \le 1$ 下具有最小相位。

::: proposition prop:ztrf-energy-delay (最早的能量) {lean="none: the partial energies of a minimum-phase filter need the all-pass factors of the zeros outside the disc and their effect on partial sums, which have no short proof from Mathlib"}
设$H$具有最小相位，其抽头为$h_0, \dots, h_M$。设$g_0, \dots, g_M$为一个具有相同增益的滤波器的抽头，对所有$\omega$有$|\hat g(\omega)| = |\hat h(\omega)|$。则
$$ \sum_{k=0}^{n} |g_k|^2 \le \sum_{k=0}^{n} |h_k|^2 \qquad (0 \le n \le M) , $$ {#eq:ztrf-energy}
当且仅当$n = M$时取等。特别地，$|g_0| \le |h_0|$。
:::

::: proof
对于$n = M$，两边都是平方增益的平均值。其余部分可由一步推导得出，即@exr:ztrf-energy：当盘内一个零点$\zeta$被其镜像所替代，也就是$H = (1 - \zeta/z) F$变为$\tilde H = (z^{-1} - \bar\zeta) F$时，
$$ \sum_{k=0}^{n} |h_k|^2 - \sum_{k=0}^{n} |\tilde h_k|^2 = (1 - |\zeta|^2)\, |f_n|^2 \ge 0 , $$ {#eq:ztrf-energy-step}
其中$f_n$是$F$的抽头。其他零点可能位于任何位置。

现在设$G$为一个具有相同增益的滤波器。写出$G(z) = z^{-l} G_1(z)$，其中$G_1$的第一个抽头不等于$0$。因子$z^{-l}$仅降低部分和，因此可取$G = G_1$。由@thm:ztrf-fejer-riesz的唯一性部分可知，$G$的零点就是$H$的零点，其中一些位于单位圆内的零点被其镜像所替代。经过有限步数的@eq:ztrf-energy-step，这些步骤保持增益，可从$H$变换到$G$，最多相差一个模为$1$的常数。
:::

对$5 + 4\cos\omega$，部分和分别是：在$(2, 1)$处为$4, 5$，在$(1, 2)$处为$1, 5$。图中抽头$(1, -1.3, 1.04, -0.32)$在前两个抽头中储存了能量的$69$%。把全部零点镜像后，抽头顺序颠倒，前两个抽头储存能量的$31$%。由于@prop:ztrf-all-pass[(c)] 中的全通因子，每镜像一个零点，延迟就会增加；这就是该名称的由来。

第七章需要具有指定平方增益及在$-1$处有多个零点的滤波器，而@thm:ztrf-fejer-riesz提供了这类具有实系数抽头的滤波器。

::: check chk:ztrf-factorization
1. 分解 $R(\omega) = 2 + 2\cos\omega$。零点在何处？符号不同情况下共有多少个因式？
2. 是否存在具有平方增益$1 + 4\cos\omega$的有限滤波器？以及具有$1 + \cos\omega + \cos 2\omega$的有限滤波器？
3. 兰兰的滤波器$(1, -2.5, 1)$不具备最小相位特性。找出具有相同增益的最小相位滤波器 taps。
:::
