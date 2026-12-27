---
title: 答案与解法
---

## 自我检测

::: answer chk:arco-opening
1. $2\pi$，这是圆柱的面积。我们有$2n \sin \frac\pi n \to 2\pi$，以及$n \big( 1 - \cos \frac\pi n \big) \le \frac{\pi^2}{2n} \to 0$。
2. 曲线上两个角点之间的部分，长度至少等于连接这两点的线段。
3. $3\pi$。$D$中的每个$y \ne 0$在$D$中都有三个立方根。
:::

::: answer chk:arco-jacobian
1. $J_L = 0$，因为秩小于$2$。像是直线，且$\mathcal{H}^2(L(\mathbb{R}^2)) = 0$。
2. 乘积$L L^{\mathsf T}$等于数$|a|^2$，所以$J_L = |a|$。各个子式是$a_1$、$a_2$和$a_3$，结果相同。
3. 它乘以$c^p$再乘以$p = \min(m, N)$。
:::

::: answer chk:arco-area
1. $y$上方的两个点可以落在同一个立方体中。此时该立方体只计一次。
2. 在$(0, 1)$上$f' = 0$，所以左边是$0$。在单个值$y = f(0)$处，点的个数是$\infty$；在其他各点处都是$0$。积分也是$0$，因为一个点的测度是$0$。
3. 开始处漏掉了不可导点的集合。由Rademacher定理，这个集合的测度为$0$，因此它的像的测度为$0$。
:::

::: answer chk:arco-surfaces
1. 长度是$4\pi$。像是圆，其$\mathcal{H}^1 = 2\pi$。曲线绕圆两周。
2. $\sqrt{1 + |c|^2} = 5$，所以$|c| = \sqrt{24} = 2\sqrt6$。
3. 没有。所有这些切片的面积都是$2\pi \cdot \frac12 = \pi$，依据@ex:arco-archimedes。
:::

::: answer chk:arco-eilenberg
1. 在$|V_i|$的界中。等直径不等式将$\mathbb{R}^k$中一个子集的勒贝格测度与其直径进行比较。
2. 由$s = \frac32$和$k = 1$：对几乎每一个$c$，交集具有有限的$\mathcal{H}^{1/2}$-测度。
3. 在$y$上的切片对每个$y \in f(A)$至少含有一个点。所以$|f(A)| \le \operatorname{Lip}(f)^k \, \mathcal{H}^k(A)$。这是@prop:haus-lipschitz，左边的积分也计入重数。
:::

::: answer chk:arco-coarea
1. 对指示函数$A$应用Fubini定理，因为$Jf = 1$。
2. 常值函数的情形。若对$A = \mathbb{R}^n$右边为$0$，则几乎处处$Df = 0$。利普希茨函数在每条直线上绝对连续；在与坐标轴平行的几乎所有直线上，其导数几乎处处为$0$。因此它在这些直线上为常数；由连续性，它在所有与坐标轴平行的直线上都是常数。
3. 是的。常数乘以$\varepsilon$，且$\varepsilon \to 0$。
:::

::: answer chk:arco-level-sets
1. 左边：$|Du| = 2|x|$，以及$\int_0^1 2r \cdot 4\pi r^2 \, dr = 2\pi$。右边：$\{u = t\}$是半径为$\sqrt{t}$的球面，以及$\int_0^1 4\pi t \, dt = 2\pi$。
2. $V(r) = q \, \omega_n r^n$，只要$2r$不超过任意两点之间的最小距离。
3. 集合$\{d \le 0\}$是$F$，且它可以有正测度。对$t \in (0, r)$的积分仅看到$F$外部的点。
:::

::: answer chk:arco-cauchy
1. 圆的影长为$2r$，$\pi \cdot 2r$是它的周长。对于凸多边形，周长是平均影长的$\pi$倍。
2. 全都不成立。平均影子的面积是四分之一。
3. 只是为了求出常数$c$，即$|\nu \cdot e|$在球面上的积分。直接计算也可以。
:::

::: answer chk:arco-computing
1. 这些差值覆盖了单元格的整个宽度。这些差值除以$h$和$k$后趋于导数，所以对$C^1$类映射，其和趋于积分。
2. $2\pi t$。长度为$2\pi\tau$，权重关于$t$对称。
3. 值为$0$。如果水平集为空，这是对的；如果带状区域太窄，格子不够用，这就是错的。
:::

## 练习题

::: solution exr:arco-three-jacobians
*第一个矩阵。*$L L^{\mathsf T} = 9 + 16 = 25$，所以$J_L = 5$。子式是$3$和$4$。

*第二个矩阵。*各列的长度为$3$，且互相正交：$2 + 2 - 4 = 0$。所以$L^{\mathsf T} L = 9 I$和$J_L = 9$。子式是$1 - 4 = -3$、$-2 - 4 = -6$和$-4 - 2 = -6$，且$9 + 36 + 36 = 81$。

*第三个矩阵。*$L L^{\mathsf T} = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$的行列式是$3$，所以$J_L = \sqrt3$。子式是$1$、$1$和$1$。
:::

::: solution exr:arco-helix
速度是$|\gamma'(t)| = \sqrt{a^2 + b^2}$，所以长度是$4\pi \sqrt{a^2 + b^2}$。当$b \ne 0$时，第三个坐标表明$\gamma$是单射，长度是像的$\mathcal{H}^1$（@prop:arco-surfaces）。当$b = 0$时，像是圆，$\mathcal{H}^1 = 2\pi a$，长度是$4\pi a$。所以两者恰好在$b \ne 0$时一致。
:::

::: solution exr:arco-cone
函数$u(x) = \frac{h}{r} |x|$在$x \ne 0$上是利普希茨函数，$|Du| = \frac hr$。由@eq:arco-graph，面积为
$$ \pi r^2 \sqrt{1 + \tfrac{h^2}{r^2}} = \pi r \sqrt{r^2 + h^2} . $$
在尖点$u$处不可导。这只是一个点，测度为$0$，利普希茨映射的面积公式不把它计入。
:::

::: solution exr:arco-cylinder
实心圆柱是凸体，其面积为$2\pi r^2 + 2\pi r h$。它的四分之一是平均影子$\frac{\pi r (r + h)}{2}$。

*一个方向。*设$e$与轴成$\varphi \in [0, \pi]$角。在两个圆盘上$|\nu \cdot e| = |\cos \varphi|$。在侧面上$\nu$是水平的；在与水平方向成$\theta$角处，对$e$的水平部分有$|\nu \cdot e| = \sin \varphi \, |\cos \theta|$。所以由@eq:arco-shadow，影子是
$$ \tfrac12 \Big( 2 \pi r^2 |\cos \varphi| + rh \sin \varphi \int_0^{2\pi} |\cos \theta| \, d\theta \Big) = \pi r^2 |\cos \varphi| + 2rh \sin \varphi . $$
*平均数。* 由@ex:arco-archimedes可知，高度$z = \cos \varphi$在$[-1, 1]$上均匀分布。$|z|$的平均值是$\frac12$，$\sqrt{1 - z^2}$的平均值是$\frac\pi4$。由此得到$\frac{\pi r^2}{2} + \frac{\pi rh}{2}$。
:::

::: solution exr:arco-revolution
设$f(\theta, z) = (\rho(z) \cos \theta, \rho(z) \sin \theta, z)$，其中$\theta \in [0, 2\pi)$，$z \in [a, b]$。它在该处是利普希茨函数，因为$\rho$有界。向量
$$ \partial_\theta f = \rho \, (-\sin \theta, \cos \theta, 0) , \qquad \partial_z f = (\rho' \cos \theta, \rho' \sin \theta, 1) $$
互相正交，所以几乎处处$Jf = \rho \sqrt{1 + \rho'^2}$。在$\rho(z) > 0$的部分，映射是单射，面积公式给出积分。$\rho(z) = 0$的部分，其像在坐标轴上，这个集合的$\mathcal{H}^2$测度为$0$，对积分贡献$0$。

当$\rho(z) = |z|$时，对$z \ne 0$有$\rho'^2 = 1$。面积是$2\pi \sqrt2 \int_{-1}^1 |z| \, dz = 2\sqrt2 \, \pi$。曲面是双锥；将$r = h = 1$代入@exr:arco-cone，得到每一半的$\sqrt2 \, \pi$。
:::

::: solution exr:arco-constant
*第1部分。*设$E$上$f = c$。$E$中位于$y$上方的点的个数，当$y \ne c$时为$0$。点$c$的$\mathcal{H}^m$测度为$0$，因为$m \ge 1$。所以由@eq:arco-area，$\int_E Jf = 0$，尽管$c$上方的点的个数可以是无穷。由于$Jf \ge 0$，在$E$上几乎处处为$0$。

*第2部分。*左边：在$(-1, 0)$上和在$(1, 2)$上$|u'| = 1$，在$(0, 1)$上$u' = 0$。积分是$2$。右边：当$0 < y \le 1$时，有两个点$-y$和$1 + y$。当$y = 0$时，有无穷多个点，但$\{0\}$的测度为$0$。所以积分是$\int_0^1 2 \, dy = 2$。
:::

::: solution exr:arco-ball
*到$0$的距离。*这里在$x \ne 0$上$|Df| = 1$。对于单位球$A$，$r \in (0, 1)$上方的切片是半径为$r$的球面，由@prop:haus-scaling得其测度为$s_n r^{n-1}$。所以$\omega_n = \int_0^1 s_n r^{n-1} \, dr = \frac{s_n}{n}$。

*第一个坐标。*同样有$|Df| = 1$。单位球在$t \in (-1, 1)$上方的切片是$n - 1$维的球，半径为$\sqrt{1 - t^2}$。它的测度是$\omega_{n-1} (1 - t^2)^{(n-1)/2}$，共面积公式给出第二个等式。

*三维情形。*$\omega_3 = \pi \int_{-1}^1 (1 - t^2) \, dt = \frac{4\pi}{3}$，以及$s_3 = 3 \omega_3 = 4\pi$。
:::

::: solution exr:arco-riesz
设$L$是$u$中的常数。由@eq:arco-graph和@eq:arco-change-injective
$$ \int_M |z|^{-s} \, d\mathcal{H}^m = \int_B \big( |x|^2 + u(x)^2 \big)^{-s/2} \sqrt{1 + |Du|^2} \, dx . $$
由于$|u(x)| \le L|x|$，第一个因子介于$(1 + L^2)^{-s/2} |x|^{-s}$和$|x|^{-s}$之间。第二个因子介于$1$和$\sqrt{1 + L^2}$之间。所以积分有限当且仅当$\int_B |x|^{-s} \, dx = m \omega_m \int_0^1 r^{m-1-s} \, dr$有限。这恰好当$s < m$时成立。

当$m = 2$和$u(x) = |x|$时，第一个因子是$2^{-s/2} |x|^{-s}$，第二个因子是$\sqrt2$。所以当$0 \le s < 2$时，
$$ \int_M |z|^{-s} \, d\mathcal{H}^2 = 2^{(1-s)/2} \cdot 2\pi \int_0^1 r^{1-s} \, dr = \frac{2^{(3-s)/2} \, \pi}{2 - s} . $$
当$s = 0$时，这就是$\sqrt2 \, \pi$，即圆锥的面积。
:::

::: solution exr:arco-critical
*第1部分。*集合$Z$是博雷尔集（@lem:lipf-borel），且$\int_Z |Du| = 0$。由@eq:arco-level-sets，取$A = Z$，$\mathcal{H}^1(Z \cap \{u = t\})$在$t$上的积分是$0$。所以对几乎所有$t$，长度是$0$。

*第二部分.* 集合$K = C \times C$是紧集，因为$(a_k, b_k) \mapsto \sum_k (a_k, b_k) 3^{-k}$在有限集合的紧积上连续。设$p \ne p'$为$K$中的点，设$k$是其数字$(a_k, b_k)$首次不同的下标。则其中一个坐标至少相差
$$ 3^{-k} - \sum_{j > k} 3^{-j} = \tfrac12 \, 3^{-k} . $$
所以 $|p - p'| \ge \frac12 3^{-k}$，且各位数字互不相同。各位数字 $2a_j + b_j$ 位于 $\{0, 1, 2, 3\}$，因此 $|v(p) - v(p')| \le \sum_{j \ge k} 3 \cdot 4^{-j} = 4 \cdot 4^{-k}$。合起来
$$ \frac{|v(p) - v(p')|}{|p - p'|} \le 8 \big( \tfrac34 \big)^k . $$
若$|p - p'| \to 0$，则$k \to \infty$，且商在$0$处一致收敛。因此，把$F = K$和$L = 0$代入@thm:lipf-whitney得到$g \in C^1(\mathbb{R}^2)$，它在$g = v$和$Dg = 0$的条件下在$K$上成立。把$g$乘以一个紧支集光滑函数，该函数在$K$附近为$1$。所得的乘积$u$是利普希茨函数，在$K$上满足$Du = 0$，而$u(K) = v(K)$是所有能以$4$为底展开的数的集合，即区间$[0, 1]$。

临界值可以填满一个区间。第一部分仅说明大多数水平线在临界集上具有长度 $0$。
:::

::: solution exr:arco-crofton
*一条线段。* 设$S$是长度为$\ell$的线段，沿它的单位向量是$\tau$。投影$\pi_e$把它映到一条长度为$\ell |\tau \cdot \tau_e|$的线段，其中$\tau_e$是$e^\perp$的单位向量。若$\tau$不平行于$e$，则$\pi_e$在$S$上是单射。所以内层积分就是影子的长度。若$\tau$平行于$e$，两者都是$0$，因为影子是一个点。当$e$绕圆周转一圈时，$\tau_e$也绕圆周转一圈，并且
$$ \int_{S^1} \mathcal{H}^1(\pi_e(S)) \, d\sigma(e) = \ell \int_0^{2\pi} |\cos \theta| \, d\theta = 4 \ell . $$

*并集。* 设$S_1, \dots, S_j$为线段。在有限个公共点之外，$\Gamma$位于$q$上方的点数等于各$S_i$对应的点数之和。有限个公共点对每个$e$的影子测度为$0$。将$S_i$的方程相加。

*凸多边形。* 若 $\Gamma$ 是内部非空的凸多边形 $K$ 的边界，则对影子中的几乎每个 $q$，内部数为 $2$。所以 $2 \int_{S^1} \mathcal{H}^1(\pi_e(K)) \, d\sigma(e) = 4\ell$。当 $n = 2$ 时这就是 @eq:arco-cauchy，此时 $\omega_1 = 2$。对其他的集合 $\Gamma$，影子积分可以更小，这时还需要点的个数。
:::

::: solution exr:arco-pappus
*立体图形*。映射 $F(\rho, z, \theta) = (\rho \cos \theta, \rho \sin \theta, z)$ 在 $H \times \mathbb{R}$ 上具有 $JF = \rho$，如 @ex:arco-plane-maps 所示。它在 $A \times [0, 2\pi)$ 上是单射的，其像为该立体。因此其体积为
$$ \int_0^{2\pi} \int_A \rho \, d\rho \, dz \, d\theta = 2\pi \int_A \rho = 2\pi \bar\rho_A |A| , \qquad \bar\rho_A = \frac{1}{|A|} \int_A \rho . $$
*曲面。* 设 $\gamma = (\rho, z)$，且 $f(s, \theta) = (\rho(s) \cos \theta, \rho(s) \sin \theta, z(s))$ 在 $[a, b] \times [0, 2\pi)$ 上。向量 $\partial_s f$ 的长度为 $|\gamma'|$，且 $\partial_\theta f$ 与之垂直，其长度为 $\rho$。该映射是单射，因为 $\gamma$ 是单射且 $\rho > 0$。所以面积为 $2\pi \int_a^b \rho |\gamma'| \, ds = 2\pi \bar\rho_\gamma \ell$，其中 $\bar\rho_\gamma = \frac1\ell \int_a^b \rho |\gamma'| \, ds$ 是长度上的平均值。一条在 $[a, b)$ 上单射的闭合曲线具有相同的公式，因为一个圆在 $\mathcal{H}^2$-测度下具有 $0$。

*环面*。对于半径为$a$的圆盘或圆，当其中心到某点的距离为$R > a$时，两种情况的含义都是$R$，由对称性可知。体积为$2\pi R \cdot \pi a^2 = 2\pi^2 a^2 R$，表面积为$2\pi R \cdot 2\pi a = 4\pi^2 a R$，如@eq:arco-torus所示。
:::

::: solution exr:arco-graph-two
$x \mapsto (x, u(x))$的导数各行分别为$(1, 0)$、$(0, 1)$、$Dv$和$Dw$。它的六个余子式是$1$，接着在差一个符号的意义下，是$v$和$w$的四个偏导数，以及$\det Du$。由@eq:arco-minors
$$ \mathcal{H}^2(\text{graph}) = \int_U \sqrt{1 + |Dv|^2 + |Dw|^2 + (\det Du)^2} \, dx . $$
这个映射是单射的，且在开集上允许属于$C^1$类的映射，在@thm:arco-area中如此。

对于$u(z) = z^2$，导数是旋转再拉伸$2|z|$倍。因此$|Dv| = |Dw| = 2|z|$和$\det Du = 4|z|^2$。这个根式等于$\sqrt{1 + 8|z|^2 + 16|z|^4} = 1 + 4|z|^2$。面积是$\pi + 2\pi = 3\pi$。这种情况下，它等于定义域和像域的面积之和，其中像域面积计入重数。
:::

::: solution exr:arco-quartic
*上界。* 设 $q = \sqrt{t}$ 和 $x^2 - 1 = q \cos s$, $y = q \sin s$。则
$$ |Du|^2 = 16 x^2 (x^2 - 1)^2 + 4y^2 = 16 (1 + q \cos s) \, q^2 \cos^2 s + 4 q^2 \sin^2 s \le 16 (1 + q) \, q^2 . $$
等号在$s = 0$处成立。所以$\delta = 8h \sqrt{t(1 + q)}$是$2h \max |Du|$。

*参数化。* 在$x > 0$这部分中，有$x' = -\frac{q \sin s}{2x}$和$y' = q \cos s$。线段的四个部分长度相等，总长为
$$ 4 \int_0^{s_1} \sqrt{ \frac{t \sin^2 s}{4(1 + q \cos s)} + t \cos^2 s } \; ds , $$
以$s_1 = \pi$代$t \le 1$，以$\cos s_1 = -\frac1q$代$t \ge 1$。对于$t > 1$，积分在$s_1$处是瑕积分，其中$x = 0$。代换$s = s_1 \sin v$消除了奇点。

*数字。* 在正方形 $[-\frac72, \frac72]^2$ 中，以 $h = \frac1{100}$ 和这个 $\delta$ 为依据，本章的程序给出（四舍五入）

| $t$ | $\delta$ | 网格 | 积分 |
| --- | --- | --- | --- |
| $\frac14$ | $0.049$ | $4.875$ | $4.878$ |
| $1$ | $0.113$ | $10.101$ | $10.479$ |
| $2$ | $0.176$ | $10.952$ | $10.950$ |
| $4$ | $0.277$ | $13.353$ | $13.355$ |

$t = 1$这一层要差得多。直线经过临界点$0$，两环在此相接。在此水平之下，直线有两段；在此水平之上，只有一段。在$t = 1$的两侧长度都偏小，大约是$\sqrt{|t - 1|}$的若干倍：在$t = 0.99$处小了$0.177$，在$t = 1.01$处小了$0.244$。所以对$t - \delta$到$t + \delta$之间各层求平均，@eq:arco-strip的结果偏小，大约是$\sqrt{\delta}$的若干倍。用更细的网格，只要$\delta$不变，也无济于事。
:::

::: solution exr:arco-eilenberg-ball
由菲比定理可知左边为$\omega_n$。右边为$\operatorname{Lip}(f) = 1$和$\mathcal{H}^n(A) = \omega_n$，因此右边为$\omega_{n-k} \omega_k$。商是
$$ \frac{\omega_n}{\omega_{n-k} \, \omega_k} = \frac{\pi}{4} \ \text{ for } (2, 1) , \qquad \frac{4\pi/3}{\pi \cdot 2} = \frac23 \ \text{ for } (3, 1) . $$
单位球$\mathbb{R}^n$包含在$\mathbb{R}^k$和$\mathbb{R}^{n-k}$的单位球的乘积中。该乘积的测度为$\omega_k \omega_{n-k}$。点$(\frac{4}{5} e_1, \frac{4}{5} e_1)$是该乘积的内点，但它位于闭球之外。因此，其差具有正测度，商小于$1$。

对于任何可测函数$A$，当$0 < |A| < \infty$成立时，左边由菲比定理得$|A|$，右边为$\frac{\omega_{n-k} \omega_k}{\omega_n} |A|$。因此，该商等于同一值。
:::

::: solution exr:arco-tube-boundary
*第一部分。* 由@prop:arco-tubes，对几乎每个$r$都有$V'(r) = \mathcal{H}^{n-1}(\{d = r\})$。$\{d \le r\}$的边界包含在$\{d = r\}$中，因为$\{d < r\}$是开集。设$d(x) = r > 0$，且设$d$在$x$处可微。梯度是单位向量$e$，所以对小的$\tau > 0$，有$d(x + \tau e) = r + \tau + o(\tau) > r$。因此$x$是$\{d \le r\}$的边界点。在$F$之外，使$d$不可微的点组成测度为$0$的集合$Z$。由@lem:arco-slices，对几乎每个$r$都有$\mathcal{H}^{n-1}(Z \cap \{d = r\}) = 0$。对这样的$r$，这两个集合的测度相同。

*第二部分.* 设 $F = \{p_1, \dots, p_q\}$ 和 $\lambda > 1$。设 $x \in \{d = \lambda r\}$，设 $p_i$ 是 $x$ 的最近点，并令 $x' = p_i + \frac1\lambda (x - p_i)$。则 $|x' - p_i| = r$。对任意 $j$
$$ |x' - p_j| \ge |x - p_j| - |x - x'| \ge \lambda r - (\lambda - 1) r = r . $$
所以$d(x') = r$，并且$p_i$是到$x'$的唯一最近点。$j \ne i$取等号需要$|x - p_j| = \lambda r$和$x'$在从$x$到$p_j$的线段上。于是$p_j$和$p_i$在从$x$出发的同一条射线上，且距离相同，所以$p_j = p_i$。

设$D_i$为$\{d = r\}$中仅以$p_i$为最近点的所有点的集合。这些集合是互不相交的博雷尔集，且缩放变换$h_i(y) = p_i + \lambda(y - p_i)$将它们的并集映射到包含$\{d = \lambda r\}$的集合上。所以
$$ P(\lambda r) \le \sum_i \mathcal{H}^{n-1}(h_i(D_i)) = \lambda^{n-1} \sum_i \mathcal{H}^{n-1}(D_i) \le \lambda^{n-1} P(r) . $$
除以 $(\lambda r)^{n-1}$。值 $P(r)$是有限的，因为 $\{d = r\}$位于有限多个球内。
:::

::: solution exr:arco-superlevel
在$\{a < u \le b\}$的点上，当$Du$存在且不为$0$时取$g = \frac{1}{|Du|}$，其余地方取$g = 0$。这是一个可测函数$\ge 0$。由假设可知，在$\{a < u \le b\}$的几乎每一个点上$g \, |Du| = 1$成立。因此@cor:arco-coarea-change给出
$$ V(a) - V(b) = |\{a < u \le b\}| = \int_{\mathbb{R}^n} g \, |Du| \, dx = \int_a^b \Big( \int_{\{u = t\}} g \, d\mathcal{H}^{n-1} \Big) dt . $$
左边是有限的。因此，内层积分是$t \in [a, b]$的可积函数，且$V$在$[a, b]$上几乎处处绝对连续。$V'$的公式由@thm:ldiff-ftc得出。根据@prop:arco-level-sets的第3部分，$Du$在几乎每一个水平集上，其$0$或不存在的点测度为$0$，所以几乎处处成立$g = \frac{1}{|Du|}$。

*例子。* 对于 $0 < t < 1$，集合 $\{u > t\}$是半径为 $\sqrt{1 - t}$的球，且 $V(t) = \frac{4\pi}{3} (1 - t)^{3/2}$。因此 $-V'(t) = 2\pi \sqrt{1 - t}$。水平集是一个表面积为 $4\pi (1 - t)$的球面，且 $|Du| = 2|x| = 2\sqrt{1 - t}$在其上。商空间相同。对于 $t \ge 1$，两边都是 $0$。

一个平坦部分。若$|\{u = t\}| = m > 0$对某个$t > 0$成立，则$V$在$t$处从左侧的极限为$|\{u \ge t\}| = V(t) + m$。因此$V$在$m$处跳降，它不具有绝对连续性。由@exr:lipf-level知，$Du = 0$在这样的水平集上几乎处处成立。
:::

::: solution exr:arco-lean
第一个结论是 Mathlib 的一个定理。对于第二个结论，取$g = 1$。$|\det f'(x)|$在$S$上的积分是$0$，所以$S$的几乎每一点处，行列式都是$0$。$\mathbb{R}^n$到自身的单射线性映射，其行列式不等于$0$。所以几乎没有点属于$S$。这个证明对每个有限维实赋范空间都成立，只要其中的测度在平移下不变。

```lean
import Mathlib.MeasureTheory.Function.Jacobian

open MeasureTheory Set

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]
  [FiniteDimensional ℝ E] [MeasurableSpace E] [BorelSpace E]
  (μ : Measure E) [μ.IsAddHaarMeasure] {S : Set E} {f : E → E}
  {f' : E → E →L[ℝ] E}

theorem area_injective (hS : MeasurableSet S)
    (hf' : ∀ x ∈ S, HasFDerivWithinAt f (f' x) S x)
    (hf : InjOn f S) (g : E → ENNReal) :
    ∫⁻ y in f '' S, g y ∂μ =
      ∫⁻ x in S, ENNReal.ofReal |(f' x).det| * g (f x) ∂μ :=
  lintegral_image_eq_lintegral_abs_det_fderiv_mul μ hS hf' hf g

theorem null_of_null_image (hS : MeasurableSet S)
    (hf' : ∀ x ∈ S, HasFDerivWithinAt f (f' x) S x)
    (hf : InjOn f S) (hinj : ∀ x ∈ S, Function.Injective (f' x))
    (h0 : μ (f '' S) = 0) : μ S = 0 := by
  have h1 := lintegral_abs_det_fderiv_eq_addHaar_image μ hS hf' hf
  rw [h0, lintegral_eq_zero_iff'
    (aemeasurable_ofReal_abs_det_fderivWithin μ hS hf')] at h1
  have h2 := (ae_restrict_iff' hS).1 h1
  have h3 : ∀ᵐ x ∂μ, x ∉ S := by
    filter_upwards [h2] with x hx hxS
    have h4 : (f' x).det = 0 := by
      simpa [ENNReal.ofReal_eq_zero] using hx hxS
    have h5 := (LinearMap.bot_lt_ker_of_det_eq_zero h4).ne'
    exact h5 (LinearMap.ker_eq_bot.2 (hinj x hxS))
  simpa [ae_iff] using h3
```
:::

::: solution exr:arco-weyl
设 $T_\rho = \{ x : d(x, M) \le \rho \}$。设 $\Phi(p, \tau) = p + \tau N(p)$在 $M \times (-\varepsilon, \varepsilon)$上。点 $p$处的法空间是 $\mathbb{R} N(p)$，因此由 @thm:vbd-tubular可知，$\Phi$是将集合 $\{ d(\cdot, M) < \varepsilon \}$上的微分同胚。

*图像。* 对于$0 < r < \varepsilon$，有$\Phi(M \times [-r, r]) = T_r$。点$\Phi(p, \tau)$到$M$的距离至多为$|\tau|$。反之，设$d(x, M) \le r$，并设$p \in M$为最近点。函数$|x - \cdot|^2$在$M$上在$p$处取得最小值，因此$x - p$垂直于$T_pM$。所以$x = \Phi(p, \tau)$，其中$|\tau| = |x - p| \le r$。

*雅可比行列式。* 由于$|N|^2 = 1$，导数$S_p = dN_p$将$T_pM$映射到自身。设$\psi$为定义在开集$W \subset \mathbb{R}^2$上的坐标图の逆，且设$F(w, \tau) = \Phi(\psi(w), \tau)$。当$p = \psi(w)$时，$DF$的列向量是
$$ (I + \tau S_p) \, \partial_1 \psi , \qquad (I + \tau S_p) \, \partial_2 \psi , \qquad N(p) . $$
前两个在$p$处与$M$相切，第三个是与它们正交的单位向量。所以$JF = |\det(I + \tau S_p)| \, J\psi$。对于平面的线性映射$S_p$
$$ \det(I + \tau S_p) = 1 + \tau \operatorname{tr} S_p + \tau^2 K(p) . $$
对于$|\tau| < \varepsilon$，它不是$0$，因为$\Phi$是微分同胚。它在$\tau = 0$处为$1$，且关于$\tau$连续，因此是正的。

*体积。* 将$M$分割成有限多个两两不相交的博雷尔集$M_i$，每个都包含在一个坐标图的定义域内。集合$\Phi(M_i \times [-r, r])$两两不相交，其并集为$T_r$。由关于$F$的@thm:arco-area，以及关于$\psi$的@eq:arco-change-injective，
$$ |T_r| = \int_M \int_{-r}^{r} \big( 1 + \tau \operatorname{tr} S_p + \tau^2 K(p) \big) \, d\tau \, d\mathcal{H}^2(p) = \int_M \Big( 2r + \frac{2r^3}{3} K \Big) d\mathcal{H}^2 . $$
所有函数都连续，且$\mathcal{H}^2(M) < \infty$，因为$M$是紧的。这就是@eq:arco-weyl。

*球面。* 对半径$a$，设$N(p) = \frac pa$。则$S_p = \frac1a I$且$K = \frac{1}{a^2}$，所以$\int K = 4\pi$。该公式给出$8\pi a^2 r + \frac{8\pi r^3}{3}$。当$r < a$时，管是体积为$\frac{4\pi}{3} \big( (a + r)^3 - (a - r)^3 \big) = \frac{4\pi}{3} (6a^2 r + 2r^3)$的球壳，数值相同。

*环面。* 当$r < a$且$a + r < R$时，管来自半平面中半径分别为$a - r$和$a + r$的圆环。由@exr:arco-pappus，其体积为$2\pi R \cdot 4\pi a r = 8\pi^2 a R r$。这等于$2r$乘以面积$4\pi^2 aR$，且没有$r^3$项。因此对环面有$\int K = 0$。
:::
