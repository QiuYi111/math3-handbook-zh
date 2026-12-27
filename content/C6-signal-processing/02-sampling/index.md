---
title: 采样定理
---

一台录音机每秒记录8000个数字。你对它播放一个7000赫兹的音调，回放时你听到的是1000赫兹。随着播放的音调升高，听到的音调会时高时低（@fig:smpl-folding）。一个数字列表怎么能承载声音呢？

::: figure fig:smpl-folding {fig=c6-smpl-folding width=0.95}
在每秒$8000$个样本时，听到的频率随播放频率的变化关系。频率为$7$kHz的音调听起来是$1$kHz。
:::

N8 证明了：没有高频成分的函数可以从其采样中恢复出来。本章探讨该定理在实践中还剩下多少。真实信号含有高频成分。真实的采样会经过舍入，部分会丢失，还有一些采样点的时间不均匀。

在采样前滤波，在最小二乘意义下是最佳选择。更高的采样率使各样本相互关联，因此丢失的样本可以重新恢复。在舍入前加入噪声、舍入后再减去它，可使误差与信号无关。而借助记忆，每个样本一位就足够了。

相关的程序位于`examples/C6/sampling/`。

## 本章目标

学完本章，你能够：

- 计算采样音调表现为具有的频率、正负号和方向；
- 把样本的频谱描述为若干平移副本的和；
- 用正交投影解释为什么滤波器要放在采样之前；
- 选择较快的核，在更高的采样率下运行，并从线性系统求出丢失的样本；
- 求保持（zero-order hold）以分贝计的损耗，以及给定信噪比所需的比特数；
- 使用抖动（dither），使舍入误差与信号无关；
- 运行一位转换器，并估计其误差上界；
- 以低速率采样一个频带，使用不均匀的采样点，并通过分数倍改变采样率。

## 预备知识

从N8你需要了解直线和$L^2(\mathbb{R})$上的傅里叶变换（@prop:ftr-rules、@def:plch-transform-l2、@thm:plch-plancherel），以及第7.6节关于带限函数的内容（@def:psum-band-limited、@thm:psum-sampling、@cor:psum-aliasing）。第2.8节用到 Wirtinger 不等式（@prop:fwrk-wirtinger-interval）。从N7你需要了解完备正交系（@def:hilb-complete-system）。第2.6节用到方差和独立随机变量（@def:variance、@def:independent-random-variables）。从第一章你需要了解信号、信号的变换与卷积（@def:ltis-signal、@def:ltis-frequency-response、@def:ltis-convolution）。
