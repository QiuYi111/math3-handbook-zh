---
title: 练习
---

::: exercise exr:cpl-recursions {level=1}
证明每个数列是单调且有界的，并求其极限。按照@ex:cpl-sqrt-recursion的三个步骤进行。

1. $a_1 = 1$ 和 $a_{n+1} = (a_n + 6)/3$。
2. $a_1 = 0$ 和 $a_{n+1} = \sqrt{6 + a_n}$。
3. $a_1 = \tfrac12$ 和 $a_{n+1} = a_n^2$。
:::

::: exercise exr:cpl-divergence {level=1}
证明每一序列发散。找出两个极限不同的子列，或一个无界的子列。

1. $a_n = (-1)^n \, n / (n + 1)$.
2. $a_n = \cos(2 n \pi / 3)$.
3. $a_n = \sin(n \pi / 4) + 1/n$.
4. $a_n = n \sin^2(n \pi / 2)$.
:::

::: exercise exr:cpl-limsup-compute {level=1}
对每个数列求 $\sup_n a_n$、$\inf_n a_n$、$\limsup a_n$ 和 $\liminf a_n$。说明上确界和下确界是否为数列中的项。

1. $a_n = (-1)^n (2 - 1/n)$.
2. $a_n = (-1)^{n(n+1)/2}$.
3. $a_n = r_n (1 + 1/n)$，其中$r_n \in \{0, 1, 2\}$是$n$除以3的余数。
:::

::: exercise exr:cpl-cauchy-check {level=1}
从@def:cauchy-sequence，或借助@prop:cpl-geometric-steps，判断哪些数列是柯西数列。

1. $a_n = (n + 1)/n$.
2. $a_n = (-1)^n$.
3. $a_n = \sum_{k=1}^{n} 1/k!$. 使用 $(n+1)! \ge 2^n$.
4. $a_n = \sum_{k=1}^{n} 1/\sqrt{k}$.
:::

::: exercise exr:cpl-e-variants {level=2}
从@def:euler-number和极限的代数运算法则求出每个极限。

1. $(1 + 1/n)^{2n}$.
2. $(1 + 1/n)^{n + 5}$.
3. $(1 - 1/n)^n$。写出$1 - 1/n = (n - 1)/n$，并与$f_{n-1}$比较。
4. $(1 + 1/(2n))^n$。把它平方，并利用@exr:seq-root-limit。
:::

::: exercise exr:cpl-e-bounds {level=2}
1. 利用$e_n < e < f_n$证明$2.5 < e < 3$。每个界需要用到多大的$n$？
2. 对于哪些$n$，@eq:cpl-e-bounds能将$e$精确到$10^{-3}$？
3. 证明$e$对任何$n$都不具有$f_n$或$e_n$的形式。
:::

::: exercise exr:cpl-heron-compute {level=2 compute=true}
用手算，或者用@sec:cpl-monotone中的`Heron`，对精确分数做赫隆迭代。

1. 计算 $c = 10$ 和 $x_1 = 3$ 时的 $x_1, \dots, x_4$，以及缺陷 $x_n^2 - 10$。
2. 对$c = 5$和$x_1 = 2$做同样的事。
3. 从$x_1 = 1$开始计算$c = 10$。为什么$x_2$比$x_1$差得多？要回到低于$3.2$需要多少步？
4. 使用@eq:cpl-heron-error证明$x_{n+1} - \sqrt{c} \le (x_n - \sqrt{c})^2 / (2 \sqrt{c})$对$n \ge 2$成立。对于$c = 10$，$x_4$有几位正确小数？
:::

::: exercise exr:cpl-pell-recursion {level=2}
设 $a_1 = 0$ 和 $a_{n+1} = 1/(2 + a_n)$。

1. 计算 $a_1$ 到 $a_6$ 的分数形式。数列是否单调？
2. 证明 $0 \le a_n \le \tfrac12$ 和 $\lvert a_{n+1} - a_n \rvert \le \tfrac14 \lvert a_n - a_{n-1} \rvert$ 对于 $n \ge 2$ 成立。
3. 使用@prop:cpl-geometric-steps证明$(a_n)$收敛，并求其极限。
:::

::: exercise exr:cpl-nested-roots {level=2}
设 $c > 0$、$a_1 = \sqrt{c}$ 和 $a_{n+1} = \sqrt{c + a_n}$。证明 $(a_n)$ 趋于 $\tfrac12 (1 + \sqrt{1 + 4c})$。对于 $c = 2$，这是 @ex:cpl-sqrt-recursion 但起始值不同。$c = 6$ 和 $c = 12$ 的极限分别是多少？
:::

::: exercise exr:cpl-subsequence-tests {level=2}
1. 设$(a_n)$为单调的，且某子列收敛于$L$。证明$a_n \to L$。
2. 设$(a_n)$有界，并假设每个收敛子列都趋于同一个$L$。证明$a_n \to L$。提示：若不然，找出一个$\varepsilon > 0$和一个与$L$的距离始终至少为$\varepsilon$的子列，再对它用@thm:bolzano-weierstrass。
3. 举例说明：数列无界时，第2部分不成立。
:::

::: exercise exr:cpl-limsup-sum {level=3}
设$(a_n)$和$(b_n)$有界。

1. 证明 $\limsup (a_n + b_n) \le \limsup a_n + \limsup b_n$。
2. 举一个不等式为严格的情形。
3. 证明若$(b_n)$收敛，则等号成立。
4. 证明 $\liminf a_n = -\limsup (-a_n)$。
:::

::: exercise exr:cpl-subsequential-limits {level=3}
设$(a_n)$有界，设$E$为$(a_n)$的所有收敛子列的极限组成的集合。

1. 求 $E$ 对于 $a_n = (-1)^n (1 + 1/n)$、对于 $a_n = 1/n$，以及对于序列 @exr:cpl-limsup-compute的第3部分。
2. 证明$\limsup a_n$是$E$中的最大元素。
3. 证明$E$是闭集：若$x_k \in E$对所有$k$成立且$x_k \to x$，则$x \in E$。
4. 找出一个具有$E = [0, 1]$的数列。
:::

::: exercise exr:cpl-mct-implies-complete {level=3}
设$F$是一个具有阿基米德性质的有序域，其中每一个有上界的递增数列都收敛。证明$F$是完备的：每一个非空且有上界的集合$A \subseteq F$都有上确界。
:::

::: exercise exr:cpl-cauchy-implies-complete {level=3}
设$F$是一个具有阿基米德性质且每条柯西序列都收敛的有序域，证明$F$是完备的。使用@exr:cpl-mct-implies-complete中的区间。
:::

::: exercise exr:cpl-root-test-limsup {level=3}
设$a_n \ge 0$和$q = \limsup \sqrt[n]{a_n}$，其中$q$为有限值。

1. 证明：当$q < 1$时$\sum a_n$收敛，当$q > 1$时发散。使用@prop:limsup-characterization。
2. 设当$n$为偶数时$a_n = 2^{-n}$，当$n$为奇数时$a_n = 3^{-n}$。证明$\sqrt[n]{a_n}$没有极限，求$q$，并判断$\sum a_n$是否收敛。
:::

::: exercise exr:cpl-sin-n-dense {level=4 source=hardy2008}
证明每一个数$y \in [-1, 1]$都是$(\sin n)$的一个子列的极限。特别地，$\limsup \sin n = 1$和$\liminf \sin n = -1$也是如此。可利用$\pi$是无理数这一事实，该结论在第16章中已证明。主要步骤是克罗内克定理（1884年）的一个情形[@hardy2008，第23章]：对于整数$n \ge 1$和$m$，数$n - 2\pi m$可以任意接近每一个实数。从鸽巢原理出发：在$k / (2\pi)$的$k = 1, \dots, N + 1$个分数部分中，有两个彼此相差不超过$1/N$。
:::

## 讨论一下

- 解释给朋友为何单调收敛定理在$\mathbb{Q}$中不成立。用赫隆数列$\tfrac32, \tfrac{17}{12}, \tfrac{577}{408}$作为例子。
- 复利产生$(1 + 1/n)^n$。讨论银行若每秒加计利息时会支付多少，以及为何金额不会无限制增长。
- 二分法对@thm:bolzano-weierstrass的证明，并不能给出计算极限的方法。讨论这样的证明是否与能算出极限的证明一样好。电脑能跟随这种证明吗？
- 比较本章中的三种完备性形式：单调收敛性、波尔扎诺-魏尔斯特拉斯定理和柯西准则。你会选择哪一种作为公理？为什么？
- 一个小项目：在浮点数下运行海伦迭代法计算$\sqrt{2}$，并观察缺陷$x_n^2 - 2$。经过多少步后它停止下降？为什么？
