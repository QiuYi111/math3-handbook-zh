---
title: 练习
---

::: exercise exr:imgp-mean {level=1}
用$3 \times 3$个像素的均值处理图像
$$ \begin{pmatrix} 0 & 0 & 9 & 9 \\ 0 & 0 & 9 & 9 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix} $$
超出边界的像素取最近的边缘像素。先沿行，再沿列，做两遍。
:::

::: exercise exr:imgp-median-rows {level=1}
一幅图像有$(1, 1, 5, 5)$、$(1, 9, 5, 5)$和$(1, 1, 5, 5)$三行。对中间行的两个内侧像素，求$3 \times 3$窗口的中位数，并求同一窗口的均值。
:::

::: exercise exr:imgp-binomial {level=1}
行$(1, 2, 1)$、$(2, 4, 2)$、$(1, 2, 1)$的掩码可分离吗？要除以哪个数，才能让常数图像保持不变？
:::

::: exercise exr:imgp-separable {level=2}
证明@prop:imgp-separable。说明第二部分的结论在边界处也成立：两遍中，边界外的像素都取最近的像素。
:::

::: exercise exr:imgp-ramp {level=2}
设$f[i, j] = \alpha j + \beta i + \gamma$。计算掩码@eq:imgp-sobel在内部像素处的两个输出。第一个掩码在第一列给出什么结果？
:::

::: exercise exr:imgp-equalization {level=2}
证明@prop:imgp-equalization的第2部分。给出一个图像和一个$t$，使该比例小于$t$。
:::

::: exercise exr:imgp-median {level=2}
证明@prop:imgp-median。举例说明：窗口含偶数个像素且取较低的中位数时，若把非递减函数换成递减函数，第1部分就不成立。
:::

::: exercise exr:imgp-square {level=2}
设$f$在正方形$1$、$|x_1| \le \frac12$上取值为$|x_2| \le \frac12$，在正方形外取值为$0$。计算$0^\circ$和$45^\circ$角度处的投影。验证两者的积分相同。
:::

::: exercise exr:imgp-two-pixels {level=2}
设$X = (X_1, X_2)$的协方差矩阵的两行为$(1, \rho)$和$(\rho, 1)$，其中$0 < \rho < 1$。求 Karhunen-Loève 变换及其编码增益。与$N = 2$的余弦变换比较，并计算$\rho = 0.95$的增益（单位 dB）。
:::

::: exercise exr:imgp-ramp-kernel {level=2}
计算$K(s) = \int_{-1/(2d)}^{1/(2d)} |\sigma| \, e^{2\pi i s \sigma} \, d\sigma$在点$s = ld$处的值，并推导@eq:imgp-ramp-kernel。
:::

::: exercise exr:imgp-dct {level=3}
证明 @prop:imgp-dct。
:::

::: exercise exr:imgp-gradient-norm {level=3}
设$D$是按@def:imgp-total-variation定义的映射。

1. 证明：对每幅图像$u$，都有$\lVert Du \rVert^2 \le 8 \lVert u \rVert^2$。
2. 利用@prop:imgp-dct求$N \times N$像素图像（$N \ge 2$）的最小的常数。
:::

::: exercise exr:imgp-box {level=3}
设$f$为一行：先是$n_1$个零，接着是$w$个值为$h > 0$的元素，最后是$n_2$个零。求@eq:imgp-rof在$\lambda > 0$较小时的解，并说明$\lambda$必须小到什么程度。分别对$n_1 = n_2 = 4$、$w = 2$、$h = 3$、$\lambda = 1$计算。
:::

::: exercise exr:imgp-wiener {level=3}
证明@prop:imgp-wiener-deconvolution分以下几步进行。

1. 证明：两个频率不同时，$\mathbb{E} \, \overline{\hat f[k]} \, \hat f[k']$ 等于 $0$；两个频率相等时，它等于$MN \, S_f[k]$。
2. 设$V$表示与$v$的卷积。证明：对所有像素$x, y$，有$\mathbb{E} \, (Vg - f)[x] \, g[y] = 0$。
3. 推导$\mathbb{E} \lVert Bg - f \rVert^2 = \mathbb{E} \lVert (B - V) g \rVert^2 + \mathbb{E} \lVert Vg - f \rVert^2$，并完成证明。
:::

::: exercise exr:imgp-zero-crossings {level=4 source=marrhildreth1980}
马耳与希尔德雷斯在$\Delta (G_s * f)$的零点处寻找边缘。写一份报告。

1. 计算 $\Delta G_s$，并证明其积分等于 $0$。
2. 为什么一个滤波器$\Delta G_s$就够了，而梯度需要两个？它可分离吗？
3. 比较沿直线和半径为$R$的圆盘的阶跃处，零点与最大斜率点之间的差异。圆盘情形下它们相距多远？
4. $\Delta u$的零点不一定是边缘。在一维情况下举一个例子。
:::

::: exercise exr:imgp-scale-axioms {level=4 source=witkin1983}
哪些性质迫使一维情形下的高斯分布唯一确定？设$k$是$\mathbb{R}$上的概率密度，均值为$0$，方差为$1$，且$k_t(x) = \frac{1}{\sqrt t} k(\frac{x}{\sqrt t})$（$t > 0$）。假设对所有$s, t > 0$有$k_s * k_t = k_{s+t}$。

1. 证明$k$是标准正态分布的密度函数。
2. 哪一个假设说明所有宽度都被同等对待，哪一个假设说明两次平滑等于一次平滑？
3. 阅读威特金论文，了解他如何追踪二阶导数的零点在所有宽度下的变化。
:::

::: exercise exr:imgp-compute {level=2 compute=true}
计算椭圆`Phantom`在角度$8$、$16$、$32$、$64$和$180$处的投影（程序在`examples/C6/imaging`中）。用@alg:imgp-back-projection在$64 \times 64$个像素上重建图像，并输出均方误差的平方根。从多少个角度开始，误差几乎不再下降？
:::

::: exercise exr:imgp-lean {level=2 lean=true}
在 Lean 中证明：对实数$x$和$y$，有$e^{-x^2} e^{-y^2} = e^{-(x^2 + y^2)}$。这属于@thm:imgp-gaussian还是它的逆命题？
:::

::: lean exr:imgp-lean
:::

## 讨论一下

- 向朋友解释：为什么先找圆盘的那个程序会让图像变得不那么清晰。
- 与小组讨论：一张文本页面的照片存在噪声。你会尝试本章中的哪些滤波器？每个滤波器会对细笔画产生什么影响？
- 向别人讲解扫描仪如何看见身体内部。用杯子和铅笔从三个方向投下的影子来演示。
- 项目：拍一张灰度照片，对所有块在多个尺度上运行@alg:imgp-jpeg的步骤。画出非$0$系数个数与误差的关系图。
