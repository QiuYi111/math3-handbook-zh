---
title: 欧拉示性数与高斯-博内定理
---

G3把紧曲面的欧拉示性数定义为三角剖分下的$V - E + F$，证明了它与三角剖分无关，并计算出总曲率$\int K \, dA = 2\pi\chi$。本节说明$V - E + F$是贝蒂数的交错和，并把高斯-博内定理理解为关于$H^2$中某个类的命题。

## 两个欧拉示性数 {#sec:drc-link-g3-euler link=G3}

::: proposition prop:drc-euler (两个欧拉示性数一致) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
设$S$是一个紧致曲面，其三角剖分$\mathcal{T}$有$V$个顶点、$E$条边和$F$个面。则
$$ V - E + F = b_0(S) - b_1(S) + b_2(S) = \chi(S) . $$ {#eq:drc-euler}
:::

::: proof
1. 设$n_0 = V$、$n_1 = E$、$n_2 = F$，设$\partial_k$为$\mathcal{T}$在$\mathbb{R}$上的边界矩阵，设$r_k$为其秩，且满足$r_0 = r_3 = 0$。单纯复形的贝蒂数为$\beta_k = n_k - r_k - r_{k+1}$，如@alg:drc-betti所示。然后
$$ \beta_0 - \beta_1 + \beta_2 = (n_0 - r_1) - (n_1 - r_1 - r_2) + (n_2 - r_2) = n_0 - n_1 + n_2 , $$
因为秩成对抵消。
2. $\mathcal{T}$相对于$\mathbb{R}$的单纯同调等于$S$的奇异同调 [@hatcher2002, 定理 2.27]。由@thm:drc-de-rham,$H^k(S) \cong \operatorname{Hom}(H_k(S; \mathbb{R}), \mathbb{R})$，所以$\beta_k = b_k(S)$。
:::

第一部分是线性代数，适用于每个有限复流形。第二部分基于我们已陈述的两个定理。该结果给出了一个新证明：$V - E + F$与三角剖分无关（@thm:ggb-chi-invariant），因为@eq:drc-euler右边未提及$\mathcal{T}$。它还将@def:ggb-euler-characteristic的欧拉示性数推广到非定向曲面，而G3未涉及这一点，其中对克莱因瓶使用了$\chi(\mathbb{R}P^2) = 1$和$\chi = 0$。

## 高斯-博内定理作为关于一个类的陈述 {#sec:drc-link-g3-class link=G3}

设$S$为一个紧致连通定向曲面，并配备一个黎曼度量，设$dA$为其面积微元。形式$K \, dA$是一个$2$形式，因此它是闭形式。根据@thm:drc-top-cohomology的第一部分中的单射性（我们未予证明），其同调类由其积分所确定。对于$S = T^2$，@prop:drc-torus已证明这一点。设$\mu$为任意一个$2$形式，且满足$\int_S \mu = 1$。则高斯-博内定理（@thm:ggb-gauss-bonnet）说明
$$ [K \, dA] = 2\pi\chi(S) \, [\mu] \quad \text{in } H^2(S) . $$ {#eq:drc-gauss-bonnet-class}
改变度量。这样$K$和$dA$会变，但类不变，因为积分仍是$2\pi\chi(S)$。第九章还说明得更多：在局部上，对于标架（@eq:stk-connection-curvature）的联络形式$\theta$，有$K \, dA = -d\theta$。所以$K \, dA$在毎个有标架的集合上是恰当的，它的类是覆盖整个$S$的标架的障碍。$K \, dA / 2\pi$的类是切丛的欧拉类，其积分是$\chi(S)$。G9对一切向量丛构造了这样的类，它们来自联络的曲率。

对曲面$S \subset \mathbb{R}^3$，高斯映射$N \colon S \to S^2$把$S^2$的面积形式拉回到$K \, dA$。所以@eq:drc-gauss-map给出$\deg N \cdot 4\pi = 2\pi\chi(S)$，并且
$$ \deg N = \tfrac{1}{2}\chi(S) = 1 - g $$ {#eq:drc-gauss-map-degree}
（曲面亏格为$g$时）。球面有$\deg N = 1$，环面有$0$，亏格为$2$的曲面有$-1$。环面的高斯映射是满射，但在计数@eq:drc-degree-count中，外部和内部两部分的贡献相互抵消。

## 毛球定理再论 {#sec:drc-link-g3-hairy link=G3}

G3证明了：紧致可定向曲面若满足$\chi \ne 0$，则其上每个向量场都有零点（@thm:ggb-hairy-ball）。证明对零点指数求和，并用到了庞加莱-霍普夫定理（@thm:ggb-poincare-hopf）。@prop:drc-hairy-ball用另一种方法证明了$S^2$的情形。若向量场没有零点，则对径映射将与恒等映射同伦，这与$\deg a = -1$矛盾。度数证明适用于所有偶维球面$S^{2k}$，其中$k = 1$就是G3中的球面。指数证明适用于所有满足$\chi \ne 0$的曲面。霍普夫把这两种想法结合起来：在紧致流形上，只有孤立零点的向量场的指数之和等于@eq:drc-euler-characteristic的$\chi(M)$[@hopf1927]。G5用本章中的度数证明了这一点。

::: check chk:drc-link-g3
1. 克莱因瓶的三角剖分有$V = 16$和$E = 48$。由@prop:drc-euler和贝蒂数$1, 1, 0$求$F$。
2. 在$\mathbb{R}^3$中，求亏格为$3$的曲面的$\deg N$。
3. 为什么在环面上，虽然$K \, dA$不$0$，@eq:drc-gauss-bonnet-class的类却是$0$？
:::
