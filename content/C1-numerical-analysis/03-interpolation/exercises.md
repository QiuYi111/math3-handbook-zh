---
title: 练习
---

::: exercise exr:itp-three-forms {level=1}
取节点$0, 1, 2, 3$和值$1, 0, 3, 4$。

1. 用单项式基表示时，求解范德蒙德方程组以得到$p$的系数。
2. 将$p$用拉格朗日形式@eq:itp-lagrange-form和牛顿形式@eq:itp-newton表示。
3. 在$x = 1.5$处计算三种形式，并验证它们一致。
:::

::: exercise exr:itp-weights-three {level=1}
1. 计算节点 $-1, 0, 2$的重心坐标。
2. 使用@eq:itp-bary的第二种形式，代入$3, 1, 3$求得$p(1)$。
3. 在单项式基中求$p$，并验证你的值。
:::

::: exercise exr:itp-table-power {level=1}
1. 列出 $f(x) = 2^{x}$ 在 $0, 1, 2, 3$ 处的差商表。
2. 用牛顿插值形式估算$2^{1.5}$，并与$\sqrt{8}$比较。
3. 证明对于这个 $f$ 和节点 $0, 1, \dots, k$，差商为 $1/k!$。
:::

::: exercise exr:itp-lebesgue-small {level=1}
1. 证明在 $[a, b]$ 上任意两点 $a < b$ 处，都有 $\Lambda_1 = 1$。
2. 计算点$-1, 0, 1$的勒贝格函数，并证明$\Lambda_2 = \frac{5}{4}$。
:::

::: exercise exr:itp-vandermonde-columns {level=2}
给出 @prop:itp-vandermonde-det 的第二个证明。按 $j = n, n - 1, \dots, 1$ 的顺序，将 $x_0$ 乘第 $j - 1$ 列并从第 $j$ 列中减去，然后沿第一行展开。
:::

::: exercise exr:itp-sin-five {level=2}
在 $[0, \frac{\pi}{2}]$ 上五个等距点处对 $\sin$ 插值。

1. 使用@eq:itp-error-bound和@prop:itp-ell-equispaced对$[0, \frac{\pi}{2}]$的误差进行估计。
2. 最大误差为 $2.2 \cdot 10^{-4}$。解释为何误差界约大 2 倍。
:::

::: exercise exr:itp-powers {level=2}
让$x_0, \dots, x_n$互不相同。

1. 证明：对 $f(x) = x^{n}$，有 $f[x_0, \dots, x_n] = 1$；对 $f(x) = x^{m}$，若 $m < n$，则 $f[x_0, \dots, x_n] = 0$。
2. 证明 $f[x_0, \dots, x_n] = x_0 + x_1 + \dots + x_n$ 对于 $f(x) = x^{n + 1}$。使用多项式 $x^{n + 1} - \ell(x)$。
:::

::: exercise exr:itp-cheb-first {level=2}
第一类切比雪夫点为 $x_j = \cos \theta_j$，其中 $\theta_j = (2j + 1)\pi/(2n + 2)$，$j = 0, \dots, n$；它们是 $T_{n + 1}$ 的零点。

1. 证明它们的节点多项式是$\ell = 2^{-n} T_{n + 1}$，因此$\lvert \ell \rvert \le 2^{-n}$在$[-1, 1]$上成立。
2. 证明重心权重与 $(-1)^{j} \sin \theta_j$ 成正比。
:::

::: exercise exr:itp-spline-three {level=2}
1. 求经过$s$、$(0, 0)$、$(1, 1)$、$(2, 0)$的自然三次样条。
2. 计算 $\int_0^2 s''^2$，并将其与三个点的二次插值的相同积分进行比较，正如 @thm:itp-holladay 所预测的那样。
:::

::: exercise exr:itp-hermite-recip {level=2}
设 $f(x) = 1/(1 + x)$。

1. 利用重结点差商表，求 $f$ 在 $0$ 和 $1$ 处的三次埃尔米特插值 $p$。
2. 计算 $f(\frac{1}{2}) - p(\frac{1}{2})$，并将其与 @eq:itp-hermite-error 比较。
3. 求 $x = \frac{1}{2}$ 处的 $\xi$，它在定理 @thm:itp-hermite 中给出。
:::

::: exercise exr:itp-abs-rate {level=2 compute=true}
使用 Go 包 `interp`，对偶数的 $n$ （从 $1000$ 起），用 `ChebyshevWeights` 和 `Barycentric` 在次数为 $n$ 的切比雪夫点上对 $f(x) = \lvert x \rvert$ 插值。在 $0$ 附近加密的网格上测量最大误差。

1. 拟合 $\lVert f - p_n \rVert_\infty \approx C n^{-\alpha}$，并给出 $C$ 和 $\alpha$。
2. 在$[-1, 1]$中，误差最大的位置在哪里？请结合$f$的光滑性加以解释。
:::

::: exercise exr:itp-holladay-clamped {level=3}
设 $s$ 为满足 $s(x_i) = y_i$、$s'(a) = \alpha$ 和 $s'(b) = \beta$ 的固支三次样条。证明：对任意满足 $g(x_i) = y_i$、$g'(a) = \alpha$、$g'(b) = \beta$ 的 $g \in C^2[a, b]$，有 $\int_a^b s''^2 \le \int_a^b g''^2$，且等号成立当且仅当 $g = s$。
:::

::: exercise exr:itp-lebesgue-lower {level=3}
设 $x_j = jh$, $j = 0, \dots, n$, 且 $n \ge 1$。证明 $\Lambda_n \ge 2^{n}/(8 n^2)$。求勒贝格函数在 $x = h/2$ 处的值，并利用 $\binom{2n}{n} \ge 4^{n}/(2n + 1)$。
:::

::: exercise exr:itp-derivative-node {level=3}
设$f \in C^{n + 1}[a, b]$，设$p_n$在$[a, b]$中互不相同的节点$x_0, \dots, x_n$处插值$f$，并设$0 \le k \le n$。证明存在$\xi \in [a, b]$，使得
$$ f'(x_k) - p_n'(x_k) = \frac{f^{(n + 1)}(\xi)}{(n + 1)!} \, \ell'(x_k) . $$
:::

::: exercise exr:itp-clamped-system {level=3}
1. 证明带有端点行 @sec:itp-splines 的固支样条方程组严格对角占优，因此固支样条存在且唯一。
2. 证明：若三次函数 $f$ 满足 $\alpha = f'(a)$ 和 $\beta = f'(b)$，则其固支样条为 $f$。
:::

::: exercise exr:itp-runge-region {level=4 source=runge1901}
按照龙格的论文。对于 $[-1, 1]$ 上等距的节点和当 $n \to \infty$ 时的极限，描述复平面中界定收敛区域的曲线，并证明对 $1/(1 + 25 x^2)$，插值多项式恰好在 $\lvert x \rvert < 0.7267$ 上收敛。
:::

::: exercise exr:itp-bary-stability {level=4 source=higham2004}
证明 Higham 的结果：第一种重心形式是向后稳定的，每个 $f_j$ 的相对扰动大小为 $O(nu)$，并用 $\Lambda_n$ 推导第二种形式的前向误差界。
:::

## 谈谈它

- 范德蒙德矩阵和重心公式描述同一个多项式。为什么用 20 个等距节点时，前者会丢失全部有效数字，而后者不会？
- 在切比雪夫点上插值，对任何比连续稍光滑的函数都收敛。那为什么人们仍要用样条拟合测量数据？
- 龙格函数在整个实轴上解析。是什么性质决定了它在等距点上的收敛性？这一性质在实轴上无法看出。
- 小项目：编写一个 Go 程序，读取一个在等间距网格上的测量值表，拟合一个自然样条和一个非结点样条，并在两端附近绘制它们之间的差值。
