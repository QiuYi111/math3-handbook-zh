---
title: 实数幂
---

$2^{\sqrt 2}$是什么？学校里给$2^n$、$2^{-n} = 1/2^n$、$2^{p/q} = \sqrt[q]{2^p}$赋了意义，却没有给无理数指数赋意义。可以取有理数$r_n \to \sqrt 2$，希望$2^{r_n}$收敛；借助$\exp$和$\ln$，有更简便的办法。对整数$n$，$2^n = (\exp \ln 2)^n = \exp(n \ln 2)$成立，而右边对任何实数指数都有意义。

::: definition def:real-power (实数幂)
设 $a > 0$ 且 $x \in \mathbb{R}$。**实数幂** $a^x$ 是
$$ a^x = \exp(x \ln a) . $$ {#eq:elem-real-power}
:::

所以$2^{\sqrt 2} = \exp(\sqrt 2 \cdot 0.693147\dots) = 2.665144\dots$。凡旧定义适用的地方，新定义都与之吻合。对整数$n$，由@prop:elem-exp-positive的第4部分得$\exp(n \ln a) = (\exp \ln a)^n = a^n$。对有理数$p/q$且$q \ge 1$，有$(\exp(\tfrac pq \ln a))^q = \exp(p \ln a) = a^p$，所以$\exp(\tfrac pq \ln a)$是$a^p$的正$q$次方根。对$a = e$，由$\ln e = 1$得$e^x = \exp x$，如第1节所述。

::: proposition prop:power-rules (指数的运算法则)
设 $a, b > 0$ 和 $x, y \in \mathbb{R}$。则

1. $a^{x+y} = a^x a^y$ 和 $a^{-x} = 1/a^x$；
2. $\ln(a^x) = x \ln a$;
3. $(a^x)^y = a^{xy}$;
4. $(ab)^x = a^x b^x$.
:::

::: proof
1. $a^{x+y} = \exp(x \ln a + y \ln a) = \exp(x \ln a) \exp(y \ln a)$由@thm:exp-add得。则$a^x a^{-x} = a^0 = 1$。
2. $\ln(a^x) = \ln \exp(x \ln a) = x \ln a$由@eq:elem-log-inverse得出。
3. $(a^x)^y = \exp(y \ln(a^x)) = \exp(y x \ln a) = a^{xy}$，由第2部分得出。
4. $(ab)^x = \exp(x \ln a + x \ln b) = a^x b^x$，由@prop:log-rules和@thm:exp-add得出。
:::

::: lean prop:power-rules
:::

@fig:elem-power-family展示了五种底数的$a^x$的图像。每条曲线都经过$(0, 1)$。对于$a > 1$、$\ln a > 0$和$a^x$，函数是严格递增的；对于$0 < a < 1$、$\ln a < 0$和$a^x$，函数是严格递减的；对于$a = 1$，其值恒为1。由于$(1/a)^x = a^{-x}$，$2^x$和$(\tfrac12)^x$的图像关于$y$轴对称。

::: figure fig:elem-power-family {fig=n1-power-family width=0.8}
函数 $a^x = \exp(x \ln a)$（$a = \tfrac12, 1, 2, e, 10$）中，$e^x$用彩色标出。它们都经过 $(0, 1)$。在 $y$ 轴右侧，底数越大，曲线越陡；在左侧，底数越大，曲线越低。
:::

导数由链式法则得出。对于固定的$a > 0$，
$$ (a^x)' = (\exp(x \ln a))' = \ln a \cdot a^x . $$ {#eq:elem-power-derivative}
所以，$e$是唯一使 $a^x$ 的导数是 $a^x$ 自身的底数。当 $a = 2$ 时，系数是 $\ln 2 = 0.693$；当 $a = 10$ 时，系数是 $\ln 10 = 2.303$。对于固定的幂指数 $r$，在 $x > 0$ 时，
$$ (x^r)' = (\exp(r \ln x))' = \exp(r \ln x) \cdot \frac{r}{x} = r x^{r-1} . $$ {#eq:elem-xr-derivative}
这将@prop:power-rule从整数指数推广到所有实数$r$。例如$(\sqrt x)' = (x^{1/2})' = \tfrac12 x^{-1/2}$，和$(x^{\sqrt 2})' = \sqrt 2 \, x^{\sqrt 2 - 1}$。

对$a > 0$且$a \ne 1$，函数$a^x$严格单调，值域为$(0, \infty)$，反函数是以$a$为底的对数。由于$a^x = y$等价于$x \ln a = \ln y$，
$$ \log_a y = \frac{\ln y}{\ln a} . $$
例如 $\log_2 10 = 2.302585/0.693147 = 3.321928$，所以 $2^{3.321928} = 10$。

::: pitfall pit:elem-negative-base
$a^x$在这里只对$a > 0$定义。底数为负时，法则不再成立。$-8$的实立方根是$-2$，但按@prop:power-rules的第3部分会算出$(-8)^{1/3} = (-8)^{2/6} = ((-8)^2)^{1/6} = 64^{1/6} = 2$。底数为负时，直接写出你要的那个根，如$\sqrt[3]{-8}$，不要用指数法则。
:::

## 计算指数函数

计算机如何计算$\exp x$？该级数对每个$x$都收敛。但当$|x|$较大时需要很多项，而当$x$为负时各项会相互抵消。在`float64`中直接相加时，$x = -20$的级数给出$6.14756 \times 10^{-9}$；下面例子中的检验验证了这一点。真实值是$\exp(-20) = 2.06115 \times 10^{-9}$。该级数中最大的项是$20^{20}/20! \approx 4.3 \times 10^7$，一个`float64`大约能存16位数字，因此每一个大项都带来接近$4.3 \times 10^7 \times 10^{-16} \approx 5 \times 10^{-9}$的误差。这个误差比答案还大。

解决办法是范围约简。把$x = k \ln 2 + r$写成整数$k$与$|r| \le \tfrac12 \ln 2 = 0.3466$之和。于是
$$ \exp x = \exp(k \ln 2) \exp r = 2^k \exp r . $$
乘以$2^k$在二进制浮点数中是精确运算。而$\exp r$的级数各项很小；当$r > 0$时，所有项同号，并且迅速减小。

::: algorithm alg:exp-series (用范围约简和级数计算 exp)
1. 输入：一个实数$x$
2. 取$k$为最接近$x / \ln 2$的整数，并令$r = x - k \ln 2$，于是$|r| \le \tfrac12 \ln 2$
3. 依次计算$t_0 = 1$、$t_n = t_{n-1} \cdot r/n$，直到满足$|t_n| < 2^{-60}$
4. 从最后一项加到第一项，记这个和为$s$
5. 返回$2^k s$
:::

被省略的各项之和小于 $|t_n| < 2^{-60}$。因为每一项都不超过前一项的 $\tfrac12$：公比是 $|r|/(j + 1) < \tfrac12$。这小于 $s$ 末位的一个单位，而末位的一个单位至少是 $0.7$。当 $|r| \le 0.3466$ 时，第 3 步最多计算 16 项就停止。第 $r = x - k \ln 2$ 步需要小心处理：$\ln 2$ 以两个 `float64` 数之和的形式存储，即 `ln2Hi + ln2Lo`。其中 `ln2Hi` 只有 32 位有效位，因此 `k*ln2Hi` 是精确的。各项按从小到大的顺序相加，这样因舍入产生的误差比相反的顺序小。

```go file=examples/N1/elementary/elementary.go region=exp
k := math.Round(x / math.Ln2) // x = k ln 2 + r with |r| <= (ln 2)/2
r := (x - k*ln2Hi) - k*ln2Lo
s, _ := ExpSeries(r)
return math.Ldexp(s, int(k)) // s * 2^k
```

例中的测试把`Exp`与 Go 库函数`math.Exp`在$[-700, 700]$上的140001个点进行比较；最大差异为末位的2个单位。下面是一些数值，来自在装有 Go 1.26 的 Linux 服务器上的一次运行：

| $x$ | $k$ | $r$ | 项数 | `Exp(x)` | 末位偏差（相对`math.Exp`） |
| ------ | ------ | ---------- | ------ | -------------------------------- | -------------- |
| $-20$ | $-29$ | $0.101268$ | 12 | $2.0611536224385579 \times 10^{-9}$ | 0 |
| $-1$ | $-1$ | $-0.306853$ | 15 | $0.36787944117144233$ | 0 |
| $1$ | $1$ | $0.306853$ | 15 | $2.7182818284590455$ | 1 |
| $10$ | $14$ | $0.295939$ | 15 | $22026.465794806718$ | 0 |
| $100$ | $144$ | $0.186806$ | 14 | $2.6881171418161356 \times 10^{43}$ | 0 |

同一个例子中的函数`Log`按同样的思路计算$\ln x$。它把$x = 2^k m$写成$[1/\sqrt 2, \sqrt 2)$中的$m$，使得$\ln x = k \ln 2 + \ln m$，再由@exr:elem-ln2-series的级数计算$\ln m$。它在$[e^{-600}, e^{600}]$上的最大误差为末位的2个单位。

::: check chk:elem-powers
1. 计算$\log_2 1024$、$\log_{10} 0.001$和$\log_3 2$，精确到小数点后四位。
2. 求$x^x = \exp(x \ln x)$在$x > 0$时的导数。
3. 对于$x = 5$，求@alg:exp-series的$k$和$r$。
:::
