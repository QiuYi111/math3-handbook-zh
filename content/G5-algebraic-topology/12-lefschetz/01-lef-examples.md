---
title: 计算不动点
---

一个点$x$是映射$f \colon X \to X$的不动点，当且仅当$f(x) = x$。布劳威尔定理（@cor:exc-brouwer）指出，每个定义在圆盘$D^n$上的映射都有一个不动点。本节计算一些定义在圆、球面和环面上的映射的不动点个数，并将这些个数与同调上的迹进行比较。

## 圆周的幂映射

设$f_d \colon S^1 \to S^1$为$f_d(z) = z^d$，其中$d$为整数。不动点是$z^d = z$的根，即$z = 0$或$z^{d-1} = 1$，同时有$z \neq 0$。在圆周上只出现第二种情况。对于$d \neq 1$，方程$z^{d-1} = 1$有$|d - 1|$个单位根，其阶整除$|d - 1|$。所以
$$ \# \{ z \in S^1 : z^d = z \} = |d - 1| \qquad (d \neq 1) . $$
对于$d = 1$，每个点都是不动点。

@fig:lef-opening展示了角度情形$d = 3$。映射$t \mapsto 3 t$模$1$的图像有三条分支，斜率均为$3$，对角线穿过第一条和第二条分支。在每次穿过时，图像从对角线下方移到上方。现在看同调。映射$f_d$在$H_0(S^1) \cong \mathbb{Z}$上作用为$1$，在$H_1(S^1) \cong \mathbb{Z}$上作用为$d$（@def:cell-degree）。这两个数的交错和为$1 - d$，其绝对值为不动点数。对于$d = 0$，映射为常值映射，只有一个不动点$1$，且$1 - 0 = 1$。对于$d = -1$，映射为$z \mapsto \bar{z}$，不动点为$\pm 1$，且$1 - (-1) = 2$。

## 球面的旋转与反射

设$\rho \colon S^2 \to S^2$为绕第三轴旋转角度$\theta$的旋转，其中$0 < \theta < 2 \pi$。点$x$在轴上时是不动点，所以$\rho$有两个不动点$(0, 0, \pm 1)$，即极点（@fig:lef-rotation）。该旋转通过角度为$s \theta$的旋转与恒等映射同伦，其中$0 \le s \le 1$。因此它在$H_0$和$H_2$上作用为$1$，交错和为$1 + 1 = 2$。

::: figure fig:lef-rotation {fig=g5-lef-rotation width=0.8}
(a) 球面绕竖直轴的旋转$\rho$。各纬圆映到自身，只有极点$N$和$S$保持不动。(b) 对径映射$a$将每个点送到其对径点，没有不动点。
:::

对径映射$a(x) = -x$没有不动点。它在$H_2(S^2)$上作用为$\deg a = -1$（@prop:cell-antipodal），所以交错和为$1 - 1 = 0$。反射$r(x_1, x_2, x_3) = (x_1, x_2, -x_3)$固定了赤道，即整个圆周，其度数也是$-1$。因此交错和为$0$并不意味着没有不动点。交错和不为$0$时，必有一个不动点。

## 环面的平移

设$T^2 = \mathbb{R}^2 / \mathbb{Z}^2$，并设$\tau(x) = x + c$，其中向量$c \notin \mathbb{Z}^2$。则$\tau(x) = x$将意味着$c \in \mathbb{Z}^2$，所以$\tau$没有不动点。它通过平移$s c$与恒等映射同伦，因此在$H_0 \cong \mathbb{Z}$、$H_1 \cong \mathbb{Z}^2$和$H_2 \cong \mathbb{Z}$上作用为恒等。迹的交错和为$1 - 2 + 1 = 0$，即环面的欧拉示性数。

## 迹

这些例子用到了方阵的迹$\operatorname{tr} A$，即其对角线元素之和（@def:trace）。相似矩阵有相同的迹（@prop:similar-trace），所以有限维向量空间上线性映射$\varphi \colon V \to V$的迹是良定义的。我们再用三条规则。

1. 对$m \times n$矩阵$A$和$n \times m$矩阵$B$，$\operatorname{tr}(A B) = \operatorname{tr}(B A)$（@exr:trace-ab）。
2. 若$W \subseteq V$是子空间，满足$\varphi(W) \subseteq W$，且$\bar{\varphi}$是其在$V / W$上诱导的映射，则$\operatorname{tr} \varphi = \operatorname{tr} \varphi|_W + \operatorname{tr} \bar{\varphi}$。
3. 整数矩阵的迹是一个整数。

规则2由$W$的一个基扩展到$V$的一个基得到。在此矩阵中，$\varphi$的矩阵是块上三角矩阵，对角线上是$\varphi|_W$和$\bar{\varphi}$的块。

::: check chk:lef-examples
1. 求$z \mapsto z^{-2}$在$S^1$上的不动点，并将其数量与$1 - d$比较。
2. 找出一个与恒等映射同伦、且恰好有一个不动点的映射$S^2 \to S^2$。
3. 设$\varphi$是$\mathbb{Q}^3$上的线性映射，满足$e_1 \mapsto e_1 + e_2$、$e_2 \mapsto 2 e_2$、$e_3 \mapsto e_1 + e_3$。用规则2计算$\operatorname{tr} \varphi$，其中$W$由$e_1$和$e_2$张成。
:::
