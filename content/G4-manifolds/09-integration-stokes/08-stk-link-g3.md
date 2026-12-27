---
title: 用斯托克斯定理证明高斯-博内定理
---

G3 在坐标卡内用格林定理证明了局部高斯–博内定理，又通过把曲面剖分为三角形证明了整体定理。本节把用格林定理的那一步，解读为曲面上的$1$−形式所满足的斯托克斯定理，并说明整体定理对形式意味着什么。

## 联络形式 {#sec:stk-link-g3-connection link=G3}

设$S$为$\mathbb{R}^3$中的有向曲面，单位法向量为$\mathbf{N}$，并设$\mathbf{e}_1, \mathbf{e}_2$为开集$U \subseteq S$上的正向标准正交标架，且$\mathbf{e}_2 = \mathbf{N} \times \mathbf{e}_1$。该标架在$U$上给出一个$1$-形式$\theta$：对切向量$v$，$\theta(v) = d\mathbf{e}_1(v) \cdot \mathbf{e}_2$，即沿$v$移动时$\mathbf{e}_1$转向$\mathbf{e}_2$的速率。对于正向坐标图$\mathbf{x}$（@eq:lgb-frame）的标架$\mathbf{e}_1 = \mathbf{x}_u / \sqrt{E}$，拉回$\mathbf{x}^*\theta$为$a \, du + b \, dv$，其中系数是@eq:lgb-connection的函数。@lem:lgb-frame表明$b_u - a_v = -K\sqrt{EG - F^2}$。由于$\sqrt{EG - F^2} \, du \wedge dv$是坐标图（@lem:stk-dictionary）中的面积形式$dA$，这就是
$$ d\theta = -K \, dA . $$ {#eq:stk-connection-curvature}
同样的结论对每个正向标准正交标架都成立。在一点附近，第二个标架可写成$\mathbf{e}_1' = \cos\psi \, \mathbf{e}_1 + \sin\psi \, \mathbf{e}_2$，其中$\psi$是光滑角，利用$d\mathbf{e}_1 \cdot \mathbf{e}_1 = 0$作简短计算可得$\theta' = \theta + d\psi$。因此$d\theta' = d\theta$。

在@thm:lgb-gauss-bonnet的证明中，格林公式把$\oint a \, du + b \, dv$化为$-\iint_R K \, dA$。用本章的语言，这就是区域$R$上关于$\theta$的@thm:stk-stokes，其中@eq:stk-connection-curvature：
$$ \int_{\partial R} \theta = \int_R d\theta = -\int_R K \, dA . $$
简单区域的边界有角点，所以这是@sec:stk-stokes中适用于带角流形的版本。对上半球，@prop:lgb-hemisphere求得$\oint a \, du + b \, dv = -2\pi$和$\iint_R K \, dA = 2\pi$，与公式相符。@fig:stk-gauss-bonnet展示了三角形的同一步骤。

::: figure fig:stk-gauss-bonnet {fig=g4-stk-gauss-bonnet width=1.0}
局部高斯-博内定理的斯托克斯步骤。(a) $S^2$第一卦限中的测地三角形，三个角均为直角，面积为$\pi/2$，沿其边画出了坐标图的标架$\mathbf{e}_1$。(b) 沿边界绕行一周，画出切向量相对$\mathbf{e}_1$的角度变化$\varphi$（在各边上）以及$\theta$的积分，作为弧长的函数。它们的和为$\int \kappa_g \, ds = 0$。角度总共变化$\pi/2$，而$\theta$的积分终止于$-\pi/2$，即$-\int_R K \, dA$。
:::

## 曲率形式 {#sec:stk-link-g3-global link=G3}

形式$\theta$依赖标架，但$d\theta = -K \, dA$不依赖标架，所以$K \, dA$是整个$S$上的$2$-形式。它是闭的，因为曲面上的每个$2$-形式都是闭的。在紧致定向曲面上，@thm:ggb-gauss-bonnet给出
$$ \int_S K \, dA = 2\pi \chi(S) . $$
若$S$上存在处处非零的向量场$X$，则标架$\mathbf{e}_1 = X / |X|$在整个$S$上有定义，$\theta$也是。于是$K \, dA = -d\theta$是恰当的，由@prop:stk-exact-zero得$\chi(S) = 0$。对球面，$\chi(S^2) = 2$，所以$S^2$上的每个向量场都有零点，而$K \, dA$是面积形式，它不是恰当的。对环面，$\chi = 0$，且角度坐标图的向量场$\partial_u$没有零点。

$S$在$\mathbb{R}^3$中的两个嵌入，或$S$上的两个度量，给出积分相同的两个形式$K \, dA$，即$2\pi\chi(S)$。第10章表明，在紧致连通定向曲面上，积分相同的两个闭$2$-形式相差一个恰当形式。因此，$K \, dA$模恰当形式所成的类只依赖于$S$的拓扑，这是第10章中德拉姆上同调的首例。G8对紧致曲面上的每个度量证明全局定理，不需要嵌入到$\mathbb{R}^3$中。G11中的高斯–博内–陈定理把它推广到偶数维。
