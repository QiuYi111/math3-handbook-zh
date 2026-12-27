---
title: 逐点收敛及其失去的东西
---

几何级数的部分和是多项式$s_n(x) = 1 + x + \cdots + x^{n-1}$。由@prop:ser-geometric可知，对每个满足$|x| < 1$的固定$x$，数$s_n(x)$趋于$1/(1 - x)$。因此我们有一个函数序列$s_1, s_2, s_3, \dots$，并且在$(-1, 1)$的每一点处，这些函数值构成一个收敛的数列。第一个定义要求的正是这一点。

::: definition def:pointwise-convergence (逐点收敛)
设$D \subseteq \mathbb{R}$，并设$n = 1, 2, 3, \dots$和$f : D \to \mathbb{R}$上的函数为$f_n : D \to \mathbb{R}$。当对每个$x \in D$都有$f_n(x) \to f(x)$时，称序列$(f_n)$在$D$上**逐点收敛**到$f$。用@def:sequence-limit写出：对每个$x \in D$和每个$\varepsilon > 0$，存在$N$，使得
$$ |f_n(x) - f(x)| < \varepsilon \quad\text{for all } n \ge N . $$ {#eq:fs-pointwise}
则$f$是$(f_n)$的逐点极限，我们在$D$上写$f_n \to f$。
:::

@eq:fs-pointwise中的$N$可能依赖于$\varepsilon$和$x$。逐点极限是唯一的，因为每个数列$f_n(x)$的极限都是唯一的。

::: example ex:fs-pointwise (逐点极限)
1. $f_n(x) = x^n$在$[0, 1]$上。对于$0 \le x < 1$，由@prop:geometric-sequence-limit得$x^n \to 0$，并且$1^n = 1$。所以极限是$f(x) = 0$：对于$0 \le x < 1$，为$f(1) = 1$；对于另外的点，是@fig:fs-xn-pointwise中的函数。$N$依赖于$x$：$x^n < 0.1$在$x = 0.5$处从$n = 4$起成立，在$x = 0.9$处从$n = 22$起成立，在$x = 0.99$处从$n = 230$起成立。
2. $f_n(x) = x/n$在$\mathbb{R}$上。对于每个固定的$x$，$x/n \to 0$，因此$f_n \to 0$在$\mathbb{R}$上。
3. $s_n(x) = 1 + x + \cdots + x^{n-1}$在$(-1, 1)$上。这里$s_n \to f$与$f(x) = 1/(1 - x)$。
:::

反例：$f_n(x) = x^n$在$[0, 2]$上不逐点收敛，因为当$x > 1$时，$x^n \to \infty$。在$[-1, 1]$上也不收敛，因为$(-1)^n$没有极限。定义域是命题的一部分。

每一点上的不等式在取极限后仍成立。这是逐点收敛保留的结构的一部分。

::: proposition prop:fs-pointwise-keeps (逐点极限保留的性质)
设$f_n \to f$和$g_n \to g$在$D$上逐点成立。

1. $f_n + g_n \to f + g$和$f_n g_n \to fg$在$D$上逐点成立。
2. 若$f_n(x) \le g_n(x)$对所有$n$和所有$x \in D$成立，则$f(x) \le g(x)$对所有$x \in D$成立。
3. 如果每个$f_n$在$D$上递增，那么$f$在$D$上递增。
:::

::: proof
修正 $x \in D$。第一部分是 @thm:limit-algebra 对于序列 $(f_n(x))$ 和 $(g_n(x))$。第二部分是 @prop:limit-preserves-le 对于相同的序列。对于第三部分，令 $x < y$ 代入 $D$。则对所有 $n$ 都有 $f_n(x) \le f_n(y)$，而第二部分用于两个点，得到 $f(x) \le f(y)$。
:::

::: lean prop:fs-pointwise-keeps
:::

严格不等式不一定保留：对$x \in (0, 1)$中所有$n$都有$x^n > 0$，但在这些点处的极限为0。另外还有三个性质会失去，每一个失去的性质都有简单的例子。

第一个失去的性质是连续性。每个$x^n$在$[0, 1]$上连续，但逐点极限在1处不连续。这个失去的性质涉及两个极限的顺序。先取$x$的极限，再取$n$的极限：
$$ \lim_{n \to \infty} \lim_{x \to 1^-} x^n = \lim_{n \to \infty} 1 = 1 , \qquad \lim_{x \to 1^-} \lim_{n \to \infty} x^n = \lim_{x \to 1^-} 0 = 0 . $$ {#eq:fs-two-orders}
如果极限函数在1处连续，两个结果就会相等。

第二个失去的性质是积分。对于$n \ge 1$，设$g_n$为在$[0, 1/n]$上的帐篷形函数，其峰值$2n$位于$1/(2n)$：
$$ g_n(x) = \begin{cases} 4n^2 x & 0 \le x \le \tfrac{1}{2n} , \\ 4n - 4n^2 x & \tfrac{1}{2n} \le x \le \tfrac1n , \\ 0 & \tfrac1n \le x \le 1 . \end{cases} $$
每个$g_n$都连续，其图像围成一个底为$1/n$、高为$2n$的三角形，因此按@def:riemann-integral的意义有$\int_0^1 g_n = 1$。但$g_n \to 0$在$[0, 1]$上逐点成立：对所有$n$有$g_n(0) = 0$，而且当$x > 0$时，只要$1/n \le x$成立，就有$g_n(x) = 0$。所以
$$ \lim_{n \to \infty} \int_0^1 g_n = 1 \ne 0 = \int_0^1 \lim_{n \to \infty} g_n . $$
@fig:fs-moving-bump展示了这些帐篷形函数以及在某一点的取值。

::: figure fig:fs-moving-bump {fig=n1-moving-bump width=1}
(a) 帐篷形函数$g_1$、$g_2$和$g_4$。每个函数的高度都是前一个的两倍，宽度是前一个的一半，所以面积都是 1。(b) $g_n(0.3)$在$n = 1, \dots, 10$时的取值：它们依次是$1.2$、$3.2$、$1.2$，然后是 0，因为当$n \ge 4$时，$0.3$落在$[0, 1/n]$之外。积分值一直保持在值为 1 的虚线上。
:::

第三个失去的性质是导数。设$f_n(x) = x^n/n$定义在$[0, 1]$上。则$0 \le f_n(x) \le 1/n$，所以$f_n \to 0$。由@def:derivative的定义，$f_n'(x) = x^{n-1}$。这趋于第一个例子中那个有跳跃的函数；在$x = 1$处，对所有$n$都有$f_n'(1) = 1$，而极限函数 0 的导数为 0。所以导数的极限不是极限的导数。

::: pitfall pit:fs-n-depends-on-x
在@eq:fs-pointwise中，$N$是在$x$选定之后才选的。不要以为同一个$N$对所有$x$都适用。对于$x^n$在$[0, 1)$上以及$\varepsilon = 0.1$，没有哪个$N$在所有点上都适用：对每个$N$，点$x = 0.1^{1/N}$在$[0, 1)$内，并且$x^N = 0.1$。上述三处失去的性质，其证明都在这一步失败。
:::

::: check chk:fs-pointwise
1. 求$f_n(x) = \dfrac{nx}{1 + nx}$在$[0, \infty)$上的逐点极限。它连续吗？
2. 求$f_n(x) = \dfrac{1}{1 + nx^2}$在$\mathbb{R}$上的逐点极限。
3. 给出一个在$[0, 1]$上定义的连续函数序列，该序列在每一点都趋于0，并且对每个$n$都有$\int_0^1 f_n = n$。
:::
