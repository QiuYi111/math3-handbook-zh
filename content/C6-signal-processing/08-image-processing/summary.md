---
title: 本章小结
---

- 数字图像是一张灰度值表（@def:imgp-image）。如果掩模的秩为$1$，则两次扫描即可完成（@def:imgp-separable，@prop:imgp-separable）。
- 高斯函数是平面上唯一在旋转下不变且为乘积形式的连续可积函数（除一个因子外）（@thm:imgp-gaussian）。所有宽度下的平滑处理都能解热方程，并且永远不会超过原有的边界（@prop:imgp-scale-space）。
- 平滑阶跃的梯度在边缘处最大，方向垂直于边缘（@def:imgp-gradient，@prop:imgp-edge）。坎尼检测器沿边缘方向保留最大值，并使用两个阈值（@alg:imgp-canny）。
- 直方图均衡化使灰度值分布更均匀（@prop:imgp-equalization）。中值滤波去除孤立的错误值并保持单调行，因此能保留边缘（@prop:imgp-median）。
- 除以$\hat h$可以消除模糊，但会放大噪声（@def:imgp-blur）。维纳滤波器的均方误差在所有线性映射中最小（@prop:imgp-wiener-deconvolution）。
- 总变分去噪从$f$中减去它在凸集上的投影（@def:imgp-total-variation，@thm:imgp-chambolle，@alg:imgp-chambolle）。
- 二型余弦是带有反射端点的二阶差分的特征向量（@prop:imgp-dct）。卡尔霍恩-洛埃变换在任意$k$下，都用$k$个系数保留最多的平均能量（@thm:imgp-karhunen-loeve）。JPEG用表格给出的步长对图像块的系数取整（@alg:imgp-jpeg）。
- 投影的变换是$\hat f$，它沿通过$0$的直线（@def:imgp-radon，@thm:imgp-fourier-slice）。滤波反投影得到$f$，或得到由已知函数平滑后的$f$（@thm:imgp-filtered-back-projection，@alg:imgp-back-projection）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $G_s$ | 宽度为 $s$ 的二维高斯函数，其积分等于 1 | @sec:imgp-gaussian |
| $\nabla f[i,j]$ | 一个像素处的中心差分对 | @sec:imgp-edges |
| $\hat f$ | 平面中的傅里叶变换，以及在 @sec:imgp-deblurring 中图像的离散傅里叶变换 | @sec:imgp-deblurring |
| $S_f$ | 随机图像的功率谱 | @sec:imgp-deblurring |
| $D$ | 沿行和列的前向差分映射 | @sec:imgp-total-variation |
| $\operatorname{TV}(u)$ | 图像的离散总变差 | @sec:imgp-total-variation |
| $c_k$ | 二型余弦变换的向量 | @sec:imgp-jpeg |
| $Rf$ | 投影变换，所有直线上的积分 | @sec:imgp-radon |
| $\theta^\perp$ | 角度$\varphi$处的线的方向 | @sec:imgp-radon |
