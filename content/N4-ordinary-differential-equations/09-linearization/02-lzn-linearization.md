---
title: 线性化
---

在平衡点$\mathbf{p}$附近，场$\mathbf{f}$很小，它的最佳线性近似由雅可比矩阵给出。在新坐标$\mathbf{y} = \mathbf{x} - \mathbf{p}$下，系统变成一个线性系统加一个小误差。本节定义线性系统，并说明对于每个固定的时间，线性系统的流都刻画了$\mathbf{p}$附近的流动。

## 在平衡点处的雅可比矩阵

设$\mathbf{p}$是@eq:lzn-system的一个平衡点，设$A = D\mathbf{f}(\mathbf{p})$是$\mathbf{f}$在$\mathbf{p}$处的雅可比矩阵（@def:jacobian-matrix）。由@thm:jacobian-represents-derivative和$\mathbf{f}(\mathbf{p}) = \mathbf{0}$可得
$$ \mathbf{f}(\mathbf{p} + \mathbf{y}) = A \mathbf{y} + \mathbf{r}(\mathbf{y}) , \qquad \frac{|\mathbf{r}(\mathbf{y})|}{|\mathbf{y}|} \to 0 \quad \text{as } \mathbf{y} \to \mathbf{0} . $$ {#eq:lzn-remainder}
所以$\mathbf{x} = \mathbf{p} + \mathbf{y}$是@eq:lzn-system的解，当且仅当$\mathbf{y}' = A\mathbf{y} + \mathbf{r}(\mathbf{y})$成立；并且当$\mathbf{y}$很小时，项$\mathbf{r}(\mathbf{y})$比$A\mathbf{y}$小得多。

::: definition def:lzn-linearization (线性化)
设$\mathbf{p}$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的平衡点，且$\mathbf{f}$是$C^1$类的。线性系统
$$ \mathbf{y}' = A \mathbf{y} , \qquad A = D\mathbf{f}(\mathbf{p}) , $$ {#eq:lzn-linear}
称为该系统在$\mathbf{p}$处的**线性化**。
:::

::: lean def:lzn-linearization
:::

在平面上，线性化的类型由$A$的迹和行列式根据@thm:lsys-classification确定。本章其余部分讨论：何时非线性系统在$\mathbf{p}$附近也是这一类型。

::: example ex:lzn-pendulum-linear (单摆的线性化)
对摆锤@eq:lzn-pendulum，
$$ D\mathbf{f}(x_1, x_2) = \begin{pmatrix} 0 & 1 \\ -\cos x_1 & -c \end{pmatrix} . $$
在$(0, 0)$处，矩阵的迹为$T = -c$，行列式为$D = 1$。当$0 < c < 2$时，有$D > T^2/4$和$T < 0$，所以线性化是稳定焦点。当$c = \frac12$时，特征值为$-\frac14 \pm i\frac{\sqrt{15}}{4}$。在$(\pi, 0)$处，矩阵为$\begin{pmatrix} 0 & 1 \\ 1 & -c \end{pmatrix}$，其$D = -1 < 0$；对一切$c$，它都是鞍点，特征值为$\frac12 \big( -c \pm \sqrt{c^2 + 4} \big)$。这些就是@fig:lzn-opening的中间和右侧两个面板。
:::

::: example ex:lzn-competition-linear (竞争物种，线性化)
对@eq:lzn-competition，
$$ D\mathbf{f}(x, y) = \begin{pmatrix} 3 - 2x - 2y & -2x \\ -y & 2 - x - 2y \end{pmatrix} . $$
在$(0, 0)$处，矩阵为$\operatorname{diag}(3, 2)$，是不稳定节点。在$(3, 0)$处，矩阵为$\begin{pmatrix} -3 & -6 \\ 0 & -1 \end{pmatrix}$，特征值为$-3$和$-1$，是稳定节点。在$(0, 2)$处，矩阵为$\begin{pmatrix} -1 & 0 \\ -2 & -2 \end{pmatrix}$，特征值为$-1$和$-2$，仍是稳定节点。在$(1, 1)$处，矩阵为$\begin{pmatrix} -1 & -2 \\ -1 & -1 \end{pmatrix}$，其$D = -1$，是鞍点，特征值为$-1 \pm \sqrt2$。这些类型与@fig:lzn-competition一致。
:::

对于 SIR 模型，映射$(S, I) \mapsto (-\beta S I, \beta S I - \gamma I)$在平衡点$(S_0, 0)$处的雅可比矩阵为
$$ \begin{pmatrix} 0 & -\beta S_0 \\ 0 & \beta S_0 - \gamma \end{pmatrix} , $$
它的特征值为$0$和$\beta S_0 - \gamma$。特征值$0$对应平衡线的方向。另一个特征值恰好当$S_0 > \rho$时为正。当特征值为$0$时，这种线性化不属于@thm:lsys-classification的四种类型，本章的定理不涵盖这种情况。

## 映射的导数

流$\varphi_t$的映射@eq:lzn-system属于$C^1$类，其导数$D\varphi_t(\boldsymbol{\xi})$沿经过$\boldsymbol{\xi}$的解满足变分方程（见@thm:dep-differentiable）。在平衡点处，这个解是常数，变分方程的系数也是常数。

::: proposition prop:lzn-flow-derivative (平衡点处流的导数)
设$\mathbf{p}$是@eq:lzn-system在$A = D\mathbf{f}(\mathbf{p})$下的平衡点。对每个$t \in \mathbb{R}$，时间$t$映射$\varphi_t$在$\mathbf{p}$的某个邻域上有定义，并且属于$C^1$类，且
$$ D\varphi_t(\mathbf{p}) = e^{tA} . $$
所以当$\mathbf{y} \to \mathbf{0}$时，对每个固定的$t$，都有$\varphi_t(\mathbf{p} + \mathbf{y}) = \mathbf{p} + e^{tA} \mathbf{y} + o(|\mathbf{y}|)$。
:::

::: proof
经过$\mathbf{p}$的解是常数，对所有$t$都有定义，所以$(t, \mathbf{p})$在流的定义域$\Omega$内。由@prop:dep-flow-continuous，这个定义域是开集；由@thm:dep-differentiable，流在其上属于$C^1$类。所以$\varphi_t$在$\mathbf{p}$的某个邻域上有定义，并且属于$C^1$类。由同一定理，$X(t) = D\varphi_t(\mathbf{p})$沿$t \mapsto \varphi_t(\mathbf{p}) = \mathbf{p}$满足变分方程@eq:dep-variational，即满足$X' = D\mathbf{f}(\mathbf{p}) X = A X$，初值为$X(0) = I$。由@thm:lsys-exp-solution，这个线性系统的解是$X(t) = e^{tA}$。最后这一陈述正是导数的定义。
:::

因此，在一阶近似下，$\mathbf{p}$附近的流就是其线性化系统的流。@fig:lzn-zoom显示了这在阻尼摆的鞍点$(\pi, 0)$处的含义。在较大的视窗中，趋近于鞍点或从鞍点出发的点所连成的曲线会偏离特征向量线。在越来越小的视窗中，非线性相图越来越像@fig:lzn-opening中的线性鞍点。

::: figure fig:lzn-zoom {fig=n4-lzn-zoom width=1.0}
阻尼摆@eq:lzn-pendulum，取$c = \frac12$，在鞍点$(\pi, 0)$附近。用坐标$(x_1 - \pi, x_2)$，在半径分别为$3$、$0.6$和$0.1$的三个视窗中。加粗的曲线是趋近鞍点（实线）和离开鞍点（虚线）的轨道。浅色的虚线是线性化的特征向量线。在最小的视窗中，两幅图已无法区分。
:::

命题是对单个$t$的陈述。误差$o(|\mathbf{y}|)$依赖于$t$；对鞍点来说，它随$t$增大，因为$e^{tA}$本身也在增大。所以，该命题本身并不能说明解在$t \to \infty$时去向何方。为此，我们需要同时对所有$t \ge 0$都成立的估计。下一节在$A$的所有特征值实部为负时给出这些估计。

::: check chk:lzn-linearization
1. 求$x' = \sin x + y$、$y' = x y - y$在原点处的线性化。
2. 对于$c = 3$的摆，它在$(0, 0)$处的线性化属于哪种类型？
3. 对于$x' = -x$、$y' = y + x^2$，用@prop:lzn-flow-derivative计算$D\varphi_t(\mathbf{0})$。
:::
