---
title: 一致分布律
---

对称化把误差替换为样本上的带符号和。增长函数表明，这样的和只有很少几种；而有限个次高斯变量的最大值很小。

::: theorem thm:vcu-uniform (一类集合的一致分布律) {lean="none: Mathlib has no symmetrization and no bound for the mean of a maximum"}
设$\mathcal{A}$是一类满足上确界规则的集合，其增长函数为$\Pi$。则对每个概率分布$P$和每个$N \ge 1$，
$$ \mathbb{E} \sup_{A \in \mathcal{A}} \lvert P_N(A) - P(A) \rvert \le 2 \sqrt{\frac{2 \log(2 \Pi(N))}{N}} . $$ {#eq:vcu-uniform}
若$\mathcal{A}$的VC维为$d$，且$N \ge d \ge 1$，则$\log(2 \Pi(N)) \le \log 2 + d \log(eN/d)$。
:::

::: proof
由@thm:vcu-symmetrization可知，只需证明
$$ \mathbb{E} \sup_{A \in \mathcal{A}} \Big\lvert \frac1N \sum_{i=1}^N \varepsilon_i \mathbf{1}_A(X_i) \Big\rvert \le \sqrt{\frac{2 \log(2\Pi(N))}{N}} . $$
符号与样本独立，因此可以固定样本，先对符号取平均。对固定的样本，向量$t = (\mathbf{1}_A(X_1), \ldots, \mathbf{1}_A(X_N))$组成的集合$T$是有限的，至多有$\Pi(N)$个元素。令$V_t = \frac1N \sum_i \varepsilon_i t_i$。由于$\cosh u \le e^{u^2/2}$且$t_i \in \{0, 1\}$，
$$ \mathbb{E} e^{\lambda V_t} = \prod_{i=1}^N \cosh\Big( \frac{\lambda t_i}{N} \Big) \le e^{\lambda^2/(2N)} \qquad (\lambda \in \mathbb{R}) . $$
@prop:sgv-maximum的第二部分与$\sigma = 1/\sqrt N$结合得到$\mathbb{E} \max_{t \in T} \lvert V_t \rvert \le \sqrt{2 \log(2\Pi(N))/N}$。这在每一个样本中都成立，对样本求平均可证明@eq:vcu-uniform。最后的结论是@eq:vcu-sauer。
:::

对数中的因子$2$来自绝对值。若去掉它，@prop:sgv-maximum的第一部分给出
$$ R_N(\mathcal{A}) \le \sqrt{\frac{2 \log \Pi(N)}{N}} , $$ {#eq:vcu-one-sided}
其中$R_N(\mathcal{A})$是指示集合的Rademacher复杂度。

::: example ex:vcu-ten-thousand (半平面与一万个点)
设$P$是$\mathbb{R}^2$上具有密度的分布，且$N = 10{,}000$。@eq:vcu-sauer中取$d = 3$时的和等于$1.67 \cdot 10^{11}$，而@eq:vcu-uniform给出$0.146$。以概率$1$，样本处于一般位置。因此在证明中，可以用@eq:vcu-count中的$c(N) = 99{,}990{,}002$代替$\Pi(N)$，上界变为$0.124$。对标准高斯分布和$N = 1{,}000$，采用$c(N)$时上界为$0.341$。在$20$个模拟样本上取平均，结果为$0.0425$，小了八倍。
:::

因子$\sqrt{d/N}$不能去掉：当$N \ge d \ge 2$时，存在分布$P$，使最大误差的期望至少为$\frac{1}{2\sqrt{10}} \sqrt{d/N}$（@exr:vcu-lower）。

由@prop:vcu-tail可知，误差本身以至少$1 - \delta$的概率满足同一上界再加上$\sqrt{2 \log(1/\delta)/N}$。取$\delta = N^{-2}$时，博雷尔-坎特利第一引理（@thm:borel-cantelli-first）表明：对每个满足上确界规则且VC维有限的类，误差几乎必然趋于$0$。对半直线，这又是Glivenko–Cantelli定理。

## 哪些类满足一致分布律？

上界@eq:vcu-uniform不含分布$P$。我们以此作为定义。若类$\mathcal{A}$满足以下条件，则称它满足**一致大数定律**：
$$ \sup_P \, \mathbb{E} \sup_{A \in \mathcal{A}} \lvert P_N(A) - P(A) \rvert \to 0 \qquad (N \to \infty) , $$ {#eq:vcu-uniform-law}
其中第一个上确界取遍$S$上所有概率测度。因此，同一个收敛速率对所有$P$都成立。

::: theorem thm:vcu-characterization (有限维与一致大数定律) {lean="none: Mathlib has no uniform law for a class of sets"}
设$\mathcal{A}$是一类满足上确界规则的集合。它满足一致大数定律，当且仅当其VC维有限。若维数为无穷，则对每个$N$，@eq:vcu-uniform-law中对$P$取的上确界等于$1$。
:::

::: proof
设维度$d$有限。若$d \ge 1$，则对每个$P$，当$N \ge d$时，@eq:vcu-uniform至多为$2 \sqrt{2(\log 2 + d \log(eN/d))/N}$，且该值趋于$0$。若$d = 0$，则$\Pi(N) = 1$，且@eq:vcu-uniform也趋于$0$。

设维度为无穷。固定 $N$ 和一个数 $M > N$。某个包含 $M$ 个点的集合 $F$ 被打碎。令 $P$ 为 $F$ 上的均匀分布。对于来自 $P$ 的一个样本，令 $D \subset F$ 为取值 $X_1, \ldots, X_N$ 的集合。该类划分出 $D$，因此存在 $A \in \mathcal{A}$ 使得 $A \cap F = D$ 成立。于是有 $P_N(A) = 1$ 和 $P(A) = \lvert D \rvert / M \le N/M$。因此，对于每个样本，最大误差至少为 $1 - N/M$，而 $M$ 是任意的。
:::

对单个分布$P$，类可以更大。设$\mathcal{A}$包含$S = \{1, 2, \ldots\}$的全部子集。它的维数为无穷，且满足上确界规则，可数子类取有限集。对具有质量$p_k$的分布$P$，最大误差为$\frac12 \sum_k \lvert P_N(\{k\}) - p_k \rvert$，而项$k$的期望至多为$\min(2p_k, \sqrt{p_k/N})$。因此对每个分布$P$，最大误差的期望趋于$0$，这是对$k$上的求和用控制收敛定理得到的。但收敛速率依赖于$P$，没有对所有分布都成立的速率。

::: check chk:vcu-uniform
1. 在证明@thm:vcu-uniform时，哪一步中$\Pi(N)$统计的是$N$个点上的向量，而不是$\mathcal{A}$中的集合？
2. 一个类的VC维为$10$。估计$N = 10^6$时最大误差的期望的上界。
3. 设$\mathcal{A}$是@ex:vcu-sine的类。由@thm:vcu-characterization，对一个固定的、具有密度的$P$，一致分布律是否成立？
:::
