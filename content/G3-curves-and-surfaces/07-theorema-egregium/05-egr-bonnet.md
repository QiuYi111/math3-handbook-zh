---
title: 邦内定理
---

曲线的基本定理（@thm:scv-fundamental）指出，曲率和挠率把曲线确定到刚体运动为止，并且满足$\kappa > 0$的任意一对函数都能实现。对于曲面，数据是六个函数$E$、$F$、$G$、$e$、$f$、$g$。由@sec:egr-compatibility，它们必须满足高斯方程以及科达齐-迈纳尔迪方程。邦内定理指出，这就是全部条件，并且这些数据确定曲面。

## 定理的陈述

::: theorem thm:egr-bonnet (邦内定理)
设$U \subseteq \mathbb{R}^2$是开集，$E$、$F$、$G$、$e$、$f$、$g$是$U$上的光滑函数，满足$E > 0$和$EG - F^2 > 0$。用@eq:egr-christoffel-systems和$K = (eg - f^2)/(EG - F^2)$定义克里斯托费尔符号，并假设@eq:egr-gauss和@eq:egr-codazzi在$U$上成立。那么$U$的每一点都有一个开邻域$V$，其上有一个正则参数化$\mathbf{x} \colon V \to \mathbb{R}^3$，其第一、第二基本形式的系数分别是$E$、$F$、$G$和$e$、$f$、$g$。如果$V$是道路连通的，那么两个这样的参数化相差一个刚体运动。因此，这六个函数把曲面确定到刚体运动为止。
:::

我们把这个关于曲面的定理称为**邦内定理**。它的最后两句就是下面的@thm:egr-bonnet-unique。存在性部分我们不予证明。高斯-魏因加滕方程组是关于标架$\mathbf{x}_u$、$\mathbf{x}_v$、$\mathbf{N}$的一阶偏微分方程组，其中含有一个关于$u$的导数和一个关于$v$的导数。这样的方程组有解，当且仅当这两个方向的导数相容，这是弗罗贝尼乌斯关于一阶方程组的定理。相容条件是标架的混合偏导数相等，而@sec:egr-compatibility表明，它由高斯方程和科达齐-迈纳尔迪方程组成。当$U$是圆盘时，在整个$U$上存在一个映射$\mathbf{x}$，但它不一定是一一的。第12章用存在性部分来构造具有$K = -1$的曲面。

## 唯一性

唯一性部分只需用到第一章的线性方程组。这里的刚体运动是映射$T(\mathbf{p}) = Q\mathbf{p} + \mathbf{b}$，其中正交矩阵$Q$的行列式为$1$。

::: theorem thm:egr-bonnet-unique (基本形式确定曲面)
设$U \subseteq \mathbb{R}^2$是开集且道路连通，$\mathbf{x}, \bar{\mathbf{x}} \colon U \to \mathbb{R}^3$是带有参数表示法向量的正则参数化。假设它们有相同的系数$E$、$F$、$G$和$e$、$f$、$g$。那么存在刚体运动$T$，使$\bar{\mathbf{x}} = T \circ \mathbf{x}$在$U$上成立。
:::

::: proof
固定$\mathbf{q}_0 \in U$。设$P$是以$\mathbf{x}_u$、$\mathbf{x}_v$、$\mathbf{N}$在$\mathbf{q}_0$处的值为列的矩阵，$\bar P$对$\bar{\mathbf{x}}$同样定义。两者的内积矩阵都是
$$ P^{\mathsf T}P = \bar P^{\mathsf T}\bar P = \begin{pmatrix} E & F & 0 \\ F & G & 0 \\ 0 & 0 & 1 \end{pmatrix} , $$
而且两者的行列式都是$\langle \mathbf{x}_u \times \mathbf{x}_v, \mathbf{N} \rangle = \sqrt{EG - F^2} > 0$。设$Q = \bar P P^{-1}$。则$Q^{\mathsf T}Q = (P^{-1})^{\mathsf T}\bar P^{\mathsf T}\bar P P^{-1} = (P^{-1})^{\mathsf T}P^{\mathsf T}P\,P^{-1} = I$且$\det Q = \det\bar P/\det P > 0$。因此$Q$是正交矩阵，且$\det Q = 1$。设$T(\mathbf{p}) = Q\mathbf{p} + \bar{\mathbf{x}}(\mathbf{q}_0) - Q\mathbf{x}(\mathbf{q}_0)$。

参数表示$T \circ \mathbf{x}$的导数为$Q\mathbf{x}_u$和$Q\mathbf{x}_v$，所以它的$E$、$F$、$G$与$\mathbf{x}$相同。由于$\det Q = 1$，有$Q\mathbf{a} \times Q\mathbf{b} = Q(\mathbf{a} \times \mathbf{b})$，所以它的法向量是$Q\mathbf{N}$，而由@eq:gmap-efg得到相同的$e$、$f$、$g$。在$\mathbf{q}_0$处，它有与$\bar{\mathbf{x}}$相同的值和相同的标架。因此我们可以把$\mathbf{x}$换成$T \circ \mathbf{x}$，并假设$\mathbf{x}$和$\bar{\mathbf{x}}$在$\mathbf{q}_0$处连同标架一起相同。下面证明这时$\mathbf{x} = \bar{\mathbf{x}}$在$U$上成立。

设$A$是在$\mathbf{q} \in U$处满足$\mathbf{x} = \bar{\mathbf{x}}$、$\mathbf{x}_u = \bar{\mathbf{x}}_u$、$\mathbf{x}_v = \bar{\mathbf{x}}_v$和$\mathbf{N} = \bar{\mathbf{N}}$的点的集合。它包含$\mathbf{q}_0$，并且在$U$中是闭集，因为这些映射都是连续的。下面证明它是开集。设$\mathbf{q}_1 \in A$，并设$B \subseteq U$是以$\mathbf{q}_1$为中心的开圆盘。对$\mathbf{q} \in B$，令$\mathbf{w} = \mathbf{q} - \mathbf{q}_1$，并对$s \in [0, 1]$令$\mathbf{c}(s) = \mathbf{q}_1 + s\mathbf{w}$。设$\Phi(s)$是以$\mathbf{x}_u$、$\mathbf{x}_v$、$\mathbf{N}$在$\mathbf{c}(s)$处的值为行的$3 \times 3$矩阵。由@eq:egr-frame和@eq:gmap-weingarten，
$$ \Phi'(s) = \big( w_1 C_1(\mathbf{c}(s)) + w_2 C_2(\mathbf{c}(s)) \big)\,\Phi(s) , \quad C_1 = \begin{pmatrix} \Gamma^1_{11} & \Gamma^2_{11} & e \\ \Gamma^1_{12} & \Gamma^2_{12} & f \\ a_{11} & a_{21} & 0 \end{pmatrix} , \quad C_2 = \begin{pmatrix} \Gamma^1_{12} & \Gamma^2_{12} & f \\ \Gamma^1_{22} & \Gamma^2_{22} & g \\ a_{12} & a_{22} & 0 \end{pmatrix} . $$ {#eq:egr-frame-system}
由@prop:egr-christoffel-formulas和@thm:gmap-weingarten，$C_1$和$C_2$的元素都是六个系数及其导数的函数。所以$\bar{\mathbf{x}}$的矩阵$\bar\Phi(s)$满足同样的线性方程组，并且$\bar\Phi(0) = \Phi(0)$。矩阵$\Phi$的每一列都满足形如@eq:scv-linear-system的线性方程组，所以由@thm:scv-linear-ode，$\Phi = \bar\Phi$在$[0, 1]$上成立。于是$(\mathbf{x} - \bar{\mathbf{x}})(\mathbf{c}(s))$的导数为$w_1(\mathbf{x}_u - \bar{\mathbf{x}}_u) + w_2(\mathbf{x}_v - \bar{\mathbf{x}}_v) = \mathbf{0}$，因此它是常数，且在$s = 0$处等于$\mathbf{0}$。所以$\mathbf{q} \in A$，且$B \subseteq A$。

集合$A$是开集，是$U$中的闭集，且非空。在$A$上取$1$、在$U \setminus A$上取$0$的该函数，在$U$上连续，因为这两个集合都是开集。由@prop:path-connected-ivt，它不能取值$0$和$1$而跳过其间的值。所以它在所有点处都等于$1$，且$A = U$。
:::

这个证明就是@thm:scv-fundamental的证明，只是把Frenet方程换成高斯-魏因加滕方程。新的地方是标架依赖于两个变量，我们沿着线段来追踪它。那里正交的Frenet标架，在这里变成了内积矩阵固定的标架。

## 使用该定理

::: example ex:egr-bonnet-plane (平面形状的曲面)
设$\bar{\mathbf{x}} \colon U \to \mathbb{R}^3$是连通空间$U$上的一个坐标图，具有$E = G = 1$、$F = 0$和$e = f = g = 0$。平面的坐标图$(u, v, 0)$具有相同的六个函数。因此对于刚体运动有$\bar{\mathbf{x}}(u, v) = Q(u, v, 0) + \mathbf{b}$，$\bar{\mathbf{x}}$的像为平面上的一个开集。
:::

::: example ex:egr-bonnet-sphere (形状为球面的曲面)
球面的图表$\mathbf{x}(\theta, \varphi) = r(\cos\varphi\cos\theta, \cos\varphi\sin\theta, \sin\varphi)$具有$E = r^2\cos^2\varphi$、$F = 0$、$G = r^2$，且其正常向量为$e = -r\cos^2\varphi$、$f = 0$、$g = -r$。因此$e = -E/r$、$f = -F/r$、$g = -G/r$。一个在连通集上具有这六个函数的图表，是半径为$r$的球面经刚体运动得到的一小部分。
:::

表面的数据通常不由六个函数给出。该定理对这些方程所说明的内容很重要。它们的每一个解都表示一个曲面，因此关于具有给定高斯曲率和平均曲率的曲面的问题，就转化为这些问题方程的问题。一个具有$K = -1$的曲面，在其坐标下满足$E = G = 1$、$F = \cos\theta$、$e = g = 0$和$f = \sin\theta$，其中角度为$\theta(u, v)$。此时高斯方程简化为单个方程$\theta_{uv} = \sin\theta$。第12章展示了这一点，并利用@thm:egr-bonnet将每个解$\theta$还原为一个曲面。

::: check chk:egr-bonnet
1. 同一连通路径上的两个图表具有相同的$U$，$E$，$F$，$G$，但$e$，$f$，$g$符号相反。它们之间有何关系？
2. 为何当$U$是两个不相交圆盘的并集时，@thm:egr-bonnet-unique的证明会失效？
:::
