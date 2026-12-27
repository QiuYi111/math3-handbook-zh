---
title: 几乎处处与$L^1$距离
---

勒贝格准则指出，可积函数除了在测度为零的集合上外都是连续的。测度为零的集合不会影响积分值，因此值得为那些仅在这样的集合上不成立的性质赋予一个简短名称。借助这个名称，我们也可以说明级数步骤函数的极限为何会出问题。

## 几乎处处成立的性质

::: definition def:leb-almost-everywhere (几乎处处)
性质：如果点$x$（属于$[a, b]$）的某个性质**几乎处处**成立（记作 a.e.），指的是该性质不成立的点所成的集合测度为零。
:::

::: lean def:leb-almost-everywhere
:::

例如，狄利克雷函数和托迈函数都几乎处处等于 $0$，因为有理数集的测度为零。如果 $\{x : f(x) \ne g(x)\}$ 的测度为零，就说两个函数 $f$ 和 $g$ 几乎处处相等。用这种说法，@thm:leb-criterion 表明：$[a, b]$ 上的有界函数黎曼可积，当且仅当它几乎处处连续。

::: pitfall pit:leb-ae-continuity
“$f$ 几乎处处连续”这个说法，并不是“$f$ 几乎处处等于某个连续函数”这个说法。狄利克雷函数几乎处处等于函数 $0$，但它在任何一点都不连续。区间 $[0, 1]$ 上的阶梯函数 $\mathbf 1_{[1/2, 1]}$ 在除 $\frac12$ 外的每一点都连续，但没有任何连续函数与它几乎处处相等。
:::

::: proposition prop:leb-ae-zero-integral (测度为零的集合上的变化)
设$f$在$[a, b]$上是黎曼可积的，且$f = 0$几乎处处成立。则$\int_a^b f = 0$。因此，两个几乎处处相等的可积函数具有相同的积分。
:::

::: proof
设 $P$ 是一个划分。$P$ 的每一段长度都为正，所以它的测度不为零（@thm:leb-interval-not-null）。因此其中存在一点使 $f = 0$ 成立，于是 $f$ 在这一段上的下确界与上确界满足 $m_i \le 0 \le M_i$。从而对每个 $P$ 有 $L(f, P) \le 0 \le U(f, P)$；而积分介于所有下和与上和之间，所以积分等于 $0$。第二部分把第一部分的结论用于 $f - g$。
:::

::: lean prop:leb-ae-zero-integral
:::

“$f$ 可积”这个假设不能去掉：狄利克雷函数几乎处处等于 $0$，但它没有黎曼积分。黎曼积分通过函数的可积性“看到”测度为零的集合，尽管它在积分值上忽略这些集合。

## 阶梯函数与 $L^1$ 距离

勒贝格积分所基于的函数是N1中的阶梯函数（@exr:ri-step-functions）。

::: definition def:leb-step-function (区间上的阶梯函数)
区间 $[a, b]$ 上的**阶梯函数** $\varphi \colon [a, b] \to \mathbb{R}$ 是指这样的函数：存在划分 $a = x_0 < \dots < x_m = b$ 和数 $c_1, \dots, c_m$，使得对开区间段 $(x_{i-1}, x_i)$ 中的每个 $x$ 都有 $\varphi(x) = c_i$。函数值 $\varphi(x_i)$ 可以任意取。
:::

::: lean def:leb-step-function
:::

阶梯函数是可积的，且 $\int_a^b \varphi = \sum_i c_i (x_i - x_{i-1})$。两个阶梯函数的和、积、最大值 $\varphi \vee \psi$ 和最小值 $\varphi \wedge \psi$ 仍是阶梯函数：只需取两个划分的公共加细。两个几乎处处相等的阶梯函数只在有限个点上不同，因为测度为零的集合不包含任何开区间。

对于在$[a, b]$上可积的函数$f$和$g$，设
$$ d_1(f, g) = \int_a^b |f - g| . $$ {#eq:leb-d1}
这是 @prop:cmpl-l1-incomplete 的距离，定义在黎曼可积函数全体按几乎处处相等分类后得到的集合 $\mathcal R[a, b]$ 上。它是对称的，并满足三角不等式，但 $d_1(f, g) = 0$ 推不出 $f = g$。由 @prop:leb-ae-zero-integral，当 $f = g$ 几乎处处成立时，有 $d_1(f, g) = 0$。反过来也成立（@exr:leb-zero-integral）。所以 $d_1$ 是几乎处处相等的函数类上的一个度量。

空间 $C[0, 1]$ 在 $d_1$ 下不完备。它的极限会跑出 $C[0, 1]$，但 @prop:cmpl-l1-incomplete 证明中的极限是一个阶梯函数，仍然是可积的。胖康托集的例子说明，可积函数本身也不完备。

::: proposition prop:leb-l1-not-complete (黎曼可积函数不完备)
设 $\varphi_k = \mathbf 1_{S_k}$，其中 $S_k$ 是胖康托集构造的各个阶段。那么 $(\varphi_k)$ 是 $d_1$ 下的柯西序列，定义在 $[0, 1]$ 上，并且不存在黎曼可积函数 $g$ 满足 $d_1(\varphi_k, g) \to 0$。
:::

::: proof
对于$l > k$我们有$\varphi_l \le \varphi_k$，所以由@eq:leb-fat-length
$$ d_1(\varphi_k, \varphi_l) = \int_0^1 (\varphi_k - \varphi_l) = 2^{-k-1} - 2^{-l-1} < 2^{-k-1} . $$
所以这个序列是柯西序列。

假设 $g$ 可积，且 $d_1(\varphi_k, g) \to 0$。设 $I$ 是构造 $S$ 时去掉的某个开区间，且 $[c, d] \subseteq I$。当 $k$ 足够大时，$\varphi_k$ 在 $I$ 上等于 $0$，所以 $\int_c^d |g| \le d_1(\varphi_k, g) \to 0$。于是对 $(c, d)$ 中 $g$ 连续的点 $g = 0$ 有此项成立：如果在该点 $g(x) \ne 0$，那么 $|g| > |g(x)|/2$ 在 $x$ 附近的一个区间上成立，从而 $\int_c^d |g| > 0$。因此 $g = 0$ 在每个使 $g$ 连续的点 $[0, 1] \setminus S$ 成立。

现在设 $x \in S$ 是 $g$ 连续的点。围绕 $x$ 的每个区间都与某个被去掉的开区间相交，因为 $S$ 不包含任何区间。被去掉的区间测度不为零，所以其中有点使 $g$ 连续，在这些点上有 $g = 0$。因此 $g(x)$ 是一列零的极限，从而 $g(x) = 0$。

所以在每个使 $g$ 连续的点 $g = 0$ 成立，由 @thm:leb-criterion 这是几乎处处成立的。函数 $|g|$ 可积，且几乎处处等于 $0$，所以由 @prop:leb-ae-zero-integral 得 $\int_0^1 |g| = 0$。于是
$$ d_1(\varphi_k, g) \ge \int_0^1 \varphi_k - \int_0^1 |g| = \frac12 + 2^{-k-1} \ge \frac12 $$
对每个 $k$，这与 $d_1(\varphi_k, g) \to 0$ 矛盾。
:::

@fig:leb-l1-not-complete 展示了这个序列。它的自然极限是 $\mathbf 1_S$，其积分应为 $\lim \int \varphi_k = \frac12$。这个函数不是黎曼可积的（@prop:leb-fat-cantor）。下一节的勒贝格积分补上了这类极限，就像实数补上了有理数柯西序列的极限一样。

::: figure fig:leb-l1-not-complete {fig=n3-leb-l1-not-complete width=0.85}
(a) 阶梯函数 $\varphi_2 = \mathbf 1_{S_2}$，以及阴影部分，即 $\varphi_2$ 与 $\varphi_3$ 之间的区域。它的面积 $d_1(\varphi_2, \varphi_3) = 2^{-3} - 2^{-4}$ 是第 $3$ 阶段去掉的长度。(b) $\int_0^1 \varphi_k = \frac12 + 2^{-k-1}$ 的积分，其中 $k = 0, \dots, 8$。它们递减到 $\frac12$，但没有黎曼可积函数在距离 $d_1$ 下以积分 $\frac12$ 为极限。
:::

::: check chk:leb-almost-everywhere
1. 函数 $x \mapsto \sin(1/x)$（在 $0$ 处取值为 $0$）是否几乎处处等于 $[0, 1]$ 上的连续函数？
2. 设 $\varphi$ 是阶梯函数，满足 $\varphi \ge 0$ 且 $\int_a^b \varphi = 0$。证明：除有限个点外有 $\varphi = 0$。
3. 计算 $d_1(\varphi_0, \varphi_k)$，其中用到 @prop:leb-l1-not-complete 的序列。
:::
