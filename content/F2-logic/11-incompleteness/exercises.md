---
title: 练习
---

::: exercise exr:inc-code {level=1}
1. 写出公式$\forall x \, (x = x)$、$0 < S(0)$和$(\bot \to \bot)$的官方符号串，以及它们以素数幂的乘积形式表示的哥德尔数。
2. 哪个公式的哥德尔数是$2^3 \cdot 3^{10} \cdot 5^{13} \cdot 7^{13}$？
:::

::: exercise exr:inc-decode {level=1}
对每个数，判断它是不是某个序列的编码，是不是某个符号串的哥德尔数，是不是某个公式的哥德尔数。如果是某个公式的哥德尔数，就写出这个公式。

1. $72$
2. $100$
3. $108$
4. $2 \cdot 3$
5. $2^{10} \cdot 3^{18} \cdot 5^{13}$
:::

::: exercise exr:inc-beta-values {level=1}
1. 对$i = 0, 1, 2, 3$计算$\beta(1000, 3, i)$。
2. 验证当$i = 0, \dots, 4$时$\beta(763\,101, 6, i)$的值是$3, 1, 4, 1, 5$。
3. 证明对所有$c$和$i$，都有$\beta(c, 0, i) = 0$。
:::

::: exercise exr:inc-injective {level=2}
修改@def:inc-godel-number，用指数$a_i$代替$a_i + 1$。

1. 证明此时序列$(1)$和$(1, 0)$具有相同的编码。
2. 证明新的编码在各项都至少为$1$的序列上仍是单射，因而在符号串上也是单射。
3. 证明它在最后一项不为$0$的序列上是单射。推导的编码还能确定推导本身吗？
:::

::: exercise exr:inc-find-beta {level=2}
1. 手工对序列$2, 0, 1$运行@alg:inc-beta。写出$s$、$d$、各模数，以及每一步之后$t$、$c$和$M$的值。
2. 这个结果是不是本$d$的最小$c$，且满足$\beta(c, d, i) = 2, 0, 1$？
:::

::: exercise exr:inc-double {level=2}
1. 证明公式$y = x + x$在$\mathsf{Q}$中表示函数$n \mapsto 2n$。
2. 证明公式$x_1 < x_2$定义集合$\{ (n, m) : n < m \}$在$\mathsf{Q}$中的情况。
3. 斐波那契数是$F_0 = 0$、$F_1 = 1$和$F_{i + 2} = F_i + F_{i + 1}$。参照@sec:inc-beta的写法，写出定义集合$\{ (x, y) : y = F_x \}$在$\mathfrak{N}$中的公式。
:::

::: exercise exr:inc-formula-codes {level=2}
描述判断每个集合成员关系的程序，并说明这些程序在哪些地方用到@prop:inc-coding-injective。

1. 公式的哥德尔数组成的集合。
2. 句子的哥德尔数组成的集合。
3. $\mathsf{Q}$的公理的哥德尔数组成的集合。
:::

::: exercise exr:inc-con-pa {level=2}
设$T = \mathsf{PA} \cup \{\neg \mathrm{Con}_{\mathsf{PA}}\}$。

1. 证明$T$是一致的。
2. 证明$T$不是$\omega$-一致的。
3. $T$在$\mathfrak{N}$中成立吗？这说明了@thm:inc-first的第2部分的什么？
:::

::: exercise exr:inc-compute {level=2 compute=true}
使用包示例/F2/godel。

1. 计算公理Q1，即$\forall x \, \neg (S(x) = 0)$的哥德尔数。它有多少个十进制数字？再把它解码。
2. 计算 $\mathrm{num}(n)$ 对 $n = 0, \dots, 5$的值，并求出每个结果的位数。
3. 在$3, 1, 4, 1, 5$上运行@alg:inc-beta，并把它的$c$与@fig:inc-beta的$c = 763\,101$作比较。
:::

::: exercise exr:inc-beta-lcm {level=3}
1. 证明@thm:inc-beta的证明在把$s!$换成$1, 2, \dots, s$的最小公倍数后仍成立，其中用$d$表示这个最小公倍数。
2. 证明$d = s$并不总是成立：对序列$1, 0, 0, 0$，当$s = 3$时，没有任何$c$满足$\beta(c, 3, i) = 1, 0, 0, 0$。
:::

::: exercise exr:inc-diagonal-parameters {level=3}
证明带参数的对角线引理：对每个公式$\psi(y, z_1, \dots, z_j)$，都存在公式$\chi(z_1, \dots, z_j)$，它满足：
$$ \mathsf{Q} \vdash \chi \leftrightarrow \psi(\overline{\ulcorner \chi \urcorner}, z_1, \dots, z_j) . $$
定义函数$\mathrm{diag}$，用于含有自由变量$x, z_1, \dots, z_j$的公式，并遵循@thm:inc-diagonal的证明。
:::

::: exercise exr:inc-tarski-models {level=3}
1. 设$\mathfrak{M}$是$\mathsf{Q}$的一个模型。证明不存在公式$\mathrm{True}(y)$，使得对每个句子$\sigma$，$\mathfrak{M} \models \mathrm{True}(\overline{\ulcorner \sigma \urcorner})$当且仅当$\mathfrak{M} \models \sigma$。
2. 由此可知，没有任何公式$\mathrm{True}(y)$对每个句子$\sigma$都满足$\mathsf{Q} \vdash \mathrm{True}(\overline{\ulcorner \sigma \urcorner}) \leftrightarrow \sigma$。
:::

::: exercise exr:inc-th-not-listable {level=3}
1. 证明没有程序能列出$\operatorname{Th}(\mathfrak{N})$中的所有句子。可利用该理论是完备的，以及@prop:inc-representability和@thm:inc-tarski。
2. 证明有一个程序能列出$\mathcal{L}_A$中所有真的$\Sigma_1$句子。
:::

::: exercise exr:inc-rosser {level=3}
用$z \leq x$表示$\exists v \, (v + z = x)$。

1. 由$n$对$n \in \mathbb{N}$进行归纳，可得对每个$\mathsf{Q} \vdash \forall z \, (z \leq \bar{n} \to z = \bar{0} \vee \dots \vee z = \bar{n})$和$\mathsf{Q} \vdash \forall x \, (x = \bar{0} \vee \dots \vee x = \bar{n} \vee \bar{n} \leq x)$成立。
2. 证明 @cor:inc-rosser。
:::

::: exercise exr:inc-godel-paper {level=4 source=godel1931}
阅读@godel1931的第2节。把它对符号和序列的编码与@def:inc-godel-number作比较，并说明它怎样通过一连串定义得到“$x$是可证明公式”这一关系。
:::

::: exercise exr:inc-smith {level=4 source=smith2013}
阅读@smith2013中关于可导出性条件的论述。说明为什么$\mathsf{Q}$满足D1，而D3的证明需要$\mathsf{PA}$的归纳公理。
:::
