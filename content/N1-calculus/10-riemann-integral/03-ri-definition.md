---
title: 积分与黎曼准则
---

由@lem:ri-lower-upper可知，每一个上和都是所有下和集合的一个上界。该集合非空，因此由完备性可知它有上确界，且这个上确界不超过每一个上和。同样地，所有上和的集合也有下确界。

::: definition def:ri-lower-upper-integral (下积分与上积分)
设$f$在$[a, b]$上有界。函数$f$在$[a, b]$上的**下积分**和**上积分**为
$$ \begin{gathered} L(f) = \sup \{ L(f, P) : P \text{ a partition of } [a, b] \} , \\ U(f) = \inf \{ U(f, P) : P \text{ a partition of } [a, b] \} . \end{gathered} $$
:::

::: proposition prop:ri-lower-le-upper (下积分不超过上积分)
对于$[a, b]$上每个有界函数$f$，以及每个划分$P$，
$$ L(f, P) \le L(f) \le U(f) \le U(f, P) . $$
:::

::: proof
外不等式由上确界和下确界的定义得出。固定一个划分 $Q$。由 @lem:ri-lower-upper知，$U(f, Q)$是所有下和的上界，因此 $L(f) \le U(f, Q)$，因为 $L(f)$是所有上界中的最小值。这对每个 $Q$都成立，所以 $L(f)$是所有上和的下界，且 $L(f) \le U(f)$，因为 $U(f)$是所有下界中的最大值。
:::

::: lean prop:ri-lower-le-upper
:::

我们想要的面积位于所有下和与所有上和之间，因此它位于$[L(f), U(f)]$中。如果这个区间只有一个点，那么这个点就是唯一的候选。

::: definition def:riemann-integrable (黎曼可积)
$[a, b]$上的有界函数$f$在$[a, b]$上**黎曼可积**，当且仅当$L(f) = U(f)$。我们也说$f$可积。
:::

::: definition def:riemann-integral (黎曼积分)
如果$f$在$[a, b]$上可积，则公共值$L(f) = U(f)$是$f$在$[a, b]$上的**黎曼积分**，或$f$从$a$到$b$的积分。我们记作
$$ \int_a^b f \qquad\text{or}\qquad \int_a^b f(x) \, dx . $$
:::

在第二种形式中，$x$是哑变量，就像求和的下标：$\int_a^b f(x)\,dx$、$\int_a^b f(t)\,dt$和$\int_a^b f(u)\,du$是同一个数。符号$dx$表示变量名，符号$\int$是长“S”，意为“求和”。莱布尼茨在1675年选用了这两个符号，用来提醒这是项$f(x) \cdot \Delta x$的求和。

只有有界函数才有下和与上和，因此只有有界函数是黎曼可积的。@sec:ri-not-integrable会再次提到这一点。

::: example ex:ri-constant (常数函数)
设 $f(x) = c$ 在 $[a, b]$ 上。对每个划分 $m_k = M_k = c$，有 $L(f, P) = U(f, P) = c \sum \Delta x_k = c(b - a)$。因此 $L(f) = U(f) = c(b - a)$，且
$$ \int_a^b c \, dx = c(b - a) . $$
这是一块矩形的面积，正符合@sec:ri-area中事实1的要求。
:::

::: example ex:ri-x-squared ($x^2$在$[0, 1]$上的积分)
设$P_n$是将$[0, 1]$分成$n$等份的分割。由@ex:ri-squares、$L(f, P_n) = L_n$和$U(f, P_n) = U_n$，结合$U_n - L_n = \tfrac1n$。由@prop:ri-lower-le-upper，
$$ L_n \le L(f) \le U(f) \le U_n , $$
所以对每个$n$，都有$0 \le U(f) - L(f) \le \tfrac1n$。由@cor:reals-one-over-n可知$U(f) = L(f)$，又因为$x^2$在$[0, 1]$上可积。对每个$n$，积分都属于$[L_n, U_n]$，$\tfrac13$也属于这个区间，所以按照@sec:ri-area的论证，积分是$\tfrac13$：
$$ \int_0^1 x^2 \, dx = \frac13 . $$
:::

这个例子从未把$L(f)$或$U(f)$作为所有划分上的上确界或下确界来计算。它用了一列划分，使间隙$U - L$趋于0。下一个定理表明，这总是足够的。

::: theorem thm:riemann-criterion (黎曼准则)
$[a, b]$上的有界函数$f$可积，当且仅当对每个$\varepsilon > 0$，都存在$[a, b]$的一个分划$P$，满足
$$ U(f, P) - L(f, P) < \varepsilon . $$
:::

::: proof
假设$f$可积，积分值为$I = L(f) = U(f)$，取$\varepsilon > 0$。因为$I - \varepsilon/2$小于下确界$L(f)$，它不是下和的上界（@prop:reals-sup-approx），所以存在划分$P_1$，使$L(f, P_1) > I - \varepsilon/2$。同样，存在划分$P_2$，使$U(f, P_2) < I + \varepsilon/2$。设$P = P_1 \cup P_2$。由@lem:ri-refinement，
$$ I - \frac{\varepsilon}{2} < L(f, P_1) \le L(f, P) \le U(f, P) \le U(f, P_2) < I + \frac{\varepsilon}{2} , $$
所以 $U(f, P) - L(f, P) < \varepsilon$。

反之，假设对每个$\varepsilon > 0$都存在这样的划分$P$。由@prop:ri-lower-le-upper，
$$ 0 \le U(f) - L(f) \le U(f, P) - L(f, P) < \varepsilon . $$
所以数$U(f) - L(f) \ge 0$小于每个正数，故它等于0。因此$f$可积。
:::

这个准则用单个划分代替了两个难以计算的数$L(f)$和$U(f)$。要证明$f$可积，我们只需找一个间隙很小的划分。@fig:ri-riemann-criterion展示了$x^2$的间隙：浅色条带的总面积是$U - L$，随着$n$增大，它们变薄。

::: figure fig:ri-riemann-criterion {fig=n1-riemann-criterion width=1}
函数$x^2$在$[0, 1]$上，分成$n = 4$、8和16等份。深色矩形构成下和，下矩形与上矩形之间的浅色条带构成间隙$U - L$。这些条带叠成宽$\tfrac1n$、高1的一列，所以间隙为$\tfrac1n$。
:::

准则的证明还给出更多信息：如果$U(f, P) - L(f, P) < \varepsilon$，那么$L(f, P)$和$U(f, P)$都在积分值的$\varepsilon$范围内，因为这三个数都落在$[L(f, P), U(f, P)]$中。用一列划分，这就成了一种计算方法。

::: corollary cor:ri-sequence-of-partitions (积分作为和的极限)
设$f$在$[a, b]$上有界，且设$(P_n)$为一串划分，满足$U(f, P_n) - L(f, P_n) \to 0$。则$f$可积，且
$$ \int_a^b f = \lim_{n \to \infty} L(f, P_n) = \lim_{n \to \infty} U(f, P_n) . $$
:::

::: proof
对于$\varepsilon > 0$，某些$P_n$的间隙小于$\varepsilon$，因此由@thm:riemann-criterion$f$可积。设$I$为该积分。则$L(f, P_n) \le I \le U(f, P_n)$，所以$0 \le I - L(f, P_n) \le U(f, P_n) - L(f, P_n) \to 0$，且由@thm:squeeze得$L(f, P_n) \to I$。上和的推导方式相同。
:::

下面的Go程序把递增函数分成$n$等份，用`math/big`做精确的有理数运算，计算两个和。对递增函数，每一段的下确界是左端点的值，上确界是右端点的值，所以不必再去找上确界。

```go file=examples/N1/riemann/riemann.go region=sums
h := new(big.Rat).Sub(b, a)
h.Quo(h, big.NewRat(int64(n), 1)) // the width of each piece
lower, upper = new(big.Rat), new(big.Rat)
for k := 1; k <= n; k++ {
    lower.Add(lower, f(point(a, b, n, k-1))) // m_k = f(x_{k-1})
    upper.Add(upper, f(point(a, b, n, k)))   // M_k = f(x_k)
}
lower.Mul(lower, h)
upper.Mul(upper, h)
return lower, upper
```

对于$[0, 1]$上的$x^2$，它给出@ex:ri-squares的精确分数。当$n = 10$时，$L = \tfrac{57}{200} = 0.285$，$U = \tfrac{77}{200} = 0.385$。当$n = 1000$时，$L = 0.3328335$，$U = 0.3338335$。对每个$n$，间隙是$\tfrac1n$，测试会检查$n \le 60$是否都满足这一点。间隙缩小得很慢：再多三位正确数字，就要多一千倍的份数。第13章会给出更快的方法。

::: check chk:ri-definition
1. 为什么在$[a, b]$上无界的函数，按@def:riemann-integrable不是黎曼可积的？
2. 假设$U(f, P) - L(f, P) < 0.01$且$L(f, P) = 2.37$。你能对$\int_a^b f$说什么？
3. 用@cor:ri-sequence-of-partitions把区间等分，求$\int_0^1 x \, dx$。要用到$1 + 2 + \dots + m = m(m + 1)/2$。
:::
