---
title: 测度、椭球与符号
---

## 一个替代多个集合的度量

$T$上的一个概率测度就能容纳整个可容许序列的信息。若点$t$的某个邻域测度很大，则该点代价小；而位于空区域的点代价大。

::: proposition prop:gnc-measure (带测度的形式) {lean="none: it is equivalent to the definition that the text ties"}
存在通用常数 $c, C > 0$ 使得
$$ c \, \gamma_2(T, d) \le \inf_\mu \, \sup_{t \in T} \int_0^\infty \sqrt{\log \frac{1}{\mu(B(t, \varepsilon))}} \, d\varepsilon \le C \, \gamma_2(T, d) , $$ {#eq:gnc-measure}
其中，下确界取遍所有集中在可数集上的、$T$上的概率测度$\mu$。
:::

该命题就是@exr:gnc-measure的证明。使得@eq:gnc-measure中上确界有限的测度称为**主导测度**。对第12.1节的点$t_1, \ldots, t_n$，给$k < n$赋予质量$\frac{3}{\pi^2 k^2}$，给$t_n$赋予剩余质量，使$t_k$成立。那么对每个$n$，上确界小于$3.2$。

## 椭球体

::: proposition prop:gnc-ellipsoid (椭球体的$\gamma_2$) {lean="none: the lower bound rests on thm:gnc-upper"}
设 $a_1 \ge a_2 \ge \cdots \ge a_n > 0$ 和 $\mathcal{E} = \{ x \in \mathbb{R}^n : \sum_i x_i^2/a_i^2 \le 1 \}$。以通用常数 $c, C > 0$
$$ c \, \Big( \sum_{i=1}^n a_i^2 \Big)^{1/2} \le \gamma_2(\mathcal{E}, \lvert \cdot \rvert) \le C \, \Big( \sum_{i=1}^n a_i^2 \Big)^{1/2} . $$ {#eq:gnc-ellipsoid}
:::

::: proof
由柯西-施瓦茨不等式$\sup_{x \in \mathcal{E}} \langle g, x \rangle = \big( \sum_i a_i^2 g_i^2 \big)^{1/2}$。这个长度的平均值至多为$(\sum_i a_i^2)^{1/2}$。它至少等于均值向量的长度$a_i \mathbb{E} \lvert g_i \rvert$，即$\sqrt{2/\pi} \, (\sum_i a_i^2)^{1/2}$。现在使用@thm:gnc-majorizing。
:::

另一个不等式也可以不使用高斯变量直接证明（@exr:gnc-ellipsoid）。令 $a_i = 1/\sqrt i$。则 $\gamma_2$的阶为 $\sqrt{\log n}$，由 @exr:chn-ellipsoid可知熵积分至少为阶 $\log n$（@fig:gnc-ellipsoid）。

::: figure fig:gnc-ellipsoid {fig=p8-gnc-ellipsoid width=0.8}
椭球体的半轴为$1/\sqrt i$、$i \le n$，其中$n$从$10$到$10^6$。实线：样本的宽度$w(\mathcal{E})$。虚线：$(\sum_i a_i^2)^{1/2}$。点线：$0.147 \log n$，即第10章中熵积分的下界。每条曲线都除以其在$n = 10$处的值，因此只能比较增长趋势。
:::

## 随机符号的和

设$T \subseteq \ell^2$，设$\varepsilon_1, \varepsilon_2, \ldots$为独立的随机符号。过程$\sum_i \varepsilon_i t_i$、$t \in T$称为**伯努利过程**。我们写
$$ b(T) = \mathbb{E} \sup_{t \in T} \sum_i \varepsilon_i t_i , \qquad w(T) = \mathbb{E} \sup_{t \in T} \sum_i g_i t_i , $$
取有限子集上平均值的上确界，照例如此。有两个简单的上界。第一个是$b(T) \le \sup_{t \in T} \sum_i \lvert t_i \rvert$，因为每个符号的绝对值至多为$1$。第二个是
$$ b(T) \le \sqrt{\pi/2} \; w(T) . $$ {#eq:gnc-bernoulli-easy}
对于第二个上界，写$g_i = \varepsilon_i \lvert g_i \rvert$，并在上确界内对$\lvert g_i \rvert$取平均。对$\mathbb{R}^n$中$\ell^1$的单位球，第一个上界是精确的，即$b(T) = 1$，但$w(T)$的增长像$\sqrt{2 \log n}$。两个简单上界的组合总是足够吗？

::: theorem thm:gnc-bernoulli (贝多尔茨和拉塔拉) {lean="none: the proof is not in this volume"}
存在一个普遍常数$C$，具有如下性质：设$T \subseteq \ell^2$非空且$b(T) < \infty$，则存在集合$T_1, T_2 \subseteq \ell^2$，满足$T \subseteq T_1 + T_2$，且
$$ \sup_{t \in T_1} \sum_i \lvert t_i \rvert \le C \, b(T) , \qquad w(T_2) \le C \, b(T) . $$ {#eq:gnc-bernoulli}
:::

证明见[@bednorzlatala2014，定理1.1]。结合简单上界，该定理对每个集合$T$把$b(T)$确定到一个常数因子以内。@exr:gnc-bernoulli给出了简单的那一半，并把另一半归结为有限集。

## 随机子集

设$X$是有限集，$0 < p < 1$。随机集$X_p \subseteq X$以概率$p$独立地包含$X$中的每个点。对于满足$\lambda_i \ge 0$的权重$\lambda = (\lambda_i)_{i \in X}$，和式$\sum_{i \in X_p} \lambda_i$构成一个**选择过程**，其中每个$\lambda$对应族$\Lambda$中的一个变量。设
$$ M = \mathbb{E} \sup_{\lambda \in \Lambda} \sum_{i \in X_p} \lambda_i . $$
什么时候上确界可能远大于$M$？称$X$的子集族$\mathcal{F}$是$p$-*小*的，如果存在集合族$\mathcal{G}$，使得$\mathcal{F}$中的每个成员都包含$\mathcal{G}$中的某个成员，且
$$ \sum_{S \in \mathcal{G}} p^{\lvert S \rvert} \le \frac12 . $$ {#eq:gnc-small}
于是对$\mathcal{G}$用并集上界得到$\mathbb{P}(X_p \in \mathcal{F}) \le \frac12$。例如，令$\lvert X \rvert = N$，$L \ge 2e$，$k = \lceil LpN \rceil \ge 1$。至少含$k$个点的集合构成的族是$p$-小的：取$\mathcal{G}$为所有含$k$个点的集合，并用$\binom Nk p^k \le (eNp/k)^k \le (e/L)^k \le \frac12$。

::: theorem thm:gnc-selector (朴和潘) {lean="none: the proof is not in this volume"}
存在一个普遍常数$L > 0$，具有如下性质：设$X$是有限集，设$0 < p < 1$，且设$\Lambda$是满足$0 < M < \infty$的权重$\lambda_i \ge 0$的族。那么族
$$ \Big\{ S \subseteq X : \; \sup_{\lambda \in \Lambda} \sum_{i \in S} \lambda_i \ge L M \Big\} $$ {#eq:gnc-selector}
是$p$-小的。
:::

证明见[@parkpham2024b，定理1.2]。由马尔可夫不等式，$X_p$属于这个族的概率至多为$1/L$。该定理还说得更多：用并集上界可以证明它很小。

::: check chk:gnc-measures
1. 对$N$个两两距离为$a$的点，在均匀测度下计算@eq:gnc-measure中的积分。
2. 在@thm:gnc-bernoulli中，分别对$\ell^1$的单位球和$\mathbb{R}^n$中$\ell^2$的单位球求$T_1$和$T_2$。
:::
