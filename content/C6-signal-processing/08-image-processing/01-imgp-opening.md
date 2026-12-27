---
title: 图片就是一张表
---

灰阶照片是一张数字表格，每个小方格对应一个数字。

::: definition def:imgp-image (数字图像)
有$M$行和$N$列的**数字图像**是一个实函数$f$，定义在满足$0 \le i < M$和$0 \le j < N$的数对$(i, j)$上。数$f[i,j]$是第$i$行（从上往下数）、第$j$列（从左往右数）的灰度值。每个数对$(i, j)$是一个**像素**。
:::

::: lean def:imgp-image
:::

这里$0$通常是黑色，而$1$或$255$是白色。图像的*直方图*统计每个灰度值对应的像素数量。它忽略了像素的位置。

## 掩码

平面上的滤波器把每个值替换成它邻居值的加权和。权重是*掩码*$h[k,l]$，其中$|k| \le a$，$|l| \le b$。输出是
$$ g[i,j] = \sum_{k=-a}^{a} \sum_{l=-b}^{b} h[k,l] \, f[i-k, \, j-l] . $$ {#eq:imgp-filter}
这是@def:ltis-convolution在两个索引上的卷积。在边界附近，求和会要求图像外的像素。此时我们取最近像素的值。因此，具有求和$1$的掩码会保留每一个常数图像。

$3 \times 3$个像素的平均值的掩码有九个条目，每个都是$\frac19$。行向量取$(\frac12, 0, -\frac12)$的掩码给出$\frac12 (f[i, j+1] - f[i, j-1])$。当图像沿行方向恒定时，它为$0$；当灰度值沿行方向变化时，它很大。@fig:imgp-masks展示了三种掩码的实际效果。

::: figure fig:imgp-masks {fig=c6-imgp-masks width=0.95}
从左到右：由$64 \times 64$个像素组成的图片，$5 \times 5$个像素的平均，宽度为$2$的高斯滤波器（@sec:imgp-gaussian），以及沿行方向的差分。在最后一张图中，$0$显示为灰色。
:::

## 用两次代替一次

::: definition def:imgp-separable (可分离的滤波器)
如果一个掩码$h$能写成$h[k,l] = u[k] \, v[l]$，其中$u$和$v$是两个向量，就称它是可分离的。用这个掩码的滤波器是**可分离滤波器**。
:::

::: lean def:imgp-separable
:::

写成矩阵形式，$h = u v^{\mathsf T}$是一个列向量乘一个行向量，如@fig:imgp-separable所示。$3 \times 3$个像素的平均值具有$u = v = \frac13 (1, 1, 1)$。

::: figure fig:imgp-separable {fig=c6-imgp-separable width=0.6}
宽度为$1$的高斯滤波器的掩码是一个列向量乘一个行向量。深色方块表示大的权重。
:::

::: proposition prop:imgp-separable (可分离掩码的秩为 1) {lean="none: this library has only one direction, from separable to rank 1, not the converse"}
一个非$0$掩码是可分离的，当且仅当它的矩阵的秩为$1$。如果$h = u v^{\mathsf T}$，用掩码$h$的滤波器就是先用行滤波器$v^{\mathsf T}$，再用列滤波器$u$。
:::

第一部分是关于矩阵的一个结论。对于第二部分，在@eq:imgp-filter中先对$l$求和：
$$ g[i,j] = \sum_k u[k] \Big( \sum_l v[l] \, f[i-k, \, j-l] \Big) . $$ {#eq:imgp-two-passes}
细节和边界在@exr:imgp-separable中。对于$p$行和$q$列，两次传递每像素要算$p + q$次乘积，而直接求和要算$pq$次。对于$9 \times 9$，这是用$18$代替$81$。

秩为$r$的掩码是$r$个可分离掩码之和，所以$r$对这样的传递就够了。掩码
$$ \begin{pmatrix} 0 & 1 & 0 \\ 1 & -4 & 1 \\ 0 & 1 & 0 \end{pmatrix} $$ {#eq:imgp-laplace-mask}
离散拉普拉斯算子的掩码秩为$2$。它等于沿行的二阶差分$(1, -2, 1)$，加上沿列方向的同样差分。

::: check chk:imgp-opening
1. 一张图片有$M = 480$行和$N = 640$列。它共有多少个像素？左下角的像素是哪一个？
2. 哪一个掩码将图像向右移动一个像素？
3. 每个像素的均值计算中，$15 \times 15$的直接计算成本是多少次乘法运算？作为可分离滤波器时又是多少次？
:::
