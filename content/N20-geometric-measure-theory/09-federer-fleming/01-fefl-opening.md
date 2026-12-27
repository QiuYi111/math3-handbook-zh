---
title: 薄片
---

一个线框可以围成许多曲面。哪一个的面积最小？直接法考虑面积趋近于下确界的曲面$T_j$，并寻找其极限。第八章给出了这个极限：只要质量有界，就存在一个弱收敛的子列。但这个极限仍然是一个曲面吗？

::: example ex:fefl-segments (逐渐消散的线段)
对$k \ge 1$，在单位正方形中取$k$条平行线段，每条的重数取$\frac1k$：
$$ T_k = \frac1k \sum_{j=1}^k [\![(0, \tfrac jk), (1, \tfrac jk)]\!] , \qquad T_k(\omega) = \int_0^1 \Big( \frac1k \sum_{j=1}^k \omega_1(x, \tfrac jk) \Big) dx $$ {#eq:fefl-segments}
对$\omega = \omega_1 \, dx + \omega_2 \, dy$，积分中的和是黎曼和。所以$T_k(\omega) \to \int_{[0, 1]^2} \omega_1 \, dx \, dy$，极限是@ex:curr-spread的流$T$。所有质量都有界：对每个$k$，有$\mathbf{M}(T_k) = 1$和$\mathbf{M}(\partial T_k) = 2$，以及$\mathbf{M}(T) = 1$和$\mathbf{M}(\partial T) = 2$。没有损失任何东西，但极限仍不是一条曲线。它的质量分布在整个正方形上，没有任何$1$-可求长集能承载它。

*切片。* 用函数$f(x, y) = x$沿$x \in (0, 1)$处的竖直线切$T_k$。切片是$\frac1k \sum_j [\![(x, \frac jk)]\!]$，即$k$个点之和，每个点的重数为$\frac1k$。在极限中，这些点填满这条线，$T$的切片是$\{x\} \times [0, 1]$上的勒贝格测度。
:::

现在要求重数为整数。如果每个线段的重数为$1$，质量就是$k$，且没有上界。这就是整数有用的原因。重数为整数且总质量不超过$C$的点之和，至多有$C$个点。这样的和不会消散：它们收敛时，极限仍是至多$C$个点的和（@lem:fefl-point-sums）。整数电流的切片就是这种和。因此，质量的上界控制几乎每个切片，而切片又控制整个电流。

这是本章的计划：

- @sec:fefl-deformation把电流推到网格的各面上。在维度$m$中，一个球内网格只有有限多个面，所以整数重数只留下有限多种选择。@sec:fefl-isoperimetric填充循环，并证明弱收敛就是平坦收敛。
- @sec:fefl-slices-bv和@sec:fefl-rectifiable-slices用所有坐标投影来切一个正规电流。如果切片都是重数为整数的点组成的有限和，那么这个电流就是可求长的。
- @sec:fefl-compactness把各部分合起来：有界整数电流序列有子列，其极限是整数电流。
- @sec:fefl-plateau求出质量最小的曲面，@sec:fefl-calibrations证明对给定的曲面没有别的曲面质量更小，@sec:fefl-computing在网格上进行计算。

本章中，除非另有说明，每个电流都是$\mathbb{R}^n$上具有紧支集的电流。*正规* 指@def:curr-normal意义下的正规。*可求长* 电流和 *整数* 电流的重数都是整数，如@def:curr-rectifiable和@def:curr-integral中所定义。字母$c$表示只依赖于$n$和$m$的常数，它可能在行与行之间变化。

::: check chk:fefl-opening
1. 设$T_k'$是由@ex:fefl-segments的$k$条线段组成的电流，重数为$\frac1{\sqrt k}$。$\mathbf{M}(T_k')$是多少？$\frac{1}{\sqrt k} T_k'$的极限是什么？
2. 用$f(x, y) = y$切$T_k$。当高度$r$不是$\frac1k$的倍数时，会得到什么？
3. 重数为整数的点之和，其质量为$5$。它最多可以有多少个不同的点？
:::
