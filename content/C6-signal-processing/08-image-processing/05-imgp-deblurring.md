---
title: 解除模糊
---

相机快门打开期间移动，每个点会标记一行中的多个像素。如果我们知道其运动，能否计算出清晰的图像？

为保持代数的精确性，本节中让下标循环。因此，$i$取模$M$，$j$取模$N$。设$\omega_n$为数$e^{-2\pi \mathrm{i}/n}$。图像的离散傅里叶变换是
$$ \hat f[k, l] = \sum_{i=0}^{M-1} \sum_{j=0}^{N-1} f[i, j] \, \omega_M^{ki} \, \omega_N^{lj} . $$ {#eq:imgp-dft}

::: definition def:imgp-blur (模糊图像的模型)
模糊且带噪声的图像为
$$ g = h * f + w , \qquad (h * f)[i, j] = \sum_{k=0}^{M-1} \sum_{l=0}^{N-1} h[k, l] \, f[i - k, \, j - l] , $$ {#eq:imgp-blur}
其中$f$是清晰图像，$h$是已知的实值掩膜，即*模糊*，$w$是噪声。下标循环取模。
:::

::: lean def:imgp-blur
:::

卷积定理（@thm:tgi-convolution）在两个下标上都适用，将此问题转化为$\hat g = \hat h \hat f + \hat w$，即每个频率对应一个方程。**反卷积**是从$g$和$h$求出$f$的任务。最直接的办法是除以$\hat h$。结果为$\hat f + \hat w / \hat h$。对于标准差为$\sigma$的白噪声，其平方误差的均值为
$$ \sigma^2 \cdot \frac{1}{MN} \sum_{k, l} \frac{1}{|\hat h[k, l]|^2} $$ {#eq:imgp-plain-error}
（每像素），前提是没有$\hat h[k, l]$等于$0$。

例如，设$h$为一行中$7$个像素的平均，图像有$64$列。最小的$|\hat h|$是$0.0164$，代入@eq:imgp-plain-error得到的平均误差的平方根是$19.5$。因此，肉眼看不见的噪声$0.01$变成了$0.195$的噪声。

## 维纳滤波器

如同@sec:fltr-wiener所述，我们用均值行为来描述图像和噪声。设$f$和$w$为具有均值$0$的随机图像，其元素具有有限的二阶矩。假设$f$的协方差仅依赖于像素之间的差值。
$$ \mathbb{E} \, f[i, j] \, f[i + k, \, j + l] = r_f[k, l] \qquad \text{for all } i, j , $$ {#eq:imgp-stationary}
对于$w$和$r_w$也同样。再假设$f$的每个元素都与$w$的每个元素不相关。变换$S_f = \hat r_f$和$S_w = \hat r_w$称为*功率谱*。它们是实数且不小于$0$，因为$\mathbb{E} |\hat f[k, l]|^2 = MN \, S_f[k, l]$。对于白噪声，$S_w = \sigma^2$。

::: proposition prop:imgp-wiener-deconvolution (维纳滤波器的反卷积) {lean="none: the least mean error among linear maps needs the two-dimensional discrete Fourier transform of random images with the power spectra of the model, which Mathlib does not combine"}
在此模型中，对所有$k, l$有$S_w[k, l] > 0$。在所有线性映射$B \colon \mathbb{R}^{M \times N} \to \mathbb{R}^{M \times N}$中，平均误差$\mathbb{E} \lVert Bg - f \rVert^2$最小的恰好是卷积核为$v$的那个。
$$ \hat v = \frac{\overline{\hat h} \, S_f}{|\hat h|^2 S_f + S_w} . $$ {#eq:imgp-wiener}
每像素的最小均方误差是 $\displaystyle \frac{1}{MN} \sum_{k, l} \frac{S_f S_w}{|\hat h|^2 S_f + S_w}$。
:::

思路与正交投影相同。最优的$Bg$使误差与$g$的每个元素都不相关。这一条件仍是卷积，DFT 可逐个频率求解。你将在@exr:imgp-wiener中完成这一推导。当$h = \delta$时，没有模糊，$\hat v = \frac{S_f}{S_f + S_w}$就是@sec:fltr-wiener中的滤波器。

当$|\hat h|^2 S_f$远大于$S_w$时，滤波器近似于除以$\hat h$。当它小得多时，图像上的因子$\hat h \hat v$近似为$0$。

假设我们对谱一无所知，把比值$S_w / S_f$取为常数$\lambda^2 > 0$。则
$$ \hat v = \frac{\overline{\hat h}}{|\hat h|^2 + \lambda^2} . $$ {#eq:imgp-tikhonov}
这是针对映射$f \mapsto h * f$的矩阵$A$的 Tikhonov 方法（@def:svdc-tikhonov）。DFT 用$\hat h[k, l]$使$A$对角化，所以它的奇异值是$|\hat h[k, l]|$。因子$\hat h \hat v = \frac{|\hat h|^2}{|\hat h|^2 + \lambda^2}$就是@thm:svdc-filter中的那个。

@fig:imgp-deblurring将维纳滤波与简单除法进行比较。

::: figure fig:imgp-deblurring {fig=c6-imgp-deblurring width=0.95}
从左到右：一幅$64 \times 64$像素的测试图像；每行在$7$个像素上模糊并带有$0.01$的噪声的图像；除以$\hat h$的结果；以及 Wiener 滤波的结果。
:::

测试图像的值介于$0$和$1$之间。误差是所有像素的均方根误差。模糊图像的误差为$0.120$，相除后为$0.196$，与预测接近。所以相除让图像变差。

对 Wiener 滤波器，我们先减去均值，再给协方差建模。模型为$v_0 \, 0.95^{|k| + |l|}$，对$(k, l)$的所有副本按模$64$求和，系数取自图像的方差$v_0$。误差降至$0.070$。Tikhonov 方法在七种$\lambda^2$取值中（从$10^{-4}$到$10^{-1}$）选最优，误差为$0.072$。但线性滤波器在去除噪声的同时也去除了高频。所以锐利的边缘会变软，或旁边出现波纹。下一节将不再使用线性滤波器。

::: check chk:imgp-deblurring
1. 设$\hat h[k, l] = 0$为一个频率。$\hat v[k, l]$在@eq:imgp-wiener中是什么？为什么这是合理的？
2. 如果噪声趋于$0$，且没有$\hat h[k, l]$等于$0$，$\hat v$会怎样？
3. 在例子中，噪声从$0.01$增加到$0.02$。普通除法的误差如何变化？
:::
