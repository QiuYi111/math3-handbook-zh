---
title: 零测度与 Sard 定理
---

光滑映射$F \colon M \to N$有临界点，其微分不是满射的地方，以及临界值，即临界点的像（@def:sie-critical-point，@def:sie-regular-value）。第三章表明，正则值的原像是一个子流形。本节说明正则值是普遍存在的：临界值构成一个测度为零的集合。因此，光滑映射的几乎每一个值都是正则的，每当证明需要时，我们都可以选取一个这样的值。

## 欧几里得空间及流形中的零测集

N2 和 N3 通过可数个盒子或区间覆盖来定义测度为零的集合（@rem:mult-measure-zero，@def:leb-measure-zero）。我们回顾$\mathbb{R}^n$中的定义，并将其推广到流形上。

::: definition def:pou-measure-zero (零测度)
集合$A \subseteq \mathbb{R}^n$的测度为零，是指：对每个$\varepsilon > 0$，存在可数多个闭方块$Q_1, Q_2, \dots$覆盖$A$，且$\sum_j \operatorname{vol}(Q_j) < \varepsilon$。光滑$n$维流形$M$的子集$A$，若对$M$的每个光滑坐标卡$(U, \varphi)$，$\varphi(A \cap U)$在$\mathbb{R}^n$中的测度为零，则称它在$M$中测度为零。这就是**流形中测度为零**的概念。
:::

::: lean def:pou-measure-zero
:::

长方体与立方体给出相同的零测集，因为一个长方体可以被有限多个小立方体覆盖，这些小立方体的总体积可以任意接近该长方体自身的体积。开立方体与闭立方体也给出相同的集合：只需稍微扩大每个立方体即可。$\mathbb{R}^n$中的三个事实反复被使用。

1. 一个测度为零的集合的子集的测度也为零。
2. 可数多个测度为零的集合$A_1, A_2, \dots$，其并集测度也为零：用总体积为$\varepsilon/2^j$的方块覆盖每个$A_j$即可。
3. 非空开集的测度不为零。它包含一个体积为$v > 0$的闭方块$Q$。由于$Q$是紧的，用总体积小于$v$的开方块覆盖$Q$时存在有限子覆盖；由N2的内容（@def:content-zero）可知这不可能。

一个测度为零的集合的补集是稠密的。一个超平面$\{ x^n = c \}$的测度为零，因为它可以表示为可数个部分$[-k, k]^{n-1} \times \{ c \}$的并集，每个部分都包含在一个体积为$(2k)^{n-1} \delta$的盒子内，对任意$\delta > 0$而言。

流形上的定义要求在每个坐标图中都满足一个条件。下一个命题表明，只要一个图册就够了，因为过渡映射保持零测集。

::: proposition prop:pou-measure-zero-invariant (C¹ 映射保持零测集)
设$U \subseteq \mathbb{R}^n$为开集，设$F \colon U \to \mathbb{R}^n$属于$C^1$类，且$A \subseteq U$的测度为零，则$F(A)$的测度为零。
:::

::: proof
开集$U$是可数个闭立方体$K$的可数并，使得与其中每个闭立方体同心且略大的闭立方体$K'$也包含于$U$中。由事实2，只需证明对这样一个$K$，$F(A \cap K)$的测度为零。立方体$K'$是紧的且为凸的，导数$DF$在其上连续，因此对某个$L$，$\lVert DF \rVert \le L$在$K'$上成立。由中值不等式（@thm:mean-value-inequality），对$\mathbf{x}, \mathbf{y} \in K'$有$\lVert F(\mathbf{x}) - F(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$。

设 $\varepsilon > 0$，用闭立方体 $Q_j$ 覆盖 $A \cap K$，这些立方体的总体积小于 $\varepsilon$。我们可以取每条边长小于 $K$ 与 $K'$ 边界之间的间隙，去掉那些不包含 $K$ 的立方体。那么每个 $Q_j$ 都位于 $K'$ 内。边长为 $s$ 的立方体的直径为 $\sqrt{n} \, s$，因此其像位于半径为 $L \sqrt{n} \, s$ 的球内，从而位于边长为 $2L\sqrt{n} \, s$ 的立方体内。所以 $F(A \cap K)$ 被总体积小于 $(2L\sqrt{n})^n \varepsilon$ 的立方体覆盖。由于 $\varepsilon$ 是任意的，故 $F(A \cap K)$ 的测度为零。
:::

::: lean prop:pou-measure-zero-invariant
:::

设$\mathcal{A}$是$M$的一个光滑图册，并假设对$\mathcal{A}$中的每个坐标图，$\varphi(A \cap U)$的测度为零。设$(V, \psi)$是任意一个光滑坐标图。由第二可数性，可用$\mathcal{A}$的可数个坐标图$(U_i, \varphi_i)$覆盖$M$，并且
$$ \psi(A \cap V) = \bigcup_i (\psi \circ \varphi_i^{-1}) \big( \varphi_i(A \cap U_i \cap V) \big) . $$
每一块都是某个零测集在光滑过渡映射下的像，因此它的测度为零，其并集的测度也为零。所以，$M$中的零测集可在一个图册中检验，而微分同胚保持零测集。上述三条性质在$M$中同样成立：特别地，$M$中零测集的补集是稠密的。

## 较小流形的像

::: proposition prop:pou-mini-sard (低维流形的像) {lean="none: this library has sets of measure zero, but not this result"}
设$M$为一个光滑的$m$维流形，$N$为一个光滑的$n$维流形且$m < n$成立，设$F \colon M \to N$为光滑函数。则$F(M)$在$N$中测度为零。
:::

::: proof
首先设$M = U$在$\mathbb{R}^m$中开，且$N = \mathbb{R}^n$。用$G(\mathbf{x}, \mathbf{y}) = F(\mathbf{x})$定义$G \colon U \times \mathbb{R}^{n - m} \to \mathbb{R}^n$。它在$\mathbb{R}^n$的一个开集上光滑，且$F(U) = G(U \times \{ \mathbf{0} \})$。集合$U \times \{ \mathbf{0} \}$位于一个超平面内，因此测度为零，而@prop:pou-measure-zero-invariant表明$F(U)$的测度也为零。

一般地，用可数个坐标图$(U_i, \varphi_i)$覆盖$M$，使得$F(U_i)$位于$N$的某个坐标图$(V_i, \psi_i)$的定义域内。那么$\psi_i(F(U_i))$是$\varphi_i(U_i)$在局部表示$\psi_i \circ F \circ \varphi_i^{-1}$下的像，由第一种情形，它的测度为零。因为一个图册就够了，所以$F(M)$是$N$中可数个零测集的并。
:::

平面中的光滑曲线是零测集，$\mathbb{R}^3$中的光滑曲面也是零测集。@fig:pou-mini-sard展示了曲线情形证明中的覆盖。证明需要一个可微映射。连续曲线可以填满一个正方形，例如皮亚诺曲线，它的像不是零测集。

::: figure fig:pou-mini-sard {fig=g4-pou-mini-sard width=1.0}
平面内的一条闭合光滑曲线，即$S^1$的像，被方格覆盖。（a）网格中边长为$1/4$且与该曲线相交的方格。（b）边长为$1/16$的方格。每幅图下方印有这些方格的总面积。该面积大致与边长成正比，因此当边长缩小时，它趋于$0$。
:::

## 萨德定理

萨德定理的证明用到富比尼定理关于零测集的一种形式。我们只需要它在紧集上的情形，这时有简短的证明。

::: lemma lem:pou-fubini (测度为零的切片)
设$K \subseteq \mathbb{R} \times \mathbb{R}^{n-1}$是紧集，且假设每个切片$K_t = \{ \mathbf{y} : (t, \mathbf{y}) \in K \}$在$\mathbb{R}^{n-1}$中测度为零。则$K$在$\mathbb{R}^n$中测度为零。
:::

::: proof
设$K \subseteq [a, b] \times \mathbb{R}^{n-1}$和$\varepsilon > 0$。每个截面$K_t$都是紧的，所以它被有限多个开方块覆盖，这些开方块总体积小于$\varepsilon$；令$O_t$为它们的并。紧集$K$与闭集$\{ t \} \times (\mathbb{R}^{n-1} \setminus O_t)$不相交，因此它们之间的距离为正。于是存在开区间$I_t \ni t$，满足$K \cap (I_t \times \mathbb{R}^{n-1}) \subseteq I_t \times O_t$。有限多个$I_t$覆盖$[a, b]$，我们可以逐一去掉区间，直到$[a, b]$的每个点至多落在其中两个区间里。若每个区间的长度至多为$1$，则它们的总长度至多为$2(b - a + 2)$。方框$I_t \times O_t$覆盖$K$，其总体积小于$2(b - a + 2)\varepsilon$。
:::

::: lean lem:pou-fubini
:::

::: theorem thm:pou-sard (萨德定理) {lean="none: Mathlib has Sard's theorem only for maps of a vector space to itself"}
设$M$和$N$为光滑流形，且$F \colon M \to N$为光滑函数。则$F$的临界值集合在$N$中测度为零。
:::

这是**萨德定理**。由事实3，$F$的正则值在$N$中稠密。$N$中不在$F(M)$内的点是正则值，其原像为空集。若$\dim M < \dim N$，则$M$中的每一点都是临界点，定理说明$F(M)$的测度为零，这又回到了@prop:pou-mini-sard。

下面的证明是 Milnor [@milnor1965] 中的证明。由坐标卡可将其化归为$\mathbb{R}^m$和$\mathbb{R}^n$，正如@prop:pou-mini-sard的证明中那样。于是设$U \subseteq \mathbb{R}^m$是开集，$F \colon U \to \mathbb{R}^n$是光滑的，并设$C$是$F$的临界点集。我们通过对$m$的归纳来证明$F(C)$的测度为零。当$m = 0$时，集合$U$至多有一个点，而在$n \ge 1$时其像的测度为零。当$n = 0$时没有临界点。因此设$m \ge 1$。

对$k \ge 1$，令$C_k$为$U$中满足如下条件的点之集：$F$的所有阶数从$1$到$k$的偏导数在该点都为零。这些集合是闭集，且$C \supseteq C_1 \supseteq C_2 \supseteq \cdots$。证明分三步。

1. **$F(C \setminus C_1)$的测度为零。** 若$n = 1$，则$C = C_1$，无需证明。设$n \ge 2$，$\mathbf{p} \in C \setminus C_1$。在$\mathbf{p}$处有某个一阶偏导数为非$0$；重新编号，使$\partial F^1/\partial x^1(\mathbf{p}) \ne 0$成立。映射$\mathbf{x} \mapsto \big( F^1(\mathbf{x}), x^2, \dots, x^m \big)$在$\mathbf{p}$处的导数可逆，因此由反函数定理，它是从$\mathbf{p}$的邻域$V$到开集$V'$的微分同胚$\eta$。映射$G = F \circ \eta^{-1}$具有形式$G(t, \mathbf{y}) = \big( t, G_t(\mathbf{y}) \big)$，因此它把每个超平面$\{ t \} \times \mathbb{R}^{m-1}$映入$\{ t \} \times \mathbb{R}^{n-1}$。它的导数具有分块形式
$$ DG(t, \mathbf{y}) = \begin{pmatrix} 1 & 0 \\ * & DG_t(\mathbf{y}) \end{pmatrix} , $$
所以$(t, \mathbf{y})$是$G$的临界点，当且仅当$\mathbf{y}$是$G_t$的临界点。对$m$归纳，每个$G_t$的临界值在$\mathbb{R}^{n-1}$中测度为零。$G$在$V'$中的临界点是$\eta(C \cap V)$，而$F(C \cap V)$是这些点的像集。$V'$中的闭集是可数个紧集的并集，所以$F(C \cap V)$是可数个紧集的并集，每个这样的紧集的切片都测度为零。由@lem:pou-fubini，每个这样的紧集都测度为零。可数多个这样的$V$覆盖了$C \setminus C_1$。
2. **$k \ge 1$时$F(C_k \setminus C_{k+1})$的测度为零。** 设$\mathbf{p} \in C_k \setminus C_{k+1}$。某个$F^i$的某个$k$阶偏导数$w$在$C_k$上为零，且它在$\mathbf{p}$处的一阶偏导数不为$0$，不妨设$\partial w/\partial x^1(\mathbf{p}) \ne 0$。如同第1步中那样，$\eta(\mathbf{x}) = \big( w(\mathbf{x}), x^2, \dots, x^m \big)$是$\mathbf{p}$的邻域$V$上的微分同胚，并且把$C_k \cap V$映到超平面$\{ 0 \} \times \mathbb{R}^{m-1}$中。设$g$为$F \circ \eta^{-1}$在这个超平面上的限制，它是$\mathbb{R}^{m-1}$的开集上的光滑映射。$F \circ \eta^{-1}$的所有一阶偏导数在$\eta(C_k \cap V)$上为零，所以这些点是$g$的临界点。由归纳法，$g$把它们映到测度为零的集合，而这个集合就是$F(C_k \cap V)$。可数多个这样的$V$覆盖了$C_k \setminus C_{k+1}$。
3. **当$kn \ge m$时，$F(C_k)$的测度为零。** 设$Q \subseteq U$是边长为$\delta$的闭立方体。由泰勒公式（@thm:taylor-higher-order-rn），存在常数$c$，使得对$\mathbf{x} \in C_k \cap Q$和$\mathbf{x} + \mathbf{h} \in Q$有$\lVert F(\mathbf{x} + \mathbf{h}) - F(\mathbf{x}) \rVert \le c \lVert \mathbf{h} \rVert^{k+1}$。把$Q$分成$r^m$个边长为$\delta/r$的小立方体。若一个小立方体含有$C_k$中的点$\mathbf{x}$，则其中有满足$\lVert \mathbf{h} \rVert \le \sqrt{m} \, \delta/r$的点$\mathbf{x} + \mathbf{h}$，所以它的像包含在一个边长为$a/r^{k+1}$的立方体中，其中$a = 2c(\sqrt{m} \, \delta)^{k+1}$。这样的立方体至多有$r^m$个，所以$F(C_k \cap Q)$被总体积至多为$r^m a^n r^{-(k+1)n}$的立方体覆盖。当$r \to \infty$时它趋于$0$，因为$(k + 1)n > m$。

现在$C$是$C \setminus C_1$、集合$C_j \setminus C_{j+1}$（其中$1 \le j < k$）以及$C_k$的并集，其中$k \ge m/n$。每一部分的像的测度为零，所以$F(C)$的测度为零。这就证明了@thm:pou-sard。

第 3 步是唯一需要许多阶导数的地方。Sard 用一个更精细的证明，对满足$r \ge \max(1, m - n + 1)$的$C^r$类映射证明了这个定理，而且这个界是最优的 [@sard1942]。Whitney 找到了一个$C^1$类函数$f \colon \mathbb{R}^2 \to \mathbb{R}$，以及$f$的一条临界点弧；在它上面，$f$不是常值 [@whitney1935b]。它的临界值构成一个区间，而该区间的测度不为零。

## 环面的高度

设$T$为旋转torus。
$$ \mathbf{x}(u, v) = \big( (a + b \cos v) \cos u, \ (a + b \cos v) \sin u, \ b \sin v \big) , \qquad a > b > 0 , $$
侧立时，设$f(\mathbf{x}) = x^1$为其高度。每个点附近的角$(u, v)$是$T$（@ex:smf-torus）的一个光滑坐标图的坐标，在这些坐标图中$f = (a + b \cos v) \cos u$。它的偏导数是
$$ \frac{\partial f}{\partial u} = -(a + b \cos v) \sin u , \qquad \frac{\partial f}{\partial v} = -b \sin v \cos u . $$
两者仅当$\sin u = 0$和$\sin v = 0$时为零。因此$f$有四个临界点，对应$u, v \in \{ 0, \pi \}$，以及四个临界值。
$$ a + b , \qquad a - b , \qquad -(a - b) , \qquad -(a + b) . $$
其他每个值$c$都是正则值，而$f^{-1}(c)$是紧致的$1$维流形：当$\lvert c \rvert > a + b$时为空集，当$a - b < \lvert c \rvert < a + b$时是一个圆，当$\lvert c \rvert < a - b$时是两个圆。@fig:pou-sard画出了这些水平集。临界值是水平集形状发生变化的高度。

::: figure fig:pou-sard {fig=g4-pou-sard width=1.0}
(a) 侧立的环面，其中$a = 2$，$b = 0.75$，并画出了高度函数$f(\mathbf{x}) = x^1$的水平集。四个临界点已被标出。(b) 高度轴，上面标有四个临界值$\pm 2.75$和$\pm 1.25$，以及它们之间水平集中圆的个数。正如@thm:pou-sard所说，临界值是有限集，测度为零。
:::

::: check chk:pou-sard
1. 证明在$\mathbb{R}^n$中的可数集的测度为零。
2. 求$f(x) = x^3 - 3x$在$\mathbb{R}$上的临界点和临界值。
3. 设$f \colon \mathbb{R} \to \mathbb{R}$为常数。哪些点是临界点，哪些值是临界值？这与@thm:pou-sard是否一致？
:::
