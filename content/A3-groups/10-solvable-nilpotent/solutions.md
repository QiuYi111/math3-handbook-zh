---
title: 答案与解法
---

## 自我检测

::: answer chk:solv-solvable
1. 在$D_4$中，交换子群是$\{e, r^2\}$，它是阿贝尔群，因此导出序列为$D_4 \supseteq \{e, r^2\} \supseteq \{e\}$。在$\mathbb{Z}/2 \times S_3$中，交换子逐个坐标计算，因此交换子群是$\{0\} \times A_3$，导出序列的阶为$12, 3, 1$。
2. $A_4$是可解群，导出序列为$12, 4, 1$，且$\mathbb{Z}/5$是阿贝尔群，因此$A_4 \times \mathbb{Z}/5$是可解群（@cor:solv-product）。群$A_5 \times \mathbb{Z}/2$不可解，因为它包含$A_5$的一个副本，且$A_5' = A_5$。
3. 这是@prop:solv-derived-criterion。如果$G^{(i)} \subseteq G_i$，那么$G^{(i+1)} \subseteq G_i'$，且$G_i' \subseteq G_{i+1}$，因为$G_i/G_{i+1}$是阿贝尔群。
:::

::: answer chk:solv-closure
1. $S_4$可解，因此由@thm:solv-closure的第1部分可知，它的每个子群都可解。
2. 对于$n \geq 5$，$1, \dots, 5$的偶排列在$S_n$中构成$A_5$的一个副本。如果$S_n$可解，那么这个副本按第1部分也可解。
3. $75 = 5^2 \cdot 3$的形式为$p^2 q$，因此@cor:solv-pq适用。
:::

::: answer chk:solv-galois
1. 取 $p = 3$。它整除 $-6$ 和 $3$，它不能整除首项系数 1，且 $9$ 不能整除 $3$。
2. 导数$5x^4 - 6$在$x = \pm (6/5)^{1/4} \approx \pm 1.0466$处为零。该处的函数值约为$8.02 > 0$和$-2.02 < 0$。至于$x^5 - 4x + 2$，这个多项式有三个实根。
3. 伽罗瓦群是$S_4$的一个子群。由于$S_4$是可解的，因此它的每一个子群（@thm:solv-closure）也是可解的。
:::

::: answer chk:solv-nilpotent
1. 下中心序列是$D_4 \supseteq \{e, r^2\} \supseteq \{e\}$。上中心序列是$\{e\} \subseteq \{e, r^2\} \subseteq D_4$，因为$D_4/\{e, r^2\}$的阶为 4 且是阿贝尔群。
2. $\gamma_2 = S_4' = A_4$。子群$\gamma_3 = [S_4, A_4]$在$S_4$中正规，并且包含于$A_4$。它包含3-轮换$[(1\ 2), (1\ 2\ 3)]$，因此包含所有3-轮换（它们在$S_4$中共轭），所以$\gamma_3 = A_4$。该序列永远到不了$\{e\}$，因此$S_4$不是幂零群。
3. $16 = 2^4$，所以由@ex:solv-dihedral，$D_{16}$的幂零类是4。
:::

::: answer chk:solv-finite-nilpotent
1. 不是。对$S_3$的三个对换$\tau$，子群$\mathbb{Z}/4 \times \langle \tau \rangle$是三个不同的 Sylow 2-子群，所以它们都不正规。
2. 由@thm:solv-finite-nilpotent，$G \cong P_3 \times P_5$，其中$|P_3| = 9$且$|P_5| = 5$。两者都是阿贝尔群（@cor:act-order-p-squared），所以$G$是阿贝尔群。
3. 阶为 2 的$(1\ 2)$和阶为 3 的$(1\ 2\ 3)$。它们在$S_4$中的两个乘积是两个不同的对换$(1\ 3)$和$(2\ 3)$。
:::

::: answer chk:solv-outlook
1. $100 = 2^2 \cdot 5^2$由伯恩赛德覆盖，$105 = 3 \cdot 5 \cdot 7$由费特-汤普森覆盖，$225 = 3^2 \cdot 5^2$由两者共同覆盖。阶$120 = 2^3 \cdot 3 \cdot 5$没有被覆盖，而$S_5$具有这个阶且不可解。
2. 非阿贝尔单群不可解（@lem:solv-simple）。由费特-汤普森定理，其阶为偶数，由伯恩赛德定理，它至少有三个不同的素因子。
3. $60 = 2^2 \cdot 3 \cdot 5$是偶数且有3个不同的素因子，所以两个定理都不适用。
:::

## 练习题

::: solution exr:solv-derived-small
$S_3' = A_3$，因为$S_3/A_3$是阿贝尔群而$S_3$不是；又$A_3' = \{e\}$，阶为$6, 3, 1$。对于$D_4$和$Q_8$，交换子群是中心，阶为2：阶为$8, 2, 1$。这三个群的导出长度都是2。
:::

::: solution exr:solv-which-solvable
1. 可解，作为可解群的乘积（@cor:solv-product）。
2. 不可解：它包含$\{e\} \times A_5$，且$A_5$不可解。
3. 可解，所有二面体群都可解。
4. 可解：$\mathrm{GL}_2(\mathbb{F}_2)$的阶为6，且与$S_3$同构。
5. 不可解：$A_6$是单群且非阿贝尔，因此$A_6' = A_6$（@thm:solv-sn）。
:::

::: solution exr:solv-central-d4
见@chk:solv-nilpotent。下中心序列$D_4 \supseteq \{e, r^2\} \supseteq \{e\}$和上中心序列$\{e\} \subseteq \{e, r^2\} \subseteq D_4$使用同样的三个子群，幂零类为2。
:::

::: solution exr:solv-abelian-class
幂零类至多为1，当且仅当$\gamma_2 = G' = \{e\}$，即当$G$是阿贝尔群时。幂零类为0，当且仅当$\gamma_1 = G = \{e\}$，因此只有平凡群的幂零类为0。
:::

::: solution exr:solv-dihedral
由@ex:solv-dihedral之前的计算，$D_n$的每个交换子都是$r^2$的幂，且$[r, s] = r^2$。所以$D_n' = \langle r^2 \rangle$。当$n$为奇数时，$r^2$生成$\langle r \rangle$，且$|D_n'| = n$。当$n$为偶数时，$|D_n'| = n/2$。群$D_n'$是循环群，所以$D_n'' = \{e\}$。由于当$n \geq 3$时$D_n$不是阿贝尔群，$D_n' \neq \{e\}$，导出长度为2。
:::

::: solution exr:solv-p2q
1. $12 = 2^2 \cdot 3$、$18 = 3^2 \cdot 2$、$20 = 2^2 \cdot 5$和$45 = 3^2 \cdot 5$都具有形式$p^2 q$。
2. 在$\mathbb{Z}/12$中，每个子群都正规。在$D_6$中，Sylow 3-子群$\langle r^2 \rangle$正规，且有3个 Sylow 2-子群。在$A_4$中，Sylow 2-子群$V$正规，且有4个 Sylow 3-子群。
:::

::: solution exr:solv-s4-series
1. 对换的逆是它自身，所以$[(1\ 2), (1\ 3)] = ((1\ 2)(1\ 3))^2$。乘积$(1\ 2)(1\ 3)$是3-轮换，它的平方也是3-轮换。交换子的共轭仍是交换子，而且所有3-轮换在$S_4$中共轭，所以$S_4'$包含所有3-轮换。它们生成$A_4$（@prop:alt-three-cycles-generate），所以$A_4 \subseteq S_4'$。由于$S_4/A_4$是阿贝尔群，$S_4' \subseteq A_4$。
2. 两个偶排列的交换子是偶排列，且简单计算可得$[(1\ 2\ 3), (1\ 2\ 4)]$是两个不相交对换的乘积。由于$A_4/V$的阶为3且是阿贝尔群，$A_4' \subseteq V$。把@lem:solv-derived-normal用于由$S_4$中元素进行的共轭，可知$A_4'$在$S_4$中正规，因此它包含所有三个两个不相交对换的乘积。故$A_4' = V$。
:::

::: solution exr:solv-heisenberg-class
1. 由数学归纳法：$(na, nb + \binom{n}{2} ac, nc)(a, b, c) = ((n+1)a, (n+1)b + (\binom{n}{2} + n) ac, (n+1)c)$，以及$\binom{n}{2} + n = \binom{n+1}{2}$。
2. 当$n = p$为奇数时，$p$整除$\binom{p}{2} = p(p-1)/2$，所以对每个$x$都有$x^p = e$。
3. 在$H_2$中，$(1, 0, 1)^2 = (0, 1, 0) \neq e$，所以$(1, 0, 1)$的阶为4。阶为4的元素是$(1, b, 1)$，共有两个。一个阶为8、非交换、且恰好有两个阶为4的元素的群是$D_4$，因为$Q_8$有六个阶为4的元素。
:::

::: solution exr:solv-upper-d8
1. $r^j$与$s$可交换，当且仅当$r^{2j} = e$，即当$j = 0$或$j = 4$时。没有反射是中心元素，因为$r \, r^j s = r^{j+1} s$与$r^j s \, r = r^{j-1} s$不同。
2. $D_8/\{e, r^4\}$是一个阶为8的二面体群，其中心由$r^2$的像生成，因此$Z_2 = \langle r^2 \rangle$是阶为4的子群。商群$D_8/\langle r^2 \rangle$的阶为4，故是阿贝尔群，且$Z_3 = D_8$。
3. 下中心列是$D_8 \supseteq \langle r^2 \rangle \supseteq \langle r^4 \rangle \supseteq \{e\}$。两个列使用相同的子群，但顺序相反。
:::

::: solution exr:solv-generate-s5
1. 设$\tau = (a\ b)$。存在某个幂$\sigma^k$，其中$1 \leq k \leq 4$，将$a$映到$b$。由于5是质数，$\sigma^k$仍是5轮换。给各点编号，使得$\sigma^k = (1\ 2\ 3\ 4\ 5)$且$a = 1$，$b = 2$。
2. 由@exr:alt-two-generators，$(1\ 2)$和$(1\ 2\ 3\ 4\ 5)$生成$S_5$，且二者都在$\langle \sigma, \tau \rangle$中。
3. 将1映到3的$(1\ 2\ 3\ 4)$的幂只有$(1\ 3)(2\ 4)$，而它不是4轮换。第1步不成立，因为4不是质数。这两个置换生成以$1, 2, 3, 4$为顶点的正方形的二面体群，其阶为8。
:::

::: solution exr:solv-compute
1. 该群的阶为20，导出列是$20, 5, 1$，下中心列是$20, 5$，此后保持在阶5。它是可解群，但不是幂零群。
2. 这个群的阶为21，其导出级数$21, 7, 1$和下中央级数$21, 7$。它是可解群，但不是幂零群。
3. 程序给出阶60和导出列$60$，其中$G' = G$。该群是$A_5$，因为它由五个点上的偶置换组成，且阶为60。
:::

::: solution exr:solv-series-proof
1. $H \cap G_{i+1} = (H \cap G_i) \cap G_{i+1}$，且$G_{i+1}$在$G_i$中正规，因此它在$H \cap G_i$中也正规。映射$H \cap G_i \to G_i/G_{i+1}$，$x \mapsto x G_{i+1}$，是同态，其核为$H \cap G_{i+1}$。由第一同构定理，$(H \cap G_i)/(H \cap G_{i+1})$同构于它的像，而该像是某个阿贝尔群的子群。
2. $G_i N$是子群，因为$N$正规。对$g \in G_i$，有$g G_{i+1} N g^{-1} = G_{i+1} N$，且$N$中的元素都属于$G_{i+1}N$，所以$G_{i+1}N$在$G_i N$中正规。由对应定理和第三同构定理，$(G_i N/N)/(G_{i+1}N/N) \cong G_i N / G_{i+1} N$。映射$G_i \to G_i N/G_{i+1} N$，$g \mapsto g G_{i+1} N$，是满射，且其核包含$G_{i+1}$，所以该商群是$G_i/G_{i+1}$的商群，因而也是阿贝尔群。
:::

::: solution exr:solv-order-p-cubed
1. 由@prop:act-p-group-center得$Z(G) \neq \{e\}$，且$Z(G) \neq G$。若$|Z(G)| = p^2$，则$G/Z(G)$的阶为$p$，因而是循环群，且$G$会是阿贝尔群（@exr:hom-center-cyclic-quotient）。所以$|Z(G)| = p$。
2. $G/Z(G)$的阶为$p^2$，因此它是阿贝尔群（@cor:act-order-p-squared），且$G' \subseteq Z(G)$。由于$G$不是阿贝尔群，$G' \neq \{e\}$，所以$G' = Z(G)$。于是$\gamma_2 = Z(G)$且$\gamma_3 = [G, Z(G)] = \{e\}$，幂零类为2。
3. 在$D_4$和$Q_8$中，中心与换位子群是同一个2阶子群。在$H_p$中，二者都是$\{(0, b, 0)\}$，阶为$p$。
:::

::: solution exr:solv-maximal-normal
1. $M \subsetneq N_G(M)$，且没有子群严格位于$M$和$G$之间，所以$N_G(M) = G$。
2. 根据对应定理，$G/M$的子群是位于$M$与$G$之间的子群的像，因此$G/M$仅有两个子群。除单位元外的任一元素生成$G/M$，所以它是循环群，而具有恰好两个子群的循环群其阶为素数（@thm:cos-cyclic-subgroups）。
3. $\langle (1\ 2) \rangle$在$S_3$中的指数为3，因此它是极大的，且不是正规子群。
:::

::: solution exr:solv-every-order
记$|G| = p_1^{a_1} \cdots p_k^{a_k}$，记$d = p_1^{e_1} \cdots p_k^{e_k}$，其中$e_j \leq a_j$。由@prop:jh-p-group-series，Sylow 子群$P_j$有一个阶为$p_j^{e_j}$的子群$Q_j$。在@thm:solv-finite-nilpotent的同构$G \cong P_1 \times \dots \times P_k$下，$Q_1 \times \dots \times Q_k$是阶为$d$的子群。群$A_4$没有阶为 6 的子群（@prop:cos-a4-no-six）。
:::

::: solution exr:solv-below-sixty
1. 三个不同质数的乘积有$30 = 2 \cdot 3 \cdot 5$、$42 = 2 \cdot 3 \cdot 7$，接着是$66$及更大的数，还有$2^2 \cdot 3 \cdot 5 = 60$。所以阶为30和42。
2. $n_3$整除10且为$1 \bmod 3$，所以$n_3 \in \{1, 10\}$，且$n_5 \in \{1, 6\}$。若$n_3 = 10$且$n_5 = 6$，则$G$有$20$个阶为3的元素和$24$个阶为5的元素，超过30。因此某个Sylow子群$N$是正规的，其阶为3或5。那么$G/N$的阶为10或6，故它是可解群（@cor:solv-pq），且$G$是可解群（@thm:solv-closure）。
3. $n_7$整除6且为$1 \bmod 7$，所以$n_7 = 1$。阶为7的正规子群的商群阶为6，且$G$是可解群。
4. 少于60的阶数为1，是素数幂，是一个乘积$p^a q^b$，或是30或42。素数幂阶群是nilpotent的，因此是可解群。Burnside涵盖$p^a q^b$，第二和第三部分分别涵盖30和42。
:::

::: solution exr:solv-burnside-proof
1. $z$的中心化子包含$Q$，所以$z$的共轭类的大小$[G : C_G(z)]$整除$[G : Q] = p^a$。
2. 若该共轭类只有一个元素，则$z \in Z(G)$，从而$Z(G) \neq \{e\}$。要么$Z(G) \neq G$是除$\{e\}$和$G$外的非平凡真正规子群，要么$G$是阶不为质数的阿贝尔群。两种情形下$G$都不是单群。若该共轭类有$p^k > 1$个元素，则引理适用。
3. 对$|G|$归纳。若$a = 0$或$b = 0$，则$G$是$p$-群或$q$-群，因而是幂零群，从而是可解群。否则由第2部分知$G$不是单群，故它有一个既非$\{e\}$也非$G$的正规子群$N$。$N$与$G/N$的阶都是更小的$p^{a'} q^{b'}$形式，因此由归纳假设它们可解，再由@thm:solv-closure的第3部分知$G$也可解。
:::

::: solution exr:solv-hall
1. $A_4 \times \{0\}$的阶是12，$\langle (1\ 2\ 3) \rangle \times \mathbb{Z}/5$的阶是15，$V \times \mathbb{Z}/5$的阶是20。
2. 在三个陪集上的作用给出同态$A_5 \to S_3$。其核是正规子群。像至多有6个元素，所以核不是$\{e\}$。该作用是传递的，所以像不是平凡的，核也不是$A_5$。这与@thm:alt-a5-simple矛盾。
3. 一个阶为15的子群的指数是4，其在陪集上的作用给出$A_5 \to S_4$，其核的阶至少为$60/24 > 1$，像非平凡。霍尔定理需要可解群，而$A_5$不可解。
:::

::: solution exr:solv-twice-odd
1. 由柯西定理（@thm:act-cauchy），$G$中存在一个阶为 2 的元素 $t$。左乘以 $t$没有不动点，因为 $tx = x$得到 $t = e$，且其阶为 2。因此它将 $2m$个元素分成 $m$对 $\{x, tx\}$，并且它是 $m$个不相交的对换的乘积。
2. 由于$m$是奇数，$t$是一个奇置换。该作用的符号是一个同态$G \to \{\pm 1\}$，且是满射，其核是一个指数为2的正规子群，阶为$m$。
3. 核的阶为奇数$m$，因此由@thm:solv-feit-thompson知它可解。商群的阶为2。由@thm:solv-closure的第3部分，$G$可解。
:::
