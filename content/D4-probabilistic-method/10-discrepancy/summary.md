---
title: 本章小结
---

- 集合系统的偏差，是对所有用$+1$和$-1$的着色，取最大的绝对集合和，再取其中的最小值。随机着色对$n$个点上的$m$个集合给出$\operatorname{disc}(\mathcal{S}) \le \sqrt{2 n \ln(2m)}$。
- 阶为$n$的哈达玛矩阵，若第一列全为1，则其集合的偏差至少为$\sqrt{n}/2$。当$n \ge 64$时，$n$个点上的$n$个随机集合，其偏差超过$\sqrt{n}/8$的概率至少为$1 - (3/4)^n$。
- 一个盒子中的两个相距较远的着色会产生一种部分着色，其和值较小。对于$m \ge n$个集合，某些部分着色至少给$n/10$个点着色，且所有和值都小于$4 \sqrt{n \ln(2m/n)}$。
- 分轮进行部分着色，可得到关于$m \ge n$个集合的$\operatorname{disc}(\mathcal{S}) < 120 \sqrt{n} + 78 \sqrt{n \ln(m/n)}$。Spencer 证明了关于$n$个集合的$6 \sqrt{n}$，且阶数$\sqrt{n}$是最优的。
- 如果每个点最多属于$t$个集合，贝克和菲拉的浮点着色法给出$\operatorname{disc}(\mathcal{S}) \le 2t - 1$。
- 线性偏差至多是遗传偏差的两倍。$[n]$中的等差数列偏差至多为$\sqrt{6 n \ln(2n)}$，而它们的真实阶数为$n^{1/4}$。
- Bansal 以及 Lovett 和 Meka 发现了随机多项式时间算法，可在$n$个点上对$n$个集合达到$O(\sqrt{n})$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\chi(S)$ | 一个集合$S$在染色下各点颜色之和 | @sec:dsc-opening |
| $\operatorname{disc}(\mathcal{S})$ | 集合系统的偏差 | @sec:dsc-opening |
| $h(\alpha)$ | 二元熵函数 $-\alpha \log_2 \alpha - (1 - \alpha) \log_2 (1 - \alpha)$ | @sec:dsc-partial |
| $\operatorname{herdisc}(\mathcal{S})$ | 一个集合系统的遗传偏差 | @sec:dsc-hereditary |
| $\operatorname{lindisc}(\mathcal{S})$ | 一个集合系统的线性偏差 | @sec:dsc-hereditary |
