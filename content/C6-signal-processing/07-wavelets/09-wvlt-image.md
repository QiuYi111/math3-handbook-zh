---
title: 两个方向
---

图像是关于两个变量的函数。我们先沿$x$方向做变换，再沿$y$方向做变换。每做一步，就得到四个部分：两个方向上的平均值，两个方向中一个方向上的细节，以及两个方向上的细节。用函数来表示：

::: proposition prop:wvlt-two-dimensions (平面上的小波) {lean="none: the wavelets in the plane need a multiresolution analysis on L^2 of the line and tensor products of Hilbert bases of L^2, which Mathlib does not have"}
设$\varphi$和$\psi$为多分辨率分析的尺度函数和小波函数。
$$ \varphi_{j, k}(x) \, \psi_{j, l}(y) , \qquad \psi_{j, k}(x) \, \varphi_{j, l}(y) , \qquad \psi_{j, k}(x) \, \psi_{j, l}(y) , \qquad j, k, l \in \mathbb{Z} , $$ {#eq:wvlt-plane}
是$L^2(\mathbb{R}^2)$的一个正交归一基。
:::

乘积$\varphi_{j, k}(x) \varphi_{j, l}(y)$张成一个随$j$增大的空间。从$j$到$j + 1$的一步增加了三种细节，因为$(V_j \oplus W_j) \otimes (V_j \oplus W_j)$除了$V_j \otimes V_j$之外还有三个部分。@exr:wvlt-two-dimensions要求给出证明。

三类细节对应的方向不同。乘积$\varphi(x) \psi(y)$是沿$x$的平均值乘以沿$y$的差值，因此对应水平边缘。乘积$\psi(x) \varphi(y)$对应垂直边缘，$\psi(x) \psi(y)$对应角点和斜向边缘。

::: example ex:wvlt-small-image (一张小图片)
使用哈尔滤波器，以及一个四行四列的图像
$$ \begin{pmatrix} 2 & 2 & 2 & 6 \\ 2 & 2 & 2 & 6 \\ 2 & 2 & 2 & 6 \\ 8 & 8 & 8 & 8 \end{pmatrix} . $$
一个由四个像素组成的块$\begin{pmatrix} a & b \\ c & d \end{pmatrix}$给出沿$y$方向的平均值$\frac12 (a + b + c + d)$和细节$\frac12 (a + b - c - d)$、沿$x$方向的细节$\frac12 (a - b + c - d)$，以及同时沿两个方向的细节$\frac12 (a - b - c + d)$。四个块的结果是
$$ \begin{pmatrix} 4 & 8 \\ 10 & 12 \end{pmatrix} , \qquad \begin{pmatrix} 0 & 0 \\ -6 & -4 \end{pmatrix} , \qquad \begin{pmatrix} 0 & -4 \\ 0 & -2 \end{pmatrix} , \qquad \begin{pmatrix} 0 & 0 \\ 0 & -2 \end{pmatrix} . $$
第二个表格显示最后一行上方的边，第三个表格显示最后一列左边的边。图像的能量为$400$，四个表格分别包含它的$324$、$52$、$20$和$4$。
:::

对一幅图像进行一步变换，涉及 $N$ 个像素，其行和列的运算量均少于 $2LN$ 次操作。下一步涉及 $\frac N4$ 个像素。因此，整个变换的总运算量少于 $4LN (1 + \frac14 + \dots) = \frac{16}{3} LN$ 次操作。

在@fig:wvlt-image中，大多数细节接近$0$。如果我们保留最大的系数并将其余系数设为$0$，边缘会保持锐利，平滑部分也会保持平滑。第八章将此方法与余弦变换相比，用于图像压缩；第九章则探讨这样的短和能有多好。也有一个极限：长度为$1$的曲线边缘大约会涉及$2^j$个尺度为$j$的方格，因此平面中的边缘所需系数远多于直线上的跳跃。

::: figure fig:wvlt-image {fig=c6-wvlt-image width=0.95}
一张具有$128 \times 128$个像素的测试图像（左），及其在两个尺度上的变换（右），使用四点滤波器。左上角的小方块包含平均值。其他区域中，深色表示细节较多。只有在边缘处细节才较大。
:::

::: check chk:wvlt-image
1. 一幅图像沿$x$方向是常数。三种细节中，哪些等于$0$？
2. 在一幅有$N$个像素的图像的变换中，经过三步后，有多少个数值是平均值？
:::
