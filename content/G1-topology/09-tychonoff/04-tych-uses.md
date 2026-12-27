---
title: 用途
---

蒂科诺夫定理将一族有限问题转化为一个紧空间。如果一个问题的每一有限部分都有解，那么所有解的闭集具有有限交集性质，紧性便保证了这些闭集的公共点。本节给出该方法的三个例子。

## 康托尔立方体与希尔伯特立方体

::: definition def:tych-cantor-cube (康托立方体)
对于一个集合$J$，其**康托立方体**$\{ 0, 1 \}^J$是离散空间$\{ 0, 1 \}$的若干个副本的乘积，每个副本对应于$j \in J$的一个元素。
:::

::: lean def:tych-cantor-cube
:::

一个点$\{ 0, 1 \}^J$是一个函数$J \to \{ 0, 1 \}$，即某个$J$子集的指示函数。一个基本开集在$J$的有限多个点上固定值。

::: theorem thm:tych-cantor-cube (康托尔立方体)
每个康托尔立方体都是紧致豪斯多夫空间。立方体$\{ 0, 1 \}^{\mathbb{N}}$通过映射$h(a) = \sum_{k \ge 0} 2 a_k 3^{-(k + 1)}$与康托尔集$C$同胚。
:::

::: lean thm:tych-cantor-cube
:::

第一个命题由@thm:tych-tychonoff和@prop:tych-hausdorff-product推出。第二个命题中，$h$是映射到$C$的双射，依据@prop:cpt-cantor-digits。该映射连续，因为$a$的前$n$个坐标固定了$h(a)$直到$3^{-n}$。从紧致空间到豪斯多夫空间的连续双射是同胚（@thm:tcpt-homeomorphism）。@exr:tych-cantor-set要求详细说明，@fig:tych-cantor-cube展示了该映射。

::: figure fig:tych-cantor-cube {fig=g1-tych-cantor-cube width=0.9}
0和1组成的数字词的二叉树，以及康托尔集第四步的区间。彩色的路径$0, 1, 1, 0$指向彩色区间。$\{ 0, 1 \}^{\mathbb{N}}$的一个固定前四个坐标的基本开集，映到$C$中位于一个长度为$3^{-4}$的区间内的部分。
:::

同样的方法适用于立方体$[0, 1]^{\mathbb{N}}$，由@thm:tych-tychonoff知它是紧的。@def:cpt-hilbert-cube的希尔伯特立方体$H$是所有满足$0 \le x_n \le 1/n$（对$n \ge 1$）的$x \in \ell^2$的集合。映射$t \mapsto (t_n / n)_{n \ge 1}$从$[0, 1]^{\{ 1, 2, \dots \}}$到$H$上是双射。它是连续的：给定$\varepsilon > 0$，取$N$使$\sum_{n > N} n^{-2} < \varepsilon^2 / 2$。那么，当两个像的前$N$个坐标之差小于$\varepsilon / \sqrt{2N}$时，它们的距离小于$\varepsilon$。由@thm:tcpt-homeomorphism知它是同胚。所以$[0, 1]^{\mathbb{N}}$上的乘积拓扑来自一个度量，而$H$在 N3 中的紧性是蒂科诺夫定理的一个特例。第10章讨论哪些空间的拓扑来自度量。

## 无限图的着色

图$G$有顶点集$V$和边集，每条边是一对不同的顶点。$G$的一个$k$-着色是一个映射$c \colon V \to \{ 1, \dots, k \}$，对每条边$uv$满足$c(u) \ne c(v)$。对于顶点集$F$，在$F$上的子图以两端都在$F$中的$G$的边为边。1951年，N. G. 德布鲁因和P. 埃尔德什证明了无限图不会带来新的障碍[@debruijn1951]。

::: theorem thm:tych-de-bruijn-erdos (德布鲁因-埃尔德什定理)
设$G$为一个图，$k \ge 1$。若在每一个有限顶点集上的子图都有$k$-着色，则$G$有$k$-着色。
:::

::: proof
给$\{ 1, \dots, k \}$赋予离散拓扑。所有映射$V \to \{ 1, \dots, k \}$构成的空间$X = \{ 1, \dots, k \}^V$由@thm:tych-tychonoff知是紧的。对于顶点的有限集$F$，令$C_F$为这样的映射的集合：它在$F$上的限制是在$F$上的子图的一个着色。$c \in C_F$是否成立只取决于有限多个值$c(v)$（$v \in F$）。所以$C_F$是基本开集的并，其补集也是基本开集的并：因此$C_F$是闭集。它不是空的，因为$F$上的子图的一个着色可以借助$F$之外的任意值延拓到$V$。对于有限集$F_1, \dots, F_n$，有$C_{F_1 \cup \dots \cup F_n} \subseteq C_{F_1} \cap \dots \cap C_{F_n}$，所以集合$C_F$具有有限交集性质。由@thm:tcpt-fip知，某个$c$属于所有这些集合。对每条边$uv$，$c \in C_{\{ u, v \}}$给出$c(u) \ne c(v)$。所以$c$是$G$的一个$k$-着色。
:::

::: lean thm:tych-de-bruijn-erdos
:::

@fig:tych-colouring展示了一个适用该定理的图。可以很容易地手算找出它的着色，但对于有不可数多个顶点的图，没有逐步的方法可用，要靠紧致性来完成。

::: figure fig:tych-colouring {fig=g1-tych-colouring width=0.95}
一个无限的三角形带。它的每个有限子图都有3-着色，所以由定理知整个带有3-着色。颜色画成一个彩色实心点、一个黑点和一个空心点。虚线框标出一个有限顶点集$F$；该带的着色属于闭集$C_F$。
:::

紧空间的乘积给出其他同类结果。在泛函分析中，N7卷证明了巴拿赫-阿劳格鲁定理：赋范空间的对偶空间的闭单位球关于弱-$*$拓扑是紧的。其证明把该球看作紧区间乘积中的闭子集，每个向量对应一个区间。

## 逻辑的紧致性定理 {#sec:tych-link-f2 link=F2}

F2证明了紧致性定理：一个命题公式集$\Gamma$若是有限可满足的，则是可满足的。本节的这种方法对任意大小的命题变元集$P$都给出证明。真值指派是康托尔立方体$\{ 0, 1 \}^P$中的一个点。公式$\varphi$只有有限多个变元，所以一个指派是否满足$\varphi$只取决于有限多个坐标。因此满足$\varphi$的指派的集合$M(\varphi)$是既开又闭的。若$\Gamma$是有限可满足的，则集合$M(\varphi)$（$\varphi \in \Gamma$）具有有限交集性质。由@thm:tych-cantor-cube知该立方体是紧的，所以某个指派属于所有这些集合，并满足$\Gamma$。

::: check chk:tych-uses
1. $\mathbb{N}$的哪个子集的指示函数属于$\{ 0, 1 \}^{\mathbb{N}}$的固定$a_0 = 1$和$a_2 = 0$的基本开集中？给出两个。
2. 在证明@thm:tych-de-bruijn-erdos时，为什么$C_F$不为空？
3. 有三个顶点的圈没有2-着色。当$k = 2$时，它的哪个集合$C_F$是空的？
:::
