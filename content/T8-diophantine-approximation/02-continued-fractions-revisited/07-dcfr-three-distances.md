---
title: 三个距离
---

将区间$[0, 1)$弯成一个长度为$1$的圆。在圆上标记模$1$的点$0, \xi, 2\xi, \dots, (N-1)\xi$。这些点将圆分成$N$段弧。对于黄金比的十个倍数，我们发现有五段长度为$0.0902$的弧，三段长度为$0.1459$的弧和两段长度为$0.0557$的弧（@fig:dcfr-three-distances）。这些仅包含三种长度，且$0.1459 = 0.0902 + 0.0557$。

::: figure fig:dcfr-three-distances {fig=t8-dcfr-three-distances width=0.95}
长为 $1$ 的圆上 $0 \leq k \leq 9$ 的点 $k\xi$：左图为黄金比，右图为 $e$。三种线表示三种长度。左边的弧数为 $5, 2, 3$，右边的弧数为 $3, 6, 1$，顺序与下一定理相同。
:::

我们写$\{x\} = x - \lfloor x\rfloor$。圆上的点$k\xi$是$\{k\xi\}$，我们按数字递增的方向绕圆周前进。

::: theorem thm:dcfr-three-distances (三距离定理) {lean="none: Mathlib has no three-distance theorem"}
设$\xi$无理，且$N \geq 2$。在数$\{\xi\}, \{2\xi\}, \dots, \{(N-1)\xi\}$中，设$\{r\xi\}$最小，$\{s\xi\}$最大，并令$\alpha = \{r\xi\}$，$\beta = 1 - \{s\xi\}$。则$r + s \geq N$，且$k\xi$之后的下一个点如下所示。

| 编号$k$ | 下一个点 | 弧长 | 弧的条数 |
| --- | --- | --- | --- |
| $0 \leq k < N - r$ | $(k + r)\xi$ | $\alpha$ | $N - r$ |
| $s \leq k < N$ | $(k - s)\xi$ | $\beta$ | $N - s$ |
| $N - r \leq k < s$ | $(k + r - s)\xi$ | $\alpha + \beta$ | $r + s - N$ |

所以**三距离定理**成立：这些弧至多有三种长度；若恰有三种，则最长的一种等于另外两种长度之和。恰有两种长度，当且仅当$N = r + s$。
:::

当$N = 1$时，有一条长为$1$的弧。证明思路：$0$的两个相邻点决定所有弧，因为两个编号之差（不计正负）仍是一个编号。若弧内有一点，就会得到编号$m < N$，使$m\xi$比$r\xi$或$s\xi$更接近$0$。

::: proof
由于$\xi$是无理数，这些点各不相同。对于$1 \leq m \leq N - 1$我们有
$$ \alpha \leq \{m\xi\} \leq 1 - \beta . $$ {#eq:dcfr-neighbors}
设$i\xi$为另一点，设$\delta \in (0, 1)$为从$k\xi$到$i\xi$的距离。所以$\delta = \{(i-k)\xi\}$。

*第一种情况：$k < N - r$。* 点$(k+r)\xi$在$k\xi$之后，距离为$\alpha$。假设$\delta < \alpha$。若$i > k$，则$\{(i-k)\xi\} = \delta < \alpha$与$m = i - k$时的@eq:dcfr-neighbors矛盾。若$i < k$，则$m = k + r - i$满足$r < m \leq k + r \leq N - 1$和$\{m\xi\} = \alpha - \delta < \alpha$，也矛盾。

*第二种情况：$k \geq s$。* 把$\xi$换成$-\xi$。这相当于把圆反向，并交换$r$与$s$，以及$\alpha$与$\beta$。由第一种情况，对$0 \leq h < N - s$，$h\xi$之前的点$(h+s)\xi$距离为$\beta$。取$h = k - s$就得到结论。

若$r + s < N$，则$k = s$，于是$k + r = k - s$。这是不可能的，所以$r + s \geq N$。剩下的编号是满足$N - r \leq k < s$的那些。

*第三种情况：$N - r \leq k < s$。* 编号$k + r - s$在$0$与$N - 1$之间，对应的点在$k\xi$之后，距离为$\alpha + \beta$。若$r = s$，则最小数和最大数相同，因此$N = 2$，且不存在这样的$k$。所以$r \neq s$且$\alpha + \beta < 1$。假设$0 < \delta < \alpha + \beta$。

- 若$i > k$，则$\delta \geq \alpha$由@eq:dcfr-neighbors得出。这里$i \neq k + r$，因为$k + r \geq N$。所以$0 < \delta - \alpha < \beta$。对于$m = k + r - i$，我们有$1 \leq m < r$和$\{m\xi\} = 1 - (\delta - \alpha) > 1 - \beta$，矛盾。
- 若$i < k$，则$\{(k-i)\xi\} = 1 - \delta$，所以$\delta \geq \beta$。这里$i \neq k - s$，因为$k < s$。所以$0 < \delta - \beta < \alpha$。对$m = i - k + s$，有$1 \leq m < s$和$\{m\xi\} = \delta - \beta < \alpha$，矛盾。

弧的数量等于三种情况中的索引数量。前两种情况至少为$1$。这里为$\alpha \neq \beta$，否则$\{r\xi\} + \{s\xi\} = 1$和$(r+s)\xi$将是整数。因此$r + s = N$有两种长度，$r + s > N$有三种长度。
:::

## 长度与渐近分数

点$r\xi$和$s\xi$是$0$两侧的邻点，因此$r$和$s$是良好的近似值的分母。设$\delta_i = \lvert q_i\xi - p_i\rvert$为$i \geq -1$，于是得$\delta_{-1} = 1$和$\delta_{i-1} = a_{i+1}\delta_i + \delta_{i+1}$。

::: proposition prop:dcfr-arcs-convergents (0 的两个邻数) {lean="none: Mathlib has no three-distance theorem"}
设 $N \geq 2$。存在唯一一对 $(n, j)$，满足 $n \geq 0$、$0 \leq j < a_{n+1}$、$(n, j) \neq (0, 0)$，并且
$$ \max(q_n,\ q_{n-1} + jq_n) < N \leq q_{n-1} + (j+1)q_n . $$
然后 $\{r, s\} = \{q_n,\ q_{n-1} + jq_n\}$。两个小弧的长度分别为 $\delta_n$ 和 $\delta_{n-1} - j\delta_n$。当 $n$ 为偶数时，有 $r = q_n$；当 $n$ 为奇数时，有 $s = q_n$。
:::

::: proof
对于$n = 0$，命题的区间是$j < N \leq j + 1$与$1 \leq j < a_1$。对于$n \geq 1$，它们从$q_n$经过数字$q_{n-1} + jq_n$到$q_{n-1} + a_{n+1}q_n = q_{n+1}$。它们共同覆盖每一个$N \geq 2$一次。

把$u = q_n$、$v = q_{n-1} + jq_n$和$u' = p_n$、$v' = p_{n-1} + jp_n$放在一起。然后$uv' - u'v = \pm1$（@prop:cfr-determinant）。数$u\xi - u'$的符号是$(-1)^n$，绝对值是$\delta_n$。数$v\xi - v'$具有相反的符号，绝对值是$\delta_{n-1} - j\delta_n > 0$。

设 $1 \leq k < N$，设 $h$ 为任意整数。由于行列式是 $\pm1$，所以存在整数 $a, b$，满足 $k = au + bv$ 和 $h = au' + bv'$。我们有 $1 \leq k < u + v$，所以 $a, b$ 不会都为正，也不会都为 $\leq 0$。若 $a \geq 1$ 且 $b \leq 0$，则
$$ k\xi - h = a(u\xi - u') + b(v\xi - v') $$
符号为$(-1)^n$，绝对值至少为$\delta_n$，当且仅当$k = u$时取等号。若$a \leq 0$且$b \geq 1$，则符号相反，绝对值至少为$\delta_{n-1} - j\delta_n$，当且仅当$k = v$时取等号。并且$u$和$v$都小于$N$。因此，它们是$0$两侧的邻点。
:::

对于黄金比例和$N = 10$，我们有$n = 5$、$j = 0$，以及分母$q_5 = 8$和$q_4 = 5$。因此，有$10 - 5 = 5$条长度为$\delta_4 = 0.0902$的弧，$10 - 8 = 2$条长度为$\delta_5 = 0.0557$的弧，和$8 + 5 - 10 = 3$条长度为$\delta_4 + \delta_5$的弧。根据定理，恰好有两种长度同时出现，当且仅当$N = q_{n-1} + (j+1)q_n$。特别地，每个满足$N = q_n \geq 2$的 N 都同时出现这两种长度。

若$\xi$的所有部分商都不超过$A$，则这些弧的长度属于同一数量级。最短的弧长度是$\delta_n > \frac{1}{2q_{n+1}} \geq \frac{1}{2(A+1)q_n} > \frac{1}{2(A+1)N}$，最长的弧长度不超过$\delta_{n-1} + \delta_n < \frac{2}{q_n} \leq \frac{2(A+1)}{N}$，因为$q_n < N \leq q_{n+1} \leq (A+1)q_n$。因此，对所有$N$，点$k\xi$分布均匀。较大的部分商会使许多$N$的弧长度相差很大。

::: check chk:dcfr-three-distances
1. 列出黄金比例和$N = 5$的弧。
2. 在$N = 10$的例子中，哪个索引跟随$k = 6$？
3. 哪些$n$和$j$属于$N = 10$和$\xi = \sqrt2 - 1$？分母是$1, 2, 5, 12, \dots$。
:::
