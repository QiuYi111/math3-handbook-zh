---
title: 练习
---

::: exercise exr:bin-evaluate-sums {level=1}
不逐项相加，求出每个和。

1. $\binom{9}{0} + \binom{9}{1} + \dots + \binom{9}{9}$.
2. $\binom{2}{2} + \binom{3}{2} + \dots + \binom{10}{2}$.
3. $\sum_{k=0}^{6} k \binom{6}{k}$.
4. $\sum_{k=0}^{5} 3^k \binom{5}{k}$.
5. $\binom{10}{0} - \binom{10}{1} + \binom{10}{2} - \binom{10}{3} + \binom{10}{4}$.
:::

::: exercise exr:bin-row-small {level=1}
1. 写出帕斯卡三角形的第0到第8行。
2. 检查第8行的对称性、行和$2^8$、交错和为0，以及@eq:bin-sum-squares。
3. 找出第7行最大的两个项和第8行最大的项，并与@prop:bin-unimodal比较。
:::

::: exercise exr:bin-lucas-small {level=1}
1. 第12行中哪些项是奇数？（以二进制表示为$12 = 1100$。）
2. 用卢卡斯定理求$\binom{20}{7}$模3的值。
3. 用卢卡斯定理求$\binom{30}{12}$模5的值，并用$\binom{30}{12} = 86\,493\,225$验证。
:::

::: exercise exr:bin-vandermonde-two-ways {level=2}
1. 用代数方法证明范德蒙恒等式@eq:bin-vandermonde：用@prop:bin-expansion展开$(1 + x)^m (1 + x)^n = (1 + x)^{m+n}$的两边，并比较$x^k$的系数。
2. 像@ex:bin-paths-midline中那样，用格路再证明一次：两边分别计的是什么集合？
3. 利用这个恒等式证明$\sum_{j} \binom{m}{j}\binom{n}{j} = \binom{m+n}{m}$。
:::

::: exercise exr:bin-sum-squares {level=2}
1. 证明@eq:bin-sum-squares、$\sum_{j=0}^{n} \binom{n}{j}^2 = \binom{2n}{n}$，通过格路法：将从$(0, 0)$到$(n, n)$的路径按它们穿过直线$x + y = n$的点进行分类。
2. 证明$\sum_{j} j \binom{n}{j}^2 = \frac{n}{2}\binom{2n}{n}$。（提示：利用对称性$j \mapsto n - j$。）
:::

::: exercise exr:bin-absorption {level=2}
1. 证明$\frac{1}{k+1}\binom{n}{k} = \frac{1}{n+1}\binom{n+1}{k+1}$，其中$0 \le k \le n$。
2. 由此推出$\sum_{k=0}^{n} \frac{1}{k+1}\binom{n}{k} = \frac{2^{n+1} - 1}{n+1}$。
3. 把@eq:bin-expansion从0到1积分，再证明第2部分的结果。
:::

::: exercise exr:bin-hockey-algebra {level=2}
1. 用帕斯卡法则，对$n$归纳证明@thm:hockey-stick。
2. 由第一个冰球棒恒等式和对称性，证明第二个冰球棒恒等式$\sum_{j=0}^{k} \binom{n + j}{j} = \binom{n + k + 1}{k}$。它在帕斯卡三角形中位于哪里？
3. 用冰球棒恒等式求$\sum_{j=1}^{n} j(j+1)(j+2)$。
:::

::: exercise exr:bin-even-subsets {level=2}
1. 证明$\binom{n}{0} + \binom{n}{2} + \binom{n}{4} + \dots = 2^{n-1}$，其中$n \ge 1$，方法是建立$[n]$的偶数大小子集与$[n - 1]$的所有子集之间的双射。
2. 设$n \ge 1$。把满足$i^2 = -1$的数$x = i$代入@eq:bin-expansion，求出$\binom{n}{0} - \binom{n}{2} + \binom{n}{4} - \dots$在$n = 4$和$n = 8$时的值。
:::

::: exercise exr:bin-chains {level=2}
一个集合$[n]$的极大链是一组序列$\varnothing = S_0 \subset S_1 \subset \dots \subset S_n = [n]$，满足$\lvert S_i \rvert = i$。在@fig:subset-layers中，它是从底角到顶角沿边走的一条路径。

1. 证明 $[n]$ 有 $n!$ 条极大链。
2. 设$S$是$[n]$的$k$元子集。证明恰好有$k!\,(n-k)!$条极大链经过$S$。
3. 再次用两种方法统计（极大链，链上的$k$元子集）这样的对，推出@eq:bin-factorial-formula。
:::

::: exercise exr:bin-catalan-paths {level=2}
1. 画出从$(0, 0)$到$(3, 3)$且不高于对角线的五条格路，并验证@cor:bin-paths-below在$m = n = 3$时成立。
2. 数出从$(0, 0)$到$(5, 3)$且从不高于对角线的路径条数。
3. 证明$\frac{1}{n+1}\binom{2n}{n} = \binom{2n}{n} - \binom{2n}{n+1}$，因此卡塔兰数是整数。
:::

::: exercise exr:bin-odd-entries {level=2}
1. 对$p = 2$使用卢卡斯定理，列出$k$中使$\binom{13}{k}$为奇数的所有取值。
2. 证明：第$n$行的所有项都是奇数，当且仅当对某个$j \ge 0$有$n = 2^j - 1$。
3. 证明第0行到第$2^j - 1$行一共有$3^j$个奇数项。这些行中奇数项占所有项的几分之几？当$j$增大时，这个比例怎样变化？
:::

::: exercise exr:bin-pascal-image {level=2 compute=true}
编写一个程序，打印帕斯卡三角形第0到$N - 1$行模$p$的结果。不能被$p$整除的项用深色标记，能被整除的项用浅色标记。只使用模$p$的加法，就像`examples/D1/binomial`中的`PascalMod`那样。

1. 画出$p = 2$和$N = 64$的三角形，并与@fig:sierpinski-pascal比较。
2. 画出$p = 3$和$N = 81$。描述这个规律，并用卢卡斯定理解释它。
3. 当$j = 1, 2, 3, 4$时，统计第0行到第$3^j - 1$行中不能被3整除的项数。猜一个公式并加以证明。
:::

::: exercise exr:bin-lean {level=2 lean=true}
在 Lean 中，用 Mathlib，`Nat.choose n k`表示$\binom{n}{k}$，`Nat.centralBinom n`表示$\binom{2n}{n}$。定理`Nat.add_choose_eq`说明`(m + n).choose k = ∑ ij ∈ Finset.antidiagonal k, m.choose ij.1 * n.choose ij.2`。这里求和遍历所有满足`i + j = k`的数对`(i, j)`。定理`Nat.four_pow_le_two_mul_self_mul_centralBinom`说明，对`0 < n`，有`4 ^ n ≤ 2 * n * n.centralBinom`。

1. 用反对角线求和的形式，在Lean中表述@thm:vandermonde，并证明它。
2. 在`(2 * n).choose n`的情形下，写出$n > 0$的上界$4^n \le 2n \binom{2n}{n}$，并证明它。（引理`Nat.centralBinom_eq_two_mul_choose`说明`n.centralBinom = (2 * n).choose n`。）
3. 第2部分的界限比@prop:central-binomial-bounds的下界更强还是更弱？
:::

::: lean exr:bin-lean
:::

::: exercise exr:bin-ballot {level=3 source=feller1968}
设 $a \ge b \ge 0$。在本练习中，$A$绝不能落后，但可以与 $B$持平。

1. 证明：在计数过程中，若$A$从未落在后面，则对应于从$(0, 0)$到$(a, b)$的格路，且这些路径永不触及直线$y = x + 1$。
2. 用反射原理证明，这样的顺序共有$\frac{a - b + 1}{a + 1}\binom{a + b}{a}$种。
3. 证明：每投一票后$A$都严格领先的投票顺序，恰好对应$A$在$a - 1$票对$b$票时从不落后的顺序。由此，再由第2部分证明@thm:ballot。
4. 在首次选举中，6票对4票，求$A$从未落后于对手的概率。
:::

::: exercise exr:bin-central-sharp {level=3}
设$P_n = \prod_{k=1}^{n} \frac{2k - 1}{2k}$，则由@eq:bin-central-product可得$\binom{2n}{n} = 4^n P_n$。

1. 使用$(2k - 1)(2k + 1) < (2k)^2$证明$P_n^2 < \prod_{k=1}^{n} \frac{2k-1}{2k+1} = \frac{1}{2n+1}$。
2. 对$k \ge 2$使用$(2k - 2)\,2k < (2k - 1)^2$，证明对$n \ge 1$有$P_n^2 \ge \frac{1}{4n}$。
3. 证明 $\frac{4^n}{2\sqrt{n}} \le \binom{2n}{n} \le \frac{4^n}{\sqrt{2n + 1}}$ 对 $n \ge 1$ 成立，并验证它在 $n = 10$ 时成立。
4. 证明：抛掷公平硬币$2n$次，恰好得到$n$次正面的概率随$n$增大而趋于0，但比$1/n^{0.6}$慢。
:::

::: exercise exr:bin-primes-product {level=3}
对$x \ge 1$，设$\Pi(x)$为所有满足$p \le x$的素数的乘积，其中$\Pi(1) = 1$。

1. 证明素数$p$与$m + 1 < p \le 2m + 1$的乘积能整除$\binom{2m+1}{m}$。
2. 证明$\binom{2m+1}{m} \le 4^m$。（提示：它在帕斯卡三角形第$2m + 1$行中出现两次。）
3. 对$x$作强归纳证明：对每个整数$x \ge 1$，都有$\Pi(x) < 4^x$。（提示：当$x = 2m + 1$为奇数时，在$m + 1$处把素数分开；当$x \ge 4$为偶数时，注意$x$不是素数。）
4. 推出：当$x \ge 4$时，满足$x/2 < p \le x$的素数$p$少于$2x/\log_2 (x/2)$个。
:::

::: exercise exr:bin-lucas {level=4 source=lucas1878}
本题证明卢卡斯定理的@thm:lucas。设$p$为素数，设$n$和$k$在$p$进制下的各位数字分别为$n_0, \dots, n_r$和$k_0, \dots, k_r$。

1. 用@prop:bin-prime-row证明
$$ (1 + x)^n \equiv \prod_{i=0}^{r} \bigl(1 + x^{p^i}\bigr)^{n_i} \pmod{p} . $$
2. 用@prop:bin-expansion把乘积的每个因式展开。证明展开后每一项都具有形式$\prod_i \binom{n_i}{c_i} x^{c_i p^i}$，其中对每个$i$都有$0 \le c_i \le n_i$。
3. 证明：两种不同的$(c_0, \dots, c_r)$选择会给出$x$的不同幂次。（提示：每个$c_i \le n_i \le p - 1$，所以$\sum_i c_i p^i$是一个$p$进制数，而$p$进制数字是唯一的。）
4. 比较两边$x^k$的系数，并证明该定理。当某些$k_i > n_i$发生时会怎样？
5. 用该定理证明：$\binom{pn}{pk} \equiv \binom{n}{k} \pmod{p}$对所有$n, k \ge 0$成立。
:::

## 谈谈它

- 选择本章中你既用计数法又用代数法证明过的恒等式。你会向一个怀疑该恒等式的友人展示哪种证明？为什么？
- 不等式$\binom{2n}{n} \le 4^n$舍去了第$2n$行的所有条目，只保留一项，却仍然给出了基数为4的正确上界。讨论为何如此粗糙的界却如此有用。
- 一家报纸报道，选举的获胜者在整个计票过程中始终领先。结合选票定理，讨论在什么情况下这令人惊讶，什么情况下并不令人惊讶。
- 观察@fig:sierpinski-pascal，以及@exr:bin-pascal-image中的三角形模3的图案。对于$p = 5$，你会有什么预期？用卢卡斯定理解释你的猜想，然后验证它。
- 帕斯卡三角形比帕斯卡本人更古老。查阅它在印度、波斯、中国和欧洲的历史，并与注释比较。
