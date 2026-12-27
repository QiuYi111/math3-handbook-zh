---
title: 由大次数除子得到的嵌入
---

由@thm:divl-linear-system-map可知，除子$D$与$l(D) = n + 1 \geq 1$给出一个全纯映射$\varphi_D \colon X \to \mathbb{P}^n$，且由第3部分可知，若该系统无基点，则超平面的逆像在$|D|$中是一个除子。因此，$\varphi_D$的几何性质可从其维数中读出。

::: definition def:acrv-very-ample (非常丰沛的除子) {lean="none: a holomorphic embedding into projective space needs a complex manifold structure on projective space, which Mathlib does not have"}
一个紧黎曼面上的除子$D$称为**非常 ample 除子**，如果$l(D) \geq 1$，$|D|$是基点自由的，且$\varphi_D$是一个嵌入。
:::

基点的条件不能省略。如果$p$是$|D|$的基点，则$\varphi_D = \varphi_{D - p}$，因此$\varphi_D$可以是嵌入，而超平面并不割出$|D|$中的除子。

::: proposition prop:acrv-separate (分离点和切线) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
设$D$是紧黎曼曲面$X$上的除子，且$l(D) \geq 1$。则$D$非常丰沛，当且仅当
$$ l(D - p - q) = l(D) - 2 \quad \text{for all } p, q \in X, \text{ with } p = q \text{ allowed} . $$ {#eq:acrv-separate}
:::

::: proof
设$f_0, \dots, f_n$是$L(D)$的一组基。去掉一个点会使$l$减少$0$或$1$（@thm:divl-dimension-bound）。

*假设@eq:acrv-separate成立。* 那么从$D$到$D - p$再到$D - p - q$，每一步维数都减少$1$。第一步表明$|D|$无基点（@eq:divl-base-point-free）。设$p \neq q$。存在不属于$L(D - p - q)$的$f = \sum_j a_j f_j$属于$L(D - q)$。由@thm:divl-linear-system-map的第3部分，超平面$\sum_j a_j X_j = 0$包含$\varphi_D(q)$而不包含$\varphi_D(p)$。所以$\varphi_D$是单射。设$p = q$，设$z$是以$p$为中心的坐标卡，并设$F_j = z^{D(p)} f_j$。这些函数在$p$附近全纯，且对某个$F_k(p) \neq 0$，因为$p$不是基点。存在不属于$L(D - 2p)$的$f = \sum_j a_j f_j$属于$L(D - p)$。所以$\sum_j a_j F_j$在$p$处有单零点，$\sum_j a_j F_j/F_k$也是。因此某个$F_j/F_k$在$p$处的导数非零，所以$\varphi_D$在$p$处是浸入。

*假设$D$非常丰沛。* 则对每个$p$有$l(D - p) = l(D) - 1$。设$p \neq q$。存在一个超平面，它包含$\varphi_D(q)$而不包含$\varphi_D(p)$。它给出一个属于$L(D - q)$但不属于$L(D - p - q)$的函数，所以$l(D - p - q) = l(D) - 2$。设$p = q$，并设$F_j/F_k$在$p$处的导数非零，且$F_k(p) \neq 0$。当$c = F_j(p)/F_k(p)$时，函数$F_j - c F_k = F_k (F_j/F_k - c)$在$p$处有单零点。所以$f_j - c f_k$属于$L(D - p)$而不属于$L(D - 2p)$，因此$l(D - 2p) = l(D) - 2$。
:::

@fig:acrv-separate展示了两种情况。对于$p \neq q$，该条件将两点分开；对于$p = q$，它找到一条通过$\varphi_D(p)$的超平面，且该超平面不与曲线相切。

::: figure fig:acrv-separate {fig=g6-acrv-separate width=0.95}
@prop:acrv-separate中平面曲线的两个条件，虚线是超平面。(a) 过$\varphi(q)$且不过$\varphi(p)$的直线来自$L(D - q)$中不在$L(D - p - q)$内的函数。(b) 与曲线相交于$\varphi(p)$的直线来自$L(D - p)$中不在$L(D - 2p)$内的函数。点线是切线。
:::

::: theorem thm:acrv-very-ample (次数至少为 2g + 1 的除子) {lean="none: the proof uses the Riemann-Roch theorem and embeddings into projective space, which Mathlib does not have"}
设$X$是亏格为$g$的紧黎曼曲面，$D$是满足$\deg D \geq 2g + 1$的除子。则$D$非常丰沛，且$\varphi_D$将$X$嵌入$\mathbb{P}^n$，其中$n = \deg D - g$。特别地，$X$可嵌入$\mathbb{P}^{g + 1}$。
:::

::: proof
由@prop:rroc-large-degree得$l(D) = \deg D + 1 - g \geq g + 2$，而@eq:acrv-separate成立。所以由@prop:acrv-separate，$D$非常丰沛，且$n = l(D) - 1 = \deg D - g$。除子$D = (2g + 1) p$给出$n = g + 1$。
:::

映射$\varphi_D$连续且单射，且$X$紧。所以$\varphi_D$是到其像上的同胚，其像在$\mathbb{P}^n$中闭。当$g = 0$且$\deg D = 1$时，该映射是到$\mathbb{P}^1$的双全纯映射。当$g = 1$且$\deg D = 3$时，它是第8.1节中的平面三次曲线。

界$2g + 1$是只依赖于次数的最好界。设$g \geq 1$且$D = K + p + q$，次数为$2g$。则由@prop:rroc-canonical得$l(D) = g + 1$和$l(D - p - q) = l(K) = g$，所以$D$不非常丰沛。映射$\varphi_D$把$p$和$q$映到同一点；若$p = q$，则它在$p$处的导数为$0$。

::: proposition prop:acrv-genus-two-space (空间中的亏格2曲面) {lean="none: the proof uses the theorem that a divisor of degree at least 2g + 1 is very ample, which rests on the Riemann-Roch theorem that Mathlib does not have"}
设$X$是亏格为$2$的紧黎曼曲面，且$\deg D = 5$。则$\varphi_D$将$X$嵌入$\mathbb{P}^3$。其像不在任何平面内，每个平面与它交于$5$个点，按除子@eq:divl-hyperplane-divisor的重数计。
:::

::: proof
这里$2g + 1 = 5$且$\deg D - g = 3$，所以第一个结论由@thm:acrv-very-ample得出。其余结论是@thm:divl-linear-system-map的第3部分，因为$|D|$中的除子次数为$5$。
:::

对$y^2 = x^5 - 1$和$D = 5 \infty$，这是@ex:acrv-genus-two的映射$(1 : x : x^2 : y)$。平面$\alpha + \beta x + \gamma x^2 + \delta y = 0$与$\delta \neq 0$在像上相交于$\delta^2 (x^5 - 1) = (\alpha + \beta x + \gamma x^2)^2$之处，这是关于$x$的$5$次多项式方程。

::: check chk:acrv-embedding
1. 在$\mathbb{P}^1$上，怎样的$D$使$D$非常丰沛？
2. 在环面上设$\deg D = 2$。当$D \sim p + q$时，求$l(D - p - q)$，并由此得出$D$不非常丰沛。
3. 求亏格为$3$的曲面上，@thm:acrv-very-ample所能给出的最小$n$，并求$\mathbb{P}^n$中曲线的次数。
:::
