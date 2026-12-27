---
title: 本章小结
---

- 奇异值在$A$变化$E$时最多移动$\lVert E \rVert_2$。奇异向量的移动约为$\lVert E \rVert_2$除以一个间隙（@prop:svdc-jordan-wielandt，@thm:svdc-perturbation，@thm:svdc-mirsky）。
- 从两侧施加反射，把$A$化为双对角矩阵$B$，需要$4 m n^{2} - \tfrac43 n^{3}$次浮点运算。对$m > \tfrac53 n$而言，先做 QR 的运算量更小（@thm:svdc-golub-kahan，@alg:svdc-bidiagonalize）。
- Golub-Reinsch 步是对$B^{\mathsf T} B$做一次带移位的 QR 步，通过旋转把 bulge 向下追至$B$。用 Wilkinson 移位时，超对角元素以三次方速率趋于 0（@prop:svdc-implicit-shift，@alg:svdc-golub-reinsch，@fig:svdc-convergence）。
- 双对角矩阵的奇异值具有很高的相对精度，零移位步能准确算出那些小的奇异值（@thm:svdc-demmel-kahan）。
- 数值秩是满足$\sigma_i > \tau$的个数。当$\tau$附近的间隙超过不确定性时，数值秩有明确定义。截断奇异值分解的误差为$\sigma_{k + 1}$和$(\sum_{j > k} \sigma_j^{2})^{1/2}$；对值域做随机采样可快速求出它（@def:svdc-numerical-rank、@prop:svdc-truncated-error、@prop:svdc-randomized）。
- 截断奇异值分解与Tikhonov正则化利用因子0或1以及$\sigma^{2} / (\sigma^{2} + \lambda^{2})$对朴素解进行滤波。L-曲线的拐角给出$\lambda$（@thm:svdc-filter，@prop:svdc-tikhonov-stacked，@alg:svdc-tikhonov）。
- 当$\sigma_n(A) > \sigma_{n + 1}([A, b])$时（@thm:svdc-tls），总体最小二乘解$x$取自$[A, b]$的最后一个右奇异向量。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $J(A)$ | 具有块 0、$A$、$A^{\mathsf T}$ 和 0 的对称矩阵 | @sec:svdc-perturbation |
| $B$ | Golub-Kahan 约化得到的上双对角矩阵 | @sec:svdc-bidiagonal |
| $d_i$ | 上双对角矩阵$B$的对角元素$b_{ii}$ | @sec:svdc-bidiagonal |
| $f_i$ | 上双对角矩阵$B$的超对角元素$b_{i, i + 1}$ | @sec:svdc-bidiagonal |
| $\mu$ | Golub-Reinsch 步的移位量 | @sec:svdc-golub-reinsch |
| $\operatorname{rank}_\tau(A)$ | $A$在容差$\tau$下的数值秩 | @sec:svdc-rank |
| $A_k$ | 矩阵 $A$ 的秩为 $k$ 的截断奇异值分解 | @sec:svdc-rank |
| $\varphi_i$ | 第$i$个奇异分量的滤波因子 | @sec:svdc-regularization |
| $\lambda$ | Tikhonov正则化中的正则化参数 | @sec:svdc-regularization |
| $x_\lambda$ | 正则化参数为$\lambda$时的 Tikhonov 解 | @sec:svdc-regularization |
| $x_{\mathrm{TLS}}$ | 总最小二乘解 | @sec:svdc-tls |
