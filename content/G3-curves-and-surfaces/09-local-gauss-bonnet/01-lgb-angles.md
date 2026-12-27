---
title: 沿曲线的角度
---

切向转角定理（@thm:gpc-hopf）度量平面曲线的切线与某个固定方向的夹角。曲面上没有固定方向。本节在图中选取一个固定方向：一个单位切向量场$\mathbf{e}_1$，以及与它垂直的另一个单位向量场$\mathbf{e}_2$。沿着曲线，向量场相对于$\mathbf{e}_1$的夹角便有导数，并且这个导数分成两部分。一部分是该向量场的协变导数。另一部分只取决于标架和曲线的速度，在@sec:lgb-theorem中，格林定理把它化为高斯曲率的积分。

## 坐标图的标架

设带方向的曲面$S$上的高斯映射为$\mathbf{N}$（@def:gmap-gauss-map）。如果坐标图$\mathbf{x} \colon U \to S$的坐标法向量@eq:rsf-chart-normal满足$\mathbf{N}$，就称它为正坐标图。若$U$连通，则一个坐标图是正的，或者交换$u$和$v$后可变为正的。在正坐标图上，置
$$ \mathbf{e}_1 = \frac{\mathbf{x}_u}{\sqrt{E}} , \qquad \mathbf{e}_2 = \mathbf{N} \times \mathbf{e}_1 , $$ {#eq:lgb-frame}
它们都视为$(u, v)$的函数。它们是光滑的单位切向量，并满足$\mathbf{e}_1 \cdot \mathbf{e}_2 = 0$和$\mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{N}$。向量$\mathbf{e}_2$是 Gram-Schmidt 正交化从$\mathbf{x}_v$得到的，因为
$$ \mathbf{x}_v \cdot \mathbf{e}_2 = \mathbf{x}_v \cdot (\mathbf{N} \times \mathbf{e}_1) = \mathbf{N} \cdot (\mathbf{e}_1 \times \mathbf{x}_v) = \frac{\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert}{\sqrt{E}} = \frac{\sqrt{EG - F^2}}{\sqrt{E}} > 0 . $$
$\mathbf{e}_1$的导数在$\mathbf{e}_1$方向上的分量是零，因为$\mathbf{e}_1$是单位向量。它们的$\mathbf{e}_2$方向分量是两个函数
$$ a = (\mathbf{e}_1)_u \cdot \mathbf{e}_2 , \qquad b = (\mathbf{e}_1)_v \cdot \mathbf{e}_2 , $$ {#eq:lgb-connection}
它们表示$\mathbf{e}_1$沿两条坐标曲线族分别向$\mathbf{e}_2$转动的快慢。它们只依赖于第一基本形式。事实上，$(\mathbf{e}_1)_u$等于$\mathbf{x}_{uu}/\sqrt{E}$加上$\mathbf{x}_u$的倍数，且$\mathbf{x}_u \cdot \mathbf{e}_2 = 0$。由$\mathbf{e}_2 = (E\mathbf{x}_v - F\mathbf{x}_u)/\sqrt{E(EG - F^2)}$和公式$\mathbf{x}_{uu} \cdot \mathbf{x}_u = \frac12 E_u$、$\mathbf{x}_{uu} \cdot \mathbf{x}_v = F_u - \frac12 E_v$、$\mathbf{x}_{uv} \cdot \mathbf{x}_u = \frac12 E_v$，得$\mathbf{x}_{uv} \cdot \mathbf{x}_v = \frac12 G_u$。由此得到
$$ a = \frac{2EF_u - EE_v - FE_u}{2E\sqrt{EG - F^2}} , \qquad b = \frac{EG_u - FE_v}{2E\sqrt{EG - F^2}} . $$ {#eq:lgb-ab}
对于正交坐标，当$F = 0$时，它们等于$a = -E_v/(2\sqrt{EG})$和$b = G_u/(2\sqrt{EG})$。

## 向量场的角度

第8章将切向量场 $\mathbf{w}$ 沿 $S$ 上曲线的协变导数 $D\mathbf{w}/dt$ 定义为 $\mathbf{w}'$ 的切向部分。我们需要关于它的一个事实。如果 $\mathbf{w}$ 是一个单位场，那么 $\mathbf{w}' \cdot \mathbf{w} = 0$，因此 $D\mathbf{w}/dt$ 是 $\mathbf{N} \times \mathbf{w}$ 的一个倍数，该单位切向量在 $\mathbf{w}$ 左侧并与之成直角。该因子是代数值
$$ \Big[ \frac{D\mathbf{w}}{dt} \Big] = \mathbf{w}' \cdot (\mathbf{N} \times \mathbf{w}) . $$ {#eq:lgb-algebraic}
这个代数值表示$\mathbf{w}$在曲面上向左转的快慢，对平行场它等于$0$。对于弧长为$s$的曲线，它的单位切向量$\boldsymbol{\alpha}'$对应的这个代数值就是该曲线的测地曲率$\kappa_g$。

设$\boldsymbol{\alpha}(t) = \mathbf{x}(u(t), v(t))$是$\mathbf{x}(U)$中的光滑曲线，设$\mathbf{w}$是沿该曲线的光滑单位切向量场。映射$t \mapsto (\mathbf{w} \cdot \mathbf{e}_1, \ \mathbf{w} \cdot \mathbf{e}_2)$映入单位圆，因此由@thm:gpc-lifting可知它具有角度函数$\psi$（@def:gpc-angle-function）。
$$ \mathbf{w} = \cos\psi \, \mathbf{e}_1 + \sin\psi \, \mathbf{e}_2 . $$ {#eq:lgb-angle}
函数$\psi$是可导的，因为它等于两个坐标$w_1$和$w_2$的积分$w_1 w_2' - w_2 w_1'$，如同证明@prop:gpc-angle-derivative所示。我们称$\psi$为$\mathbf{w}$相对于$\mathbf{e}_1$的角。其中两个角相差一个$2\pi$的常数倍。@fig:lgb-frame展示了框架以及沿曲线的场。

::: figure fig:lgb-frame {fig=g3-lgb-frame width=0.8}
图$\mathbf{x}(u, v) = (u, v, \frac14(u^2 - v^2))$曲线四点的框架$\mathbf{e}_1$、$\mathbf{e}_2$（深色箭头），以及沿曲线的单位场$\mathbf{w}$（彩色箭头）。在每个点，$\psi$是切平面中从$\mathbf{e}_1$到$\mathbf{w}$的角度。
:::

::: lemma lem:lgb-frame (框架引理) {lean="none: this library has only part 1 at one point, not part 2 with the curvature"}
设$\mathbf{x} \colon U \to S$为具有框架@eq:lgb-frame以及@eq:lgb-connection的函数$a$和$b$的正则坐标卡。

1. 设$\boldsymbol{\alpha}(t) = \mathbf{x}(u(t), v(t))$为一条可微曲线，$\mathbf{w}$为沿该曲线的可微单位切向量场，$\psi$为$\mathbf{w}$与$\mathbf{e}_1$之间的夹角。则
$$ \Big[ \frac{D\mathbf{w}}{dt} \Big] = \psi' + a\,u' + b\,v' . $$ {#eq:lgb-frame-derivative}
2. 函数$a$和$b$满足
$$ b_u - a_v = -K\sqrt{EG - F^2} . $$ {#eq:lgb-frame-curvature}
:::

::: proof
1. 沿$\boldsymbol{\alpha}$，框架向量是$t$的函数，满足$\mathbf{e}_1' = (\mathbf{e}_1)_u u' + (\mathbf{e}_1)_v v'$。因此$\mathbf{e}_1' \cdot \mathbf{e}_2 = a u' + b v'$。由$\mathbf{e}_1 \cdot \mathbf{e}_2 = 0$得$\mathbf{e}_2' \cdot \mathbf{e}_1 = -(a u' + b v')$，且$\mathbf{e}_1' \cdot \mathbf{e}_1 = \mathbf{e}_2' \cdot \mathbf{e}_2 = 0$。@eq:lgb-angle的导数是
$$ \mathbf{w}' = \psi' \big( -\sin\psi \, \mathbf{e}_1 + \cos\psi \, \mathbf{e}_2 \big) + \cos\psi \, \mathbf{e}_1' + \sin\psi \, \mathbf{e}_2' , $$
并且$\mathbf{N} \times \mathbf{w} = -\sin\psi \, \mathbf{e}_1 + \cos\psi \, \mathbf{e}_2$。两个向量的点积是
$$ \psi' + \cos^2\psi \, (\mathbf{e}_1' \cdot \mathbf{e}_2) - \sin^2\psi \, (\mathbf{e}_2' \cdot \mathbf{e}_1) = \psi' + a u' + b v' . $$
2. 坐标卡是光滑的，所以$(\mathbf{e}_1)_{uv} = (\mathbf{e}_1)_{vu}$，而@eq:lgb-connection的导数给出
$$ b_u - a_v = (\mathbf{e}_1)_v \cdot (\mathbf{e}_2)_u - (\mathbf{e}_1)_u \cdot (\mathbf{e}_2)_v . $$
将各导数写成框架$\mathbf{e}_1$、$\mathbf{e}_2$、$\mathbf{N}$下的形式。向量$(\mathbf{e}_1)_v$在$\mathbf{e}_1$方向上没有分量，而$(\mathbf{e}_2)_u$在$\mathbf{e}_2$方向上没有分量。因此它们的点积等于它们在$\mathbf{N}$方向上的分量之积，第二个乘积也是如此。由于$\mathbf{e}_i \cdot \mathbf{N} = 0$，$(\mathbf{e}_i)_u$在$\mathbf{N}$方向上的分量是$-\mathbf{e}_i \cdot \mathbf{N}_u$，$v$也是如此。所以
$$ b_u - a_v = (\mathbf{e}_1 \cdot \mathbf{N}_v)(\mathbf{e}_2 \cdot \mathbf{N}_u) - (\mathbf{e}_1 \cdot \mathbf{N}_u)(\mathbf{e}_2 \cdot \mathbf{N}_v) = -\det \begin{pmatrix} \mathbf{e}_1 \cdot \mathbf{N}_u & \mathbf{e}_1 \cdot \mathbf{N}_v \\ \mathbf{e}_2 \cdot \mathbf{N}_u & \mathbf{e}_2 \cdot \mathbf{N}_v \end{pmatrix} . $$
这个矩阵是线性映射$(\xi, \eta) \mapsto d\mathbf{N}(\xi\mathbf{x}_u + \eta\mathbf{x}_v)$在基$\mathbf{e}_1$、$\mathbf{e}_2$下的矩阵。它是$d\mathbf{N}_{\mathbf{p}}$在此基下的矩阵$A$与以$\mathbf{x}_u$、$\mathbf{x}_v$在此基下的坐标为列的矩阵$B$的乘积$AB$。现在由@def:gcv-gauss-curvature可得$\det A = \det(-W_{\mathbf{p}}) = K$，而
$$ \det B = (\mathbf{x}_u \cdot \mathbf{e}_1)(\mathbf{x}_v \cdot \mathbf{e}_2) - (\mathbf{x}_v \cdot \mathbf{e}_1)(\mathbf{x}_u \cdot \mathbf{e}_2) = (\mathbf{x}_u \times \mathbf{x}_v) \cdot (\mathbf{e}_1 \times \mathbf{e}_2) = \sqrt{EG - F^2} , $$
因为$\mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{N}$，且坐标卡是正向的。
:::

由@eq:lgb-ab可知，@eq:lgb-frame-curvature的左边只依赖于$E$、$F$和$G$。因此该引理给出了$K$只依赖于第一基本形式的第二个证明，即第七章的绝妙定理(高斯定理)。对于等温坐标，当$E = G = \lambda^2$和$F = 0$时，@eq:lgb-ab给出$a = -\lambda_v/\lambda$和$b = \lambda_u/\lambda$，而@eq:lgb-frame-curvature变为
$$ K = -\frac{\Delta \log\lambda}{\lambda^2} , \qquad \Delta = \frac{\partial^2}{\partial u^2} + \frac{\partial^2}{\partial v^2} , $$ {#eq:lgb-isothermal}
这就是第七章等温坐标下$K$的公式。

## 两个向量场和测地曲率

引理的第一部分将一个场与框架作比较。沿同一条曲线的两个场可以不借助框架直接比较。设$\mathbf{v}$和$\mathbf{w}$是沿一条曲线的单位切向量场。若可微函数$\varphi$满足
$$ \mathbf{w} = \cos\varphi \, \mathbf{v} + \sin\varphi \, (\mathbf{N} \times \mathbf{v}) $$
是一个从$\mathbf{v}$到$\mathbf{w}$的角。

::: theorem thm:lgb-angle-derivative (两个场之间夹角的导数)
设曲面上一曲线的$\mathbf{v}$和$\mathbf{w}$为可微单位切向量场，设$\varphi$为从$\mathbf{v}$到$\mathbf{w}$的夹角，且可微。则
$$ \Big[ \frac{D\mathbf{w}}{dt} \Big] - \Big[ \frac{D\mathbf{v}}{dt} \Big] = \frac{d\varphi}{dt} . $$ {#eq:lgb-angle-derivative}
:::

::: proof
我们先证明定理对位于单个正向坐标卡像中的曲线成立，而@exr:lgb-angle-derivative给出了不依赖坐标卡的证明。设$\psi$为$\mathbf{v}$相对于$\mathbf{e}_1$的角。则$\mathbf{N} \times \mathbf{v} = -\sin\psi \, \mathbf{e}_1 + \cos\psi \, \mathbf{e}_2$，由和角公式得$\mathbf{w} = \cos(\psi + \varphi)\,\mathbf{e}_1 + \sin(\psi + \varphi)\,\mathbf{e}_2$。因此$\psi + \varphi$是$\mathbf{w}$相对于$\mathbf{e}_1$的角。由@eq:lgb-frame-derivative可知，两个代数表达式分别为$(\psi + \varphi)' + au' + bv'$和$\psi' + au' + bv'$，它们的差为$\varphi'$。
:::

::: lean thm:lgb-angle-derivative
:::

若$\mathbf{v}$是平行的，该定理说明$[D\mathbf{w}/dt]$是$\mathbf{w}$相对于平行场的转动速率。取$\mathbf{w}$为弧长为$s$的曲线的单位切向量$\boldsymbol{\alpha}'$，并令$\varphi$为$\boldsymbol{\alpha}'$相对于$\mathbf{e}_1$的角。则@eq:lgb-frame-derivative给出
$$ \kappa_g = \frac{d\varphi}{ds} + a\frac{du}{ds} + b\frac{dv}{ds} . $$ {#eq:lgb-kappa-g}
在平面坐标卡$\mathbf{x}(u, v) = (u, v, 0)$中，框架是常向量，$a = b = 0$，且由@eq:lgb-kappa-g得@prop:gpc-angle-derivative：平面曲线的测地曲率就是它的有向曲率。对于平行场$\mathbf{w}$，同一引理给出
$$ \psi' = -(a u' + b v') . $$ {#eq:lgb-parallel}

::: example ex:lgb-latitude (球面的纬度)
设$\mathbf{x}(u, v) = (\cos v\cos u, \ \cos v\sin u, \ \sin v)$为经度$u$、纬度$v$处的单位球面，其中$-\pi/2 < v < \pi/2$。其坐标卡法向量为$\mathbf{x}$，即向外的法向量，且$E = \cos^2 v$、$F = 0$、$G = 1$。由@eq:lgb-ab得$a = \sin v$和$b = 0$。框架向量$\mathbf{e}_1$指向东，$\mathbf{e}_2$指向北。

沿纬线$v = v_0$以单位速率向东运行，则$u = s/\cos v_0$。其切向量为$\mathbf{e}_1$，所以$\varphi = 0$，由@eq:lgb-kappa-g得$\kappa_g = \sin v_0/\cos v_0 = \tan v_0$。赤道是测地线，其余纬线则弯向较近的一极。沿纬线的平行场由@eq:lgb-parallel得到$\psi' = -\sin v_0 \, u'$。绕纬线一周，当$u$从$0$变到$2\pi$时，它相对于东方向的角变化了$-2\pi\sin v_0$。在北半球，平行场相对于东方向向右转，而在赤道上不转。
:::

第八章利用与球面沿纬线相切的圆锥，得到了平行场绕纬线一周的相同转角。在@sec:lgb-holonomy中可以看到$2\pi\sin v_0$等于$2\pi$减去该纬线以北球冠的面积。

::: check chk:lgb-angles
1. 设$\mathbf{x}(r, \theta) = (r\cos\theta, \ r\sin\theta, \ 0)$为极坐标下的平面，其中$r > 0$。求$\mathbf{e}_1$、$\mathbf{e}_2$、$a$和$b$。
2. 利用@eq:lgb-kappa-g和第1项的坐标卡，求圆$r = r_0$逆时针方向运行时的$\kappa_g$。
3. 由@eq:lgb-algebraic可得$[D(-\mathbf{w})/dt] = [D\mathbf{w}/dt]$。
:::
