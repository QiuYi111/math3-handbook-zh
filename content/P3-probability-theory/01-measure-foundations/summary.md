---
title: 本章小结
---

- 无限次抛一枚公平硬币有三种模型：$\{0, 1\}^{\mathbb{N}}$上硬币结果的乘积、均匀分布的$[0, 1)$中一点的二进制数字，以及带种子的程序。它们给相同事件赋相同的概率（@prop:pspace-three-models）。
- 一个概率空间可以通过加入零概率事件的子集而完备化（@prop:pspace-complete）。两个在 π-系统上一致的概率，在它生成的 σ-代数上也一致，所以$\mathbb{R}$上的分布律由它在半直线上的取值确定（@thm:pspace-law-unique）。
- $(E, \mathcal{E})$的一个随机元素是可测映射（@def:pspace-random-element）。只需检验生成元的原像（@prop:pspace-measurable-generator）。随机向量、随机序列和连续函数都是随机元素。
- $X$的分布律是像测度$\mu_X = \mathbb{P} \circ X^{-1}$（@def:pspace-law）。不同空间上的随机元素可以同分布。
- σ-代数$\sigma(X) = \{ X^{-1}(B) \}$包含$X$所决定的事件（@def:pspace-generated）。对于取可数多个值的变量，其事件是水平集的并集。
- Doob-Dynkin 引理：$Y$是$\sigma(X)$-可测的，当且仅当存在可测的$g$使$Y = g(X)$成立（@thm:pspace-doob-dynkin）。
- $\mathbb{R}$上的分布律等同于一个分布函数。它的跳跃点就是原子，且原子只有可数多个。
- $\sum_j 2 b_j 3^{-j}$的康托尔分布律没有原子，支撑在康托尔集上，该集合长度为$0$。它的分布函数是康托尔函数，期望为$1/2$，方差为$1/8$（@prop:pspace-cantor-law）。它是奇异连续分布（@def:pspace-singular-law）。
- $\mathbb{R}$上的每个分布律都是离散部分、绝对连续部分和奇异连续部分之和，且这三部分唯一（@thm:pspace-lebesgue-decomposition-law）。
- 分位数变换$F^{-1}(U)$可以从均匀分布的$U$中抽出任何分布律的样本（@alg:pspace-quantile）。把一个均匀数的二进制数字分给无穷多个玩家，就得到一列独立随机变量，其分布律可以任意给定（@prop:pspace-quantile-sample）。
- P3 一般地证明 P1 在附加条件下证明的极限定理。计算过程不变，理论基础是 N6 的测度论。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $(\Omega, \mathcal{F}, \mathbb{P})$ | 一个概率空间 | @sec:pspace-recall |
| $(E, \mathcal{E})$ | 可测空间，随机元素在其中取值 | @sec:pspace-laws |
| $\mu_X$ | $X$的分布律，即概率 $B \mapsto \mathbb{P}(X \in B)$ | @sec:pspace-laws |
| $\sigma(X)$ | 由随机元素$X$生成的 σ-代数 | @sec:pspace-generated |
| $F^{-1}(u)$ | 分位数函数，满足$F(x) \ge u$的最小$x$ | @sec:pspace-quantile |
| $\lambda$ | $[0, 1)$上的勒贝格测度 | @sec:pspace-three-models |
