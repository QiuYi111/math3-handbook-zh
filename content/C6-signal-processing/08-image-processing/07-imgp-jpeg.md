---
title: 压缩一张图片
---

一幅有$4000 \times 3000$个像素的图片，每个像素用三个字节，共$36$百万字节。相机拍的文件通常要小十倍。**变换编码**分三步：把每个像素块写成合适的正交基下的形式，把系数取整，再用编码存储取整后的数。JPEG使用$8 \times 8$像素的块。

## 余弦基

::: proposition prop:imgp-dct (余弦使二阶差分矩阵对角化。)
设 $N \ge 2$，设 $T$为该映射的 $N \times N$矩阵。
$$ (Tx)[n] = 2x[n] - x[n-1] - x[n+1] , \qquad x[-1] = x[0] , \quad x[N] = x[N-1] . $$ {#eq:imgp-second-difference}
设$\alpha_0 = \sqrt{1/N}$，且对$k \ge 1$有$\alpha_k = \sqrt{2/N}$。对$0 \le k < N$，向量
$$ c_k[n] = \alpha_k \cos \Big( \frac{\pi k}{N} \Big( n + \frac12 \Big) \Big) , \qquad 0 \le n < N , $$ {#eq:imgp-cosines}
兰兰是$T$的属于特征值$2 - 2 \cos \frac{\pi k}{N}$的特征向量。向量$c_0, \dots, c_{N-1}$是$\mathbb{R}^N$的一个正交归一基。
:::

::: lean prop:imgp-dct
:::

两端的规则把这一行镜像，而余弦具有这种对称性。特征值互不相同，且$T$是对称的，所以这些向量两两正交（@exr:imgp-dct）。

从$x$到数$\langle c_k, x \rangle$的映射是 **II 型离散余弦变换**。C1 第5章中的离散余弦变换是 I 型：它在含两个端点的点$\frac{\pi j}{n}$处对余弦采样，并把两端的项减半。

设矩阵$C$的各行为$c_0, \dots, c_7$。一块包含$8 \times 8$个像素的块$F$的系数为$Y = C F C^{\mathsf T}$，且$F = C^{\mathsf T} Y C$。所以$F$是和式，由@fig:imgp-cosines中的$64$个块$c_k c_l^{\mathsf T}$组成，权重为$Y[k, l]$。

::: figure fig:imgp-cosines {fig=c6-imgp-cosines width=0.62}
这$64$块$c_k c_l^{\mathsf T}$，$k$从上到下编号，$l$从左到右编号。白色是块中的最大值，黑色是它的相反数。
:::

## 哪种基底最好？

我们希望随机块的大部分能量集中在少数几个系数上。

::: theorem thm:imgp-karhunen-loeve (平均而言最好的基) {lean="none: the best basis on average needs the Ky Fan maximum principle for the eigenvalues of a covariance matrix, which Mathlib does not have"}
设随机向量$X$在$\mathbb{R}^N$中，其均值为$0$，且二阶矩有限。设其协方差矩阵$\Sigma$的特征值为$\lambda_1 \ge \dots \ge \lambda_N$，对应的正交特征向量为$e_1, \dots, e_N$。对每一个正交基$g_1, \dots, g_N$及每一个$k \le N$，
$$ \sum_{i=1}^{k} \mathbb{E} \langle g_i, X \rangle^2 \le \lambda_1 + \dots + \lambda_k , $$ {#eq:imgp-kl}
若对所有$i$都有$g_i = e_i$，则对所有$k$都取等号。
:::

::: proof
我们有$\mathbb{E} \langle g, X \rangle^2 = g^{\mathsf T} \Sigma g = \sum_j \lambda_j \langle g, e_j \rangle^2$。所以左边是$\sum_j \lambda_j w_j$，权重为$w_j = \sum_{i \le k} \langle g_i, e_j \rangle^2$。由贝塞尔不等式，$0 \le w_j \le 1$，且$\sum_j w_j = \sum_{i \le k} \lVert g_i \rVert^2 = k$。因此
$$ \sum_{j \le k} \lambda_j - \sum_{j} \lambda_j w_j = \sum_{j \le k} \lambda_j (1 - w_j) - \sum_{j > k} \lambda_j w_j \ge \lambda_k \Big( k - \sum_j w_j \Big) = 0 . $$
对于$g_i = e_i$，@eq:imgp-kl的左边是$\sum_{i \le k} \lambda_i$。
:::

特征向量基下的系数是$X$的**Karhunen-Loève变换**。这些系数互不相关。由于该基依赖于$\Sigma$，文件必须存下这个基。余弦基是固定的，对图像来说，它很接近。

把一行$8$个像素作为模型，取$\Sigma[j, k] = \rho^{|j-k|}$，$\rho = 0.95$。两个最大的特征值包含$95.07$%的能量，前两个余弦包含$95.00$%。我们也可以按文件大小比较基。假设一个基的系数方差为$v_1, \dots, v_N > 0$，并且都取整到某个小步长的倍数。那么标准差是两倍的系数大约要多用一个比特。所以平均比特数取决于乘积$v_1 \cdots v_N$。该基的*编码增益*为
$$ \frac{\frac1N (v_1 + \dots + v_N)}{(v_1 \cdots v_N)^{1/N}} . $$ {#eq:imgp-coding-gain}
分子对每个基都是$\frac1N \operatorname{tr} \Sigma$。对特征向量$e_j$，有$v_i = \sum_j \lambda_j \langle g_i, e_j \rangle^2$，它是$\lambda_j$的加权平均，权重之和为$1$。对数函数是凹函数，所以$\log v_i \ge \sum_j \langle g_i, e_j \rangle^2 \log \lambda_j$。对$i$求和得$v_1 \cdots v_N \ge \lambda_1 \cdots \lambda_N = \det \Sigma$，取特征向量时取等号。

增益是方差之比，即功率之比，所以以分贝计，它是该比值的$10 \log_{10}$。对于$\rho = 0.95$和$N = 8$，最佳增益是$(1 - \rho^2)^{-7/8} = 7.67$，即$8.846$dB。余弦项有$8.826$dB，像素本身有$0$dB。

## 一块积木

::: algorithm alg:imgp-jpeg (一块 JPEG 图像块的正向和反向处理)
输入：一个由$8 \times 8$个灰度值组成的块`f`，其灰度值从$0$到$255$，以及一个数`scale`。`Table`保存了标准给出的示例步骤@wallace1992。这些步骤介于$10$和$121$之间，在高频处更大。

```go file=examples/C6/imaging/jpeg.go region=jpeg
c := Cosines(8)
step := func(k, l int) float64 { return math.Max(1, math.Round(scale*Table[k][l])) }
y := Mul(Mul(c, New(8, 8, func(i, j int) float64 { return f[i][j] - 128 })), T(c))
q = New(8, 8, func(k, l int) float64 { return math.Round(y[k][l] / step(k, l)) })
z := New(8, 8, func(k, l int) float64 { return q[k][l] * step(k, l) })
g = Mul(Mul(T(c), z), c)
g = New(8, 8, func(i, j int) float64 { return math.Max(0, math.Min(255, math.Round(g[i][j]+128))) })
```
:::

四舍五入后的数值`q`写入文件，最后几行重建块`g`。快速余弦变换的步长较大，因为人眼对细微变化的感知较弱。

::: example ex:imgp-block (一个斜坡)
设一个块的所有行都是$100, 108, 116, 124, 132, 140, 148, 156$。减去$128$后，该行关于中点呈奇对称，因此只出现奇数余弦项。所有行都相等，所以$Y$只有第一行不为$0$。它等于
$$ (0, \; -145.77, \; 0, \; -15.24, \; 0, \; -4.55, \; 0, \; -1.15) . $$
表第一行的步长是$16, 11, 10, 16, 24, 40, 51, 61$。将商四舍五入得到$(0, -13, 0, -1, 0, 0, 0, 0)$。读者将它们乘以步长，得到$-143$和$-16$。重建块的每一行都是
$$ 101, \; 108, \; 117, \; 125, \; 131, \; 139, \; 148, \; 155 , $$
且没有任何像素的误差超过$1$。
:::

@fig:imgp-jpeg将该算法应用于图像的所有块。

::: figure fig:imgp-jpeg {fig=c6-imgp-jpeg width=0.95}
从左到右：一幅$96 \times 96$像素的图片，以及经过@alg:imgp-jpeg处理后的同一张图片，其尺度分别为$0.4$、$2$和$8$。
:::

在$9216$个系数中，$1370$、$745$和$336$不为$0$。均方根误差分别为$3.05$、$7.05$和$13.04$个灰度值。在尺度$8$下，每个块中都布满带边缘的波纹。@sec:wvlt-image的小波避开了这些块。

::: check chk:imgp-jpeg
1. 块中所有像素的值都是$140$。$Y$是什么？文件在尺度$1$下存储了什么？
2. 一个系数的步长是$24$。四舍五入后，它的误差最大能有多大？
3. 两个系数的方差分别为$9$和$1$。编码增益是多少？
:::
