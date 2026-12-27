---
title: O(3) 和洛伦兹群
---

G2 通过等距变换群研究了三个平面，这是克莱因几何的方案（@def:erl-klein-geometry）。其中两个群是本章的矩阵群。本节把它们看作李群，并比较它们的李代数。

## 球面与双曲平面 {#sec:lgp-link-g2-groups link=G2}

由@thm:sph-isometries，球面$S^2$的等距变换是满足$A \in O(3)$的映射$x \mapsto Ax$。由@thm:hyb-isometries，双曲平面$\mathbf{H}^2$的等距变换是满足$A \in O^+(2, 1)$的映射$x \mapsto Ax$，即保持上叶的洛伦兹矩阵。这两个群都是$\mathrm{GL}_3(\mathbb{R})$的闭子群，且由@prop:lgp-dimensions，二者的维数都是$3$。每个群的作用都是传递的，且由@thm:lgp-homogeneous和@sec:lgp-actions，
$$ S^2 = O(3)/O(2) , \qquad \mathbf{H}^2 = O^+(2, 1)/O(2) , $$
两者的稳定子都是点$e_3$的同一个稳定子$O(2)$。两个平面的区别在群上，而不在稳定子上。

欧几里得几何也符合相同的模式。$\mathbb{R}^2$的等距变换构成映射$x \mapsto Qx + b$的群$\mathrm{E}(2)$，这是一个$3$维李群，且$\mathbb{R}^2 = \mathrm{E}(2)/O(2)$。G2 把这三种称为常曲率的三个平面，每一个都是$3$维李群的齐性空间，其稳定子为$O(2)$。

## 两个李代数 {#sec:lgp-link-g2-algebras link=G2}

$O(3)$的李代数是$\mathfrak{so}(3)$，基为$A_1, A_2, A_3$，括号为@eq:lgp-so3-brackets。群$O^+(2, 1)$由$A^{\mathsf{T}} J A = J$和$J = \operatorname{diag}(1, 1, -1)$所界定。沿曲线$A(t)$（其中$A(0) = I$）求导，得到它的李代数。
$$ \mathfrak{so}(2, 1) = \{ X : X^{\mathsf{T}} J + J X = 0 \} . $$
一组基是$xy$平面中的旋转$R$，以及两个加速变换$K_1$和$K_2$，它们是$xz$平面和$yz$平面中的加速变换在$0$处的导数：
$$ R = \begin{pmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix} , \quad K_1 = \begin{pmatrix} 0 & 0 & 1 \\ 0 & 0 & 0 \\ 1 & 0 & 0 \end{pmatrix} , \quad K_2 = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix} . $$
交换子为
$$ [R, K_1] = K_2 , \qquad [R, K_2] = -K_1 , \qquad [K_1, K_2] = -R . $$ {#eq:lgp-so21-brackets}
与$\mathfrak{so}(3)$比较：把$A_3$当作$R$，则$[A_3, A_1] = A_2$和$[A_3, A_2] = -A_1$对应前两个括号积，而$[A_1, A_2] = +A_3$与第三个括号积符号相反。这个符号就是曲率的符号。若两个运动沿垂直方向移动$e_3$，则它们的括号积是绕$e_3$的一个旋转，在球面上朝一个方向旋转，在$\mathbf{H}^2$上朝另一个方向旋转。

这两个代数不相等。在$\mathfrak{so}(3)$中，每个$\operatorname{ad} X = [X, \cdot]$与$X \ne 0$的叉积有特征值$0$和$\pm i\lVert \mathbf{x} \rVert$。在$\mathfrak{so}(2, 1)$中，$\operatorname{ad} K_1$将$R \mapsto -K_2$、$K_2 \mapsto -R$和$K_1 \mapsto 0$映射到，因此它在$R - K_2$上具有特征值$1$，在$R + K_2$上具有特征值$-1$。若存在同构，则会将$K_1$映射到一个具有实非零特征值的元素。因此，李代数已经能区分球面与双曲平面。代数$\mathfrak{so}(2, 1)$与$\mathfrak{sl}(2, \mathbb{R})$的@eq:lgp-sl2-brackets同构：映射$H \mapsto 2K_1$、$E \mapsto K_2 - R$、$F \mapsto K_2 + R$保持括号关系（@chk:lgp-link-g2）。

## 莫比乌斯群 {#sec:lgp-link-g2-mobius link=G2}

由@thm:pdh-half-plane-isometries，上半平面的保向等距变换是系数为实数且满足$ad - bc = 1$的莫比乌斯映射$z \mapsto \frac{az + b}{cz + d}$。矩阵$g$和$-g$给出相同的映射，所以这个群是$PSL(2, \mathbb{R}) = SL(2, \mathbb{R})/\{\pm I\}$，它是一个$3$维李群，李代数为$\mathfrak{sl}(2, \mathbb{R})$。它同构于$O^+(2, 1)$的恒等分支，这是@thm:lgp-su2-so3的双曲版本，核仍为$\{\pm I\}$。@sec:lgp-lie-groups的仿射群是满足$c = 0$和$a > 0$的矩阵构成的子群，它们按$z \mapsto a^2 z + ab$作用；由@sec:lgp-actions，它在$\mathbf{H}^2$上的作用传递，且稳定子平凡。

G12 接着讨论李群的结构：紧李群依其李代数的分类、它们的表示，以及使它们成为黎曼流形的不变度量。G2 的三个模型平面在那里作为最简单的对称空间再次出现。

::: check chk:lgp-link-g2
1. 验证@eq:lgp-so21-brackets中的$[R, K_1] = K_2$和$[K_1, K_2] = -R$。
2. 验证$H \mapsto 2K_1$、$E \mapsto K_2 - R$、$F \mapsto K_2 + R$将$[E, F] = H$映射到$\mathfrak{so}(2, 1)$中的一个正确的括号关系。
3. $O(3)$中哪些矩阵给出固定$e_3$的$S^2$的等距变换？其中哪些会反转$S^2$的定向？
:::
