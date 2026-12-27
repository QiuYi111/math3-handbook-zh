---
title: 解的空间
---

对于常数矩阵，第二章发现方程$\mathbf{x}' = A\mathbf{x}$的解是函数$e^{tA}\mathbf{c}$，构成一个维数为$n$（@cor:lsys-solution-space）的空间。证明使用了指数函数。对于变矩阵，同样的结论可由存在性与唯一性得出，无需使用指数函数。

## 维度

设$S$为方程@eq:lvar-homogeneous在$J$上的所有解的集合。若$\mathbf{x}$和$\mathbf{y}$属于$S$，且$c$为一个数，则$(\mathbf{x} + c\mathbf{y})' = A(\mathbf{x} + c\mathbf{y})$，因此$S$是函数空间$J \to \mathbb{R}^n$的一个子空间。

::: theorem thm:lvar-dimension (解构成一个维数为 n 的空间)
对于每一个$t_0 \in J$，映射$E_{t_0} \colon S \to \mathbb{R}^n$，$\mathbf{x} \mapsto \mathbf{x}(t_0)$，是线性同构。特别地，$\dim S = n$。
:::

::: proof
映射$E_{t_0}$是线性的，因为和在$t_0$处的值等于各值之和。由@thm:lvar-global可知，对每个$\boldsymbol{\xi} \in \mathbb{R}^n$，在$J$上存在满足$\mathbf{x}(t_0) = \boldsymbol{\xi}$的解，所以$E_{t_0}$是满射。若$E_{t_0}\mathbf{x} = \mathbf{0}$，则$\mathbf{x}$与零函数是在$t_0$处取相同值的两个解，由@thm:lvar-global中的唯一性得$\mathbf{x} = \mathbf{0}$。所以$E_{t_0}$是单射。
:::

同构把线性无关的向量映射为线性无关的向量，反之亦然。因此，对于解$\mathbf{x}_1, \dots, \mathbf{x}_n$，以下三条等价：它们作为$J$上的函数线性无关；它们在某一点$t_0$的取值线性无关；它们在$J$中每一点的取值都线性无关。对于不是同一系统的解的函数，这一点不成立。函数$(1, t)$和$(t, t^2)$作为函数是线性无关的，但在每个$t$处，第二个值是第一个值的$t$倍。

对阶数为$n$的方程同样成立。映射$y \mapsto (y, y', \dots, y^{(n-1)})$是将满足@eq:lvar-order-n且具有$g = 0$的解，与伴随系统解之间的一一对应线性同构。因此，齐次线性方程在$J$上阶数为$n$的解构成一个维数为$n$的空间，如同常系数情形在@thm:lsys-order-n-basis中所述。

## 基本矩阵

$S$ 的一组基是同时写出所有解的正确方法。

::: definition def:lvar-fundamental-matrix (基本解系与基本矩阵)
空间$S$中方程@eq:lvar-homogeneous的解的一组基$\mathbf{x}_1, \dots, \mathbf{x}_n$称为**基本解系**。以$\mathbf{x}_1(t), \dots, \mathbf{x}_n(t)$为列的矩阵函数$X(t)$称为**基本矩阵**。对于$s \in J$，满足$X(s) = I$的基本矩阵称为**主矩阵解**$\Phi(t, s)$。
:::

::: lean def:lvar-fundamental-matrix
:::

矩阵函数$X$是矩阵方程$X' = A(t) X$的解，当且仅当它的每一列都是@eq:lvar-homogeneous的解。由@thm:lvar-dimension，矩阵方程的解$X$是基本矩阵，当且仅当$X(t_0)$对某个$t_0$可逆，而此时$X(t)$对每个$t \in J$都可逆。$k$的第$\Phi(t, s)$列是$t = s$时取值为$\mathbf{e}_k$的解，因此由@thm:lvar-global知$\Phi(t, s)$存在，而满足$\mathbf{x}(s) = \boldsymbol{\xi}$的解是
$$ \mathbf{x}(t) = \Phi(t, s) \boldsymbol{\xi} . $$ {#eq:lvar-principal-solution}
所以$\Phi(t, s)$是将时刻$s$的状态映射到时刻$t$的状态的线性变换。对于常数矩阵，$\Phi(t, s) = e^{(t - s)A}$。

::: proposition prop:lvar-principal (主矩阵解的规则)
设$X$为@eq:lvar-homogeneous的一个基本矩阵，且$r, s, t \in J$。则：

1. $\Phi(t, s) = X(t) X(s)^{-1}$.
2. $\Phi(t, t) = I$，$\Phi(t, s) \Phi(s, r) = \Phi(t, r)$和$\Phi(s, t) = \Phi(t, s)^{-1}$。
3. 基本矩阵是函数 $X(t) = \Phi(t, s) C$，其具有可逆的常数矩阵 $C$。
:::

::: proof
第一部分：$Y(t) = X(t) X(s)^{-1}$满足$Y' = X' X(s)^{-1} = A(t) Y$和$Y(s) = I$。$Y$和$\Phi(\cdot, s)$的每一列都是解，且在$s$处取值相同，故由唯一性得$Y = \Phi(\cdot, s)$。第二部分由第一部分推出：$X(t) X(s)^{-1} X(s) X(r)^{-1} = X(t) X(r)^{-1}$，且$X(t) X(s)^{-1}$的逆为$X(s) X(t)^{-1}$。第三部分：由第一部分得$X(t) = \Phi(t, s) X(s)$，其中$C = X(s)$可逆。反之，$\Phi(t, s) C$满足矩阵方程，且在$t = s$处可逆。
:::

规则$\Phi(t, s)\Phi(s, r) = \Phi(t, r)$指出，从$r$到$s$再从$s$到$t$，等同于从$r$到$t$。对于自治系统，这便是流的群运算，$\varphi_t \circ \varphi_s = \varphi_{t + s}$（@def:exu-flow）。对于依赖时间的系统，映射取决于起始时间和结束时间，而不仅取决于它们的差值。

## 阿伊里方程

对于艾里方程$y'' = ty$，两个艾里函数$\mathrm{Ai}$和$\mathrm{Bi}$是满足下式的解：
$$ \mathrm{Ai}(0) = 0.35503, \quad \mathrm{Ai}'(0) = -0.25882, \quad \mathrm{Bi}(0) = 0.61493, \quad \mathrm{Bi}'(0) = 0.44829 , $$
（保留五位小数。）第六章给出它们的精确值及级数。向量$(\mathrm{Ai}(0), \mathrm{Ai}'(0))$和$(\mathrm{Bi}(0), \mathrm{Bi}'(0))$线性无关，因此$\mathrm{Ai}, \mathrm{Bi}$是基本解系，每个解都是$c_1 \mathrm{Ai} + c_2 \mathrm{Bi}$。图@fig:lvar-basis展示了它们。为求给定初值时的常数，我们解一个$2 \times 2$方程组。对于$y(0) = 1$、$y'(0) = 0$，克拉默法则给出$c_1 = \pi \, \mathrm{Bi}'(0) = 1.40834$和$c_2 = -\pi \, \mathrm{Ai}'(0) = 0.81311$。因子$\pi$来自该方程组的行列式，它由@sec:lvar-wronskian算出。

::: figure fig:lvar-basis {fig=n4-lvar-basis width=0.8}
艾里函数$\mathrm{Ai}$（实线）和$\mathrm{Bi}$（虚线）在$[-8, 2]$上的图像，构成$y'' = ty$的基本解系。对于$t < 0$，方程是$y'' + |t| y = 0$，相当于一个随$t$减小而变硬的弹簧，两个函数的零点越来越密。对于$t > 0$，$\mathrm{Ai}$衰减，$\mathrm{Bi}$增长。点线是满足$y(0) = 1$和$y'(0) = 0$的解，即$1.408 \, \mathrm{Ai} + 0.813 \, \mathrm{Bi}$。
:::

## 变量矩阵不满足交换律

对于$n = 1$，方程$x' = a(t) x$有$\Phi(t, s) = \exp \int_s^t a$。矩阵类比$\exp \int_s^t A$通常不成立。

::: example ex:lvar-noncommuting (指数函数的积分失效了)
设$A(t) = \begin{bmatrix} 1 & t \\ 0 & 0 \end{bmatrix}$，$s = 0$。解的第二个坐标是常数，$x_2 = c_2$，第一个坐标满足$x_1' = x_1 + t c_2$。由$\mathbf{x}(0) = \mathbf{e}_1$得$x_1 = e^t$，由$\mathbf{x}(0) = \mathbf{e}_2$得$x_1 = e^t - t - 1$。所以
$$ \Phi(t, 0) = \begin{bmatrix} e^t & e^t - t - 1 \\ 0 & 1 \end{bmatrix} . $$
积分$B = \int_0^t A = \begin{bmatrix} t & t^2/2 \\ 0 & 0 \end{bmatrix}$满足$B^2 = tB$，因此$e^B = I + \frac{e^t - 1}{t} B$，其右上角的元素是$\frac{t}{2}(e^t - 1)$。在$t = 1$处，两个元素分别为$e - 2 = 0.718$和$\frac12(e - 1) = 0.859$。该公式失效是因为$A(t)A(s) \ne A(s)A(t)$对$t \ne s$成立。如果所有值$A(t)$彼此可交换，则$\Phi(t, s) = \exp \int_s^t A$（@exr:lvar-scalar-multiple）。
:::

::: check chk:lvar-solution-space
1. 证明$\mathbf{x}_1 = (e^t, 0)$和$\mathbf{x}_2 = (t e^t, e^t)$构成$\mathbf{x}' = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} \mathbf{x}$的一个基本解系，并求$\Phi(t, 0)$。
2. $(\cos t, \sin t)$ 和 $(-\sin t, \cos t)$ 能否是同一个系统 $\mathbf{x}' = A(t)\mathbf{x}$ 的解？$(1, t)$ 和 $(t, t^2)$ 呢？
3. 用$\Phi(\cdot, 0)$表示$\Phi(t, s)$。
:::
