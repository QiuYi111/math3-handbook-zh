---
title: 答案与解法
---

## 自我检测

::: answer chk:jh-series
1. $\mathbb{Z}/30 \supseteq \langle 2 \rangle \supseteq \langle 6 \rangle \supseteq \{0\}$，阶依次为$30, 15, 5, 1$，因子为$\mathbb{Z}/2$、$\mathbb{Z}/3$、$\mathbb{Z}/5$。
2. 不对。最后一个因子$\langle r \rangle \cong \mathbb{Z}/4$不是单群，因为它含有阶为2的子群$\langle r^2 \rangle$。链$D_4 \supseteq \langle r \rangle \supseteq \langle r^2 \rangle \supseteq \{e\}$是合成列，有三个因子$\mathbb{Z}/2$。
3. $S_3$的正规子群是$\{e\}$、$A_3$和$S_3$，所以$A_3$是唯一的极大正规子群。由于$A_3 \cong \mathbb{Z}/3$是单群，$S_3 \supseteq A_3 \supseteq \{e\}$是唯一的合成列。
:::

::: answer chk:jh-theorem
1. $36 = 2^2 \cdot 3^2$，因此因子是$\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/3$。一个合成列以某种顺序把阶依次除以$2, 2, 3, 3$，共有$4!/(2! \, 2!) = 6$种顺序，所以有6个合成列。
2. $|G| = 2 \cdot 3 \cdot 2 = 12$。长度为2的合成列不可能存在，因为由@thm:jh-jordan-holder可知，$G$的每个合成列的长度都是3。
3. 如果$G$是单群，那么$G \supseteq \{e\}$是一个长度为1的合成列。如果$G$的合成长度为1，那么$G \supseteq \{e\}$是一个合成列，所以$G \cong G/\{e\}$是单群。
:::

::: answer chk:jh-refinement
1. 设$H$为阶数序列$12, 3, 1$，设$K$为阶数序列$12, 2, 1$。项$H_{i,j}$的阶数为$12, 6, 3, 1, 1$，其因子为$\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \{0\}$。项$K_{j,i}$的阶数为$12, 6, 2, 1, 1$，其因子为$\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2, \{0\}$。第一个序列中位置$(0, 1)$的因子$\mathbb{Z}/2$与第二个序列中位置$(1, 0)$的因子相同，位置$(1, 0)$的因子$\mathbb{Z}/3$与位置$(0, 1)$的因子相同。
2. 如同@prop:jh-z-no-series的证明，合成列的最后一项$G_{n-1}$是$\mathbb{Q}$的一个单群，且不同于$\{0\}$。取$x \neq 0$在其中。则$\langle 2x \rangle$是$G_{n-1}$的一个子群，且不同于$\{0\}$，它不包含$x$。因此$G_{n-1}$不是单群。
3. 由这些选择，$A^*(A \cap B) = A$，$A^*(A \cap B^*) = A \cap N$，$B^*(A \cap B) = NA$和$B^*(A^* \cap B) = N$。因此该引理说明$A \cap N$在$A$中正规，且$A/(A \cap N) \cong AN/N$，这就是第二同构定理。
:::

::: answer chk:jh-examples
1. $D_5$的因子为$\mathbb{Z}/2$和$\mathbb{Z}/5$。群$\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/3$的因子为$\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3$，依据@cor:jh-product-factors。
2. $72 = 2^3 \cdot 3^2$，因此有$5!/(3! \, 2!) = 10$个合成列。
3. $A_4 \times \mathbb{Z}/5$有因数$\mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/5$。$S_5 \times S_3$有因数$\mathbb{Z}/2, A_5, \mathbb{Z}/2, \mathbb{Z}/3$。
:::

::: answer chk:jh-simple
1. 具有恰好一个合成因子的群是单群，由@sec:jh-theorem中检验的第三个问题可知。
2. $S_5$的因子为$\mathbb{Z}/2$和$A_5$，且$\mathbb{Z}/6$的因子为$\mathbb{Z}/2$和$\mathbb{Z}/3$。所以$S_5 \times \mathbb{Z}/6$的因子为$\mathbb{Z}/2, A_5, \mathbb{Z}/2, \mathbb{Z}/3$。
3. $\mathbb{Z}/9$和$\mathbb{Z}/3 \times \mathbb{Z}/3$。只有第一个有阶为9的元素。
:::

## 练习题

::: solution exr:jh-cyclic-count
$\mathbb{Z}/105 \supseteq \langle 3 \rangle \supseteq \langle 15 \rangle \supseteq \{0\}$的阶为$105, 35, 7, 1$，其因子为$\mathbb{Z}/3, \mathbb{Z}/5, \mathbb{Z}/7$。由于$105 = 3 \cdot 5 \cdot 7$，共有$3! = 6$个合成列。群$\mathbb{Z}/16$对每个阶$16, 8, 4, 2, 1$都有一个子群，因此恰好有一个合成列，即$\mathbb{Z}/16 \supseteq \langle 2 \rangle \supseteq \langle 4 \rangle \supseteq \langle 8 \rangle \supseteq \{0\}$，含四个因子$\mathbb{Z}/2$。
:::

::: solution exr:jh-which-series
1. 不对。最后一个因子$V \cong \mathbb{Z}/2 \times \mathbb{Z}/2$并不简单。
2. 是的。因子为$\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$。
3. 不对。第一个因子$(\mathbb{Z}/8)/\langle 4 \rangle$的阶为4，因此不是单因子。
4. 不对。重复的项会产生一个平凡因子，而平凡群不是单群。
:::

::: solution exr:jh-d6-series
设$r$为6阶旋转。则$D_6 \supseteq \langle r \rangle \supseteq \langle r^2 \rangle \supseteq \{e\}$的阶为$12, 6, 3, 1$，其因子为$\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3$。序列$D_6 \supseteq \langle r \rangle \supseteq \langle r^3 \rangle \supseteq \{e\}$的阶为$12, 6, 2, 1$，其因子为$\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2$。
:::

::: solution exr:jh-q8-series
$Q_8$中唯一阶为2的元素是$-1$。因此每个合成列都以$\langle -1 \rangle \supseteq \{1\}$结束，且阶为4的项是$\langle i \rangle$、$\langle j \rangle$或$\langle k \rangle$。这些项的指数均为2，因此是正规子群，且包含$\langle -1 \rangle$，其指数亦为2。所以恰好有三个合成列，每个合成列有三个因子$\mathbb{Z}/2$。
:::

::: solution exr:jh-pq-squared
$\mathbb{Z}/p^2 q$对整除$p^2 q$的每个阶都有一个子群。合成列以某种顺序除以$p, p, q$得到阶，而阶有三种。这些序列的阶为
$$ p^2 q, \ pq, \ q, \ 1; \qquad p^2 q, \ pq, \ p, \ 1; \qquad p^2 q, \ p^2, \ p, \ 1 . $$
每个都有两个因子$\mathbb{Z}/p$和一个因子$\mathbb{Z}/q$，所以它们是等价的。
:::

::: solution exr:jh-dihedral
旋转构成一个指数为2的正规子群$\langle r \rangle \cong \mathbb{Z}/n$。由@prop:jh-normal-factors可知，$D_n$的因子是$\mathbb{Z}/n$的因子再加上$D_n / \langle r \rangle \cong \mathbb{Z}/2$。由于$30 = 2 \cdot 3 \cdot 5$，$D_{30}$的合成长度为$3 + 1 = 4$。
:::

::: solution exr:jh-length-bound
由拉格朗日定理，$|G|$是合成因子阶数的乘积，且每个阶数至少为2。阶数为$m$的因子为$|G|$贡献$\Omega(m) \geq 1$个素因子，因此长度至多为$\Omega(|G|)$。当且仅当每个因子的阶均为素数时取等号，而阶为素数的群是循环群。
:::

::: solution exr:jh-order-eight
每个群的阶为$2^3$，因此由@prop:jh-p-group-series可知各有三个因子$\mathbb{Z}/2$。由第8章可知，三个阿贝尔群互不同构。群$D_4$和$Q_8$不是阿贝尔群，而$D_4$有五个阶为2的元素，$Q_8$只有一个。因此合成因子不能确定群。
:::

::: solution exr:jh-abelian-finite
一个单阿贝尔群$S$是素数阶循环群。每个$S$的子群都是正规子群，因此$S = \langle g \rangle$对每个$g \neq e$成立。它不是无限群，因为$\langle g^2 \rangle$将是一个不同于$\{e\}$的真子群。循环群$\mathbb{Z}/n$只有在$n$为素数时才是单群。若阿贝尔群$G$有合成列，则每个因子都是阿贝尔单群，因此有限，且$|G|$是各因子阶的乘积。反之，由@prop:jh-existence可知，每个有限群都有合成列。群$\mathbb{Z}$和$\mathbb{Q}$是无限的阿贝尔群。
:::

::: solution exr:jh-series-compute
1. 数量分别为：7 个$D_4$，3 个$A_4$，9 个$\mathbb{Z}/2 \times \mathbb{Z}/6$。
2. $D_4$有三个指数为2的子群：$\langle r \rangle$以及两个克莱因四元群$\{e, r^2, s, r^2 s\}$和$\{e, r^2, rs, r^3 s\}$。每个都是正规的。循环群$\langle r \rangle$有一个指数为2的子群，而每个克莱因四元群有三个。因此共有$1 + 3 + 3 = 7$个合成列。
3. 每一合成列中因子的阶为$2, 2, 3$或$2, 3, 2$或$3, 2, 2$的顺序。
:::

::: solution exr:jh-subgroup-series
1. 对于$h \in H \cap G_i$和$x \in H \cap G_{i+1}$，元素$h x h^{-1}$属于$H$，且属于$G_{i+1}$，因为$G_{i+1}$在$G_i$中正规。
2. 将第二同构定理应用于$G_i$中的子群$H \cap G_i$和正规子群$G_{i+1}$。由于$(H \cap G_i) \cap G_{i+1} = H \cap G_{i+1}$，得到$(H \cap G_i)/(H \cap G_{i+1}) \cong (H \cap G_i) G_{i+1} / G_{i+1}$，它是$G_i / G_{i+1}$的一个子群。
3. $A_5$的合成长度为1，$A_4$的合成长度为3，其因子为$\mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$。单群$A_5$的子群$A_4$不是单群。
:::

::: solution exr:jh-quotient-series
映射$G_i \to G_i N / G_{i+1} N$，$g \mapsto g G_{i+1} N$，是满射，因为$G_i N = G_i (G_{i+1} N)$。这里$G_{i+1} N$在$G_i N$中正规，因为$G_i$和$N$都使其正规化。核包含$G_{i+1}$。所以$G_i N/G_{i+1} N$是单群$G_i/G_{i+1}$的商群，因此它要么是平凡群，要么与之同构。由第三同构定理，它同构于$(G_i N/N)/(G_{i+1} N/N)$。去掉重复项后得到$G/N$的一个合成列。因此非平凡因子的个数是$G/N$的合成长度，而由@prop:jh-normal-factors可知，平凡因子的个数是$N$的合成长度。
:::

::: solution exr:jh-p-group-orders
1. @prop:jh-p-group-series中的项$G_{n-k}$的阶为$p^k$，且在$G$中正规。
2. 在$H$之下，对$H$使用@prop:jh-p-group-series。在$H$之上，我们对$|G|$作归纳，证明：真子群$H$在某个子群$H'$中以指数$p$存在，且在其中正规。设$Z$为$G$的中心，它非平凡（@prop:act-p-group-center）。若$Z \not\subseteq H$，则$H$在$HZ$和$H \subsetneq HZ$中正规。取$HZ/H$的一个阶为$p$的子群及其原像。若$Z \subseteq H$，则对$H/Z$在$G/Z$中应用归纳，再由对应定理提升回来。重复此步，直到达到$G$。
:::

::: solution exr:jh-direct-cancel
由@cor:jh-product-factors可知，$G \times K$的因子是$G$和$K$的因子，而$H \times K$的因子是$H$和$K$的因子。由@thm:jh-jordan-holder可知，这两组列表相同，因此去掉$K$的因子后，$G$和$H$得到相同的列表。反之，取$G = \mathbb{Z}/4$和$H = \mathbb{Z}/2 \times \mathbb{Z}/2$。二者都有因子$\mathbb{Z}/2, \mathbb{Z}/2$，且$\mathbb{Z}/4 \times \mathbb{Z}/2$有一个阶为4的元素，而$(\mathbb{Z}/2)^3$没有。
:::

::: solution exr:jh-two-maximal
如同@thm:jh-jordan-holder的证明，$MN = G$，且第二同构定理给出$G/M = NM/M \cong N/(M \cap N)$。映射$G \to G/M \times G/N$，$g \mapsto (gM, gN)$，是同态，其核为$M \cap N$。它是满射：给定$(aM, bN)$，写成$a^{-1} b = mn$，其中$m \in M$和$n \in N$，并令$g = am = bn^{-1}$。则$gM = aM$和$gN = bN$。第一同构定理完成证明。
:::

::: solution exr:jh-chief-series
1. 若$G \neq \{e\}$，在$G$中取一个阶最大的正规子群$G_1 \neq G$。然后在$G$中取一个位于$G_1$内、不同于$G_1$且阶最大的正规子群$G_2$，并继续。阶数递减，因此该链到达$\{e\}$。
2. $G$的正规子群的乘积与交在$G$中正规。
3. 由第2部分，@thm:jh-schreier中两个主序列加细所得的群都是$G$的正规子群。如同@cor:jh-any-group的证明，用$G$的正规子群加细一个主序列只会重复项。去掉两边的平凡因子后，两个主序列的因子便相互匹配。
4. $S_4 \supsetneq A_4 \supsetneq V \supsetneq \{e\}$。$V$的三个阶为 2 的子群在$S_4$中彼此共轭，因此$S_4$没有真包含$V$且真包含于$\{e\}$的正规子群。严格介于$A_4$和$V$之间的子群，其阶必须是 4 的倍数，且整除 12，并且严格介于 4 和 12 之间；不存在这样的数。子群$A_4$在$S_4$中的指数为 2。因子$V \cong \mathbb{Z}/2 \times \mathbb{Z}/2$不是单群。
:::

::: solution exr:jh-zassenhaus-cyclic
1. 子群$A^*(A \cap B)$是阶为$a^*$和$\gcd(a, b)$的子群的和，因此它的阶为$\operatorname{lcm}(a^*, \gcd(a, b))$。其余三个子群也是类似地找到的。
2. 第一个商的阶是$\operatorname{lcm}(4, 30) / \operatorname{lcm}(4, 5) = 60/20 = 3$，第二个商的阶是$\operatorname{lcm}(5, 30)/\operatorname{lcm}(5, \gcd(4, 30)) = 30/10 = 3$。
3. 固定一个素数，设其在$a^*, a, b^*, b$中的指数分别为$\alpha^* \leq \alpha$和$\beta^* \leq \beta$。一阶的指数为$\max(\alpha^*, \min(\alpha, \beta)) - \max(\alpha^*, \min(\alpha, \beta^*))$。若$\min(\alpha, \beta) \leq \max(\alpha^*, \beta^*)$，则它等于$0$；否则等于$\min(\alpha, \beta) - \max(\alpha^*, \beta^*)$。二阶结果由对称性得到，因为公式$\max(0, \min(\alpha, \beta) - \max(\alpha^*, \beta^*))$在交换$\alpha$与$\beta$、以及$\alpha^*$与$\beta^*$时保持不变。
:::

::: solution exr:jh-refine-to-composition
1. 去掉重复项。对于每一步$G_i \supsetneq G_{i+1}$，群$G_i/G_{i+1}$由@prop:jh-existence得到合成列。它的项是$K/G_{i+1}$，对应$K$与$G_{i+1}$之间的子群$G_i$。第三同构定理表明，这些$K$给出单因子，如同@prop:jh-normal-factors的证明中那样。把它们放在$G_i$和$G_{i+1}$之间。
2. 把列加细为合成列，所得列的长度至少和原列一样长。由@thm:jh-jordan-holder，它的长度是$G$的合成长度。
3. 由@prop:jh-normal-factors，$G$的因子是$N$和$G/N$的因子，按重数计。把它们数出来。
:::
