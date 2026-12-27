---
title: 本质奇点
---

在可去奇点附近，函数保持有界；在极点附近，它趋向于$\infty$。在本性奇点附近，既不发生上述情况，而且更进一步，函数的值会接近每一个复数。

## Casorati–Weierstrass 定理

这些内容的第一个结果是 **蔡萨罗-魏尔斯特拉斯定理**。

::: theorem thm:laur-casorati-weierstrass (Casorati-Weierstrass 定理)
设$f$在$a$处有本质奇点，且$f$在$D'(a, r)$上全纯。则对每个满足$0 < s \le r$的$s$，值集$f(D'(a, s))$在$\mathbb{C}$中是稠密的。
:::

::: proof
假设不成立。那么存在$s$，一个点$w \in \mathbb{C}$和$\varepsilon > 0$，使得对所有$z \in D'(a, s)$都有$|f(z) - w| \ge \varepsilon$。函数$h = 1/(f - w)$在$D'(a, s)$上是全纯的，且$|h| \le 1/\varepsilon$。由@thm:laur-riemann-removable可知，$a$是$h$的可去奇点。函数$h$在$D'(a, s)$上没有零点，因此它不是恒为$0$的。

如果扩展有$h(a) \ne 0$，则$f = w + 1/h$在$a$附近是全纯的，且$a$对$f$是可去奇点。如果$h(a) = 0$，则$h$在$a$处有有限阶零点$m$。由@prop:laur-reciprocal知，$f - w = 1/h$在$a$处有一个阶为$m$的极点，$f$也有同样的极点，因为$f$与$f - w$具有相同的主部。在两种情况下，$a$都不是本质奇点，这与假设矛盾。
:::

::: lean thm:laur-casorati-weierstrass
:::

与@thm:laur-riemann-removable和@thm:laur-pole-order一起，该定理根据$|f|$在$a$附近的性质对奇点进行分类。当$f$在$a$附近有界时，点$a$是可去奇点；当$|f(z)| \to \infty$时，为极点；当$f(z)$在$\mathbb{C} \cup \{\infty\}$中当$z \to a$趋于时没有极限时，为本性奇点。

## 函数 $e^{1/z}$

对$e^{1/z}$来说，所能得到的远多于稠密性。在$0$的任意去心圆盘内，每个非零值都会被取到，而且会被取到无穷多次。

::: example ex:laur-exp-values ($e^{1/z}$在$0$附近的取值)
设 $w \ne 0$。当 $1/z = \operatorname{Log} w + 2\pi i k$ 为整数 $k$（@def:cps-principal-log）时，方程 $e^{1/z} = w$ 成立。因此解为
$$ z_k = \frac{1}{\operatorname{Log} w + 2\pi i k} , \qquad |z_k| \le \frac{1}{2\pi |k| - \pi} \quad (k \ne 0) , $$
因为$|\operatorname{Im} \operatorname{Log} w| \le \pi$。它们趋向于$0$，所以每个去心邻域$D'(0, s)$都包含无穷多个这样的点。值$0$永不取到，因为$e^{1/z} \ne 0$。
:::

@fig:laur-essential展示了为何$|e^{1/z}|$在$0$附近取每一个正数值。由$z = x + iy$可知$|e^{1/z}| = e^{\operatorname{Re}(1/z)}$和$\operatorname{Re}(1/z) = x/(x^2 + y^2)$。对于$t \ne 0$，水平集$\operatorname{Re}(1/z) = t$是去掉点$0$的圆$|z - \frac{1}{2t}| = \frac{1}{2|t|}$。这些圆均经过$0$。在虚轴上$|e^{1/z}| = 1$。

::: figure fig:laur-essential {fig=n5-laur-essential width=0.5}
满足$|e^{1/z}| = e^t$且$t = \pm 1, \pm 2, \pm 4$的曲线，以及虚轴上满足$t = 0$的点。它们是经过$0$且与虚轴相切的圆，圆心为$\frac{1}{2t}$，半径为$\frac{1}{2|t|}$。满足$t > 0$的圆位于右侧。每个以$0$为中心的去心圆盘都与这些圆相交。
:::

@fig:laur-casorati 表示 $e^{1/z}$ 取两个给定值的点。取值为 $2i$ 的点位于 @fig:laur-essential 的圆 $\operatorname{Re}(1/z) = \ln 2$ 上，而取值为 $-1$ 的点位于虚轴上。

::: figure fig:laur-casorati {fig=n5-laur-casorati width=0.5}
点 $z_k$ 与点 $e^{1/z_k} = 2i$（实心点）以及点 $e^{1/z_k} = -1$（空心点），还有点 $1 \le |k| \le 8$，加上圆 $|z| = 0.1$ 和圆 $|z| = 0.05$ 以及圆 $\operatorname{Re}(1/z) = \ln 2$ 的一段弧。点 $e^{1/z} = -1$ 位于虚轴上的点 $1/((2k + 1)\pi i)$。每个以 $0$ 为中心的邻域都包含除有限多个点以外的所有点。
:::

## 皮卡定理

1879年和1880年，埃米尔·皮卡证明了例子$e^{1/z}$展示了这种一般情形。我们不加证明地陈述他的定理。这些证明需要的工具本书并未建立，例如模函数或布洛赫和蒙泰尔的定理。

::: theorem thm:laur-picard (皮卡大定理) {lean="none: the great theorem of Picard is not in Mathlib"}
若 $f$ 在 $a$ 处有本质奇点，则在关于 $a$ 的每个去心圆盘内，其中 $f$ 全纯，$f$ 会取每一个复数值无限多次，最多有一个例外。
:::

函数$e^{1/z}$遗漏了值$0$，因此可能发生一个例外。一个相关的命题是皮卡小定理：非常数的整函数取每一个复数值，至多有一个例外。函数$e^z$遗漏了$0$。@exr:laur-little-picard证明了有限阶整函数的皮卡小定理，并引用了第11章的分解定理。

::: check chk:laur-essential
1. 找出所有满足$e^{1/z} = 1$的点$z$，以及满足$|z| < 0.01$的那些点。
2. 设$f$在$a$处有本质奇点。证明存在点$z_n \to a$，使得$f(z_n) \to 0$。
3. 证明$\sin(1/z)$在$0$处有本性奇点，并找出满足$\sin(1/z_n) = 2$的点$z_n \to 0$。
:::
