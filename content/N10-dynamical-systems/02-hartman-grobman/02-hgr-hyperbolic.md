---
title: 双曲不动点
---

在不动点$p$附近，$C^1$映射与其导数很接近：$f(p + y) = p + Df(p) y + o(|y|)$。本节讨论导数何时决定$p$附近轨道的性态，并在最简单的情形——导数收缩——给出答案。

## 定义

::: definition def:hgr-hyperbolic-fixed-point (双曲不动点)
设$f$是从开集$U \subseteq \mathbb{R}^n$到$\mathbb{R}^n$的$C^1$映射，$p$是它的一个不动点，并设$A = Df(p)$可逆。若$A$是双曲线性映射（@def:hgr-hyperbolic-linear），则点$p$是**双曲不动点**。若素周期为$k$的周期点$p$是$f^k$的双曲不动点，则称它为双曲周期点。
:::

若$A$的所有特征值的模都小于$1$，则双曲不动点是*汇点*；若所有特征值的模都大于$1$，则是*源点*；否则是*鞍点*。在一维中，$A = f'(p)$，并且汇点和源点就是当$f'(p) \ne 0$时@thm:orb-attracting和@prop:orb-repelling中的吸引不动点和排斥不动点。@sec:orb-cobweb中不吸引也不排斥的不动点就是非双曲不动点。由@prop:orb-cycle-derivative可知，$D(f^k)(p) = Df(f^{k-1}(p)) \cdots Df(f(p)) \, Df(p)$，并且由链式法则，一个循环中不同点对应的矩阵彼此共轭，因此一个循环中的点要么全是双曲的，要么全不是。

::: example ex:hgr-henon (赫诺映射的不动点)
Henon 映射 [@henon1976] 是
$$ H(x, y) = (1 - a x^2 + y, \ b x) , $$ {#eq:hgr-henon}
其中$a = 1.4$，$b = 0.3$。不动点满足$y = bx$和$a x^2 + (1 - b) x - 1 = 0$，所以
$$ x = \frac{-(1 - b) \pm \sqrt{(1 - b)^2 + 4a}}{2a} , $$
即$x_+ = 0.6314$和$x_- = -1.1314$。导数是行分别为$(-2ax, 1)$和$(b, 0)$的矩阵，迹为$-2ax$，行列式为$-b$。在$p_+ = (0.6314, 0.1894)$处，特征值为$-1.9237$和$0.1559$，因此$p_+$是鞍点，不稳定方向上有反射。在$p_- = (-1.1314, -0.3394)$处，特征值为$3.2598$和$-0.0920$，$p_-$也是鞍点。@fig:hgr-opening展示了$p_+$附近的轨道。
:::

## 流及其时间1映射

一个流与其时间1映射具有相同的平衡点和不动点，双曲性的概念也相同。

::: proposition prop:hgr-time-one (平衡点处的时间1映射)
设$\mathbf{p}$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的一个平衡点，其中$\mathbf{f}$属于$C^1$类，设$B = D\mathbf{f}(\mathbf{p})$，并设$\varphi_1$是该流的时间-1映射。那么$D\varphi_1(\mathbf{p}) = e^{B}$，且$\mathbf{p}$是$\varphi_1$的双曲不动点，当且仅当它是双曲平衡点（@def:lzn-hyperbolic）。$e^B$的稳定子空间就是$B$的稳定子空间，不稳定子空间也是如此。
:::

::: proof
设@prop:lzn-flow-derivative是$D\varphi_t(\mathbf{p}) = e^{tB}$的平衡点，其中$\mu$属于$B$类；设$e^{\mu}$，并设$e^B$是流的时间1映射。那么$e^B$；且$|e^{\mu}| = e^{\operatorname{Re} \mu}$是$1$的双曲不动点，当且仅当它是双曲平衡点（$1$）。$1$的稳定子空间就是$\operatorname{Re} \mu$的稳定子空间，不稳定子空间也是如此。
:::

反过来，对不是时间一映射的映射，逆向结论不成立。平面映射$(x, y) \mapsto (-2x, y/2)$是一个双曲鞍点，但根据@sec:hgr-linear-maps末尾的说明，没有任何线性流的时间一映射是它。@fig:hgr-time-one比较了鞍点附近的流与其时间一映射的轨道。

::: figure fig:hgr-time-one {fig=n10-hgr-time-one panels=2 width=1.0}
(a) 系统$x' = -x$、$y' = y + x^2$在原点鞍点附近的解，稳定曲线$y = -x^2/3$和不稳定曲线$x = 0$用彩色标出。(b) 同一系统的时间一映射的轨道：圆点是解在整数时刻经过的点，它们位于(a)图中的曲线上。
:::

## 汇点具有吸引力

适配范数把线性压缩变成$f$在$p$附近的一个压缩。

::: proposition prop:hgr-sink (汇点具有吸引力)
设$p$是$C^1$映射$f$的汇点，$\lambda < 1$和范数$\lVert \cdot \rVert$如@thm:hgr-adapted-norm中对$A = Df(p)$所述，且$E^s = \mathbb{R}^n$。对每个满足$\lambda < \mu < 1$的$\mu$，存在$r > 0$，使得在这个范数下，以$p$为中心、半径为$r$的球$B$满足$f(B) \subseteq B$，并且
$$ \lVert f^k(x) - p \rVert \le \mu^k \lVert x - p \rVert \qquad (x \in B, \ k \ge 0) . $$
:::

::: proof
记$f(p + y) = p + Ay + R(y)$。则$DR(0) = 0$。由于$DR$连续，存在$r > 0$，使得当$\lVert y \rVert \le r$时$\lVert DR(y) \rVert \le \mu - \lambda$成立。球是凸的，所以由中值不等式（@thm:bder-mean-value）可得$\lVert R(y) \rVert \le (\mu - \lambda) \lVert y \rVert$。于是$\lVert f(p + y) - p \rVert \le \lambda \lVert y \rVert + (\mu - \lambda) \lVert y \rVert = \mu \lVert y \rVert$，这就证明了$f(B) \subseteq B$；再用归纳法即得该估计。
:::

该命题是 N4 中@thm:lzn-attracting的映射形式，在一维时就是@thm:orb-attracting。源点是$f^{-1}$的汇点，由反函数定理（@thm:bder-inverse-function）可知它在$p$附近存在，因此源点附近除$p$以外的点都会离开邻域。鞍点更难：有些点趋向$p$，大多数点离开，下一节将说明其图像仍然与线性映射相同。

::: check chk:hgr-hyperbolic
1. 求映射$(x, y) \mapsto (x/2 + y^2, 3y + x^3)$的不动点$0$，并对其分类。
2. 求 Hénon 映射在$a = 0$和$b = 0.3$时的所有不动点，并对其分类。
3. 系统 $x' = -x$、$y' = -2y$ 的时间一映射为 $(x, y) \mapsto (e^{-1} x, e^{-2} y)$。原点是否是该映射的汇点？
:::
