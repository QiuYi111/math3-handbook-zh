---
title: 浸入子流形
---

八字形和稠密直线不是嵌入子流形，但它们是单射浸入的像，我们可以给它们赋予定义域的结构。本节为这类子集命名，并说明当拓扑不是子空间拓扑时会出现什么问题。

## 定义与实例

::: definition def:sie-immersed-submanifold (浸入子流形)
$M$的一个**浸入子流形**是子集$S \subseteq M$，它带有一种拓扑和光滑结构（不一定是子空间拓扑），使得包含映射$\iota \colon S \to M$是光滑浸入。
:::

::: lean def:sie-immersed-submanifold
:::

每个嵌入子流形都是浸入子流形。若$F \colon P \to M$是单射浸入，则其像$F(P)$是浸入子流形：给$F(P)$赋予使双射$F \colon P \to F(P)$成为微分同胚的拓扑和光滑结构。那么$F(P)$的包含映射就是$F \circ F^{-1}$，即一个浸入。反之，每个浸入子流形都是单射浸入$\iota$的像。所以浸入子流形就是单射浸入的像，并带有传过来的结构。

这个结构不由子集决定。设$E$为八字形，即$\beta(t) = (\sin 2t, \sin t)$在$(-\pi, \pi)$上的像。映射$\tilde\beta(t) = \beta(t + \pi) = (\sin 2t, -\sin t)$在$(-\pi, \pi)$上也是单射浸入，其像为$E$。它和$\beta$一样，都在$t = 0$时经过原点，但沿另一支：
$$ \beta'(0) = (2, 1) , \qquad \tilde\beta'(0) = (2, -1) . $$
所以$E$作为浸入子流形具有两种结构$E_\beta$和$E_{\tilde\beta}$，其切线不同$T_{(0,0)}E$。在$E_\beta$中，原点附近的一小段弧是斜率为$1/2$的弧。在$E_{\tilde\beta}$中，它是斜率为$-1/2$的弧。两者都不是子空间拓扑，因为由@prop:sie-figure-eight可知，这两个映射都不是关于$E$的同胚。

@prop:sie-dense-line 的稠密直线 $\gamma(\mathbb{R}) \subseteq T^2$ 是维数为 $1$ 的浸入子流形。它的拓扑是 $\mathbb{R}$ 的拓扑，并且与子空间拓扑相差很远： $T^2$ 的每个小开圆盘与 $\gamma(\mathbb{R})$ 相交于无穷多个互不相交的区间，这些区间位于该直线上。

## 子流形的映射

设$S \subseteq M$为子流形，$G \colon P \to M$为取值于$S$的光滑映射。$G$作为到$S$的映射是否光滑？对嵌入子流形，答案总是肯定的。对浸入子流形，连续性是唯一的障碍。

::: theorem thm:sie-immersed-smooth (子流形的映射) {lean="none: the proof needs the slice chart theorem, which this library has not stated yet"}
设$S \subseteq M$为一个浸入子流形，$G \colon P \to M$是一个光滑映射，且满足$G(P) \subseteq S$。

1. 若 $G$ 作为到 $S$ 的映射是连续的，则它作为到 $S$ 的映射是光滑的。
2. 如果$S$是嵌入的，$G$作为到$S$的映射是连续的，因此它到$S$是光滑的。
:::

::: proof
*第一部分.* 设$p \in P$和$q = G(p)$。对浸入$\iota$，由@cor:sie-local-forms可知，存在$S$在$q$处的坐标图$(U_0, \varphi_0)$，以及$M$在$q$处的坐标图$(V, \psi)$，满足$U_0 \subseteq V$，其中$\psi \circ \iota \circ \varphi_0^{-1}(\mathbf{x}) = (\mathbf{x}, \mathbf{0})$。设$\pi$为到前$k = \dim S$个坐标的投影。由于$G$连续地映入$S$，集合$W = G^{-1}(U_0)$是$p$的开邻域。对$p' \in W$，点$G(p')$位于$U_0$中，且$\psi(G(p')) = \big( \varphi_0(G(p')), \mathbf{0} \big)$。因此在$W$上，
$$ \varphi_0 \circ G = \pi \circ \psi \circ G , $$
右边是光滑的，因为$G$光滑地映射到$M$。所以$G$在$p$附近光滑地映射到$S$。

*第二部分.* 如果$S$具有子空间拓扑，那么映射到$S$是连续的，当且仅当它映射到$M$是连续的，且$G$也是。
:::

第一部分中的连续性可能失效。取$S = E_\beta$和光滑映射$\tilde\beta \colon (-\pi, \pi) \to \mathbb{R}^2$，其取值在$E$中。作为到$E_\beta$的映射，它是$\beta \circ \tau$，其中$\tau = \beta^{-1} \circ \tilde\beta$是
$$ \tau(t) = t + \pi \text{ for } -\pi < t < 0 , \qquad \tau(0) = 0 , \qquad \tau(t) = t - \pi \text{ for } 0 < t < \pi . $$
它在$t = 0$处跳跃，所以$\tilde\beta$作为到$E_\beta$的映射不连续，作为到$E_\beta$的映射也不光滑，尽管它到$\mathbb{R}^2$是光滑的。

本部分完善了 @sec:sie-submanifolds 的图景。嵌入子流形 $S \subseteq M$ 具有唯一的构造，而到 $S$ 的光滑映射就是到 $M$ 且取值于 $S$ 的光滑映射。例如，把 $t$ 送到绕 $z$ 轴旋转角度 $t$ 的映射 $\mathbb{R} \to SO(3)$ 到 $SO(3)$ 是光滑的，因为它的九个分量都是 $t$ 的光滑函数。光滑映射 $F \colon M \to M'$ 到嵌入子流形 $S$ 的限制，若取值于嵌入子流形 $S'$，则作为 $S \to S'$ 的映射是光滑的，因为 $F \circ \iota$ 是光滑的。

::: check chk:sie-immersed
1. 在$E$的哪些点上，结构$E_\beta$和$E_{\tilde\beta}$的切线不同？
2. 浸入子流形的每个开子集都是浸入子流形吗？
3. 设 $S = E_\beta$。映射 $t \mapsto \beta(t/2)$ 是否从 $(-\pi, \pi)$ 平滑地映射到 $S$？
:::
