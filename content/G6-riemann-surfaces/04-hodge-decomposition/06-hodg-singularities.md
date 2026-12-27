---
title: 具有给定奇点的微分形式
---

隆起形式的投影不止能给出调和微分。先从一个在某点具有所需极点、并在远离该点处被截断的形式出发。它在被截断处不是调和的。投影会找出修正项（@fig:hodg-bump）。

::: figure fig:hodg-bump {fig=g6-hodg-bump width=0.95}
在正方形环面上，从高度为$0.12$、高于$p$的水平线出发，对$n = 1$进行构造。（a）函数$\operatorname{Re}(\chi / z)$，在$p$附近等于$\operatorname{Re}(1/z)$，远离$p$处为$0$。（b）修正项$\operatorname{Re} u$是光滑函数。（c）二者之差在去掉$p$的环面上是调和的。
:::

## 没有留数的奇点

::: theorem thm:hodg-singularities (具有给定奇点的微分形式) {lean="none: the proof needs the Hodge decomposition on a surface and the lemma on the logarithmic potential, which Mathlib does not have"}
设$X$是黎曼面，无论是否紧致。

1. 设$p \in X$，设$z$是$p$处的坐标图，且$z(p) = 0$，并设$n \ge 1$。存在$X \setminus \{ p \}$上的光滑函数$v$，使得$\tau = dv$是调和微分，$\tau - d(z^{-n})$可延拓为$p$附近的调和微分，且$\tau$在$p$的每个邻域之外范数有限。
2. 对于如第1部分中的$\tau$，$\sigma = \frac{1}{2}(\tau + i \star \tau)$是$X$上的亚纯微分。它唯一的极点是$p$，且它在$p$附近等于$d(z^{-n}) = - n \, dz / z^{n + 1}$加上一个全纯微分。
3. 对于$p \ne q$的$X$中的点，$X$上存在一个亚纯微分，它在$p$和$q$处有单极点，留数分别为$1$和$-1$，且无其他极点。
:::

::: proof
1. 取足够小的$r > 0$，使闭圆盘$|z| \le r$位于坐标图内。取$\chi \in C^\infty_c(X)$，使其支集在$|z| < r$内，且当$|z| \le r/2$时$\chi = 1$。在$X \setminus \{ p \}$上令
$$ \theta = d(\chi z^{-n}) , \qquad \eta = \theta - i \star \theta , $$ {#eq:hodg-bump-form}
圆盘外$\chi z^{-n} = 0$。对$0 < |z| < r/2$，形式$\theta = - n z^{-n-1} \, dz$的类型为$(1, 0)$，所以$\star \theta = - i \theta$且$\eta = 0$。因此，$\eta$在$p$处取值为$0$，属于$A^1_c(X)$。由@thm:hodg-decomposition，
$$ \eta = h + du + e^\star , \qquad u \text{ smooth on } X, \quad e^\star \in E^\star \text{ smooth} . $$
令$v = \chi z^{-n} - u$，$\tau = dv = \theta - du$。则$d\tau = 0$。由于$\theta = i \star \theta + h + du + e^\star$，也有$\tau = i \star \theta + h + e^\star$，并且
$$ d \star \tau = - i \, d\theta + d \star h + d \star e^\star = 0 $$
由@prop:hodg-smooth-parts得此式。所以$\tau$是调和的。在$p$附近，$\tau - d(z^{-n}) = - du$；又由同一命题，那里$d \star du = d \star \eta = 0$，因为$\eta = 0$。所以$-du$在$p$附近调和。最后，$\tau$与范数有限的$-du$只在圆盘$|z| < r$上不同。它在紧集$\varepsilon \le |z| \le r$上光滑，所以在$|z| < \varepsilon$之外的范数有限。
2. 由@prop:hodg-harmonic-split可知，$\sigma = \tau^{1, 0}$是$X \setminus \{ p \}$上的全纯微分。在$p$附近，它是$d(z^{-n}) - du$中类型为$(1, 0)$的部分，即$d(z^{-n})$减去全纯微分$(du)^{1, 0}$。
3. 首先设$p$和$q$位于同一坐标图内，且在一个圆盘$|z| < r'$中，其中$r' < r$和$|z| \le r$都在该坐标图内，并分别取值为$z(p) = a$和$z(q) = b$。对$r' < |z| \le r$，函数
$$ \ell(z) = \operatorname{Log} \Big( 1 - \frac{a}{z} \Big) - \operatorname{Log} \Big( 1 - \frac{b}{z} \Big) $$
是全纯的，因为$|a/z| < 1$和$|b/z| < 1$，且$d\ell = \frac{dz}{z - a} - \frac{dz}{z - b}$。设$\chi$是$X$上的光滑函数，在$|z| < r$外为$0$，当$|z| \le r''$时为$1$，并满足$r' < r'' < r$。令当$|z| \le r''$时$\theta = \frac{dz}{z - a} - \frac{dz}{z - b}$，当$r' < |z| \le r$时$\theta = d(\chi \ell)$，其余地方$\theta = 0$。这是去掉$p$和$q$后的光滑闭形式，且当$|z| \le r''$时，$\eta = \theta - i \star \theta$为$0$。如同第1部分，$\tau = \theta - du$是$X \setminus \{ p, q \}$上的调和微分，且在$p$和$q$附近等于$\theta$加上一个调和微分。因此$\tau^{1, 0}$如所述。

对于一般的$p$和$q$，选取互不相同的点$p = p_0, p_1, \dots, p_k = q$，使$p_{i-1}$和$p_i$位于同一个坐标图盘内。这些点存在，因为$X$是连通的。设$\sigma_i$为上述对$p_{i-1}$和$p_i$的微分。在$p_i$处，当$0 < i < k$成立时，$\sigma_i$和$\sigma_{i+1}$的简单极点留数分别为$-1$和$1$，因此在$\sigma_1 + \dots + \sigma_k$中相互抵消。
:::

第1部分中$n = 1$对应的实部$\operatorname{Re} v$是$X \setminus \{ p \}$上的调和函数，它在$p$处的表现类似$\operatorname{Re}(1/z)$。它被称为*偶极子*，源自两个彼此靠近的异号电荷的势。该函数存在于每一个黎曼面上。第九章在单连通面上使用它；此时，$\operatorname{Re} v$是某个在$p$之外全纯的函数的实部。图@fig:hodg-opening展示了亏格为$2$的曲面上的情形。

::: definition def:hodg-second-kind (第二类微分)
黎曼面上的**第二类微分**是指至少有一个极点、且所有留数均为$0$的亚纯微分。
:::

::: lean def:hodg-second-kind
:::

::: definition def:hodg-third-kind (第三类微分)
黎曼面上的一个亚纯微分，如果至少有一个留数不为$0$，就称为**第三类微分**。
:::

::: lean def:hodg-third-kind
:::

全纯微分是第一类微分（@exr:sdf-three-kinds）。该定理指出，对每个$p$和$n \ge 1$，存在一个第二类微分，它在$p$处的主部为$dz/z^{n+1}$，即$- \sigma / n$。在紧致曲面上，两个极点和主部都相同的微分相差$\Omega(X)$中的一个元素。因此，这样的微分相差$g$个参数。

由@thm:sdf-residue-theorem可知，一个在紧致曲面上的亚纯微分在其所有极点处的留数之和为$0$。这是唯一的条件：给定互异的点$p_1, \dots, p_k$和数值$c_1, \dots, c_k$，满足$c_1 + \dots + c_k = 0$，取一个不在其中的点$q$。将$c_i$倍的具有在$p_i$处留数为$1$、在$q$处留数为$-1$的微分，其留数总和为$c_i$，且在$q$处的留数为$0$。

## 两个例子

::: example ex:hodg-second-kind-torus (正方形环面上的偶极子)
设$\Lambda = \mathbb{Z} + i \mathbb{Z}$、$n = 1$和$p = 0$。级数

$$ \zeta(z) = \frac{1}{z} + \sum_{\lambda \in \Lambda, \; \lambda \ne 0} \Big( \frac{1}{z - \lambda} + \frac{1}{\lambda} + \frac{z}{\lambda^2} \Big) $$

它在$\Lambda$之外的紧集上一致收敛，并满足$\zeta' = - \wp$。由于$\wp$是周期函数，$\zeta(z + 1) - \zeta(z) = c_1$和$\zeta(z + i) - \zeta(z) = c_2$都是常数。将$\zeta$沿以$0$为中心的单位正方形积分。内部唯一的极点是$0$，其留数为$1$；对边的积分给出$c_1 i - c_2 = 2 \pi i$。该晶格在乘以$i$下对称，且$\zeta(iz) = - i \zeta(z)$推出$c_2 = - i c_1$。因此$c_1 = \pi$和$c_2 = - i \pi$。所以

$$ v(z) = \zeta(z) - \pi \bar z $$

它在$z \mapsto z + 1$和$z \mapsto z + i$下不变。它是环面上的函数，在$0$处没有定义，且$\tau = dv = - \wp(z) \, dz - \pi \, d\bar z$是调和的。在$0$附近，$\tau - d(1/z)$是调和的。全纯部分是$\sigma = - \wp \, dz$，它是一个第二类微分。它的周期为$c_1$和$c_2$，它不是环面上某个函数$f$的$df$。图@fig:hodg-second-kind展示了$\operatorname{Re} v$的等值线。
:::

::: figure fig:hodg-second-kind {fig=g6-hodg-second-kind width=0.55}
正方形环面上偶极函数$\operatorname{Re} v = \operatorname{Re} \zeta(z) - \pi x$的等值线，画在以$p$为中心的单位正方形上。在$p$附近，这些等值线接近经过$p$的圆；在这些圆上，$\operatorname{Re}(1/z)$取常值。在虚线上，该函数的值为$0$。
:::

::: example ex:hodg-third-kind-sphere (球面上的第三类微分)
在$\mathbb{P}^1$上设$\sigma = \frac{dz}{z - p} - \frac{dz}{z - q}$，其中$p, q \in \mathbb{C}$。在$\infty$处的坐标图$w = 1/z$中，$dz = - dw/w^2$给出$\sigma = - \frac{(p - q) \, dw}{(1 - pw)(1 - qw)}$，所以$\infty$不是极点。局部地，$\sigma = d \log \frac{z - p}{z - q}$。$\operatorname{Im} \log \frac{z-p}{z-q}$为常数的曲线是@fig:hodg-third-kind中从$q$到$p$的圆弧。沿这些圆弧，实部$\log |\frac{z-p}{z-q}|$从$q$处的$\infty$降到$p$处的$- \infty$。这正是流体从$q$处的源稳定流向$p$处的汇的图像，其速度为实部梯度的负值。
:::

::: figure fig:hodg-third-kind {fig=g6-hodg-third-kind width=0.72}
第三类微分$\frac{dz}{z - p} - \frac{dz}{z - q}$从$q$到$p$的流线。它们是经过$p$和$q$的圆弧。虚线曲线是$|z - p| / |z - q|$为常数的圆。它们与流线垂直相交。
:::

::: check chk:hodg-singularities
1. 在证明的第1部分中，为什么$\eta$在$p$处光滑，而$\theta$不光滑？
2. 求$n = 2$的@thm:hodg-singularities在$0$处的主部，并求一个常数倍，使其主部为$dz/z^3$。
3. 求$\mathbb{P}^1$上的一个第三类微分，使其在$0$、$1$和$\infty$处的留数分别为$1$、$1$和$-2$。
:::
