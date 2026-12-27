---
title: 余数
---

对于$n = 0$，多项式$T_0$是常数$f(a)$，中值定理给出$R_0(x) = f(x) - f(a) = f'(\xi)(x - a)$，其中$\xi$是$a$与$x$之间的某个点。泰勒定理将其推广到每个$n$：余项形如多项式的下一项，其导数在某个未知点$\xi$处取值。

::: theorem thm:taylor-lagrange (带拉格朗日余项的泰勒定理)
设$f$在开区间$I$上$n + 1$次可导，且$a, x \in I$，$x \ne a$。则存在严格位于$a$与$x$之间的$\xi$，使得
$$ f(x) = T_n(x) + \frac{f^{(n+1)}(\xi)}{(n+1)!} (x - a)^{n+1} . $$ {#eq:tay-lagrange}
:::

::: lean thm:taylor-lagrange
:::

::: theorem thm:taylor-cauchy (带柯西余项的泰勒定理)
在@thm:taylor-lagrange的假设下，存在严格位于$a$与$x$之间的$\xi$，使得
$$ R_n(x) = \frac{f^{(n+1)}(\xi)}{n!} (x - \xi)^n (x - a) . $$ {#eq:tay-cauchy}
:::

::: proof
固定$x$，令$J$为以$a$和$x$为端点的闭区间。对于$t \in J$，令
$$ F(t) = f(x) - \sum_{k=0}^{n} \frac{f^{(k)}(t)}{k!} (x - t)^k . $$
这是泰勒多项式在以$t$为动点时的余项，在$x$处取值。因此$F(a) = R_n(x)$，且$F(x) = f(x) - f(x) = 0$。每个满足$k \le n$的$f^{(k)}$都在$I$上可导。由乘积法则和链式法则，含$k \ge 1$的项的导数为
$$ \frac{f^{(k+1)}(t)}{k!} (x - t)^k - \frac{f^{(k)}(t)}{(k-1)!} (x - t)^{k-1} , $$
含$k = 0$的项的导数为$f'(t)$。在对$k$求和时，每一项的第二部分都与前一项的第一部分相抵消。只剩最后一项的第一部分，且
$$ F'(t) = -\frac{f^{(n+1)}(t)}{n!} (x - t)^n . $$ {#eq:tay-f-prime}
现在设$G$在$J$上连续，在内部点可导，且在那里$G' \ne 0$。由在$J$上应用的@thm:cauchy-mean-value可知，存在$J$的一个内点$\xi$，使得$\big(F(x) - F(a)\big) G'(\xi) = \big(G(x) - G(a)\big) F'(\xi)$，即
$$ R_n(x)\, G'(\xi) = \big(G(x) - G(a)\big) \frac{f^{(n+1)}(\xi)}{n!} (x - \xi)^n . $$
对于@thm:taylor-lagrange取$G(t) = (x - t)^{n+1}$。然后$G'(\xi) = -(n + 1)(x - \xi)^n \ne 0$和$G(x) - G(a) = -(x - a)^{n+1}$。除以$G'(\xi)$得到@eq:tay-lagrange。对于@thm:taylor-cauchy取$G(t) = t$。然后$G' = 1$和$G(x) - G(a) = x - a$，得到@eq:tay-cauchy。
:::

两种形式是表示同一个数的不同方式$R_n(x)$，仅在小数点位置不同$\xi$。拉格朗日形式是最常用的。柯西形式在某些情况下能给出更好的界限，例如@exr:tay-log-series。对于$n = 0$，两者都是中值定理。

该定理并未说明$\xi$的位置，因此在实际应用中，我们使用位于$a$与$x$之间的$f^{(n+1)}$的界值。

::: corollary cor:tay-bound (误差界)
在@thm:taylor-lagrange的假设下，设$|f^{(n+1)}(t)| \le M$对所有位于$a$与$x$之间的$t$成立。则
$$ |f(x) - T_n(x)| \le \frac{M}{(n+1)!} |x - a|^{n+1} . $$ {#eq:tay-bound}
:::

这个界有两个因素使其变小：当$x$接近$a$时的幂$|x - a|^{n+1}$，以及对大$n$的阶乘$(n+1)!$。界$M$可能随$n$增大而增长，此时阶乘必须占优势。

::: example ex:tay-exp-remainder (指数函数的余项)
对$\exp$在 0 处，由@thm:taylor-lagrange得到
$$ \exp(x) = 1 + x + \frac{x^2}{2!} + \dots + \frac{x^n}{n!} + \frac{\exp(\xi)}{(n+1)!} x^{n+1} $$
其中$\xi$在 0 与$x$之间。由于$\exp > 0$，所以当$x > 0$时余项为正。因此对所有$x > 0$和所有$n$，$\exp(x) > 1 + x + \dots + x^n/n!$成立，特别地$\exp(x) > x^n/n!$成立。@sec:tay-flat用到了这一点。对每个固定的$x$，由$\exp$的单调性有$|\exp(\xi)| \le \exp(|x|)$；又由@ex:ser-ratio，$|x|^{n+1}/(n+1)! \to 0$。所以当$n \to \infty$时余项趋于 0，并且
$$ \exp(x) = \sum_{k=0}^{\infty} \frac{x^k}{k!} \quad \text{for all real } x . $$
对于$x = 1$这得到$e = \sum_{k \ge 0} 1/k!$，即第四章的级数。第十六章证明了本论证所使用的关于$\exp$的事实。
:::

同样地，$\sin$和$\cos$的所有导数均被 1 所限制，因此它们在 0 处的余项最多为 $|x|^{n+1}/(n+1)!$。所以，@ex:tay-exp-sin的泰勒多项式对所有 $x$都收敛于 $\sin x$和 $\cos x$。

::: check chk:tay-remainder
1. 在$a = 0$处，用$n = 1$写出$f(x) = 1/(1 - x)$的@eq:tay-lagrange，并与@ex:tay-polynomials的精确余项作比较。
2. 在$[-1, 1]$上估计$T_3$对$\sin$在 0 处的误差。利用$T_3 = T_4$。
3. @thm:taylor-lagrange对次数为$n$的多项式$f$说了什么？
:::
