---
title: 数域中的单位根
---

有理数中有两个单位根，$1$和$-1$。域$\mathbb{Q}(i)$中有四个。克罗内克定理把数域$K$中的单位根刻画为 house 为$1$的整数。有了有限性定理，就能知道单位根不会很多。

::: proposition prop:nfld-roots-of-unity (数域中的单位根)
设$K$是一个次数为$n$的数域，$\mu_K$为$K$中所有单位根组成的集合。

1. $\mu_K$在乘法下是有限循环群。它的阶$w_K$是偶数。
2. 如果$K$含有本原$m$次单位根，则$m$整除$w_K$，$\varphi(m)$整除$n$。特别地，$\varphi(w_K)$整除$n$。
3. 如果$K$有实嵌入，则$\mu_K = \{1, -1\}$和$w_K = 2$。
:::

::: proof
1. 单位根的乘积和逆仍是单位根，所以$\mu_K$是一个群。单位根是代数整数，其共轭的绝对值为$1$。由@thm:nfld-bounded与$B = 1$可知集合$\mu_K$是有限的。域的乘法群的任何有限子群都是循环群（A3，@prop:fab-field-cyclic）。它含有$-1$，其阶为$2$，所以$w_K$是偶数。
2. 一个原始$m$次单位根是$\mu_K$中阶为$m$的元素，所以$m \mid w_K$。它生成$K$的一个子域，该子域在$\mathbb{Q}$上的次数为$\varphi(m)$（A5，@thm:cycl-irreducible）。由塔律可知，子域的次数整除$n$。$\mu_K$的一个生成元是一个原始$w_K$次单位根。由此就得到最后的结论。
3. 一个实嵌入是单射，并将$\mu_K$映射到实单位根。这些是$1$和$-1$。
:::

::: lean prop:nfld-roots-of-unity
:::

由第3部分可知，奇数次域仅含$\pm 1$，每个实闭域也是如此。第2部分界定了$w_K$，因为$\varphi(m)$随着$m$（@exr:nfld-roots-of-unity）趋于无穷大。其逆命题不成立：$\varphi(4) = 2$整除$\mathbb{Q}(\sqrt 2)$的次数，但该域不含阶为$4$的单位根。@exr:nfld-roots-of-unity以另一种方式证明了有限性，并给出了上界$w_K \leq 2n^2$。

::: example ex:nfld-quadratic-units (二次域)
设$K$为二次域，且设$m = w_K$。则$\varphi(m)$整除$2$，且$m$为偶数。满足$\varphi(m) \leq 2$的偶数$m$只有$2$、$4$和$6$。若$m = 4$，则$i \in K$，且$K = \mathbb{Q}(i)$。若$m = 6$，则$\zeta_6 = (1 + \sqrt{-3})/2$属于$K$，且$K = \mathbb{Q}(\sqrt{-3})$。所以
$$ w_K = \begin{cases} 4 & \text{for } K = \mathbb{Q}(i), \\ 6 & \text{for } K = \mathbb{Q}(\sqrt{-3}), \\ 2 & \text{for every other quadratic field.} \end{cases} $$ {#eq:nfld-w-quadratic}
:::

@fig:nfld-roots-of-unity展示了三种情形。

::: figure fig:nfld-roots-of-unity {fig=t2-nfld-roots-of-unity width=0.95}
$\mathbb{Q}(i)$、$\mathbb{Q}(\sqrt{-3})$和$\mathbb{Q}(\sqrt{-2})$中靠近$0$的整数，以及单位圆。圆上的四个、六个和两个整数就是这些域的单位根。
:::

在虚二次域中，$\alpha$的两个共轭数的绝对值相同。因此，单位根就是单位圆上的整数。观察格点就能找到它们。

::: example ex:nfld-cyclotomic-w (分圆域)
设$m \geq 1$，且$K = \mathbb{Q}(\zeta_m)$。则当$m$为偶数时，$w_K = m$；当$m$为奇数时，$w_K = 2m$。为看出这一点，令$M$为其中的这个数。它是偶数，且$K$包含原始$M$次单位根：当$m$为偶数时取$\zeta_m$，当$m$为奇数时取$-\zeta_m$。所以$M \mid w_K$。令$w_K = Mt$。由命题的第2部分，$\varphi(Mt)$整除$[K : \mathbb{Q}] = \varphi(m) = \varphi(M)$。当$t \geq 2$且$M$为偶数时，有$\varphi(Mt) > \varphi(M)$：若素数$p \mid t$满足$p \mid M$，则得到一个因子$p$；若奇素数$p \nmid M$满足相应条件，则得到一个因子$p - 1 \geq 2$。所以$t = 1$。
:::

所以$\mathbb{Q}(\zeta_5)$包含十个单位根，即$-\zeta_5$的各次幂。这也说明，对不同的偶数$m$和$m'$，$\mathbb{Q}(\zeta_m)$和$\mathbb{Q}(\zeta_{m'})$是不同的域。

单位根是$\mathcal{O}_K$中我们能完全描述的第一类可逆元素。在$\mathbb{Z}[\sqrt 2]$中还有更多：$1 + \sqrt 2$的逆元是$\sqrt 2 - 1$，且它的各次幂互不相同。第七章描述所有可逆元素，而$\mu_K$是其中有限的部分。

开篇提出的问题现在也有了答案。$\mathbb{Q}(\sqrt{-26})$中的代数整数是$a + b\sqrt{-26}$这种形式的数，它们构成一个环，可逆元是$\pm 1$。对$y^2 + 26 = x^3$来说，出问题的不是怎么选整数，而是唯一分解性。要修补这一点需要理想；在此之前，需要一种计算$\mathcal{O}_K$的方法。这是第二章的内容。

::: check chk:nfld-roots-of-unity
1. 在次数为$4$的域中，单位根的阶可能是多少？
2. $\mathbb{Q}(\sqrt[4]{-2})$是次数为$4$且包含$\sqrt{-2}$的域。它有多少个单位根？利用它既不包含$i$，也不包含$\sqrt{-3}$，也不包含$\zeta_5$这一点。
3. 求$K = \mathbb{Q}(\zeta_9)$的$w_K$。
:::
