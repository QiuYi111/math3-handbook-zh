---
title: 第一个空隙
---

哪些数是$1/k(\xi)$的值？由Hurwitz定理，没有值小于$\sqrt5$。下面我们将看到，从那里起，这些值并不填满一个区间。

::: definition def:dcfr-lagrange-spectrum (拉格朗日谱)
**拉格朗日谱**是由所有数$1/k(\xi)$组成的集合，其中$\xi$遍历满足$k(\xi) > 0$的无理数。
:::

由@ex:dcfr-constants可知，它包含$\sqrt5$、$\sqrt8$、$\sqrt{221}/5$和$\sqrt{12}$。这里的“谱”指一组值。它与算子的谱无关。

## 二次型

兰兰从另一个问题得到了相同的数值。设$f(x, y) = \alpha x^2 + \beta xy + \gamma y^2$具有实系数，且判别式为$D = \beta^2 - 4\alpha\gamma > 0$。在整数点处，$\lvert f\rvert$与$\sqrt D$相比，最小可以小到什么程度？

::: definition def:dcfr-markov-spectrum (马尔可夫谱)
对上述型$f$，设$m(f)$为$\lvert f(x, y)\rvert$在整数点$(x, y) \neq (0, 0)$上的最大下界。**马尔可夫谱**是所有$f$在满足$D > 0$且$m(f) > 0$时的数$\sqrt D/m(f)$组成的集合。
:::

下极限$k(\xi)$只看大的$q$，而$m(f)$看所有整数点。对整系数型来说，这没有区别。

::: proposition prop:dcfr-form (二次无理数与二次型) {lean="none: Mathlib has no approximation constant"}
设$f(x, y) = Ax^2 + Bxy + Cy^2$的系数为整数，且$D = B^2 - 4AC > 0$不是完全平方数。若$f(\xi, 1) = 0$，则$k(\xi) = m(f)/\sqrt D$。所以对每个二次无理数$\xi$，$1/k(\xi)$都属于马尔可夫谱。
:::

::: proof
设$\xi'$为另一个根。则$A \neq 0$，$f(p, q) = A(p - q\xi)(p - q\xi')$和$\lvert A\rvert\,\lvert\xi - \xi'\rvert = \sqrt D$。在除$0$外的所有整数点上，$\lvert f\rvert$的值为正整数，因此$m(f) \geq 1$得以实现。

首先，设$p$为最接近$q\xi$的整数，其中$q \geq 1$。由于$p - q\xi' = q(\xi - \xi') + (p - q\xi)$，
$$ m(f) \leq \lvert f(p, q)\rvert \leq \lVert q\xi\rVert\,\bigl(q\sqrt D + \lvert A\rvert\bigr) . $$
除以$\sqrt D + \lvert A\rvert/q$，令$q \to \infty$。这得到$k(\xi) \geq m(f)/\sqrt D$。

对于另一个不等式，我们无限多次地重复最小值。设$\lvert f(x_0, y_0)\rvert = m(f)$，并设$T + U\sqrt D > 1$满足$T^2 - DU^2 = 1$（@thm:pell-existence）。由$\sqrt D = \pm(2A\xi + B)$和$A\xi^2 + B\xi + C = 0$得到$\sqrt D\,\xi = \pm(-B\xi - 2C)$。所以形如$x - y\xi$的数集（其中$x, y$为整数）对乘以$\sqrt D$和乘以$\varepsilon = T - U\sqrt D$封闭。对$n \geq 1$，令$x_n - y_n\xi = \varepsilon^n(x_0 - y_0\xi)$。共轭方程为$x_n - y_n\xi' = \varepsilon^{-n}(x_0 - y_0\xi')$。将两式相乘，并用$A$，即可看出$f(x_n, y_n) = f(x_0, y_0)$。

这里 $0 < \varepsilon < 1$，所以 $x_n - y_n\xi \to 0$而不具 $0$。因此 $\lvert y_n\rvert \to \infty$，且 $\lvert x_n - y_n\xi\rvert = \lVert y_n\xi\rVert$对大的 $n$成立。然后
$$ m(f) = \lvert A\rvert\,\lVert y_n\xi\rVert\,\bigl\lvert y_n(\xi - \xi') + (x_n - y_n\xi)\bigr\rvert, $$
右边是$\lvert y_n\rvert\,\lVert y_n\xi\rVert\sqrt D$加上一个趋于$0$的项。所以$k(\xi) \leq m(f)/\sqrt D$。
:::

例如$x^2 - xy - y^2$有$D = 5$，并取到值$1$，所以又有$k(\varphi) = 1/\sqrt5$。型$5x^2 - 9xy - 7y^2$有$D = 221$和根$[\overline{2; 2, 1, 1}]$。由@ex:dcfr-constants，$\lvert f\rvert$的最小值为$5$，例如在$(1, 0)$处取到。

对非二次的数，同样有$1/k(\xi)$属于马尔可夫谱[@cusickflahive1989，第3章]。我们不需要这个结论。

## 两个最小的值

::: theorem thm:dcfr-first-two (两个最小的值) {lean="none: Mathlib has no approximation constant"}
设$\xi$为无理数，且设$\varphi = \frac{1+\sqrt5}{2}$。

1. 如果$\xi$等价于$\varphi$，那么$1/k(\xi) = \sqrt5$。
2. 如果$\xi$等价于$\sqrt2$，那么$1/k(\xi) = \sqrt8$。
3. 在所有其他情形下，$1/k(\xi) \geq \frac{17}{6} > \sqrt8$。

所以$\sqrt5$是拉格朗日谱的最小元素，$\sqrt8$是下一个元素，两者之间没有其他元素。
:::

证明计划：如果大项部分商不出现，那么从某处起，部分商列表由$1$和$2$组成。它要么是常数，这时我们已知其值；要么它无限多次地出现一个$2$挨着一个$1$。然后我们估计此时@prop:dcfr-constant。

::: proof
前两个命题由@cor:dcfr-same-constant和@ex:dcfr-constants推出。现在设$\xi$既不等价于$\varphi$，也不等价于$\sqrt2$。我们写出$S_n = x_{n+1} + q_{n-1}/q_n$，因此得到$1/k(\xi) = \limsup S_n$。

若$a_{n+1} \geq 3$对无穷多个$n$成立，则$S_n > x_{n+1} > 3$对这些$n$成立，且$1/k(\xi) \geq 3$。

否则，从某处起$a_n \leq 2$。如果对大的$n$，所有$a_n$都是$1$，那么$\xi$的某个完全商为$[1; 1, 1, \dots] = \varphi$，且$\xi$等价于$\varphi$。如果对大的$n$，所有$a_n$都是$2$，那么某个完全商为$[2; 2, 2, \dots] = 1 + \sqrt2$，且$\xi$等价于$\sqrt2$。这两种情形都被排除。所以$1$和$2$都无限多次出现，并且有无穷多个$n$满足$a_{n+1} = 2$和$a_{n+2} = 1$。

对于如此大的 $n$，我们有 $x_{n+2} < 2$，所以 $x_{n+1} = 2 + 1/x_{n+2} > \frac52$。而且 $q_n/q_{n-1} = [a_n; a_{n-1}, \dots, a_1] < a_n + 1 \leq 3$，所以 $q_{n-1}/q_n > \frac13$。因此 $S_n > \frac52 + \frac13 = \frac{17}{6}$无穷多次成立，且 $1/k(\xi) \geq \frac{17}{6}$。最后 $\bigl(\frac{17}{6}\bigr)^2 = \frac{289}{36} > 8$。
:::

第三个值是$\sqrt{221}/5$（@exr:dcfr-third）。马尔可夫找到了小于$3$的所有值，下一节对此进行描述（@fig:dcfr-spectrum）。

::: figure fig:dcfr-spectrum {fig=t8-dcfr-spectrum width=1.0}
上图：下一节中$m = 1, 2, 5, 13, 29, \dots$时小于$3$的值。它们在$3$处聚集。下图：直线更长的一段。从$6$起，每个数都是$1/k(\xi)$的一个值（@rem:dcfr-hall-ray）。在$3$与$6$之间，图中只显示$\sqrt{12}$和$\sqrt{13}$。
:::

::: check chk:dcfr-spectrum
1. 求$\xi = \frac{1}{7 + \varphi}$和$\xi = \sqrt2 + \frac12$的$1/k(\xi)$。第二个数使用@prop:dcfr-form。
2. 证明：拉格朗日谱中大于$3$且小于$4$的每个数，都来自某个$\xi$，它对所有充分大的$n$满足$a_n \leq 3$。
3. @thm:dcfr-first-two的证明在哪里用到了$n$的“大”？
:::
