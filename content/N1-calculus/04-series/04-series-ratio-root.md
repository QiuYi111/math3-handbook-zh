---
title: 比值审敛法与根值审敛法
---

等比级数是收敛级数的范例：每一项是前一项的固定比例$r$。许多级数只在长期才表现出这种特点。以$a_n = n/2^n$为例。它的各项是$\tfrac12, \tfrac24, \tfrac38, \tfrac4{16}, \tfrac5{32}, \dots$，相邻两项的比是
$$ \frac{a_{n+1}}{a_n} = \frac{n + 1}{2^{n+1}} \cdot \frac{2^n}{n} = \frac{n + 1}{2n} , $$
它依次是$1$、$0.75$、$0.667$、$0.625$、$0.6$（$n = 1, \dots, 5$），并趋于$\tfrac12$。从$n = 2$起，比值至多为$\tfrac34$，所以每一项至多是前一项的$\tfrac34$，各项不超过一个公比为$\tfrac34$的等比级数的对应项。因此该级数收敛。比值判别法把这一论证一次用于所有级数。

::: theorem thm:ratio-test (比值审敛法)
设 $a_n > 0$ 对所有 $n$ 成立，且设 $\dfrac{a_{n+1}}{a_n} \to q$，其中 $q$ 是一个实数或 $\infty$。

1. 若$q < 1$，则级数$\sum a_n$收敛。
2. 若$q > 1$或$q = \infty$，则级数$\sum a_n$发散。
3. 若$q = 1$，则该检验无法作出判断。
:::

::: proof
1. 任选一个数 $r$ 与 $q < r < 1$，例如 $r = (q + 1)/2$。由于比值趋于 $q$，存在一个 $N$ 满足 $a_{n+1}/a_n < r$ 对所有 $n \ge N$ 成立。然后 $a_{N+1} < r a_N$，$a_{N+2} < r^2 a_N$，且由归纳法得 $a_{N+k} < r^k a_N$ 对于 $k \ge 1$ 成立。级数 $\sum_k a_N r^k$ 是几何级数，其公比为 $0 < r < 1$，因此收敛，而 @thm:comparison-test 与 @prop:ser-tail 表明 $\sum a_n$ 也收敛。
2. 若$q > 1$，则存在$N$，使得$a_{n+1}/a_n > 1$对$n \ge N$成立。于是对所有$n \ge N$都有$a_n \ge a_N > 0$，因此各项不趋于0，级数由@prop:ser-terms-to-zero发散。情形$q = \infty$相同。
3. 对于$a_n = 1/n$和对于$a_n = 1/n^2$，比值$n/(n + 1)$和$n^2/(n + 1)^2$都趋近于1。第一个级数发散，第二个级数收敛。
:::

::: lean thm:ratio-test
:::

@fig:ser-ratio-cases展示了三种情况。当各项包含阶乘或幂$c^n$时，比值测试效果最佳，因为此时比值会约去表达式中的大部分内容。

::: figure fig:ser-ratio-cases {fig=n1-ratio-test-cases width=1}
比值$a_{n+1}/a_n$与水平1（虚线）对比。(a) $a_n = n/2^n$：比值趋于$\tfrac12$，级数收敛。(b) $a_n = 1/n$和$a_n = 1/n^2$：两个比值都从下方趋于1，但第一个级数发散，第二个收敛。(c) $a_n = 2^n/n^2$：比值趋于2，各项增大。
:::

::: example ex:ser-ratio (阶乘与幂)
1. 对于$a_n = \frac{2^n}{n!}$，$\frac{a_{n+1}}{a_n} = \frac{2}{n + 1} \to 0$，所以$\sum \frac{2^n}{n!}$收敛。同样的结论适用于$\sum \frac{c^n}{n!}$中的任意$c > 0$。特别地，$c^n/n! \to 0$由@prop:ser-terms-to-zero得出：阶乘的增长速度快于任何幂函数$c^n$。
2. 对于$a_n = \frac{n!}{n^n}$，
$$ \frac{a_{n+1}}{a_n} = \frac{(n + 1)!}{(n + 1)^{n+1}} \cdot \frac{n^n}{n!} = \frac{n^n}{(n + 1)^n} = \frac{1}{(1 + 1/n)^n} . $$
由@prop:e-limit-exists，分母趋于数$e \approx 2.718$，所以比值趋于$1/e < 1$，$\sum \frac{n!}{n^n}$收敛。
3. 对于$a_n = \frac{n^{10}}{3^n}$，比值是$\tfrac13 (1 + \tfrac1n)^{10} \to \tfrac13$。幂$n^{10}$无关紧要：$\sum n^{10}/3^n$收敛。
:::

::: example ex:ser-ratio-fails (比值判别法失效的情形)
对每一个$p$级数，$\frac{a_{n+1}}{a_n} = \bigl(\frac{n}{n + 1}\bigr)^p \to 1$。因此比值判别法无法区分$\sum 1/n$与$\sum 1/n^2$。对于以$n$为有理函数的项，如$\frac{n + 1}{n^3 - 2}$，其比值始终趋近于1，此时应使用与一个$p$级数（@prop:ser-limit-comparison）的极限比较法。
:::

## 根值审敛法

第二个测试通过$n$次方根直接比较$a_n$与$r^n$的大小。

::: proposition prop:ser-root-test (根值审敛法)
设 $a_n \ge 0$对所有 $n$成立，且设 $\sqrt[n]{a_n} \to q$。若 $q < 1$，则级数 $\sum a_n$收敛。若 $q > 1$，则发散。若 $q = 1$，该检验无法判断。
:::

::: proof
若$q < 1$，选取$r$并使用$q < r < 1$。对于$n \ge N$，我们有$\sqrt[n]{a_n} < r$，因此$a_n < r^n$，级数可与几何级数比较而收敛。若$q > 1$，则$\sqrt[n]{a_n} > 1$，于是$a_n > 1$对$n \ge N$成立，且各项不趋于0。对于$q = 1$，$p$-级数再次给出两个结果：$\sqrt[n]{n} \to 1$（@exr:ser-nth-root-n），因此$1/n$与$1/n^2$的根均趋于1。
:::

::: example ex:ser-root ($n$次方)
当$a_n = \bigl(\frac{n}{2n + 1}\bigr)^n$时，n次方根为$\frac{n}{2n + 1} \to \tfrac12$，所以级数收敛。当$a_n = \bigl(1 - \frac1n\bigr)^{n^2}$时，n次方根为$(1 - \frac1n)^n$，它趋于$1/e$（第16章），所以该级数也收敛。
:::

凡是比值判别法能判断的情形，根值判别法都能判断，并且还能判断更多情形（@exr:ser-root-stronger）。比值判别法通常更容易计算。

## 带保证误差的求和

一个检验级数是否收敛的测试。要计算其和，我们还需要知道部分和与真实和之间的偏差有多大。比值判别法的证明给出了这一点。假设对所有 $a_{k+1} \le q\,a_k$，有 $k \ge m$，且 $0 < q < 1$。对于 $n \ge m$，在 $n$之后的余项满足
$$ 0 \le L - s_n = a_{n+1} + a_{n+2} + \dots \le a_{n+1}(1 + q + q^2 + \cdots) = \frac{a_{n+1}}{1 - q} . $$ {#eq:ser-ratio-tail}
所以我们不断加项，直到误差界$a_{n+1}/(1 - q)$低于所需的容差。

::: algorithm alg:series-sum (按比值上界求部分和)
1. 输入：各项 $a_k > 0$，一个数 $q < 1$ 和一个下标 $m$，使得对所有 $k \ge m$ 都有 $a_{k+1} \le q\,a_k$，以及一个容差 $\tau > 0$
2. 设 $s = 0$
3. 对于$n = 1, 2, 3, \dots$
4. | 将$a_n$加到$s$上
5. | 若$n \ge m$且$a_{n+1}/(1 - q) \le \tau$，返回$s$及上界$a_{n+1}/(1 - q)$
:::

循环会停止，因为各项趋于0。由@eq:ser-ratio-tail，级数的和$L$满足$s \le L \le s + \tau$。Go 函数`RatioSum`就是这一算法。

```go file=examples/N1/series/series.go region=ratio
for n = 1; ; n++ {
    s += a(n)
    if n < m {
        continue
    }
    if bound = a(n+1) / (1 - q); bound <= tol {
        return s, bound, n
    }
}
```

::: example ex:ser-e-digits (计算 $e$)
第16章中我们证明了$e = \sum_{k=0}^\infty \frac{1}{k!}$。将各项写成$a_k = 1/(k - 1)!$的形式，适用于$k \ge 1$。然后得到$a_{k+1}/a_k = 1/k \le \tfrac12$对于$k \ge 2$，因此有$q = \tfrac12$和$m = 2$。该函数返回这些值：

| 容差 | $n$ | 部分和 $s$ | 误差界 $a_{n+1}/(1 - q)$ | 真实误差 $e - s$ |
|---|---|---|---|---|
| $10^{-2}$ | 6 | 2.716666666667 | $2.8 \times 10^{-3}$ | $1.6 \times 10^{-3}$ |
| $10^{-4}$ | 8 | 2.718253968254 | $5.0 \times 10^{-5}$ | $2.8 \times 10^{-5}$ |
| $10^{-6}$ | 10 | 2.718281525573 | $5.5 \times 10^{-7}$ | $3.0 \times 10^{-7}$ |
| $10^{-10}$ | 14 | 2.718281828447 | $2.3 \times 10^{-11}$ | $1.2 \times 10^{-11}$ |

十四项可得到十位正确小数。真实误差大约是误差界的一半，因为当$k$较大时，比值$1/k$远小于$q = \tfrac12$。更小的$q$若从更大的$m$起有效，就能给出更紧的界。
:::

::: pitfall pit:ser-ratio-below-one
比值判别法需要极限$q$小于1，而不仅仅要求每一项比值小于1。对于$a_n = 1/n$，虽然每一项比值$n/(n + 1)$都小于1，但这些比值可以无限接近于1，级数仍发散。该论证需要一个固定的$r < 1$，从某个项序号开始对所有比值进行上界约束。
:::

::: check chk:ser-ratio-root
1. 对$\sum \frac{n^2}{2^n}$、$\sum \frac{3^n}{n!}$和$\sum \frac{n!}{2^n}$应用比值判别法。
2. 对$\sum \bigl(\frac{2n}{3n + 1}\bigr)^n$应用根值判别法。
3. 对于$\sum \frac{1}{2^n}$，取$q = \tfrac12$和$m = 1$，@alg:series-sum做到第几项后，误差才不超过$\tau = 10^{-3}$？
:::
