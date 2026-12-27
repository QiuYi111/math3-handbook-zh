---
title: 切分矩阵的三种方式
---

设$G = SL(2, \mathbb{R})$。它包含旋转子群$K = SO(2)$，包含正对角矩阵的子群$A$，还包含由矩阵$\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}$组成的子群$N$。

::: example ex:ncss-three (一个矩阵，三种分解方式)
设 $g = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$。

*旋转、对角、三角。* 第一列的长度为$\sqrt5$。把$e_1$转到它的方向上，所用的旋转$k$给出
$$ g = kan = \begin{pmatrix} 0.8944 & -0.4472 \\ 0.4472 & 0.8944 \end{pmatrix} \begin{pmatrix} 2.2361 & 0 \\ 0 & 0.4472 \end{pmatrix} \begin{pmatrix} 1 & 0.6 \\ 0 & 1 \end{pmatrix} . $$ {#eq:ncss-kan}
这里$k = \frac{1}{\sqrt5}\begin{pmatrix} 2 & -1 \\ 1 & 2 \end{pmatrix}$，$a = \operatorname{diag}(\sqrt5, \frac{1}{\sqrt5})$，而$n$的条目为$\frac35$。

*旋转乘以正矩阵。* 由极分解（@thm:spec-polar）有$g = kp$，其中$p$是$g^Tg$的正平方根。我们的$g$本身是对称矩阵，特征值为正，所以这里$p = g$且$k = 1$。

*旋转、对角、旋转。* $g$的特征值是$\frac{3 \pm \sqrt5}{2}$，且$g = kDk^{-1}$，其中
$$ D = \operatorname{diag}(2.6180, 0.3820) = \exp\operatorname{diag}(0.9624, -0.9624) . $$ {#eq:ncss-kdk}
数$2.6180$是黄金比例$\varphi = \frac{1 + \sqrt5}{2}$的$\varphi^2$，且$0.9624 = 2\log\varphi$。
:::

两个对角矩阵不同。@eq:ncss-kan中的矩阵给出列的长度，@eq:ncss-kdk中的矩阵给出椭圆$g(S^1)$的半轴长度。

每种分解都说明了上半平面上半平面运动$\tau \mapsto \frac{2\tau + 1}{\tau + 1}$的不同方面。点$i$映到$g(i) = \frac{2i + 1}{i + 1} = \frac{3 + i}{2}$。在@eq:ncss-kan中，因子$n$沿水平线把$i$移到$i + 0.6$。然后$a$乘以$5$得到$3 + 5i$。最后$k$绕其不动点$i$旋转。在@eq:ncss-kdk中，第一个因子固定$i$，而$D$把它竖直向上移到$\varphi^4i$。最后一个因子再次绕$i$旋转。所以$i$移动的双曲距离为$4\log\varphi = 1.9248$，是$\log D$的条目的两倍。

## 设定 {#sec:ncss-setting}

本章中，$\mathfrak{g} \ne 0$是有限维实半单李代数，其 Killing 形式为$\kappa$。字母$G$表示一个连通李群，其李代数为$\mathfrak{g}$。我们*不*假设$G$是矩阵群，也不假设它的中心$Z(G)$是有限的。若某处需要这些条件，文中会说明。中心是离散的，因为$\mathfrak{g}$的中心是$0$。映射$\operatorname{Ad} \colon G \to \operatorname{Aut}(\mathfrak{g})$的核为$Z(G)$（@cor:gliea-center）。

用三个群来检验每个定理。

1. $SL(2, \mathbb{R})$，或它对$\pm 1$的商群。这里一切都能算出来。
2. 万有覆盖群$\widetilde{SL}(2, \mathbb{R})$。它的中心是无限循环群，它不是矩阵群（@thm:lcor-not-matrix）。定理中的群$K$将是$\mathbb{R}$，它不是紧致的。
3. 一个紧致群，例如$SU(2)$。那里$K = G$，其余因子都是平凡的。像$SU(2) \times SL(2, \mathbb{R})$这样的乘积含有一个紧致单因子和一个非紧致因子。

第八章中，字母$\Phi$表示极大环面的根。本章中，它表示第11.4节的限制根。

::: check chk:ncss-opening
1. 求矩阵$k$、$a$、$n$，使$g = \begin{pmatrix} 0 & -1 \\ 1 & 1 \end{pmatrix}$。
2. 求$k_1$、$D$、$k_2$，使$g = \begin{pmatrix} 0 & -2 \\ \frac12 & 0 \end{pmatrix}$，其中对角矩阵$D$的第一个条目至少为$1$。
3. $\operatorname{diag}(e^t, e^{-t})$将点$i$移动多远？
:::
