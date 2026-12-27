---
title: 本章小结
---

- 固定时间之后的运动$s$是与$\mathcal{F}_{s+}$（@prop:bpth-markov）相互独立的布朗运动。因此，每个事件$\mathcal{F}_{0+}$发生的概率为$0$或$1$（@thm:bpth-blumenthal），几乎必然地，在每个区间$(0, \varepsilon)$（@cor:bpth-zeros-near-zero）内路径有无穷多个零点。
- 几乎必然地，在$[0, 1]$中、对时间$h$的最大增量除以$\sqrt{2 h \log(1/h)}$，当$h \downarrow 0$时趋于$1$（@thm:bpth-levy-modulus）。
- 几乎必然地，$B_t / \sqrt{2 t \log \log t}$的上极限当$t \to \infty$趋于时为$1$，下极限为$-1$（@thm:bpth-lil）。在固定时间$s$，增量$B_{s+h} - B_s$服从与$\sqrt{2 h \log \log(1/h)}$相同的分布，即$h \downarrow 0$（@cor:bpth-local-lil）。
- 几乎必然地，路径在任何正长度的区间上都不是单调的（@prop:bpth-nowhere-monotone）。几乎必然地，每一个局部最大值都是严格的，且局部最大值出现的时间是可数且稠密的（@prop:bpth-local-maxima）。
- 几乎必然地，该路径没有增加点（@prop:bpth-no-increase，证明概要）。
- 几乎必然地，零集是闭的、无界的，且勒贝格测度为 $0$（@prop:bpth-zero-set）。
- 几乎必然地，对任意$t > 0$，在时间$t$之前、步长为$2^{-n}$的绝对增量之和增长如$\sqrt{2/\pi} \, t \, 2^{n/2}$（@prop:bpth-infinite-variation）。几乎必然地，$\int_0^t B \, dB$不是黎曼-斯蒂尔杰积分（@ex:bpth-stieltjes）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $B$ | 一个布朗运动 | @sec:bpth-opening |
| $M(h)$ | 在$[0, 1]$中、对一段时间$h$的最大增量 | @sec:bpth-opening |
| $\mathcal{F}_{t+}$ | $B$的滤子在$t$处的右极限 | @sec:bpth-blumenthal |
| $g(h)$ | 函数 $\sqrt{2 h \log(1/h)}$ | @sec:bpth-modulus |
| $\omega(h)$ | 在$[0, 1]$中、对不超过$h$的时间的最大增量 | @sec:bpth-modulus |
| $\psi(t)$ | 函数 $\sqrt{2 t \log \log t}$ | @sec:bpth-lil |
| $M_{a,b}$ | $B$在$[a, b]$上的最大值 | @sec:bpth-nowhere |
| $S_k$ | 随机游走经过 $k$ 步后的位置 | @sec:bpth-increase |
| $\mathcal{Z}$ | $B$的零点集 | @sec:bpth-zeros |
| $V_n(t)$ | 步长为$2^{-n}$、到$t$为止的绝对增量之和 | @sec:bpth-variation |
