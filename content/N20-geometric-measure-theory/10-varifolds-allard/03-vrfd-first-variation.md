---
title: 第一变分
---

肥皂膜在静止时，意味着任何微小运动都不会使其面积减小。为了检验这一点，我们用一个向量场移动空间，并对面积求导。@fig:vrfd-variation展示了一条曲线及其在微小运动下的像。

设$X \in C_c^1(U; \mathbb{R}^n)$为一个向量场。$X$沿平面$S$的散度是
$$ \operatorname{div}_S X(x) = \operatorname{tr}(P_S \, DX(x)) = \sum_{i=1}^m \tau_i \cdot DX(x) \tau_i , $$ {#eq:vrfd-divergence}
其中$\tau_1, \dots, \tau_m$是$S$的一个正交归一基。对于$m = n$，这就是普通的散度。

::: figure fig:vrfd-variation {fig=n20-vrfd-variation width=0.95}
(a) 一条弧及其在$\varphi_t = \mathrm{id} + tX$下的像，向量场$tX$用箭头画出。(b) 圆周的向量$\vec H$指向圆心。向外的向量场会使圆周变长。(c) 对线段，一阶变分只看两个端点，用向外的单位向量表示。
:::

::: theorem thm:vrfd-first-variation (质量的导数) {lean="none: Mathlib has no varifolds"}
设$V$是$U$中的一个$m$维变分流形，设$X \in C_c^1(U; \mathbb{R}^n)$，并设$K \subset U$是包含$X$的支集的紧集。当$|t|$很小时，映射$\varphi_t(x) = x + tX(x)$是$U$到自身的微分同胚，并且$\varphi_t(K) = K$，且
$$ \frac{d}{dt} \Big|_{t = 0} \lVert (\varphi_t)_\# V \rVert(K) = \int \operatorname{div}_S X(x) \, dV(x, S) . $$ {#eq:vrfd-first-variation}
:::

::: proof
*地图。* 将 $X$ 由 $0$ 延拓至 $\mathbb{R}^n$。它属于 $C^1$ 类，具有利普希茨常数 $L$。设 $|t| L < 1$。则 $|\varphi_t(x) - \varphi_t(y)| \ge (1 - |t|L) |x - y|$，因此 $\varphi_t$ 是单射，且其导数可逆。由反函数定理，$\mathbb{R}^n$ 的像集是开集。它也是闭集，因为 $|\varphi_t(x)| \to \infty$ 对于 $|x| \to \infty$ 成立。所以 $\varphi_t$ 是 $\mathbb{R}^n$ 上的微分同胚。它在 $X$ 的支撑集外恒为恒等映射，因此将支撑集映射到自身。所以它将 $K$ 映射到 $K$，并将 $U$ 映射到 $U$。

*雅可比式*。设$\tau_1, \dots, \tau_m$为$S$的一个正交基。则$D\varphi_t \tau_i = \tau_i + t \, DX \tau_i$，且
$$ J_S \varphi_t(x)^2 = \det \big( \delta_{ij} + t (\tau_i \cdot DX \tau_j + \tau_j \cdot DX \tau_i) + t^2 \, DX\tau_i \cdot DX\tau_j \big) = 1 + 2t \operatorname{div}_S X(x) + t^2 R , $$
其中$|R|$的界仅依赖于$n$和$\sup |DX|$，对$|t| \le 1$成立。因此，当$|t|$较小时，有$J_S \varphi_t(x) = 1 + t \operatorname{div}_S X(x) + t^2 R'$，且对所有$x$和$S$，有$|R'| \le C$。

*质量。* 由@eq:vrfd-image和$\varphi_t^{-1}(K) = K$可得$\lVert (\varphi_t)_\# V \rVert(K) = \int_{K \times \mathbf{G}(n, m)} J_S \varphi_t(x) \, dV$。这个量与$\lVert V \rVert(K) + t \int \operatorname{div}_S X \, dV$至多相差$C t^2 \lVert V \rVert(K)$。
:::

其他运动 $\varphi_t = \mathrm{id} + tX + o(t)$（在 $C^1$ 范数下，误差为 $o(t)$）给出相同的导数。因此，$X$ 的流也给出这个导数。

::: definition def:vrfd-first-variation (一阶变分) {lean="none: Mathlib has no varifolds"}
**变流形的一阶变分** $V$是线性映射
$$ \delta V(X) = \int \operatorname{div}_S X(x) \, dV(x, S) \qquad \text{for } X \in C_c^1(U; \mathbb{R}^n) . $$ {#eq:vrfd-delta}
对开集$W \subset U$设$|\delta V|(W) = \sup \{ \delta V(X) : X \in C_c^1(W; \mathbb{R}^n), \, |X| \le 1 \}$。若对每个开集$W \Subset U$都有$|\delta V|(W) < \infty$，则称它*局部有界*。若$\delta V = 0$，则$V$是**平稳变流形**。
:::

若$\delta V$局部有界，则它按稠密性延拓到$C_c(U; \mathbb{R}^n)$，且@thm:hcov-vector-riesz用向量测度表示它。最有用的情形是：这个测度关于权重有密度。

::: definition def:vrfd-mean-curvature (广义平均曲率) {lean="none: Mathlib has no varifolds"}
设$\vec H \colon U \to \mathbb{R}^n$对$\lVert V \rVert$局部可积。如果
$$ \delta V(X) = - \int \vec H \cdot X \, d\lVert V \rVert \qquad \text{for all } X \in C_c^1(U; \mathbb{R}^n) , $$ {#eq:vrfd-mean-curvature}
则$\vec H$是$V$的**广义平均曲率**。设$\Lambda \ge 0$。变流形$V$的*平均曲率有界于$\Lambda$*，是指存在这样的$\vec H$，使得$|\vec H| \le \Lambda$对$\lVert V \rVert$几乎处处成立。
:::

向量$\vec H$在$\lVert V \rVert$为零的集合之外是唯一的。定义说明$\delta V$没有其他部分。与“平均曲率有界于$\Lambda$”等价的是不等式
$$ |\delta V(X)| \le \Lambda \int |X| \, d\lVert V \rVert \qquad \text{for all } X \in C_c^1(U; \mathbb{R}^n) . $$ {#eq:vrfd-bounded-curvature}
事实上，@eq:vrfd-bounded-curvature对开集$W$给出$|\delta V|(W) \le \Lambda \lVert V \rVert(W)$。所以@thm:hcov-vector-riesz的测度关于$\lVert V \rVert$是绝对连续的，并且由@thm:hcov-differentiation，其密度至多为$\Lambda$。我们在证明中更愿意使用@eq:vrfd-bounded-curvature。它对极限成立，并且不说明$\vec H$指向哪个方向。

## 光滑曲面

对光滑曲面，@eq:vrfd-mean-curvature中的符号给出通常的向量。设$M \subset U$是类$C^2$的相对闭子流形，可以带边界$\partial M$。设$\tau_1, \dots, \tau_m$是在$x \in M$附近为类$C^1$的切向量场，并且在每一点处正交归一。*平均曲率向量*是
$$ \vec H = \Big( \sum_{i=1}^m D_{\tau_i} \tau_i \Big)^\perp , $$ {#eq:vrfd-smooth-curvature}
其中 $\perp$ 表示与 $T_xM$ 正交的部分。在 $\partial M$ 的一点处，*外余法向量* $\nu$ 是与 $M$ 相切、与 $\partial M$ 正交、指向 $M$ 外侧的单位向量。

::: proposition prop:vrfd-smooth (光滑曲面的第一变分) {lean="none: Mathlib has no varifolds"}
对于$V = \mathbf{v}(M)$和$X \in C_c^1(U; \mathbb{R}^n)$
$$ \delta V(X) = - \int_M \vec H \cdot X \, d\mathcal{H}^m + \int_{\partial M} X \cdot \nu \, d\mathcal{H}^{m-1} . $$ {#eq:vrfd-smooth}
:::

::: proof
两边关于$X$都是线性的。利用单位分解，可以假设$X$的支集位于一个类$C^2$的坐标图$g \colon G \to M$的像中，其中$G$是$\mathbb{R}^m$或半空间$u_m \ge 0$中的开集。把$X = X^T + X^\perp$写成（与$M$）相切和法向的两部分。这两部分在$M$上都是类$C^1$的。

*法向部分。* 由$X^\perp \cdot \tau_i = 0$得$\tau_i \cdot D_{\tau_i} X^\perp = - X^\perp \cdot D_{\tau_i} \tau_i$。对$i$求和得$\operatorname{div}_{T_xM} X^\perp = - X \cdot \vec H$。特别地，$\vec H$与向量场$\tau_i$的选择无关。

*切向部分。* 设$g_{ij} = \partial_i g \cdot \partial_j g$，设$(g^{ij})$为逆矩阵，且$\gamma = \sqrt{\det(g_{ij})}$。将$X^T = \sum_i a_i \partial_i g$表示为函数$a_i$的类$C^1$，且在$G$内具有紧支集。切平面上的散度为
$$ \sum_{i, j} g^{ij} \, \partial_i X^T \cdot \partial_j g = \sum_i \partial_i a_i + \sum_k a_k \sum_{i,j} g^{ij} \, \partial_i \partial_k g \cdot \partial_j g = \sum_i \partial_i a_i + \sum_k a_k \frac{\partial_k \gamma}{\gamma} , $$
因为 $\partial_k g_{ij} = \partial_i \partial_k g \cdot \partial_j g + \partial_j \partial_k g \cdot \partial_i g$ 和 $\partial_k \log \gamma = \frac12 \sum_{i,j} g^{ij} \partial_k g_{ij}$。所以 $M$ 上的积分是 $\int_G \sum_i \partial_i(\gamma a_i) \, du$。如果 $G$ 是 $\mathbb{R}^m$ 中的开集，则它是 $0$。在半空间中，它是 $- \int_{\{u_m = 0\}} \gamma a_m \, du'$。那里的外余法向量是 $\nu = - (g^{mm})^{-1/2} \sum_j g^{mj} \partial_j g$，所以 $X \cdot \nu = - a_m (g^{mm})^{-1/2}$。$\partial M$ 的面积元由克拉默法则给出，为 $\gamma \sqrt{g^{mm}} \, du'$。乘积为 $- \gamma a_m \, du'$。
:::

::: example ex:vrfd-circle (圆与线段)
*圆。* 设 $M$ 是平面内以 $0$ 为圆心、半径为 $R$ 的圆。设 $\tau = (-\sin \frac{s}{R}, \cos \frac{s}{R})$ 为弧长 $s$ 处的切向量，则 $\tau$ 的导数为 $\vec H = - \frac{x}{R^2}$。它指向圆心，长度为 $\frac1R$。作为检验，取在圆附近为 $x$ 的场 $X$。则 $\operatorname{div}_S X = 1$，所以 $\delta \mathbf{v}(M)(X) = 2\pi R$。@eq:vrfd-mean-curvature 的另一边是 $\int_M \frac{x}{R^2} \cdot x \, d\mathcal{H}^1 = 2\pi R$。这也就是长度 $2\pi R(1 + t)$ 的导数。软件包 `varifolds` 对一个有 $2000$ 个顶点的多边形做同样的检验。

*线段。* 设$M$为从$a$到$b$的线段，单位向量为$\tau = \frac{b - a}{|b - a|}$。这里$\vec H = 0$，且在$b$处$\nu = \tau$，在$a$处$\nu = -\tau$。所以
$$ \delta \mathbf{v}(M)(X) = X(b) \cdot \tau - X(a) \cdot \tau . $$ {#eq:vrfd-segment}
在不包含$a$和$b$的开集$U$中，该线段是平稳的。在$\mathbb{R}^2$中则不是，而且它也没有广义平均曲率：$\delta \mathbf{v}(M)$在$a$和$b$处有点质量，而$\lVert \mathbf{v}(M) \rVert$没有。
:::

::: example ex:vrfd-rays (带权重的射线与半平面)
设$u_1, \dots, u_k$是$\mathbb{R}^n$中互不相同的单位向量，设$\theta_i > 0$，并设$V$为变流形$\mathbf{v}(\{ s u_i : s > 0 \}, \theta_i)$的和。由@eq:vrfd-segment，$\delta V(X) = - X(0) \cdot \sum_i \theta_i u_i$。所以$V$是平稳的，当且仅当
$$ \sum_i \theta_i u_i = 0 . $$ {#eq:vrfd-balance}
具有$120°$的三条射线和两条相交直线具有这一性质。带权重的直线段网络在端点以外是平稳的，当且仅当在每个内节点处@eq:vrfd-balance成立。

在$\mathbb{R}^3$中，把每条射线换成半平面$\{ s u_i + t e_3 : s > 0, \, t \in \mathbb{R} \}$，其中$u_i \perp e_3$。由@eq:vrfd-smooth，一阶变分为$- \int_{\mathbb{R}} X(t e_3) \cdot \sum_i \theta_i u_i \, dt$。夹角为$120°$的三个半平面是平稳的。在边缘上不必选择密度$\theta$和方向，因为它是零测集。
:::

::: example ex:vrfd-zigzag-variation (锯齿形的第一变分)
在$Z_k$的$2k - 1$个内角处，沿两边的两个单位向量正交，所以它们的和长度为$\sqrt2$。因此$|\delta \mathbf{v}(Z_k)|(\mathbb{R}^2) = (2k - 1) \sqrt2 + 2$，而且这是无界的。@eq:vrfd-zigzag的极限$V$更糟。矩阵$P_{S_+}$和$P_{S_-}$的和为$1$，即单位矩阵。所以
$$ \delta V(X) = \frac{1}{\sqrt2} \int_0^1 (\partial_1 X_1 + \partial_2 X_2)(s, 0) \, ds . $$
导数$\partial_2 X_2$横跨该线段，当$|X| \le 1$时可以很大。所以$\delta V$不是局部有界的。
:::

::: pitfall pit:vrfd-perpendicular (向量是否与曲面垂直？)
对光滑曲面，$\vec H$正交于切平面。对可求长变流形则可能不成立。在直线$\mathbb{R}$上取$\theta = e^{x}$，其中$m = n = 1$。则$\delta V(X) = \int X' e^x \, dx = - \int X e^x \, dx$，所以$\vec H = 1$，它是切向量。对于具有广义平均曲率的*整*变流形，Brakke 证明了$\vec H$几乎处处正交于曲面 [@brakke1978]。我们不使用这一结果。下面所有证明都使用@eq:vrfd-bounded-curvature。
:::

::: check chk:vrfd-first-variation
1. 对常向量场$X = e$，以及$X = \zeta e$（其中$\zeta$是函数），计算$\operatorname{div}_S X$。
2. 一条线段在其左半部分的重数为$2$，在右半部分为$1$。求它在中间点处的一阶变分。
3. $\mathbb{R}^3$中的单位球有$\vec H = -2x$。对于指向球内的向量场，$\delta V(X)$取什么符号？
:::
