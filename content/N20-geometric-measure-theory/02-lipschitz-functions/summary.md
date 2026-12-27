---
title: 本章小结
---

- 一个函数在某点沿每个方向都可导，但未必在该点可微（@ex:lipf-slopes）。
- 度量空间的一个子集上的实值利普希茨函数，有常数为原常数的最大延拓和最小延拓（@thm:lipf-mcshane）。从$\mathbb{R}^n$的子集到$\mathbb{R}^N$的利普希茨映射，可以用相同的常数延拓（@thm:lipf-kirszbraun）。对其他范数，这种延拓可能不成立。
- 利普希茨映射几乎处处可微（@thm:lipf-rademacher）。当$p > n$时，$W^{1,p}$中的连续函数也是如此（@thm:lipf-sobolev-differentiable）；对任何映射，在其差商有界的几乎每一点处也是如此（@thm:lipf-stepanov）。
- 闭集上的数据来自一个$C^1$类函数，当且仅当余项在所有紧集上一致地小（@thm:lipf-whitney）。
- 在一个小测度集之外，利普希茨映射等于一个$C^1$类映射，且导数相同（@thm:lipf-lusin）。
- 在$Df$为单射的地方，可数多个博雷尔部分上有线性模型，误差至多为因子$t > 1$（@lem:lipf-linearization）。
- 直线上的每个零测集都包含在某个利普希茨函数的坏集中（@prop:lipf-null-line）。对于$\mathbb{R}^n$上的实值函数（$n \ge 2$），这不成立。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Lip}(f)$ | 映射$f$的最小利普希茨常数 | @sec:lipf-opening |
| $F^+$ | 给定Lipschitz常数的实数数据的最大扩展 | @sec:lipf-extension |
| $F^-$ | 实数数据给定Lipschitz常数的最小扩展 | @sec:lipf-extension |
| $Q^*$ | 中心位于立方体$Q$且边长为$\frac54$倍的立方体 | @sec:lipf-whitney |
