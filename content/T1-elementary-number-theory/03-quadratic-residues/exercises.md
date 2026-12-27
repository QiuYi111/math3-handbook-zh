---
title: 练习
---

::: exercise exr:qres-list {level=1}
列出模 11、19 和 23 的二次剩余，并验证每个列表都有 $(p - 1)/2$ 个元素。在这些素数中，哪些模 $-1$ 是二次剩余？
:::

::: exercise exr:qres-euler-compute {level=1}
用欧拉准则计算 $\left(\frac{3}{17}\right)$、$\left(\frac{5}{19}\right)$、$\left(\frac{6}{23}\right)$ 和 $\left(\frac{-2}{13}\right)$。用反复平方的方法计算每个幂。
:::

::: exercise exr:qres-solve-11 {level=1}
用 @prop:qres-root-3-mod-4 解 $x^2 \equiv 5 \pmod{11}$。证明 $x^2 \equiv 7 \pmod{11}$ 无解。
:::

::: exercise exr:qres-gauss-count {level=1}
用高斯引理计算 $\left(\frac{3}{13}\right)$ 和 $\left(\frac{7}{13}\right)$。在每种情况下给出数 $\mu$。
:::

::: exercise exr:qres-three-table {level=2}
从 @fig:qres-pattern 或表中，找出满足 $5 \leq p < 50$ 的素数 $\left(\frac{3}{p}\right) = 1$。猜一个关于 $p$ 模 12 的规律。第 4 章将证明这个规律。
:::

::: exercise exr:qres-8k7 {level=2}
设 $p_1, \dots, p_r$ 是素数，且 $\equiv 7 \pmod 8$。令 $N = (p_1 \cdots p_r)^2 - 2$。证明 $N$ 的每个素因子 $q$ 都满足 $q \equiv \pm 1 \pmod 8$，并且至少有一个满足 $q \equiv 7 \pmod 8$。由此推出有无穷多个素数 $\equiv 7 \pmod 8$。
:::

::: exercise exr:qres-product {level=2}
设 $p$ 为奇素数。证明在 $1, \dots, p - 1$ 中，二次剩余的乘积为 $\equiv (-1)^{(p+1)/2} \pmod p$。非二次剩余的乘积是什么？对 $p = 7$ 和 $p = 13$ 分别验证。
:::

::: exercise exr:qres-lift-7 {level=2}
解$x^2 \equiv 2 \pmod 7$，并将解提升到$x^2 \equiv 2 \pmod{49}$和$x^2 \equiv 2 \pmod{343}$，如@sec:qres-mod-n所示。
:::

::: exercise exr:qres-quadratic-congruence {level=2}
通过配方法解 $2x^2 + 3x + 4 \equiv 0 \pmod{13}$。求 $x^2 \equiv 49 \pmod{120}$ 的解的个数，其中 @prop:qres-mod-n-count。
:::

::: exercise exr:qres-three-by-gauss {level=3}
设 $p > 3$ 为素数。证明高斯引理中关于 $a = 3$ 的数 $\mu$ 等于 $\lfloor p/3 \rfloor - \lfloor p/6 \rfloor$。由此推出 $\left(\frac{3}{p}\right) = 1$ 当且仅当 $p \equiv \pm 1 \pmod{12}$。
:::

::: exercise exr:qres-minus-three {level=3}
设 $p > 3$ 为素数。

1. 证明 $\left(\frac{-3}{p}\right) = 1$ 当且仅当存在模 $p$ 的 3 阶单位 $x$。用 $(2x + 1)^2 = 4(x^2 + x + 1) - 3$ 证明。
2. 由此推出 $\left(\frac{-3}{p}\right) = 1$ 当且仅当 $p \equiv 1 \pmod 6$。
3. 设 $N = (2 p_1 \cdots p_r)^2 + 3$。证明有无穷多个素数 $\equiv 1 \pmod 6$。
:::

::: exercise exr:qres-consecutive {level=3}
设 $p$ 为奇素数。证明：满足 $1 \leq a \leq p - 2$ 且 $a$ 和 $a + 1$ 都是二次剩余的 $a$ 的个数为 $\bigl(p - 4 - \left(\frac{-1}{p}\right)\bigr)/4$。从 $\bigl(1 + \left(\frac{a}{p}\right)\bigr)\bigl(1 + \left(\frac{a+1}{p}\right)\bigr)$ 的和出发，并用 @prop:qres-quadratic-sum 计算 $\sum_a \left(\frac{a(a+1)}{p}\right)$。
:::

::: exercise exr:qres-five-mod-eight {level=3}
设 $p \equiv 5 \pmod 8$ 为素数，$a$ 是模 $p$ 的二次剩余。证明 $a^{(p-1)/4} \equiv \pm 1$。如果它是 $+1$，证明 $x = a^{(p+3)/8}$ 满足 $x^2 \equiv a$。如果它是 $-1$，证明 $x = 2a (4a)^{(p-5)/8}$ 满足，其中 $\left(\frac{2}{p}\right) = -1$。用这种方法解 $x^2 \equiv 10 \pmod{13}$。
:::

::: exercise exr:qres-mod-n-count {level=3}
设 $n > 2$。证明 $x^2 \equiv 1 \pmod n$ 恰好有两个解，当且仅当 $n$ 为 4、$p^k$ 或 $2 p^k$，且 $p$ 为奇素数。与第2章中具有原根的模数列表比较。
:::

::: exercise exr:qres-gauss-two {level=4 source=gauss1801}
高斯在第一次证明 2 是模奇素数 $p \equiv \pm 3 \pmod 8$ 的二次非剩余时，还没有高斯引理 [@gauss1801]。他用了下面这样的论证。假设 $p$ 是最小的素数 $\equiv \pm 3 \pmod 8$，使得 2 是这个素数的二次剩余。

1. 证明：对奇数 $x$，若 $0 < x < p$ 且存在某个 $0 < m < p$，则 $x^2 - 2 = pm$。
2. 证明 $m \equiv \pm 3 \pmod 8$，且 $m$有一个质因数 $q \equiv \pm 3 \pmod 8$满足 $q < p$。
3. 推出 2 是模 $q$的剩余，与 $p$的选择矛盾。
:::

::: exercise exr:qres-burgess {level=4 source=burgess1957}
本题说明 Vinogradov 和 Burgess 的界背后的思想。

1. 设 $y < n_p$。证明所有小于 $p$ 且其质因数均不超过 $y$ 的数都是模数的剩余。
2. 当 $p = 366791$ 时，不超过 41 的每个素数都是二次剩余。统计小于 $p$ 且所有质因数都不超过 41 的数有多少个，并与 $(p - 1)/2$ 个二次剩余比较。
3. 假设两个事实：$\bigl| \sum_{n \leq x} \left(\frac{n}{p}\right) \bigr| < \sqrt{p} \ln p$（Pólya–Vinogradov 不等式）；对 $1 \leq u \leq 2$，在 $(x^{1/u}, x]$ 中有素因子的 $n \leq x$ 的个数约为 $x \ln u$。设 $n_p > x^{1/u}$，且 $u < \sqrt{e}$。证明 $\sum_{n \leq x} \left(\frac{n}{p}\right)$ 至少约为 $(1 - 2 \ln u) x$。由此推出 Vinogradov 的界：$n_p < p^{c}$，对每个 $c > 1/(2\sqrt{e})$ 和足够大的 $p$ 成立。
:::

::: exercise exr:qres-least-nonresidue-compute {level=2 compute=true}
用 `qres` 中的函数 `LeastNonresidue`，对每个奇素数 $p < 10^6$ 计算 $n_p$。哪个素数对应的 $n_p$ 最大？列出 $n_p$ 创下新纪录的素数。满足 $n_p = 2$ 的素数占多少比例？$n_p$ 的平均值是多少？将最大值与 $\sqrt{p} + 1$ 和 $2 (\ln p)^2$ 比较。
:::
