---
title: 孤立奇点
---

像$\sin z / z$、$1/z^2$或$e^{1/z}$这样的函数在$0$附近全纯，但在$0$处无定义。围绕该点的去心圆盘上的洛朗级数描述了函数在该点附近的行为。

## 三种类型

::: definition def:laur-isolated (孤立奇点)
设$f$在去心圆盘$D'(a, r) = \{ 0 < |z - a| < r \}$上全纯，其中$r > 0$。则$a$是$f$的一个**孤立奇点**。函数在$a$处可以有定义，也可以没有定义；它在该处的值无关紧要。
:::

::: lean def:laur-isolated
:::

由@thm:laur-laurent取环域$A(a; 0, r)$，该函数有洛朗级数
$$ f(z) = \sum_{n = -\infty}^{\infty} c_n (z - a)^n \quad (0 < |z - a| < r) . $$ {#eq:laur-punctured}

::: definition def:laur-principal-part (主部)
$f$在孤立奇点$a$处的**主部**是级数@eq:laur-punctured的负幂部分$\sum_{n \ge 1} c_{-n} (z - a)^{-n}$。
:::

::: lean def:laur-principal-part
:::

由@def:laur-laurent-series之后的讨论取$r = 0$，可知@eq:laur-punctured的负幂部分在$|z - a| > 0$下收敛。因此主部$P(z)$在$\mathbb{C} \setminus \{a\}$上全纯，而$f - P$在$D'(a, r)$上是幂级数之和。若在$a$处取值$c_0$，则函数$f - P$在整个圆盘$D(a, r)$上全纯。主部承担了$f$在$a$处的全部异常行为；下面三种类型的区别只在于主部。

::: definition def:laur-removable (可去奇点)
如果存在在$D(a, r)$上全纯的函数$g$，且在$D'(a, r)$上满足$g = f$，那么$f$的孤立奇点$a$就是**可去奇点**。
:::

::: lean def:laur-removable
:::

::: definition def:laur-pole (极点)
如果$f$在$a$处的主部至少有一个非零项，且只有有限多个非零项，那么$f$的孤立奇点$a$就是**极点**。
:::

::: lean def:laur-pole
:::

::: definition def:laur-essential (本质奇点)
如果$f$在$a$处的主部有无穷多个非零项，那么$f$的孤立奇点$a$就是**本质奇点**。
:::

::: lean def:laur-essential
:::

奇点是可去奇点，当且仅当它的主部是$0$。如果主部是$0$，则$g = f - P$在$g(a) = c_0$处取值所得的函数就是延拓。如果存在延拓$g$，它在$a$处的泰勒级数在$D'(a, r)$上收敛到$f$，因此由@prop:laur-uniqueness可知它就是洛朗级数，不含负幂项。所以每个孤立奇点恰好属于三种类型中的一种。

::: example ex:laur-types (在$0$处的三种类型)
1. 对于$z \neq 0$，正弦级数给出$\frac{\sin z}{z} = 1 - \frac{z^2}{3!} + \frac{z^4}{5!} - \cdots$。主部是$0$，所以$0$是一个可去奇点。延拓在$0$处的值为$1$。
2. 函数$\frac{1 + z}{z^2} = z^{-2} + z^{-1}$在$0$处的主部为$z^{-2} + z^{-1}$，所以$0$是极点。
3. 函数$e^{1/z}$在$0$处的主部为$\sum_{n \ge 1} z^{-n}/n!$，有无穷多项。所以$0$是本质奇点。
:::

@fig:laur-removable展示了第一个函数在实轴上的图像。图像在$0$处有一个空缺，延拓把它补上。

::: figure fig:laur-removable {fig=n5-laur-removable width=0.6}
$\sin x / x$的图像为$-12 \le x \le 12$。该函数在$0$处未定义，但在该点趋于$1$，点$(0, 1)$填补了空缺。零点位于$x = k\pi$、$k \neq 0$。
:::

## 黎曼定理

我们如何不计算洛朗级数就能看出奇点是可去的？只要$f$在该点附近有界即可。

::: theorem thm:laur-riemann-removable (黎曼关于可去奇点的定理)
设$a$是$f$的孤立奇点。假设对某个$s > 0$，有$|f(z)| \le M$对$0 < |z - a| < s$成立。则$a$是$f$的可去奇点。更一般地，当$z \to a$时有$(z - a) f(z) \to 0$，结论仍然成立。
:::

::: proof
我们证明一般形式。对足够小的$\rho > 0$，设$M(\rho)$为$|f|$在$C(a, \rho)$上的最大值。由假设，当$\rho \to 0$时$\rho \, M(\rho) \to 0$。对于$n \ge 1$，由@prop:laur-coefficients得
$$ |c_{-n}| \le M(\rho) \, \rho^{n} = \rho M(\rho) \cdot \rho^{n - 1} \le \rho M(\rho) \quad (\rho \le 1) . $$
右端趋于$0$，而$c_{-n}$与$\rho$无关。所以对每个$n \ge 1$，有$c_{-n} = 0$，于是主部为$0$。有界函数满足$|(z - a) f(z)| \le M |z - a| \to 0$。
:::

::: lean thm:laur-riemann-removable
:::

该定理有一个有用的表达形式。设$f$在$D'(a, r)$上全纯，并且在$a$处连续，或至少在$a$附近有界。则$f$可延拓为在$D(a, r)$上的全纯函数，且该延拓在$a$处解析。对$a$处的导数无需任何条件。

::: example ex:laur-riemann (带可去点的商)
设 $f(z) = (e^z - 1 - z)/z^2$ 对于 $z \neq 0$。在 $0$ 附近，级数给出 $|e^z - 1 - z| \le |z|^2 \sum_{n \ge 2} |z|^{n-2}/n! \le |z|^2 e^{|z|}$。因此 $|f(z)| \le e$ 对于 $0 < |z| < 1$，而 @thm:laur-riemann-removable 表明 $0$ 是可去奇点。级数给出了该延拓在 $0$ 处的值 $\frac12$。
:::

::: pitfall pit:laur-real-bounded (在实轴上有界并不足够。)
函数$f(z) = e^{-1/z^2}$满足$0 < f(x) \le 1$对所有实数$x \ne 0$，且当$x \to 0$时趋近于$f(x) \to 0$。但$0$是一个本质奇点，因为$e^{-1/z^2} = \sum_n (-1)^n z^{-2n}/n!$。在虚轴上，$f(iy) = e^{1/y^2} \to \infty$。黎曼定理需要在整个去心邻域上有界。
:::

::: check chk:laur-classification
1. 分类$0$处的$\frac{1 - \cos z}{z^2}$、$\frac{\cos z}{z^3}$和$z \sin \frac1z$的奇点。
2. 求$\frac{e^z}{z^2}$在$0$处的主部。
3. 设$f$在$D'(0, 1)$上全纯，且满足$|f(z)| \le |z|^{-1/2}$。证明$0$是可去奇点，因此$f$实际上在$0$附近有界。
:::
