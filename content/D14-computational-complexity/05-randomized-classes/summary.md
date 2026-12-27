---
title: 本章小结
---

- 若$AB \neq C$，则均匀$r \in \{0, 1\}^n$可得$A(Br) \neq Cr$，其概率至少为$\frac12$（@prop:bppr-freivalds）。
- $\mathrm{ZPP} = \mathrm{RP} \cap \mathrm{coRP}$。这些也正是无错误机器能在多项式期望时间内判定的集合（@prop:bppr-zpp）。$\mathrm{NP}$和$\mathrm{BPP}$都包含于$\mathrm{PP}$，且$\mathrm{PP} \subseteq \mathrm{PSPACE}$（@prop:bppr-pp）。
- 设$c, d \geq 1$。若长度至少为$n \geq 2$的输入上错误率至多为$\frac12 - n^{-c}$，则$n^{2c + d}$次独立运行中多数结果出错的概率小于$2^{-n^d}$（@thm:bppr-amplification）。
- $\mathrm{PIT} \in \mathrm{coRP}$：一个随机点和一个随机模数找到一个非零多项式（@thm:bppr-pit）。
- $\mathrm{BPP} \subseteq \Sigma_2^p \cap \Pi_2^p$（@thm:bppr-sigma-two）。因此$\mathrm{P} = \mathrm{NP}$蕴含$\mathrm{BPP} = \mathrm{P}$（@cor:bppr-p-np）。
- 在含$n$个顶点的$d$-正则图中，$t$步随机游走在每个顶点的概率与$\frac1n$的差至多为$(\lambda(G)/d)^t$（@lem:bppr-converge）。若图连通且带有一个自环，则$\lambda(G)/d \leq 1 - \frac{1}{dn^2}$（@lem:bppr-walk-gap）。
- $\mathrm{UPATH} \in \mathrm{RL}$（@thm:bppr-walk），以及由雷因戈尔德定理得出的$\mathrm{UPATH} \in \mathrm{L}$，该定理我们未证明（@thm:bppr-reingold）。
- 设$G$为$d$-正则图，有$n$个顶点，且$\lambda = \lambda(G)$。则$e(S, T)$与$\frac{d |S| |T|}{n}$的差至多为$\lambda \sqrt{|S| \, |T|}$（@lem:bppr-mixing）。若$0 < |S| \leq \frac n2$，则至少有$\frac{d - \lambda}{2} |S|$条边从$S$连出（@cor:bppr-edge-expansion）。
- Gabber-Galil 图$G_n$是$8$-正则的，有$n^2$个顶点，并且对每个$n \geq 1$（@thm:bppr-gabber-galil）都有$\lambda(G_n) \leq 5 \sqrt 2$。所以，对每个$N \geq 1$，都存在一个有$N$个顶点的$32$-正则图，满足$\lambda \leq 24 + 5 \sqrt 2$，可在关于$N$的多项式时间内算出（@cor:bppr-expander-every-size）。
- $\mathrm{BPP}$或$\mathrm{PP}$中若是这样的集合：由至多投掷$c \log n + c$枚硬币的机器判定（对某整数$c \geq 1$计），则该集合属于$\mathrm{P}$（@prop:bppr-log-coins）。
- 对每个$\varepsilon > 0$进行$\mathrm{PIT}$在$\mathrm{NTIME}(2^{n^\varepsilon})$上的测试，将给出一个目前未知的电路下界（@thm:bppr-kabanets-impagliazzo）。
- 设$G$连通且为$d$-正则，有$n \geq 2$个顶点，并至少含一个自环，又设$0 < \varepsilon < \frac12$。则$t_{\mathrm{mix}}(\varepsilon) \leq \bigl\lceil d n^2 \ln \frac{\sqrt n}{2 \varepsilon} \bigr\rceil$（@prop:bppr-mixing-time）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Pr[M(x) \text{ accepts}]$ | 机器$M$接受$x$的硬币串所占比例 | @sec:bppr-classes |
| $\mathrm{RP}$, $\mathrm{coRP}$ | 机器在多项式时间内以至少 $\frac12$ 的概率接受每个成员且仅接受这些成员的集合，以及 $\mathrm{RP}$ 中集合的补集 | @sec:bppr-classes |
| $\mathrm{BPP}$, $\mathrm{ZPP}$ | 错误率至多$\frac13$；或从不答错，但可答“？” | @sec:bppr-classes |
| $\mathrm{PP}$ | 带硬币机器在多项式时间内以大于$\frac12$的概率接受的串所成集合 | @sec:bppr-classes |
| $\mathrm{prBPP}$ | 判定问题定义同$\mathrm{BPP}$的promise问题 | @sec:bppr-amplify |
| $\mathrm{PIT}$ | 计算零多项式的算术电路 | @sec:bppr-identity |
| $S \oplus u$ | 对$r \in S$的串$r \oplus u$ | @sec:bppr-sigma-two |
| $\lambda(G)$ | $G$中除第一个特征值外，特征值绝对值的最大值 | @sec:bppr-walks |
| $\mathrm{RL}$, $\mathrm{UPATH}$ | $\mathrm{RP}$在对数空间内实现的版本，以及无向图路径问题 | @sec:bppr-walks |
| $e(S, T)$ | 从$S$到$T$的边数 | @sec:bppr-expanders |
| $G_n$ | 模$n$数对上的Gabber-Galil图 | @sec:bppr-gabber-galil |
