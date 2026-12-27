---
title: 级数的乘积
---

两个有限和相乘，规则是“每一项与每一项相乘”。对于两个级数，还必须决定按什么顺序把无穷多个乘积相加。多项式提示了一种顺序。把$1 + x + x^2 + \cdots$乘以它自己，按$x$的同次幂合并：
$$ (1 + x + x^2 + \cdots)(1 + x + x^2 + \cdots) = 1 + 2x + 3x^2 + 4x^3 + \cdots , $$
因为$x^n$来自$x^k \cdot x^{n-k}$，其中$k = 0, 1, \dots, n$，共有$n + 1$种方式。对于$|x| < 1$，左边是$1/(1 - x)^2$，由@prop:ser-geometric得到。如果两个级数的乘积就是按这种方式合并后得到的级数，那么
$$ \sum_{n=0}^\infty (n + 1) x^n = \frac{1}{(1 - x)^2} \quad\text{for } |x| < 1 . $$
对于$x = \tfrac12$这说明了$1 + \tfrac22 + \tfrac34 + \tfrac48 + \cdots = 4$，且部分和$1, 2, 2.75, 3.25, 3.5625, \dots$确实接近于4。本节证明当两个级数都绝对收敛时，该规则是正确的。

::: definition def:cauchy-product (柯西乘积)
级数$\sum_{n=0}^\infty a_n$和$\sum_{n=0}^\infty b_n$的**柯西乘积**是级数$\sum_{n=0}^\infty c_n$，其中
$$ c_n = \sum_{k=0}^{n} a_k b_{n-k} = a_0 b_n + a_1 b_{n-1} + \dots + a_n b_0 . $$
:::

这里级数从$n = 0$开始，如同幂级数一样。@fig:ser-cauchy-grid把乘积$a_i b_j$画成网格中的点。项$c_n$是沿对角线$i + j = n$上的点之和，部分和$c_0 + \dots + c_N$是三角形$i + j \le N$中的点之和。

::: figure fig:ser-cauchy-grid {fig=n1-cauchy-product-grid width=0.5}
点$(i, j)$代表乘积$a_i b_j$。柯西乘积的项$c_n$是对角线$i + j = n$上的和，这条对角线上有$n + 1$个点；图中画出了对角线$c_0, \dots, c_4$。
:::

::: theorem thm:cauchy-product (绝对收敛级数的柯西乘积)
设$\sum_{n=0}^\infty a_n = A$和$\sum_{n=0}^\infty b_n = B$绝对收敛。那么它们的柯西乘积$\sum c_n$绝对收敛，并且$\sum_{n=0}^\infty c_n = AB$。
:::

::: proof
设$A_N$、$B_N$和$C_N$分别是到指标$N$为止的前n项和，设$\bar A = \sum |a_n|$，$\bar B = \sum |b_n|$。乘积$A_N B_N$是正方形$0 \le i, j \le N$中所有$a_i b_j$的和，而$C_N$是三角形$i + j \le N$中所有项的和。因此$A_N B_N - C_N$是正方形中满足$i + j > N$的那些点上项的和。在每个这样的点上，$i > N/2$或$j > N/2$。所以
$$ |A_N B_N - C_N| \le \Bigl(\sum_{i > N/2} |a_i|\Bigr) \bar B + \bar A \Bigl(\sum_{j > N/2} |b_j|\Bigr) . $$
当$N \to \infty$时，由@prop:ser-tail，这两个尾项都趋于0。又由@thm:limit-algebra，$A_N B_N \to AB$，所以$C_N \to AB$。

为证绝对收敛，$|c_n| \le \sum_{k=0}^n |a_k| |b_{n-k}|$，所以$\sum_{n=0}^N |c_n|$至多是三角形中$|a_i||b_j|$之和，而后者至多为$\bar A \bar B$。由@prop:ser-nonneg-bounded，级数$\sum |c_n|$收敛。
:::

::: lean thm:cauchy-product
:::

::: example ex:ser-cauchy-geometric (两个几何级数)
对于$|x| < 1$和$|y| < 1$，$\sum x^n$与$\sum y^n$的柯西乘积的项为$c_n = \sum_{k=0}^n x^k y^{n-k}$。两个级数都绝对收敛，因此$\sum c_n = \frac{1}{(1 - x)(1 - y)}$。结合$y = x$，这就是开头提到的级数$\sum (n + 1)x^n$，现已证明。
:::

::: example ex:ser-cauchy-exp (指数级数)
设 $E(x) = \sum_{n=0}^\infty \frac{x^n}{n!}$，由比值判别法可知，它对每一个实数 $x$ 绝对收敛。级数 $E(x)$ 与 $E(y)$ 的柯西乘积的项为
$$ c_n = \sum_{k=0}^n \frac{x^k}{k!} \frac{y^{n-k}}{(n - k)!} = \frac{1}{n!} \sum_{k=0}^n \binom{n}{k} x^k y^{n-k} = \frac{(x + y)^n}{n!} $$
由二项式定理可知，所以 $E(x)E(y) = E(x + y)$。在第16章中，函数 $E$是指数函数 $E(x) = e^x$，此恒等式是规则 $e^x e^y = e^{x+y}$。
:::

::: example ex:ser-cauchy-fails (一个发散的乘积)
设$a_n = b_n = \frac{(-1)^n}{\sqrt{n + 1}}$。由@thm:alternating-series-test，级数$\sum a_n$收敛，但只是条件收敛。它与自身的柯西乘积的各项为
$$ c_n = (-1)^n \sum_{k=0}^n \frac{1}{\sqrt{(k + 1)(n - k + 1)}} . $$
两个因子$k + 1$和$n - k + 1$的和是$n + 2$，所以它们的乘积至多为$\bigl(\frac{n + 2}{2}\bigr)^2$。因此每个分式$n + 1$至少为$\frac{2}{n + 2}$，于是$|c_n| \ge \frac{2(n + 1)}{n + 2} \ge 1$。各项不趋于0，乘积发散。不能同时去掉两个级数中任何一个的绝对收敛条件。
:::

::: remark rem:ser-mertens
弗朗茨·梅尔滕斯于1875年证明：只要两个级数中一个绝对收敛、另一个收敛，它们的柯西乘积就收敛于$AB$[@mertens1875]。此时乘积可能只是条件收敛。@exr:ser-mertens-check要求检验一个特例。
:::

::: pitfall pit:ser-product-termwise
两个级数的乘积不是它们各项乘积的级数 $a_n b_n$。对于 $\sum \frac{1}{2^n} = 2$（来自 $n = 0$），级数 $\sum \frac{1}{2^n}\cdot\frac{1}{2^n} = \sum \frac{1}{4^n}$ 的和是 $\tfrac43$，而不是 $4$。两个和的乘积必须包含所有乘积 $a_i b_j$，而不仅仅是那些具有 $i = j$ 的乘积。
:::

::: check chk:ser-cauchy-product
1. $c_0, c_1, c_2, c_3$为$\sum a_n$与$\sum b_n$的柯西乘积。
2. 求$\sum_{n=0}^\infty x^n$和$\sum_{n=0}^\infty (-x)^n$的柯西乘积，其中$|x| < 1$，并用$\frac{1}{1 - x^2}$检验。
3. 哪些乘积$a_i b_j$落在正方形$i, j \le 4$内，却不在三角形$i + j \le 4$内？共有多少个？
:::
