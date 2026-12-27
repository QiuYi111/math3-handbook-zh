---
title: 阿斯穆斯-马特森定理
---

设$C$为一个$[n, k, d]_q$码，满足$k \ge 1$，设$T$为一组$t$个位置。在什么条件下，所有$T$的重量为$w$且在全部$T$上非零的码字数量相同？

## 每个集合有两个码

我们把第3.3节的两个运算推广到集合$T$。设$C^T$为删去码：即把$C$的每个码字在$T$处的符号删去。设$D_T$为缩短对偶码：即$C^{\perp}$中在$T$处全为0的字，删去这些0。两者长度都是$n - t$（@fig:asm-shorten）。

::: figure fig:asm-shorten {fig=d5-asm-shorten width=1}
$T = \{1, 2\}$时$[7, 4, 3]$码及其对偶码。左：16个码字。去掉灰色列后，它们构成$C^T$。右：对偶码的8个字。在$T$上为0的两个字删去后构成$D_T$，其余各行是灰色的。
:::

对$x \in \mathbb{F}_q^{n-t}$，令$x_0$是长度为$n$的字，它在$T$之外取$x$的符号，在$T$上为0。$x$与$c$的删去字的点积是$x_0 \cdot c$。这等于0对所有$c \in C$成立，当且仅当$x_0 \in C^{\perp}$，也就是当且仅当$x \in D_T$。所以
$$ (C^T)^{\perp} = D_T . $$ {#eq:asm-puncture-dual}

## 定理

::: theorem thm:asm-assmus-mattson (阿斯穆斯-马特森定理) {lean="none: needs the identities of MacWilliams for shortened codes and the solution of a Vandermonde system; the proof is long"}
设$C$是$[n, k, d]_q$码，$k \ge 1$，并设$1 \le t < d$。设$s$是$C^{\perp}$中大小不超过$n - t$的不同非零权值的个数。假设$s \le d - t$。

1. 对每个$w \ge 1$，在$T$上处处非零的、权为$w$的$C$码字个数，对由$t$个位置组成的任意集合$T$都相同。
2. 对$1 \le w \le n - t$，$C^{\perp}$中权为$w$的字的个数也有同样的结论。

设 $q = 2$。则权重为 $w$的码字的支持集合构成一个 $t$-设计，对每个非零权重 $w$属于 $C$，以及每个权重 $w$属于 $C^{\perp}$且满足 $t \le w \le n - t$。
:::

**阿斯穆斯-马特森定理** [@assmusmattson1969] 只需要$d$和$C^{\perp}$的权值列表。证明先求出$D_T$的权值，再求出$C^T$的权值。

::: proof
*第1步：大小与距离。* 设$T$是$t$个位置的集合。在$T$之外为0的码字，其权至多为$t < d$，所以它是0。因此，在$T$上删元在$C$上是一一的，所以$C^T$有$q^k$个字。$C^T$的每个非零字的权至少为$d - t$，因为至多删去$t$个非零符号。由@eq:asm-puncture-dual和@thm:lcod-dual-dimension，得$|D_T| = q^{n-t-k}$。

*步骤2：$D_T$的权重。* 设$w_1, \dots, w_s$是$C^{\perp}$的不超过$n - t$的非零权重，并设$x_i$是$D_T$中权重为$w_i$的字的个数。其余非零权重不出现在$D_T$中，而$n - t$的长度为@prop:macw-pless。对$D_T$应用$r = 0, \dots, s - 1$，其中$C^T$。其对偶码$1, \dots, d - t - 1$不含权重为$r \le s - 1 \le d - t - 1$的字，并且$j = 0$。因此右侧只剩下项$r = 0$。零字对左侧贡献1$r \ge 1$，对其余各项贡献0。我们得到
$$ \sum_{i=1}^{s} \binom{w_i}{r} x_i = q^{n-t-k-r} \binom{n - t}{r} (q - 1)^r - \binom{0}{r} \qquad (0 \le r \le s - 1) . $$ {#eq:asm-system}
这些是$s$个方程，含$s$个未知数。多项式$\binom{X}{r}$的次数为$r$，首项系数为$1/r!$。所以行变换把矩阵$\bigl( \binom{w_i}{r} \bigr)$变成矩阵$\bigl( w_i^r / r! \bigr)$。由@prop:rsb-vandermonde，其行列式为$\prod_{i<j} (w_j - w_i) / \prod_r r!$，它不为0。所以方程（组）有唯一解。集合$T$没有出现在方程中，所以$x_1, \dots, x_s$对所有$T$都相同。

*第3步：$C^{\perp}$的字。* 取$w = w_i$。对$C^{\perp}$中权为$w$的每个字，写出其零位置的集合。这是含重复成员的$(n - w)$元子集列表，且$n - w \ge t$，其中同一个集合可以出现多次。由第2步，每个$t$元子集$T$恰好包含于列表中$x_i$个成员中。所以@prop:asm-avoid适用（取$\lambda = x_i$）。它说，不含$T$中任何点的成员个数对所有$T$都相同。这些成员对应在$T$上处处非零的字。这就证明了第2部分。如果$w$不是$C^{\perp}$的权值，这个个数就是0。

*第4步：$C$的字。* 由第2步，$D_T$的权分布对所有$T$都相同。由@thm:macw-identity，它决定了$C^T$的权分布。所以$C^T$中权为$m$的字个数$B_m$与$T$无关。

我们对$w$用归纳法证明第1部分。对$1 \le w < d$，没有这样的字。设$w \ge d$，并假设第1部分对所有更小的权值成立。码字$c$在$C^T$中成为权为$w - t$的字，当且仅当存在某个$j$（满足$0 \le j \le t$），使得它有（$w - t + j$）的权，并且在$T$中恰有$j$个非零符号。设$N_j(T)$是这类码字的个数。那么
$$ B_{w-t} = N_t(T) + \sum_{j=0}^{t-1} N_j(T) , $$ {#eq:asm-induction}
$N_t(T)$就是第1部分中的数。对$j < t$，权$w' = w - t + j$比$w$小，且$w' \ge 1$。如果存在权为$w'$的字，那么$w' \ge d > t$，并且由归纳假设，它们的支撑集构成$w'$元子集的列表，其中每个$t$元子集出现次数相同。设$I \subseteq T$有$j$个元素。由@prop:asm-avoid可知，包含$I$且不含$T \setminus I$的支撑集个数只依赖于$j$和$w'$。对所有$\binom{t}{j}$个集合$I$求和，得到$N_j(T)$。所以$N_j(T)$与$T$无关，由@eq:asm-induction可知$N_t(T)$也无关。

*$q = 2$的情形。* 现在不同的字支撑集也不同。权为$w \ge t$的字在某个$t$元子集上非零，所以第1部分或第2部分中的公共数至少为1。对$C$的权$w \ge 1$，有$w \ge d > t$。所以支撑集构成$t$-设计。
:::

::: example ex:asm-hamming-am (长度为7和8的汉明码)
$[7, 4, 3]$码的对偶码仅有非零权为4。对于$t = 2$我们得到$s = 1 = d - t$，因此权为3、4和7的码字构成2-设计，如第11.3节所述。在@fig:asm-shorten中，系统@eq:asm-system就是单个方程$x_1 = 2^{7-2-4} - 1 = 1$。

扩展的$[8, 4, 4]$码是自对偶的，权值为4和8。对于$t = 3$，只有权值4不超过$8 - 3$，因此同样有$s = 1 = d - t$。这14个权值为4的码字构成一个3-设计，其中$\lambda = 14 \binom{4}{3} / \binom{8}{3} = 1$。这是一个斯坦纳系统$S(3, 4, 8)$。
:::

::: algorithm alg:asm-theorem (定理中最大的 t)
1. 输入：$[n, k, d]_q$码$C$的权重分布，其中$k \ge 1$
2. 利用@alg:macw-transform计算$C^{\perp}$的权重分布$(A'_i)$
3. 对$t = d - 1, d - 2, \dots, 1$：设$s$为满足$1 \le w \le n - t$和$A'_w > 0$的$w$的个数；若$s \le d - t$，则输出$t$并停止
4. 输出：0
:::

## 更大域上的码

对于$q > 2$，定理统计的是码字，而设计统计的是支撑集。如果同一支撑集上的码字互为倍数，那么两者的计数只差一个倍数。

::: proposition prop:asm-qary (更大域上的码所给出的设计) {lean="none: rests on thm:asm-assmus-mattson"}
设$C$、$d$、$t$和$s \le d - t$同@thm:asm-assmus-mattson。设$v_0$是满足下式的最大整数$w \le n$：
$$ w - \Bigl\lfloor \frac{w + q - 2}{q - 1} \Bigr\rfloor < d . $$ {#eq:asm-v0}
于是，对于$C$的每个满足$d \le w \le v_0$的重量$w$，$C$中重量为$w$的字的支撑构成一个$t$-设计。对于$C^{\perp}$及其每个满足@eq:asm-v0的重量$w$（其中$t \le w \le n - t$，并以$C^{\perp}$的最小距离代替$d$），同样成立。
:::

::: proof
数字$m(w) = \lfloor (w + q - 2)/(q - 1) \rfloor$是$w/(q - 1)$向上取整。当$w$增加1时，$m(w)$至多增加1。因此$w - m(w)$永远不会减少，且每个$w \le v_0$都满足@eq:asm-v0。

设$c$和$c'$是具有相同支撑的码字，支撑大小为$w$、$d \le w \le v_0$。在该支撑上，$w$个商$c_i/c'_i$至多取$q - 1$个值。所以某个值$a$至少出现$m(w)$次。码字$c - ac'$在这些位置上以及支撑之外都为 0。所以它的重量至多为$w - m(w) < d$，且$c = ac'$。因此，每个大小为$w$的支撑恰好属于$q - 1$个字。把定理第 1 部分中的数除以$q - 1$。结果是对所有$T$都相同的数$\lambda$，且和之前一样$\lambda \ge 1$。对$C^{\perp}$的证明相同。
:::

对于$q = 2$，@eq:asm-v0的左边为0，所以$v_0 = n$。

::: check chk:asm-theorem
1. 长度为48的扩展二次剩余码是自对偶的，且$d = 12$。它的非零权值是$12, 16, 20, 24, 28, 32, 36$和48。@alg:asm-theorem中最大的$t$是多少？
2. 证明中使用了$s \le d - t$的地方在哪里？
3. 对$[12, 6, 6]_3$码计算$v_0$。
:::
