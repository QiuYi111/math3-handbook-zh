---
title: 答案与解法
---

## 自我检测

::: answer chk:crd-cardinals
1. 基数是$7$和$\omega$。序数$\omega + 7$、$\omega \cdot 2$和$\omega^\omega$是可数的，并且大于$\omega$，因此每个序数都与较小的序数$\omega$等势。
2. $|\omega^2 + 3| = \aleph_0$，因为$\omega^2 + 3$是可数且无限的。$|\{0, 2, 4, 6\}| = 4$。
3. $\omega \cdot 2$的元素是$n$和$\omega + n$，其中$n < \omega$。把$n$映到$2n$，把$\omega + n$映到$2n + 1$。
:::

::: answer chk:crd-hartogs
1. $h(\{a, b, c\}) = 4$，因为$0, 1, 2, 3$是单射，而$4$不是。集合$\omega + 5$是可数的，所以能单射到它的序数都是可数的，并且$h(\omega + 5) = \omega_1$。
2. 它是一个序数集合，且向下封闭，因此是传递的。一个由序数构成的传递集是序数，由@def:wo-ordinal可知。
3. 否：$\omega_\omega$是$\omega_n$的上确界，并且每个$\omega_n$都有一个后继基数$\omega_{n + 1} < \omega_\omega$。是：它是无限基数，因此由@prop:crd-initial-limit是极限序数。
:::

::: answer chk:crd-arithmetic
1. $3 + 4 = 7$，以及$3 \cdot \aleph_0 = \aleph_0$，因为$\aleph_0 \le 3 \cdot \aleph_0 \le \aleph_0 \cdot \aleph_0 = \aleph_0$。同样地，$\aleph_0 + \aleph_1 = \aleph_1$可由下一节的@prop:crd-max推出。
2. 对于$(2, 3)$，$d = 5$，它的位置是$15 + 3 = 18$。对于$z = 12$，满足$d(d + 1)/2 \le 12$的最大$d$是$d = 4$，因为$10$，所以$y = 2$，$x = 2$，这一对是$(2, 2)$。
3. $\alpha = \omega$。序数和是$\omega + 1 \ne \omega$，而基数和是$\aleph_0 + 1 = \aleph_0 = \omega$。
:::

::: answer chk:crd-hessenberg
1. $(0, 0)$, $(0, 1)$, $(1, 0)$, $(1, 1)$, $(0, 2)$, $(1, 2)$, $(2, 0)$, $(2, 1)$, $(2, 2)$, $(0, 3)$.
2. $m = \lfloor \sqrt{30} \rfloor = 5$和$r = 30 - 25 = 5$。由于$r \ge m$，这一对是$(5, r - m) = (5, 0)$。
3. $\aleph_0 \cdot \aleph_1 = \aleph_1$，所以第一个和是 $\aleph_2 + \aleph_1 = \aleph_2$。并且 $\aleph_\omega \cdot 5 = \aleph_\omega$。
:::

::: answer chk:crd-exponentiation
1. $3^2 = 9$，$2^3 = 8$，$1^{\aleph_0} = 1$，因为映射到一个单元素集合的函数只有一个，且$\aleph_0^2 = \aleph_0 \cdot \aleph_0 = \aleph_0$。
2. 由@prop:crd-power-laws的第 2 部分，$(2^{\aleph_0})^{\aleph_1} = 2^{\aleph_0 \cdot \aleph_1} = 2^{\aleph_1}$。
3. 是基数。$\omega$是$2^\omega$，是一个可数集，而$2^{\aleph_0}$是不可数的。
:::

::: answer chk:crd-sums-products
1. $n = 0$项没有贡献，其余项均非零，因此@prop:crd-sum-sup得到$\sum_{n < \omega} n = \aleph_0 \cdot \aleph_0 = \aleph_0$。另外$\sum_{n < \omega} \aleph_1 = \aleph_0 \cdot \aleph_1 = \aleph_1$。
2. 它同时对每个$i$选取一个从$\kappa$到$A_i$的满射$f_i$。这里它还用到$I \times \kappa$上的一个良序，选择公理能给出这样的良序。
3. 乘积 $\prod_{n < \omega} 2$是定义在 $\omega$上的函数 $f$的集合，满足 $f(n) \in 2$，即 ${}^{\omega}2$，其大小为 $2^{\aleph_0}$。
:::

::: answer chk:crd-beth
1. $|\mathcal{P}(\mathcal{P}(\mathbb{N}))| = 2^{2^{\aleph_0}} = \beth_2$.
2. 相等。限制到$\mathbb{Q} \cap [0, 1]$给出了一个到大小为$\mathfrak{c}^{\aleph_0} = \mathfrak{c}$的集合的单射，而常值函数给出$\mathfrak{c}$个这样的映射。
3. 在该假设下，对每个$\alpha$，都有$\beth_\alpha = \aleph_\alpha$，因此$\beth_3 = \aleph_3$。
:::

## 练习题

::: solution exr:crd-compute
1. $12$，$35$，$32$和$25$。
2. $\aleph_0 + 5 = \aleph_0$和$\aleph_0 \cdot 5 = \aleph_0$，由@prop:crd-max。$5^{\aleph_0} = 2^{\aleph_0} = \mathfrak{c}$，由@ex:crd-finite-powers。$\aleph_0^5 = \aleph_0$，由@thm:crd-hessenberg。
3. $\aleph_3$，$\aleph_3$，$\aleph_\omega$，由@prop:crd-max。
4. $0^0 = 1$，因为空函数是从$\emptyset$到$\emptyset$的唯一函数。$0^{\aleph_0} = 0$，因为不存在从非空集合到$\emptyset$的函数。$1^{\aleph_1} = 1$。
:::

::: solution exr:crd-familiar-sizes
- $|\mathbb{Z}| = \aleph_0$，因为 F1 把$\mathbb{Z}$列为$0, 1, -1, 2, -2, \dots$。
- $|\mathbb{Q} \times \mathbb{Q}| = \aleph_0 \cdot \aleph_0 = \aleph_0$，由@ex:crd-rationals得出。
- $\omega$的有限子集：把$S$映到$\sum_{n \in S} 2^n$。由二进制表示，这是一个到$\omega$的双射，因此共有$\aleph_0$个。
- 设 $\kappa = |\mathbb{R} \setminus \mathbb{Q}|$。则 $\mathfrak{c} = \aleph_0 + \kappa$。若 $\kappa$至多为 $\aleph_0$，则和为 $\aleph_0$。所以 $\kappa$是无穷的，且 $\mathfrak{c} = \max(\aleph_0, \kappa) = \kappa$。
- $|[0, 1]| = \mathfrak{c}$。它位于$\mathbb{R}$中，并且包含区间$(0, 1)$，F1 已证明该区间与$\mathbb{R}$等势。
- $|{}^{\omega}\omega| = \aleph_0^{\aleph_0} = \mathfrak{c}$，由@prop:crd-continuum得出。
- $|\mathcal{P}(\mathbb{Q})| = 2^{\aleph_0} = \mathfrak{c}$.
:::

::: solution exr:crd-which-cardinals
基数是$0$，$1$，$100$，$\omega$，$\omega_1$，$\omega_2$和$\omega_\omega$。序数$\omega + 1$，$\omega \cdot \omega$，$\omega^\omega$和$\varepsilon_0$是可数无限的，基数为$\aleph_0$。序数$\omega_1 + \omega$和$\omega_1 \cdot 2$的基数为$\aleph_1$，因为它们位于$\omega_1$与$\omega_2$之间。序数$\omega_1 + \omega$是$\omega_1$的一个副本与$\omega$的一个副本的不交并，大小为$\aleph_1 + \aleph_0 = \aleph_1$。
:::

::: solution exr:crd-ordinal-or-cardinal
1. 序数是 $\omega \cdot 2$，基数是 $\aleph_0$。
2. 作为序数，$1 + \omega = \omega$和$\omega + 1 > \omega$。作为基数，两个和都是$\aleph_0$。
3. 作为序数，$\omega \cdot 2 = \omega + \omega$和$2 \cdot \omega = \omega$。作为基数，两个乘积都是$\aleph_0$。
4. 作为序数，$2^\omega = \omega$。作为基数，$2^{\aleph_0} = \mathfrak{c} > \aleph_0$。
:::

::: solution exr:crd-double
由$2 \le \kappa$，@prop:crd-laws的第 5 部分给出$\kappa \le \kappa + \kappa = 2 \cdot \kappa \le \kappa \cdot \kappa = \kappa$。这里$\kappa + \kappa = 2 \cdot \kappa$，因为二者的大小都是$\kappa \times 2$。对于第二个断言，令$|A| = \kappa$。则$A \approx \kappa \approx \kappa \times 2$，因为$2 \cdot \kappa = \kappa$。设$g \colon \kappa \times 2 \to A$是双射。集合$g[\kappa \times \{0\}]$和$g[\kappa \times \{1\}]$不交，各含$\kappa$，它们的并集是$A$。
:::

::: solution exr:crd-aleph-zero-n
$n = 1$时无需证明。若$\aleph_0^n = \aleph_0$，则由@prop:crd-power-laws的第 1 部分和康托尔配对函数，$\aleph_0^{n + 1} = \aleph_0^n \cdot \aleph_0 = \aleph_0 \cdot \aleph_0 = \aleph_0$。这里$\aleph_0^{n + 1}$是${}^{n + 1}\omega$的大小，且${}^{n + 1}\omega \approx {}^{n}\omega \times \omega$，这由在$n$上的限制和最后一个值得到。以$C$为康托尔配对函数，$(x, y, z) \mapsto C(C(x, y), z)$是从$\omega \times \omega \times \omega$到$\omega$的双射。它是双射$((x, y), z) \mapsto (C(x, y), z)$与$C$的复合。
:::

::: solution exr:crd-plane
1. $|\mathbb{R} \times \mathbb{R}| = \mathfrak{c} \cdot \mathfrak{c} = 2^{\aleph_0} \cdot 2^{\aleph_0} = 2^{\aleph_0 + \aleph_0} = 2^{\aleph_0} = \mathfrak{c}$，由@prop:crd-power-laws的第一部分得出。
2. 把$(S, T)$映到$\{2n : n \in S\} \cup \{2n + 1 : n \in T\}$。逆映射把$U$映到$(\{n : 2n \in U\}, \{n : 2n + 1 \in U\})$。所以$\mathcal{P}(\omega)^2 \approx \mathcal{P}(\omega)$，再用$\mathbb{R} \approx \mathcal{P}(\omega)$的@prop:crd-continuum，得到$\mathbb{R}^2 \approx \mathbb{R}$。
:::

::: solution exr:crd-power-laws
1. 对于集合$A$，$A'$和$C$，把$f \colon C \to A \times A'$映到数对$(p \circ f, p' \circ f)$，其中$p$和$p'$是两个投影。逆映射把$(g, g')$映到$c \mapsto (g(c), g'(c))$。这两个映射互为逆映射，所以第一个映射是从${}^{C}(A \times A')$到${}^{C}A \times {}^{C}A'$的双射。
2. 这里$\kappa^\lambda = 0^0 = 1$和$\kappa'^{\lambda'} = 0^1 = 0$，而$1 \le 0$不成立。
3. $(2^2)^3 = 4^3 = 64$，而$2^{(2^3)} = 2^8 = 256$。
:::

::: solution exr:crd-pairings
1. 在康托尔的排列中，这两对都位于对角线$d = 10$上，排在$d(d + 1)/2 = 55$个更早的数对之后。所以$(7, 3)$位于第$55 + 3 = 58$位，$(3, 7)$位于第$55 + 7 = 62$位。在典范顺序中，$(7, 3)$有$m = 7$和$x = m$，所以它的位置是$49 + 7 + 3 = 59$。数对$(3, 7)$有$x < m = 7$，所以它的位置是$49 + 3 = 52$。
2. 在康托尔的排列中，第$100$项是$d = 13$，记为$91 \le 100 < 105$，因此得到$y = 9$，这一对是$(4, 9)$。第$1000$项是$d = 44$，记为$990 \le 1000 < 1035$，因此得到$y = 10$，这一对是$(34, 10)$。在标准顺序中，第$100$项是$m = 10$和$r = 0 < m$，因此这一对是$(0, 10)$。第$1000$项是$m = 31$和$r = 39 \ge 31$，因此这一对是$(31, 8)$。
3. 数对$(0, 0)$，$(0, 3)$和$(2, 1)$的位置分别为$0$，$9$和$7$。
:::

::: solution exr:crd-hartogs-bound
对于$\alpha < h(A)$，令$F(\alpha)$是满足下列条件的关系$R \subseteq A \times A$的集合：$R$是其域$B \subseteq A$上的良序，且序型为$\alpha$。每个$R$都属于$\mathcal{P}(A \times A)$，所以$F(\alpha) \in \mathcal{P}(\mathcal{P}(A \times A))$。由于$\alpha < h(A)$，存在从$\alpha$到$A$的单射，它把$\alpha$的序带到这样的$R$上，所以$F(\alpha) \ne \emptyset$。良序只有一个序型，所以集合$F(\alpha)$两两不相交。两个不相交的非空集合互不相同，所以$F$是单射。所有步骤都没有做任何选择：$F(\alpha)$是由$\alpha$经分离公理定义的。
:::

::: solution exr:crd-omega-one-square
1. 设 $(\beta, \gamma) \in \omega_1 \times \omega_1$ 和 $\delta = \max(\beta, \gamma)$。其前驱属于 $(\delta + 1) \times (\delta + 1)$，依据 @prop:crd-canonical-order。集合 $\delta + 1$ 是可数的，所以它的平方也是可数的，依 $\aleph_0 \cdot \aleph_0 = \aleph_0$。设 $\theta$ 为该序的序型。每个 $\xi < \theta$ 都是某一对的前驱的序型，因此是可数的，且 $\xi < \omega_1$。所以 $\theta \le \omega_1$。映射 $\beta \mapsto (\beta, \beta)$ 保持序关系，所以 $\theta \ge \omega_1$。
2. 由第五章，$\omega_1 \cdot \omega_1 \ge \omega_1 \cdot 2 = \omega_1 + \omega_1 > \omega_1$。作为集合，$\omega_1 \cdot \omega_1$ 是 $\omega_1 \times \omega_1$ 上某个序的序型，所以它的基数为 $\aleph_1 \cdot \aleph_1 = \aleph_1$。
:::

::: solution exr:crd-monotone
设$f$为非减函数。在每个$x$处，它有左极限$f(x^-)$和右极限$f(x^+)$，且满足$f(x^-) \le f(x) \le f(x^+)$。在间断点处，$f(x^-) < f(x^+)$。不同的$x$对应的开区间$(f(x^-), f(x^+))$互不相交，且每个区间内包含一个有理数，所以这些点组成的集合$D_f$是可数的。在每个$x \notin D_f$处，$f(x)$是有理数$q \to x$对应的$f(q)$的极限。所以$f$由$f \restriction \mathbb{Q}$和$f \restriction D_f$所确定。函数$f \restriction D_f$是$\mathbb{R}^2$的可数子集，这样的子集有$\mathfrak{c}$个，依据@exr:crd-countable-subsets，结合$\mathbb{R}^2 \approx \mathbb{R}$。所以这样的函数至多有$\mathfrak{c}^{\aleph_0} \cdot \mathfrak{c} = \mathfrak{c}$个。常值函数给出$\mathfrak{c}$个这样的函数。
:::

::: solution exr:crd-countable-subsets
1. $\mathbb{R}$的每个非空可数子集都是某个数列$\omega \to \mathbb{R}$的值域。这样的数列有$\mathfrak{c}^{\aleph_0} = \mathfrak{c}$个，所以可数子集至多有$\mathfrak{c}$个。单元素子集给出$\mathfrak{c}$个这样的子集。
2. 同样地，$\omega_1$的可数子集至多有$\aleph_1^{\aleph_0}$个，并且$\aleph_1^{\aleph_0} \le (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0}$，因为$\aleph_1 \le 2^{\aleph_0}$。$\omega$的每个子集都是$\omega_1$的可数子集，因此这样的子集有$2^{\aleph_0}$个。
:::

::: solution exr:crd-aleph-omega-power
假设从$\omega$到$\omega_\omega$的函数对$\xi < \omega_\omega$来说都是$g_\xi$。对每个$n$，集合$\{g_\xi(n) : \xi < \omega_n\}$至多有$\aleph_n$个元素，这小于$\aleph_\omega$。所以它不是$\omega_\omega$的全部，我们令$h(n)$为$\omega_\omega$中不在此集合内的最小元素。每个$\xi < \omega_\omega$都小于某个$\omega_n$，于是$h(n) \ne g_\xi(n)$，所以$h \ne g_\xi$。因此$h$不在列表中，这与假设矛盾。故$\aleph_\omega^{\aleph_0} \ne \aleph_\omega$。由$\aleph_\omega \le \aleph_\omega^{\aleph_0}$可知，这个幂更大。第八章将这一证明推广为柯尼希定理。
:::

::: solution exr:crd-aleph-fixed-point
1. 由归纳法，$\kappa_n < \kappa_{n + 1}$：$\kappa_0 = \omega < \omega_\omega = \kappa_1$，且若$\kappa_n < \kappa_{n + 1}$，则$\omega_{\kappa_n} < \omega_{\kappa_{n + 1}}$。所以$\kappa$是极限序数，且$\kappa_n$在其中是共终的。由@def:crd-aleph的第3种情况，$\omega_\kappa = \sup_{\alpha < \kappa} \omega_\alpha = \sup_n \omega_{\kappa_n} = \sup_n \kappa_{n + 1} = \kappa$。
2. 设 $\aleph_\mu = \mu$。则 $\mu = \aleph_\mu \ge \omega = \kappa_0$。若 $\mu \ge \kappa_n$，则 $\mu = \omega_\mu \ge \omega_{\kappa_n} = \kappa_{n + 1}$。因此 $\mu \ge \kappa_n$对每个 $n$成立，且 $\mu \ge \kappa$。
3. 作为集合，$\kappa = \bigcup_n \kappa_n$，且每一个$\kappa_n$都是更小的基数。
:::

::: solution exr:crd-hessenberg-paper
这是一道阅读练习。注意海森伯格给数对规定的次序，以及证明某一数对之下的数对集合小于$\aleph_\alpha$的那一步。在@thm:crd-hessenberg中，这一步用的是平方$(\delta + 1) \times (\delta + 1)$（见 @prop:crd-canonical-order），并结合对较小阿列夫的归纳假设。
:::

::: solution exr:crd-hartogs-paper
这是一个阅读练习。哈托夫通过构造给定集合的所有良序子集的良序集，来建立一个比每个子集都大的良序集。对于第二个结果，设$A$为一个集合。由假设可知，$A \preceq h(A)$或$h(A) \preceq A$成立。后者不成立，由@thm:crd-hartogs可知。因此存在一个单射$f \colon A \to h(A)$。定义$a < b$在$A$上，当$f(a) < f(b)$时成立。则$f$是映射到序数$h(A)$的一个子集上的同构，且$A$具有良序。
:::

::: solution exr:crd-cantor-1878
这是阅读练习。该论文表明，正方形的点可以与线段的点建立一一对应关系。困难之处在于，一个实数如$0.1000\dots$也是$0.0999\dots$，因此简单地交错数字并不能立即构成一个双射。将论文处理方式与@prop:crd-continuum比较，后者不使用实数的数字，与@exr:crd-plane也有所不同。
:::
