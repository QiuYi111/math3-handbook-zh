---
title: 唯一性
---

一个模有多种表示，它们的Smith标准形可能不同。矩阵$(2)$和$\operatorname{diag}(1, 2)$都表示$\mathbb{Z}/2$。因此，命题@prop:snf-minors——即一个矩阵有唯一的Smith标准形——并不能说明一个模的不变因子是良定义的。我们需要模本身的不变量。秩来自挠子模，而初等因子来自在域$R/(p)$上的维数计数。

::: theorem thm:snf-uniqueness (不变量的唯一性)
设$M$是主理想整环$R$上的有限生成模。在@thm:snf-structure中，秩$s$和不变因子$d_1, \dots, d_t$（每项至多相差一个单位）由$M$确定。在@thm:snf-elementary中，初等因子由$M$确定，至多相差单位和顺序。因此，两个有限生成的$R$-模同构当且仅当它们有相同的秩和相同的不变因子。
:::

::: proof
设 $N = R^s \oplus T$与 $T = R/(d_1) \oplus \dots \oplus R/(d_t)$，且设 $M \cong N$。

秩。$(v, x)$属于$N$是一个挠元素，当且仅当$v = 0$。确实，若$r(v, x) = 0$且$r \neq 0$，则$rv = 0$属于$R^s$，所以$v = 0$，因为$R$是整环。反之，$d_t$消去每一个$x \in T$，且$d_t \neq 0$。因此$N_{\mathrm{tors}} = 0 \oplus T$，且$N / N_{\mathrm{tors}} \cong R^s$。同构将挠元素映为挠元素，所以$M_{\mathrm{tors}} \cong T$且$M / M_{\mathrm{tors}} \cong R^s$。由@thm:modh-rank知，$s$由$M$决定，且$T$在同构意义下确定。

初等因数。将$T = R/(q_1) \oplus \dots \oplus R/(q_l)$用素数幂$q_j$表示，由@prop:snf-crt-split得出。固定一个不可约元$p$和一个整数$k \geq 1$，并设
$$ V_k(T) = p^{k-1}T / p^k T . $$
元素$p$消去$V_k(T)$，所以$V_k(T)$是域$R/(p)$上的向量空间（@prop:ufd-pid-irreducible-maximal），且$(a + (p)) \cdot y = ay$。同构$T \to T'$把$p^j T$映到$p^j T'$上，对每个$j$都如此，因此它诱导出向量空间的同构$V_k(T) \to V_k(T')$。所以$c_k(p) = \dim V_k(T)$只依赖于$M$。

我们计算$c_k(p)$。由于$p^j(X \oplus Y) = p^j X \oplus p^j Y$，直和的$V_k$是各个$V_k$的直和，且维数相加。取一个直和项$X = R/(q)$。

- 若$q = p'^e$且$p'$不是$p$的相伴元，则$p$与$q$的最大公因式为$1$，且$sp + uq = 1$对某个$s, u \in R$成立。因此$p$在$X$上作用为一个可逆映射，对所有$j$都有$p^j X = X$，且$V_k(X) = 0$。
- 如果$q = p^e$和$k > e$，那么$p^{k-1}X = 0$和$V_k(X) = 0$。
- 若$q = p^e$且$k \leq e$，则$p^{k-1}X = (p^{k-1})/(p^e)$且$p^k X = (p^k)/(p^e)$，所以$V_k(X) \cong (p^{k-1})/(p^k)$。从$R$到$(p^{k-1})/(p^k)$上的映射$a \mapsto p^{k-1}a$的核是$(p)$，因为$R$是整环。所以$V_k(X) \cong R/(p)$，其维数为$1$。

所以$c_k(p)$是满足$q_j \sim p^e$的$j$的个数，其中$e \geq k$为某个数。与$p^e$相伴的初等因子的个数为$c_e(p) - c_{e+1}(p)$，它只依赖于$M$。

设$d_1 \mid \dots \mid d_t$是非单位，其初等因子为$q_j$。对每个$p$，$p$在$d_i$中的指数随$i$增大而不减。它的非零值就是$q_j$中$p$的幂的指数。由于$d_1$不是单位，有某个$p$整除$d_1$，从而整除每个$d_i$，且没有$p$含有超过$t$个【p】的幂。所以$d_i$由@thm:snf-elementary第2部分的规则从$q_j$给出，并且它们由$M$确定。
:::

这些数$c_k(p)$有一个图形表示。把$p$的幂的初等因子画成图中的各行，对$p^e$画一行$e$个格子，最长的在前。于是$c_k(p)$就是第$k$列的格子的数量，如@fig:snf-young所示。A3通过计算被$p^k$消去的元素个数证明了有限阿贝尔群（@thm:fab-uniqueness）的唯一性。这里的证明改为计算像，而不是核，并且在每个主理想整环上都成立。

::: figure fig:snf-young {fig=a4-snf-young width=0.7}
一个模的初等因子$p^3, p^2, p^2, p$用一个各行各含$3$、$2$、$2$和$1$个方框的图来表示。第$k$列有$c_k(p) = \dim p^{k-1}T / p^k T$个方框：$c_1 = 4$、$c_2 = 3$和$c_3 = 1$。行与列携带相同的信息。
:::

::: example ex:snf-not-isomorphic (区分不同的群)
1. 设$T = \mathbb{Z}/4 \oplus \mathbb{Z}/4$和$T' = \mathbb{Z}/2 \oplus \mathbb{Z}/8$，两者的阶都是$16$。取$p = 2$，则$T/2T \cong (\mathbb{Z}/2)^2$和$T'/2T' \cong (\mathbb{Z}/2)^2$，所以两者都有$c_1 = 2$。但是$2T/4T \cong (\mathbb{Z}/2)^2$，而$2T'/4T' \cong \mathbb{Z}/2$。因此$T$有$c_2 = 2$，$T'$有$c_2 = 1$，这两个群不同构。
2. 在$\mathbb{Q}[x]$上，设$T = \mathbb{Q}[x]/((x - 1)^2)$和$T' = \mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/(x - 1)$。两者在$\mathbb{Q}$上的维数都是$2$。取$p = x - 1$，则$T/pT$的维数为$1$，$T'/pT'$的维数为$2$。因此这两个模不同构。用A2的语言来说，若尔当块$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$与单位矩阵不相似。
:::

::: pitfall pit:snf-matrix-not-module (一个矩阵不是一个模。)
同一个模的两个表示矩阵不一定等价。它们的大小可能不同，对角元也可能相差单位元，如$(2)$和$\operatorname{diag}(1, 2)$那样。@thm:snf-uniqueness所说的是它们的Smith标准形：非零且非单位的对角元（每次至多相差一个单位），以及行数减去秩，对所有这样的矩阵都相同。
:::

::: check chk:snf-uniqueness
1. $\mathbb{Z}/6 \oplus \mathbb{Z}/4$和$\mathbb{Z}/12 \oplus \mathbb{Z}/2$是同构的吗？
2. 设 $T = \mathbb{Z}/8 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/3$。求 $c_1(2)$、$c_2(2)$、$c_3(2)$ 和 $c_1(3)$。
3. 证明$\mathbb{Z}/9 \oplus \mathbb{Z}/3$和$\mathbb{Z}/27$不同构，方法是比较$T/3T$。
:::
