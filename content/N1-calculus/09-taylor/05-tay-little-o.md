---
title: 小o与皮亚诺余项
---

在$a$附近，随着$n$增大，幂$(x - a)^n$变小的速度更快，如@fig:tay-little-o所示。一种简写的记法可将函数的大小与这些幂进行比较。它使泰勒定理能在较弱的假设下表述，也使泰勒多项式的计算变得简短。

::: figure fig:tay-little-o {fig=n1-little-o width=0.9}
（a）$[-1, 1]$上的幂$h$$h^2$$h^3$。（b）$[-0.1, 0.1]$上的同样这些幂。在小间隔上，与$h$相比，$h^2$和$h^3$几乎为0：它们是$h$的小o。
:::

::: definition def:little-o-at-point (一点处的小o和大O)
设$f$和$g$定义在集合$D$上，$a$是一个点，使得对每个满足$r > 0$的区间$(a - r, a + r)$，它都含有$D$中异于$a$的点，如@def:function-limit所示。若对每个$\varepsilon > 0$，都存在$\delta > 0$使下式成立，则称当$x \to a$时，$f$是$g$的**小 o**，记作$f(x) = o(g(x))$：
$$ |f(x)| \le \varepsilon\, |g(x)| \quad \text{for all } x \in D \text{ with } 0 < |x - a| < \delta . $$
当存在$C > 0$和$\delta > 0$，使得对所有满足$0 < |x - a| < \delta$的$x \in D$都有$|f(x)| \le C |g(x)|$时，则称$f$是$g$在$x \to a$时的**大O**，记作$f(x) = O(g(x))$。
:::

若对$a$附近的$x \ne a$有$g(x) \ne 0$，则$f(x) = o(g(x))$表示当$x \to a$时$f(x)/g(x) \to 0$，而$f(x) = O(g(x))$表示$f/g$在$a$附近有界。函数$o(g(x))$不是某一个固定函数。这里的符号$=$是简写，表示“是某种量级的”。当$f(x) - h(x) = o(g(x))$时，我们写作$f(x) = h(x) + o(g(x))$。按此记法，由@prop:linear-approximation，$f$在$a$处可导当且仅当$f(x) = f(a) + f'(a)(x - a) + o(x - a)$。

::: proposition prop:tay-o-rules (小o的法则)
设$m$和$n$为自然数，所有命题均指$x \to a$。

1. 若$f(x) = o\big((x - a)^n\big)$且$g(x) = o\big((x - a)^n\big)$，则$f(x) + g(x) = o\big((x - a)^n\big)$。
2. 若$f(x) = o\big((x - a)^n\big)$且$g(x) = O\big((x - a)^m\big)$，则$f(x)\, g(x) = o\big((x - a)^{m+n}\big)$。
3. 若$m > n$，则$(x - a)^m = o\big((x - a)^n\big)$；并且$f(x) = o\big((x - a)^m\big)$可推出$f(x) = o\big((x - a)^n\big)$。
:::

::: proof
1. 给定$\varepsilon > 0$，对$f$和$g$分别取$\delta$为$\varepsilon/2$，并取两者中较小的一个。则$|f + g| \le \varepsilon |x - a|^n$。
2. 设$|g(x)| \le C |x - a|^m$对$0 < |x - a| < \delta_1$成立。给定$\varepsilon > 0$，取$\delta_2$，使得$|f(x)| \le (\varepsilon/C) |x - a|^n$。当$|x - a|$小于这两个数时，有$|f g| \le \varepsilon |x - a|^{m+n}$。
3. 当$|x - a| < \min(1, \varepsilon)$时，有$|x - a|^m = |x - a|^{m-n} |x - a|^n \le \varepsilon |x - a|^n$，因为$m - n \ge 1$。第二部分成立，因为当$|x - a| < 1$时有$|x - a|^m \le |x - a|^n$。
:::

::: lean prop:tay-o-rules
:::

对每个$n$，当$f^{(n+1)}$在$a$附近有界时，拉格朗日形式给出$R_n(x) = O\big((x - a)^{n+1}\big)$，因此$R_n(x) = o\big((x - a)^n\big)$。下一个定理仅需$n$阶导数就能得到相同结论，最后一个定理则只需在点$a$处成立。

::: theorem thm:taylor-peano (带佩亚诺余项的泰勒定理)
设$n \ge 1$，设$f$在包含$a$的开区间$I$上$n - 1$次可导，且设$f^{(n)}(a)$存在。则
$$ f(x) = T_n(x) + o\big((x - a)^n\big) \quad \text{as } x \to a . $$ {#eq:tay-peano}
:::

::: proof
我们对$n$作归纳。当$n = 1$时，命题为$f(x) - f(a) - f'(a)(x - a) = o(x - a)$，这正是$f'(a)$的定义。

设$n \ge 2$，且该定理对$n - 1$及所有函数成立。则$f$在$I$上可导，函数$f'$在$I$上$n - 2$次可导，且$(f')^{(n-1)}(a) = f^{(n)}(a)$存在。逐项求导@eq:tay-polynomial：$T_n$（即$f$）的导数是$T_{n-1}$（即$f'$）。因此$R_n' = f' - T_{n-1} f'$是$f'$的$n - 1$阶余项，于是对$n - 1$应用该定理可得$R_n'(t) = o\big((t - a)^{n-1}\big)$。

设$\varepsilon > 0$。取$\delta > 0$，使得对$0 < |t - a| < \delta$有$|R_n'(t)| \le \varepsilon |t - a|^{n-1}$。设$0 < |x - a| < \delta$。由于$R_n(a) = 0$，@thm:mean-value给出一个介于$a$与$x$之间的$\xi$，满足$R_n(x) = R_n'(\xi)(x - a)$。于是
$$ |R_n(x)| \le \varepsilon |\xi - a|^{n-1} |x - a| \le \varepsilon |x - a|^n . $$
所以 $R_n(x) = o\big((x - a)^n\big)$。
:::

皮亚诺形式对给定的$x$不给出界。它只说明当$x \to a$时$R_n(x)$趋于0的速度。作为交换，它要求更少：当$n = 2$时，函数$f'$只需在$a$处可导。

把$f$逼近到$o\big((x - a)^n\big)$阶的多项式是泰勒多项式。这让我们不用求导就能找到泰勒多项式。

::: proposition prop:taylor-uniqueness (泰勒多项式的唯一性)
设$p$和$q$是次数不超过$n$的多项式，且当$x \to a$时$p(x) - q(x) = o\big((x - a)^n\big)$。则$p = q$。特别地，若$f$满足@thm:taylor-peano和$f(x) = p(x) + o\big((x - a)^n\big)$的条件，则$p = T_n$。
:::

::: proof
写$p(x) - q(x) = \sum_{k=0}^{n} c_k (x - a)^k$，并假设某个$c_k \ne 0$。设$m$是满足$c_k \ne 0$的最小$k$。则
$$ \frac{p(x) - q(x)}{(x - a)^m} = c_m + c_{m+1}(x - a) + \dots + c_n (x - a)^{n-m} \to c_m \ne 0 $$
当$x \to a$时。但左边是$(x - a)^{n-m} \big(p(x) - q(x)\big)/(x - a)^n$，它趋于0。这是矛盾，所以$p = q$。对于第二个命题，由$p - T_n = (f - T_n) - (f - p) = o\big((x - a)^n\big)$和@thm:taylor-peano以及@prop:tay-o-rules可得。
:::

::: example ex:tay-uniqueness (不用导数的泰勒多项式)
1. 将$u = -x^2$代入$1/(1 - u) = 1 + u + \dots + u^m + u^{m+1}/(1 - u)$。则
$$ \frac{1}{1 + x^2} = 1 - x^2 + x^4 - \dots + (-1)^m x^{2m} + (-1)^{m+1} \frac{x^{2m+2}}{1 + x^2} . $$
最后一项是$o(x^{2m+1})$。由@prop:taylor-uniqueness，这个和在0处的泰勒多项式为$T_{2m+1}$，因此$f^{(2m)}(0) = (-1)^m (2m)!$且$f^{(2m+1)}(0) = 0$。直接计算这些导数很繁琐。
2. 由@ex:tay-polynomials和@thm:taylor-peano，有$\sqrt{1 + x} = 1 + \tfrac12 x - \tfrac18 x^2 + o(x^2)$和$1/(1 - x) = 1 + x + x^2 + o(x^2)$。相乘，并由@prop:tay-o-rules将三次项及更高次项并入$o(x^2)$：
$$ \frac{\sqrt{1 + x}}{1 - x} = 1 + \frac32 x + \frac{11}{8} x^2 + o(x^2) . $$
所以这就是在0处商的泰勒多项式$T_2$。
:::

::: example ex:tay-limit (用泰勒多项式求极限)
由@ex:tay-uniqueness，$\sqrt{1 + x} - 1 - x/2 = -\tfrac18 x^2 + o(x^2)$。所以
$$ \lim_{x \to 0} \frac{\sqrt{1 + x} - 1 - x/2}{x^2} = \lim_{x \to 0} \Big( -\frac18 + \frac{o(x^2)}{x^2} \Big) = -\frac18 . $$
@ex:mvt-lhopital利用洛必达法则分两步求得此极限。泰勒多项式立刻显示出是哪一项决定极限。
:::

::: check chk:tay-little-o
1. 当$x \to 0$时，$x^2 \sin(1/x)$是否等于$o(x)$？它是$O(x^2)$吗？
2. 用@prop:taylor-uniqueness求$(1 + x)^2 / (1 - x)$在0处的$T_2$。
3. 求 $\lim_{x \to 0} \big(1/(1 - x) - 1 - x\big)/x^2$。
:::
