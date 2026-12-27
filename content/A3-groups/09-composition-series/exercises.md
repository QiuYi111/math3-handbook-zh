---
title: 练习
---

::: exercise exr:jh-cyclic-count {level=1}
写出$\mathbb{Z}/105$和$\mathbb{Z}/16$的一个合成列及其因子。每个群有多少个合成列？
:::

::: exercise exr:jh-which-series {level=1}
下列哪些链是合成列？对不是的，请说明原因。

1. $S_4 \supseteq A_4 \supseteq V \supseteq \{e\}$.
2. $S_4 \supseteq A_4 \supseteq V \supseteq \langle (1\ 2)(3\ 4) \rangle \supseteq \{e\}$.
3. $\mathbb{Z}/8 \supseteq \langle 4 \rangle \supseteq \{0\}$.
4. $\mathbb{Z}/6 \supseteq \langle 2 \rangle \supseteq \langle 2 \rangle \supseteq \{0\}$.
:::

::: exercise exr:jh-d6-series {level=1}
写出阶为12的二面体群$D_6$的一个合成列及其因子。再找出一个因子顺序不同的合成列。
:::

::: exercise exr:jh-q8-series {level=1}
求四元数群$Q_8$的合成因子。证明$Q_8$恰好有三个合成列。
:::

::: exercise exr:jh-pq-squared {level=2}
设$p$和$q$是不同的素数。求$\mathbb{Z}/p^2 q$的所有合成列，并验证它们彼此等价。
:::

::: exercise exr:jh-dihedral {level=2}
设$n \geq 3$。证明$D_n$的合成因子是$\mathbb{Z}/2$以及$\mathbb{Z}/n$的合成因子。求$D_{30}$的合成长度。
:::

::: exercise exr:jh-length-bound {level=2}
对有限群$G$，设$\Omega(|G|)$为$|G|$的素因子个数（计重数）。证明$G$的合成长度至多为$\Omega(|G|)$，并且取等号当且仅当每个合成因子都是素数阶循环群。
:::

::: exercise exr:jh-order-eight {level=2}
证明五个群$\mathbb{Z}/8$、$\mathbb{Z}/4 \times \mathbb{Z}/2$、$(\mathbb{Z}/2)^3$、$D_4$和$Q_8$都有相同的合成因子，并且其中没有两个是同构的。这说明了@thm:jh-jordan-holder的逆命题如何？
:::

::: exercise exr:jh-abelian-finite {level=2}
证明：一个阿贝尔群有合成列，当且仅当它是有限群。再推得$\mathbb{Z}$和$\mathbb{Q}$没有合成列。
:::

::: exercise exr:jh-series-compute {level=2 compute=true}
使用`series`包中的@alg:jh-maximal-normal。

1. 计算$D_4$、$A_4$以及带`AllComposition`的$\mathbb{Z}/2 \times \mathbb{Z}/6$的合成列数目。
2. 从$D_4$中指数为2的子群以及这些子群的指数为2的子群出发，手动解释$D_4$的计数。
3. 用`FactorOrders`打印$\mathbb{Z}/2 \times \mathbb{Z}/6$的每个合成列的因子阶，并验证每一个都是$2, 2, 3$的一个重新排列。
:::

::: exercise exr:jh-subgroup-series {level=3}
设$H$是有限群$G$的一个子群，设$G = G_0 \supseteq \dots \supseteq G_n = \{e\}$是$G$的一个合成列。

1. 证明：对每个$i$，$H \cap G_{i+1}$在$H \cap G_i$中都是正规的。
2. 证明：$(H \cap G_i)/(H \cap G_{i+1})$同构于$G_i / G_{i+1}$的一个子群。
3. 取$G = A_5$中的$H = A_4$。证明$H$的合成长度可以大于$G$的合成长度，尽管第2步中的因子是$G$的合成因子的子群。
:::

::: exercise exr:jh-quotient-series {level=3}
设$N$是有限群$G$的正规子群，设$G = G_0 \supseteq \dots \supseteq G_n = \{e\}$是$G$的一个合成列。证明子群$G_i N / N$构成$G/N$的一个次正规列，且它的每个因子要么是平凡的，要么同构于$G_i / G_{i+1}$。有多少个因子是平凡的？
:::

::: exercise exr:jh-p-group-orders {level=3}
设$G$是一个阶为$p^n$的群，其中$p$是素数，并设$0 \leq k \leq n$。

1. 证明$G$有一个阶为$p^k$的正规子群。
2. 证明：$G$的每个子群$H$都是$G$的某个次正规列中的一项，且该次正规列的每个因子的阶都是$p$。
:::

::: exercise exr:jh-direct-cancel {level=3}
设$G$、$H$和$K$是有限群，且$G \times K \cong H \times K$。证明$G$和$H$有相同的合成因子。然后证明其逆命题不成立：给出有相同合成因子的有限群$G$和$H$，使得$G \times \mathbb{Z}/2$和$H \times \mathbb{Z}/2$不同构。
:::

::: exercise exr:jh-two-maximal {level=3}
设$M$和$N$是有限群$G$的两个不同的极大正规子群。证明$G/M \cong N/(M \cap N)$，且$G/(M \cap N) \cong G/M \times G/N$。
:::

::: exercise exr:jh-chief-series {level=4 source=schreier1928}
群$G$的主列是$G$的正规子群的一条链$G = G_0 \supsetneq G_1 \supsetneq \dots \supsetneq G_n = \{e\}$，使得$G$的任意正规子群都不严格地位于$G_i$和$G_{i+1}$之间。

1. 证明：有限群有主列。
2. 证明：若@thm:jh-schreier的证明中所有$H_i$和$K_j$在$G$中都是正规的，则所有$H_{i,j}$和$K_{j,i}$也都是正规的。
3. 推得：有限群的任意两个主列长度相同，且因子在不计顺序的意义下同构。
4. 找出$S_4$的一个主列，并证明它的因子$V$不是单群。
:::

::: exercise exr:jh-zassenhaus-cyclic {level=4 source=zassenhaus1934}
在$\mathbb{Z}/n$中，存在一个每个阶为$d$且整除$n$的子群。记这个子群为$\langle d \rangle'$，使得$\langle a \rangle'$与$\langle b \rangle'$之和为$\langle \operatorname{lcm}(a, b) \rangle'$，其交集为$\langle \gcd(a, b) \rangle'$。

1. 设$A = \langle a \rangle'$、$A^* = \langle a^* \rangle'$、$B = \langle b \rangle'$和$B^* = \langle b^* \rangle'$，且$a^* \mid a$和$b^* \mid b$。证明@lem:jh-zassenhaus的两个商的阶分别为
$$ \frac{\operatorname{lcm}(a^*, \gcd(a, b))}{\operatorname{lcm}(a^*, \gcd(a, b^*))} \quad \text{and} \quad \frac{\operatorname{lcm}(b^*, \gcd(a, b))}{\operatorname{lcm}(b^*, \gcd(a^*, b))} . $$
2. 验证：对$n = 60$、$a = 60$、$a^* = 4$、$b = 30$和$b^* = 5$，这两个阶是否一致。
3. 通过比较每个素数的指数，证明一般情况下这两个阶一致。
:::

::: exercise exr:jh-refine-to-composition {level=4 source=holder1889}
设$G$是一个有限群。

1. 证明$G$的每个次正规列都可以细化为一个合成列。
2. 证明：不含重复项的$G$的次正规列，其长度至多等于$G$的合成长度。
3. 设$N$是$G$的正规子群。证明$G$的复合长度等于$N$与$G/N$的复合长度之和。
:::
