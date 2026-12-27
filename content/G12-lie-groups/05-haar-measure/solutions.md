---
title: 答案与解法
---

## 自我检测

::: answer chk:lhaa-opening
1. 是的，根据@eq:lhaa-angle，概率是$1 - (\frac{\pi}{2} - 1)/\pi = \frac12 + \frac1\pi \approx 0.818$。
2. 实部绝对值至少为$\cos 5^\circ$的点，因为$q$和$-q$表示相同的旋转。
3. 是的，映射$q \mapsto qp$在$\mathbb{R}^4$上是线性的，并且保持长度，因此它也保持$\sigma$。
:::

::: answer chk:lhaa-existence
1. 在两次交换积分次序时用到，以及在我们证明$D$是博雷尔函数的地方用到。每次使用@thm:fub-tonelli时都需要σ有限测度。
2. 微分形式$a^{-1}da \wedge a^{-1}db$。两个因子都是左不变的。
3. 对$h \in H$和博雷尔集$A \subseteq H$，有$hA \subseteq H$和$\mu_G(hA) = \mu_G(A)$。$H$的紧子集测度有限，且$\mu_G(H) > 0$，因为$H$是开集且非空。
:::

::: answer chk:lhaa-modular
1. $3$，$6$和$\frac32$。
2. 由@prop:lhaa-modular和@eq:gliea-ad-exp，得$\Delta_G(\exp X) = e^{-\operatorname{tr}\operatorname{ad} X}$。若$\Delta_G = 1$，则所有这些迹都是$0$。若它们是$0$，则对所有$\exp X$都有$\Delta_G = 1$，而这些元素生成$G$。
3. 当$n \ge 2$时，代数$\mathfrak{sl}(n, \mathbb{R})$是半单的；当$n = 1$时，该群只有一个元素。当$GL(n, \mathbb{R})$时，映射$\operatorname{Ad}(g)$在$n \times n$矩阵上是$X \mapsto gXg^{-1}$的，其行列式为$(\det g)^n(\det g)^{-n} = 1$。
:::

::: answer chk:lhaa-formulas
1. $\beta$接近$0$或$\pi$的那些。它们使$\mathbf{e}_3$几乎不变或几乎反向。
2. $j(X) = |(1 - e^{-x})/x|$在$x = 0$处取值为$1$。右哈尔测度的密度为$j(-X) = |(e^x - 1)/x|$。
3. 映射$\exp$在那里不是单射。绕$\mathbf{n}$转$\theta > \pi$等于绕$-\mathbf{n}$转$2\pi - \theta$。该公式会几乎把所有旋转计算两次，得到的总质量为$16\pi^2$。
:::

::: answer chk:lhaa-quotients
1. $\mu_G$是勒贝格测度，而$\mu_H$是元素的个数。因此$\lambda$是正方形$[0, 1)^2$上的勒贝格测度，该公式表示$\int_{\mathbb{R}^2} f \, dx = \int_{[0,1)^2} \sum_{k \in \mathbb{Z}^2} f(x + k) \, dx$。
2. 由@cor:gsub-quotient-group，$G/H$是李群。元素$g$对它作左乘$gH$的作用。所以$G/H$的左哈尔测度是$G$不变的，而由@thm:lhaa-quotient-measure，$H$上的测度为$\Delta_G = \Delta_H$。
3. 不是。若两点的角度为$s$和$t$，则$|p| = r|\cos\frac{s - t}{2}|$。它在$[0, r]$上不是均匀分布。例如，$|p| \le r/2$的概率是$\frac13$，不是$\frac12$。
:::

::: answer chk:lhaa-averaging
1. 这个积分是有限的，因为被积函数在有限测度的紧集上连续。该测度是右不变的，因为$G$是单模的。
2. 平均值与所有旋转可交换，所以由@ex:lhaa-trace，它是$cI$的形式。它的迹是$B$。因此它等于$\frac13(\operatorname{tr} B)I$。
3. 不对。中心是$0$，所以由@thm:lhaa-compact-algebra，$\kappa$应是负定的。但当$v_2$满足$[v_1, v_2] = v_2$时，有$(\operatorname{ad} v_2)^2 = 0$，所以$\kappa(v_2, v_2) = 0$。
:::

::: answer chk:lhaa-random
1. 它是$0$。从右边乘以$\operatorname{diag}(-1, 1, \dots, 1)$。这会改变$g_{11}$的符号，而不改变$g_{12}$的符号。
2. “不变”这一步，针对$n \ge 2$。密度在立方体上为常数，在立方体外为$0$，而$M \mapsto AM$不保持立方体。
3. 当$i \ne j$时，将第$i$行变号可得$g_{ii}g_{jj}$的平均值为$0$。所以平均值是$n \cdot \frac1n = 1$。
:::

::: answer chk:lhaa-computing
1. 当$n$为奇数时，因为行列式为$(-1)^{n-1}$的概率是$1$。
2. $2 + 3 + \dots + n = \frac{n(n + 1)}{2} - 1$与$n^2$对比。
3. 满足$|x| > 1$的点，以及$x = 0$的点。其他点在球内均匀分布，所以它们的方向在$S^3$上均匀分布。
:::

## 练习题

::: solution exr:lhaa-real-complex
乘以$c$在$\mathbb{R}$上的行列式为$c$，在$\mathbb{C} = \mathbb{R}^2$上的行列式为$|c|^2$。所以由@thm:cvar-change-of-variables，$\frac{dx}{|x|}$和$\frac{dx \, dy}{x^2 + y^2}$是哈尔测度。
:::

::: solution exr:lhaa-other-coordinates
如同@ex:lhaa-axb，测度$da \, db/a^2$和$da \, db/|a|$是$a \ne 0$的左哈尔测度和右哈尔测度。这里$b = as$。对固定的$a$，作为测度有$db = |a| \, ds$，所以$da \, db = |a| \, da \, ds$。左哈尔测度是$\frac{da \, ds}{|a|}$，右哈尔测度是$da \, ds$。
:::

::: solution exr:lhaa-gl
按$x_{11}, x_{21}, x_{12}, x_{22}$的顺序，映射$x \mapsto gx$的矩阵是$\begin{pmatrix} g & 0 \\ 0 & g \end{pmatrix}$。按$x_{11}, x_{12}, x_{21}, x_{22}$的顺序，映射$x \mapsto xg$的矩阵是$\begin{pmatrix} g^{\mathsf{T}} & 0 \\ 0 & g^{\mathsf{T}} \end{pmatrix}$。两者都有行列式$(\det g)^2$。因子$|\det x|^{-2}$在两种情况下都乘以$|\det g|^{-2}$，因此测度不变。

具有复行列式$d$的复线性映射，其实行列式为$|d|^2$。因此，$x \mapsto gx$在$\mathbb{C}^{n^2}$上的实行列式为$|\det g|^{2n}$，哈拉测度为$|\det x|^{-2n} \, dx$。
:::

::: solution exr:lhaa-traces
设 $c = \cos\theta$，因此 $\operatorname{tr} g = 1 + 2c$ 的密度为 $(1 - c)/\pi$，属于 $\theta$。在 $[0, \pi]$ 上，$c$、$c^2$ 和 $c^3$ 的均匀密度 $1/\pi$ 的期望值分别为 $0$、$\frac12$ 和 $0$。我们有 $(1 + 2c)(1 - c) = 1 + c - 2c^2$，其期望为 $0$，以及 $(1 + 2c)^2(1 - c) = 1 + 3c - 4c^3$，其期望为 $1$。第二个数值与 @ex:lhaa-trace 一致。
:::

::: solution exr:lhaa-triangular
$G$是上三角矩阵空间中的开集。设$g \in G$的对角线为$s_1, \dots, s_n$。映射$x \mapsto gx$通过$g$的左上$j \times j$子块作用于列$(x_{1j}, \dots, x_{jj})$。其行列式为$\prod_j s_1 \cdots s_j = \prod_i s_i^{n-i+1}$。映射$x \mapsto xg$通过右下块作用于行$(x_{ii}, \dots, x_{in})$，因此其行列式为$\prod_i s_i \cdots s_n = \prod_i s_i^i$。乘积$gx$的对角线为$s_it_i$。因此左、右哈拉测度分别是
$$ \prod_i t_i^{-(n-i+1)} \, dx \qquad \text{and} \qquad \prod_i t_i^{-i} \, dx . $$
根据@prop:lhaa-modular的第2部分，第二个是第一个的$\Delta_G^{-1}$倍，相差一个在$e$处为$1$的因子。因此$\Delta_G(x) = \prod_i t_i^{2i-n-1}$。当$n = 2$时，这等于$t_2/t_1$。
:::

::: solution exr:lhaa-small-angle
由@eq:lhaa-angle可知，概率为$(t - \sin t)/\pi$。由于$\sin t = t - t^3/6 + \cdots$，这约为$t^3/(6\pi)$。在旋转向量球中，当$\theta$较小时，密度@eq:lhaa-so3-density接近$1$。半径为$t$的球体积为$\frac43\pi t^3$，总质量为$8\pi^2$。其商为$t^3/(6\pi)$。

对于中位数，我们解$t - \sin t = \frac{\pi}{2}$，得到$t \approx 2.30988$，即$132.35^\circ$。
:::

::: solution exr:lhaa-line-measure
群$M$可迁地作用于直线，满足$\varphi$和$p$的直线是$M/H$的点，其中$H$是把一条直线映到自身的运动的闭群。由@ex:lhaa-lines可知，测度$dp \, d\varphi$是不变Radon测度。因此由@thm:lhaa-quotient-measure可知，其他每个测度都是它的倍数。

测度$|p| \, dp \, d\varphi$不是不变的。满足$|p| \le 1$的直线对该测度的测度为$\pi$。满足$0 < |v| \le 1$的平移$v$把直线映到满足$|p - s| \le 1$的直线，其中$s = v_1\cos\varphi + v_2\sin\varphi$。对固定的$\varphi$，有$\int_{s-1}^{s+1} |p| \, dp = 1 + s^2$。因此平移后的测度为$\int_0^\pi (1 + s^2) \, d\varphi > \pi$。该测度来自另一种随机选择：从$0$作垂线的垂足是圆盘上的均匀点。
:::

::: solution exr:lhaa-perfect
$\Delta_G$是到交换群的同态。因此它在每个换位子$xyx^{-1}y^{-1}$上取值为$1$，从而在它们生成的群上也取该值。

若$\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$，则每个$\operatorname{ad} X$都是映射$\operatorname{ad}[Y, Z] = \operatorname{ad} Y\operatorname{ad} Z - \operatorname{ad} Z\operatorname{ad} Y$的和，这些映射的迹为$0$。因此$\det\operatorname{Ad}(\exp X) = e^{\operatorname{tr}\operatorname{ad} X} = 1$。元素$\exp X$生成连通群$G$，且$\Delta_G = 1$。
:::

::: solution exr:lhaa-unique-product
设$\langle\ ,\ \rangle$和$\langle\ ,\ \rangle'$为不变的数量积。存在一个$\mathfrak{g}$上的映射$S$，对第一个数量积对称，且满足$\langle X, Y \rangle' = \langle SX, Y \rangle$。对所有$X, Y, Z$，
$$ \langle S[X, Y], Z \rangle = \langle [X, Y], Z \rangle' = -\langle Y, [X, Z] \rangle' = -\langle SY, [X, Z] \rangle = \langle [X, SY], Z \rangle . $$
所以$S$与所有$\operatorname{ad} X$可交换。$S$有实特征值$c$，其特征空间是一个非$0$的理想。因此该特征空间是$\mathfrak{g}$，且$\langle X, Y \rangle' = c\langle X, Y \rangle$。

在带向量积的$\mathfrak{su}(2) \cong \mathbb{R}^3$上，包含$X \ne 0$的理想包含所有与$X$正交的向量，从而包含所有向量。因此第一部分适用。$-\kappa$和$-\operatorname{tr}(XY) = \operatorname{tr}(XY^*)$都是不变的数量积。设$X = \frac12\operatorname{diag}(i, -i)$。$\operatorname{ad} X$的特徵值为$0$和$\pm i$，所以$\kappa(X, X) = -2$。又有$\operatorname{tr} X^2 = -\frac12$。因此$-\kappa(X, Y) = -4\operatorname{tr}(XY)$。
:::

::: solution exr:lhaa-su2-mass
我们取虚四元数的一组基$i, j, k$。它在$\mathbb{R}^4$中正交归一，且左乘保持长度，因此$|\omega|$是曲面测度$\sigma$。对单位向量$\mathbf{n}$，有$\exp(t\mathbf{n}) = \cos t + \sin t \, \mathbf{n}$。因此$\exp$在球体$|X| < \pi$上是单射，其像为$S^3$除去点$-1$。由于$[X, Y] = XY - YX = 2X \times Y$，$\operatorname{ad} X$在$|X| = t$处的特征值为$0$和$\pm 2it$。因此$j(X) = (\sin t/t)^2$，总质量为
$$ \int_0^\pi 4\pi t^2 \, \frac{\sin^2 t}{t^2} \, dt = 4\pi \cdot \frac{\pi}{2} = 2\pi^2 . $$
同态$\rho$将$\exp(t\mathbf{n})$映射为绕$\mathbf{n}$旋转$2t$。因此$d\rho$使每个向量加倍，并将体积乘以$8$，而$\rho$每个值出现两次。这得到$\frac12 \cdot 8 \cdot 2\pi^2 = 8\pi^2$。
:::

::: solution exr:lhaa-first-coordinate
我们仿照@ex:lhaa-angle论证。设$u_1 = \cos\psi$满足$0 < \psi < \pi$。具有固定$\psi$的点构成一个$n - 2$维、半径为$\sin\psi$的球面。因此$\psi$的密度是$\sin^{n-2}\psi$的倍数。当$x = \cos\psi$且$|dx| = \sin\psi \, d\psi$时，$u_1$在$(-1, 1)$上的密度是$(1 - x^2)^{(n-3)/2}$的倍数。总质量必须为$1$，因此得到
$$ n = 2 \colon \; \frac{1}{\pi\sqrt{1 - x^2}} , \qquad n = 3 \colon \; \frac12 , \qquad n = 4 \colon \; \frac2\pi\sqrt{1 - x^2} . $$
只有在$n = 3$时，$u_1$才是均匀的。这与$\cos\beta$在@ex:lhaa-euler中的情况相符。
:::

::: solution exr:lhaa-fixed-point
选择$x_0 \in C$，并设$p = \int_G gx_0 \, dg \in \mathbb{R}^N$。

$p$在$C$内。若不然，设$c$为$C$上离$p$最近的点，且设$\ell(x) = \langle x - c, p - c \rangle$。则$\ell \le 0$在$C$上，因为$C$是凸的，且$\ell(p) > 0$。但$\ell(p) = \int_G \ell(gx_0) \, dg \le 0$，矛盾。

$p$是固定的。设$h \in G$。我们把$x \mapsto hx$延拓为仿射映射。在$C$中选取仿射无关的点$c_0, \dots, c_k$，使它们与$C$有相同的仿射包$E$，并令$T$为$E$上的仿射映射，满足$Tc_i = hc_i$。点$x \in C$可写成$\sum_i s_ic_i$，其中$\sum_i s_i = 1$。我们把含$s_i < 0$的项移到$x$的一侧，再除以这一侧数字之和。这样得到$C$中点的两个组合相等，其系数$\ge 0$，系数和均为$1$。映射$h$保持这样的组合，这由对点数的归纳可得。因此$hx = \sum_i s_i \, hc_i = Tx$。现在
$$ hp = Tp = \int_G T(gx_0) \, dg = \int_G hgx_0 \, dg = p . $$

*定理。* $G$在对称（或埃尔米特）形式空间$B$上以线性方式作用于$V$，由$(gB)(v, w) = B(\rho(g)^{-1}v, \rho(g)^{-1}w)$给出。设$B_0$为一个标量积，令$C$为所有和式$\sum_i s_i \, g_iB_0$的闭包，其中$s_i \ge 0$与$\sum_i s_i = 1$均为元素。它是一个凸集，且$G$保持该集合不变。$B_0$的轨道是紧致的，因此$C$有界，从而是紧致的。在$V$上固定一个范数。连续函数$(gB_0)(v, v)$在所有$g \in G$与$|v| = 1$构成的紧致集合上取得最小值$m > 0$。所以$B(v, v) \ge m$对所有$B \in C$与$|v| = 1$成立。$C$中的一个不动点是一个不变的标量积。
:::

::: solution exr:lhaa-spheres
$S^0 = \{1, -1\}$、$S^1$和$S^3 = SU(2)$都是李群。设$G$是一个微分同胚于$S^n$且$n \ge 2$的李群。它是紧致连通的。

1. 设$\alpha$是定义在$\mathfrak{g}$上的线性形式，且在所有括号上满足$0$。作为左不变的$1$-形式，它由@eq:lgp-maurer-cartan闭合，这意味着$d\alpha(X, Y) = -\alpha([X, Y])$。由于$H^1(S^n) = 0$（@thm:drc-spheres），故对函数$f$有$\alpha = df$。在$f$的极大值点处，形式$\alpha$为$0$，且由于它是左不变的，因此有$\alpha = 0$。所以$[\mathfrak{g}, \mathfrak{g}] = \mathfrak{g}$。
2. 取一个在$\operatorname{Ad}(G)$下不变的标量积，令$\varphi(X, Y, Z) = \langle [X, Y], Z \rangle$。当交换$X$与$Y$时，它改变符号。由@eq:lhaa-invariant得$\varphi(X, Y, Z) = -\langle Y, [X, Z] \rangle = -\varphi(X, Z, Y)$。因此$\varphi$是交错的。它不是$0$，因为某些$[X, Y]$不等于$0$，我们可以取$Z = [X, Y]$。令$\varphi$也表示具有该值在$e$处的左不变$3$-形式。由@prop:lhaa-modular的证明可知，$R_g^*\varphi$是具有值$\varphi(\operatorname{Ad}(g^{-1})X, \operatorname{Ad}(g^{-1})Y, \operatorname{Ad}(g^{-1})Z)$在$e$处的左不变形式。这即是$\varphi(X, Y, Z)$，因为$\operatorname{Ad}(g^{-1})$保持括号和标量积。
3. 设$\omega$是一个$k$-形式，且两侧不变，并设$\iota(g) = g^{-1}$。由于$\iota \circ L_g = R_{g^{-1}} \circ \iota$和$\iota \circ R_g = L_{g^{-1}} \circ \iota$，形式$\iota^*\omega$也两侧不变。$\iota$在$e$处的微分是$-1$。因此$\iota^*\omega = (-1)^k\omega$在$e$处成立，从而处处成立。形式$d\omega$是一个$(k + 1)$-形式，且两侧不变。因此$(-1)^{k+1}d\omega = \iota^*d\omega = d\iota^*\omega = (-1)^kd\omega$，且$d\omega = 0$。
4. 假设 $\varphi = d\eta$。设 $\bar\eta = \int_G\int_G L_g^*R_h^*\eta \, dg \, dh$，其中积分取为各点处的值。被积函数是光滑的，且 $G$ 是紧致的，所以可以在积分号下求导。我们得到 $d\bar\eta = \int_G\int_G L_g^*R_h^*\varphi \, dg \, dh = \varphi$。形式 $\bar\eta$ 从两侧看都是不变的，因为 $dg$ 和 $dh$ 是不变的。由第3步可知它是闭形式，所以 $\varphi = 0$，矛盾。

所以$\varphi$是一个闭形式但不是恰当形式，且$H^3(S^n) \ne 0$。由@thm:drc-spheres$n = 3$。
:::

::: solution exr:lhaa-finite-quotient
由@thm:lhaa-quotient-measure$\Delta_G = \Delta_H = 1$在$H$上成立。因此$\delta(gH) = \Delta_G(g)$是定义在$G/H$上的连续函数。设$\nu(B) = \lambda(\delta^{-1}(B))$对博雷尔集$B \subseteq (0, \infty)$成立。这是一个有限测度且不是$0$。由于$\delta(g \cdot xH) = \Delta_G(g)\delta(xH)$且$\lambda$保持不变，故$\nu(\Delta_G(g)B) = \nu(B)$对所有$g \in G$成立。

假设$\Delta_G$并非处处等于$1$。那么存在一个$g$使得$c = \Delta_G(g) > 1$。区间$[c^k, c^{k+1})$（$k \in \mathbb{Z}$）两两不交，覆盖$(0, \infty)$，且对每个$\nu$它们的测度都相同。所以$\nu$的总质量为$0$或$\infty$，矛盾。

离散子群$\Gamma$是闭的且是单模的。由映射$ax + b$构成的群$G$不是单模的。因此，对任何离散子群$\Gamma$，$G/\Gamma$都没有总质量有限、且不为$0$的不变测度。
:::

::: solution exr:lhaa-crofton
1\. 设$u(\varphi) = (\cos\varphi, \sin\varphi)$，$h_\varphi(s) = c(s) \cdot u(\varphi)$。则$n(p, \varphi)$是满足$h_\varphi(s) = p$的$s$的个数。把$[0, L]$切成$2^m$个互不相交的区间$I_1, \dots, I_{2^m}$，其长度为$L/2^m$，每个区间都是上一步中某个区间的一半。设$N_m(p, \varphi)$是满足$p \in h_\varphi(I_j)$的$j$的个数。这些数$N_m$递增趋于$n$，因为当$m$很大时，不同的解$s$位于不同的区间中。

满足 $p \in h_\varphi(I_j)$ 的 $(p, \varphi)$ 的集合，是 $I_j \times [0, \pi)$ 在一个连续映射下的像。$I_j \times [0, \pi)$ 是可数个紧集的并，所以这个像是博雷尔集。因此 $N_m$ 和 $n$ 是博雷尔函数。固定 $\varphi$ 和 $h = h_\varphi$，集合 $h(I_j)$ 是一个区间，其长度 $l_j$ 满足
$$ |h(b_j) - h(a_j)| \le l_j \le \int_{I_j} |h'(s)| \, ds , $$
其中$a_j$和$b_j$是$I_j$的两端。由中值定理，左边等于$|h'(\xi_j)|(b_j - a_j)$，其中$\xi_j$位于$a_j$与$b_j$之间。因此，对$j$求和时，左边各项之和是$|h'|$的一个黎曼和，它趋于$\int_0^L |h'| \, ds$。由单调收敛定理
$$ \int_{\mathbb{R}} n(p, \varphi) \, dp = \lim_m \sum_j l_j = \int_0^L |c'(s) \cdot u(\varphi)| \, ds . $$
设 $c'(s) = u(\psi)$。则 $c'(s) \cdot u(\varphi) = \cos(\varphi - \psi)$，且 $\int_0^\pi |\cos(\varphi - \psi)| \, d\varphi = 2$。所以 @thm:fub-tonelli给出
$$ \int_0^\pi\int_{\mathbb{R}} n(p, \varphi) \, dp \, d\varphi = \int_0^L\int_0^\pi |c'(s) \cdot u(\varphi)| \, d\varphi \, ds = 2L . $$

2\. 固定$\varphi$。对$x \in B$的值$x \cdot u(\varphi)$构成一个区间$[p_1, p_2]$，而对内点$x$的值构成开区间$(p_1, p_2)$。因此对于与$B$相交的几乎所有直线，直线$\ell$都含有内点$x$。于是$\ell \cap B$是一条线段，且$x$在其中内部。该线段除两端外的所有点都是$B$的内点，因为$B$包含由该端点和以$x$为圆心的圆盘所张成的凸集。所以$\ell$与边界的交点恰有两个。该曲线经过每个边界点一次，但点$c(0) = c(L)$除外。过$c(0)$的直线测度为零，因为对每个$\varphi$都有一个$p$。所以对与$B$相交的几乎所有直线都有$n = 2$。不与$B$相交的直线满足$n = 0$。由第 1 步，与$B$相交的直线的测度为$\frac12 \cdot 2L = L$。

每一条与$B_1$相交的直线也与$B_2$相交。所以由步骤2得$L_1 \le L_2$。
:::

::: solution exr:lhaa-unitary-moments
用固定的幺正矩阵从左边或右边乘 $u$，均值不变。对置换矩阵来说，这意味着可以置换行和列。

1. 乘以 $e^{it}I$。$u_{ij}$ 的均值对所有 $t$ 都乘以 $e^{it}$，所以它是 $0$。从左边乘以 $\operatorname{diag}(e^{it_1}, \dots, e^{it_n})$。$u_{ij}\overline{u_{kl}}$ 的均值乘以 $e^{i(t_i - t_k)}$，所以当 $i \ne k$ 时它是 $0$。从右边乘，对 $j \ne l$ 得到同样的结果。$|u_{ij}|^2$ 的均值都相等，且对 $j$ 求和为 $1$。所以 $u_{ij}\overline{u_{kl}}$ 的均值在 $(i, j) = (k, l)$ 时为 $\frac1n$，其他情形为 $0$。
2. 设$a$和$b$分别为$|u_{11}|^4$的均值，以及对$n \ge 2$，为$|u_{11}|^2|u_{12}|^2$的均值。将前两列旋转$45^\circ$，则$u_{11}$被替换为$(x + y)/\sqrt2$，其中$x = u_{11}$，$y = u_{12}$。所以$4a$是下述量的均值
$$ |x + y|^4 = |x|^4 + |y|^4 + 2|x|^2|y|^2 + 4(\operatorname{Re} x\bar y)^2 + 4(|x|^2 + |y|^2)\operatorname{Re} x\bar y . $$
我们可以将$x$乘以$e^{it}$，而不改变均值。所以最后一项的均值为$0$，而$4(\operatorname{Re} x\bar y)^2 = 2|x|^2|y|^2 + 2\operatorname{Re}(x^2\bar y^2)$的均值为$2b$。我们得到$4a = 2a + 4b$，即$a = 2b$。$|u_{11}|^2\sum_j |u_{1j}|^2 = |u_{11}|^2$的均值为$a + (n - 1)b = \frac1n$。所以$b = \frac{1}{n(n + 1)}$且$a = \frac{2}{n(n + 1)}$。当$n = 1$时，第二个公式给出$a = 1$，这是正确的。
3. 同样的步骤，将行与列互换，可得$|u_{11}|^2|u_{21}|^2$的平均值也是$b$。设$e$为$|u_{11}|^2|u_{22}|^2$的平均值。$|u_{11}|^2\sum_j |u_{2j}|^2 = |u_{11}|^2$的平均值是$b + (n - 1)e = \frac1n$。因此$e = \frac{1}{n^2 - 1}$。前两行相互正交，所以$\sum_j u_{1j}\overline{u_{2j}} = 0$。我们将此式乘以$u_{22}\overline{u_{12}}$并取平均。含有$j = 2$的项得到$b$。其余每一个$n - 1$项的平均值都是$f$，与含有$j = 1$的项相同，该项即所求乘积。所以$b + (n - 1)f = 0$和$f = -\frac{1}{n(n^2 - 1)}$。
:::

::: solution exr:lhaa-two-laws
程序包 `examples/G12/haar` 包含这些函数：`AxisAngle` 用于第一定律，`RandomRotation` 用于第二定律，`Turn` 用于旋转 $h$，以及 `Times` 和 `Angle`。用种子 $1$，测试 `TestTwoLaws` 得到这些均值角：

| 定律 | $g$ 的均值角 | $hg$ 的均值角 |
| --- | --- | --- |
| 均匀轴和角 | $89.92^\circ$ | $114.15^\circ$ |
| 哈尔测度 | $126.34^\circ$ | $126.57^\circ$ |

标准误差在$0.11^\circ$到$0.17^\circ$之间。所以第一定律是不变的（不满足不变性）。对第二定律，两个均值在$1.3$个标准误差内都与$126.48^\circ$一致。
:::

::: solution exr:lhaa-lean
库为$(0, \infty)$上的积分提供了代换$x \to cx$。我们把它应用于$f(x)/x$，并用$\frac{1}{cx} = \frac1c \cdot \frac1x$。

```lean
import Mathlib.MeasureTheory.Integral.IntegralEqImproper

open MeasureTheory Set

example (f : ℝ → ℝ) {c : ℝ} (hc : 0 < c) :
    ∫ x in Ioi 0, f (c * x) * x⁻¹ = ∫ x in Ioi 0, f x * x⁻¹ := by
  have h := integral_comp_mul_left_Ioi (fun x => f x * x⁻¹) 0 hc
  have e : ∀ x, f (c * x) * (c * x)⁻¹ = c⁻¹ * (f (c * x) * x⁻¹) := by
    intro x
    rw [mul_inv]
    ring
  simp only [e, integral_const_mul, mul_zero, smul_eq_mul] at h
  exact mul_left_cancel₀ (inv_ne_zero hc.ne') h
```
:::
