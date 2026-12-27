---
title: (u | u + v) 的构造
---

码 $\operatorname{RM}(r, m)$ 可以分成两半：满足 $x_m = 0$ 的点和满足 $x_m = 1$ 的点。两者之间的关系对所有码都适用。

::: definition def:rmc-uuv ((u | u + v) 的构造)
设 $C_1$ 和 $C_2$ 是定义在 $\mathbb{F}_q$ 上、长度为 $n$ 的线性码。**(u | u + v) 构造** 由它们得到长度为 $2n$ 的码
$$ \{ (u, u + v) : u \in C_1, \ v \in C_2 \} . $$ {#eq:rmc-uuv}
:::

::: lean def:rmc-uuv
:::

::: theorem thm:rmc-uuv ((u | u + v) 构造的参数)
设$C_1$为一个$[n, k_1, d_1]_q$码，$C_2$为一个$[n, k_2, d_2]_q$码，且满足$k_1, k_2 \ge 1$。则码@eq:rmc-uuv是一个$[2n, \, k_1 + k_2, \, \min(2 d_1, d_2)]_q$码。
:::

::: proof
映射$(u, v) \mapsto (u, u + v)$是线性的。它是一一对应的，因为前半部分给出$u$，而后半部分给出$v$。所以维数是$k_1 + k_2$。

取一个非零词 $(u, u + v)$。若 $v = 0$，则 $u \ne 0$，且权值为 $2 \operatorname{wt}(u) \ge 2 d_1$。令 $v \ne 0$。在满足 $v_i \ne 0$的位置上，字母 $u_i$ 和 $u_i + v_i$ 不同，因此其中至少有一个非零。所以权值至少为 $\operatorname{wt}(v) \ge d_2$。

两个界都能达到：由满足 $\operatorname{wt}(u) = d_1$ 的 $(u, u)$ 达到，也由满足 $\operatorname{wt}(v) = d_2$ 的 $(0, v)$ 达到。
:::

::: lean thm:rmc-uuv
:::

如果一个码是$\{0\}$，其距离没有意义。对于$C_2 = \{0\}$和$C_1 \ne \{0\}$，新码的距离是$2 d_1$；对于$C_1 = \{0\}$和$C_2 \ne \{0\}$，其距离是$d_2$。

## 递推关系

::: proposition prop:rmc-recursion (由较短的雷德-穆勒码得到雷德-穆勒码) {lean="none: needs the split of a Boolean polynomial by its last variable and a new numbering of the points of the cube; the proof is long"}
设 $1 \le r \le m - 1$。则 $\operatorname{RM}(r, m)$ 是 @eq:rmc-uuv 中取 $C_1 = \operatorname{RM}(r, m - 1)$ 和 $C_2 = \operatorname{RM}(r - 1, m - 1)$ 时的码。
:::

::: proof
把约化多项式（次数至多为 $r$）中含有 $x_m$ 的项合并在一起：
$$ f = g + x_m h , $$ {#eq:rmc-split}
其中 $g$ 和 $h$ 是关于变量 $x_1, \dots, x_{m-1}$ 的表达式。则 $\deg g \le r$ 和 $\deg h \le r - 1$，且这样的 $g$ 和 $h$ 都会出现。按我们的顺序，前半部分的点满足 $x_m = 0$，在那里 $f = g$。后半部分的点满足 $x_m = 1$，在那里 $f = g + h$。所以 $f$ 的词是 $(u, u + v)$，其中 $u$ 是 $g$ 的词，$v$ 是 $h$ 的词。
:::

@fig:rmc-recursion 展示了所有码如何从三角形的两边生成。

::: figure fig:rmc-recursion {fig=d5-rmc-recursion width=1}
当 $m \le 5$ 时，码 $\operatorname{RM}(r, m)$。三角形内的每个码都是由它上方两个码作 $(u \mid u + v)$ 构造得到的，从右边取 $u$，从左边取 $v$。左侧是重复码，右侧是全空间。
:::

::: theorem thm:rmc-distance (最小距离) {lean="none: rests on prop:rmc-recursion"}
对于$0 \le r \le m$，$\operatorname{RM}(r, m)$的最小距离为$2^{m-r}$。
:::

::: proof
对 $m$ 用归纳法。当 $r = 0$ 时，该码是长度为 $2^m$ 的重复码，距离为 $2^m$。当 $r = m$ 时，它是 $\mathbb{F}_2^{2^m}$，距离为 1。现在设 $1 \le r \le m - 1$。由归纳假设，@prop:rmc-recursion 中的两个较短码的距离分别为 $2^{m-1-r}$ 和 $2^{m-r}$。所以由 @thm:rmc-uuv 得 $d = \min(2 \cdot 2^{m-1-r}, 2^{m-r}) = 2^{m-r}$。
:::

所以$\operatorname{RM}(1, 5)$是一个$[32, 6, 16]$码，能纠正7个错误，通过@thm:chan-correct-detect。码$\operatorname{RM}(2, 5)$是一个$[32, 16, 8]$码，能纠正3个错误。单项式$x_1 x_2 \cdots x_r$的词权为$2^{m-r}$，其1的位置构成一个子立方体，如@fig:rmc-cube所示。

## 对偶码

::: theorem thm:rmc-dual (对偶是一个雷德-穆勒码)
对于$0 \le r \le m$，$\operatorname{RM}(r, m)$的对偶码是$\operatorname{RM}(m - r - 1, m)$。
:::

::: proof
设 $f$ 和 $g$ 是约化多项式，且 $\deg f \le r$、$\deg g \le m - r - 1$。把它们相乘，并将每个 $x_i^2$ 换成 $x_i$。这不会改变函数值，也不会提高次数。所以函数 $fg$ 的次数至多为 $m - 1$。由 @lem:rmc-sum，其所有值之和为 0。这个和就是 $f$ 的词与 $g$ 的词的点点积。所以 $\operatorname{RM}(m - r - 1, m)$ 属于对偶码。

由 @thm:lcod-dual-dimension，对偶码的维数是 $2^m - \sum_{i \le r} \binom{m}{i} = \sum_{i \ge r+1} \binom{m}{i}$。把 $i$ 换成 $m - i$：这就是 $\sum_{i \le m - r - 1} \binom{m}{i}$，即 $\operatorname{RM}(m - r - 1, m)$ 的维数。所以这两个码相等。
:::

::: lean thm:rmc-dual
:::

对于$m = 2r + 1$我们有$m - r - 1 = r$，所以代码$\operatorname{RM}(r, 2r + 1)$是自对偶的（@def:lcod-self-dual）。例子是$\operatorname{RM}(1, 3)$和$\operatorname{RM}(2, 5)$。

::: proposition prop:rmc-extended-hamming (扩展汉明码) {lean="none: rests on prop:hgol-modify"}
设 $m \ge 2$。则 $\operatorname{RM}(m - 2, m)$是二元汉明码 $\operatorname{Ham}(m, 2)$的扩展码。奇偶位是点 0 处的字母。
:::

::: proof
由@thm:rmc-dual可知，一个字$c$属于$\operatorname{RM}(m - 2, m)$，当且仅当它与$1, x_1, \dots, x_m$中的每个字都正交。对于字$x_1, \dots, x_m$，这说明向量$\sum_{x \ne 0} c(x) \, x$为0。点0处的字母在这里不出现。因此，其余$2^m - 1$个字母构成一个码字，其校验矩阵的所有列都是非零向量。这就是$\operatorname{Ham}(m, 2)$（@def:hgol-hamming）。字1表示所有字母之和为0，所以$c(0)$是其余字母的奇偶校验位。
:::

对于$m = 2$这是长度为4的重复码，是$\operatorname{Ham}(2, 2)$的扩展码。

::: check chk:rmc-plotkin
1. 给出$\operatorname{RM}(3, 7)$及其对偶码的参数。
2. 设$C_1$是一个$[24, 12, 8]$码，$C_2$是一个$[24, 1, 24]$码。求码@eq:rmc-uuv的参数。
3. 哪些码$\operatorname{RM}(r, 4)$包含于其对偶码之中？
:::
