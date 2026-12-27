---
title: 同胚
---

等距映射保持所有距离，因此也保持度量所定义的一切。一种较弱的“相同”只保持开集。这时两个空间有相同的收敛序列和相同的连续映射，但距离可能改变。

::: definition def:mcont-homeomorphism (同胚)
从 $X$ 到 $Y$ 的**同胚**是一个双射 $f \colon X \to Y$，使得 $f$ 及其逆映射 $f^{-1} \colon Y \to X$ 都连续。如果两个度量空间之间存在一个同胚，就称这两个度量空间同胚。
:::

::: lean def:mcont-homeomorphism
:::

由@thm:mcont-open-preimage可知，双射 $f$ 是同胚，当且仅当对每个 $U \subseteq X$，集合 $U$ 在 $X$ 中是开集当且仅当 $f(U)$ 在 $Y$ 中是开集。确实，$f(U)$ 是 $U$ 在 $f^{-1}$ 下的原像。所以同胚把 $X$ 的开集与 $Y$ 的开集一一对应。由@prop:mcont-composition可知，同胚的逆映射和两个同胚的复合都是同胚。

从 $X$ 到 $Y$ 的每个等距映射都是同胚。由@cor:mcont-equivalent-metrics可知，同一集合上的两个度量 $d$ 和 $d'$ 等价，当且仅当从 $(X, d)$ 到 $(X, d')$ 的恒等映射是同胚。

::: example ex:mcont-line-homeomorphism (一个区间与一条直线)
任意两个开区间 $(a, b)$ 和 $(c, d)$ 是同胚的，由仿射映射 $x \mapsto c + (d - c)(x - a)/(b - a)$ 给出。有界区间 $(-1, 1)$ 与直线 $\mathbb{R}$ 也是同胚的。映射
$$ h(x) = \frac{x}{1 - |x|} , \qquad x \in (-1, 1) , $$
是连续且递增的。它在 $1$ 处趋于 $+\infty$，在 $-1$ 处趋于 $-\infty$，所以由@fig:mcont-line-homeomorphism可知，它把 $(-1, 1)$ 映到 $\mathbb{R}$ 上。它的反函数是 $y \mapsto y/(1 + |y|)$，也是连续的。所以 $h$ 是一个同胚。
:::

::: figure fig:mcont-line-homeomorphism {fig=n3-mcont-line-homeomorphism width=0.55}
$h(x) = x/(1 - |x|)$ 在 $(-1, 1)$ 上的图像。这个函数连续且递增，每个实数恰好被取到一次。它的反函数 $y \mapsto y/(1 + |y|)$ 是连续的，所以 $h$ 是从 $(-1, 1)$ 到 $\mathbb{R}$ 的同胚。
:::

这个例子表明，同胚可以改变很多性质。区间$(-1, 1)$是有界的，而$\mathbb{R}$没有界。直线$\mathbb{R}$是完备的，而$(-1, 1)$不具完备性：数列$1 - 1/n$是$(-1, 1)$中的一个柯西列，却没有极限，其在$h$下的像为$n - 1$，这不是一个柯西列。

对于区间上的实值函数，N1 证明了：连续双射到区间上时，逆函数也连续（@thm:continuous-inverse）。在度量空间中，这未必成立。

::: example ex:mcont-circle-bijection (连续但不是同胚的双射)
设 $S$ 是 $\mathbb{R}^2$ 中的单位圆，并设 $f(t) = (\cos t, \sin t)$（其中 $t \in [0, 2\pi)$）。映射 $f$ 是连续的，并且是从 $[0, 2\pi)$ 到 $S$ 的双射。它的逆映射在点 $(1, 0) = f(0)$ 处不连续。如@fig:mcont-circle-bijection所示，点 $t_n = 2\pi - 1/n$ 满足 $f(t_n) \to f(0)$，而 $t_n \to 2\pi$ 不趋于 $0$。
:::

::: figure fig:mcont-circle-bijection {fig=n3-mcont-circle-bijection width=0.95}
映射 $f(t) = (\cos t, \sin t)$ 把区间 $[0, 2\pi)$ 绕圆周 $S$ 一圈。靠近 $2\pi$ 的点 $t_n$ 的像接近 $f(0)$，而这些点离 $0$ 很远。所以从 $S$ 到 $[0, 2\pi)$ 的逆映射在 $f(0)$ 处不连续。
:::

## 拓扑性质

一个由开集决定的性质，会从一个空间传递到与之同胚的每一个空间。这类性质有一个名称。

::: definition def:mcont-topological-property (拓扑性质)
度量空间的一个性质叫做**拓扑性质**，如果每个与具有该性质的空间同胚的度量空间也具有该性质。
:::

::: lean def:mcont-topological-property
:::

有界性和完备性不是拓扑性质，由@ex:mcont-line-homeomorphism可知。完全有界性也不是，因为$(-1, 1)$是完全有界的，而$\mathbb{R}$不是。下一个命题列出了一些拓扑性质。

::: proposition prop:mcont-topological (同胚保持的性质)
设$f \colon X \to Y$是一个同胚。则：

1. 一个序列$x_n$在$X$中收敛于$x$，当且仅当$f(x_n)$在$Y$中收敛于$f(x)$；
2. 集合 $A$ 在 $X$ 中是开集、闭集或稠密集中的哪一种，当且仅当 $f(A)$ 在 $Y$ 中是相应的那一种，并且 $f$ 把 $A$ 的闭包映到 $f(A)$ 的闭包上；
3. 一个点$x$在$X$中是孤立的，当且仅当$f(x)$在$Y$中是孤立的；
4. $X$ 可分当且仅当 $Y$ 可分；
5. $X$ 紧当且仅当 $Y$ 紧。
:::

::: proof
1. 一个方向由 $f$ 的 @prop:mcont-sequential 给出，另一个方向由 $f^{-1}$ 的 @prop:mcont-sequential 给出。
2. 对于开集，这是@def:mcont-homeomorphism后面的注记，闭集是开集的补集。$A$的闭包是$A$（@thm:mtop-closure-limits）序列的极限构成的集合，因此第1部分得到$f(\overline{A}) = \overline{f(A)}$。一个集合若是其闭包等于整个空间，则称该集合是稠密的，且$f$是满射。
3. 点$x$是孤立点，当$\{ x \}$是开集时。
4. 由第2部分可知，一个可数稠密集$X$会映成一个可数稠密集$Y$，而$f^{-1}$在相反方向起到同样的作用。
5. 一个空间是紧致的，当且仅当它是序列紧致的（@thm:cpt-sequential-equivalence）。设$X$是序列紧致的，$(y_n)$是$Y$中的一个序列。$(f^{-1}(y_n))$的一个子列收敛，由第1部分可知，$(y_n)$的同一子列也收敛。另一个方向用同样的方法，把$f^{-1}$作为反函数即可。
:::

::: lean prop:mcont-topological
:::

所以$[0, 1]$和$(0, 1)$不同胚，因为一个是紧致的，另一个不是。圆周$S$和$[0, 2\pi)$也不同胚，原因相同，所以任何映射都无法修复@ex:mcont-circle-bijection。其他配对需要其他性质。区间$[0, 1)$和$(0, 1)$都是可分的、非紧致的，且没有孤立点。它们不同胚：从$[0, 1)$中去掉点$0$，剩下的仍是一个区间；而从$(0, 1)$中去掉任意一点，都会剩下两部分。第六章会精确说明“部分”是什么意思，而@exr:mcont-circle-interval借助介值定理运用了这一想法。

::: check chk:mcont-homeomorphisms
1. 找出从$(0, 1)$到$(1, \infty)$的同胚，并找出从$\mathbb{R}$到$(0, \infty)$的同胚。
2. 证明映射$x \mapsto x^3$是$\mathbb{R}$上的同胚。推得$d(x, y) = |x^3 - y^3|$是$\mathbb{R}$上的度量，且与$|x - y|$等价。
3. 证明“有限性”和“可数性”都是拓扑性质。每个球都是有限集这一性质是拓扑性质吗？
:::
