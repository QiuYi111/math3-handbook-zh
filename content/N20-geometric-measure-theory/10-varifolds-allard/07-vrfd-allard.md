---
title: Allard定理
---

上一节中的Lipschitz函数$f$接近调和。调和函数在$0$处有切平面，并且在$0$附近以二阶速率偏离该平面。所以在一个小球中，变分元相对于一个略有不同的平面具有小得多的过剩。这一步可以重复，这就是整个证明。该方案就是N11第12.7节中椭圆系统部分正则性的方案。

## 该函数接近调和

::: lemma lem:vrfd-nearly-harmonic (几乎调和的) {lean="none: Mathlib has no varifolds"}
设$V$、$E$、$D$和$f$如@lem:vrfd-lipschitz-approximation中所述，其中$r = 1$，$L = 1$。存在$C = C(n, m)$，使得对每个单位向量$e \in T^\perp$和每个$\zeta \in C_c^1(D)$，
$$ \Big| \int_D \nabla (f \cdot e) \cdot \nabla \zeta \, dz \Big| \le C (E + \Lambda) \sup |\nabla \zeta| . $$ {#eq:vrfd-nearly-harmonic}
:::

::: proof
设$\chi \in C_c^1(T^\perp)$在$|w| \le \frac18$上取$1$，在$|w| \ge \frac{3}{16}$上取$0$。向量场$X(y) = \zeta(P_T y) \chi(P_{T^\perp} y) e$在$Z$中有紧支集。由@lem:vrfd-lipschitz-approximation的断言4，有$\chi = 1$在$M \cap Z$附近成立。那里有$DX = e \otimes \nabla \zeta$，且$\nabla \zeta \in T$，所以
$$ \operatorname{div}_S X = \nabla \zeta \cdot P_S e = \nabla \zeta \cdot (P_S - P_T) e . $$ {#eq:vrfd-vertical-field}

*在好集上。* 在几乎每个$y \in G$处，平面为$S = \{ v + Av \}$，其中$A = Df(P_T y)$。两平面$P_S e$与$T$的交是$(1 + A^T A)^{-1} A^T e$：满足$e - v - Av$与$S$正交的向量$v$满足$A^T e = v + A^T A v$。图像的面积元为$\sqrt{\det(1 + A^T A)}$。由于$|A|$有界，矩阵$\sqrt{\det(1 + A^T A)} \, (1 + A^T A)^{-1}$与单位矩阵的差至多为$C |A|^2$。并且$A^T e = \nabla(f \cdot e)$。重数为$1$，所以
$$ \Big| \int_{G \times \mathbf{G}(n, m)} \operatorname{div}_S X \, dV - \int_{D \cap P_T(G)} \nabla (f \cdot e) \cdot \nabla \zeta \, dz \Big| \le C \sup |\nabla \zeta| \int_D |Df|^2 \, dz \le C E \sup |\nabla \zeta| $$
由@eq:vrfd-energy。

*在其余部分。* 在$Z \setminus G$上，被积函数@eq:vrfd-vertical-field至多为$C |\nabla \zeta|$，而在$D \setminus P_T(G)$上有$|\nabla (f \cdot e)| \le 1$。这两个集合的测度都至多为$C E$。所以$\int_D \nabla(f \cdot e) \cdot \nabla \zeta \, dz$与$\delta V(X)$的差至多为$C E \sup |\nabla \zeta|$。最后$|\delta V(X)| \le \Lambda \int |X| \, d\lVert V \rVert \le C \Lambda \sup |\zeta| \le C \Lambda \sup |\nabla \zeta|$。
:::

以下证明用到N9中关于调和函数的性质。当$m = 1$时，调和函数是仿射的，这些性质是显然的。

::: lemma lem:vrfd-harmonic-approximation (调和逼近) {lean="none: a compactness argument in a Sobolev space of a disc, which Mathlib does not have in 2026"}
设$D$是$\mathbb{R}^m$中的开圆盘，设$k \ge 1$。对每个$\tau > 0$，存在$\kappa > 0$，具有以下性质。设$u \colon D \to \mathbb{R}^k$是Lipschitz的，满足$\int_D |Du|^2 \le 1$，并且
$$ \Big| \int_D \nabla u_i \cdot \nabla \zeta \, dz \Big| \le \kappa \sup |\nabla \zeta| \qquad \text{for all } \zeta \in C_c^1(D) , \ i \le k . $$ {#eq:vrfd-almost-weak}
然后存在一个调和函数 $h \colon D \to \mathbb{R}^k$ 满足 $\int_D |Dh|^2 \le 1$ 和 $\int_D |u - h|^2 \le \tau$。
:::

::: proof
假设对某个$\kappa$不存在$\tau$。那么存在函数$u_j$，对所有$\kappa = \frac1j$满足@eq:vrfd-almost-weak，却没有这样的$h$。从$u_j$中减去一个常数，使其在$D$上的平均值为$0$；这样做不失一般性，因为可以再把它加回$h$。由@cor:esm-sobolev-poincare，这些函数在$W^{1,2}(D)$中有界；由@thm:esm-rellich-kondrachov，一个子列在$L^2(D)$中收敛到函数$h$。对$\varphi \in C_c^\infty(D)$，
$$ \int_D h_i \, \Delta \varphi \, dz = \lim_j \int_D u_{j,i} \, \Delta \varphi \, dz = - \lim_j \int_D \nabla u_{j,i} \cdot \nabla \varphi \, dz = 0 . $$
由@thm:plp-weyl可知，我们可以在一个零测集上修改$h$，使其成为调和函数。对于矩阵函数$g \in C_c^\infty(D)$，有$\int_D Dh : g = \lim_j \int_D Du_j : g \le (\int_D |g|^2)^{1/2}$，通过在极限两边进行分部积分可得。因此$\int_D |Dh|^2 \le 1$。当$j$很大时，函数$h$满足$\int_D |u_j - h|^2 \le \tau$，这导致矛盾。
:::

@fig:vrfd-harmonic将最小图与调和函数进行比较。

::: figure fig:vrfd-harmonic {fig=n20-vrfd-harmonic width=0.95}
(a) 函数$u = \log \frac{\cos x_2}{\cos x_1}$沿半径为$1.3$的圆盘的一条直径的图像是一个最小曲面。虚线曲线是圆周上取相同值的调和函数。(b) 三个不同大小的圆盘上，上述两个函数的差。它的下降速度远快于这两个函数本身。
:::

## 过剩量衰减

::: theorem thm:vrfd-decay (过剩量的衰减) {lean="none: Mathlib has no varifolds"}
设$0 < \alpha < 1$。存在仅依赖于$n, m, \alpha$的数$\theta \in (0, \frac{1}{16}]$、$\delta > 0$、$K \ge 1$和$C$，具有如下性质：设$V$为$B(x, r)$中的整变分场，其平均曲率不超过$\Lambda$，设$x$位于$\lVert V \rVert$的支集中，且设$\Lambda r \le \delta$、$\lVert V \rVert(B(x, r)) \le (1 + \delta) \, \omega_m r^m$和$E(x, r, T) \le \delta$。令
$$ \Phi(x, r, T) = E(x, r, T) + K (\Lambda r)^2 . $$ {#eq:vrfd-phi}
则存在$T' \in \mathbf{G}(n, m)$，使得
$$ \Phi(x, \theta r, T') \le \theta^{2\alpha} \, \Phi(x, r, T) , \qquad |P_{T'} - P_T| \le C \, \Phi(x, r, T)^{1/2} . $$ {#eq:vrfd-decay}
:::

若$E(x, r, T) \ge K (\Lambda r)^2$，则$E(x, \theta r, T') \le 2 \theta^{2\alpha} E(x, r, T)$。若过剩量小于此值，它会增长，但始终低于$2 K (\Lambda r)^2$，这是一个随$r^2$递减的数。对于静止变流体，过剩量每步减少$\theta^{2\alpha}$倍。

::: proof
设 $x = 0$ 和 $r = 1$。写出 $E$ 和 $\Phi$ 对应 $r = 1$ 的数值。若 $\Phi = 0$，则取 $T' = T$。因此设 $\Phi > 0$。本证明中的常数 $C, C_1, C_2$ 仅依赖于 $n$ 和 $m$。我们先固定 $\theta$，然后取一个数 $\tau$，再取 $K$，接着取 $h$，最后取 $\delta$。

*调和函数。* 取$f$，由@lem:vrfd-lipschitz-approximation给出，其中$L = 1$且$h$。由@eq:vrfd-energy知，存在$C_1 \ge 1$，使得当$\int_D |Df|^2 \le a^2$时$a = (C_1 \Phi)^{1/2}$成立。函数$u = \frac fa$满足$\int_D |Du|^2 \le 1$。由@lem:vrfd-nearly-harmonic知，它满足@eq:vrfd-almost-weak，其中
$$ \kappa = \frac{C (E + \Lambda)}{a} \le C (E^{1/2} + K^{-1/2}) , $$
因为$a^2 \ge E$且$a^2 \ge K \Lambda^2$。当$K$很大、当$\delta$很小时，对给定的$\tau \le 1$，此时已经有@lem:vrfd-harmonic-approximation所需的那么小。因此存在一个调和映射$H \colon D \to T^\perp$，满足$\int_D |DH|^2 \le 1$和$\int_D |u - H|^2 \le \tau$。

*它的切平面。* 设$l(z) = H(0) + DH(0) z$。函数$H$的导数是调和的。由@thm:plp-mean-value和@prop:plp-gradient，函数$H$的一阶和二阶导数在半径为$\frac18$的圆盘内不超过$C$。因此当$|z| < 2\theta \le \frac18$时$|H - l| \le C \theta^2$成立，且
$$ \int_{\{ |z| < 2\theta \}} |f - a l|^2 \, dz \le 2 a^2 \tau + C a^2 \theta^{m + 4} . $$ {#eq:vrfd-affine-error}
又$a |H(0)| \le C (h + a)$，因为$|f| \le h$。设$p = a H(0) \in T^\perp$和$T' = \{ v + a DH(0) v : v \in T \}$。由@eq:vrfd-slope-tilt得$|P_{T'} - P_T| \le \sqrt2 \, a |DH(0)| \le C a$。这就是@eq:vrfd-decay的第二部分。

*高度。* 对$y \in B(0, 2\theta)$设$v = P_T y$。向量$v + a DH(0) v$属于$T'$，且与$y - p$相差$P_{T^\perp} y - a l(v)$。所以
$$ |P_{T'^\perp}(y - p)| \le |P_{T^\perp} y - a l(P_T y)| . $$ {#eq:vrfd-new-height}
对于$y \in G$，右边在$P_T y$处等于$|f - al|$。对于其他$y \in M$，它至多为$C(h + a)$，而这些点的权重至多为$C E \le C a^2$。图形的面积元有界。由@eq:vrfd-affine-error得
$$ \int_{B(0, 2\theta)} |P_{T'^\perp}(y - p)|^2 \, d\lVert V \rVert \le C a^2 \big( \tau + \theta^{m+4} + h^2 + a^2 \big) . $$ {#eq:vrfd-height-small}

*回到倾斜度。* 由单调性，$\lVert V \rVert(B(0, 2\theta)) \le C \theta^m$。现在对$B(0, 2\theta)$中的@lem:vrfd-caccioppoli，以$z = p$定理得
$$ E(0, \theta, T') \le C \theta^{-m-2} a^2 \big( \tau + \theta^{m+4} + h^2 + a^2 \big) + C \Lambda^2 \theta^2 . $$
设 $\tau = \theta^{m+4}$、$h^2 \le \theta^{m+4}$ 和 $a^2 \le \theta^{m+4}$。当 $\delta$ 足够小时，最后一个不等式成立，因为 $a^2 \le C_1(\delta + K \delta^2)$。则 $E(0, \theta, T') \le C_2 \theta^2 (\Phi + \Lambda^2)$，且
$$ \Phi(0, \theta, T') \le C_2 \theta^2 \Phi + (C_2 + K) \theta^2 \Lambda^2 \le (2 C_2 + 1) \, \theta^2 \Phi , $$
因为$K \ge 1$和$K \Lambda^2 \le \Phi$。由于$\alpha < 1$，我们可以在开始时把$\theta$取得足够小，使得$(2 C_2 + 1) \theta^2 \le \theta^{2\alpha}$。常数$C_2$与$\theta$和$K$都无关。
:::

@fig:vrfd-decay展示了三个例子的衰减。光滑曲面的衰减率为$r^2$。低于$2$的任何指数都能由@thm:vrfd-decay达到，而优于$r^2$的衰减率对@ex:vrfd-saddle的鞍点不成立。在变分场出现角点的点处，过剩量完全不衰减。

::: figure fig:vrfd-decay {fig=n20-vrfd-decay width=0.8}
$B(0, r)$中的过剩量对$r$的图，二者均取对数尺度，其中每个$r$都取最佳平面。极小图具有斜率$2$。函数$|x|^{3/2}$的图象具有斜率$1$，且它的曲率无界。三条夹角为$120°$的线段组成的图形，其过剩量为常数。
:::

## 定理

::: theorem thm:vrfd-allard (阿拉德) {lean="none: Mathlib has no varifolds"}
设$0 < \alpha < 1$。存在$\delta > 0$和$C$，仅依赖于$n, m, \alpha$，具有如下性质：设$V$为$B(x, r)$中的整变分场，其平均曲率不超过$\Lambda$，且设$x$在$\lVert V \rVert$的支集$M$中。假设对某个$T \in \mathbf{G}(n, m)$
$$ \Lambda r \le \delta , \qquad \lVert V \rVert(B(x, r)) \le (1 + \delta) \, \omega_m r^m , \qquad E(x, r, T) \le \delta . $$ {#eq:vrfd-allard-hypothesis}
设 $D = \{ z \in x + T : |z - x| < \frac r4 \}$ 和 $Z = \{ y : |P_T(y - x)| < \frac r4 , \, |P_{T^\perp}(y - x)| < \frac r4 \}$。则存在一个属于类 $C^{1, \alpha}$ 的函数 $f \colon D \to T^\perp$，
$$ M \cap Z = \{ z + f(z) : z \in D \} , $$ {#eq:vrfd-allard-graph}
$V$在$Z$中的重数为$1$，且对所有$z, z' \in D$有
$$ |Df(z)| + r^\alpha \, \frac{|Df(z) - Df(z')|}{|z - z'|^\alpha} \le C \big( E(x, r, T) + (\Lambda r)^2 \big)^{1/2} . $$ {#eq:vrfd-allard-bound}
:::

这是关于有界平均曲率的**阿拉德正则性定理**。[@allard1972]中的定理允许权重中的平均曲率属于$L^p$，其中$p > m$。

::: proof
设$x = 0$、$r = 1$、$\mu = \lVert V \rVert$和$\Phi_0 = E(0, 1, T) + \Lambda^2$。设$\theta, \delta_1, K$为@thm:vrfd-decay的常数。常数$C$依赖于$n, m, \alpha$。

*第1步：逐点衰减。* 设$y \in M \cap \overline{B}(0, \frac12)$和$r_i = \frac18 \theta^i$。若$\delta$很小，则由@lem:vrfd-flat的断言3，对所有$s \le \frac18$都有$\mu(B(y, s)) \le (1 + \delta_1) \omega_m s^m$。因此质量假设对所有$r_i$在$y$处成立。令$T_0 = T$。则$E(y, \frac18, T) \le 8^m E(0, 1, T)$且$\Phi(y, r_0, T_0) \le C \Phi_0$。当$\delta$很小时，这至多为$\delta_1$。所以由@thm:vrfd-decay得到平面$T_1, T_2, \dots$，依次出现，且
$$ \Phi(y, r_i, T_i) \le C \theta^{2 \alpha i} \Phi_0 , \qquad |P_{T_{i+1}} - P_{T_i}| \le C \theta^{\alpha i} \Phi_0^{1/2} . $$ {#eq:vrfd-iteration}
第一个界表明过剩量始终低于$\delta_1$，因此迭代不会停止。第二个界给出一个等比级数。所以$T_i$收敛到平面$T(y)$，且满足$|P_{T(y)} - P_{T_i}| \le C \theta^{\alpha i} \Phi_0^{1/2}$。对某个$i$，半径$s \le \frac18$介于$r_{i+1}$和$r_i$之间。因此
$$ E(y, s, T(y)) \le C s^{2\alpha} \Phi_0 \quad \text{for } 0 < s \le \tfrac18 , \qquad |P_{T(y)} - P_T| \le C \Phi_0^{1/2} . $$ {#eq:vrfd-all-scales}

*第2步：Lipschitz图。* 由@eq:vrfd-all-scales得，对所有$y \in M \cap \overline{B}(0, \frac12)$和$0 < s \le \frac18$都有$E(y, s, T) \le C \Phi_0$。当$\delta$很小时，它至多为该引理@lem:vrfd-lipschitz-approximation中的数$\eta$，其中$L = 1$且$h = \frac{1}{16}$。所以好集就是整个$M \cap \overline{B}(0, \frac12)$。由该引理的断言5和断言3，$M \cap Z$是$D$上函数$f$的图象，其中$\operatorname{Lip}(f) \le 1$，且重数为$1$。

*第3步：切平面。* 由@cor:hcov-lebesgue-points，几乎每个$y \in M \cap Z$都是有界函数$y' \mapsto P_{T_{y'}M}$的勒贝格点。$|P_{T_{y'}M} - P_{T(y)}|^2$在$B(y, s)$上的平均值由@eq:vrfd-all-scales趋于$0$。因此对几乎每个$y \in M \cap Z$都有$T_yM = T(y)$。

*第4步：Hölder连续性。* 设$y, y' \in M \cap Z$和$d = |y - y'| \le \frac{1}{16}$。则$B(y, d) \subset B(y', 2d)$，且由@eq:vrfd-lower-mass，$\mu(B(y, d)) \ge c d^m$其中$c = c(m) > 0$。把不等式$|P_{T(y)} - P_{T(y')}|^2 \le 2 |P_S - P_{T(y)}|^2 + 2 |P_S - P_{T(y')}|^2$在$B(y, d)$上积分：
$$ |P_{T(y)} - P_{T(y')}|^2 \le C \big( E(y, d, T(y)) + 2^m E(y', 2d, T(y')) \big) \le C d^{2\alpha} \Phi_0 . $$ {#eq:vrfd-holder-planes}
对于$d > \frac{1}{16}$，同样的界限可由@eq:vrfd-all-scales的第二部分得出。对于$y = z + f(z)$，平面$T(y)$接近$T$，因此它是线性映射$A(z)$的图象$\{ v + A(z) v : v \in T \}$。对于接近$T$的平面，这个映射是投影的光滑函数，且为$0$在$T$上成立。我们有$d \le 2 |z - z'|$。所以
$$ |A(z)| \le C \Phi_0^{1/2} , \qquad |A(z) - A(z')| \le C |z - z'|^\alpha \Phi_0^{1/2} \qquad \text{for } z, z' \in D . $$

*第5步：导数。* 函数$f$是Lipschitz连续的，且由第3步，在$D$中几乎处处有$Df = A$。磨光函数$f_\varepsilon$的导数为$A_\varepsilon$，并且由于$A$连续，$A_\varepsilon \to A$在$D$的紧子集上一致成立。所以$f$属于$C^1$类，且每一点处都有$Df = A$。
:::

在每个接近$x$的$M$点处，而不仅在$x$处，都有这个估计，这正是证明成立的关键。质量界通过单调性和紧致性传递到这些点，常数略大。

若$V$是平稳的，则$f$是梯度为Hölder连续的极小曲面系统的弱解。线性椭圆方程理论进而表明$f$属于$C^\infty$类。我们不需要这一点。

::: pitfall pit:vrfd-hypotheses (需要质量、重数和曲率)
*质量。* 两个距离很小的平面，其过剩量为$0$，且不是相对于一个平面的图象。过$0$且夹角很小的两个平面，其过剩量也很小，且$0$是奇点。两种情况下，质量都约为$2 \omega_m r^m$。

*整个重数。* 设$V$为两个平面，重数为$\frac12$。现在质量约为$\omega_m r^m$，$V$是平稳的，而结论不成立。证明利用了支集上的密度至少为$1$，见@eq:vrfd-lower-mass。

*高斯曲率*。一个平面上放置了许多半径为$\rho$的小球，若这些小球的总面积很小，则这些小球的总质量与多余量接近于平面本身的值。边界$\Lambda r \le \delta$排除了这种情况，因为一个球具有$|\vec H| = \frac m\rho$。
:::

过剩量条件可以去掉。若质量至多为$(1 + \delta) \omega_m r^m$，则存在一个过剩量很小的平面。我们以这种形式陈述结论。

::: theorem thm:vrfd-allard-mass (阿尔拉德的结果，只有质量条件) {lean="none: Mathlib has no varifolds"}
设$0 < \alpha < 1$。存在一个只依赖于$n, m, \alpha$的$\delta > 0$，使得以下结论成立。设$V$是$B(x, r)$中的整变分流形，平均曲率不超过$\Lambda$，支撑中含有$x$，且$\Lambda r \le \delta$、$\lVert V \rVert(B(x, r)) \le (1 + \delta) \, \omega_m r^m$。则$\lVert V \rVert$在$B(x, \frac r2)$中的支撑是某个$m$维平面上的$C^{1,\alpha}$类函数的图象的一部分。
:::

证明见@allard1972，用其他方法的证明见@dephilippisgasparettoschulze2024。讲义@delellis2018证明了一个平均曲率有界、过剩量很小的版本。从该版本推出我们的结论，有一种方法用到@thm:vrfd-integral-compactness。构造一列反例，使其整极限的商为常数$1$，再证明该极限是平面。

::: check chk:vrfd-allard
1. 在证明@thm:vrfd-decay时，为何平面必须从$T$变为$T'$？
2. 证明@thm:vrfd-allard中的哪一步对$\alpha = 1$不成立？
3. $B(0, 1)$中的一个平稳整变分流形在$0$处的密度为$1$。能否推出：$0$有一个邻域，在其中$V$是$C^1$类的图象？
:::
