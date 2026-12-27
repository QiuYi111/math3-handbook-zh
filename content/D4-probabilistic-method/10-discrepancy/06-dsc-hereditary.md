---
title: 遗传偏差
---

一个系统的偏差为0，可能只是因为这一点很容易被打破。取任意在$[n]$上的系统$(T_1, \dots, T_m)$，并在$[2n]$上定义$S_i = T_i \cup \{j + n : j \in T_i\}$。把每个点的副本$j + n$染成相反的颜色；这样每个和都是0。如果删去这些副本，原来的系统就回来了，连同它自己的偏差。

对于在$\mathcal{S} = (S_1, \dots, S_m)$上的系统$X$和非空集合$J \subseteq X$，其限制$\mathcal{S}|_J$是$J$上的系统$(S_1 \cap J, \dots, S_m \cap J)$。

::: definition def:dsc-hereditary (遗传性与线性偏差)
设$\mathcal{S} = (S_1, \dots, S_m)$是$[n]$上的集合系统，且$n, m \ge 1$。$\mathcal{S}$的**遗传偏差**是
$$ \operatorname{herdisc}(\mathcal{S}) = \max_{J} \operatorname{disc}(\mathcal{S}|_J) , $$
对所有非空集合$J \subseteq [n]$的最大值。$\mathcal{S}$的**线性偏差**是
$$ \operatorname{lindisc}(\mathcal{S}) = \max_{w \in [-1, 1]^n} \; \min_{x \in \{-1, 1\}^n} \; \max_i \Bigl\lvert \sum_{j \in S_i} (x_j - w_j) \Bigr\rvert . $$ {#eq:dsc-lindisc}
:::

::: lean def:dsc-hereditary
:::

这个最大值$w$存在：在有限多个$x$上取最小值，得到的是$w$在闭立方体$[-1, 1]^n$上的连续函数。

线性偏差问的是：给定向量$w$，其各分量在$[-1, 1]$中，我们能否把它舍入成一个符号向量，使每个集合上的误差都小？选择$w = 0$得到$\operatorname{disc}(\mathcal{S}) \le \operatorname{lindisc}(\mathcal{S})$，选择$J = [n]$得到$\operatorname{disc}(\mathcal{S}) \le \operatorname{herdisc}(\mathcal{S})$。在上面的例子中$\operatorname{disc} = 0$，但$\operatorname{herdisc}$至少等于原系统的偏差。

::: example ex:dsc-herdisc-intervals (区间再次出现)
设$\mathcal{S}$为$[n]$中@ex:dsc-intervals的区间，并设$J = \{j_1 < j_2 < \dots < j_k\}$。每个$[n]$的区间与$J$的交集要么是由连续点构成的集合$j_a, \dots, j_b$，要么为空集。沿$j_1, j_2, \dots$交替着色，使每个这样的集合的和为0或$\pm 1$。单点区间在任意着色下的和都是$\pm 1$，所以$\operatorname{herdisc}(\mathcal{S}) = 1$。
:::

## 用遗传偏差舍入

Lovász、Spencer 和 Vesztergombi 证明，遗传差异很小时，可以对每个向量@lovaszspencervesztergombi1986做恰当的舍入。证明每次舍入一位二进制数字。

::: theorem thm:dsc-lindisc (Lovász、Spencer 和 Vesztergombi) {lean="none: a rounding argument over binary digits; the proof is long"}
在$[n]$上的每个集合系统$\mathcal{S}$，只要$n, m \ge 1$，就有$\operatorname{lindisc}(\mathcal{S}) \le 2 \operatorname{herdisc}(\mathcal{S})$。
:::

::: proof
设$H = \operatorname{herdisc}(\mathcal{S})$，对$x \in \{-1, 1\}^n$和$w \in [-1, 1]^n$记$E(x, w) = \max_i \lvert \sum_{j \in S_i} (x_j - w_j) \rvert$。设$D_k$是$[-1, 1]^n$中各分量都是$2^{-k}$的整数倍的向量集合。我们对$k$归纳证明：每个$w \in D_k$都存在$x$，使$E(x, w) \le (2 - 2^{-k}) H$。

当$k = 0$时，$w$的分量是$-1$、$0$或$1$。令$x_j = w_j$，其中$w_j = \pm 1$；令$J$是满足$w_j = 0$的$j$组成的集合。如果$J$为空，则$E(x, w) = 0$。否则，用$\mathcal{S}|_J$的一个偏差至多为$H$的着色给$J$着色。此时$\sum_{j \in S_i} (x_j - w_j) = x(S_i \cap J)$，因此$E(x, w) \le H$。

设$k \ge 1$和$w \in D_k$。设$J$是使$w_j$为$2^{-k}$的奇数倍的$j$组成的集合。如果$J$为空，则$w \in D_{k-1}$，并且对$k - 1$的结论可推出对$k$的结论。否则，取$\mathcal{S}|_J$的一个偏差至多为$H$的着色$z$，并对$j \notin J$令$z_j = 0$。设$w' = w + 2^{-k} z$。每个满足$j \in J$的$w_j$都严格介于$-1$和$1$之间，所以$\lvert w_j \rvert \le 1 - 2^{-k}$，且$w'$属于$[-1, 1]^n$。它的各分量都是$2^{-k}$的偶数倍，所以$w' \in D_{k-1}$。由对$k - 1$的结论，存在$x$，使$E(x, w') \le (2 - 2^{-k+1}) H$。于是
$$ \sum_{j \in S_i} (x_j - w_j) = \sum_{j \in S_i} (x_j - w_j') + 2^{-k} z(S_i \cap J) , $$
所以$E(x, w) \le (2 - 2^{-k+1}) H + 2^{-k} H = (2 - 2^{-k}) H$。

现在设$w \in [-1, 1]^n$为任一向量，并设$k \ge 0$。把每个分量四舍五入到最接近的$2^{-k}$的倍数，得到$w^{(k)} \in D_k$，满足$\lvert w_j - w^{(k)}_j \rvert \le 2^{-k}$。由上述结论，存在$x$，使$E(x, w) \le E(x, w^{(k)}) + n 2^{-k} \le 2H + n 2^{-k}$。向量$x$只有$2^n$个，所以其中一个对无穷多个$k$成立。这个$x$满足$E(x, w) \le 2H$。因此，对每个$w$，@eq:dsc-lindisc中的最小值至多为$2H$。
:::

对于@ex:dsc-herdisc-intervals的区间，定理给出$\operatorname{lindisc} \le 2$。

## 算术级数

$[n]$中的算术级数是形如$\{a, a + d, \dots, a + (k - 1) d\} \subseteq [n]$的集合，其中$k \ge 1$，$d \ge 1$。设$\mathcal{P}_n$为$[n]$中所有算术级数构成的系统，每个集合只列一次。

::: proposition prop:dsc-progressions (等差数列与随机着色) {lean="none: rests on thm:dsc-random"}
对每个$n \ge 1$，系统$\mathcal{P}_n$至多有$n^3$个集合，且$\operatorname{disc}(\mathcal{P}_n) \le \sqrt{6 n \ln(2n)}$。
:::

::: proof
有$n$个单点集。含$k \ge 2$个点的算术级数有首项$a \le n$、公差$d \le n - 1$和项数$k \le n$，这三个数唯一确定它。所以$\lvert \mathcal{P}_n \rvert \le n + n^2 (n - 1) \le n^3$。将@thm:dsc-random用于$m \le n^3$，得界$\sqrt{2 n \ln(2 n^3)}$。由于$2 n^3 \le (2n)^3$，这个值至多为$\sqrt{6 n \ln(2n)}$。
:::

当$n = 4$时有 13 个算术级数，当$n = 5$时有 22 个（@exr:dsc-progression-count）。@fig:dsc-progressions展示了$[64]$的一个随机着色及其最差算术级数。

::: figure fig:dsc-progressions {fig=d4-dsc-progressions width=1}
$[64]$的均匀随机着色（种子为 3），深色格为$+1$，浅色格为$-1$。圆点标出$[64]$中 7888 个算术级数里最差的一个，即$25, 27, \dots, 61$，含 19 个点，和为 13。@prop:dsc-progressions的界为$\sqrt{2 n \ln(2m)} = 35.17$（取$m = 7888$），以及$\sqrt{6 n \ln(2n)} = 43.16$。
:::

这里，随机着色离真实情况差得很远。Roth 证明了一个阶更小的下界。

::: proposition prop:dsc-roth (罗特) {lean="none: Roth's lower bound uses Fourier analysis; the proof is long"}
存在一个常数$c > 0$，使得$\operatorname{disc}(\mathcal{P}_n) \ge c \, n^{1/4}$对每一个$n \ge 1$成立。
:::

我们陈述这一结果而不加证明 [@roth1964]。Roth 的证明用到整数上的傅里叶分析。Matoušek 和 Spencer 在 1996 年对某个常数$C$证明了$\operatorname{disc}(\mathcal{P}_n) \le C n^{1/4}$[@matousekspencer1996]。他们的证明用到部分着色，如@sec:dsc-partial中那样。所以$\operatorname{disc}(\mathcal{P}_n)$的阶为$n^{1/4}$。

::: check chk:dsc-hereditary
1. 设$\mathcal{S}$是由一个集合$S_1 = [n]$构成的系统。求$\operatorname{herdisc}(\mathcal{S})$。
2. 在@thm:dsc-lindisc关于$k = 1$的证明中，设$n = 3$，$S_1 = [3]$，$w = (1/2, 1/2, 0)$。求$J$、着色$z$、向量$w'$，以及最终的$x$满足$E(x, w) \le 3H/2$。
3. 列出$[4]$中的13个等差数列。
:::
