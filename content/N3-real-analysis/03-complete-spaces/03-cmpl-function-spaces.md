---
title: 函数空间是完备的
---

$\mathbb{R}^m$的证明是逐个坐标求极限，然后取有限多个下标$N_k$中的最大值。对于定义在无限集上的函数，或有无穷多项的数列，坐标有无穷多个，而无穷多个下标未必有最大值。下面的论证避开了这一点。它先利用柯西性质固定$N$，再让另一个下标在不等式中趋于无穷。

::: theorem thm:cmpl-bounded-functions (有界函数的空间是完备的。)
对每个集合$X$，有界函数$X \to \mathbb{R}$的空间$B(X)$在一致距离$d_\infty$下是完备的。
:::

::: proof
设$(f_n)$是$B(X)$中的一个柯西序列。对每个$x \in X$，都有$|f_n(x) - f_m(x)| \le d_\infty(f_n, f_m)$，因此$(f_n(x))$是实数域上的一个柯西序列。由柯西准则可知，它有极限，我们称之为$f(x)$。这定义了一个函数$f \colon X \to \mathbb{R}$，并证明该函数属于$B(X)$，且满足$f_n \to f$。

设 $\varepsilon > 0$，选取 $N$ 满足 $d_\infty(f_n, f_m) < \varepsilon$ 以用于 $m, n \ge N$。固定 $n \ge N$ 和 $x \in X$。对每个 $m \ge N$，
$$ |f_n(x) - f_m(x)| < \varepsilon . $$
设 $m \to \infty$。左边趋于 $|f_n(x) - f(x)|$，所以 $|f_n(x) - f(x)| \le \varepsilon$。这对每个 $x$ 成立，且具有相同的 $N$。取 $n = N$ 得 $|f(x)| \le |f_N(x)| + \varepsilon$，因此 $f$ 有界且属于 $B(X)$。对 $x$ 取上确界得 $d_\infty(f_n, f) \le \varepsilon$ 对每个 $n \ge N$ 成立。所以 $f_n \to f$ 在 $B(X)$ 中。
:::

::: lean thm:cmpl-bounded-functions
:::

极限$f$在证明中是$f_n$的逐点极限，且收敛是均匀的，如同N1（@prop:uniform-cauchy）中柯西准则对均匀收敛的情形。@fig:cmpl-uniform-limit显示了以$\varepsilon$为半宽、围绕$f_N$的带状区域，该区域包含所有后续项及极限。

::: figure fig:cmpl-uniform-limit {fig=n3-cmpl-uniform-limit width=0.8}
函数$f_n(x) = \sum_{k=1}^n \sin(kx)/k^2$在$[0, 2\pi]$上的部分和按一致距离构成柯西序列。图中阴影是以$f_3$为中心、半宽为$\varepsilon = \tfrac13$的带状区域。后面的部分和$f_6$和$f_{40}$都在其中，极限也在其中，因为$\sum_{k > 3} 1/k^2 < \tfrac13$。
:::

第一章中有两个空间是特殊情况。有界序列空间$\ell^\infty$就是$B(\mathbb{N})$，所以它是完备的。连续函数空间$C[a, b]$按一致距离定义，是$B([a, b])$的子集，因为$[a, b]$上的连续函数有界。

::: corollary cor:cmpl-continuous-functions (空间$C[a, b]$是完备的)
空间$C[a, b]$在一致距离$d_\infty$下是完备的。
:::

::: proof
$B([a, b])$中连续函数序列的极限是一致极限，因此由@thm:uniform-limit-continuous可知它是连续的。所以由@thm:mtop-closed-sequential可知，$C[a, b]$是$B([a, b])$的闭集，再由@thm:cmpl-closed-subspace可知它完备。
:::

::: lean cor:cmpl-continuous-functions
:::

同样的方法是先固定$N$，再让另一个下标趋于无穷；对$\ell^2$中的平方和，逐项处理部分和。

::: proposition prop:cmpl-l2-complete (空间$\ell^2$是完备的)
平方可和序列的空间$\ell^2$在度量$d_2$下是完备的。
:::

::: proof
设$(x^{(n)})$是$\ell^2$中的一个柯西序列，记$x^{(n)}_k$为$x^{(n)}$的第$k$项。由于$|x^{(n)}_k - x^{(m)}_k| \le d_2(x^{(n)}, x^{(m)})$，每个序列$(x^{(n)}_k)_n$都是实数中的柯西序列，其极限为$y_k$。令$y = (y_k)$。

设$\varepsilon > 0$，选取$N$，使当$m, n \ge N$时，$d_2(x^{(n)}, x^{(m)}) < \varepsilon$。固定$n \ge N$和一个数$K$。对$m \ge N$，
$$ \sum_{k=1}^K \big( x^{(n)}_k - x^{(m)}_k \big)^2 \le d_2\big(x^{(n)}, x^{(m)}\big)^2 < \varepsilon^2 . $$
令这个有限和中的$m \to \infty$，得到$\sum_{k=1}^K (x^{(n)}_k - y_k)^2 \le \varepsilon^2$。该上界对每个$K$成立，所以级数$\sum_k (x^{(n)}_k - y_k)^2$收敛，其和至多为$\varepsilon^2$。因此序列$x^{(n)} - y$属于$\ell^2$。由于对实数$a$和$b$有$(a - b)^2 \le 2a^2 + 2b^2$，两个$\ell^2$中的序列之差仍属于$\ell^2$。所以$y = x^{(n)} - (x^{(n)} - y)$属于$\ell^2$。最后，对每个$n \ge N$都有$d_2(x^{(n)}, y) \le \varepsilon$，所以$x^{(n)} \to y$。
:::

::: lean prop:cmpl-l2-complete
:::

同样的证明，改用绝对值之和，可说明$\ell^1$是完备的（@exr:cmpl-l1-complete）。

## 函数空间的一个不完备形式

空间$C[0, 1]$在第一章中还有另一个度量，即@prop:ms-l1-distance中的$L^1$距离$d_1(f, g) = \int_0^1 |f - g|$。在这个度量下，空间不完备。原因是，连续函数可以在面积意义下逼近一个跳跃函数。

::: proposition prop:cmpl-l1-incomplete ($L^1$距离不是完备的)
空间$C[0, 1]$配备$L^1$距离$d_1$，它不完备。
:::

::: proof
对$n \ge 2$，设$f_n$为斜坡函数：在$0$上取$[0, \tfrac12]$，在$[\tfrac12, \tfrac12 + \tfrac1n]$上从$0$线性上升到$1$，在$1$上取$[\tfrac12 + \tfrac1n, 1]$，如图@fig:cmpl-tent-l1所示。对$m > n$，$f_n$与$f_m$的图像仅在$[\tfrac12, \tfrac12 + \tfrac1n]$上方不同，它们之间的区域是一个高为$1$、底为$\tfrac1n - \tfrac1m$的三角形。所以
$$ d_1(f_n, f_m) = \tfrac12 \big( \tfrac1n - \tfrac1m \big) < \tfrac{1}{2n} , $$
因而$(f_n)$是柯西序列。

假设对某个连续函数$f$有$f_n \to f$成立。这一事实我们要用两次：如果$g \ge 0$在区间$[c, e]$上连续，且$\int_c^e g = 0$成立，那么在该区间上$g = 0$。事实上，如果某点处$g(t) > 0$成立，那么在$t$附近的一个小区间上$g > g(t)/2$成立，该小区间上的积分为正。每个$f_n$在$[0, \tfrac12]$上都等于$0$，所以$\int_0^{1/2} |f| \le d_1(f_n, f) \to 0$，且在$[0, \tfrac12]$上$f = 0$。对每个$\delta > 0$和每个$n > 1/\delta$，函数$f_n$在$[\tfrac12 + \delta, 1]$上等于$1$。所以$\int_{1/2 + \delta}^1 |1 - f| \le d_1(f_n, f) \to 0$，且在$[\tfrac12 + \delta, 1]$上$f = 1$。这对每个$\delta > 0$都成立，所以在$(\tfrac12, 1]$上$f = 1$。于是$f(\tfrac12) = 0$，而当$x > \tfrac12$时$f(x) = 1$，且$f$在$\tfrac12$处不连续。这一矛盾说明$(f_n)$在$C[0, 1]$中没有极限。
:::

::: figure fig:cmpl-tent-l1 {fig=n3-cmpl-tent-l1 width=0.5}
@prop:cmpl-l1-incomplete的$f_2$、$f_4$和$f_{16}$斜坡。它们从$0$上升到$x = \tfrac12$，然后加速上升至$1$。它们之间的面积是一个细小的三角形，因此在$L^1$距离下构成一个柯西序列。在面积上，它们逐渐逼近虚线阶梯，而该阶梯并不连续。
:::

相同的斜坡序列在统一距离下不是柯西序列，因为$d_\infty(f_n, f_{2n}) = \tfrac12$对每个$n$成立。因此，$C[0, 1]$上的两种度量在柯西序列上不同，正如arctan度量与通常度量在$\mathbb{R}$上所表现的那样。阶梯函数位于$C[0, 1]$之外，许多其他由$d_1$的柯西序列的极限也位于其外。第13章构建了一个可积函数空间，其中这些序列具有极限，这是$L^1$空间的一种初步形式。

::: check chk:cmpl-function-spaces
1. 设 $x^{(n)} = (1, \tfrac12, \dots, \tfrac1n, 0, 0, \dots)$。$(x^{(n)})$是$\ell^2$中的柯西序列吗？求其极限。
2. 设 $f_n(x) = x^n$ 在 $[0, 1]$ 上。计算 $d_1(f_n, 0)$ 和 $d_\infty(f_n, 0)$。$(f_n)$ 对于 $d_1$ 是柯西序列吗？对于 $d_\infty$ 呢？
3. 设$X$是一个含一个点的集合。空间$B(X)$是什么？
:::
