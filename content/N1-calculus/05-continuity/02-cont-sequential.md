---
title: 数列准则
---

回到函数 $H$ 的 @ex:cont-no-limit，以 $H(x) = 0$ 代 $x < 0$，以 $H(x) = 1$ 代 $x \ge 0$。沿序列 $x_n = -1/n$ 向 0 移动：值 $H(x_n)$ 是 $0, 0, 0, \dots$，极限为 0。沿 $y_n = 1/n$ 向 0 移动：值是 $1, 1, 1, \dots$，极限为 1。两条路径趋近于同一点却得到两个不同的极限，这便是一个说明 $H$ 在 0 处无极限的简明证明。

这个想法一般都成立。函数的极限是关于所有靠近$a$的点的陈述。序列的极限是关于一条趋向$a$的路径的陈述。函数在$L$处有极限，当且仅当每一条路径都趋向$L$。

::: theorem thm:sequential-criterion (数列准则)
设$f : D \to \mathbb{R}$，并设$a$如@def:function-limit所述。那么$\lim_{x \to a} f(x) = L$当且仅当：对$D$中满足$x_n \ne a$（对所有$n$）且$x_n \to a$的每个数列$(x_n)$，都有$f(x_n) \to L$。
:::

::: proof
假设首先有$\lim_{x \to a} f(x) = L$，设$(x_n)$是$D$中的一个序列，满足$x_n \ne a$和$x_n \to a$。令$\varepsilon > 0$。$f$的极限得到一个$\delta > 0$，使得当$x \in D$且$0 < |x - a| < \delta$时，有$|f(x) - L| < \varepsilon$。由于$x_n \to a$，存在一个$N$，使得对$n \ge N$有$|x_n - a| < \delta$，而$x_n \ne a$给出$0 < |x_n - a|$。因此，对$n \ge N$有$|f(x_n) - L| < \varepsilon$，且$f(x_n) \to L$。

反过来，我们证明逆否命题。假设当$x \to a$时，$f(x)$不趋向$L$。那么定义对某个$\varepsilon > 0$不成立：对这个$\varepsilon$，没有任何$\delta$适用。特别地，对每个$n \ge 1$，$\delta = 1/n$都不适用。所以存在一点$x_n \in D$，满足
$$ 0 < |x_n - a| < \frac1n \quad\text{and}\quad |f(x_n) - L| \ge \varepsilon . $$
数列 $(x_n)$位于 $D$中，具有 $x_n \ne a$，且趋向于 $a$，根据夹逼定理（@thm:squeeze）。但 $f(x_n)$始终距离 $L$至少为 $\varepsilon$，因此 $f(x_n)$不趋向于 $L$。
:::

::: lean thm:sequential-criterion
:::

证明的前半部分是直接验证。后半部分需要对每一个$n$使用一个$x_n$，并且从无限多个非空集合中各选一个元素；这就是第10章F1中的可数选择。该定理有两个用途，分别对应两个方向。

::: corollary cor:cont-no-limit-test (无极限的检验)
若存在两个序列$(x_n)$和$(y_n)$在$D$中，其所有项均不同于$a$，且都趋于$a$，使得$f(x_n)$和$f(y_n)$收敛于不同的极限，则$\lim_{x \to a} f(x)$不存在。若存在一个这样的序列使得$f(x_n)$不收敛，同样成立。
:::

::: proof
若$\lim_{x \to a} f(x) = L$，则@thm:sequential-criterion得出$f(x_n) \to L$和$f(y_n) \to L$，且数列的极限唯一（@thm:limit-unique）。
:::

::: example ex:cont-sequential-no-limit (没有极限的函数)
1. 设 $g(x) = 1/x$对于 $x \ne 0$。序列 $x_n = 1/n$趋近于 0，而 $g(x_n) = n$不收敛。因此 $g$在 0 处没有极限。
2. 狄利克雷函数在有理数$x$处取$D(x) = 1$，在无理数$x$处取$D(x) = 0$。设$a$为任意数。由有理数的稠密性（@thm:reals-rationals-dense），存在满足$a < x_n < a + 1/n$的有理数$x_n$。同样地，存在满足$a < y_n < a + 1/n$的无理数$y_n$：取满足$a/\sqrt2 < q < (a + 1/n)/\sqrt2$的有理数$q \ne 0$，令$y_n = q\sqrt2$，它之所以是无理数，是因为$\sqrt2$是无理数。于是对所有$n$都有$D(x_n) = 1$和$D(y_n) = 0$，所以$D$在任何点都没有极限。
3. （使用$\sin$；第16章有定义。）设$s(x) = \sin(1/x)$对于$x \ne 0$。沿$x_n = 1/(2\pi n + \pi/2)$的值为$\sin(2\pi n + \pi/2) = 1$，沿$y_n = 1/(2\pi n)$的值为$0$。因此$s$在0处无极限。@fig:cont-failures（c）显示了图像。
:::

另一个方向是将关于数列的定理转化为关于函数的定理。第2章中关于数列极限的每一个事实，都对应于函数极限的一个事实，且它们的证明完全相同。取一个数列$x_n \to a$，应用数列的这一事实得到$f(x_n)$，并使用@thm:sequential-criterion。下一节将对和、积与商进行这种转化。

::: remark rem:cont-sequential-variants (其他类型的极限)
同样的证明给出@sec:cont-function-limits中其他极限的数列准则。对于右极限，使用满足$x_n > a$的数列。对于无穷处的极限，使用满足$x_n \to \infty$的数列；在证明的后半部分，用$x_n > n$代替$|x_n - a| < 1/n$。对于$\lim_{x \to a} f(x) = \infty$，结论变为$f(x_n) \to \infty$（@def:tends-to-infinity）。
:::

::: pitfall pit:cont-one-sequence
一个数列不足以证明极限存在。沿$x_n = 1/n$，对所有$n$，狄利克雷函数都满足$D(x_n) = 1$，所以$D(x_n) \to 1$；但$D$在 0 处没有极限。该准则要求对每一个趋于$a$的数列都成立。计算机在$a + 10^{-k}$处（对$k = 1, 2, 3, \dots$）计算$f$，只检验了一个数列，所以它的表格只是极限存在的证据，永远不是证明。
:::

::: check chk:cont-sequential
1. 用两个数列来说明$\lim_{x \to 0} \dfrac{|x|}{x}$不存在。
2. 函数$f(x) = x^2$在 3 处的极限是 9。@thm:sequential-criterion对$f(3 + (-1)^n/n)$说了什么？
3. 在反过来那一半的证明中，为什么必须有$x_n \ne a$？它用的是@def:function-limit的哪一部分？
:::
