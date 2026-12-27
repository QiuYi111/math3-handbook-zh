---
title: 练习
---

::: exercise exr:fld-arithmetic {level=1}
1. 在$\mathbb{F}_5$中，计算$3 + 4$、$3 \cdot 4$、$3 - 4$和$2^{-1}$，并求解$3x + 4 = 1$。
2. 写出$1, \dots, 6$在$\mathbb{F}_7$中的逆。
3. 计算$\mathbb{F}_7$中的$2^6$和$3^6$。
:::

::: exercise exr:fld-solve-f5 {level=1}
1. 在$\mathbb{F}_5$上求解$x + y + z = 0$、$x + 2y + 3z = 1$、$x + 3y + 4z = 2$。
2. 求 $x + y + z = 1$、$x + 2y = 0$在 $\mathbb{F}_3$上的所有解。共有多少个？
3. 分别在$\mathbb{Q}$、$\mathbb{F}_5$和$\mathbb{F}_7$上求解$2x + 3y = 1$、$4x + y = 3$。
:::

::: exercise exr:fld-plane-design {level=1}
设$q$为有限域$F$中的元素个数，考虑平面$F^2$。

1. 证明每条直线有$q$个点。
2. 证明$q + 1$条直线经过每个点。
3. 每一对点恰好位于一条直线上。验证$q = 3$：点的对数等于直线数量乘以每条直线上点的对数。
:::

::: exercise exr:fld-euclid-inverses {level=2}
1. 手算运行 @alg:fld-inverse-mod-p，求 17 模 101 的逆元。在每一步写出余数和系数 $s$。
2. 求 7 在 $\mathbb{F}_{31}$中的逆元。
3. 证明循环结构@alg:fld-inverse-mod-p在每一步都保持$r_i \equiv s_i a \pmod n$成立。
:::

::: exercise exr:fld-dim-hom {level=2}
1. 求$\dim \operatorname{Hom}(\mathbb{R}^2, \mathcal{P}_3)$和$\dim \operatorname{End}(\mathbb{R}^{2 \times 2})$。
2. 从$\mathbb{F}_2^2$到$\mathbb{F}_2^3$有多少个线性映射？
3. 在$\mathbb{F}_2^2$上的16个算子中，有多少个可逆？一般地，$\mathbb{F}_q^2$上可逆的算子有多少个？
:::

::: exercise exr:fld-q-sqrt2-field {level=2}
1. 求$3 + \sqrt{2}$在$\mathbb{Q}(\sqrt{2})$中的逆元。
2. 证明$1$、$\sqrt{2}$是$\mathbb{Q}(\sqrt{2})$关于$\mathbb{Q}$的基。
3. 设 $c = \sqrt[3]{2}$。证明形如 $a + bc$ 的数，其中 $a$ 为有理数，$b$，在乘法下不封闭：证明 $c^2$ 不具有这种形式。可利用 $c$ 是无理数这一事实。
:::

::: exercise exr:fld-rank-mod-p {level=2}
设 $A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{bmatrix}$。

1. 求 $\det A$ 以及 $A$ 在 $\mathbb{Q}$ 上的秩。
2. 对于哪些素数$p$，$A$在$\mathbb{F}_p$上的秩更小？求出该秩。
3. 一个整数矩阵在$\mathbb{F}_p$上的秩永远不会大于它在$\mathbb{Q}$上的秩。
:::

::: exercise exr:fld-gaussian-binomial {level=3}
写$\binom{n}{k}_q$表示数字@eq:fld-gaussian-binomial。

1. 证明$\binom{n}{k}_q = \binom{n}{n - k}_q$成立。
2. 设$H$是$x_n = 0$在$\mathbb{F}_q^n$中的子空间。按是否满足$W \subseteq H$，统计维度为$k$的子空间$W$，并证明$\binom{n}{k}_q = \binom{n - 1}{k}_q + q^{n - k}\binom{n - 1}{k - 1}_q$。
3. 求$\mathbb{F}_2^3$的所有维度的子空间总数。
:::

::: exercise exr:fld-r-over-q {level=3}
1. 证明 $1$、$\sqrt{2}$、$\sqrt{3}$在 $\mathbb{Q}$上线性无关。
2. 证明$\ln 2$与$\ln 3$在$\mathbb{Q}$上线性无关。
3. 证明数$\ln p$，当$p$为素数时，构成关于$\mathbb{Q}$的独立族，并再次得出$\mathbb{R}$对$\mathbb{Q}$是无限维的。
:::

::: exercise exr:fld-four-elements {level=3}
设 $\mathbb{F}_4 = \{0, 1, a, a + 1\}$，其中元素按向量法则在 $\mathbb{F}_2$ 上相加，以 $1$、$a$ 为基，乘法按通常规则及 $a^2 = a + 1$ 进行。

1. 写出乘法表，并求出每个非零元素的逆元。
2. $\mathbb{Z}/4\mathbb{Z}$不是域，尽管它也有4个元素。
3. 利用塔法则可知，一个含 8 个元素的域不包含任何含 4 个元素的域，一个含 16 个元素的域不包含任何含 8 个元素的域。
:::

::: exercise exr:fld-complements {level=3}
1. 设$U$是$V$的一个子空间。利用@thm:fld-basis-exists证明$U$有一个补子空间$W$，满足$V = U \oplus W$。
2. 证明：在$\mathbb{R}^2$中，过原点的一条直线有无穷多个补线。
3. 过原点的直线在$\mathbb{F}_2^2$中有多少个补集？在$\mathbb{F}_q^2$中有多少个补集？
:::

::: exercise exr:fld-hamel-cauchy {level=4 source=hamel1905}
一个函数$f \colon \mathbb{R} \to \mathbb{R}$是可加的，当且仅当$f(x + y) = f(x) + f(y)$对所有$x$、$y$成立。

1. 证明一个加法$f$对每个有理数$q$都有$f(qx) = qf(x)$，因此它是$\mathbb{Q}$-线性的。
2. 证明一个连续的加法$f$是$f(x) = cx$且具有$c = f(1)$。
3. 设$(h_i)_{i \in I}$为一个哈梅尔基，且$h_1 = 1$，设$f$为$\mathbb{Q}$-线性映射，满足$f(h_1) = 1$和$f(h_i) = 0$，对$i \neq 1$成立。证明$f$是可加的且不连续。
4. 证明：若一个加法函数在某一点连续，则它在所有点上都连续。由此可知，第3部分中的$f$在任何点都不连续。
:::

::: exercise exr:fld-dehn {level=4 source=aigner2018}
希尔伯特第三问题问的是：一个正四面体能否切成有限多个多面体小块，再拼成同体积的正方体。Max Dehn 在 1900 年证明答案是否定的。把以下两个事实当作已知。第一，正四面体的二面角$\theta = \arccos(1/3)$不是$\pi$的有理数倍。第二，设$f \colon \mathbb{R} \to \mathbb{Q}$是$\mathbb{Q}$-线性的，且$f(\pi) = 0$；对$P$的棱$e$求和，其中$\ell(e)$为棱长、$\theta_e$为二面角，令$D_f(P) = \sum_e \ell(e) f(\theta_e)$。那么对切成同样小块的两个多面体，$D_f$相同 [@aigner2018，第 10 章]。

1. 证明$\pi$与$\theta$在$\mathbb{Q}$上线性无关，并利用@thm:fld-basis-exists与@thm:fld-free-on-basis求出一个$\mathbb{Q}$-线性的$f$，使其包含$f(\pi) = 0$与$f(\theta) = 1$。
2. 求立方体的$D_f$。
3. 求边长为1的正四面体的$D_f$，并得出结论。
:::

::: exercise exr:fld-count-subspaces-f2 {level=2 compute=true}
使用`CountSubspaces`和`GaussianBinomial`中的`examples/A2/field`，列出$\mathbb{F}_2^n$在$n = 1, \dots, 6$维下的每一维子空间的数量。验证两者是否一致，并求出$\mathbb{F}_2^n$在每种$n$情况下的子空间总数。当$n$增大时，对$k = n/2$进行暴力搜索所需时间如何增长？
:::

::: exercise exr:fld-lean-zmod5 {level=1 lean=true}
在 Lean 中使用 Mathlib，`ZMod 5`是域$\mathbb{F}_5$，战术`decide`通过计算验证关于其有限多个元素的命题。用`decide`证明$3 \cdot 2 = 1$和$3 + 4 = 2$在`ZMod 5`中，每一个非零元素在`ZMod 5`中都有逆元，某些非零元素在`ZMod 4`中没有逆元，并且对`ZMod 5`中的每一个$a$，有$a^5 = a$。
:::

::: lean exr:fld-lean-zmod5
:::
