---
title: 度量与标架
---

设$x = (x^1, \dots, x^n)$为$U \subseteq M$上的坐标图，其坐标场为$\partial_i = \frac{\partial}{\partial x^i}$。在$U$上，度量为由$G = (g_{ij})$给出的对称正定矩阵，其光滑分量为$g_{ij} = \langle \partial_i, \partial_j \rangle$。则$g = \sum_{i, j} g_{ij} \, dx^i \, dx^j$，且$\langle X, Y \rangle = \sum_{i, j} g_{ij} X^i Y^j$。若$y$是另一个坐标图，且$J$是$\frac{\partial x^i}{\partial y^j}$的导数矩阵，则$g$在坐标图$y$中的矩阵为
$$ \tilde{G} = J^{\mathsf T} G J . $$ {#eq:rmet-change}
在平面的极坐标下，这将$dx^2 + dy^2$转化为$dr^2 + r^2 d\theta^2$。

在每一点，满足$|w| \le \rho$的向量$w$构成一个椭球，当$n = 2$时为椭圆。在该坐标图中，它由$w^{\mathsf T} G w \le \rho^2$给出。坐标图压缩流形的地方，这个椭球就大。@fig:rmet-ellipses画出了两个度量的这些椭圆。

::: figure fig:rmet-ellipses {fig=g8-rmet-ellipses width=0.95}
切空间中的球$|w| \le 0.2$，画在两个坐标图中。（a）经度$u$、纬度$v$的球面，度量取$g = \cos^2 v \, du^2 + dv^2$。（b）度量取$g = \frac{dx^2 + dy^2}{y^2}$的半平面，其中球是半径为$0.2 y$的圆盘。
:::

## 正交标架

坐标场很少是正交的。

::: definition def:rmet-frame (正交标架场)
开集$U \subseteq M$上的一个**正交标架场**是一族$U$上的光滑向量场$E_1, \dots, E_n$，使得对每个$p \in U$，$E_1(p), \dots, E_n(p)$是$T_pM$的一组正交基。
:::

::: proposition prop:rmet-frames (正交标架局部存在)
$M$的每一点都有一个邻域，上面存在正交标架场。更确切地说，设$X_1, \dots, X_n$是$U$上的光滑向量场，在每个$p \in U$处构成$T_pM$的一组基。则$U$上存在唯一的正交标架场$E_1, \dots, E_n$，使得每个$E_k$都是$X_1, \dots, X_k$的线性组合，且$X_k$的系数为正。
:::

::: proof
我们在每一点使用格拉姆-施密特正交化过程。令
$$ V_k = X_k - \sum_{i < k} \langle X_k, E_i \rangle E_i , \qquad E_k = \frac{V_k}{|V_k|} , \qquad k = 1, \dots, n . $$
若$E_1, \dots, E_{k-1}$光滑，则$V_k$也光滑。它在任何点都不等于$0$，因为$X_k$不在$X_1, \dots, X_{k-1}$的线性张成中。因此$|V_k|$是光滑的正函数，且$E_k$光滑。在每一点，$E_k$是$X_1, \dots, X_k$张成的空间中与$X_1, \dots, X_{k-1}$正交、且$X_k$系数为正的单位向量。这就给出唯一性。第一个断言取坐标场即可。
:::

对偶标架是一族余切向量场$\omega^1, \dots, \omega^n$，满足$\omega^i(E_j) = \delta^i_j$。代入$E_j$可得$g = \sum_i \omega^i \otimes \omega^i$和$X = \sum_i \langle X, E_i \rangle E_i$。反之，若$g$是$n$个余切向量场的平方和，则这些余切向量场构成正交对偶标架。

::: example ex:rmet-polar-frame (一个不是坐标标架的标架)
在去掉$0$的平面上，$g = dr^2 + (r \, d\theta)^2$。所以$\omega^1 = dr$、$\omega^2 = r \, d\theta$是正交对偶标架，对偶标架为$E_1 = \partial_r$、$E_2 = \frac1r \partial_\theta$。若$E_1, E_2$是某个坐标图$(y^1, y^2)$的坐标场，则$\omega^2 = dy^2$应满足$d\omega^2 = 0$。但$d(r \, d\theta) = dr \wedge d\theta \ne 0$。
:::

存在正交坐标场的坐标图，仅当度量是平的，因为此时$g = \sum_i (dx^i)^2$。

## 向量与余向量

度量将$T_pM$与$T_p^*M$等同：向量$v$对应余向量$v^\flat = \langle v, \cdot \rangle$，余向量$\omega$对应向量$\omega^\sharp$，满足$\langle \omega^\sharp, w \rangle = \omega(w)$。在坐标图中，这对应于乘以$G$和乘以$G^{-1} = (g^{ij})$（@eq:tlie-musical）。在正交标架下，$E_i^\flat = \omega^i$，所以$v$和$v^\flat$的分量相同。

梯度$\nabla f = (df)^\sharp$（@def:tlie-gradient）在正交标架下为$\sum_i (E_i f) E_i$。

::: pitfall
坐标图中的数$X^i$与正交标架中的数$\langle X, E_i \rangle$是同一个向量的不同分量。只有对后一种分量，长度才等于它们平方和的平方根。
:::

## 局部等距变换

局部等距$F \colon (M, g) \to (N, h)$满足$F^*h = g$（@def:tlie-isometry）。等价地，对每个$p$，$dF_p$把$T_pM$的一组正交基映到$T_{F(p)}N$的一组正交基。对于$\mathbb{R}^3$中的曲面，这就是 G3 的定义。

局部等距保持每条曲线的长度，所以$d_h(F(p), F(q)) \le d_g(p, q)$。等距还保持距离，因为它的逆也满足相同的不等式。局部等距可能缩短距离：从$\mathbb{R}$到单位圆的映射$t \mapsto (\cos t, \sin t)$把$0$和$2\pi$映到同一点。

::: check chk:rmet-frames
1. 平面上一个开集上的度量为 $dx^2 + 2x \, dx \, dy + (1 + x^2) \, dy^2$。将其写成两个平方的和，并求出正交归一框架。
2. 设 $g = e^{2x}(dx^2 + dy^2)$。计算 $|\nabla x|$。
:::
