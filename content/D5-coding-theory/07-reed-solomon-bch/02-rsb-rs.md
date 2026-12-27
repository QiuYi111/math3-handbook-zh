---
title: Reed-Solomon码
---

::: definition def:rsb-rs (Reed-Solomon码)
设 $1 \le k \le n \le q$，并设 $\alpha_1, \dots, \alpha_n$ 是 $\mathbb{F}_q$ 中互不相同的元素。以这些点构成的 **Reed-Solomon码** $\operatorname{RS}_q[n, k]$ 是次数小于 $k$ 的多项式的求值码。
:::

::: lean def:rsb-rs
:::

这个记号中没有显示这些点。它们对码字有影响，但对参数没有影响。

::: theorem thm:rsb-rs-mds (Reed-Solomon码是最大距离可分码。)
设 $1 \le k \le n \le q$。无论怎样选择这些点，$\operatorname{RS}_q[n, k]$ 都是一个 $[n, k, n - k + 1]_q$ 码。所以它是最大距离可分码。
:::

::: proof
设$f \ne 0$的次数小于$k$。由@thm:pring-roots可知，它至多有$k - 1$个根，所以它的码字至少有$n - k + 1 \ge 1$个非零字母。因此没有$f \ne 0$会得到零字。求值映射是线性的，所以是一一对应的，维数为$k$。最小距离是最小权重（@thm:lcod-min-weight），所以$d \ge n - k + 1$。辛格尔顿界（@thm:cbd-singleton）给出$d \le n - k + 1$。
:::

::: lean thm:rsb-rs-mds
:::

在@fig:rsb-mds中，两个码字的距离达到了最小可能值。

::: figure fig:rsb-mds {fig=d5-rsb-mds width=0.62}
两个次数小于4的$\mathbb{F}_{13}$上的多项式。它们在三个标记点处相等，在其他点处都不相等，所以它们的码字距离为$12 - 3 = 9$。
:::

这个距离的代价是字母表的大小，因为$q \ge n$。一个Reed-Solomon码能按@thm:chan-correct-detect纠正$\lfloor (n - k)/2 \rfloor$个错误。它还能纠正$n - k$个删除，因为任意$k$个字母都能通过插值确定消息。

::: example ex:rsb-rs256 (字节)
码$\operatorname{RS}_{256}[255, 223]$的$d = 33$为。它的字母是字节。它在255个字节中携带223个字节，能纠正16个错误字节，每个错误字节中有1到8个错误比特。对于相同的$n$、$k$和$q$，@thm:cbd-varshamov的计数论证保证存在一个$d \ge 21$的码，而且不能再好。
:::

## 生成矩阵

消息$1, x, \dots, x^{k-1}$给出$\operatorname{RS}_q[n, k]$的生成矩阵。
$$ G = \begin{bmatrix} 1 & 1 & \cdots & 1 \\ \alpha_1 & \alpha_2 & \cdots & \alpha_n \\ \vdots & \vdots & & \vdots \\ \alpha_1^{k-1} & \alpha_2^{k-1} & \cdots & \alpha_n^{k-1} \end{bmatrix} . $$ {#eq:rsb-generator}
这种形式的矩阵是范德蒙德矩阵（@fig:rsb-vandermonde）。

::: proposition prop:rsb-vandermonde (范德蒙行列式)
设$F$为域，$k \ge 1$，$\alpha_1, \dots, \alpha_k \in F$。矩阵$V$的第$i$列第$j = 0, \dots, k - 1$行的元素为$\alpha_i^j$，其行列式为
$$ \det V = \prod_{1 \le i < j \le k} (\alpha_j - \alpha_i) . $$ {#eq:rsb-vandermonde}
所以$V$可逆当且仅当$\alpha_i$互不相同。
:::

::: proof
设$w_j(x) = (x - \alpha_1) \cdots (x - \alpha_j)$对$j = 0, \dots, k - 1$成立，其中$w_0 = 1$。这个多项式是$x^j$加上$1, \dots, x^{j-1}$的组合。所以我们可以把上方各行的倍数加到第$j$行，得到第$w_j(\alpha_1), \dots, w_j(\alpha_k)$行。从最后一行向上逐行这样做。行列式不变。在新矩阵中，当$i \le j$时$w_j(\alpha_i) = 0$，所以它是上三角矩阵。它的对角线元素是$w_{i-1}(\alpha_i) = \prod_{l < i} (\alpha_i - \alpha_l)$，它们的乘积就是所要证明的结论。这个乘积非零当且仅当没有因子为零。
:::

::: lean prop:rsb-vandermonde
:::

所以$G$的任意$k$列都线性无关。由@prop:cbd-mds-columns可知，这再次证明了@thm:rsb-rs-mds。对于$\operatorname{RS}_{16}[15, 5]$，程序还随机选取五列1000次，每次的秩都是5。

::: figure fig:rsb-vandermonde {fig=d5-rsb-vandermonde width=0.95}
$\operatorname{RS}_{16}[15, 5]$在点$\alpha^0, \dots, \alpha^{14}$处的生成矩阵，其中$\alpha^4 = \alpha + 1$。编号为$e$的格子中的数是元素$\alpha^e$。第$j$行第$i$列的元素是$\alpha^{ij}$。
:::

## 乘数与对偶码

Reed-Solomon码的对偶码需要多一个自由度，即每个位置一个因子。

::: definition def:rsb-grs (广义里德-所罗门码)
设$1 \le k \le n \le q$，设$\alpha_1, \dots, \alpha_n \in \mathbb{F}_q$互不相同，并设$v_1, \dots, v_n \in \mathbb{F}_q$非零。以这些点和乘数构造的维数为$k$的**广义Reed-Solomon码**（简称GRS码）是
$$ \{ (v_1 f(\alpha_1), \dots, v_n f(\alpha_n)) : f \in \mathbb{F}_q[x], \ \deg f < k \} . $$
:::

::: lean def:rsb-grs
:::

这个码在@def:lcod-equivalent的意义下等价于$\operatorname{RS}_q[n, k]$。所以它也是$[n, k, n - k + 1]_q$码。

::: theorem thm:rsb-grs-dual (GRS码的对偶码) {lean="none: needs the sum of the values of a polynomial over the nodes with the Lagrange weights and a count of dimensions; the proof is long"}
设 $1 \le k < n$。维数为$k$、点为$\alpha_i$、乘数为$v_i$的GRS码的对偶码，是维数为$n - k$、点相同且乘数为……的GRS码。
$$ u_i = \Bigl( v_i \prod_{j \ne i} (\alpha_i - \alpha_j) \Bigr)^{-1} \qquad (1 \le i \le n) . $$ {#eq:rsb-dual-multipliers}
:::

::: proof
设$\deg f < k$，$\deg g < n - k$。乘积$p = fg$的次数至多为$n - 2$。由@prop:dual-lagrange，对$n$个点应用，可得
$$ p(x) = \sum_{i=1}^{n} p(\alpha_i) \prod_{j \ne i} \frac{x - \alpha_j}{\alpha_i - \alpha_j} . $$
比较$x^{n-1}$的系数。左边是0，右边是$\sum_i p(\alpha_i) \prod_{j \ne i} (\alpha_i - \alpha_j)^{-1}$，即$\sum_i v_i f(\alpha_i) \cdot u_i g(\alpha_i)$。所以第二个码的每个码字都与第一个码的每个码字正交。第二个码和对偶码的维数都是$n - k$（@thm:lcod-dual-dimension），所以它们相等。
:::

因此，元素为$u_i \alpha_i^j$（$0 \le j < n - k$）的矩阵是GRS码的校验矩阵。第8章用它计算校验子。

::: example ex:rsb-dual (五个元素的域上的四个点)
在$\mathbb{F}_5$中取点$0, 1, 2, 4$，并设$v_i = 1$。对点0，乘积为$(-1)(-2)(-4) = -8 = 2$，所以$u_1 = 3$。其他乘数为$2, 1, 4$。当$k = 2$时，生成矩阵和校验矩阵为
$$ G = \begin{bmatrix} 1 & 1 & 1 & 1 \\ 0 & 1 & 2 & 4 \end{bmatrix}, \qquad H = \begin{bmatrix} 3 & 2 & 1 & 4 \\ 0 & 2 & 2 & 1 \end{bmatrix} . $$
$G$的第一行与$H$的各行的乘积分别为$10 = 0$和$5 = 0$。第二行的乘积分别为$20 = 0$和$10 = 0$。
:::

::: check chk:rsb-rs
1. $\operatorname{RS}_{16}[15, 7]$能纠正多少个错误和多少个删除？
2. 码$\operatorname{RS}_q[n, n]$是什么码？它的最小距离和对偶码分别是什么？
3. 设 $n = q$，所以$\mathbb{F}_q$的所有元素都是点，并设 $v_i = 1$。利用$\prod_{a \ne 0} a = -1$求出所有$u_i$。当$1 \le k < q$时，$\operatorname{RS}_q[q, k]$的对偶码是什么码？
:::
