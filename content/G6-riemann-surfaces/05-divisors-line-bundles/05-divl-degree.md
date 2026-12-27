---
title: 线丛的次数
---

线丛的次数等于其截面的零点数减去极点数。本节说明，这个相同的数值也可以表示为不需要截面的曲面上的积分。

## 度数

::: definition def:divl-bundle-degree (线丛的次数) {lean="none: the definition needs a meromorphic section of the bundle, and Mathlib has no theorem that one exists"}
设$L$是紧黎曼曲面$X$上的一个全纯线丛，设$s$是$L$的一个非零亚纯截面。线丛$L$的**次数**为$\deg L = \deg(\operatorname{div} s)$。
:::

次数与$s$无关：另一个非零截面是$t = f s$与一个亚纯函数$f$（坐标之商）的乘积，并由@thm:divl-principal-degree进行$\deg(\operatorname{div} f) = 0$。对于一般的$L$，截面$s$由@thm:divl-meromorphic-section存在，我们未证明。向量丛$O(D)$具有带除子$D$的截面，因此
$$ \deg O(D) = \deg D $$ {#eq:divl-degree-od}
没有这个定理。如果$s$和$t$是$L$和$M$的非零亚纯截面，那么$\operatorname{div}(s \otimes t) = \operatorname{div} s + \operatorname{div} t$，因此$\deg(L \otimes M) = \deg L + \deg M$。典范束的度为$2g - 2$，在$\mathbb{P}^1$上，tautological bundle的度为$-1$。如果$\deg L < 0$，则$L$没有全纯截面，但$0$有，因为全纯截面的除子是有效的。

## 埃尔米特度量与曲率

在$L$上的埃尔米特度量是每个纤维$L_p$上的埃尔米特内积，且依赖于$p$的光滑变化。在$U_i$上的坐标系中，它是$U_i$上的光滑函数$h_i > 0$，一个截面$s$的长度为
$$ |s|^2 = h_i \, |s_i|^2 , \qquad h_j = |g_{ij}|^2 \, h_i \quad \text{on } U_i \cap U_j . $$ {#eq:divl-metric}
第二个方程由$s_i = g_{ij} s_j$得出。每个$L$上都有度量：取$U_i$上的度量$|s_i|^2$，并用单位分解（@thm:pou-partition-exists）相加。

度量的曲率是$2$-形式
$$ \Theta = \bar{\partial} \partial \log h_i . $$ {#eq:divl-curvature}
它不依赖于 $i$。设 $g = g_{ij}$，是一个没有零点的全纯函数。局部上 $\log |g|^2 = \log g + \log \bar{g}$，因此 $\partial \log |g|^2 = dg/g$是全纯的，其 $\bar{\partial}$为 $0$。故在重叠区域上 $\bar{\partial} \partial \log h_j = \bar{\partial} \partial \log h_i$，而 $\Theta$是在整个 $X$上的光滑 $2$-形式。在一个坐标图 $z = x + iy$中，@eq:sdf-laplace和 $\bar{\partial} \partial = - \partial \bar{\partial}$给出 $\Theta = \frac{i}{2} (\Delta \log h_i) \, dx \wedge dy$。

::: theorem thm:divl-degree-curvature (次数作为积分) {lean="none: Mathlib has no curvature forms and no integration of forms over a surface"}
设$L$是紧黎曼曲面$X$上带埃尔米特度量的全纯线丛，且有一个非零亚纯截面。则
$$ \deg L = \frac{i}{2 \pi} \int_X \Theta . $$ {#eq:divl-degree-curvature}
特别地，对$L$上的所有度量，该积分都是同一个整数。
:::

::: proof
设$s$为非零亚纯截面，$p_1, \dots, p_m$为其零点与极点，阶数为$n_1, \dots, n_m$。在$X \setminus \{ p_1, \dots, p_m \}$上，函数$\log |s|^2$光滑。在$\log |s|^2 = \log h_i + \log |s_i|^2$和$\bar{\partial} \partial \log |s_i|^2 = 0$处，与上面的$g$一样。因此类型为$(1, 0)$的形式$\alpha = \partial \log |s|^2$满足
$$ d \alpha = \bar{\partial} \alpha = \Theta . $$

选取以$z_k$为中心的坐标图$p_k$，并设$X_\varepsilon$为$X$去掉圆盘$|z_k| < \varepsilon$，当$\varepsilon$足够小时这些圆盘互不相交。作为$X_\varepsilon$的边界，每个圆周$|z_k| = \varepsilon$按顺时针方向，因为$X_\varepsilon$在它外面。由斯托克斯定理（@thm:stk-stokes）
$$ \int_{X_\varepsilon} \Theta = - \sum_{k=1}^m \oint_{|z_k| = \varepsilon} \alpha , $$ {#eq:divl-stokes}
右边的圆周逆时针方向运行。在$p_k$附近，有$s_i = z_k^{n_k} u$，其中$u$是全纯且无零点的，所以
$$ \alpha = \partial \log h_i + \frac{ds_i}{s_i} = n_k \, \frac{dz_k}{z_k} + \frac{du}{u} + \partial \log h_i . $$
后两项在$p_k$处光滑，其积分趋于$0$，且与$\varepsilon$成正比。因此$\oint \alpha \to 2 \pi i \, n_k$。对于$\varepsilon \to 0$，这给出$\int_X \Theta = - 2 \pi i \sum_k n_k = - 2 \pi i \deg L$。乘以$i/(2 \pi)$。
:::

积分不依赖于度量这一点，也可以不用截面看出。两个度量相差一个因子$e^{\varphi}$，其中$\varphi$是$X$上的光滑函数。于是$\Theta$的变化量为$\bar{\partial} \partial \varphi = d(\partial \varphi)$，由@eq:sdf-stokes，它在$X$上的积分为$0$。所以@eq:divl-degree-curvature的右边对$X$上的每个线丛都有定义，即使没有@thm:divl-meromorphic-section也是如此。

## Fubini-Study 度量

::: proposition prop:divl-fubini-study (O(1) 上的 Fubini-Study 度量 {lean="none: 本库未说明 O(1) 上的度量}) and its curvature form yet"}
在$\mathbb{P}^1$上的丛$O(1)$中，函数$h_0 = 1/(1 + |z|^2)$定义了一个埃尔米特度量。其曲率满足
$$ \frac{i}{2 \pi} \Theta = \frac{1}{\pi} \, \frac{dx \wedge dy}{(1 + |z|^2)^2} , \qquad \frac{1}{\pi} \int_{\mathbb{C}} \frac{dx \, dy}{(1 + x^2 + y^2)^2} = 1 . $$ {#eq:divl-fubini-study}
:::

::: proof
由@eq:divl-on与$n = 1$，得$g_{01} = z$。因此@eq:divl-metric在$U_0 \cap U_1$上给出$h_1 = |z|^2/(1 + |z|^2) = 1/(1 + |w|^2)$，并可延拓为$U_1$上的光滑正函数。这是一个度量。接下来，$\log h_0 = - \log(1 + z \bar{z})$，所以
$$ \partial \log h_0 = - \frac{\bar{z} \, dz}{1 + z \bar{z}} , \qquad \Theta = - \frac{d\bar{z} \wedge dz}{(1 + |z|^2)^2} = \frac{dz \wedge d\bar{z}}{(1 + |z|^2)^2} = \frac{-2i \, dx \wedge dy}{(1 + |z|^2)^2} , $$
由$\frac{\partial}{\partial \bar{z}} \frac{\bar{z}}{1 + z \bar{z}} = \frac{1}{(1 + z \bar{z})^2}$和@eq:sdf-area。乘以$i/(2 \pi)$得到第一个公式。在极坐标下，圆盘$|z| < R$上的积分是
$$ \frac{1}{\pi} \int_0^{2 \pi} \int_0^R \frac{r \, dr \, d\theta}{(1 + r^2)^2} = \Big[ - \frac{1}{1 + r^2} \Big]_0^R = \frac{R^2}{1 + R^2} , $$ {#eq:divl-fs-disc}
当$R \to \infty$时，它趋于$1$。
:::

所以$\deg O(1) = 1$，正如@eq:divl-degree-od所述。该度量是自然的：在重言丛$O(-1)$上，向量$(z, 1)$在$\mathbb{C}^2$中的长度平方是$|z|^2 + 1$，对偶度量为$h_0$。@eq:divl-fubini-study中的密度是立体投影下单位球面的面积除以其总面积$4 \pi$。@fig:divl-fubini-study展示了这一点。$O(n)$上的度量$h_0^n$的曲率是原来的$n$倍，因此其积分为$n$。

::: figure fig:divl-fubini-study {fig=g6-divl-fubini-study width=0.95}
(a) 实轴上的密度$1/(\pi (1 + |z|^2)^2)$。它在整个平面上的积分为$1 = \deg O(1)$。(b) 圆盘$|z| < R$上积分的部分$R^2/(1 + R^2)$。单位圆盘是$\mathbb{P}^1$的一个半球，其对应部分为$\frac{1}{2}$。
:::

::: check chk:divl-degree
1. 求$\mathbb{P}^1$上过渡函数为$g_{10} = 5 z^3$的线丛的次数。
2. 设紧曲面上的线丛$L$次数为$0$，且有全纯截面$s \neq 0$。证明$L$是平凡的。
3. 证明$h = 1$定义了$\mathbb{C}/\Lambda$的典范丛上的一个度量，使得在$|dz| = 1$处该度量为1，并求其曲率。
:::
