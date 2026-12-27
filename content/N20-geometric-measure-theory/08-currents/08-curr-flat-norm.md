---
title: 平坦范数与余维 1
---

两张相距很近的平行薄片对每个微分形式都几乎相等，但它们之差的质量是两块面积之和。我们需要另一种距离。本节中所有流都在$\mathbb{R}^n$上，且具有紧支集。

## 平坦范数

::: definition def:curr-flat-norm (平坦范数)
设$T \in \mathcal{D}_m(\mathbb{R}^n)$具有紧支集且有限质量。$T$的**平坦范数**是
$$ \mathbf{F}(T) = \inf \big\{ \mathbf{M}(A) + \mathbf{M}(B) : T = A + \partial B \big\} , $$ {#eq:curr-flat-norm}
对所有维数为$m$的$A$和维数为$m + 1$的$B$，它们都具有有限质量且紧支集。对于整数流$T$，数$\mathbf{F}_{\mathbb{Z}}(T)$是对所有满足$T = A + \partial B$的整数流$A$和$B$取的下确界。
:::

我们可以用$B$填满$T$并为之付出体积，或者留下部分$A$并为之付出面积。选择$B = 0$得到$\mathbf{F}(T) \le \mathbf{M}(T)$。对于整数流$T$，有$\mathbf{F}(T) \le \mathbf{F}_{\mathbb{Z}}(T) \le \mathbf{M}(T)$。这两个数都满足三角不等式。若$T$是正常流，则$\partial B = T - A$和$\partial A = \partial T$质量有限，所以$A$和$B$也是正常流。

对于$T = A + \partial B$和$\omega \in \mathcal{D}^m(\mathbb{R}^n)$我们有$T(\omega) = A(\omega) + B(d\omega)$。所以
$$ |T(\omega)| \le \mathbf{F}(T) \, \max \big( \sup \lVert \omega \rVert, \ \sup \lVert d\omega \rVert \big) . $$ {#eq:curr-flat-bound}
由此得到两个事实。若$\mathbf{F}(T) = 0$，则$T = 0$，所以$\mathbf{F}$是有限质量紧支集流上的范数。若$\mathbf{F}(T_j - T) \to 0$，则$T_j \to T$弱收敛。满足$\sup \lVert \omega \rVert \le 1$和$\sup \lVert d\omega \rVert \le 1$的形式也给出$\mathbf{F}(T)$的一个下界，而@exr:curr-flat-duality说明这些下界是精确的。第九章证明了在固定球内、$\mathbf{M}(T_j) + \mathbf{M}(\partial T_j)$有界的整数流情形的逆命题：弱收敛则推出$\mathbf{F}_{\mathbb{Z}}(T_j - T) \to 0$。边界是连续的，因为对$T = A + \partial B$有$\partial T = \partial A$就推出对正常流$T$有$\mathbf{F}(\partial T) \le \mathbf{M}(A)$，所以$\mathbf{F}(\partial T) \le \mathbf{F}(T)$。

对于@fig:curr-opening中的$k$个圆，圆盘是填充，所以它们之和的平坦范数至多为$\frac{\pi}{k}$。对于触须，填充的体积为$\frac{\pi}{k^3}$。

::: example ex:curr-parallel (两条平行线段)
设 $T = [\![(0, 0), (1, 0)]\!] - [\![(0, h), (1, h)]\!]$与$h > 0$。保持一切：价格是$2$。或者设$B$为两线段之间的矩形。则$A$由两条短边（@fig:curr-flat）组成，价格是$h + 2h$。所以$\mathbf{F}_{\mathbb{Z}}(T) \le \min(2, 3h)$，而对每个$h$有$\mathbf{M}(T) = 2$。

$3h$不是精确值。将每条短边替换为一个半径为$1$的圆弧，该圆弧弯入矩形内部，适用于$h < 1$。圆弧的圆心角为$\varphi = 2 \arcsin \frac h2$。两个圆弧的长度均为$2\varphi$，$B$的面积减少$\varphi - \sin \varphi$。价格为$h + \varphi + \sin \varphi$。对于$h = \frac12$，其值为$1.489$，小于$3h = 1.5$。
:::

::: figure fig:curr-flat {fig=n20-curr-flat width=0.95}
(a) 两条方向相反的平行线段。$B$ 是矩形，$A$ 是一对短边。 (b) 用半径为 $1$ 的弧表示，其余相同。
:::

## 一维余维

::: theorem thm:curr-codim-one (码维为1的积分流形) {lean="none: Mathlib has no currents and no sets of finite perimeter"}
设$n \ge 2$，设$T \in \mathcal{D}_{n-1}(\mathbb{R}^n)$关于$\partial T = 0$为整数。则存在唯一一个具有紧支撑且值在$\mathbb{Z}$中的$u \in BV(\mathbb{R}^n)$，使得$T = \partial \big( [\![\mathbb{R}^n]\!] \llcorner u \big)$。令$E_j = \{u \ge j\}$对$j \in \mathbb{Z}$成立。这些集合是嵌套的，且具有局部有限周长，且
$$ T = \sum_{j \in \mathbb{Z}} \partial [\![E_j]\!] , \qquad \lVert T \rVert = \sum_{j \in \mathbb{Z}} |D\mathbf{1}_{E_j}| , \qquad \mathbf{M}(T) = \sum_{j \in \mathbb{Z}} P(E_j) . $$ {#eq:curr-layers}
:::

::: proof
*函数。* 锥体 $S = C_0(T)$ 与 $\partial S = T$（@cor:curr-integral-cone）整体一致。它具有维度 $n$，因此 $S = [\![\mathbb{R}^n]\!] \llcorner u$ 在 $u \in BV(\mathbb{R}^n)$ 上由 @thm:curr-top-dimension 给出。由于 $S$ 是可测的，$u = \pm \theta$ 在其集合上成立，而 $u = 0$ 在外部成立，所以 $u$ 具有整体值且具有紧支集。若 $u'$ 是另一个这样的函数，则 $\partial([\![\mathbb{R}^n]\!] \llcorner (u - u')) = 0$。由 @cor:curr-constancy 知 $u - u'$ 为常数，且该常数为 $0$，因为支集是紧的。

*层*。在每一点$u = \sum_{j \ge 1} \mathbf{1}_{E_j} - \sum_{j \le 0} (1 - \mathbf{1}_{E_j})$，且级数在$L^1$中收敛，因为$u \in L^1(\mathbb{R}^n)$。$[\![\mathbb{R}^n]\!]$的边界是$0$，所以$-\partial([\![\mathbb{R}^n]\!] \llcorner (1 - \mathbf{1}_{E_j})) = \partial [\![E_j]\!]$。这给出了@eq:curr-layers中的第一个公式。

*质量*。由@thm:curr-top-dimension，$\lVert T \rVert = |Du|$。对于$j - 1 \le t < j$，有$\{u > t\} = E_j$。因此，coarea 公式@thm:fper-coarea说明，对每个 Borel 集合$B$
$$ |Du|(B) = \int_{-\infty}^\infty |D\mathbf{1}_{\{u > t\}}|(B) \, dt = \sum_{j \in \mathbb{Z}} |D\mathbf{1}_{E_j}|(B) . $$
以$B = \mathbb{R}^n$而言，这就是质量的公式。总和是有限的，因此每个$E_j$的周长都是有限的。
:::

所以各层不会抵消，尽管它们的边界可能重叠。对于平面上的一条闭合曲线，$u$是绕数（@fig:curr-codim-one）。

::: figure fig:curr-codim-one {fig=n20-curr-codim-one width=0.95}
(a) 一条内部有一个小环路的闭曲线。两个环路之间的绕数为$1$，小环内的绕数为$2$。(b) 集合$E_1$和$E_2$。
:::

平移范数对函数也构成一个问题。设$T$如定理所述。若$T = A + \partial B$且$B = [\![\mathbb{R}^n]\!] \llcorner v$，则价格为$|D(u - v)|(\mathbb{R}^n) + \int |v| \, dx$。因此$\mathbf{F}(T)$是这个和在具有紧支集的函数$v \in BV(\mathbb{R}^n)$上的下确界。

::: check chk:curr-flat-norm
1. 证明当半径为 $r$ 的圆盘时，其 $\mathbf{F}_{\mathbb{Z}}(\partial [\![D]\!]) \le \min(\pi r^2, 2 \pi r)$ 为 $D$。对于哪种 $r$，圆盘是更好的选择？
2. 设圆 $T_j = [\![S]\!] - [\![S + \frac1j e_1]\!]$，$S$。证明 $\mathbf{F}(T_j) \to 0$。$\lim \mathbf{M}(T_j)$ 是什么？
3. 平面内的一个闭合曲线绕点 $p$ 一圈，绕点 $q$ 绕 $-1$ 圈。$p$ 和 $q$ 位于哪一组集合 $E_0$、$E_1$ 中？
:::
