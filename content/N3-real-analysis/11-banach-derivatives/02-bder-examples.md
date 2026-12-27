---
title: 积分和叠加的导数
---

分析中的映射常常把函数映成数或映成函数。本节对连续函数空间上的三个这样的映射求导：一个平方的积分、映射$f \mapsto g \circ f$，以及曲线的能量。每种情形下，我们先从形式展开猜出导数，再对余项进行估计。

## 平方的积分

::: example ex:bder-square-integral (平方的积分)
设$F(f) = \int_0^1 f(x)^2 \, dx$，定义在$C[0, 1]$上，并采用 max 范数。展开平方：
$$ F(f + h) - F(f) = 2 \int_0^1 f h \, dx + \int_0^1 h^2 \, dx . $$
映射$A h = 2 \int_0^1 f h$是线性的，且$|A h| \le 2 \lVert f \rVert_\infty \lVert h \rVert_\infty$。余项是$\int_0^1 h^2 \le \lVert h \rVert_\infty^2$，即$o(\lVert h \rVert_\infty)$。所以$DF(f) h = 2 \int_0^1 f h$。
:::

同样的计算对$C[0, 1]$上的$L^2$范数$\lVert h \rVert_2 = (\int_0^1 h^2)^{1/2}$也适用。此时由柯西-施瓦茨不等式得$|A h| \le 2 \lVert f \rVert_2 \lVert h \rVert_2$，而余项为$\lVert h \rVert_2^2$。

## 叠加算子

设$g \colon \mathbb{R} \to \mathbb{R}$为一个函数。函数$g$的[叠加算子]{.idx}$N$把函数$f$映为$N(f) = g \circ f$。当$g(t) = t^2$时，它就是@ex:bder-linear-bilinear的平方$f \mapsto f^2$；当$g = \sin$时，它是$f \mapsto \sin \circ f$。导数形式上的猜测是乘以$g' \circ f$。

::: proposition prop:bder-superposition (连续函数上的叠加)
设$g \colon \mathbb{R} \to \mathbb{R}$具有一阶连续导数。则$N(f) = g \circ f$在$C[a, b]$上关于最大范数可微，且
$$ DN(f) h = (g' \circ f) \, h . $$ {#eq:bder-superposition}
:::

::: proof
固定$f$，并令$R = \lVert f \rVert_\infty + 1$。由@thm:mcont-heine-cantor，函数$g'$在$[-R, R]$上一致连续。因此对$\varepsilon > 0$，存在$\delta \in (0, 1)$，使得当$|g'(s) - g'(t)| \le \varepsilon$时，对所有$s, t \in [-R, R]$和$|s - t| \le \delta$都成立。令$\lVert h \rVert_\infty \le \delta$，并固定$x \in [a, b]$。由@thm:mean-value，在$f(x)$与$f(x) + h(x)$之间存在$\xi$，使得
$$ g(f(x) + h(x)) - g(f(x)) - g'(f(x)) h(x) = \big( g'(\xi) - g'(f(x)) \big) h(x) . $$
$\xi$和$f(x)$都位于$[-R, R]$中，且$|\xi - f(x)| \le \delta$。因此左边绝对值的上界为$\varepsilon \lVert h \rVert_\infty$。此界对所有$x$成立，所以余项的最大范数上界为$\varepsilon \lVert h \rVert_\infty$。映射$h \mapsto (g' \circ f) h$是线性的，其范数上界为$\lVert g' \circ f \rVert_\infty$。
:::

这个证明需要最大范数。只有当每个点都满足$\lvert h(x) \rvert \le \delta$时，才能把每点的余项控制在$\varepsilon \lvert h(x) \rvert$以内，而$L^1$范数很小并不能保证这一点。

::: pitfall
在$C[0, 1]$上采用$L^1$范数$\lVert h \rVert_1 = \int_0^1 |h|$时，映射$f \mapsto \sin \circ f$在$f = 0$处不可微。一个高而窄的帐篷函数$h$，高度为$\pi$，其$L^1$范数很小，但$\sin \circ h - h$相对于$h$并不小。细节见@exr:bder-superposition-l1。在$L^1$上，叠加算子仅当$g$为仿射时才可微。
:::

## 曲线的能量

设$C^1([0, 1], \mathbb{R}^n)$为具有连续导数的曲线$\gamma$构成的空间，范数为$\lVert \gamma \rVert_{C^1} = \lVert \gamma \rVert_\infty + \lVert \gamma' \rVert_\infty$。这里$\lVert \gamma \rVert_\infty = \max_t |\gamma(t)|$，$\mathbb{R}^n$上取欧几里得范数。由@prop:nsp-derivative-limit逐坐标应用可知该空间完备。

::: example ex:bder-energy (曲线的能量)
曲线的能量是 $E(\gamma) = \frac12 \int_0^1 |\gamma'(t)|^2 \, dt$。展开平方：
$$ E(\gamma + h) - E(\gamma) = \int_0^1 \gamma' \cdot h' \, dt + \frac12 \int_0^1 |h'|^2 \, dt . $$
第一项对$h$是线性的，其绝对值的上界为$\lVert \gamma' \rVert_\infty \lVert h \rVert_{C^1}$。第二项上界为$\frac12 \lVert h \rVert_{C^1}^2$。所以$DE(\gamma) h = \int_0^1 \gamma' \cdot h' \, dt$。
:::

能量在$C([0, 1], \mathbb{R}^n)$上关于最大范数不可微，因为它在该空间上没有定义。空间的选择本身就是问题的一部分。导数为零的点称为[临界点]{.idx}。对端点固定的曲线，导数作用于满足$h(0) = h(1) = 0$的方向$h$，因为$\gamma + h$必须具有相同的端点。

::: proposition prop:bder-energy-critical (临界曲线是线段)
设$\gamma \in C^1([0, 1], \mathbb{R}^n)$对每个满足$h(0) = h(1) = 0$的$h \in C^1([0, 1], \mathbb{R}^n)$都满足$\int_0^1 \gamma' \cdot h' \, dt = 0$。那么$\gamma'$为常数，且$\gamma$是线段$\gamma(t) = \gamma(0) + t (\gamma(1) - \gamma(0))$。
:::

::: proof
设$c = \int_0^1 \gamma' \, dt = \gamma(1) - \gamma(0)$，并令$h(t) = \int_0^t (\gamma'(s) - c) \, ds$。那么$h$属于$C^1$，且$h(0) = 0$与$h(1) = c - c = 0$。由假设，
$$ 0 = \int_0^1 \gamma' \cdot (\gamma' - c) \, dt = \int_0^1 |\gamma' - c|^2 \, dt + c \cdot \int_0^1 (\gamma' - c) \, dt = \int_0^1 |\gamma' - c|^2 \, dt . $$
被积函数连续且非负，因此积分为零，且$\gamma' = c$在$[0, 1]$上成立。
:::

这是变分法的第一个例子。线段在具有相同端点的曲线中能量也最小：柯西-施瓦茨不等式给出$|\gamma(1) - \gamma(0)|^2 \le \int_0^1 |\gamma'|^2$，等号在且仅在为线段时成立。

::: check chk:bder-examples
1. 求$F(f) = \int_0^1 f(x)^3 \, dx$在$C[0, 1]$上的导数。
2. 设$N(f) = e^f$在$C[0, 1]$上。写出$DN(0)$。
3. 证明能量$E$是一个二次映射：$E(\gamma) = q(\gamma, \gamma)$对于一个有界的双线性映射$q$。使用@eq:bder-bilinear再次求得$DE$。
:::
