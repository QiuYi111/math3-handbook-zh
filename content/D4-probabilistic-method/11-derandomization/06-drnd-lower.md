---
title: 样本空间的下界
---

多项式空间有$p^k$个点，当有$n$个变量时约为$n^k$。一个$k$-wise 独立的空间能小很多吗？线性代数给出了一个下界，由 Alon、Babai 和 Itai 发现[@alonbabaiitai1986]。

## 界限

::: theorem thm:drnd-sample-lower (k-wise 独立空间的大小) {lean="none: a linear algebra rank argument; the proof is long"}
设$k, n \ge 1$，$X_1, \dots, X_n$是有限概率空间上的$k$-wise 独立随机变量。假设没有哪个$X_j$在正概率点集$\Omega'$上为常数。则
$$ \lvert \Omega' \rvert \ge \sum_{i=0}^{\lfloor k/2 \rfloor} \binom{n}{i} . $$ {#eq:drnd-sample-lower}
:::

::: proof
设$V$为$\Omega'$上实函数的向量空间，内积为$\langle f, g \rangle = \mathbb{E}[fg] = \sum_{\omega \in \Omega'} \mathbb{P}(\{\omega\}) f(\omega) g(\omega)$。每个权重$\mathbb{P}(\{\omega\})$都为正，所以对所有$f \ne 0$，$\langle f, f \rangle > 0$，这是一个内积（@def:inner-product）。在一点处取1、其他处取0的$\lvert \Omega' \rvert$个函数张成$V$。由@thm:exchange，$V$中线性无关的函数族至多有$\lvert \Omega' \rvert$个成员。

对每个$j$，$X_j$在$\Omega'$上取两个不同的值，且两者的概率都为正。所以它的方差$\sigma_j^2$为正。令$\mu_j = \mathbb{E} X_j$，$W_j = (X_j - \mu_j)/\sigma_j$。则$\mathbb{E} W_j = 0$，$\mathbb{E} W_j^2 = 1$。对满足$\lvert S \rvert \le \lfloor k/2 \rfloor$的$S \subseteq [n]$，令$W_S = \prod_{j \in S} W_j$，其中$W_\emptyset = 1$。

取两个这样的集合 $S$ 和 $T$。然后
$$ W_S W_T = \prod_{j \in S \triangle T} W_j \prod_{j \in S \cap T} W_j^2 , $$
其中$S \triangle T$是恰好属于$S$和$T$之一的指标集合。对每个$j \in S \cup T$，变量$X_j$的个数至多为$k$，所以这些变量相互独立。每个因子只依赖于其中一个不同的变量，所以各因子相互独立（@prop:jd-functions-independent）。对每个因子各用一次@thm:expectation-product-independent，乘积的期望等于各期望的乘积。每个$W_j$的期望为0，每个$W_j^2$的期望为1。所以当$S = T$时$\langle W_S, W_T \rangle = 1$，否则为0。

因此，函数$W_S$构成一个标准正交族。由@thm:orthogonal-independent，它们线性无关。每个指标数不超过$\lfloor k/2 \rfloor$的集合对应一个这样的函数，而这些集合的个数等于@eq:drnd-sample-lower的右边。
:::

当$k$固定时，这个下界约为$n^{\lfloor k/2 \rfloor} / \lfloor k/2 \rfloor !$，所以搜索时间按$n$的幂增长，指数随$k$增大。小样本空间只对小$k$有用。当$k = n$时，下界至少为$2^{n-1}$。

## 这些构造有多接近？

当$k = 2$时，下界是$n + 1$，而@prop:drnd-pairwise-bits的空间当$n = 2^b - 1$时达到这个下界。对于更大的$k$，有$p^k$个点的多项式空间远未达到下界。Alon、Babai 和 Itai 用二元域上的码，在大小为$n^{\lfloor k/2 \rfloor}$量级的点集上构造了$k$-wise 独立的均匀比特[@alonbabaiitai1986]。所以指数$\lfloor k/2 \rfloor$是对的。图@fig:drnd-lower比较了$k = 4$时两种空间的大小。

::: figure fig:drnd-lower {fig=d4-drnd-lower width=1}
在对数尺度上，$n$个变量、$5 \le n \le 100$时，4元独立样本空间的大小。@thm:drnd-sample-lower的下界$1 + n + \binom{n}{2}$，与取最小素数$p \ge n$时的多项式空间大小$p^4$之间的对比。在$n = 100$时，该下界为$5051$，该空间有$101^4 = 104060401$个点。
:::

在@fig:drnd-lower中，$k = 4$时，下界按$n^2$增长，多项式空间按$n^4$增长。该定理对所有非常数随机变量都成立，不只是比特。

::: check chk:drnd-lower
1. @thm:drnd-sample-lower对$n = 7$和$k = 3$给出什么？$b = 3$时，@prop:drnd-pairwise-bits的空间有多少个点？
2. 证明中哪里用到了$X_j$不是常数这一条件？
3. 为什么证明用的是至多$k/2$个索引的集合上的乘积，而不是$k$个？
:::
