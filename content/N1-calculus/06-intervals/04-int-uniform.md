---
title: 一致连续
---

在@ex:cont-sqrt中，使$\sqrt x$在$a$处连续的$\delta$是$\varepsilon \sqrt a$，它在接近0时变小。对于$[0, 1]$上的$x^2$，不存在这样的衰减。对于$x, a \in [0, 1]$，
$$ |x^2 - a^2| = |x + a|\,|x - a| \le 2|x - a| , $$
因此$\delta = \varepsilon/2$一下子在$[0, 1]$的每一个点$a$处都适用。对于$(0, 1]$上的$1/x$，情况就不同了。取$\varepsilon = 0.5$时，在$a$处适用的最大$\delta$是$\varepsilon a^2/(1 + \varepsilon a)$：它在$a = 0.5$处为$0.1$，在$a = 0.3$处为$0.039$，并且当$a \to 0$时它趋于0。@fig:int-uniform把这两种情况都画成了连续的（ε，δ）方框，放在图像上若干点处。

::: figure fig:int-uniform {fig=n1-uniform-continuity width=1}
以图像上各点为中心、高为$2\varepsilon$、宽为$2\delta$的方框。（a）$x^2$在$[0, 1]$上，取$\varepsilon = 0.25$：同一个$\delta = 0.125$在$a = 0.2$、$0.55$和$0.9$处都适用，图像从每个方框的侧边穿出。（b）$1/x$在$(0, 1]$上，取$\varepsilon = 0.5$：适用的最大$\delta$在$a = 0.85$处是$0.254$，在$a = 0.5$处是$0.1$，在$a = 0.3$处是$0.039$，没有单一的$\delta$在所有点处都适用。
:::

差别在于量词的顺序。$D$上的连续性是：对每一个$a \in D$和每一个$\varepsilon > 0$，都存在一个$\delta > 0$，因此$\delta$可以依赖于$a$。下一个定义要求一个先于点选定的$\delta$。

::: definition def:uniformly-continuous (一致连续)
当对每一个$\varepsilon > 0$，都存在一个$\delta > 0$，使得下式成立时，函数$f : D \to \mathbb{R}$在$D$上是**一致连续**的
$$ |f(x) - f(y)| < \varepsilon \quad\text{for all } x, y \in D \text{ with } |x - y| < \delta . $$
:::

一致连续的函数在每一点处都连续：取$y = a$。最初的例子来自形式为$|f(x) - f(y)| \le K|x - y|$的界，如@exr:cont-lipschitz；这时$\delta = \varepsilon/K$适用。

::: example ex:int-uniform (一致连续的函数)
1. 如上面那样，$x^2$在$[0, 1]$上，取$\delta = \varepsilon/2$。在$[-R, R]$上，同样的论证给出$|x^2 - y^2| \le 2R|x - y|$和$\delta = \varepsilon/(2R)$。
2. $|x|$在$\mathbb{R}$上，取$\delta = \varepsilon$，因为$\big||x| - |y|\big| \le |x - y|$。
3. $1/x$在$[1, \infty)$上。当$x, y \ge 1$时，$\left|\dfrac1x - \dfrac1y\right| = \dfrac{|x - y|}{xy} \le |x - y|$，所以$\delta = \varepsilon$适用。
:::

要说明一个函数不是一致连续的，需否定其定义。存在一个$\varepsilon > 0$，使得每个$\delta > 0$都不适用：存在$x, y \in D$满足$|x - y| < \delta$和$|f(x) - f(y)| \ge \varepsilon$。取$\delta = 1/n$时，这便成为一个关于两个数列的检验。

::: proposition prop:int-not-uniform (显示不成立的数列对)
一个函数$f : D \to \mathbb{R}$在$D$上不是一致连续的，当且仅当存在一个$\varepsilon > 0$，以及$D$中的两个数列$(x_n)$和$(y_n)$，使得对所有$n$都有$x_n - y_n \to 0$和$|f(x_n) - f(y_n)| \ge \varepsilon$。
:::

::: proof
如果$f$不是一致连续的，取否定中出现的$\varepsilon$，并对$\delta = 1/n$取$x_n, y_n$，其中满足$|x_n - y_n| < 1/n$和$|f(x_n) - f(y_n)| \ge \varepsilon$。反之，给定这样的数列和任意$\delta > 0$，存在某个$n$满足$|x_n - y_n| < \delta$和$|f(x_n) - f(y_n)| \ge \varepsilon$，因此这个$\delta$不适用。
:::

::: lean prop:int-not-uniform
:::

::: example ex:int-not-uniform (不是一致连续的函数)
1. $1/x$在$(0, 1]$上。取$x_n = 1/n$和$y_n = 1/(n + 1)$，则$x_n - y_n \to 0$，且对所有$n$都有$|f(x_n) - f(y_n)| = 1$。
2. $x^2$在$\mathbb{R}$上。取$x_n = n + 1/n$和$y_n = n$，则$x_n - y_n = 1/n \to 0$，且$x_n^2 - y_n^2 = 2 + 1/n^2 \ge 2$。图像越来越陡，因此在远处一个固定的$\delta$不适用。
:::

两种失败都源于定义域：第一个定义域不闭，第二个定义域无界。在闭的有界区间上，连续性就足够了。

::: theorem thm:heine-cantor (Heine-Cantor 定理)
设$f$在$[a, b]$上连续。则$f$在$[a, b]$上一致连续。
:::

::: proof
假设不成立。由@prop:int-not-uniform可知，存在一个$\varepsilon > 0$，以及$[a, b]$中的数列$(x_n)$、$(y_n)$，使得$x_n - y_n \to 0$和$|f(x_n) - f(y_n)| \ge \varepsilon$成立。由@thm:bolzano-weierstrass可知，存在子列$(x_{n_k})$有极限$c$，由@prop:limit-preserves-le可知$c \in [a, b]$。于是$y_{n_k} = x_{n_k} - (x_{n_k} - y_{n_k}) \to c - 0 = c$。由@cor:cont-sequential可知，$f(x_{n_k})$和$f(y_{n_k})$都趋于$f(c)$，所以它们的差趋于0。这与$|f(x_{n_k}) - f(y_{n_k})| \ge \varepsilon$矛盾。
:::

例如，$\sqrt x$在$[0, 1]$上一致连续，尽管@ex:cont-sqrt的$\delta = \varepsilon\sqrt a$似乎表明情况相反。这个$\delta$只是一种选择，并不是最大的；在接近0时，取$\delta = \varepsilon^2$对所有点都适用（@exr:int-sqrt-uniform）。该定理不给出$\delta$的公式，但提供了保证。如果$f$在$[a, b]$上连续，并且给出了步长为$\delta$的网格上的数值表，那么每个值$f$与最近网格点处的值相差不到$\varepsilon$。第10章利用这一保证来证明连续函数有积分。

::: pitfall pit:int-uniform-pieces
函数在定义域的每一段上一致连续，并不能保证它在无穷多段并起来的一致连续性。函数$x^2$在每个$[-R, R]$上一致连续，但在$\mathbb{R}$（这些区间的并）上不一致连续：随着$R$增大，$\delta = \varepsilon/(2R)$会缩小。对于两段，当两段是共享端点的闭区间时，结论成立（@exr:int-uniform-pieces）。
:::

::: check chk:int-uniform
1. 给出一个对$x^3$在$[-1, 1]$上满足$\varepsilon = 0.03$的$\delta$。
2. 用两个数列说明$x^3$在$\mathbb{R}$上不一致连续。
3. $1/x$在$[0.01, 1]$上一致连续吗？给出理由，并给出$\varepsilon = 1$时的一个$\delta$。
:::
