---
title: 特征值问题 y'' + λy = 0
---

一根长度为$L$、两端固定的弦会以各种模式振动：形状为$y(t)$，形态保持不变，只是大小随时间变化。每个模式都满足$y'' + \lambda y = 0$，并满足$y(0) = y(L) = 0$，其中$\lambda$与频率有关。只有当$\lambda$取特定值时，才存在非零解。

## 特征值与特征函数

::: definition def:bvp-eigenvalue (特征值问题)
设$L y = y'' + p y' + q y$，在$[a, b]$上满足齐次条件$B_1 y = B_2 y = 0$。**特征值问题**要求找出这样的数$\lambda$，使得
$$ L y + \lambda y = 0 , \qquad B_1 y = B_2 y = 0 $$ {#eq:bvp-eigen-problem}
存在解 $y \ne 0$。这样的 $\lambda$是该问题的特征值，这样的 $y$是 $\lambda$的特征函数。
:::

::: lean def:bvp-eigenvalue
:::

当$L y = y''$时，问题变为$-y'' = \lambda y$。作用在满足条件的函数上的算子$y \mapsto -y''$扮演矩阵的角色，其定义就是A1中的特征值定义，只是用函数代替向量。由@thm:bvp-alternative可知，$\lambda$是特征值，当且仅当带有这些条件的方程$L y + \lambda y = g$属于第二种情形。

::: proposition prop:bvp-dirichlet-eigen ($-y'' = \lambda y$的特征值)
在$[0, L]$中，$-y'' = \lambda y$的实特征值和特征函数如下。

1. Dirichlet 条件$y(0) = y(L) = 0$：对$n \ge 1$有$\lambda_n = \big( \frac{n\pi}{L} \big)^2$，特征函数为$\sin \frac{n\pi t}{L}$。
2. Neumann 条件$y'(0) = y'(L) = 0$：对$n \ge 0$有$\lambda_n = \big( \frac{n\pi}{L} \big)^2$，特征函数为$\cos \frac{n\pi t}{L}$。
3. 周期条件$y(0) = y(L)$、$y'(0) = y'(L)$：对$n \ge 0$有$\lambda_n = \big( \frac{2n\pi}{L} \big)^2$。当$n = 0$时，特征函数是常数；当$n \ge 1$时，特征函数是所有满足$(c_1, c_2) \ne (0, 0)$的函数$c_1 \cos \frac{2n\pi t}{L} + c_2 \sin \frac{2n\pi t}{L}$。

在每种情形下，特征函数都只差一个常数倍。只有周期情形中当$n \ge 1$时例外，此时去掉零函数后，它们构成$2$维空间。
:::

::: proof
首先，$\lambda \ge 0$。设$y \ne 0$满足$-y'' = \lambda y$以及三种条件之一。两边乘以$y$并分部积分：
$$ \lambda \int_0^L y^2 \, dt = -\int_0^L y'' y \, dt = \int_0^L y'^2 \, dt - \big[ y' y \big]_0^L . $$
边界项在每种情况下都是$0$：在第一种情形中，$y$在端点处为零；在第二种情形中，$y'$为零；在第三种情形中，$0$和$L$处的值相等。因此$\lambda = \int y'^2 / \int y^2 \ge 0$。若$\lambda = 0$，则$y' = 0$，且$y$为常数，该常数满足Neumann条件和周期性条件，但除非它为$0$，否则不满足Dirichlet条件。

现在设$\lambda = \mu^2$，其中$\mu > 0$，于是$y = c_1 \cos \mu t + c_2 \sin \mu t$，且$y' = \mu (-c_1 \sin \mu t + c_2 \cos \mu t)$。对 Dirichlet 条件，$y(0) = 0$给出$c_1 = 0$，而由$y(L) = c_2 \sin \mu L = 0$和$c_2 \ne 0$需要$\mu L = n\pi$。对 Neumann 条件，$y'(0) = 0$给出$c_2 = 0$，而$y'(L) = -c_1 \mu \sin \mu L = 0$需要$\mu L = n \pi$。对周期条件，两个方程是
$$ c_1 (\cos \mu L - 1) + c_2 \sin \mu L = 0 , \qquad -c_1 \sin \mu L + c_2 (\cos \mu L - 1) = 0 . $$
这个方程组的行列式是$(\cos \mu L - 1)^2 + \sin^2 \mu L = 2 - 2 \cos \mu L$。它恰好当$\mu L = 2n\pi$时为$0$，此时四个系数全为$0$，所以任意一对$(c_1, c_2)$都是解。
:::

::: lean prop:bvp-dirichlet-eigen
:::

相同的分部积分，将复共轭$\bar y$代入$y$的位置，说明不存在其他复特征值。对于狄利克雷问题，特征函数$\sin \frac{n\pi t}{L}$在区间内恰好有$n - 1$个零点，正如@fig:bvp-eigenfunctions对$L = 1$所示。

::: figure fig:bvp-eigenfunctions {fig=n4-bvp-eigenfunctions width=1.0}
$-y'' = \lambda y$在$[0, 1]$上满足$y(0) = y(1) = 0$的特征函数$\sin n\pi t$，其中$n = 1$（实线）、$2$（虚线）、$3$（点线）、$4$（点划线）。特征值分别为$\pi^2$、$4\pi^2$、$9\pi^2$和$16\pi^2$。第$n$个函数在区间内有$n - 1$个零点。
:::

## 正交性

不同特征值对应的特征函数彼此正交。设$-y'' = \lambda y$，$-z'' = \mu z$，并满足 Dirichlet 条件。由@eq:bvp-green-identity取$L y = y''$，得
$$ (\lambda - \mu) \int_0^L y z \, dt = \int_0^L \big( -y'' z + y z'' \big) \, dt = 0 , $$
所以当$\lambda \ne \mu$时，$\int_0^L y z \, dt = 0$。Neumann 条件和周期条件也同样成立，因为此时@eq:bvp-lagrange的边界项也为零。取$L = 1$可得
$$ \int_0^1 \sin (n\pi t) \sin (m\pi t) \, dt = \begin{cases} 0 , & n \ne m , \\ \frac12 , & n = m , \end{cases} $$ {#eq:bvp-sine-orthogonal}
其中$n = m$的情形由$\sin^2 x = \frac12 (1 - \cos 2x)$得到。函数$\sqrt{2} \sin n\pi t$在 A2 的内积$\langle f, g \rangle = \int_0^1 f g \, dt$下构成标准正交集。

## 傅里叶级数初探

若$[0, 1]$上的函数$f$可写成一致收敛的和$f(t) = \sum_{n \ge 1} b_n \sin n\pi t$，那么两边乘以$\sin m\pi t$，再逐项积分并利用@eq:bvp-sine-orthogonal，就得到
$$ b_n = 2 \int_0^1 f(t) \sin n\pi t \, dt . $$ {#eq:bvp-sine-coefficient}
这是$f$的傅里叶正弦级数，是$f$在狄利克雷问题特征函数上的展开。诺伊曼问题给出余弦级数，周期问题在$[0, 2\pi]$上给出完整的级数$\frac{a_0}{2} + \sum_n (a_n \cos nt + b_n \sin nt)$。

::: example ex:bvp-sine-series (抛物线的正弦级数)
设$f(t) = t (1 - t)$。在@eq:bvp-sine-coefficient中作两次分部积分，得
$$ b_n = \frac{4 \big( 1 - (-1)^n \big)}{n^3 \pi^3} , $$
当$n$为奇数时，它是$\frac{8}{n^3 \pi^3}$；当$n$为偶数时，它是$0$。所以该级数为
$$ \frac{8}{\pi^3} \Big( \sin \pi t + \frac{\sin 3\pi t}{27} + \frac{\sin 5\pi t}{125} + \cdots \Big) . $$
各项的大小不超过$\frac{8}{\pi^3 n^3}$，所以级数在$[0, 1]$上一致收敛。仅第一项$\frac{8}{\pi^3} \sin \pi t$与$f$之差就小于$0.011$。
:::

级数收敛到$f$，而不是另一个函数，这是完备性结论：没有非零连续函数与所有$\sin n\pi t$都正交。第八章对每个正则 Sturm-Liouville 问题的特征函数证明了这一点。@exr:bvp-fourier-tent在$t = \frac12$中用到它。

特征函数用于解边值问题。若$g = \sum_n g_n \sin n\pi t$，则$-y'' = g$在$y(0) = y(1) = 0$下有解$y = \sum_n \frac{g_n}{n^2 \pi^2} \sin n\pi t$，因为$-y''$把第$n$项乘上$n^2 \pi^2$。用@sec:bvp-green中的语言，核为@eq:bvp-green-tent的算子$\mathcal{G}$满足
$$ \int_0^1 G_0(t, s) \sin (n\pi s) \, ds = \frac{1}{n^2 \pi^2} \sin n\pi t . $$ {#eq:bvp-green-eigen}
所以$\sin n\pi t$是紧对称算子$\mathcal{G}$的特征函数，对应的特征值为$1 / \lambda_n$，这些特征值趋于$0$，因为紧算子的特征值必须趋于零。

::: check chk:bvp-eigen
1. 求$-y'' = \lambda y$在$[0, 2]$上的特征值与特征函数，满足$y(0) = y(2) = 0$。
2. 求$-y'' = \lambda y$在$[0, 1]$上的特征值与特征函数，满足$y(0) = 0$和$y'(1) = 0$。
3. 计算函数$f = 1$在区间$[0, 1]$上的正弦级数的系数$b_1$。
:::
