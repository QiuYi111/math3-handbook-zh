---
title: 答案与解法
---

## 自我检测

::: answer chk:qan-integers
1. $[5]_q! = 1 + 4q + 9q^2 + 15q^3 + 20q^4 + 22q^5 + 20q^6 + 15q^7 + 9q^8 + 4q^9 + q^{10}$，和 $1 + 4 + 9 + 15 + 20 + 22 + 20 + 15 + 9 + 4 + 1 = 120$。
2. $[2]_q + q^2 [3]_q = (1 + q) + (q^2 + q^3 + q^4) = [5]_q$.
3. $[3]_2 = 7$，$[3]_3 = 13$和$[3]_5 = 31$。
:::

::: answer chk:qan-gaussian-binomial
1. $\binom{5}{2}_q = \frac{(1 - q^5)(1 - q^4)}{(1 - q)(1 - q^2)} = (1 + q^2)(1 + q + q^2 + q^3 + q^4)$。由第二条法则，$\binom{4}{2}_q + q^3 \binom{4}{1}_q = (1 + q + 2q^2 + q^3 + q^4) + (q^3 + q^4 + q^5 + q^6)$。两者都给出$1 + q + 2q^2 + 2q^3 + 2q^4 + q^5 + q^6$。
2. $10001$和$01010$。$q^3$的系数是2。
3. 系数是1。唯一有一个逆序的词是$0^{n-k-1} 1 0 1^{k-1}$。
:::

::: answer chk:qan-partitions-in-box
1. 路径是 E、E、N、N、E、N、E，位于 3 行 4 列的方格中。路径上方的各行从顶部数依次有$3, 2, 2$个格子，因此$\lambda = (3, 2, 2)$。这些 1 后面各有$3, 3, 1, 0$个零，并且$3 + 3 + 1 = 7 = |\lambda|$。
2. 至多有 2 个部分、每部分大小至多为 3 的划分是$\emptyset$、$(1)$、$(2)$、$(1, 1)$、$(3)$、$(2, 1)$、$(3, 1)$、$(2, 2)$、$(3, 2)$、$(3, 3)$。它们的阶给出$1 + q + 2q^2 + 2q^3 + 2q^4 + q^5 + q^6 = \binom{5}{2}_q$。
3. 项$j = 0, 1, 2$是$1$、$q (1 + q)^2$和$q^4$。和是$1 + q + 2q^2 + q^3 + q^4 = \binom{4}{2}_q$。
:::

::: answer chk:qan-subspaces
1. $(8 - 1)(8 - 2)(8 - 4) = 168$.
2. 将第二个向量加到第一个向量上：各行是$(1, 0, 1)$和$(0, 1, 1)$。主元位于第 1 列和第 2 列，由@eq:qan-free-row得到$\lambda = (1, 1)$。
3. 自由元的位置是$(1, 2)$、$(1, 4)$和$(2, 4)$。因此有$3^3 = 27$个子空间，其中$\lambda = (2, 1)$。
:::

::: answer chk:qan-binomial-theorem
1. 积是 $1 + (1 + q + q^2 + q^3) x + (q + q^2 + 2q^3 + q^4 + q^5) x^2 + (q^3 + q^4 + q^5 + q^6) x^3 + q^6 x^4$。这是 $\sum_k q^{\binom{k}{2}} \binom{4}{k}_q x^k$。
2. 只有$S = \{1, 3\}$。
3. 左边，因子的对$q^i x$满足$i_1 \le i_2$和$i_1 + i_2 = 3$，它们是$(0, 3)$和$(1, 2)$。右边，$1/((1 - q)(1 - q^2))$数把 3 分成 1 和 2 的划分，即$1 + 1 + 1$和$1 + 2$。两边都得 2。
:::

::: answer chk:qan-chains
1. $[3]_3! = 1 \cdot 4 \cdot 13 = 52$.
2. $\binom{3}{2}_q \binom{4}{1}_q = (1 + q + q^2)(1 + q + q^2 + q^3) = 1 + 2q + 3q^2 + 3q^3 + 2q^4 + q^5$。在$q = 1$处，这就是$12 = 4!/(1! \, 2! \, 1!)$。
3. 链就是选一个平面$V_1$，因此有 7 条链。第 2 部分给出$\binom{3}{2, 1}_2 = \binom{3}{2}_2 = 7$。
:::

## 练习题

::: solution exr:qan-small-factorials
1. 阶乘是 $1$、$1 + q$、$1 + 2q + 2q^2 + q^3$、$1 + 3q + 5q^2 + 6q^3 + 5q^4 + 3q^5 + q^6$ 和 $[5]_q!$，从 @chk:qan-integers 开始。次数 $0, 1, 3, 6, 10$ 是 $\binom{n}{2}$，系数之和是 $n!$。
2. 把每个$i$且$0 \le i < mn$写成$i = a + m b$，其中$0 \le a < m$，$0 \le b < n$。这是一个双射，所以$[mn]_q = \sum_a q^a \sum_b (q^m)^b = [m]_q \, [n]_{q^m}$。
:::

::: solution exr:qan-recurrence-rows
1. $\binom{7}{1}_q = [7]_q$、$\binom{7}{2}_q = 1 + q + 2q^2 + 2q^3 + 3q^4 + 3q^5 + 3q^6 + 2q^7 + 2q^8 + q^9 + q^{10}$和$\binom{7}{3}_q$的系数分别是$1, 1, 2, 3, 4, 4, 5, 4, 4, 3, 2, 1, 1$。
2. $\binom{6}{3}_q$的系数是$1, 1, 2, 3, 3, 3, 3, 2, 1, 1$，而$q^4 \binom{6}{2}_q$将$1, 1, 2, 2, 3, 2, 2, 1, 1$加到$q^4, \dots, q^{12}$的系数上。相加的结果就是第1部分中的数组。
:::

::: solution exr:qan-box-count
至多3部分、且每部分至多为3的4的划分有$(3, 1)$、$(2, 2)$和$(2, 1, 1)$。$q^4$在$\binom{6}{3}_q$中的系数是3。3的划分有$(3)$、$(2, 1)$和$(1, 1, 1)$，三者都符合要求，所以$q^3$的系数也是3。
:::

::: solution exr:qan-small-subspaces
1. $\mathbb{F}_3^2$的直线由$(1, 0)$、$(0, 1)$、$(1, 1)$和$(1, 2)$张成，共有$\binom{2}{1}_3 = 4$条。唯一的平面是$\mathbb{F}_3^2$。
2. 每一个非零的$\mathbf{a}$确定一个平面$\mathbf{a} \cdot \mathbf{x} = 0$。例如$x_1 = 0$给出$\{000, 010, 001, 011\}$，而$x_1 + x_2 + x_3 = 0$给出$\{000, 110, 101, 011\}$。
3. 数量是 $1, 31, 155, 155, 31, 1$。
:::

::: solution exr:qan-pascal-rules
1. 将第一条规则的各项放在分母$[k]_q! \, [n - k]_q!$上方，分子就是$[n - 1]_q! \, ([k]_q + q^k [n - k]_q)$。由@eq:qan-q-add，括号内为$[n]_q$，所以所求和为$\binom{n}{k}_q$。第二条规则同样得到$[n - k]_q + q^{n-k} [k]_q = [n]_q$。
2. 两条规则之差为$(1 - q^{n-k}) \binom{n-1}{k-1}_q - (1 - q^k) \binom{n-1}{k}_q = 0$。两边同除以$1 - q$。
:::

::: solution exr:qan-vandermonde-proof
1. 设前$n$个字母中有$k - j$个1，后$m$个字母中有$j$个1。两部分内部的逆序数为$\binom{n}{k-j}_q \binom{m}{j}_q$。第一部分中的每个1都排在第二部分中的每个0之前，这部分有$k - j$个1和$m - j$个0，因此得到因子$q^{(m-j)(k-j)}$。
2. 取$m = n = k$，使用$\binom{n}{n-j}_q = \binom{n}{j}_q$，并将$j$替换为$n - j$。在$q = 1$处，这是$\sum_j \binom{n}{j}^2 = \binom{2n}{n}$。
:::

::: solution exr:qan-gl2
1. $(p^2 - 1)(p^2 - p)$给出$6$、$48$和$480$。
2. 设$D$为对角矩阵。则$\det (DA) = d \det A$，乘以$D^{-1}$是逆映射。因此所有$p - 1$个非零行列式值出现次数相等，且$|\mathrm{SL}_2(\mathbb{F}_p)| = (p^2 - 1)(p^2 - p)/(p - 1) = p (p^2 - 1)$。
:::

::: solution exr:qan-containing-line
1. 固定$W$的一个有序基。将它扩充为线性无关的$\mathbf{v}_1, \dots, \mathbf{v}_k$的方法有$(p^n - p^i) \cdots (p^n - p^{k-1})$种。每个包含$U \supseteq W$、维数为$k$的子空间出现$(p^k - p^i) \cdots (p^k - p^{k-1})$次。所得商为$\prod_{j=i}^{k-1} (p^{n-j} - 1)/(p^{k-j} - 1) = \binom{n-i}{k-i}_p$。
2. 满足$\mathbf{w}_j$不在$U$和$\mathbf{w}_1, \dots, \mathbf{w}_{j-1}$张成的空间外的序列$\mathbf{w}_1, \dots, \mathbf{w}_{n-k}$有$(p^n - p^k) \cdots (p^n - p^{n-1})$个。每个这样的$W$有$(p^{n-k} - 1) \cdots (p^{n-k} - p^{n-k-1})$个有序基。所得商为$\prod_{j=0}^{n-k-1} p^{k+j}/p^j = p^{k(n-k)}$。
:::

::: solution exr:qan-minus-one
当$q = -1$时，该规则写成$\binom{n}{k}_{-1} = \binom{n-1}{k-1}_{-1} + (-1)^k \binom{n-1}{k}_{-1}$。设$n = 2m$。当$k = 2c + 1$时，两项分别是$\binom{m-1}{c}$和$-\binom{m-1}{c}$，和为0。当$k = 2c$时，和为$\binom{m-1}{c-1} + \binom{m-1}{c} = \binom{m}{c}$。设$n = 2m + 1$。则$n - 1$是偶数，下标为奇数的项为0。于是当$k = 2c$和当$k = 2c + 1$时，剩余部分都是$\binom{m}{c}$。
:::

::: hint exr:qan-rref-proof
1. 如果第$n$列含主元，它就是最后一个主元，最后一行是$(0, \dots, 0, 1)$，其余各行构成大小为$(k - 1) \times (n - 1)$的矩阵。否则，第$n$列在全部$k$行中都是自由列。
2. $U^{\perp}$是$k$个独立方程的解集，因此维数为$n - k$。它的正交补含有$U$，且维数相符。
:::

::: hint exr:qan-cauchy-induction
当$i = 0$时，因子为$1 + x$；其余因子为$P_{n-1}(qx)$。比较$x^k$的系数，并利用$k - 1 + \binom{k-1}{2} = \binom{k}{2}$。
:::

::: hint exr:qan-alternating-sum
1. 将$x = -1$代入@eq:qan-q-binomial。当$i = 0$时，该因子为0。
2. 由@eq:qan-symmetry，$k$与$n - k$两项相消。当$n = 2$时，和为$1 - q$；当$n = 4$时，和为$(1 - q)(1 - q^3)$。
:::

::: hint exr:qan-euler-products
1. 提出$i = 0$对应的因子。于是$a_k = q^k a_k + q^{k-1} a_{k-1}$，且$a_0 = 1$，从而$q^{0 + 1 + \dots + (k-1)} = q^{\binom{k}{2}}$。
2. 这里 $(1 - x) G(x) = G(qx)$，所以 $(1 - q^k) b_k = b_{k-1}$。
3. 两个级数的乘积是 $\prod_i (1 - q^i x) / (1 - q^i x) = 1$。
:::

::: hint exr:qan-galois-numbers
1. 两边都等于$(q - 1) [n]_q! / ([k - 1]_q! \, [n - k]_q!)$。
2. 由@eq:qan-pascal-1，得$G_{n+1} = G_n + \sum_k q^k \binom{n}{k}_q$。将$q^k = 1 + (q^k - 1)$写成这种形式，并利用第1部分。
3. 数值为 $1, 2, 5, 16, 67, 374, 2825$。
:::

::: hint exr:qan-unimodal
1. $q^i (1 + \dots + q^{d-2i})$的系数是$a_i - a_{i-1}$。
2. 当$a \le b$时，$[a]_q [b]_q = \sum_{t=0}^{a-1} q^t [a + b - 1 - 2t]_q$。乘积的每一段都有相同的中心，所以它们的和具有对称性和单峰性。
3. 利用@eq:qan-multinomial-product和第2部分。
:::

::: hint exr:qan-symmetric-matrices
1. 若$B$可逆，则对每个$\mathbf{b}$，恰有一个$c$使$A$可逆。若$B$的秩为$n - 2$，且其核由$\mathbf{v}$张成，则$A$可逆当且仅当$\mathbf{b} \cdot \mathbf{v} = 1$。否则$A$是奇异的。
2. 数值为$1, 4, 28, 448, 13888$。该公式说明：当$n$为偶数时，$N_n = 2^n N_{n-1}$；当$n$为奇数时，$N_n = (2^n - 1) N_{n-1}$。为$M_n$找出具有相同分情况结构的递推关系，或参见[@macwilliams1969]。
:::

::: hint exr:qan-q-lucas
将@eq:qan-q-binomial中$n$个因子在$q = \omega$处每$d$个分为一组，共$a$组，使乘积为$(1 - (-x)^d)^a \prod_{i<b} (1 + \omega^i x)$。比较$x^{cd + e}$的系数，并检验$\omega$的幂次和符号是否一致。当$d = 2$时，该定理给出@exr:qan-minus-one。
:::
