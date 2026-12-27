---
title: 划分数的增长
---

第五章的划分数$p(n)$比$n$的任何次幂增长得都快，但比任何满足$K > 1$的$K^n$增长得都慢。其生成函数$P(z) = \prod_m 1/(1 - z^m)$的半径为1，所以增长率为1；单位圆上凡有某个$z^m = 1$成立的点都是奇点。@sec:acf-poles和@sec:acf-singularity的方法用不上。@sec:acf-saddle-bound的鞍点界给出了上界$\log p(n) \le \pi\sqrt{2n/3}$；本节说明它的阶和常数都是正确的。

## 一个下界

::: proposition prop:acf-partition-lower (划分的下界) {lean="none: `p(n` 的一个显式下界)`, long"}
对所有 $n \ge 1$, $\log p(n) \ge 2\sqrt n - 2 \log n - 6$。
:::

::: proof
对于$n < 4$，右边是负数，且$p(n) \ge 1$。设$n \ge 4$和$k = \lfloor \sqrt n \rfloor \ge 2$。把$n$分成$k$个部分的组合，将各部分排序后得到一个有$k$部分的划分，而同一个划分至多对应$k!$个组合。这样的组合共有$\binom{n-1}{k-1}$个，所以
$$ p(n) \ge \frac{1}{k!} \binom{n-1}{k-1} \ge \frac{(n - k)^{k-1}}{k! \, (k - 1)!} \ge \frac{(n - k)^{k-1}}{(k!)^2} . $$
将和 $\log 2 + \dots + \log(k - 1)$ 与从 1 到 $k$ 的积分 $\log x$ 相比较：得到 $\log k! \le \log k + k \log k - k + 1$。由于 $n \ge k^2$，因此有 $n - k \ge k^2 (1 - 1/k)$，而对 $0 \le u \le \tfrac12$ 使用 $\log(1 - u) \ge -2u$ 得到 $\log(n - k) \ge 2 \log k - 2/k$。所以
$$ \log p(n) \ge (k - 1)(2\log k - 2/k) - 2 \bigl( (k + 1) \log k - k + 1 \bigr) \ge 2k - 4 \log k - 4 . $$
由$k > \sqrt n - 1$和$\log k \le \tfrac12 \log n$可知，这至少为$2\sqrt n - 2\log n - 6$。
:::

所以$\log p(n)$介于$2\sqrt n - O(\log n)$和$2.565\sqrt n$之间。下界只计算了大约有$\sqrt n$个部分的划分，而$n$的典型划分大约有$\frac{\sqrt{6n}}{2\pi} \log n$个部分，这就是下界损失了常数的原因。更精细的计数可以给出完整结果。

::: theorem thm:acf-partition-log (p(n) 的对数) {lean="none: rests on the two bounds"}
$\log p(n) \sim \pi \sqrt{2n/3}$.
:::

上界是@prop:acf-partition-bound。P. Erdős在1942年给出了下界的初等证明[@erdos1942]。他从恒等式$n \, p(n) = \sum_{k=1}^{n} \sigma(k) \, p(n - k)$出发，其中$\sigma(k)$是$k$的约数之和，并通过对$n$归纳证明了$p(n) \ge e^{(c - \varepsilon)\sqrt n}$，其中$c = \pi\sqrt{2/3}$。这里不重复证明。@thm:acf-partition-log中的收敛很慢：商$\log p(n) / \bigl(\pi\sqrt{2n/3}\bigr)$在$n = 100$时为$0.74$，在$n = 1000$时为$0.89$。原因是下一个定理中的因子$1/n$：对这些$n$，它的对数与$\sqrt n$相比并不小。

## 哈代与拉马努金的公式

::: theorem thm:acf-hardy-ramanujan (哈代与拉马努金) {lean="none: the circle method, long"}
$$ p(n) \sim \frac{1}{4\sqrt3 \, n} \, e^{\pi \sqrt{2n/3}} . $$ {#eq:acf-hardy-ramanujan}
:::

哈代与拉马努金于1918年证明了这一点@hardyramanujan1918，我们在此不给出证明。他们的方法是圆上的鞍点法，具有一种新特征。函数$P(r e^{i\theta})$不仅在$\theta = 0$附近很大，而且在每个角度$2\pi h/k$附近也很大，因为$P$在所有单位根处有奇点。最大的贡献来自$\theta = 0$，它给出@eq:acf-hardy-ramanujan。其他单位根的贡献呈指数级更小，哈代与拉马努金将它们以级数形式相加。每一项都来自函数$P$在映射$z \mapsto e^{2\pi i h/k} z$下的函数方程，这属于模形式理论。下表将该公式与由@thm:ptid-euler-recurrence的递推关系计算出的精确值进行比较。

| $n$ | $p(n)$ | @eq:acf-hardy-ramanujan | 比例 |
| --- | --- | --- | --- |
| 10 | 42 | 48.10 | 1.145 |
| 50 | 204226 | $2.176 \cdot 10^{5}$ | 1.065 |
| 100 | 190569292 | $1.993 \cdot 10^{8}$ | 1.046 |
| 200 | 3972999029388 | $4.100 \cdot 10^{12}$ | 1.032 |
| 1000 | $2.406 \cdot 10^{31}$ | $2.440 \cdot 10^{31}$ | 1.014 |

比值以$1 + c/\sqrt n$的方式趋近于1，其中$c \approx 0.44$。@fig:acf-partitions画出了取对数后的结果。由@prop:acf-partition-bound得到的界$\pi\sqrt{2n/3}$比$\log p(n)$高出约$\log(4\sqrt3 \, n)$，而@eq:acf-hardy-ramanujan的对数与$\log p(n)$几乎无法区分。

::: figure fig:acf-partitions {fig=d2-acf-partitions width=0.9}
$p(n)$的对数用点表示，$n$取到1000，并画出三条曲线：上界$\pi\sqrt{2n/3}$；哈代与拉马努金公式的对数，用彩色标出；下界$2\sqrt n - 2\log n - 6$，用虚线标出。哈代与拉马努金公式落在这些点上。
:::

同样的步骤适用于许多乘积。分成互不相同部分的划分数有生成函数$\prod_m (1 + z^m)$，把$\sum_m \log(1 + e^{-mt})$与一个积分作比较，可得其个数$q(n)$满足$\log q(n) \le \pi\sqrt{n/3}$，见@exr:acf-distinct-parts。

函数`Compare`位于`examples/D2/asymptotics`，它把本章的精确计数与对应的渐近形式并列打印出来。它用`examples/D2/series`的级数和`examples/D2/partitions`的划分数计算精确值，用`float64`中的对数计算渐近形式：

::: algorithm alg:acf-compare (精确值与渐近形式)
1. 一个由精确整数构成的序列$a_n$以及一个函数$\ell(n)$，该函数是其渐近形式的对数。
2. 对大小列表中的每个$n$：
3. | $\lambda \gets \log a_n$，来自整数 $a_n$的各位数字
4. | 打印$n$和$\exp\bigl(\ell(n) - \lambda\bigr)$，即该形式与$a_n$之比
:::

```go file=examples/D2/asymptotics/compare.go region=compare
for _, n := range ns {
    lambda := LogBig(a[n])
    ratio := Ratio(a[n], logForm(n))
    fmt.Fprintf(w, "%5d  log a_n = %10.4f  form/a_n = %.6f\n", n, lambda, ratio)
}
```

::: check chk:acf-partitions
1. 检查 @prop:acf-partition-bound 和 @prop:acf-partition-lower 对于 $n = 10$，使用 $p(10) = 42$。
2. 计算$n = 5$中@eq:acf-hardy-ramanujan与$p(n)$的比值，使用$p(5) = 7$。
3. $p(1000)$有多少位十进制数字？这由@eq:acf-hardy-ramanujan决定。
:::
