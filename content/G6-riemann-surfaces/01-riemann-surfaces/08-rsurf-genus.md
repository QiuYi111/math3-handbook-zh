---
title: 亏格
---

一个紧致黎曼面首先是一个紧致曲面。G5 已经将紧致曲面按照同胚关系分类。本节找出其中哪些曲面带有复结构，并指出那个能区分它们的唯一数值。

设$X$是紧黎曼面。它是连通的 Hausdorff 空间，其坐标卡使它成为维数为$2$的拓扑流形。所以它是 G5 意义下的闭曲面。根据 Radó 三角剖分定理（@thm:cw-rado），它同胚于由三角形族$W$构成的曲面$X_W$，并且由@lem:cw-one-polygon可知，它同胚于由单个字$w$构成的曲面$X_w$。得到三角剖分的第二条途径绕开了这个定理。$X$在 1.2 节给出的光滑结构有由@thm:pou-triangulation给出的光滑三角剖分，@exr:rsurf-triangulable给出了具体构造。由@thm:cw-classification可知，$X$恰好同胚于以下曲面之一：$S^2$和满足$g \ge 1$的曲面$M_g$，以及满足$h \ge 1$的曲面$N_h$。

$N_h$这类曲面不会出现。由@prop:rsurf-orientable可知，$X$具有定向的坐标图。在光滑流形上，定向坐标图给出同调定向，正如G5第11章第11.7节所示，因此$X$在G5第11章的意义下是可定向的。由@thm:pdual-top-homology可知，$H_2(X) \cong \mathbb{Z}$。同一定理给出$H_2(N_h) = 0$，因为$N_h$不可定向。同调是拓扑不变量，所以$X$不与任何$N_h$同胚。这证明了下一个定义的第一部分。

::: definition def:rsurf-genus (亏格) {lean="none: the definition needs the classification of compact surfaces, which Mathlib does not have"}
设$X$为一个紧致黎曼面。则$X$同胚于$S^2$，或恰好同胚于一个具有$g \ge 1$的表面$M_g$。紧致黎曼面的**亏格$X$**在第一种情况下为$g(X) = 0$，在第二种情况下为$g(X) = g$。
:::

回想一下，$M_g$是单词$a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$的表面。它的细胞结构有一个顶点，$2 g$条边和一个面。因此它的欧拉示性数是$\chi(M_g) = 1 - 2g + 1$。由@prop:shom-euler应用于细胞链复形可知，这个数值也是同调群秩的交错和。所以它是一个拓扑不变量，对于每个紧致黎曼面
$$ \chi(X) = \sum_{n=0}^{2} (-1)^n \operatorname{rank} H_n(X) = 2 - 2 g(X) . $$ {#eq:rsurf-euler-genus}
这里 $H_0(X) \cong H_2(X) \cong \mathbb{Z}$，所以 $H_1(X)$ 的秩是 $2g$。任意一个包含 $X$、有 $V$ 个顶点、$E$ 条边和 $F$ 个三角形的三角剖分，会产生 $V - E + F = 2 - 2g$。这就是第二章计算亏格的方法：它通过一个全纯映射，将 $\mathbb{P}^1$ 的一个三角剖分提升。

前两个流形现在具有其亏格。球面 $\mathbb{P}^1$ 通过立体投影与 $S^2$ 同胚，因此 $g(\mathbb{P}^1) = 0$。对于一个格子 $\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$，将 $1$ 映射到 $\omega_1$ 且将 $i$ 映射到 $\omega_2$ 的实线性映射将 $\mathbb{Z}^2$ 映射到 $\Lambda$。它诱导了一个同胚 $\mathbb{R}^2/\mathbb{Z}^2 \to \mathbb{C}/\Lambda$。单位正方形及其边通过平移粘合构成词 $a b a^{-1} b^{-1}$，因此 $\mathbb{C}/\Lambda \cong M_1$ 且 $g(\mathbb{C}/\Lambda) = 1$。

对于表面$y^2 = x^5 - 1$，按片计数已暗示了答案。在$\mathbb{P}^1$上它有两片，这两片在$x^5 - 1$的五个根以及在$\infty$处相交，根据第1.7节。以这些六个点作为顶点对$\mathbb{P}^1$进行三角剖分，使得$V - E + F = 2$成立。将这个三角剖分提升到该表面。每条边和每个面都有两个提升，每个顶点也有两个提升，除了六个分支点，它们只有一个。因此$\chi = 2 \cdot 2 - 6 = -2$，其亏格为$2$。第二章将这一计数转化为黎曼-赫尔维茨公式。它还证明了克莱因四次曲面的亏格为$3$，费马曲线的次数为$d$时，其亏格为$(d - 1)(d - 2)/2$（@fig:rsurf-genus）。

::: figure fig:rsurf-genus {fig=g6-rsurf-genus width=0.95}
亏格为$0$、$1$、$2$和$3$的闭合定向曲面，以及各自对应的带边曲面：球面$\mathbb{P}^1$、环面$\mathbb{C}/\Lambda$、曲面$y^2 = x^5 - 1$和克莱因四次曲面。费马四次曲面的亏格为$3$。
:::

亏格是拓扑不变量，但它不能确定复结构。所有环面$\mathbb{C}/\Lambda$都同胚于$M_1$。当格点满足$\Lambda' = a \Lambda$（对某个$a \ne 0$）时，两个环面才双全纯，第7章用$j$-不变量证明了这一点。所以$M_1$上的复结构构成一族，由一个复参数刻画。亏格$0$则不同：第6章证明，每个亏格为$0$的紧黎曼曲面都双全纯于$\mathbb{P}^1$。

::: check chk:rsurf-genus
1. 求紧黎曼曲面$\mathbb{P}^1$和$\mathbb{C}/(\mathbb{Z} + \mathbb{Z} i)$的亏格，以及每个曲面的$H_1$的秩。
2. 数一数正八面体的顶点、棱和面，并验证该球面的亏格为 $0$。
3. 表面$y^2 = h(x)$，具有$\deg h = 3$个不同的根，有四个分支点位于$\mathbb{P}^1$上。通过逐片计数再求其亏格。
:::
