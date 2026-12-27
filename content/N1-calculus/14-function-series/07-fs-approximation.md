---
title: 多项式逼近
---

多项式是计算机仅通过加法和乘法就能求值的函数。因此我们提出问题：能否用多项式一致地逼近$[a, b]$上的每一个连续函数，且任意精确？第九章讨论的泰勒多项式需要导数，而$|x - \tfrac12|$在$\tfrac12$处不可导。但@sec:fs-continuity找到了趋近于$|t|$的多项式$p_n(t^2)$，且其逼近是均匀的。1912年，谢尔盖·伯恩斯坦给出了适用于每一个连续函数的公式。

::: definition def:bernstein-polynomial (贝塞尔多项式)
设 $f : [0, 1] \to \mathbb{R}$ 和 $n \ge 1$。函数 $f$ 的 **伯恩斯坦多项式**（degree $n$）为
$$ B_n f(x) = \sum_{k=0}^n f\!\left(\frac kn\right) b_{n,k}(x) , \qquad b_{n,k}(x) = \binom nk x^k (1 - x)^{n-k} . $$
:::

$B_n f$仅使用$n + 1$的$f(0), f(\tfrac1n), \dots, f(1)$值，且是一个次数不超过$n$的多项式。对于$x \in [0, 1]$，权重$b_{n,k}(x)$至少为0。如果你知道一些概率：$b_{n,k}(x)$是恰好出现$k$次正面的$n$次硬币投掷的概率，该硬币出现正面的概率为$x$。正面的次数约为$nx$，因此$k/n$接近$x$，而$B_n f(x)$是位于接近$x$处的$f(k/n)$值的平均值。下一个引理将“接近”具体化。

::: lemma lem:fs-bernstein-moments (三个和)
对于 $n \ge 1$ 和所有 $x$，
$$ \sum_{k=0}^n b_{n,k}(x) = 1 , \qquad \sum_{k=0}^n \frac kn\, b_{n,k}(x) = x , \qquad \sum_{k=0}^n \left( \frac kn - x \right)^2 b_{n,k}(x) = \frac{x(1 - x)}{n} . $$ {#eq:fs-moments}
:::

::: proof
第一个和式由二项式定理得到$(x + (1 - x))^n = 1$。其余的则使用$k\binom nk = n\binom{n-1}{k-1}$和$k(k - 1)\binom nk = n(n - 1)\binom{n-2}{k-2}$。结合它们以及二项式定理对$n - 1$和$n - 2$的应用，
$$ \sum_{k=0}^n k\, b_{n,k}(x) = nx \sum_{j=0}^{n-1} b_{n-1,j}(x) = nx , \qquad \sum_{k=0}^n k(k-1)\, b_{n,k}(x) = n(n-1)x^2 . $$
将第一个除以$n$得到第二个和。对于第三个，$\sum k^2 b_{n,k} = n(n-1)x^2 + nx$，所以
$$ \sum_{k=0}^n (k - nx)^2 b_{n,k}(x) = n(n-1)x^2 + nx - 2nx \cdot nx + n^2x^2 = nx(1 - x) , $$
我们除以$n^2$。
:::

::: lean lem:fs-bernstein-moments
:::

::: example ex:fs-bernstein-small (简单函数的贝塞尔多项式)
1. 由@eq:fs-moments、$B_n 1 = 1$和$B_n x = x$可知，对每个线性$f$均有$B_n f = f$。
2. 对于$f(x) = x^2$，展开$(k/n)^2 = (k/n - x)^2 + 2x(k/n) - x^2$。然后@eq:fs-moments得到$B_n f(x) = x^2 + x(1 - x)/n$。误差是$x(1 - x)/n$，在$x = \tfrac12$处最大，因此$\lVert B_n f - f \rVert = 1/(4n)$。
3. 对于$f(x) = |x - \tfrac12|$和$n = 2$，$B_2 f(x) = \tfrac12(1 - x)^2 + 0 + \tfrac12 x^2$，以及$B_2 f(\tfrac12) = \tfrac14$。
:::

第二个例子也是另一种类型的反例：$B_n$无法再现二次多项式，且误差$1/(4n)$收敛缓慢。贝塞尔多项式是用于证明和绘制曲线的工具，并非给定次数下的最佳逼近。@fig:fs-bernstein展示了$|x - \tfrac12|$的情况。

::: figure fig:fs-bernstein {fig=n1-bernstein width=1}
(a) $f(x) = |x - \tfrac12|$（灰色）和$B_n f$在$n = 5$时（点线），以及在$20$（虚线）和$80$（实线）时。每条$B_n f$都位于$f$的上方。(b) 误差$B_n f - f$。每个误差都在$x = \tfrac12$处最大，其值分别为$0.1875$、$0.0881$和$0.0445$。阶数变为四倍，误差减半。
:::

::: theorem thm:weierstrass-approximation (魏尔斯特拉斯逼近定理)
设$f$在$[a, b]$上连续。对每个$\varepsilon > 0$，存在一个多项式$p$，其满足$\lVert f - p \rVert_{[a, b]} < \varepsilon$。在$[0, 1]$上，$B_n f \to f$一致成立。
:::

::: proof
首先令$[a, b] = [0, 1]$。由@lem:int-bounded可知，存在一个$M$，满足$|f| \le M$在$[0, 1]$上。令$\varepsilon > 0$。由@thm:heine-cantor可知，存在一个$\delta > 0$，满足$|f(x) - f(y)| < \varepsilon/2$，只要$|x - y| < \delta$成立。固定$x \in [0, 1]$。由@eq:fs-moments的第一项和，
$$ f(x) - B_n f(x) = \sum_{k=0}^n \left( f(x) - f\!\left(\frac kn\right) \right) b_{n,k}(x) . $$
将索引$k$分成两组。对于$|k/n - x| < \delta$，因子$f(x) - f(k/n)$的绝对值小于$\varepsilon/2$，且这些权重之和最多为1，因此这一组的贡献最多为$\varepsilon/2$。对于$|k/n - x| \ge \delta$，我们有$1 \le (k/n - x)^2/\delta^2$，所以
$$ \left| f(x) - f\!\left(\frac kn\right) \right| \le 2M \le \frac{2M}{\delta^2} \left( \frac kn - x \right)^2 , $$
并且由第三项和@eq:fs-moments可知，该组最多贡献$\dfrac{2M}{\delta^2} \cdot \dfrac{x(1 - x)}{n} \le \dfrac{M}{2n\delta^2}$。所以
$$ \lVert f - B_n f \rVert_{[0, 1]} \le \frac\varepsilon2 + \frac{M}{2n\delta^2} , $$ {#eq:fs-bernstein-bound}
且对所有$\varepsilon$有下方$n > M/(\varepsilon\delta^2)$。该界与$x$无关，故$B_n f \to f$一致成立。

对于一般的$[a, b]$，将$g(t) = f(a + t(b - a))$代入$t \in [0, 1]$。则$g$是连续的，第一部分得到一个多项式$q$，具有$\lVert g - q \rVert_{[0, 1]} < \varepsilon$。函数$p(x) = q\big((x - a)/(b - a)\big)$是多项式，且对于$x \in [a, b]$，数$t = (x - a)/(b - a)$位于$[0, 1]$内，因此$|f(x) - p(x)| = |g(t) - q(t)| < \varepsilon$。
:::

要评估$B_n f(x)$，不必展开二项式系数。1959年，汽车制造商雪铁龙的一名工程师保罗·德·卡斯泰尔约找到了一种重复取平均值的方案。这是计算机图形学中绘制贝塞尔曲线的标准方法。

::: algorithm alg:bernstein (兰兰的算法用于$B_n f(x)$)
1. 已知$c_k = f(k/n)$对于$k = 0, \dots, n$，和$x \in [0, 1]$
2. 对于$r = 1, 2, \dots, n$
3. | 对于 $k = 0, 1, \dots, n - r$
4. | | 集合 $c_k = (1 - x)c_k + x c_{k+1}$
5. 返回 $c_0$
:::

::: proposition prop:fs-de-casteljau (德卡斯特里奥算法是正确的)
经过$r$轮@alg:bernstein后，得到$c_k = \sum_{j=0}^r f\big(\tfrac{k+j}n\big) b_{r,j}(x)$，用于$k = 0, \dots, n - r$。特别地，该算法返回$B_n f(x)$。
:::

::: proof
对于$r = 0$，公式是$c_k = f(k/n)$，输入。将$b_{r,j} = 0$代入$j < 0$和$j > r$。假设第$r$轮后的公式。第$r + 1$轮给出
$$ (1 - x)c_k + x c_{k+1} = \sum_{j=0}^{r+1} f\!\left(\frac{k + j}n\right) \big( (1 - x) b_{r,j}(x) + x\, b_{r,j-1}(x) \big) . $$
由帕斯卡法则$\binom{r+1}{j} = \binom rj + \binom r{j-1}$，括号内为$\big(\binom rj + \binom r{j-1}\big) x^j (1 - x)^{r+1-j} = b_{r+1,j}(x)$。经过第$n$轮后，$k = 0$的公式是$B_n f(x)$的定义。
:::

该算法共需$n(n+1)/2$步，每步包含两次乘法。对于$x \in [0, 1]$每一步，都将两个数替换为它们的加权平均值，因此所有中间数值均介于最小值与最大值$f(k/n)$之间，且不会出现大数相消的情况。Go版本逐行遵循@alg:bernstein。

```go file=examples/N1/bernstein/bernstein.go region=casteljau
b := make([]float64, len(c))
copy(b, c)
n := len(b) - 1
for r := 1; r <= n; r++ {
    for k := 0; k <= n-r; k++ {
        b[k] = (1-x)*b[k] + x*b[k+1] // weighted mean of two neighbours
    }
}
return b[0] // after n rounds one value is left: B_n f(x)
```

测验将结果与@def:bernstein-polynomial的和进行比较，于201个点上检查$B_n x^2 - x^2 = x(1 - x)/n$，并在2001个点的网格上测量$|x - \tfrac12|$的误差。在我们的测试机器上运行得到输出：

```text
    n        error         at x 1/sqrt(2pi n)
    5    0.1875000       0.5000    0.1784124
   20    0.0880985       0.5000    0.0892062
   80    0.0444639       0.5000    0.0446031
  320    0.0222841       0.5000    0.0223016
```

误差的行为类似于 $1/\sqrt{2\pi n}$：要使其减半，需将次数乘以 4。@exr:fs-bernstein-lipschitz证明了此 $f$ 的界限 $1/(2\sqrt n)$。

::: pitfall pit:fs-weierstrass-domain
该定理需要一个闭合有界区间。在$(0, 1]$上，函数$1/x$是连续的，但不存在一个多项式在其附近距离为1：某个多项式$p$在$[0, 1]$上有界，设其有界为$K$，则$1/x > K + 1$对$0 < x < 1/(K + 1)$成立，从而得到$|1/x - p(x)| > 1$。此外，该定理并未给出一个幂级数：不同$n$对应的多项式$B_n f$具有不同的系数，它们不是同一个级数的部分和。第15章表明，幂级数的和构成一个更小的类。
:::

::: check chk:fs-approximation
1. 计算 $B_2 f$ 和 $B_3 f$ 在 $x = \tfrac12$ 处的值，用于 $f(x) = |x - \tfrac12|$。
2. 手动计算@alg:bernstein，代入$n = 2$、$(c_0, c_1, c_2) = (\tfrac12, 0, \tfrac12)$和$x = \tfrac12$。
3. 使用@eq:fs-moments求$B_n f$对于$f(x) = 3 - 2x$。
:::
