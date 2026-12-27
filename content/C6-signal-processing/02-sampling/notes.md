---
title: 补充阅读
---

## 历史

采样级数曾多次被发现。E. T. Whittaker 于1915年研究它，用来通过给定值构造光滑函数[@whittaker1915]。Kotelnikov 于1933年为通信证明了该定理[@kotelnikov1933]，Shannon 1949年的论文使工程师们知晓了它[@shannon1949b]。

Bennett 于1948年研究了舍入所产生误差的频谱 [@bennett1948]。Landau 于1967年证明了他的定理：谱落在任意给定集合中时，样本时刻的密度 [@landau1967]。Gröchenig 1992年的论文通过迭代从不均匀采样的样本中重构带限函数，并给出了关于其收敛速度的估计 [@grochenig1992]。Daubechies 和 DeVore 在2003年描述了一族任意阶的 σ-δ 转换器，其状态保持有界 [@daubechiesdevore2003]。@thm:smpl-sigma-delta是一阶的情形。

## 本章的后续内容

第三章把信号截断为有限多个样本，于是频谱也变成一个列表。第四章设计本章只是提出的滤波器。第七章从滤波器出发，结合降采样和升采样来构造小波，并遵循@prop:smpl-resampling中的规则。最后两章用另一种简单性来取代带宽限制。

## 参考书

[@oppenheimschafer2010, 第4章]从工程师的角度讲述采样、采样率变换、舍入和转换器，配有大量习题。[@mallat2009, 第3章]的风格与本 chapter 更接近，并且也描述了其他空间的采样定理。

Mathlib 中有折叠背后的两个事实，即`Real.cos_add_int_mul_two_pi`和`Real.cos_two_pi_sub`。其中有函数`Real.sinc`定义为$\frac{\sin x}{x}$且没有因子$\pi$，因此我们的$\operatorname{sinc}(u)$是`Real.sinc (π * u)`。@thm:smpl-orthonormal背后的系统以`orthonormal_fourier`的形式存在，其级数的收敛性以`hasSum_fourier_series_L2`的形式存在 [@mathlib2026]。我们在 Mathlib 中没有找到采样定理，也没有找到关于@thm:smpl-missing、@thm:smpl-dither或@thm:smpl-sigma-delta的内容。本章的 Lean 模块将是`Math3/C6/Ch02Sampling.lean`。
