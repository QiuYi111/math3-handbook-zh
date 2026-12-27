---
title: 链接：变换变量的密度函数
---

P1 求出了平面变量代换中$T(X, Y)$的密度（@thm:jd-change-of-variables）、作为卷积的和的密度（@thm:convolution-density），以及 Box-Muller 方法（@thm:box-muller）。本节用@thm:cvar-change-of-variables在任意维数下证明这三点。

## $\varphi(X)$ 的密度 {#sec:cvar-probability link=P1}

随机向量$X$在$\mathbb{R}^n$中的密度为$f$，是指对每个博雷尔集$B$，都有$\mathbb{P}(X \in B) = \int_B f \, dm$。矩形（盒子）构成一个生成博雷尔集的π-系统，因此由@prop:salg-sigma-finite-uniqueness可知，只需对矩形验证，如@def:joint-density所示。

::: proposition prop:cvar-density (变换向量的密度)
设$U, V \subseteq \mathbb{R}^n$为开集，$\varphi : U \to V$为$C^1$微分同胚，且$X$的密度$f$在$U$外为$0$。则$Y = \varphi(X)$的密度为
$$ g(y) = f(\varphi^{-1}(y)) \, |\det D\varphi^{-1}(y)| \quad (y \in V) , \qquad g = 0 \text{ outside } V . $$
:::

::: proof
因为$f = 0$在$U$之外，$\mathbb{P}(X \notin U) = 0$。所以$X \in U$几乎必然成立，且$Y = \varphi(X)$几乎必然有定义。设$\psi = \varphi^{-1}$，设$B$为一个Borel集。则$\mathbb{P}(Y \in B) = \mathbb{P}(X \in \psi(B \cap V)) = \int_U f \, \mathbf{1}_{\psi(B \cap V)} \, dm$。将@eq:cvar-cov应用于微分同胚$\psi : V \to U$。由于$\mathbf{1}_{\psi(B \cap V)} \circ \psi = \mathbf{1}_{B \cap V}$，该积分等于$\int_{B \cap V} (f \circ \psi) |\det D\psi| \, dm = \int_B g \, dm$。
:::

设$X$与$Y$相互独立，密度分别为$f_X$和$f_Y$。由@thm:independence-product-density，向量$(X, Y)$的密度为$f_X(x) f_Y(y)$。线性映射$\varphi(x, y) = (x + y, y)$满足$\det D\varphi = 1$，其逆为$(s, y) \mapsto (s - y, y)$。因此$(X + Y, Y)$的密度为$f_X(s - y) f_Y(y)$，由托内利定理，$X + Y$的密度为
$$ f_{X+Y}(s) = \int_{\mathbb{R}} f_X(s - y) f_Y(y) \, dy = (f_X * f_Y)(s) , $$
@def:fub-convolution的卷积。这证明了@thm:convolution-density对所有密度成立。

::: proposition prop:cvar-box-muller (Box-Muller方法)
设$U_1$和$U_2$相互独立，且在$(0, 1)$上均匀分布，定义
$$ X = \sqrt{-2 \ln U_1} \, \cos(2\pi U_2) , \qquad Y = \sqrt{-2 \ln U_1} \, \sin(2\pi U_2) . $$
那么$X$和$Y$相互独立，且服从标准正态分布。
:::

::: proof
映射$\varphi(u_1, u_2) = \sqrt{-2 \ln u_1} \, (\cos 2\pi u_2, \sin 2\pi u_2)$是极坐标映射$P$经过$(u_1, u_2) \mapsto (\sqrt{-2 \ln u_1}, 2\pi u_2)$后的结果。因此，它是一个$C^1$的微分同胚，将$(0, 1)^2$映射到不含半直线$\{ (x, 0) : x \ge 0 \}$的平面，其反函数为$u_1 = e^{-(x^2 + y^2)/2}$。由$\rho = \sqrt{-2 \ln u_1}$可得$\frac{d\rho}{du_1} = -\frac{1}{\rho u_1}$，所以
$$ \det D\varphi(u_1, u_2) = \rho \cdot \Big( -\frac{1}{\rho u_1} \Big) \cdot 2\pi = -\frac{2\pi}{u_1} . $$
$(U_1, U_2)$在$(0, 1)^2$上的密度为$1$。由@prop:cvar-density，$(X, Y)$在一条零测度半直线之外密度为$\frac{u_1}{2\pi} = \frac{1}{2\pi} e^{-(x^2 + y^2)/2}$。这是两个标准正态密度的乘积，因此由@thm:independence-product-density，$X$和$Y$相互独立且服从标准正态分布。
:::

@fig:cvar-box-muller展示了在$300$个点上的图。

::: figure fig:cvar-box-muller {fig=n6-cvar-box-muller width=0.9}
左图：$300$点$(u_1, u_2)$，在单位正方形内均匀分布，带有直线$u_1 = \frac12$和$u_2 = \frac18$。右图：这些点经Box-Muller变换后的像。直线$u_1 = \frac12$变为半径为$\sqrt{2 \ln 2} \approx 1.18$的圆，直线$u_2 = \frac18$变为射线$y = x > 0$。满足$u_1 > \frac12$的点落在圆内部。
:::

::: check chk:cvar-link-p1
1. 设$X$在$(0, 1)$上服从均匀分布。求$Y = e^X$的密度。
2. 设$X$和$Y$相互独立，且在$(0, 1)$上均匀分布。求$X + Y$的密度。
3. 在Box-Muller方法中，求$\mathbb{P}(X^2 + Y^2 \le 2 \ln 2)$。
:::
