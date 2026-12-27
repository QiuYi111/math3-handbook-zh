---
title: 补子空间
---

第一章表明，有界投影的值域是一个补子空间（@def:bsp-complemented），并承诺其逆命题成立。闭图像定理证明了这一点。

::: theorem thm:omap-complemented (补子空间与投影)
设$X$是巴拿赫空间。

1. 设$P \colon X \to X$为满足$P^2 = P$的线性算子。若$P$的值域和核都是闭集，则$P$有界。
2. 一个闭子空间$M$是$X$的补子空间，当且仅当它是某个有界投影的像。
:::

::: proof
1. 设$M$为范围，$N$为$P$的核。每一个$x$都与$P x + (x - P x)$及$P x \in M$相关，并且与$x - P x \in N$相关。设$x_k \to x$和$P x_k \to y$。则$y \in M$，因为$M$是闭集，且$x_k - P x_k \to x - y$位于$N$中，因为$N$是闭集。所以$P x = P y + P(x - y) = y$。函数$P$的图像是闭集，且@thm:omap-closed-graph表明$P$是有界的。
2. 第一章证明了有界投影的值域是补子空间。反过来，设$X = M + N$，其中$N$闭且$M \cap N = \{0\}$。每个$x$都可以唯一地写成$m + n$，而$P(m + n) = m$是一个线性投影，值域为$M$，核为$N$。由第1部分可知它有界。
:::

::: lean thm:omap-complemented
:::

第一部分需要闭核。设$X$为无限维的巴拿赫空间，设$\varphi$是定义在$X$上的无界线性泛函，如@exr:bop-unbounded-functional所述，选取$x_0$满足$\varphi(x_0) = 1$。则$P x = \varphi(x) x_0$具有$P^2 x = \varphi(x) \varphi(x_0) x_0 = P x$，其像为过$x_0$的闭直线。它的核是$\varphi$的核，不闭。且$P$无界，因为$\lVert P x \rVert = |\varphi(x)| \, \lVert x_0 \rVert$。

投影的范数取决于$M$与$N$之间的夹角。设$M$为$\mathbb{R}^2$的第一坐标轴，采用欧几里得范数；$N$是与它成$30^\circ$角的直线。沿$N$到$M$上的投影为$P(x, y) = (x - \sqrt{3} \, y, 0)$。由柯西-施瓦茨不等式，有$|x - \sqrt3 \, y| \le 2 \lVert (x, y) \rVert$，等号在$v = (\frac12, -\frac{\sqrt3}{2})$时成立。因此$\lVert P \rVert = 2$，如@fig:omap-projection所示。夹角越小，范数越大；当夹角趋于$0$时，范数无界增长。

::: figure fig:omap-projection {fig=n7-omap-projection width=0.55}
$P$的投影为$\mathbb{R}^2$在直线$M$上，沿方向$N$，夹角为$30^\circ$。单位向量$v$指向$P v = (2, 0)$，因此$\lVert P \rVert = 2$。
:::

以巴拿赫空间中的一个例子说明：设$M$和$N$分别为$C[-1, 1]$中的偶函数和奇函数。两者都是闭集，$M \cap N = \{0\}$，且$f(x) = \frac12 \big( f(x) + f(-x) \big) + \frac12 \big( f(x) - f(-x) \big)$。沿$N$到$M$上的投影的范数为$1$，因为$\frac12 |f(x) + f(-x)| \le \lVert f \rVert_\infty$，等号在$f = 1$时成立。

在希尔伯特空间中，每一个闭子空间$M$都可由正交投影$P_M$补全，其补空间为@prop:hilb-projection-operator和$M^\perp$与$\lVert P_M \rVert = 1$。反之，希尔伯特空间中的一个投影$P$若满足$\lVert P \rVert \le 1$，则它是正交投影。设$m$在其像空间中，$n$在其核空间中。对每个实数$t$，有$P(m + t n) = m$，所以
$$ \lVert m \rVert^2 \le \lVert m + t n \rVert^2 = \lVert m \rVert^2 + 2 t \langle m, n \rangle + t^2 \lVert n \rVert^2 . $$
这个关于$t$的二次函数在$t = 0$处取得最小值，因此其在$0$处的导数$2 \langle m, n \rangle$为$0$。

在巴拿赫空间中，每一个有限维子空间都是补空间（@prop:hahn-finite-complemented），每一个闭合的有限余维子空间也是补空间（@prop:bsp-finite-codim）。第一章将$c$投影到$c_0$上。在更大的空间$\ell^\infty$中，不存在到$c_0$上的有界投影。菲利普斯于1940年证明了这一点：$c_0$不是$\ell^\infty$中的补子空间[@phillips1940]。我们省略证明，该证明见[@albiackalton2016]第2章。

## 所有补空间都同构

一个闭子空间可以有多个闭补空间，但有界逆定理表明它们都同构。设$X = M + N$，其中$M$和$N$闭，且$M \cap N = \{0\}$。从$N$到商空间$X / M$的映射$J n = [n]$线性且有界，且$\lVert [n] \rVert \le \lVert n \rVert$。它是一一的，因为$[n] = 0$意味着$n \in M \cap N$。它是满射，因为$[m + n] = [n]$。$N$和$X / M$都是巴拿赫空间（@thm:bsp-quotient-banach），所以由@thm:omap-bounded-inverse可知，$J$是同构。因此，$M$的每个闭补空间都同构于$X / M$。在@fig:omap-projection的例子中，$[n]$的范数是$n$到$M$的距离，且$\lVert J^{-1} \rVert = 2$是$P$的范数。

::: check chk:omap-complemented
1. 在$\mathbb{R}^2$中以$\lVert \cdot \rVert_\infty$为范数，求沿直线$y = 2 x$向第一坐标轴的投影的范数。
2. 设$P$是一个有界投影。证明$I - P$是一个有界投影，其像空间是$P$的核。
3. 兰兰在证明@thm:omap-complemented的第1部分时，哪里用到了$X$的完备性？
:::
