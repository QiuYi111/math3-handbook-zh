---
title: 全局高斯–博内定理
---

把单位球面分成四面体的四个三角形。每个三角形$T$的边都是测地线，由@thm:lgb-gauss-bonnet可知，它的三个外角$\theta_1, \theta_2, \theta_3$满足$\iint_T K\,dA + \theta_1 + \theta_2 + \theta_3 = 2\pi$。每个顶点处有三个三角形相接，每个三角形在该顶点处的内角都是$\frac{2\pi}{3}$，所以每个外角是$\frac{\pi}{3}$。因此每个三角形有$\iint_T K\,dA = 2\pi - \pi = \pi$，四个三角形一起有$4\pi$，即球面的面积。顶点处的角起了全部作用：在每个顶点处，它们相加为$2\pi$。全局定理的证明就是对任意三角剖分做这样的计数。@fig:ggb-proof给出了使这一推导成立的两个事实。

::: figure fig:ggb-proof {fig=g3-ggb-proof width=1.0}
一个三角剖分中，一个内顶点$\mathbf{v}$周围的五个三角形，平着画出。三角形$T_1$和$T_2$有从$\mathbf{v}$到$\mathbf{p}_1$的公共边。它们各自带有自己的正向边界，三角形在边界左侧。沿公共边，两个箭头方向相反，所以$\kappa_g$沿这条边的积分相互抵消。$\mathbf{v}$处的弧标出这五个三角形的内角，它们正好构成一整圈$2\pi$。
:::

## 区域的定理

在下一个定理中，$\int_{C_i} \kappa_g\,ds$是$C_i$各边上的测地曲率积分之和，$\theta_1, \dots, \theta_m$是所有曲线$C_i$的所有顶点处的外角。

::: theorem thm:ggb-gauss-bonnet-region (一个区域的 Gauss–Bonnet 定理)
设$R$是定向曲面$S$的正则区域，其正向边界曲线为$C_1, \dots, C_n$，顶点处的外角为$\theta_1, \dots, \theta_m$。设$\mathcal{T}$是$R$的一个三角剖分。则
$$ \sum_{i=1}^{n} \int_{C_i} \kappa_g\,ds + \iint_R K\,dA + \sum_{l=1}^{m} \theta_l = 2\pi\chi(\mathcal{T}) . $$ {#eq:ggb-gauss-bonnet-region}
:::

::: proof
设$T_1, \dots, T_F$是各个三角形。每个$T_j$是一个简单区域，有三个外角$\theta_{j1}, \theta_{j2}, \theta_{j3}$。由@thm:lgb-gauss-bonnet，
$$ \int_{\partial T_j} \kappa_g\,ds + \iint_{T_j} K\,dA + \sum_{k=1}^{3} \theta_{jk} = 2\pi , $$
其中$\partial T_j$是$T_j$的正向边界。把这$F$个方程相加，再逐个考察左边的三个和。

$K$的积分。两个三角形至多交于一条边，而一条边的面积为$0$。所以$\sum_j \iint_{T_j} K\,dA = \iint_R K\,dA$。

$\kappa_g$的积分。设$e$是不在$R$边界上的棱。由@def:ggb-triangulation的条件3，它恰好是两个三角形的棱，并且这两个三角形沿它方向相反（@sec:ggb-triangulations）。若$\boldsymbol{\alpha}(s)$以弧长$s \in [0, \ell]$沿$e$行进，则$\tilde{\boldsymbol{\alpha}}(s) = \boldsymbol{\alpha}(\ell - s)$反向行进，有$\tilde{\boldsymbol{\alpha}}' = -\boldsymbol{\alpha}'$和$\tilde{\boldsymbol{\alpha}}'' = \boldsymbol{\alpha}''$。由@eq:lgb-algebraic，测地曲率$\boldsymbol{\alpha}'' \cdot (\mathbf{N} \times \boldsymbol{\alpha}')$改变符号。因此沿$e$的两个积分相互抵消。$R$边界上的棱恰好是一个三角形的棱。这个三角形在$R$内，并且在该三角形的边界左侧，所以它沿这条棱的方向与$R$的正向边界方向一致。这些棱组成曲线$C_i$，所以$\kappa_g$的所有积分之和为$\sum_i \int_{C_i} \kappa_g\,ds$。

角的计数。设$\iota_{jk} = \pi - \theta_{jk}$是各三角形的内角，按顶点分类。称$R$内的顶点为内顶点，曲线$C_i$上的顶点为边界顶点。设它们的个数分别为$V_i$和$V_b$。在内顶点$\mathbf{p}$处，含有顶点$\mathbf{p}$的三角形覆盖$\mathbf{p}$的一个邻域，而它们的边从$\mathbf{p}$出发，方向互不相同，张成$T_{\mathbf{p}}S$的各个方向。所以它们在$\mathbf{p}$处的内角之和为$2\pi$。在边界顶点处，三角形填满$R$一侧两条边界边之间的角。这个角为$\pi - \theta$，其中$\theta$是该处边界曲线的外角；若该点不是边界曲线的顶点，则$\theta = 0$。曲线$C_i$的顶点一定是$\mathcal{T}$的顶点，因为三角形的边是$C^2$类的，不能穿过角点。所以
$$ \sum_{j, k} \iota_{jk} = 2\pi V_i + \pi V_b - \sum_{l=1}^{m} \theta_l , \qquad \sum_{j, k} \theta_{jk} = 3\pi F - 2\pi V_i - \pi V_b + \sum_{l=1}^{m} \theta_l . $$
现在数由三角形和它的一条边组成的配对。这样的配对有$3F$个，由条件3也等于$2E_i + E_b$，其中$E_i$和$E_b$分别是内棱和边界棱的条数。在每条闭曲线$C_i$上，顶点和边交替出现，所以$E_b = V_b$。因此
$$ 3\pi F = 2\pi E_i + \pi E_b = 2\pi E - \pi E_b = 2\pi E - \pi V_b , $$
于是
$$ \sum_{j, k} \theta_{jk} = 2\pi E - 2\pi V_b - 2\pi V_i + \sum_{l=1}^{m} \theta_l = 2\pi E - 2\pi V + \sum_{l=1}^{m} \theta_l . $$

所以这$F$个方程之和为
$$ \sum_{i=1}^{n} \int_{C_i} \kappa_g\,ds + \iint_R K\,dA + 2\pi E - 2\pi V + \sum_{l=1}^{m} \theta_l = 2\pi F , $$
即@eq:ggb-gauss-bonnet-region。
:::

@eq:ggb-gauss-bonnet-region的左边不涉及$\mathcal{T}$。若$R$是简单区域，由局部定理，左边等于$2\pi$，所以简单区域的每个三角剖分都有$\chi = 1$。

## 紧致曲面的定理

::: theorem thm:ggb-gauss-bonnet (整体 Gauss–Bonnet 定理)
设$S$为一个紧致定向曲面，设$\mathcal{T}$为$S$的一个三角剖分。则
$$ \iint_S K\,dA = 2\pi\chi(\mathcal{T}) . $$ {#eq:ggb-gauss-bonnet}
:::

::: proof
这就是在$R = S$情形下的@thm:ggb-gauss-bonnet-region，其中$n = 0$条边界曲线，它们上面有$m = 0$个顶点。
:::

@eq:ggb-gauss-bonnet这个命题就是**全局高斯-博内定理**。它的左边是@def:gcv-total-curvature的总曲率，由$S$的形状算出的一个数。它的右边是$2\pi$乘以一个整数，这个整数是我们数出来的。

::: example ex:ggb-ellipsoid (椭球体)
设$S$为椭球面$x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$。径向投影$\mathbf{p} \mapsto \mathbf{p}/\lVert \mathbf{p} \rVert$将$S$映到单位球面上，其逆映射将$S^2$上的四面体的四个三角形映为$S$上的四个三角形，它们构成一个三角剖分，满足$\chi = 2$。因此对所有$a, b, c > 0$，都有$\iint_S K\,dA = 4\pi$。细长的椭球面在两端的$K$很大，在中部的$K$很小，而这两部分之和总是$4\pi$。
:::

::: example ex:ggb-torus-check (环面)
对于旋转曲面环面，网格@sec:ggb-triangulations满足$\chi = 0$，因此$\iint K\,dA = 0$。这正是@prop:gcv-torus-total，第六章已由积分$\int_0^{2\pi} \cos v\,dv = 0$得到。环面的外半部分满足$K > 0$，内半部分满足$K < 0$，二者的总曲率分别为$4\pi$和$-4\pi$。
:::

::: example ex:ggb-region-worked (例题：球带与球冠)
设$S^2$为带外法向的单位球面，在纬度$v$处，设$R$为由$v_1 \le v \le v_2$给出的球带，其中满足$-\frac{\pi}{2} < v_1 < v_2 < \frac{\pi}{2}$。它的边界曲线没有顶点。球带位于该纬度以北，所以该纬度取向东的方向（@sec:ggb-triangulations）。由@ex:lgb-latitude可知，它有$\kappa_g = \tan v_1$，长度为$2\pi\cos v_1$。上方纬度取向西的方向，符号因此改变：$\kappa_g = -\tan v_2$，长度为$2\pi\cos v_2$。球带的面积为$2\pi(\sin v_2 - \sin v_1)$。@eq:ggb-gauss-bonnet-region的左边为
$$ 2\pi\sin v_1 - 2\pi\sin v_2 + 2\pi(\sin v_2 - \sin v_1) = 0 , $$
所以球带的每个三角剖分都有$\chi = 0$，如@ex:ggb-chi-values中的第4项所示。球冠$v \ge v_1$是一个简单区域，其左边为$2\pi\sin v_1 + 2\pi(1 - \sin v_1) = 2\pi$，所以$\chi = 1$。球面由球冠$v \ge v_1$和球冠$v \le v_1$拼成，两者的边界是同一纬线，但方向相反。含$\kappa_g$的项相消，得到$1 + 1 = 2$。
:::

::: pitfall pit:ggb-orientation-boundary
每个$\kappa_g$积分的符号取决于边界曲线的方向。从外部看，具有两条边界曲线的区域，其两条边界曲线的方向总是相反的。如果把球带的两条纬线都取向东的方向，左边就变成$4\pi\sin v_2$，而对大多数$v_2$来说，它不是$2\pi$的倍数。规则就是@def:ggb-regular-region中的规则：区域位于每条边界曲线的左侧。
:::

::: check chk:ggb-theorem
1. 单位球面的上半球被分成四个三角形：沿赤道取四个点，再由北极引出四条经线（各为四分之一经线）将其分开。求$V$、$E$和$F$，并验证@eq:ggb-gauss-bonnet-region。
2. 一个紧致曲面$S$有一个三角剖分，其中$V = 10$，$E = 30$，$F = 20$。求$\iint_S K\,dA$。
3. 曲面（满足$K = 0$）上的一个正则区域$R$，其边界曲线是测地线且没有顶点。问$\chi(\mathcal{T})$可能取什么值？
:::
