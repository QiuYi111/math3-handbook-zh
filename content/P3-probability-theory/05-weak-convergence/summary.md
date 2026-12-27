---
title: 本章小结
---

- 在度量空间中的律$\mu_n$弱收敛于$\mu$，记为$\mu_n \Rightarrow \mu$，如果对每个有界连续函数$f$（@def:wconv-weak）都有$\int f \, d\mu_n \to \int f \, d\mu$。在实轴上，这等价于分布收敛：$F_n(x) \to F(x)$在$F$的连续点处成立（@prop:wconv-cdf）。标准化的二项分布律收敛于正态分布律，尽管它们定义在格点上。
- 套袋定理（@thm:wconv-portmanteau）给出了五种等价形式：有界连续函数、有界Lipschitz函数、$\limsup_n \mu_n(F) \le \mu(F)$（对闭集$F$）、$\liminf_n \mu_n(G) \ge \mu(G)$（对开集$G$）、$\mu_n(A) \to \mu(A)$（对连续集$A$），以及$\mu(\partial A) = 0$。
- 连续映射定理（@thm:wconv-mapping）：若 $X_n \Rightarrow X$ 成立，且 $h$ 在分布 $X$ 的质量为 $0$ 的集合外连续，则 $h(X_n) \Rightarrow h(X)$。坐标收敛不足以保证一对变量函数的收敛。
- Helly 选择定理（@thm:wconv-helly）：每个分布函数序列都有一个子列，该子列在某个退化分布函数的连续点处收敛。质量可以逃到无穷远，例如 $\delta_n$ 和 $N(0, n)$。
- 如果存在一个紧集，使得每个分布律除 $\varepsilon$ 之外的质量都包含在其中，就称这个分布律族是紧的（@def:wconv-tight）。Prokhorov 定理（@thm:wconv-prokhorov）：紧的分布律族相对紧；在 Polish 空间上，反过来也成立。
- 斯科罗霍德表示定理：在直线上，$X_n = F_n^{-1}(U)$和$X = F^{-1}(U)$几乎必然给出$X_n \to X$（@prop:wconv-skorokhod-real）；在波兰空间上同样成立（@thm:wconv-skorokhod）。借助该结果，$X_n \Rightarrow X$与一致可积性推出$\mathbb{E}[X_n] \to \mathbb{E}[X]$（@prop:wconv-ui-means）。
- 斯拉特斯基引理（@thm:wconv-slutsky）：若$X_n \Rightarrow X$且$Y_n \to c$依概率成立，则$X_n + Y_n \Rightarrow X + c$、$X_n Y_n \Rightarrow cX$和$X_n / Y_n \Rightarrow X / c$对$c \ne 0$成立。t统计量对每种方差有限的分布依分布趋于正态分布。
- Lévy 距离（@def:wconv-levy-distance）在直线上度量弱收敛，Lévy-Prokhorov 距离在可分度量空间上也实现弱收敛（@prop:wconv-metric）。Kolmogorov 距离则不能，因为 $\delta_{1/n}$ 始终与 $\delta_0$ 保持距离 $1$。对于标准化的二项分布计数，两种距离都按 $1/\sqrt{n}$ 下降。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mu_n \Rightarrow \mu$, $X_n \Rightarrow X$ | 分布律的弱收敛，以及依分布收敛 | @sec:wconv-histograms |
| $\mathcal{B}(S)$ | 度量空间的博雷尔 σ-代数 $S$ | @sec:wconv-histograms |
| $C_b(S)$ | 在$S$上的有界连续函数 | @sec:wconv-histograms |
| $\partial A$ | 一个集合的边界 $A$ | @sec:wconv-portmanteau |
| $L(F, G)$ | 两个分布函数的勒维距离 | @sec:wconv-slutsky |
| $A^\varepsilon$ | 距离小于 $\varepsilon$ 的 $A$ 的点 | @sec:wconv-slutsky |
| $\pi(\mu, \nu)$ | 两个分布的勒维-普罗霍罗夫距离 | @sec:wconv-slutsky |
