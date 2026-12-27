---
title: 电脑中的数字
---

在Go中，执行`a, b := 0.1, 0.2`后，语句`fmt.Println(a+b == 0.3, a+b)`会打印出`false 0.30000000000000004`。$0.1$的二进制展开$0.000110011001100\ldots$是无限小数，所以计算机存储一个接近它的数。存储的数值为
$$ \begin{aligned} \operatorname{fl}(0.1) &= 0.1000000000000000055511151231257827021181583404541015625 , \\ \operatorname{fl}(0.2) &= 0.200000000000000011102230246251565404236316680908203125 , \end{aligned} $$
都略大了一些。它们的和介于两个可存储的数之间，计算机保留较大的那个，$0.3000000000000000444\ldots$，而存储的$0.3$是较小的那个，$0.2999999999999999888\ldots$。本节讲可存储的数，下一节证明它们与所替代的实数能相差多少。

## 浮点数系统

N1介绍过`float64`的数（@def:num-float）。其他格式只在四个参数上不同，所以我们一并给出定义。

::: definition def:flp-system (浮点数系统)
设$\beta \ge 2$和$p \ge 1$为整数，设$e_{\min} < e_{\max}$为整数。浮点数系统$F(\beta, p, e_{\min}, e_{\max})$是实数的集合。
$$ x = \pm (d_0 . d_1 d_2 \ldots d_{p - 1})_\beta \cdot \beta^{e} = \pm \Bigl( d_0 + \frac{d_1}{\beta} + \dots + \frac{d_{p - 1}}{\beta^{p - 1}} \Bigr) \beta^{e} , $$ {#eq:flp-system}
由数字$d_i \in \{0, 1, \dots, \beta - 1\}$和一个指数$e_{\min} \le e \le e_{\max}$构成。若$d_0 \ne 0$，则该数为正规数。若$d_0 = 0$且$e = e_{\min}$，则该数为亚正规数。系统中包含数字$0$。整数$\beta$为底数，$p$为精度。
:::

::: lean def:flp-system
:::

一个正规数$x$满足$\beta^{e} \le \lvert x \rvert < \beta^{e + 1}$。把$x = \pm M \beta^{e - p + 1}$写成整数$M = (d_0 d_1 \ldots d_{p - 1})_\beta$的形式，那么$x$是正规数时有$\beta^{p - 1} \le M < \beta^{p}$，是次正规数时有$0 < M < \beta^{p - 1}$。在二进制中，正规数的首位数字是1，且不存储。

::: example ex:flp-toy (一个玩具系统)
取$F(2, 3, -1, 2)$，即@fig:flp-opening的系统。正的正规数$(1.d_1 d_2)_2 \cdot 2^{e}$在$e = -1$时是$1/2, 5/8, 3/4, 7/8$，接着是$1, 5/4, 3/2, 7/4$，再接着是$2, 5/2, 3, 7/2$，在$e = 2$时是$4, 5, 6, 7$。次正规数$(0.d_1 d_2)_2 \cdot 2^{-1}$是$1/8, 1/4, 3/8$。
:::

::: example ex:flp-ieee (IEEE 单精度和双精度)
IEEE 754 标准 [@ieee2019] 规定了几乎每台计算机都使用的格式。两种格式都以2为底。

| 格式 | $p$ | $e_{\min}$ | $e_{\max}$ | 最大数 | 最小正规数 | 最小亚正规数 |
| --- | --- | --- | --- | --- | --- | --- |
| 单精度，`float32` | 24 | $-126$ | $127$ | $3.40 \cdot 10^{38}$ | $1.18 \cdot 10^{-38}$ | $1.40 \cdot 10^{-45}$ |
| 双精度，`float64` | 53 | $-1022$ | $1023$ | $1.80 \cdot 10^{308}$ | $2.23 \cdot 10^{-308}$ | $4.94 \cdot 10^{-324}$ |

第二种格式是 IEEE **双精度**，也称 binary64，它占用 64 位：1 位用于符号，11 位用于指数，52 位用于$d_1, \dots, d_{52}$。它是 Go 和 N1 的`float64`类型，也是本书使用的格式，除非某节另有说明。它的最小正规数是$2^{-1022}$，最小次正规数是$2^{-1074}$。
:::

反例：$0.1$不在任何底数为2的系统中。这种系统的每个元素都是$M \cdot 2^{k}$，其中$M$和$k$是整数，而$1/10$的分母含有因子$5$。在十进制中（某些计算器使用十进制），$0.1$是浮点数，但$1/3$不是。

## 数之间的空隙

在每个区间$[\beta^{e}, \beta^{e + 1})$中，系统中的数等距排列，间距为$\beta^{e - p + 1}$；从一个区间到下一个区间，间距要乘以$\beta$。

::: definition def:flp-ulp (末位单位)
设$x$是满足$\lvert x \rvert \ge \beta^{e_{\min}}$的实数，$e$是满足$\beta^{e} \le \lvert x \rvert < \beta^{e + 1}$的整数。**末位单位**：若$x$，则为$\operatorname{ulp}(x) = \beta^{e - p + 1}$；若$\lvert x \rvert < \beta^{e_{\min}}$，则为$\operatorname{ulp}(x) = \beta^{e_{\min} - p + 1}$。
:::

::: lean def:flp-ulp
:::

所以$\operatorname{ulp}(x)$是紧邻$x$的两个数之间的间隔。在双精度中$\operatorname{ulp}(1) = 2^{-52}$和$\operatorname{ulp}(10^{16}) = 2$；在$2^{53}$以上，间隔超过1，且$2^{53} + 1$不会被存储。对于一个正常的$x$，$\beta^{-p} \lvert x \rvert < \operatorname{ulp}(x) \le \beta^{1 - p} \lvert x \rvert$：在$10^{-300}$附近和$10^{300}$附近的相对间距相同，这就是“浮点”的名称由来。@fig:flp-spacing展示了间隔的阶梯状结构。

::: figure fig:flp-spacing {fig=c1-flp-spacing width=0.95}
双精度下的间隔$\operatorname{ulp}(x)$。(a) 在2的幂次下，$x$从$1/4$到$16$：在每个$[2^{e}, 2^{e + 1})$内间隔不变，每到2的幂次加倍。(b) 整个范围，以10的幂次表示：在$2^{-1022}$以上，间隔约为$2.2 \cdot 10^{-16} x$；在它以下，间隔为$2^{-1074}$（强调色）。
:::

::: definition def:flp-unit-roundoff (单位舍入误差)
$F(\beta, p, e_{\min}, e_{\max})$的机器精度是$\varepsilon_{\mathrm{mach}} = \operatorname{ulp}(1) = \beta^{1 - p}$。**单位舍入误差**是
$$ u = \frac{1}{2} \beta^{1 - p} = \frac{\varepsilon_{\mathrm{mach}}}{2} . $$ {#eq:flp-u}
:::

::: lean def:flp-unit-roundoff
:::

这与A2的机器精度@def:nla-machine-epsilon一致。双精度下，$u = 2^{-53} \approx 1.11 \cdot 10^{-16}$；单精度下，$u = 2^{-24} \approx 5.96 \cdot 10^{-8}$。一种格式大约保留$-\log_{10} u$位十进制数字：双精度保留16位，单精度保留7位。在Go中，`math.Nextafter(x, y)`是`x`之后朝`y`方向的下一个数，由此得到间隔：

```go file=examples/C1/floating/floating.go region=ulp
x = math.Abs(x)
if math.IsInf(x, 0) || math.IsNaN(x) {
    return math.NaN()
}
if x == math.MaxFloat64 { // no larger number: use the gap below
    return x - math.Nextafter(x, 0)
}
return math.Nextafter(x, math.Inf(1)) - x
```

调用 `Ulp(1)`、`Ulp(1e16)` 和 `Ulp(0)` 会输出

```text
2.220446049250313e-16 2 5e-324
```

最后一个值是$2^{-1074}$，最小的亚正规数。

## 非正规数、溢出与特殊值

一个**次正规数**是@eq:flp-system中满足$d_0 = 0$和$e = e_{\min}$的非零元素。次正规数填补了$0$与$\beta^{e_{\min}}$之间的空隙，间距为$\beta^{e_{\min} - p + 1}$；在双精度下它们是$k \cdot 2^{-1074}$，其中$k = 1, \dots, 2^{52} - 1$。有了它们，$x - y = 0$仅对$x = y$（@exr:flp-exact）成立。它们的有效数字较少，因此在其范围内只有绝对误差界$2^{-1075}$成立。

标准也有特殊值 [@overton2001，第4章和第7章]。大于最大数的结果会溢出为$\pm\infty$，并且$1/0 = +\infty$。未定义的结果，如$0/0$或$\sqrt{-1}$，会产生NaN，即“非数字”。数字$0$有正负号，因此$1/(-0) = -\infty$。NaN不等于任何数，包括它自己，因此`x != x`恰好在`x`是NaN时为真。计算出现异常后仍可继续进行，最后再检查结果。

::: pitfall pit:flp-go-constants
在Go中，常量表达式会精确计算，仅在存储时进行舍入。因此`fmt.Println(0.1+0.2 == 0.3)`打印`true`，尽管使用变量的测试得到`false`。使用变量测试浮点代码。
:::

::: pitfall pit:flp-decimal-print
打印的数字是十进制字符串，而不是存储的数值。Go 打印的是能读回相同数值的最短字符串，因此`0.1`打印为`0.1`。不要从打印的数字推断出该数值是精确的。
:::

::: check chk:flp-numbers
1. 列出$F(2, 2, -1, 1)$中的正数，包括正规数和次正规数。
2. 求 $\operatorname{ulp}(x)$ 在双精度下对于 $x = 3$、$x = 1000$ 和 $x = 2^{-1030}$ 的值。
3. 用单精度无法存储的最小正整数是多少？
:::
