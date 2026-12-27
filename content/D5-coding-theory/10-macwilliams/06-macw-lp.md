---
title: 线性规划界
---

长度为$n$、最小距离为$d$的码最多可以有多大？这个码不必是线性的，所以我们数码字对。

::: definition def:macw-distance-distribution (距离分布)
设$C$是一个非空的词集，其中每个词的长度为$n$，字母表有$q \ge 2$个字母。它的距离分布是$(A_0, \dots, A_n)$，其中$A_i$等于$1/|C|$乘以满足$d(u, u') = i$的词对$(u, u') \in C \times C$的个数。
:::

::: lean def:macw-distance-distribution
:::

仍有$A_0 = 1$和$\sum_i A_i = |C|$。各$A_i$都是平均值，因此不必是整数。对于线性码，$d(u, u') = \operatorname{wt}(u - u')$，且每个码字都以$|C|$种方式表示为一个差。所以距离分布就是权分布。非线性码没有对偶码，但变换仍然有意义。

::: proposition prop:macw-lp-nonnegative (变换是非负的)
设$(A_i)$是一个非空码的距离分布，码长为$n$，字母表有$q$个字母。则当$0 \le k \le n$时，$\sum_{i=0}^{n} A_i K_k(i) \ge 0$。
:::

::: proof
将字母命名为$0, 1, \dots, q - 1$，并按模$q$运算。距离不变，且$q$不必是素数幂。取$\omega = e^{2\pi i/q}$。当$a \not\equiv 0$时，几何和$\sum_{b=0}^{q-1} \omega^{ab}$为0。@eq:macw-word-transform的证明没有用到别的，所以$\sum_{\operatorname{wt}(v) = k} \omega^{u \cdot v} = K_k(\operatorname{wt}(u))$。因此
$$ |C| \sum_{i} A_i K_k(i) = \sum_{u, u' \in C} \; \sum_{\operatorname{wt}(v) = k} \omega^{(u - u') \cdot v} = \sum_{\operatorname{wt}(v) = k} \Bigl| \sum_{u \in C} \omega^{u \cdot v} \Bigr|^2 \ge 0 . $$ {#eq:macw-square}
:::

::: lean prop:macw-lp-nonnegative
:::

所以未知数$A_d, \dots, A_n$满足一组线性不等式。线性规划就是在一些线性不等式条件下，使一个线性函数最大；这里这个函数是它们的和。

::: theorem thm:macw-lp (Delsarte 线性规划界) {lean="none: rests on prop:macw-orthogonality"}
设$q \ge 2$，$1 \le d \le n$。

1. $A_q(n, d)$不超过$1 + x_d + \dots + x_n$在所有满足下面条件的实数$x_i \ge 0$上的最大取值：
$$ K_k(0) + \sum_{i=d}^{n} x_i K_k(i) \ge 0 \qquad (1 \le k \le n) . $$ {#eq:macw-lp}
2. 设$\beta = 1 + \beta_1 K_1 + \dots + \beta_n K_n$，其中所有$\beta_k \ge 0$，并假设当$i = d, \dots, n$时$\beta(i) \le 0$。那么$A_q(n, d) \le \beta(0)$。
3. 若$q = 2$且$d$为偶数，则两部分中都只需考虑偶数$i$。

第1部分中的数是**线性规划界**。
:::

::: proof
1. 设$C$是一个码，有$A_q(n, d)$个码字，距离至少为$d$。由@prop:macw-lp-nonnegative，它的数$x_i = A_i$满足这些不等式，并且$1 + \sum x_i = |C|$。最大值存在：由@eq:macw-generating，在$z = 1$处，所有$K_k(i)$对$k$求和，当$i \ge 1$时为0，当$q^n$时为$i = 0$。所以这些不等式相加得到$q^n - (1 + \sum x_i) \ge 0$。解集是闭且有界的，并且包含$x = 0$。

2. 对于同一个码，
$$ |C| = \sum_i A_i K_0(i) \le \sum_i A_i \beta(i) = \beta(0) + \sum_{i=d}^{n} A_i \beta(i) \le \beta(0) . $$ {#eq:macw-dual-certificate}

3. 由@lem:cbd-change-length得$A_2(n, d) = A_2(n - 1, d - 1)$。在长度为$n - 1$的最大码的每个词后添加一个校验位。新码有$A_2(n, d)$个偶权词，所以它的所有距离都是偶数，且至少为$d$。两个证明都使用这个码。
:::

多项式$\beta$是一个证书。程序可以用任何方法找到它，另一个程序检查各符号。

::: example ex:macw-plotkin (Plotkin界)
设$qd > (q - 1)n$，取$\beta = 1 + K_1/(qd - (q - 1)n)$。由于$K_1(i) = (q - 1)n - qi$递减，当$i \ge d$时$\beta(i) \le \beta(d) = 0$。取$\theta = 1 - 1/q$时，界为$\beta(0) = d/(d - \theta n)$。这又是@thm:cbd-plotkin。
:::

::: algorithm alg:macw-lp (线性规划界)
1. $n$、$q$以及允许的距离列表
2. 写出不等式@eq:macw-lp，为每个$k$引入一个新变量，表示两边之差，并从$x = 0$开始
3. 当某个等于0的变量能使和增大时：取第一个这样的变量，增大它直到另一个变量变为0，并解出新一组非零变量对应的方程
4. 输出：值，以及和最后形式中的数$\beta_k$
:::

这是用精确分数进行的单纯形法。取第一个变量（即使有几个同时变为0时也这样做）是 Bland 规则，它能防止无限循环。接下来的清单检查证书，其中`y[k]`对应$\beta_k$，`at(i)`对应$\beta(i)$。

```go file=examples/D5/weights/weights.go region=certify
at := func(i int) *big.Rat {
    s := new(big.Rat)
    for k, c := range y {
        s.Add(s, new(big.Rat).Mul(c, new(big.Rat).SetInt(table[k][i])))
    }
    return s
}
ok = y[0].Cmp(big.NewRat(1, 1)) == 0
for _, c := range y {
    ok = ok && c.Sign() >= 0
}
for _, i := range dist {
    ok = ok && at(i).Sign() <= 0
}
```

表中给出了一些$q = 2$的值，以及 A. E. Brouwer [@brouwer2026] 表中最知名的上界。

| $(n, d)$ | $(8, 4)$ | $(9, 4)$ | $(13, 6)$ | $(17, 8)$ | $(20, 8)$ | $(24, 8)$ |
|:--|:--|:--|:--|:--|:--|:--|
| 线性规划 | $16$ | $25.6$ | $40$ | $50.7$ | $290.6$ | $4096$ |
| 最佳上界 | $16$ | $20$ | $32$ | $36$ | $256$ | $4096$ |

对于$(24, 8)$，界是$\mathcal{G}_{24}$的大小，所以长度为24、且$d = 8$的码不可能更大，无论线性与否。对于$(9, 4)$，程序给出25，而@fig:cbd-opening中数值20的证明需要更多的内容 [@best1978]。

## 长码

对每个$n$选取一个$\beta$就得到一条曲线。R. J. McEliece 及其合作者针对$q = 2$找到了两条。第一条是@prop:cbd-mrrw，第二条至少一样好。

::: proposition prop:macw-mrrw (McEliece、Rodemich、Rumsey 和 Welch 的第二个界，表述为) {lean="none: the second linear programming bound of McEliece, Rodemich, Rumsey and Welch is not in Mathlib; the book gives no proof"}
设当$0 \le s \le 1$时$g(s) = h\bigl( \frac{1}{2} (1 - \sqrt{1 - s}) \bigr)$，其中二元熵函数为$h$。当$0 < \delta < 1/2$时，
$$ \alpha_2(\delta) \le \min_{0 \le u \le 1 - 2\delta} \bigl( 1 + g(u^2) - g(u^2 + 2\delta u + 2\delta) \bigr) . $$ {#eq:macw-mrrw}
:::

在$u = 1 - 2\delta$处，括号中的量就是@eq:cbd-mrrw的右边，在$u = 0$处是 Elias-Bassalygo 界。因此新曲线在两者之下。按我们的计算，它只在$\delta < 0.273$（@fig:macw-lp）处与@eq:cbd-mrrw不同。在$\delta = 0.1$处，它给出$0.693$，而 Elias-Bassalygo 界为$0.702$。2026年8月，这两个界都略微改进了 [@barg2026]。

::: figure fig:macw-lp {fig=d5-macw-lp width=1}
左：第4章中二元长码的四个界，包括@prop:macw-mrrw的第二个界。右：与 Elias-Bassalygo 曲线之差，负值表示界更好。
:::

::: check chk:macw-lp
1. 计算码$\{000, 001, 011\}$的距离分布。
2. 设$d$为偶数，$q = 2$，$n < 2d$。哪一个$\beta$证明了$A_2(n, d) \le 2d/(2d - n)$？
3. 程序返回$\beta_1, \dots, \beta_n$，其中一个等于$-10^{-12}$。这证明了什么？
:::
