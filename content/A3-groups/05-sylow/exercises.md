---
title: 练习
---

::: exercise exr:syl-small-groups {level=1}
对每个群，找出其阶的每个素因子对应的所有Sylow子群，并验证@thm:syl-third。

1. $S_3$.
2. $D_5$.
3. $\mathbb{Z}/12$.
:::

::: exercise exr:syl-admissible-orders {level=1}
对每个整除阶的素数$p$，列出@thm:syl-third允许的$n_p$的值。指出哪些Sylow子群必须是正规的。

1. 一个阶为20的群。
2. 一个阶为42的群。
3. 一个阶为63的群。
4. 一个阶为100的群。
:::

::: exercise exr:syl-gl2-f2 {level=1}
群$\mathrm{GL}_2(\mathbb{F}_2)$的阶为6。以矩阵集合的形式，求出它的Sylow 2-子群和Sylow 3-子群。其中哪一个等于$U_2(\mathbb{F}_2)$？
:::

::: exercise exr:syl-order-45 {level=1}
设$G$是阶为45的群。证明$n_3 = n_5 = 1$，因此两个Sylow子群都是正规的。
:::

::: exercise exr:syl-pq-examples {level=2}
1. 证明：每个阶为 15、33 或 35 的群都是循环群。
2. 找出@prop:syl-order-pq-cyclic的证明在阶为21时失效的地方。
3. 对于哪些素数 $q$，阶为 $3q$ 的每个群都是循环群？
:::

::: exercise exr:syl-not-simple-orders {level=2}
证明阶为20、80或105的群都不是单群。对阶80，在$n_5 > 1$时数5阶元素。对阶105，数5阶元素和7阶元素。
:::

::: exercise exr:syl-units {level=2}
求$U(13)$和$U(28)$的 Sylow 子群，两者阶均为 12。证明其中一个的 Sylow 2-子群是循环群，另一个的 Sylow 2-子群不是循环群。
:::

::: exercise exr:syl-gl2-f3 {level=2}
设$G = \mathrm{GL}_2(\mathbb{F}_3)$，阶为 48。

1. 列出Sylow 3-子群$U_2(\mathbb{F}_3)$的元素，以及它被$\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$共轭得到的子群的元素。
2. 使用$n_3 = 4$来计算$G$中阶为3的元素个数。
3. @thm:syl-third允许$n_2$的哪些值？该值是3；检验它是被允许的。
:::

::: exercise exr:syl-dihedral {level=2}
1. 设$n$为奇数，$p$是整除$n$的奇素数。证明$D_n$的Sylow $p$-子群是正规的，且$D_n$有$n$个Sylow 2-子群。
2. 求阶为12的群$D_6$的Sylow 2-子群。证明共有三个，并给出其中一个的正规化子。
:::

::: exercise exr:syl-compute {level=2 compute=true}
使用包 `examples/A3/sylow/`。

1. 对每个阶$n < 1000$和每个整除$n$的素数$p$，列出@thm:syl-third允许的$n_p$的值。1000以下的哪些阶具有最多的$n_2$允许值？
2. 用上限999运行@alg:syl-sieve。它留下多少个阶？检验60、168、360、504和660是否在其中。这些是1000以下非循环单群的阶。
:::

::: exercise exr:syl-binomial-proof {level=3}
本题给出@lem:syl-binomial-mod-p的第二个证明，其中$n = p^k m$且$p \nmid m$。

1. 证明 $\binom{n}{p^k} = m \prod_{i=1}^{p^k - 1} \frac{n - i}{p^k - i}$。
2. 设$1 \leq i < p^k$，并设$p^v$是整除$i$的$p$的最大幂。证明$p^v$也是整除$n - i$和$p^k - i$的$p$的最大幂。
3. 证明消去$p^v$后，关于$i$的因子的分子和分母模$p$同余，且都不是$p$的倍数。
4. 得出 $\binom{n}{p^k} \equiv m \pmod p$。
:::

::: exercise exr:syl-normalizer-overgroup {level=3}
设$P$是有限群$G$的Sylow $p$-子群，$H$是满足$N_G(P) \subseteq H$的子群。证明$N_G(H) = H$。对$N_G(H)$中的$H$应用Frattini引理。推出@prop:syl-normalizer-self作为一个特例。
:::

::: exercise exr:syl-p-subgroup-normalizer {level=3}
设$P$是$G$的Sylow $p$-子群，$Q$是满足$Q \subseteq N_G(P)$的$p$-子群。

1. 证明$QP$是$G$的子群，且它的阶是$p$的幂。使用@prop:cos-product-formula。
2. 得出 $Q \subseteq P$。
3. 利用第2部分，给出$n_p \equiv 1 \pmod p$的另一个证明：在$P$通过共轭作用于$\operatorname{Syl}_p(G)$中，不使用@thm:syl-second证明$P$是唯一的不动点。
:::

::: exercise exr:syl-p2q {level=3}
设$p$和$q$为不同的质数。证明阶为$p^2 q$的群不是单群。

1. 若 $p > q$，则证明 $n_p = 1$。
2. 若$p < q$且$n_q > 1$，证明$n_q = p^2$，且$q$整除$p + 1$。推出$p = 2$和$q = 3$。
3. 最后用@prop:syl-not-simple的证明中的情形1完成证明。
:::

::: exercise exr:syl-a5-counts {level=3}
设$G$是一个阶为 60 的单群。

1. 证明 $n_5 = 6$，并计算阶为 5 的元素个数。
2. 证明 $n_3 = 10$。对 Sylow 3-子群的作用，可以排除 $n_3 = 4$，方法与 @prop:syl-not-simple 证明中的第 3 种情形相同。
3. 用同样的方法证明$n_2 \neq 3$。并验证$A_5$有$n_5 = 6$和$n_3 = 10$。
:::

::: exercise exr:syl-order-132 {level=3}
证明不存在阶为$132 = 4 \cdot 3 \cdot 11$的单群。假设它是单群，再数出阶为 11 和阶为 3 的元素。
:::

::: exercise exr:syl-sylow-1872 {level=4 source=sylow1872}
Sylow 提出的定理针对置换群，也就是有限集合上的排列群。他证明了：这样的阶为$p^k m$、且满足$p \nmid m$的群，有阶为$p^k$的子群；对某个$j \geq 0$，这样的子群共有$1 + jp$个，并且它们彼此共轭。

1. 用凯莱定理（@thm:act-cayley）说明：关于置换群的这三个结论，对每个有限群也都成立。
2. 设 $p$ 为素数。求 $S_p$ 的 Sylow $p$-子群的个数。用 @thm:syl-third 证明威尔逊定理 $(p - 1)! \equiv -1 \pmod p$。
3. 证明：$(p^2)!$ 中 $p$ 的最高幂次是 $p^{p+1}$。
4. 把 $\{1, \dots, p^2\}$ 分成 $p$ 个块，每块有 $p$ 个连续整数。设 $c_i$ 为把第 $i$ 块送到下一块（循环）的 $p$-循环置换，并设 $t$ 为置换 $x \mapsto x + p$，其中所有数都在 $\{1, \dots, p^2\}$ 中模 $p^2$ 计算。证明：由 $c_1, \dots, c_p$ 和 $t$ 生成的群是 $S_{p^2}$ 的一个 Sylow $p$-子群。
:::

::: exercise exr:syl-wielandt-general {level=4 source=wielandt1959}
@thm:syl-first的证明归功于维兰特。本题将证明推广。设 $|G| = p^k m$，其中 $p \nmid m$，并设 $0 \leq j \leq k$。

1. 设 $n = p^k m$。证明 $\binom{n}{p^j} = p^{k-j} m \binom{n - 1}{p^j - 1}$，且 $p$ 不能整除 $\binom{n - 1}{p^j - 1}$。对 $\binom{n-1}{p^j - 1} = \prod_{i=1}^{p^j - 1} \frac{n - i}{i}$ 使用 @exr:syl-binomial-proof 的第 2 部分。
2. 让 $G$ 通过左乘作用在它的 $p^j$ 元子集上。证明：存在某个轨道，其大小不能被 $p^{k-j+1}$ 整除。
3. 证明：在这样的轨道中，一个子集的稳定化子的阶为$p^j$。因此，对每个 $j \leq k$，$G$ 都有阶为$p^j$的子群。
4. 用另一个方法证明：阶为 $p^k$ 的群有阶为 $p^j$ 的子群。方法是对指数作归纳，并用 @prop:act-p-group-center 和柯西定理。
:::
