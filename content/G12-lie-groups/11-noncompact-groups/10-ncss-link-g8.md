---
title: 对称空间
---

本节把本章与G8中的对称空间联系起来。设$\mathfrak{g}$没有紧单理想。紧理想的子群固定$G/K$的每个点，因此我们不会损失任何一般性。

## 空间$G/K$ {#sec:ncss-link-g8-space link=G8}

由@thm:ncss-cartan，$G/K = \operatorname{Ad}(G)/K_1$，其中紧群为$K_1 = \operatorname{Ad}(K)$，即使$K$非紧也一样。因此$(\operatorname{Ad}(G), K_1)$是一个对称对（@def:rsym-pair）。满足$[U, \mathfrak{p}] = 0$的$U \in \mathfrak{k}$构成$\mathfrak{g}$在$\mathfrak{k}$中的一个理想。它是紧理想，所以$U = 0$，且该对称对是有效的。我们将$\mathfrak{p}$与$o = eK$处的切空间等同起来。Killing型是$\mathfrak{p}$上的内积，$K$保持它，因此它给出$G/K$上的度量，$G$保持该度量，且$G/K$是对称空间（@thm:rsym-pair）。

对于正交规范的$X, Y \in \mathfrak{p}$，令$\operatorname{sec}(X, Y)$为它们所张平面的截面曲率，G8把它记为$K(X, Y)$。由@thm:rsym-curvature及$\kappa$的不变性，
$$ \operatorname{sec}(X, Y) = -\kappa([[X, Y], Y], X) = \kappa([X, Y], [X, Y]) \le 0 . $$ {#eq:ncss-curvature}
符号是正确的，因为$[X, Y] \in \mathfrak{k}$，其中$\kappa$为负。对于$SL(2, \mathbb{R})$，取$X = \operatorname{diag}(1, -1)/\sqrt8$和$Y = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}/\sqrt8$。那么$[X, Y] = \frac14\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$，而@eq:ncss-kappa-sl2给出的曲率为$-\frac12$。所以$G/K$是另一种尺度的上半平面：$\kappa$是通常度量的两倍。

由@eq:rsym-ricci，Ricci曲率在$\mathfrak{p}$上是$-\frac12\kappa$，且为负定。所以$G/K$是非紧型的（@def:rsym-types），且@thm:rsym-types适用。经过$o$的测地线是$\exp(tX)o$，其中$X \in \mathfrak{p}$。所以Cartan分解的微分同胚$\mathfrak{p} \to G/K$就是黎曼几何的指数映射。@thm:ncss-maximal-compact证明中的曲线$p_t$是测地线。

## 平坦子与极坐标 {#sec:ncss-link-g8-flats link=G8}

集合$\exp(\mathfrak{a})o$是一个平坦子，即一个欧氏空间的副本，而实秩就是该对称空间的秩（@lem:rsym-flats，@def:rsym-rank）。由@cor:ncss-kak，每个点都是$k\exp(H)o$，其中$H \in \overline{\mathfrak{a}^+}$唯一。它到$o$的距离是$\kappa(H, H)^{1/2}$。@thm:ncss-haar的密度$\prod\sinh(\alpha(H))^{m_\alpha}$是$K$经过该点的轨道面积，差一个常数。

## 再次讨论紧子群 {#sec:ncss-link-g8-compact link=G8}

为给出@thm:ncss-maximal-compact的第二个证明，设紧子群$C$作用在Hadamard流形$G/K$上。它的轨道有界。由@thm:chad-cartan-fixed-point，它有不动点$go$，且$g^{-1}Cg \subseteq K$。G8取轨道周围最小球的中心。Cartan使用了另一个中心@bridson1999：即$d(x, co)^2$在$c \in C$上的平均值取最小的点$x$。第11.3节用指数函数之和@eq:ncss-convex代替距离的平方。三个证明都用一个有唯一极小值的凸函数。

三个常曲率平面是最简单的情形。球面 $SU(2)/U(1)$ 是 $\mathbb{H}^2 = SL(2, \mathbb{R})/SO(2)$ 的对偶：其代数是 $\mathfrak{k} \oplus i\mathfrak{p}$，曲率符号也会改变（@prop:rsym-dual）。欧几里得平面是其运动群模去旋转群得到的商空间。那里 $[\mathfrak{p}, \mathfrak{p}] = 0$，所以曲率为 $0$，并且该群不是半单群。

::: check chk:ncss-link-g8
1. 对于哪个$X, Y \in \mathfrak{p}$，曲率@eq:ncss-curvature等于$0$？
2. $SL(n, \mathbb{R})/SO(n)$中平面的最大维度是多少？
3. $SL(3, \mathbb{R})/SO(3)$的曲率是否有负的上界？
:::
