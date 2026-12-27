---
title: 练习
---

::: exercise exr:nle-by-hand {level=1}
令 $f(x) = x^3 - x - 1$，根为 $p = 1.3247180$。对每种方法进行三步运算，并给出误差。

1. 用二分法求根，起始区间为$[1, 2]$。
2. 用试位法求根，起始区间为$[1, 2]$；用割线法求根，起始点为$x_0 = 1$、$x_1 = 2$。为什么它们起初的结果一致？
3. 用牛顿法求根，起始点为$x_0 = 1.5$。
:::

::: exercise exr:nle-half-plus {level=1}
求迭代公式$x_{n + 1} = x_n/2 + 1/x_n$在其正不动点处的阶数及其渐近误差常数。这是哪种方法？
:::

::: exercise exr:nle-reciprocal {level=1}
1. 推导求解$1/x - a$的牛顿法迭代公式$x_{n + 1} = x_n (2 - a x_n)$，其中$a > 0$。
2. 对哪些$x_0$，它收敛？利用$r_{n + 1} = r_n^2$，其中$r_n = 1 - a x_n$。
3. 从$x_0 = 0.3$出发，分三步计算$1/3$。
:::

::: exercise exr:nle-stopping {level=1}
设 $f(x) = (x - 1)^{10}$。解释@sec:nle-brackets中每种终止判据的问题：残差判据使用$\tau = 10^{-12}$，牛顿法的步长判据，以及区间判据。
:::

::: exercise exr:nle-falsi-sqrt2 {level=2}
1. 手算用试位法求解$x^2 - 2$，起始区间为$[1, 2]$，并证明前三个点为$4/3$、$7/5$和$24/17$。
2. 证明速率@eq:nle-falsi-rate等于$3 - 2\sqrt{2} \approx 0.1716$，并将其与你的误差商进行比较。
:::

::: exercise exr:nle-aitken-secant {level=2}
1. 证明$\hat{x}_n$为@eq:nle-aitken中$f(x) = g(x) - x$从$x_n$和$x_{n + 1}$出发的割线步，其中$x_{n + 1} = g(x_n)$和$x_{n + 2} = g(x_{n + 1})$。
2. 计算 $\hat{x}_n$ 对于 $x_n = 1/(n + 1)$，并证明 $\hat{x}_n/x_n \to 1/2$。为何 @prop:nle-aitken 不适用？
:::

::: exercise exr:nle-triple {level=2}
1. 牛顿法对$f(x) = (x - 1)^3$求解可精确得到$x_{n + 1} - 1 = \frac{2}{3} (x_n - 1)$，且步长$x - 3 f/f'$能在一步内找到根。
2. 该程序看到商$e_{n + 1}/e_n$趋近于$0.75$。它推测的重数是多少？
:::

::: exercise exr:nle-cos-forms {level=2}
方程$x = \cos x$有三种不动点形式：$g_1(x) = \cos x$、$g_2(x) = \arccos x$和$g_3(x) = (x + \cos x)/2$。分别求出$\lvert g_i'(p) \rvert$。哪些迭代在$p$附近收敛？哪一种最快？
:::

::: exercise exr:nle-system-circle {level=2}
用牛顿法求解$x^2 + y^2 = 2$、$x = y$，从$(2, 0)$出发。进行三步迭代，并验证误差的行为符合@thm:nle-newton-system的预测。
:::

::: exercise exr:nle-cost-digits {level=2}
起步时只有一位正确数字，而我们要 16 位。分别统计当$f'$的计算代价为$\theta = 0.25$和$\theta = 1$倍$f$时，牛顿法与割线法所需的步数和代价。再与@eq:nle-cost比较。
:::

::: exercise exr:nle-secant-full {level=3}
在@thm:nle-secant-order的假设下，且满足$f''(p) \ne 0$和$e_n \ne 0$，证明
$$ \frac{\lvert e_{n + 1} \rvert}{\lvert e_n \rvert^\phi} \to \lvert C \rvert^{1/\phi} , \qquad C = \frac{f''(p)}{2 f'(p)} . $$
:::

::: exercise exr:nle-halley {level=3}
哈雷方法为$x_{n + 1} = x_n - \dfrac{2 f(x_n) f'(x_n)}{2 f'(x_n)^2 - f(x_n) f''(x_n)}$。证明当$f$三次连续可微时，它在单根处具有三阶收敛阶。
:::

::: exercise exr:nle-convex-everywhere {level=3}
设函数$f$在区间$\mathbb{R}$上二阶可导，且满足$f' > 0$、$f'' \ge 0$，存在一个根$p$。证明牛顿法从任意$x_0 \in \mathbb{R}$出发均收敛于$p$。给出一个例子，其中$x_1$距离$p$远于$x_0$。
:::

::: exercise exr:nle-double-condition {level=3}
设 $p(r) = p'(r) = 0 \ne p''(r)$。

1. 证明当$\varepsilon$较小时，$p(x) - \varepsilon$有两个根$r \pm \sqrt{2 \varepsilon / p''(r)} + O(\varepsilon)$，且满足$\varepsilon / p''(r) > 0$。
2. 由此得出：若多项式系数的相对误差大小为$u$，则其重根只能精确到约$\sqrt{u}$，再与@fig:nle-multiple-root作比较。
:::

::: exercise exr:nle-brent-guarantee {level=4 source=brent1973}
证明布伦特方法对每一个在$[a, b]$上变号的连续函数$f$都收敛。再证明它至多需要约$N^2$个$f$的函数值，其中$N$是相同精度下二分法所需的函数值个数。
:::

::: exercise exr:nle-illinois-order {level=4 source=dowell1971}
证明在单根处，伊利诺伊方法具有阶数$3^{1/3} \approx 1.442$，其中$f'' \ne 0$。
:::

::: exercise exr:nle-basins-four {level=2 compute=true}
把@fig:nle-newton-basins中的 Go 程序改为求解$z^4 = 1$。根据收敛到的根为每个起始点着色，并统计在$10^{-8}$内到达该根所需的步数。证明对角线$y = \pm x$上的起始点永不收敛，并解释原因。
:::

## 谈谈它

- 向朋友解释为什么一种快速方法需要一种慢速方法作为后备，以 Brent 方法为例。
- 牛顿法在接近根附近每步可加倍有效数字，但仅在该区域有效。对于新问题，应如何选取一个好的初始值？
- 在残差还是在步长上设置终止条件更好？请结合@sec:nle-brackets和@sec:nle-newton的例子进行讨论。
- 小项目：编写一个 Go 程序，使用牛顿法和降阶法按稳定的顺序求出只有实根的多项式的全部根，并与伴随矩阵的特征值进行比较。
