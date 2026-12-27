---
title: 具有给定符号的数
---

在四变量定理的证明中，我们需要一个有理数$x$，使它在每个位置都有指定的符号，而与之配对的数则取固定值。局部域$\mathbb{Q}_v$指明了我们在$v$处希望出现的符号。是否存在一个$x$，能同时满足所有位置的要求？乘积公式构成一个障碍。事实证明，这是唯一的障碍。

::: theorem thm:lhmk-given-symbols (给定符号) {lean="none: the proof needs the product formula for the Hilbert symbol, which this library has not stated yet"}
设$a_1, \dots, a_m \in \mathbb{Q}^\times$，对每个$i = 1, \dots, m$和每个位置$v$，令$s_{i,v} \in \{1, -1\}$为一个符号。如果且仅如果以下三个条件成立，则存在一个$x \in \mathbb{Q}^\times$，使得
$$ (a_i, x)_v = s_{i,v} \qquad \text{for all } i \text{ and all } v $$ {#eq:lhmk-given-symbols}
如果且仅如果以下三个条件成立：

1. 除有限多个之外，几乎所有的符号$s_{i,v}$都是$1$；
2. 对每个$i$，有$\prod_v s_{i,v} = 1$；
3. 对每个位置$v$，存在一个$x_v \in \mathbb{Q}_v^\times$，使得对所有$i = 1, \dots, m$都有$(a_i, x_v)_v = s_{i,v}$。
:::

::: proof
如果$x$存在，则条件1和条件2就是乘积公式，而$x_v = x$说明了条件3。现在设三个条件都成立。

*计划。* 设$T$为带有某些符号$-1$的位置所成的集合。如果$T$中没有位置引起麻烦，那么我们取$T$中素数的乘积，再乘以一个额外的素数。我们用狄利克雷定理选择这个素数，使得$x$在困难的位置上是平方。乘积公式会处理这个新的素数。在一般情形下，弱逼近把问题归结到这种情形。

我们可以把每个$a_i$乘以一个平方，于是设所有$a_i$都是整数。设$S$为包含$\infty$、$2$以及所有整除某个$a_i$的素数的有限位置集。设$T$为满足以下条件的$v$所成的集合：对某个$i$，有$s_{i,v} = -1$。由条件1，它是有限的。

*情形1：$S$与$T$没有公共位置。* 那么$T$只由奇素数组成。我们令
$$ t = \prod_{\ell \in T} \ell , \qquad M = 8\prod_{\ell \in S,\ \ell \neq 2, \infty} \ell . $$
这些数没有公因数。由@thm:dzet-dirichlet可知，存在一个不在$S \cup T$中的素数$r \equiv t \pmod M$。我们断言$x = tr$包含所有给定的符号。

- *$S$中的位置。* 这里给定的符号都是$1$。当$x > 0$时，有$(a_i, x)_\infty = 1$。对于$S$中的素数，我们使用$x \equiv t^2 \pmod M$。于是$x \equiv 1 \pmod 8$，因为$t$是奇数，并且对于奇数$\ell \in S$，$x$模$\ell$是平方，模$0$不是平方。由@prop:padl-squares，$x$在$\mathbb{Q}_2$和$\mathbb{Q}_\ell$中都是平方，而这些位置上的符号都是$1$。
- *素数$\ell \notin S \cup T$、$\ell \neq r$。* 数$a_i$和$x$在$\ell$处都是单位，且$\ell$是奇数。所以$(a_i, x)_\ell = 1 = s_{i,\ell}$。
- *素数$\ell \in T$。* 这些数$a_i$在$\ell$处是单位，并且$v_\ell(x) = 1$。所以由@eq:lqfm-odd得$(a_i, x)_\ell = \left(\frac{a_i}\ell\right)$。条件3给出一个$x_\ell$，对所有$i$都有$s_{i,\ell} = (a_i, x_\ell)_\ell = \left(\frac{a_i}\ell\right)^{v_\ell(x_\ell)}$。对某个$i$，这等于$-1$，因为$\ell \in T$。所以$v_\ell(x_\ell)$是奇数，且对每个$i$，$s_{i,\ell} = \left(\frac{a_i}\ell\right) = (a_i, x)_\ell$。
- *素数$r$。* 在所有其他位置，我们已知@eq:lhmk-given-symbols。由乘积公式和条件2
$$ (a_i, x)_r = \prod_{v \neq r} (a_i, x)_v = \prod_{v \neq r} s_{i,v} = s_{i,r} . $$

*情形2：一般情形。* 对$v \in S$，从条件3中取$x_v$。平方数构成$\mathbb{Q}_v^\times$的一个开子群：对$v = \infty$，它们是正数；对$v = p$，$1 + 8p\mathbb{Z}_p$中的所有数都是平方，由@prop:padl-squares可知。所以$x_v\mathbb{Q}_v^{\times 2}$是开集，并且包含有理数。由@thm:labs-weak-approximation，存在一个$x' \in \mathbb{Q}^\times$，对所有$v \in S$都有$x'/x_v \in \mathbb{Q}_v^{\times 2}$。我们令
$$ s'_{i,v} = s_{i,v} \cdot (a_i, x')_v . $$
由乘积公式，这些符号满足条件1和条件2。取$x_vx'$，它们还满足条件3。对$v \in S$，有$(a_i, x')_v = (a_i, x_v)_v = s_{i,v}$，所以$s'_{i,v} = 1$。这就是情形1。于是存在一个$y \in \mathbb{Q}^\times$，对所有$i$和$v$，都有$(a_i, y)_v = s'_{i,v}$，并且$x = yx'$具有符号$s_{i,v}$。
:::

在情形1中，素数$r$是辅助因子。我们无法直接控制它的符号，但乘积公式使它们没有选择的余地。

::: example ex:lhmk-given-symbols (狄利克雷素数的作用)
设$m = 1$，$a_1 = 3$。我们寻找一个$x$，使得$(3, x)_v = -1$恰好对$v = 5$和$v = 7$成立。条件成立：有两个符号$-1$，且$3$模$5$和模$7$都不是平方。这里$S = \{\infty, 2, 3\}$和$T = \{5, 7\}$没有公共位置，$t = 35$，$M = 24$。

第一个想法是$x = 35$。但这样$(3, 35)_2 = -1$，$(3, 35)_3 = \left(\frac{35}3\right) = -1$。于是出现了两个符号为$-1$的新位置。证明中取一个素数$r \equiv 35 \equiv 11 \pmod{24}$。我们取$r = 11$，$x = 385$。现在$385 \equiv 1 \pmod{24}$，且$x$在$\mathbb{Q}_2$和$\mathbb{Q}_3$中都是平方。在$11$处，符号是$\left(\frac3{11}\right)$。它必须是$1$，事实上是$5^2 = 25 \equiv 3$。

所以$3X^2 + 385Y^2 = Z^2$在所有域$\mathbb{Q}_v$中都有非零零点，除了$\mathbb{Q}_5$和$\mathbb{Q}_7$。
:::

::: corollary cor:lhmk-even-sets (每种偶数集合都出现) {lean="none: the proof needs the theorem on given symbols, which this library has not stated yet"}
设 $B$ 是 $\mathbb{Q}$ 的一个有限处集，且元素个数为偶数。存在一个关于 $3$ 的形式，其在 $\mathbb{Q}$ 上的秩为 $\mathbb{Q}_v$，且在 $v \in B$ 处无零点，在所有其他 $v$ 处有零点。
:::

::: proof
对每个$v \in B$，选取$\mathbb{Q}_v^\times$中一个不是平方的元素。由弱逼近，如上一个证明那样，存在一个$a \in \mathbb{Q}^\times$，使它对每个$v \in B$在$\mathbb{Q}_v$中都不是平方。令$s_v = -1$对$v \in B$成立，$s_v = 1$对$v \notin B$成立。由于$B$有限且为偶数，定理的条件1和条件2对$m = 1$和$a_1 = a$成立。对$v \in B$，由@thm:lqfm-symbol存在一个$x_v$，使$(a, x_v)_v = -1$成立；或者当$v = \infty$时，由$a < 0$可知。对$v \notin B$，取$x_v = 1$。于是存在$x$，使$(a, x)_v = s_v$，且形式$\langle a, x, -1 \rangle$的坏位置恰为$B$。
:::

::: pitfall pit:lhmk-condition-three (两个条件可以同时成立，而第三个条件不成立。)
设$a_1 = 5$。我们希望$(5, x)_v = -1$恰好对$v = 11$和$v = 3$成立。条件1和条件2成立。但$5 \equiv 4^2 \pmod{11}$在$\mathbb{Q}_{11}$中是平方，所以对所有$x$，都有$(5, x)_{11} = 1$。当有多个数$a_i$时，也存在一些关系：如果$a_1a_2a_3$是平方，那么每个位置上的三个符号之积必须是$1$。
:::

::: check chk:lhmk-given-symbols
1. 找出一个$x$，使$(5, x)_v = -1$恰好对$v = 2$和$v = 3$成立。
2. 是否存在一个$x$，使得$(-1, x)_v = -1$恰好成立于$v = 3$和$v = \infty$？对于$v = 5$和$v = 7$呢？
3. 证明中在哪里使用了$T$是有限的？在哪里使用了$\ell \in T$是奇数？
:::
