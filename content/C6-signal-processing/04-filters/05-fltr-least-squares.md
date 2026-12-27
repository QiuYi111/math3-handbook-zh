---
title: 最小二乘设计
---

我们固定滤波器的抽头数，并寻求均方误差最小的滤波器。

设 $M = 2K$。由 @eq:fltr-type-one可知，类型 I 滤波器的幅度为 $A(\omega) = \sum_{k=0}^{K} a_k \cos k\omega$，其中自由实数为 $a_0, \dots, a_K$。设 $D(\omega)$为所期望的幅度，设 $W(\omega) \ge 0$为一个权重，表示在 $\omega$处的误差的重要性。

::: proposition prop:fltr-least-squares (加权最小二乘法) {lean="none: the normal equations need integrals of products of cosines with a weight and the positive definiteness of the Gram matrix, which have no short proof from Mathlib"}
设$D$和$W \ge 0$是定义在$[0, \pi]$上的有界可测函数，且$W > 0$在正测度集上成立。定义
$$ Q_{jk} = \int_0^\pi W(\omega) \cos j\omega \cos k\omega \, d\omega , \qquad b_j = \int_0^\pi W(\omega)\, D(\omega) \cos j\omega \, d\omega \qquad (0 \le j, k \le K). $$ {#eq:fltr-normal}
矩阵$Q$是对称正定的。误差$J(a) = \int_0^\pi W (A - D)^2\, d\omega$有唯一的最小化点，即方程$Qa = b$的解，其最小值为$\int_0^\pi W D^2\, d\omega - b^{\mathsf T} a$。
:::

你将在@exr:fltr-least-squares中证明这一点。其思想是$a^{\mathsf T} Q a = \int W A^2 > 0$对于$a \ne 0$。方程$Qa = b$是具有无穷多行的最小二乘问题的正规方程，每一行对应一个频率。

## 处处取相同权重

设$W = 1$，设$D$是截止频率为$\omega_c$的方波。余弦函数在$[0, \pi]$上正交，因此$Q$是对角矩阵，对角元素为$\pi, \frac{\pi}{2}, \frac{\pi}{2}, \dots$。解为$a_0 = \frac{\omega_c}{\pi}$和$a_k = \frac{2 \sin \omega_c k}{\pi k}$。这就是@eq:fltr-cut，即截断的理想滤波器。所以，有上冲的滤波器在均方误差意义下是最优的。上冲高但窄。

## 过渡带无权重

在两个频带上取$W = 1$，在过渡带上取$W = 0$。此时@eq:fltr-normal中的积分只覆盖$[0, \omega_p]$和$[\omega_s, \pi]$，而$Q$不再是对角矩阵。

::: example ex:fltr-least-squares (过渡带间隙的代价)
我们取@ex:fltr-kaiser和75个抽头。截止频率为$\omega_c = \frac{\pi}{2}$的理想滤波器在这些频带上的衰减为$26.2$dB。在间隙上不加权求解$Qa = b$，得到$55.3$dB。

对于60分贝的衰减，最小二乘设计需要83个抽头，比窗函数方法多8个。其误差在间隙附近最大。
:::

对于许多抽头，矩阵$Q$的条件数很差。某些幅度在间隙中较大，在两个频带内却很小。矩阵$Q$的条件数在33个抽头时为$43$，在83个抽头时为$4.5 \cdot 10^4$。最好不形成$Q$。在频带内选择许多频率$\omega_i$，并把行$\sqrt{W(\omega_i)}\, (1, \cos \omega_i, \dots, \cos K\omega_i)$乘以@alg:qrl-lsq，求解这个最小二乘问题。该矩阵的条件数约为$Q$条件数的平方根。

::: pitfall pit:fltr-gap (间隙内很小，不等于间隙很窄)
过渡带上不加权，就无法说明该处的增益。对于只有一个间隙的低通滤波器，增益平滑下降。有两个宽度不同的间隙时，在较宽的间隙中幅度可能远高于$1$。使用滤波器前，请先画出整个响应曲线。
:::

规格@eq:fltr-specification限制的是最大误差，而不是均方误差。下一节将使最大误差变小。

::: check chk:fltr-least-squares
1. 计算$W = 1$时的最佳常数幅度$A = a_0$，以及截止频率为$\omega_c$的方波。
2. 在频带上取$K = 1$、$\omega_p = \frac{\pi}{3}$、$\omega_s = \frac{2\pi}{3}$和$W = 1$，在间隙中取$0$。求$a_0$和$a_1$。由对称性，$Q_{01} = 0$。
3. 阻带中的误差应按通带误差的100倍计。你应使用什么权重？
:::
