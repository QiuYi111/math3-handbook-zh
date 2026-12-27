---
title: 香农关于二元对称信道的定理
---

重复能使出错概率和速率同时变小。1948年，香农证明了这种权衡并非必然 [@shannon1948]。

::: theorem thm:chan-shannon-bsc (BSC上的香农定理) {lean="none: a random code with a concentration bound; Mathlib has no channel coding theorem and the proof is long"}
设$0 \le p < 1/2$和$0 < R < 1 - h(p)$，并设$\varepsilon > 0$。对所有充分大的$n$，存在长度为$n$、含$2^{\lceil Rn \rceil}$个码字的二元码$C$，以及具有下述性质的译码器：对于每个经交叉概率为$p$的二元对称信道发送的码字$c \in C$，译码器出错的概率小于$\varepsilon$。
:::

证明随机抽取码字，证明随机码平均意义上是好的，并保留其中好的部分。这就是D1中的概率方法。

::: proof
我们可以假设 $\varepsilon < 1/2$。由于 $h$是连续的且 $h(p) < 1 - R$，存在 $\gamma > 0$使得 $p + \gamma < 1/2$且 $h(p + \gamma) < 1 - R$。令 $\eta = 1 - R - h(p + \gamma) > 0$，$r = \lfloor (p + \gamma) n \rfloor$和 $k = \lceil Rn \rceil$。

*译码器。* 对于含$x_1, \dots, x_N$（长度为$n$的词）的列表，球形译码器若恰有一个索引满足$x_j \in B(y, r)$，则返回索引$j$，否则失败。当发送$x_i$而收到$y$时，译码器失败仅当$d(x_i, y) > r$，或对某个$j \ne i$有$x_j \in B(y, r)$。

*随机列表。* 设$N = 2^{k+1}$。从$\{0, 1\}^n$中独立均匀地抽取$x_1, \dots, x_N$，并抽取信道的噪声$z$。它们都在同一个乘积空间（@def:dp-product-space）上定义。固定一个索引$i$，发送$x_i$，并令$y = x_i + z$。权重$\operatorname{wt}(z)$的均值为$pn$，方差为$p(1 - p) n$。若$\operatorname{wt}(z) > r$，则$\operatorname{wt}(z) - pn > \gamma n$，因为$r + 1 > (p + \gamma) n$。由切比雪夫不等式（@thm:chebyshev-finite），
$$ \mathbb{P}(\operatorname{wt}(z) > r) \le \frac{p(1 - p) n}{\gamma^2 n^2} = \frac{p(1 - p)}{\gamma^2 n} . $$ {#eq:chan-shannon-cheb}
现设$j \ne i$。对每个固定的$x_i$和$z$，$2^n$个$x_j$值中恰有$V_2(n, r)$个落在$B(y, r)$内，且$x_j$在$x_i$和$z$之外均匀分布。所以$\mathbb{P}(x_j \in B(y, r)) = V_2(n, r)/2^n$。因为$r/n \le p + \gamma < 1/2$，由@thm:chan-ball-entropy和@prop:chan-entropy-increasing得$V_2(n, r) \le 2^{h(r/n) n} \le 2^{h(p + \gamma) n}$。设$X_i$为满足$x_j \in B(y, r)$的索引$j \ne i$的个数。由期望的线性性（@thm:linearity-expectation-finite），
$$ \mathbb{E}[X_i] \le N \, 2^{h(p + \gamma) n - n} \le 2^{Rn + 2 - (1 - h(p + \gamma)) n} = 4 \cdot 2^{-\eta n} , $$
由于 $k + 1 \le Rn + 2$。由马尔可夫不等式（@prop:dp-markov），得 $\mathbb{P}(X_i \ge 1) \le \mathbb{E}[X_i]$。

*平均码是好的。* 对于固定列表，设$P_i$为发送$x_i$时，球形译码器在噪声下的失败概率。上述两个界表明，$P_i$在随机列表上的均值至多为$p(1 - p)/(\gamma^2 n) + 4 \cdot 2^{-\eta n}$。取$n$充分大，使该均值小于$\varepsilon/2$。则$\bar{P} = \frac{1}{N} \sum_i P_i$的均值小于$\varepsilon/2$。随机变量的取值至多为它的均值（@prop:dp-first-moment），所以某个列表满足$\bar{P} < \varepsilon/2$。固定这个列表。

*删除较差的一半。* 由马尔可夫不等式，满足$P_i \ge \varepsilon$的索引所占比例至多为$\bar{P}/\varepsilon < 1/2$。所以至少$N/2 = 2^k$个索引满足$P_i < \varepsilon$。保留其中$2^k$个，令$C$为它们的词组成的集合。这些词互不相同。若$x_i = x_j$且$i \ne j$，则只要$\operatorname{wt}(z) \le r$，译码器就在$x_i$上失败，所以由@eq:chan-shannon-cheb得$P_i \ge 1 - \varepsilon/2 > \varepsilon$，而$i$未被保留。使用保留列表的球形译码器。删除词会去掉第二类失败中的索引$j$，不会新增。所以对每个保留的$i$，失败概率仍至多为$P_i < \varepsilon$。
:::

该码的速率至少为$R$，且对每一个码字，其错误概率都很小，而不仅是在平均意义上。

界限$1 - h(p)$无法越过。我们不加证明地陈述逆定理，其证明用到P5（信息论）中的互信息及Fano不等式。

::: proposition prop:chan-shannon-converse (逆命题表述为) {lean="none: Mathlib has no mutual information of random variables and no inequality of Fano"}
设$0 \le p \le 1/2$。设$C$是长度为$n$、含$2^{Rn}$个码字的二元码，其中$R > 0$，用于交叉概率为$p$的二元对称信道，配任意译码器，且各码字等可能。则该译码器失败的概率至少为
$$ 1 - \frac{1 - h(p)}{R} - \frac{1}{nR} . $$
:::

所以对固定的$R > 1 - h(p)$，失败概率随$n$增大而不趋于0。数$1 - h(p)$是二元对称信道的容量，其意义见P5。当$p = 0.01$时，它为$0.919$；当$p = 0.1$时，它为$0.531$。二元擦除信道的容量为$1 - p$（@exr:chan-shannon-bec）。

::: example ex:chan-hamming-family (汉明码与界限的比较)
对于每一个$r \ge 2$，第三章构建了一个长度为$n = 2^r - 1$、包含$2^{n - r}$个码字的汉明码。当两个或更多比特翻转时，它会出错，例如@ex:chan-fail-small所示。在$p = 0.01$处，长度为$r = 2, \dots, 7$的码的速率分别为$0.33$、$0.57$、$0.73$、$0.84$、$0.90$和$0.94$，其出错概率分别为$0.0003$、$0.002$、$0.010$、$0.038$、$0.13$和$0.36$。速率逐渐提高，但出错概率也相应增加。香农定理承诺存在长度足够大时，速率可达$0.9$、出错概率为$10^{-6}$的码。@fig:chan-shannon展示了这些码与该承诺之间的差距。
:::

::: figure fig:chan-shannon {fig=d5-chan-shannon width=1}
速率$R$与失败概率（对数尺度），二元对称信道，$p = 0.01$。长度为$1, 3, 5, 7$的重复码（圆圈）和长度为$3, 7, \dots, 127$的汉明码（圆点）。虚线是容量$0.919$：在其左侧，香农定理保证对任意大于0的失败概率，用足够大的长度都能做到；在其右侧，逆定理使长码的失败概率不趋于0。
:::

差距很大。香农码是含$2^k$个词的随机列表，所以编码器要存$n 2^k$位，译码器要把$y$与每个词比较。当$R = 1/2$、 $n = 200$时，就是$2^{100}$个词。有用的码需要结构。第2章从线性码讲起，线性码可用由$k n$位组成的矩阵描述；第4章证明，在速率与距离的权衡上，随机线性码与随机码一样好。本卷的第二部分和第四部分构造有快速译码器的码。

::: check chk:chan-shannon
1. 求$1 - h(p)$，取$p = 0.05$。速率为$0.8$的码能否在该信道上达到很小的失败概率？
2. 在证明中，为何随机列表有$2^{k+1}$个词而不是$2^k$个？
3. 证明中在哪里使用了$p + \gamma < 1/2$？
:::
