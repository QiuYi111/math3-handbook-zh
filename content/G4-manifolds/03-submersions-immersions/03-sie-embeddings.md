---
title: 嵌入
---

单射浸入把$M$的一份副本无角、无自交地放进$N$中。但这仍可能不是好的副本。像可能又贴近自身，以致像作为$N$的子空间，其拓扑不同于$M$的拓扑。本节给出良好情形的名称，并举两个不良情形的例子。

## 光滑嵌入

::: definition def:sie-smooth-embedding (光滑嵌入)
**光滑嵌入**是指既是浸入、又是拓扑嵌入的光滑映射$F \colon M \to N$；也就是说，它是$M$到$N$的子空间$F(M)$上的同胚（@def:tmap-embedding）。
:::

::: lean def:sie-smooth-embedding
:::

这两个条件相互独立。尖点$t \mapsto (t^2, t^3)$是$\mathbb{R}$到$\mathbb{R}^2$的拓扑嵌入，其中涉及@sec:sie-rank，在其像上有连续逆映射$(x, y) \mapsto y^{1/3}$，但它在$0$处不是浸入。下面两个例子是单射浸入，但不是拓扑嵌入。

在区间$(-\pi, \pi)$上，八字形$\beta(t) = (\sin 2t, \sin t)$是一个单射浸入，其中涉及@ex:sie-figure-eight。它的像$E$是整条曲线，原点$\beta(0) = (0, 0)$是交叉点。当$t \to \pm\pi$时，点$\beta(t)$沿另一支回到原点。

::: proposition prop:sie-figure-eight (八字形不是嵌入。) {lean="none: this library has not stated it yet"}
单射浸入$\beta \colon (-\pi, \pi) \to \mathbb{R}^2$（$\beta(t) = (\sin 2t, \sin t)$）不是光滑嵌入。
:::

::: proof
像$E = \beta\big( (-\pi, \pi) \big)$也是紧区间$\beta\big( [-\pi, \pi] \big)$的像，因为$\beta(\pm\pi) = (0, 0) = \beta(0)$。所以$E$是紧的。区间$(-\pi, \pi)$不是紧的。因此$\beta$不是到$E$上的同胚。

第二个证明说明了它在哪里失效，@fig:sie-figure-eight画出了这一点。集合$I = (-0.2, 0.2)$在$(-\pi, \pi)$中是开集。若$\beta$是到$E$上的同胚，则集合$\beta(I)$在$E$中应为开集，因此会有以原点为心的圆盘$D$，使$D \cap E \subseteq \beta(I)$成立。但当$t \to \pi$时$\beta(t) \to (0, 0)$，所以$D$包含满足$\beta(t)$且$t$接近$\pi$的点；由于$\beta$是单射，这些点不在$\beta(I)$中。
:::

::: figure fig:sie-figure-eight {fig=g4-sie-figure-eight width=1.0}
八字形不是嵌入。(a) $\beta(t) = (\sin 2t, \sin t)$的像$E$，以及一个以原点为心的圆盘。该圆盘与$E$相交于一段经过$\beta(0)$的短弧，还相交于两段来自区间两端的弧。(b) 该圆盘在$(-\pi, \pi)$中的原像：三个区间，一个在中间，两个在两端。
:::

在图中，关于原点的每一个圆盘都拉回三段$(-\pi, \pi)$，其中两段位于两端。因此，$E$在原点附近的拓扑不是区间的拓扑。

## 环面上的密集直线

环面$T^2 = S^1 \times S^1 \subseteq \mathbb{C}^2$是维数为$2$的流形。无理斜率的直线绕环面不断缠绕，永不闭合，如@fig:sie-dense-line所示。

::: proposition prop:sie-dense-line (密集的直线) {lean="none: this library has not stated it yet"}
设$\alpha$为无理数，且设$\gamma \colon \mathbb{R} \to T^2$、$\gamma(t) = \big( e^{2\pi i t}, e^{2\pi i \alpha t} \big)$。则$\gamma$是单射浸入，其像在$T^2$中稠密，且$\gamma$不是光滑嵌入。
:::

::: proof
*浸入.* 速度 $\gamma'(t) = \big( 2\pi i e^{2\pi i t}, 2\pi i\alpha e^{2\pi i \alpha t} \big)$ 不为零。

*单射的。* 如果 $\gamma(s) = \gamma(t)$，则 $s - t$ 和 $\alpha(s - t)$ 是整数。如果 $s \neq t$，则 $\alpha = \alpha(s - t)/(s - t)$ 是有理数，这不成立。所以 $s = t$。

*稠密性。* 对整数$k$，令$\{k\alpha\}$为$k\alpha$的小数部分。由相同的论证可知，对$k \in \mathbb{Z}$中的$\{k\alpha\}$互不相同。固定$N \ge 1$。在$0 \le k \le N$对应的$N + 1$个数$\{k\alpha\}$中，由鸽笼原理，有两个落在同一个区间$[j/N, (j+1)/N)$内。它们的差给出一个整数$q$，满足$0 < |q| \le N$，且$\{q\alpha\}$属于$(0, 1/N)$或$(1 - 1/N, 1)$。因此，$q\alpha$的倍数模$1$的步长小于$1/N$，并且它们与每个长度为$1/N$的区间都相交。现在取$T^2$中的一点$(e^{2\pi i a}, e^{2\pi i b})$。对应$k \in \mathbb{Z}$的每个点$\gamma(a + k)$都在$(e^{2\pi i a}, e^{2\pi i (\alpha a + \alpha k)})$中，且第二个角度$\alpha a + \alpha k$模$1$与$b$相差不超过$1/N$。由于$N$是任意的，该点是$\gamma(\mathbb{R})$中点列的极限点。

*不是嵌入。* 设 $I = (-1/2, 1/2)$。则 $\gamma(I)$在像 $\gamma(\mathbb{R})$中不是开集。$\gamma(0)$在$T^2$中的每个邻域都包含点$\gamma(t)$，使得$|t| \ge 1/2$成立。由对$a = 0$、$b = 0$应用密度论证可知，存在整数$k \ne 0$，使得$\alpha k$可以任意接近整数，于是$\gamma(k)$接近$\gamma(0)$。
:::

::: figure fig:sie-dense-line {fig=g4-sie-dense-line width=1.0}
环面上斜率为$\alpha = \sqrt{2}$的直线$\gamma(t)$，在角度除以$2\pi$得到的方形$[0, 1)^2$中画出，分别取$0 \le t \le 3$、$10$和$40$。随着$t$增大，各线段越来越靠拢，其像与方形中的每个小格都相交。
:::

$\gamma$的像具有与$T^2$的一个稠密子集相同的点，但作为流形它是一条直线。$T^2$的拓扑无法察觉这一点，因为$T^2$的每一个开集与其像的交集都包含无穷多条短弧。

## 恰当的（proper）单射浸入

紧致性，或者更一般地，恰当性（properness），排除了这两个例子。回忆一下：若连续映射的每个紧集的原像都是紧集，则称该映射是恰当的（@def:tcpt-proper）。

::: theorem thm:sie-proper-embedding (恰当的单射浸入是嵌入。)
设$F \colon M \to N$是单射浸入。若$F$恰当，则$F$是光滑嵌入，且$F(M)$在$N$中是闭集。特别地，紧致流形的每个单射浸入都是光滑嵌入。
:::

::: proof
流形是豪斯多夫且局部紧致的。由@prop:tcpt-proper-closed可知，映入局部紧致豪斯多夫空间的恰当映射是闭映射。因此，$F$把闭集映为闭集，$F(M)$是闭集。映射$F \colon M \to F(M)$是连续双射，它把$M$中的闭集映为在$N$中闭的集合，因而也在$F(M)$中闭。所以它的逆是连续的，$F$是到$F(M)$上的同胚。若$M$是紧致的，则紧集$K$的原像是$M$的闭子集：因为$K$是豪斯多夫空间$N$中的闭集。所以该原像是紧致的，$F$是恰当的。
:::

::: lean thm:sie-proper-embedding
:::

需要单射性。映射$S^1 \to \mathbb{R}^2$，$e^{it} \mapsto (\sin 2t, \sin t)$，是紧流形的浸入，但不是单射，因为$e^{i0}$和$e^{i\pi}$都映到原点。映射$(e^{iu}, e^{iv}) \mapsto X(u, v)$从$S^1 \times S^1$到$\mathbb{R}^3$，其中$X$是@eq:sie-upright-torus的环面，是单射；它也是浸入，因为$\partial X/\partial u$和$\partial X/\partial v$线性无关。由@thm:sie-proper-embedding，它是光滑嵌入。

真正性是充分条件，不是必要条件。开区间$(0, 1)$到$\mathbb{R}$的包含映射是光滑嵌入，因为$(0, 1)$带有子空间拓扑。它不是真正的映射：$[0, 1]$的原像是$(0, 1)$，而它不紧。

::: check chk:sie-embeddings
1. $t \mapsto (t, |t|)$是否是$\mathbb{R}$到$\mathbb{R}^2$的光滑嵌入？
2. 从$(0, 2\pi)$到$\mathbb{R}^2$的映射$t \mapsto (\cos t, \sin t)$是光滑嵌入吗？它是恰当的吗？
3. 在@prop:sie-dense-line中，如果$\alpha = 1/2$会怎样？
:::
