---
title: 总后代
---

一条灭绝的线，其成员总数是有限的。对每种后代分布，这个总数都有一个公式。

::: definition def:brp-progeny (总后代)
分支过程的**总后代**是
$$ N = Z_0 + Z_1 + Z_2 + \cdots \in \{1, 2, \ldots\} \cup \{\infty\} . $$
:::

::: lean def:brp-progeny
:::

由于$Z_n$是整数，$N < \infty$恰好等价于这条线灭绝，所以$\mathbb{P}(N < \infty) = q$。对于$m < 1$，均值为$\mathbb{E}[N] = \sum_n m^n = \frac{1}{1 - m}$。

## 一个统计待处理个案数的游走

我们不必一代一代地看这条线。把创始者写在一张名单上。每一步，从名单上取一个个体，数它的孩子，再把它们加到名单上。设$\xi_j$为第$j$步取到的个体的孩子数。$\xi_j$独立同分布，且服从后代分布，因为每个个体只被取一次，而它的孩子之前没有被看过。走$j$步之后，名单的长度是
$$ L_j = 1 + \sum_{i=1}^{j} (\xi_i - 1) = 1 + S_j - j , \qquad S_j = \xi_1 + \cdots + \xi_j . $$
当名单为空时，这条线就结束了。到这时，每个成员都恰好被取过一次，所以
$$ N = \min \{ j \ge 1 : S_j - j = -1 \} , $$ {#eq:brp-hitting}
若不存在这样的$j$，则令$N = \infty$。游走$S_j - j$每步至多下降 1，所以它不可能越过$-1$（@fig:brp-progeny）。

::: figure fig:brp-progeny {fig=p4-brp-progeny width=1.0 panels=2}
(a) 一个有 9 个成员的家谱树，编号顺序就是名单取用他们的顺序。(b) 同一个家族对应的游走$S_j - j$。每一步加上孩子数再减 1。游走在$j = 9$处首次到达$-1$，这就是总后代。
:::

::: lemma lem:brp-cycle (循环引理)
设$x_1, \ldots, x_n$为满足$x_i \ge -1$和$x_1 + \cdots + x_n = -1$的整数。在这$n$个循环移位$(x_{r+1}, \ldots, x_n, x_1, \ldots, x_r)$（$0 \le r < n$）中，恰好有一个的部分和首次达到$-1$的时刻为$n$。
:::

::: proof
设$h_i = x_1 + \cdots + x_i$（$0 \le i \le n$），且$h_{n + i} = h_i - 1$，于是$h_i$按第二轮继续延伸。平移$r$后的部分和是$h_{r + i} - h_r$（$1 \le i \le n$）。它恰好具有上述性质，当且仅当$h_{r+i} \ge h_r$（$1 \le i < n$）。当$r < r + i < n$时，这说的是$h_r$不超过第一轮之后的每个值。当$r + i = n + l$且$0 \le l < r$时，它说的是$h_l - 1 \ge h_r$，即$h_r$小于此前的每个值。两者同时成立，当且仅当$r$是$h_0, \ldots, h_{n-1}$首次达到最小值的位置。
:::

::: lean lem:brp-cycle
:::

::: pitfall pit:brp-cycle-steps (下降超过 1 的步长)
条件$x_i \ge -1$是必要的。数$(-2, 1)$的和为$-1$。两个平移$(-2, 1)$和$(1, -2)$都在$n = 2$处首次到达$-1$。在证明中，一步$-2$可以跳过$-1$，所以“在$n$之前从不等于$-1$”与“在$n$之前从不低于$0$”不是一回事。
:::

::: proposition prop:brp-dwass (Dwass 公式) {lean="none: the proof needs the coding of the tree by a walk, which is not in Lean yet"}
对每种后代分布以及每个$n \ge 1$，
$$ \mathbb{P}(N = n) = \frac1n \, \mathbb{P}(S_n = n - 1) . $$
:::

::: proof
设$x_i = \xi_i - 1$。由@eq:brp-hitting，事件$N = n$说的是：$(x_1, \ldots, x_n)$的部分和首次达到$-1$的时刻是$n$。设$E_r$为平移$r$后的同一事件。各$\xi_i$独立同分布，所以所有$E_r$的概率都等于$\mathbb{P}(E_0) = \mathbb{P}(N = n)$。每个$E_r$都包含在事件$S_n - n = -1$中。由@lem:brp-cycle，在这个事件上，$E_0, \ldots, E_{n-1}$中恰好有一个发生。所以$\mathbb{P}(S_n = n - 1) = n \, \mathbb{P}(N = n)$。
:::

该公式把一个关于随机时刻的问题，变成关于$n$个独立变量之和的问题。用于洛特卡定律时，它给出$\mathbb{P}(N = 1) = 0.498$、$\mathbb{P}(N = 2) = 0.105$和$\mathbb{P}(N = 3) = 0.054$。一个姓氏的全部持有人不超过 100 个的概率是$0.868$，而$q = 0.880$。

::: example ex:brp-binary-progeny (没有孩子或有两个孩子)
设$p_2 = p$，$p_0 = 1 - p$，其中$0 < p < 1$。若有$k$个成员有两个孩子，则这条线共有$1 + 2k$个成员，所以$N$是奇数。当$n = 2k + 1$时，和$S_n$等于$2k$当且仅当$n$个个体中有$k$个有两个孩子。所以
$$ \mathbb{P}(N = 2k + 1) = \frac{1}{2k + 1} \binom{2k + 1}{k} p^k (1 - p)^{k + 1} , \qquad k = 0, 1, 2, \ldots $$
因子$\frac{1}{2k + 1} \binom{2k + 1}{k} = 1, 1, 2, 5, 14, \ldots$数的是有$k$对孩子的家谱树，其中年长和年幼的孩子是区分开的：每棵这样的树的概率是$p^k (1 - p)^{k+1}$。当$p = \frac34$时，前四个概率是$0.2500$、$0.0469$、$0.0176$和$0.0082$。它们的和$0.3227$已经很接近$q = \frac13$：灭绝的线往往灭绝得很早。
:::

::: corollary cor:brp-borel (波莱尔定律) {lean="none: the proof rests on the Dwass formula, which is not in Lean yet"}
对于均值为$m > 0$的泊松后代，
$$ \mathbb{P}(N = n) = e^{-mn} \, \frac{(mn)^{n-1}}{n!} , \qquad n = 1, 2, \ldots $$
这些数之和是$q$，当$m \le 1$时等于 1。当$m < 1$时，$N$的均值是$\frac{1}{1 - m}$。
:::

::: proof
$S_n$服从均值为$mn$（@thm:jd-poisson-sum）的泊松分布，因此$\frac1n \mathbb{P}(S_n = n - 1) = \frac1n e^{-mn} \frac{(mn)^{n-1}}{(n-1)!}$。其他结论对总后代普遍成立。
:::

@fig:brp-borel把该分布与模拟家庭作比较。在$m = 1$处，尾部很重。斯特林公式（@thm:stirling）给出$n$较大时的$\mathbb{P}(N = n) \approx \frac{1}{\sqrt{2\pi}} n^{-3/2}$。因此$N$几乎必然有限，但它的均值是无穷大，而且$\mathbb{P}(N > 1000) = 0.0252$。

::: figure fig:brp-borel {fig=p4-brp-borel width=1.0 panels=2}
波雷尔分布律（Borel law）。(a) 当$m = 0.5$时：$N = 1, \ldots, 8$（柱）的概率，以及10 000个模拟家庭（点）中的比例。(b) 对数刻度下的尾部$\mathbb{P}(N > n)$。对于$m = 0.5$和$0.9$，曲线向下弯。对于$m = 1$，曲线近似为斜率$-\frac12$的直线。对于$m = 1.2$，它在$1 - q = 0.314$处变平。
:::

::: check chk:brp-progeny
1. 用公式，并通过列出有三个成员的树，来计算$\mathbb{P}(N = 3)$在$p_0 = p_1 = p_2 = \frac13$时的取值。
2. $(-1, 2, -1, -1, 0)$的哪种平移具有循环引理的性质？
3. 为何该公式对$m > 1$也成立，尽管$N$可能为无穷？
:::
