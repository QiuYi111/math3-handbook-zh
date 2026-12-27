---
title: 正则点附近的标准形式
---

一个点$p$带$X_p \ne 0$是场$X$的正则点，一个点带$X_p = 0$是奇点。在正则点附近，每个场看起来都相同：经过坐标变换后变为常数场$\partial/\partial x^1$。积分曲线变成常数的平行线$x^2, \dots, x^n$，如@fig:vff-flow-box所示。

::: theorem thm:vff-flow-box (流盒定理) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
设$X$是定义在$M$和$p \in M$上的光滑向量场，且满足$X_p \ne 0$。存在一个以$p$为基准点的光滑坐标系$(U, (x^i))$，使得$X = \partial/\partial x^1$在$U$上成立。
:::

::: proof
取一个图表 $(V, (y^i))$ 与 $y(p) = \mathbf{0}$。经过坐标的一个线性变换，我们可以假设 $X_p = \partial/\partial y^1|_p$。设 $\theta$ 为 $X$ 的流。由 @thm:vff-fundamental-flows 可知，存在一个 $\varepsilon > 0$ 和 $\mathbb{R}^{n - 1}$ 中的一个开集 $W \ni \mathbf{0}$，使得
$$ \psi(t, u^2, \dots, u^n) = \theta_t\big( y^{-1}(0, u^2, \dots, u^n) \big) $$
在$(-\varepsilon, \varepsilon) \times W$上定义且光滑。曲线$t \mapsto \psi(t, \mathbf{u})$是一条积分曲线，所以
$$ d\psi_{(t, \mathbf{u})}\Big( \frac{\partial}{\partial t} \Big) = X_{\psi(t, \mathbf{u})} . $$ {#eq:vff-flow-box}
在原点处，$\psi(0, \mathbf{u}) = y^{-1}(0, \mathbf{u})$给出$d\psi(\partial/\partial u^j) = \partial/\partial y^j|_p$对于$j \ge 2$，且@eq:vff-flow-box给出$d\psi(\partial/\partial t) = X_p = \partial/\partial y^1|_p$。因此$d\psi_{\mathbf{0}}$是可逆的。由@thm:tgt-inverse-function可知，$\psi$是$\mathbf{0}$的一个邻域$N$到一个开集$U \ni p$的微分同胚。设$x = \psi^{-1} \colon U \to N$，其中$x^1 = t$。则$\psi$是坐标图$x$的逆，且$d\psi(\partial/\partial t) = \partial/\partial x^1$由坐标场的定义得出。在@eq:vff-flow-box下，$X = \partial/\partial x^1$在$U$上成立。
:::

图表是一个**流程框**：坐标$x^1$是沿曲线的时间参数，从切片$x^1 = 0$开始测量；其他坐标表示点在曲线中的位置。该定理也称为直化定理。在奇点处没有相应的类比，因为在奇点处曲线是常量。

::: example ex:vff-polar (旋转场的流盒)
在$\mathbb{R}^2 \setminus \{\mathbf{0}\}$上，取旋转场$X = -y \, \partial/\partial x + x \, \partial/\partial y$和$p = (1, 0)$。用通过$p$的切片$\{ (s, 0) : s > 0 \}$。该构造给出
$$ \psi(t, s) = \theta_t(s, 0) = (s\cos t, \ s\sin t) , $$
该极坐标变换。它的雅可比行列式大小为$s$，因此$\psi$是$(-\pi, \pi) \times (0, \infty)$到平面去掉射线$x \le 0$（$y = 0$）的微分同胚。在坐标卡$(t, s)$中，该场为$\partial/\partial t$，通常记作$\partial/\partial\theta$。@fig:vff-flow-box展示了盒子$|t| \le 0.6$，$0.6 \le s \le 1.4$。
:::

::: figure fig:vff-flow-box {fig=g4-vff-flow-box width=1.0}
(a) 旋转场在$p = (1, 0)$附近的流盒：圆弧是积分曲线，射线是$t$为常数的曲线。(b) 坐标卡$(t, s)$中的同一个盒子，即矩形$\lvert t \rvert \le 0.6$，$0.6 \le s \le 1.4$，其中该场为$\partial/\partial t$，其曲线是水平直线。
:::

## 同时处理多个场

能否同时把多个场拉直？坐标场可交换，因为$[\partial/\partial x^i, \partial/\partial x^j] = 0$，并且在每一点处它们相互独立。因此，两个场$X$和$Y$若满足$[X, Y] \ne 0$，就绝不可能是某个坐标卡的前两个坐标场。场$\partial/\partial x$和$x \, \partial/\partial y$属于@sec:vff-bracket，在每一点处相互独立且满足$x \ne 0$，但它们不能在这样的点附近一起被拉直。反过来也成立：若$X_1, \dots, X_k$可交换且在$p$处相互独立，则在$p$处存在一个坐标卡，使得$X_i = \partial/\partial x^i$对$i \le k$成立。第11章借助@thm:vff-commuting-flows的可交换流，用弗罗贝尼乌斯定理证明了这一点。

## 奇点

在奇点处，流盒定理不再适用，曲线可以有多种行为。$\mathbb{R}^2$上的线性场展示了主要情形。对于$2 \times 2$矩阵$A$，场$X(\mathbf{x}) = A\mathbf{x}$的流为$\theta_t(\mathbf{x}) = e^{tA}\mathbf{x}$，由矩阵指数给出；当$A$可逆时，其唯一的零点是$\mathbf{0}$。

- 源，$A = I$：曲线$e^t \mathbf{x}$沿射线向外延伸。
- 汇，$A = -I$：曲线$e^{-t}\mathbf{x}$汇入原点。
- 鞍点，$A = \operatorname{diag}(1, -1)$：曲线$(e^t x, e^{-t} y)$是双曲线$xy = \text{const}$和两条坐标轴。
- 中心，即旋转矩阵$A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$：曲线是圆。

@fig:vff-singular-points画出了它们。$S^2$的旋转场的极点是中心，南极变为@eq:vff-stereographic-rotation中平面的原点。

::: figure fig:vff-singular-points {fig=g4-vff-singular-points width=1.0}
原点零点附近的四个线性场$A\mathbf{x}$，以及部分积分曲线$e^{tA}\mathbf{x}_0$：源（$A = I$）、汇（$A = -I$）、鞍点（$A = \operatorname{diag}(1, -1)$）和中心（旋转直角）。
:::

对于流形上的场，若$X_p = 0$，则其在$p$处的线性部分是坐标卡中的矩阵$A = D\hat{X}(\hat{p})$。换坐标卡时，它按@exr:vff-linear-part作共轭变换，因此其特征值与坐标卡无关。当没有特征值的实部为$0$时，哈特曼-格罗布曼定理表明，$p$附近的曲线在相差一个同胚的意义下与线性场的曲线相似。N4 和 N10 讨论了这些问题。

::: check chk:vff-canonical
1. 为$\mathbb{R}^2$上的$X = \partial/\partial x + \partial/\partial y$求一个流盒坐标卡。
2. @fig:vff-singular-points的四个图中，哪个图的场其所有积分曲线都是闭曲线且完备？
3. $\mathbb{R}$上的场$x \, \partial/\partial x$在$0$处有奇点。求$x = 1$附近的一个流盒坐标卡。
:::
