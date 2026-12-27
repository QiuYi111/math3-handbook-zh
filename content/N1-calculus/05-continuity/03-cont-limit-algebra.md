---
title: 极限的运算法则
---

在中学里，求$\lim_{x \to 2} (x^2 + 3x)$是通过对每一部分取极限，得到$4 + 6 = 10$。如果按定义，每遇到一个新公式就要从头证明，重新找一个$\delta$。本节的法则一次就办好了这件事。它们就是第 2 章关于数列的法则（@thm:limit-algebra），借助数列准则推广过来。

::: proposition prop:cont-limit-algebra (和的极限、积的极限与商的极限)
设$f$和$g$是定义在$D$上的函数，$a$如@def:function-limit所述，且$\lim_{x \to a} f(x) = L$和$\lim_{x \to a} g(x) = M$。则：

1. $\lim_{x \to a} \big(f(x) + g(x)\big) = L + M$和$\lim_{x \to a} c f(x) = cL$适用于每个数$c$；
2. $\lim_{x \to a} f(x) g(x) = LM$;
3. 若$M \ne 0$，则$\lim_{x \to a} f(x)/g(x) = L/M$，其中$f/g$定义在满足$g(x) \ne 0$的$x \in D$的集合上。
:::

::: proof
设$(x_n)$是$D$中的一个序列，满足$x_n \ne a$和$x_n \to a$。由@thm:sequential-criterion可知，$f(x_n) \to L$和$g(x_n) \to M$。由@thm:limit-algebra可知，$f(x_n) + g(x_n) \to L + M$、$c f(x_n) \to cL$和$f(x_n) g(x_n) \to LM$。这对每个这样的序列都成立，所以@thm:sequential-criterion在另一方向上给出第1和第2部分。

第3部分中，我们先检查商在$a$附近是否有定义的点。取$\varepsilon = |M|/2$，由$g$的极限：存在$\delta_0 > 0$满足$|g(x) - M| < |M|/2$，因此对满足$0 < |x - a| < \delta_0$的$x \in D$，有$|g(x)| > |M|/2 > 0$。所以$g(x) \ne 0$对$D$中靠近$a$的所有点成立，且$a$满足@def:function-limit中$f/g$的定义域条件。现在令$(x_n)$是该定义域中的一个序列，满足$x_n \ne a$和$x_n \to a$。则$g(x_n) \to M \ne 0$，而@thm:limit-algebra给出$f(x_n)/g(x_n) \to L/M$。
:::

::: lean prop:cont-limit-algebra
:::

这些规则对单侧极限和无穷处的极限同样适用，证明相同，由@rem:cont-sequential-variants可知。夹逼定理也同样适用。

::: proposition prop:cont-squeeze (函数的夹逼定理)
设$f$、$g$和$h$是$D$上的函数，对靠近$a$的每个$x \in D$（$x \ne a$），有$f(x) \le g(x) \le h(x)$。若$\lim_{x \to a} f(x) = \lim_{x \to a} h(x) = L$，则$\lim_{x \to a} g(x) = L$。
:::

::: proof
对于$D$中满足$x_n \ne a$的序列$x_n \to a$，当$n$很大时，项$x_n$接近$a$，所以当$n$很大时，有$f(x_n) \le g(x_n) \le h(x_n)$。两个外层序列都趋于$L$，由@thm:squeeze可得$g(x_n) \to L$。再由@thm:sequential-criterion得$g$的极限。
:::

同理，由@prop:limit-preserves-le可得：若在$a$附近$f(x) \le g(x)$在$x$处成立，且两个极限都存在，则$\lim_{x \to a} f(x) \le \lim_{x \to a} g(x)$。

::: example ex:cont-limit-algebra (用规则求极限)
1. 多项式。由$\lim_{x \to a} x = a$（取$\delta = \varepsilon$）和$\lim_{x \to a} c = c$，积法则给出$\lim_{x \to a} x^2 = a^2$，再由归纳法得$\lim_{x \to a} x^k = a^k$对每个$k$成立。和法则再给出每个多项式$p$的$\lim_{x \to a} p(x) = p(a)$。例如$\lim_{x \to 2} (x^2 + 3x) = 10$。
2. 含$0/0$的商。对$\lim_{x \to 2} \dfrac{x^3 - 8}{x - 2}$，商法则不适用，因为分母趋于0。对$x \ne 2$可以约分：$\dfrac{x^3 - 8}{x - 2} = x^2 + 2x + 4$，这个多项式的极限是$4 + 4 + 4 = 12$。约分后的式子在所有$x \ne 2$处取相同的值，所以极限相同。
3. 含$0/0$的根式。对$x > -1$、$x \ne 0$，分子分母同乘$\sqrt{1 + x} + 1$：
$$ \frac{\sqrt{1 + x} - 1}{x} = \frac{(1 + x) - 1}{x\left(\sqrt{1 + x} + 1\right)} = \frac{1}{\sqrt{1 + x} + 1} . $$
一旦知道当$x \to 0$时$\sqrt{1 + x} \to 1$（见下文@ex:cont-sqrt），最后的形式就趋于$\tfrac12$。
4. 无穷处的极限。对于$x \ne 0$，
$$ \frac{3x^2 + x}{x^2 + 5} = \frac{3 + 1/x}{1 + 5/x^2} , $$
且当$x \to \infty$时$1/x \to 0$。由这些规则得极限$3/1 = 3$。
5. 夹逼。利用@ex:cont-sequential-no-limit中的狄利克雷函数$D$，函数$x D(x)$在有理数$x$处等于$x$，在无理数$x$处等于0。由于$-|x| \le x D(x) \le |x|$，且当$x \to 0$时$|x| \to 0$，由@prop:cont-squeeze可得$\lim_{x \to 0} x D(x) = 0$，尽管$D$本身在0处没有极限。
:::

计算机对例3给出另一种视角。在`float64`算术中，公式$(\sqrt{1 + x} - 1)/x$对$x = 10^{-6}$给出$0.49999987\dots$，但对$x = 10^{-12}$给出$0.50004\dots$，对$x = 10^{-16}$给出0。原因是相消：$\sqrt{1 + x}$与1几乎在所有数位上相同，相减后只剩舍入误差。形式$1/(\sqrt{1 + x} + 1)$没有减法，能给出全精度的$0.5$。极限是关于精确数值的陈述，@exr:cont-cancellation将进一步探讨这一点。

::: pitfall pit:cont-limit-rules-need-limits
这些规则要求各部分的极限存在，商法则还需要$M \ne 0$。和可以有极限而各部分没有极限：设$H$是@ex:cont-no-limit，则$H(x)$和$1 - H(x)$在0处都没有极限，但它们的和恒为1。所以由“$f + g$有极限”无法推出$f$和$g$的任何结论。分子分母都趋于0的商可以有任意极限，也可以没有极限：比较$x/x$、$x^2/x$和$x/x^2$在0处的情形。
:::

::: check chk:cont-limit-algebra
1. 求 $\lim_{x \to -1} \dfrac{x^2 + 3x + 2}{x + 1}$ 和 $\lim_{x \to 3} \dfrac{x^2 + 1}{x - 1}$。
2. 求 $\lim_{x \to \infty} \dfrac{2x^3 - x}{5x^3 + 4x^2}$ 和 $\lim_{x \to -\infty} \dfrac{x + 1}{x^2 + 1}$。
3. 给出两个在 0 处无极限的函数 $f$ 和 $g$，使得它们的和 $f(x) g(x)$ 在 0 处有极限。
:::
