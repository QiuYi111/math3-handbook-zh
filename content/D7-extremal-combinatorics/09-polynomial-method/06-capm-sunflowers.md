---
title: 立方体中的向日葵
---

## 恰好三个集合中的两个

在@sec:sunf-cube中，我们曾问：在$[n]$的子集中，最多能选出多少个而不含三瓣的太阳花？当时得到的界只比$2^n$略小。用切片秩得到的界，底数更小。

三个不同的集合$X, Y, Z$构成太阳花，当且仅当$X \cap Y = X \cap Z = Y \cap Z$（@def:kkc-sunflower）。换句话说，没有点恰好属于其中两个集合。事实上，若有点属于$X \cap Y$却不属于$Z$，则$X \cap Y \ne X \cap Z$。反过来，若没有点恰好属于其中两个集合，那么属于其中两个集合的点也属于第三个集合，于是三个两两交集都等于$X \cap Y \cap Z$。这个条件对每个点$i \in [n]$分别施加，而可以用一个多项式来检验。

我们把集合$X \subseteq [n]$写成向量$x \in \{0, 1\}^n$，其中$x_i = 1$当且仅当$i \in X$。数$x_i + y_i + z_i$统计的是包含$i$的集合的个数。因此，这个多项式
$$ T(x, y, z) = \prod_{i=1}^{n} \big( 2 - x_i - y_i - z_i \big) $$ {#eq:capm-sunflower-polynomial}
（系数为实数）为0，当且仅当有点恰好属于三个集合中的两个。

::: theorem thm:capm-naslund-sawin (Naslund 和 Sawin)
设$n \ge 1$，并设$\mathcal{F}$是$[n]$的、不含三瓣太阳花的子集族。则
$$ \lvert \mathcal{F} \rvert \le 3(n+1) \sum_{0 \le k \le n/3} \binom nk \le 3(n+1) \Big( \frac{3}{2^{2/3}} \Big)^n . $$
这里$\frac{3}{2^{2/3}} = 1.88988\ldots$，因此当$n \to \infty$时$\lvert \mathcal{F} \rvert \le (1.89 + o(1))^n$。
:::

思路是按集合的大小把$\mathcal{F}$分开。在同一大小的集合中，$T$是对角函数。

::: proof
*同一种大小。* 对$0 \le a \le n$，设$\mathcal{F}_a$为$\mathcal{F}$中含有$a$个点的集合。我们证明：对$X, Y, Z \in \mathcal{F}_a$，$T(x, y, z) \ne 0$当且仅当$X = Y = Z$。

若$X = Y = Z$，则@eq:capm-sunflower-polynomial中的每个因子都是2或$-1$。因此乘积不为0。现在设$T(x, y, z) \ne 0$。那么没有点恰好属于这三个集合中的两个。若它们互不相同，就会构成太阳花。所以其中有两个相等，不妨设$X = Y$。$X \setminus Z$中的一个点会恰好属于$X$和$Y$这两个集合。因此$X \subseteq Z$；又因为两个集合都含$a$个点，所以$X = Z$。

由@lem:capm-diagonal（在域$\mathbb{R}$上），$\mathcal{F}_a \times \mathcal{F}_a \times \mathcal{F}_a$上的函数$T$的切片秩为$\lvert \mathcal{F}_a \rvert$。多项式$T$的总次数为$n$，每个变量只出现在一个因子中，指数为1。由@lem:capm-low-degree，取$d = 1$和$D = n$，切片秩至多为$3N$。这里$N$统计的是1的个数至多为$\frac n3$的$\alpha \in \{0, 1\}^n$的个数。所以
$$ \lvert \mathcal{F}_a \rvert \le 3 \sum_{0 \le k \le n/3} \binom nk . $$ {#eq:capm-one-level}

*所有大小。* 一共有$n + 1$种大小$a = 0, 1, \dots, n$。对$a$求和@eq:capm-one-level，就得到第一个不等式。

*底数。* 对$0 < u \le 1$和$k \le \frac n3$，有$u^k \ge u^{n/3}$。所以
$$ u^{n/3} \sum_{0 \le k \le n/3} \binom nk \le \sum_{k=0}^{n} \binom nk u^k = (1 + u)^n . $$
我们除以$u^{n/3}$，并取$u = \frac 12$。和至多为$\big( 2^{1/3} \cdot \frac 32 \big)^n = \big( \frac{3}{2^{2/3}} \big)^n$。因子$3(n+1)$的$n$次根是$1 + o(1)$，由此得到最后的结论。
:::

选择$u = \frac 12$是最优的：$\log(1 + u) - \frac 13 \log u$的导数是$\frac{1}{1 + u} - \frac{1}{3u}$，当$u < \frac 12$时为负，当$u > \frac 12$时为正。该定理来自 E. Naslund 和 W. Sawin [@naslundsawin2017]。它对三瓣的情形证明了@sec:sunf-cube中 Erdős 和 Szemerédi 的猜想。

::: pitfall pit:capm-one-size (为什么要按大小分开)
在$[n]$的全部子集上，函数$T$不是对角的。取$X = Y = \emptyset$和$Z = \{1\}$。没有点恰好属于其中两个集合，且$T(x, y, z) = 1 \cdot 2^{n-1} \ne 0$。但这三个集合并不相等，它们也不是太阳花，因为只有两个集合不同。这种情况对所有的$X = Y \subsetneq Z$都会发生。两个大小相同而互不相同的集合做不到这一点。所以我们对每种大小单独使用引理，代价是因子$n + 1$。
:::

::: example ex:capm-cube-numbers (从哪个$n$开始，界限比$2^n$更好？)
当$n = 10$时，界为$3 \cdot 11 \cdot (1 + 10 + 45 + 120) = 5808$，超过$2^{10} = 1024$。当$n = 60$时，它仍是$1.23 \cdot 2^{60}$。第一个使它小于$2^n$的$n$是$n = 56$。当$n = 59$、$61$、$62$以及所有$n \ge 64$时，它更小。程序检查了$n \le 110$，确认$n = 63$是最后一个例外。当$n \ge 102$时，可由闭式推出：$3(n+1) \big( \frac{3}{2^{5/3}} \big)^n < 1$对$n = 102$成立，且从那里起左边递减。当$n = 100$时，界为$0.132 \cdot 2^{100}$；当$n = 200$时，它小于$0.0006 \cdot 2^{200}$。

@cor:sunf-cube-log这一$r = 3$的上界对$n \le 16128$说明不了什么。从下界看，我们有由大约$1.442^n$个@ex:sunf-cube-lower构成的族。因此三瓣的情形同样存在巨大的差距。
:::

## 花瓣数超过三个

为什么不是四瓣？如果四个不同的集合中有某个点恰好位于其中两个或三个集合中，它们就不是向日葵。在这两种情况下多项式都必须为0，因此对于每个点$i$，都需要一个二次因子，例如$(2 - s_i)(3 - s_i)$中的$s_i = w_i + x_i + y_i + z_i$。总次数为$2n$。于是它的四个部分中，有一个的次数至多为$\frac{2n}{4} = \frac n2$。但全部$2^n$个不含平方项的单项式中，至少有一半次数至多为$\frac n2$。因此得到的下界至少是$4 \cdot 2^{n-1}$，什么也说明不了。对于$r \ge 5$瓣，因子需要的次数是$r - 2$，所占比例为$\frac{r-2}{r} n$，这甚至更大。这里需要别的思路。@sec:sunf-cube提到了一篇2026年的预印本，它声称已经找到了这样的思路。

::: check chk:capm-sunflowers
1. 计算$T(x, y, z)$在$n = 3$以及集合$\{1\}$、$\{2\}$、$\{3\}$处的值，然后计算它在$\{1, 2\}$、$\{1, 3\}$、$\{2, 3\}$处的值。哪一个三元组是向日葵？
2. 设$\mathcal{F}$中所有集合的大小都相同。那么上界中可以去掉哪个因子？
3. 证明中能否用域$\mathbb{F}_2$或$\mathbb{F}_3$代替$\mathbb{R}$？
:::
