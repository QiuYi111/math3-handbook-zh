---
title: 补充阅读
---

## 历史

Haar 于 1910 年给出了他的正交系。他寻找的是使每个连续函数的展开都一致收敛的正交系@haar1910。Meyer 在 20 世纪 80 年代中期构造了他的光滑小波。Mallat 和 Meyer 随后提出了多分辨率分析的思想。Mallat 1989 年的论文把它与工程师的滤波器组以及图像联系起来@mallat1989。@def:wvlt-conjugate-mirror中的滤波器在语音编码中就已经为人所知，时间早几年。

Daubechies 于 1988 年发表了她的滤波器 [@daubechies1988]。Cohen 于 1990 年找到了关于$m_0$的精确条件 [@cohen1990]。对称对来自 1992 年 [@cohendaubechiesfeauveau1992]，提升来自 Sweldens 1996 年的工作 [@sweldens1996]。

## 后续内容

第八章利用图像的变换进行压缩，并与余弦变换进行比较。第九章表明，对具有间断点的函数而言，少数小波的和几乎是最优的，而对系数进行收缩可以去除噪声。

## 其他书籍

[@mallat2009，第 6、7 章]讨论了系数的大小、多分辨率分析、滤波器组和图像，并配有大量图片。[@daubechies1992，第 5 至 8 章]给出了这里所述结果的完整证明，包括 Cohen 条件、光滑性和对称对。

Mathlib 中有完整的正交归一系，形式为 `HilbertBasis`，以及普朗歇尔定理，形式为 `MeasureTheory.Lp.norm_fourier_eq` [@mathlib2026]。
