---
title: 积分判别法与调和级数
---

第四章把调和级数与曲线$1/x$下的面积作了比较（@fig:ser-harmonic-integral）。对递减函数，这种比较一般成立。@fig:tech-integral-test展示了这一思想：宽为1的矩形位于曲线的上方和下方。

::: figure fig:tech-integral-test {fig=n1-integral-test width=1}
递减函数$f(x) = 1/x^{1.5}$定义在$[1, 7]$上。(a) 以$f(1), \dots, f(6)$为高度、$[k, k + 1]$为底边的矩形位于曲线的上方，所以$\int_1^7 f \le f(1) + \dots + f(6)$。(b) 以$f(2), \dots, f(7)$为高度、$[k - 1, k]$为底边的矩形位于曲线的下方，所以$f(2) + \dots + f(7) \le \int_1^7 f$。
:::

::: theorem thm:integral-test (积分判别法)
设$f : [1, \infty) \to \mathbb{R}$为递减函数，对所有$x$有$f(x) \ge 0$。则对每个$n \ge 1$，
$$ \int_1^{n+1} f \le \sum_{k=1}^{n} f(k) \le f(1) + \int_1^n f . $$ {#eq:tech-integral-test}
级数$\sum_{k=1}^\infty f(k)$收敛当且仅当反常积分$\int_1^\infty f$收敛。此外，数列
$$ d_n = \sum_{k=1}^{n} f(k) - \int_1^n f $$
递减，并收敛到$[0, f(1)]$中的极限。
:::

::: proof
函数$f$是单调的，所以它在每个$[1, b]$上可积（@thm:monotone-integrable）。对于$x \in [k, k + 1]$，有$f(k + 1) \le f(x) \le f(k)$，所以由@thm:integral-properties的序性质可得
$$ f(k + 1) \le \int_k^{k+1} f \le f(k) . $$ {#eq:tech-strip}
把$k = 1, \dots, n$的右不等式相加，得到$\int_1^{n+1} f \le \sum_{k=1}^n f(k)$。把$k = 1, \dots, n - 1$的左不等式相加，得到$\sum_{k=2}^n f(k) \le \int_1^n f$。这就是@eq:tech-integral-test。

若$\int_1^\infty f$收敛，则部分和至多为$f(1) + \int_1^\infty f$，因为$\int_1^n f \le \int_1^\infty f$如@prop:improper-comparison的证明所示。具有非负项且部分和有界的级数收敛（@prop:ser-nonneg-bounded）。若级数收敛且和为$s$，则$\int_1^{n+1} f \le s$对每个$n$成立。对每个$b \ge 1$取$n \ge b$；则$\int_1^b f \le \int_1^{n+1} f \le s$。因此积分有界，且$\int_1^\infty f$由@prop:improper-comparison之后的注记可知收敛。

对于最后一个结论，由@eq:tech-strip得$d_n - d_{n+1} = \int_n^{n+1} f - f(n + 1) \ge 0$，所以$(d_n)$递减，且$d_1 = f(1)$。另外
$$ d_n = f(n) + \sum_{k=1}^{n-1} \Big( f(k) - \int_k^{k+1} f \Big) \ge f(n) \ge 0 . $$
一个递减且有下界的数列收敛（@thm:monotone-convergence），其极限位于$[0, f(1)]$。
:::

::: lean thm:integral-test
:::

对$[m, \infty)$上的$f$和级数$\sum_{k \ge m} f(k)$，该定理以同样的证明成立，其中$m$为任意整数。

::: example ex:tech-p-series-real (幂级数与对数级数)
1. 对于实数$p > 0$，函数$x^{-p}$在$[1, \infty)$上递减。由@ex:tech-power-integrals和该定理，$\sum_{k=1}^\infty k^{-p}$收敛当且仅当$p > 1$。若$p \le 0$，则各项不趋于0。这对所有实数$p$都成立，即@prop:p-series。
2. 函数$f(x) = \frac{1}{x \ln x}$在$[2, \infty)$上递减。代入$u = \ln x$得$\int_2^b \frac{dx}{x \ln x} = \ln \ln b - \ln \ln 2$，它趋于$\infty$。所以$\sum_{k \ge 2} \frac{1}{k \ln k}$发散；虽然对$k \ge 3$，它的各项与调和级数相比多除了一个递增的因子$\ln k$，因而更小。
3. 对于$f(x) = \frac{1}{x (\ln x)^2}$，相同的代换得到$\int_2^b f = \frac{1}{\ln 2} - \frac{1}{\ln b} \to \frac{1}{\ln 2}$。所以$\sum_{k \ge 2} \frac{1}{k (\ln k)^2}$收敛。
:::

这些不等式也给出了收敛级数余项的范围。如果$\int_1^\infty f$收敛，将@eq:tech-strip分别在$k \ge n + 1$和$k \ge n$上求和，得
$$ \int_{n+1}^\infty f \le \sum_{k=n+1}^\infty f(k) \le \int_n^\infty f . $$ {#eq:tech-tail-bounds}
对于$f(x) = 1/x^2$，这说明前$n$项之后的余项介于$\frac{1}{n + 1}$与$\frac1n$之间。取$n = 10$，用部分和$\sum_{k=1}^{10} 1/k^2 \approx 1.54977$得到
$$ 1.64067 < \sum_{k=1}^\infty \frac{1}{k^2} < 1.64977 . $$
和是$\pi^2/6 \approx 1.64493$，这是欧拉在1730年代发现的，后来的分卷给出了证明。

## 调和级数与欧拉常数

设$H_n = 1 + \frac12 + \dots + \frac1n$为第$n$个调和和。函数$1/x$在$[1, \infty)$上递减，且$\int_1^n dx/x = \ln n$。由@thm:integral-test立刻可得下列结论。

::: corollary cor:euler-constant (欧拉常数)
对于每个$n \ge 1$，$\ln(n + 1) \le H_n \le 1 + \ln n$。数列$H_n - \ln n$递减，并收敛到极限$\gamma \in [0, 1]$。
:::

极限$\gamma$是**欧拉常数**。它的值是$\gamma = 0.5772156649\dots$。因此$H_n = \ln n + \gamma + \varepsilon_n$，其中$\varepsilon_n \to 0$，而@fig:tech-harmonic-log显示了误差$\varepsilon_n$趋于零的速度。没有人知道$\gamma$是否为有理数。

::: figure fig:tech-harmonic-log {fig=n1-harmonic-log width=1}
(a) 调和和$H_n$，$n = 1, \dots, 20$（圆点），曲线$\ln x$（浅色）和曲线$\ln x + \gamma$（深色）。圆点趋近深色曲线。(b) 差值$H_n - \ln n$从$n = 1$时的$1$开始递减，趋向高度为$\gamma \approx 0.5772$的水平线。在$n = 20$时，差约为$0.6020$，与$\gamma$的差距约为$0.0248 \approx \frac{1}{2 \cdot 20}$。
:::

程序展示这个误差。它先把较小的项相加，再逐步加到较大的项，这样能减小浮点数的舍入误差。

```go file=examples/N1/harmonic/harmonic.go region=gap
h := 0.0
for k := n; k >= 1; k-- {
    h += 1 / float64(k)
}
return h - math.Log(float64(n))
```

| $n$ | $H_n - \ln n$ | $\varepsilon_n = H_n - \ln n - \gamma$ | $n \, \varepsilon_n$ |
| --- | --- | --- | --- |
| 10 | 0.6263831610 | $4.917 \times 10^{-2}$ | 0.49167 |
| 100 | 0.5822073317 | $4.992 \times 10^{-3}$ | 0.49917 |
| 1000 | 0.5777155816 | $4.999 \times 10^{-4}$ | 0.49992 |
| 10000 | 0.5772656641 | $5.000 \times 10^{-5}$ | 0.49999 |

最后一列趋于$\tfrac12$，所以$\varepsilon_n \approx \frac{1}{2n}$。@exr:tech-euler-constant用凸性证明了$\frac{1}{2n} - \frac{1}{8n^2} \le \varepsilon_n \le \frac{1}{2n}$。例如，$H_n \ge 10$需要$\ln n + \gamma \approx 10$，即$n \approx e^{10 - \gamma} \approx 12367$。程序确认，12367是最小的这样的$n$。对于$H_n \ge 100$，需要约$e^{99.42} \approx 1.5 \times 10^{43}$项，没有计算机能把它们逐一相加。

::: check chk:tech-integral-test
1. 用@thm:integral-test判断$\sum_{k=1}^\infty \frac{k}{k^2 + 1}$是否收敛。
2. 利用5项的部分和以及@eq:tech-tail-bounds，把$\sum_{k=1}^\infty \frac{1}{k^3}$界定在两个数之间。
3. 用$\ln 1000 \approx 6.9078$把$H_{1000}$估算到小数点后三位。
:::
