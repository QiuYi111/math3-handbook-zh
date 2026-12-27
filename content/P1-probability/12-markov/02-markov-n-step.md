---
title: 长度为 n 的步
---

转移矩阵给出一步转移的分布。已知今天是晴天，三天后下雨的概率是多少？答案是所有从晴天到雨天、长度为3的路径的概率之和。本节将整理这类求和。

对$n \ge 0$，定义数$P^n(i, j)$为
$$ P^0(i, j) = \begin{cases} 1 & i = j , \\ 0 & i \ne j , \end{cases} \qquad P^{n+1}(i, j) = \sum_{k \in S} P^n(i, k) \, P(k, j) . $$ {#eq:markov-n-step}
所以$P^1 = P$。当$S$可数时，这些和是非负项级数。由归纳法可知它们至多为1，而且$P^n$的每一行之和为1：$\sum_j P^{n+1}(i, j) = \sum_k P^n(i, k) \sum_j P(k, j) = \sum_k P^n(i, k) = 1$。由于所有项都非负，两个求和可以交换顺序。所以$P^n$是转移矩阵。

展开递推关系，$P^n(i, j)$就变成对所有游走的求和：
$$ P^n(i, j) = \sum_{k_1, \dots, k_{n-1} \in S} P(i, k_1) P(k_1, k_2) \cdots P(k_{n-1}, j) . $$ {#eq:markov-paths}
每一项都是转移图中从$i$到$j$、长度为$n$的一条游走的权重。经过不存在的箭头的游走，权重为0。

::: theorem thm:chapman-kolmogorov (Chapman-Kolmogorov 方程)
设$(X_n)$是初始分布为$\mu$、转移矩阵为$P$的马尔可夫链。

1. 对所有满足$\mathbb{P}(X_m = i) > 0$的$m, n \ge 0$和状态$i, j$，都有$\mathbb{P}(X_{m+n} = j \mid X_m = i) = P^n(i, j)$。
2. $X_n$的定律是$\mu P^n$：$\mathbb{P}(X_n = j) = \sum_{i} \mu(i) P^n(i, j)$。
3. 对所有$m, n \ge 0$和状态$i, j$，
$$ P^{m+n}(i, j) = \sum_{k \in S} P^m(i, k) \, P^n(k, j) . $$ {#eq:markov-ck}
:::

::: proof
第2部分。事件$\{X_n = j\}$是所有$i, k_1, \dots, k_{n-1}$对应的事件$\{X_0 = i, X_1 = k_1, \dots, X_{n-1} = k_{n-1}, X_n = j\}$的不相交并。把@eq:markov-path中各事件的概率相加，再用@eq:markov-paths：
$$ \mathbb{P}(X_n = j) = \sum_i \mu(i) \sum_{k_1, \dots, k_{n-1}} P(i, k_1) \cdots P(k_{n-1}, j) = \sum_i \mu(i) P^n(i, j) . $$

第1部分。由@prop:markov-restart（取$A = \{X_m = i\}$），经过时间$m$后，链就是从$i$开始的链。对该链用第2部分的结论，其中$\mu$是集中在$i$的点质量，得到$\mathbb{P}(X_{m+n} = j \mid X_m = i) = \mathbb{P}_i(X_n = j) = P^n(i, j)$。

第3部分。对从$i$到$j$、长度为$m + n$的每条路径（见@eq:markov-paths），在第$m$步之后按状态$k$把它分开。固定$k$的路径对乘积的贡献是：前$m$步之和$P^m(i, k)$乘以后$n$步之和$P^n(k, j)$。
:::

::: lean thm:chapman-kolmogorov
:::

悉尼·查普曼在1928年为粒子运动写出了这种形式的方程，安德雷·柯尔莫哥洛夫在1931年把它作为他马尔可夫过程理论的基础。用文字说，@eq:markov-ck的意思是：要在$m + n$步内从$i$走到$j$，在时刻$m$得处在某个状态。

::: example ex:markov-weather-two (两天后)
在天气链中，将状态编号为：晴天 0，多云 1，下雨 2。$P^2$中晴天这一行是
$$ P^2(0, j) = \sum_k P(0, k) P(k, j) = 0.7 \, P(0, j) + 0.2 \, P(1, j) + 0.1 \, P(2, j) . $$
对于$j = 0, 1, 2$这是
$$ 0.49 + 0.06 + 0.02 = 0.57 , \qquad 0.14 + 0.08 + 0.03 = 0.25 , \qquad 0.07 + 0.06 + 0.05 = 0.18 . $$
晴天之后两天下雨的概率是0.18，而紧接着下一天下雨的概率是0.1。再乘一步，得到$P^3$的第$(0.510, 0.268, 0.222)$行，5步之后这一行是$(0.46848, 0.2794, 0.25212)$。@fig:n-step给出了这些分布。它们趋近于分布$\left(\frac{21}{46}, \frac{13}{46}, \frac{12}{46}\right) \approx (0.4565, 0.2826, 0.2609)$，到20步时与它精确到小数点后6位。第6、7节解释这个极限。
:::

::: figure fig:n-step {fig=p1-n-step width=1}
从晴天（第0天）开始，经过$n$天后天气的分布，对应$n = 1, 2, 5, 20$：$P^n$中晴天所在的行，其中S、C、R分别表示晴、多云、雨。横线标出分布$\frac{1}{46}(21, 13, 12)$。柱形向横线移动，到$n = 20$时最大差距小于$10^{-6}$。
:::

定理的第2部分给出了在计算机上计算$X_n$的分布的方法。不要构造$P^n$。把分布一步一步往前推：$\mu P^{n+1} = (\mu P^n) P$。每一步只需遍历一次矩阵。Go包中的方法`Forward`执行一步。

::: pitfall pit:markov-power-entry
元素$P^n(i, j)$不是幂$P(i, j)^n$。在天气链中，$P(0, 2)^2 = 0.01$，但$P^2(0, 2) = 0.18$。幂$P(i, j)^n$是一条路径的概率，即沿着箭头$i \to j$走的那条路径；它只在$i = j$时有意义，因为$P(i, i)^n$，即停留在$i$共$n$步的概率。元素$P^n(i, j)$则把所有路径相加。
:::

## 转移矩阵作为矩阵 {#sec:markov-matrix-link link=A1}

本节用到A1中的矩阵，本章其余部分不依赖它。对于有限状态空间$S = \{1, \dots, m\}$，数$P(i, j)$组成一个$m \times m$矩阵$P$。递推式@eq:markov-n-step就是矩阵乘积：$P^{n+1} = P^n P$，因此$P^n$是$P$的$n$次幂，且@eq:markov-ck就是公式$P^{m+n} = P^m P^n$。分布$\mu$是行向量，$X_n$的分布是行向量$\mu P^n$。

A1用列向量表示马尔可夫链：它的随机矩阵（@def:stochastic-matrix）各列之和为1，状态向量是列向量$\mathbf{x}_{n+1} = A \mathbf{x}_n$。这两种形式互为转置：$A = P^{\mathsf T}$。概率书用行向量，就像本书一样，因为路径是从左向右读的。

A1中的两个事实解释了@fig:n-step中的极限。第一，每个随机矩阵的特征值都是1（@thm:stochastic-eigenvalue）。用行向量形式时，全为1的向量$\mathbf{1}$满足$P \mathbf{1} = \mathbf{1}$，因为$P \mathbf{1}$的元素$i$就是行和$\sum_j P(i, j) = 1$。第二，如果$P$有特征向量基，那么幂$P^n$就是若干项$\lambda^n$乘以固定矩阵之和。天气矩阵的特征值是
$$ 1 , \qquad \lambda_2 = \frac{3 + \sqrt 3}{10} \approx 0.4732 , \qquad \lambda_3 = \frac{3 - \sqrt 3}{10} \approx 0.1268 . $$
因此$P^n$趋于特征值1那一部分对应的矩阵，误差按$0.4732^n$的速度衰减。极限矩阵的每一行都是左特征向量$\pi$，满足$\pi P = \pi$，且各元素之和为1。第6节不用矩阵就找到这个向量，第7节不用特征值就证明该极限。矩阵证明需要$P$的特征值；耦合证明适用于每个有限不可约非周期链。

::: check chk:markov-n-step
1. 在@ex:markov-three的链中，对$j = 1, 2, 3$计算$P^2(1, j)$。
2. 在天气链中，求$P^2(2, 0)$，即雨后两天出现晴天的概率。
3. 用@eq:markov-ck说明为什么对所有状态$i, j$都有$P^{2n}(i, i) \ge P^n(i, j) P^n(j, i)$。
:::
