---
title: 微分方程组
---

马尔可夫链一步一步地变化。许多过程是连续变化的：两种化学物质相互转化时的量、弹簧上重物的位置和速度、接近平衡时捕食者与猎物的数量。支配这些过程的规律给出了各量的变化率。对于微小变化，变化率与各量呈线性关系。这样就得到微分方程组 $\mathbf{x}' = A\mathbf{x}$。本节用 $A$ 的特征向量来解它，正如 @sec:recurrences 用同样的方法解 $\mathbf{u}_{k+1} = A\mathbf{u}_k$ 一样。

本节和下一节会用到一些微积分知识。如果你还没学过导数，可以先看其中的陈述和图示，以后再回头看证明。我们会用到关于实变量$t$的函数$f$的导数$f'$的以下事实：

- 导数是线性的：对任意数$a, b$，有 $(af + bg)' = af' + bg'$；
- 乘积法则 $(fg)' = f'g + fg'$；
- $(e^{at})' = ae^{at}$，$(\cos bt)' = -b\sin bt$和$(\sin bt)' = b\cos bt$；
- 如果函数在区间的每一点都有 $f' = 0$，那么它在该区间上是常数。

## 一个方程

方程$x' = ax$说明，$x$按与其大小成正比的速率增长，就像按固定利率增长的存款，或不受限制增长的种群。由第三条事实可知，对任意数$c$，函数$x(t) = ce^{at}$都是它的解。除此之外没有别的解。

::: proposition prop:dyn-scalar (方程 $x' = ax$)
设$a$和$x_0$是实数。在$\mathbb{R}$上满足$x' = ax$和$x(0) = x_0$的函数$x$只有一个，它就是$x(t) = x_0e^{at}$。
:::

::: proof
函数 $x_0e^{at}$ 是一个解。设 $x$ 是任意一个解，令 $y(t) = e^{-at}x(t)$。由乘积法则，$y' = -ae^{-at}x + e^{-at}x' = -ae^{-at}x + e^{-at}ax = 0$。所以 $y$ 是常数，且 $y(t) = y(0) = x_0$。于是 $x(t) = e^{at}y(t) = x_0e^{at}$。
:::

::: lean prop:dyn-scalar
:::

当 $a > 0$ 时，解增长；当 $a < 0$ 时，解衰减至0；当 $a = 0$ 时，解保持不变。$a$ 的符号决定长期行为。对于方程组，$A$ 的特征值起 $a$ 的作用。

## 方程组

向量函数 $\mathbf{x}(t) = (x_1(t), \dots, x_n(t))$ 的导数 $\mathbf{x}'(t) = (x_1'(t), \dots, x_n'(t))$ 是逐项求出的。对于常数矩阵 $A$，$A\mathbf{x}$ 的第 $i$ 个分量是 $\sum_j a_{ij}x_j$，它的导数是 $\sum_j a_{ij}x_j'$，所以 $(A\mathbf{x})' = A\mathbf{x}'$。常系数的[线性微分方程组]{.idx}为
$$ \mathbf{x}' = A\mathbf{x}, \qquad \mathbf{x}(0) = \mathbf{x}_0 , $$ {#eq:dyn-system}
其中 $A$ 是 $n \times n$ 实矩阵，$\mathbf{x}_0$ 是初始向量。解是一个向量函数，它对所有 $t$ 都满足这两个方程。

如果 $\mathbf{x}$ 和 $\mathbf{y}$ 都是 $\mathbf{x}' = A\mathbf{x}$ 的解，那么 $a\mathbf{x} + b\mathbf{y}$ 也是，因为 $(a\mathbf{x} + b\mathbf{y})' = aA\mathbf{x} + bA\mathbf{y} = A(a\mathbf{x} + b\mathbf{y})$。所以所有解构成一个子空间，它是向量函数空间的一部分。最简单的解来自特征向量。

::: proposition prop:dyn-eigen-solution (由特征向量得到的解)
若$A\mathbf{v} = \lambda\mathbf{v}$，则$\mathbf{x}(t) = e^{\lambda t}\mathbf{v}$解$\mathbf{x}' = A\mathbf{x}$，满足$\mathbf{x}(0) = \mathbf{v}$。
:::

::: proof
$\mathbf{x}$的每一项是$v_ie^{\lambda t}$，其导数为$\lambda v_ie^{\lambda t}$。所以$\mathbf{x}'(t) = \lambda e^{\lambda t}\mathbf{v} = e^{\lambda t}A\mathbf{v} = A\mathbf{x}(t)$。
:::

解 $e^{\lambda t}\mathbf{v}$ 始终在 $\mathbf{v}$ 所在的直线上，当 $\lambda > 0$ 时沿直线向外移动，当 $\lambda < 0$ 时沿直线向内移动。这是 @fig:dynamics-opening 中沿直线运动的解。有了特征向量基，就可以把这些解组合起来，满足不同的初始条件。

::: proposition prop:dyn-diagonalizable (用特征向量求解 $\mathbf{x}' = A\mathbf{x}$)
设 $A$ 有一组特征向量 $\mathbf{v}_1, \dots, \mathbf{v}_n$，对应的特征值为 $\lambda_1, \dots, \lambda_n$，并写成 $\mathbf{x}_0 = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$。那么 @eq:dyn-system 的唯一解是
$$ \mathbf{x}(t) = c_1e^{\lambda_1 t}\mathbf{v}_1 + c_2e^{\lambda_2 t}\mathbf{v}_2 + \dots + c_ne^{\lambda_n t}\mathbf{v}_n . $$ {#eq:dyn-solution}
:::

::: proof
由 @prop:dyn-eigen-solution 和线性性质可知，@eq:dyn-solution 是一个解，并且在 $t = 0$ 时它等于 $\sum c_i\mathbf{v}_i = \mathbf{x}_0$。为了证明唯一性，设 $P = [\mathbf{v}_1 \cdots \mathbf{v}_n]$ 和 $D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$，使 $A = PDP^{-1}$。设 $\mathbf{x}$ 是任意一个解，令 $\mathbf{y} = P^{-1}\mathbf{x}$。则 $\mathbf{y}' = P^{-1}\mathbf{x}' = P^{-1}PDP^{-1}\mathbf{x} = D\mathbf{y}$。这个方程组说明：对每个 $i$，都有 $y_i' = \lambda_iy_i$，而且 $y_i(0) = c_i$，因为 $\mathbf{y}(0) = P^{-1}\mathbf{x}_0 = (c_1, \dots, c_n)$。由 @prop:dyn-scalar 得 $y_i(t) = c_ie^{\lambda_i t}$。因此 $\mathbf{x} = P\mathbf{y}$ 就是 @eq:dyn-solution。
:::

变量替换 $\mathbf{y} = P^{-1}\mathbf{x}$ 再次体现了 @sec:diagonalization 中的思想：在特征向量基下，方程组分解为 $n$ 个独立的方程，每个坐标一个。比较 @eq:dyn-solution 和 @eq:eig-recurrence：按步计算时的幂 $\lambda^k$ 变成了连续变化时的指数函数 $e^{\lambda t}$。

::: example ex:dyn-saddle (一个鞍点)
设 $A = \begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$ 是 @fig:dynamics-opening 中的矩阵。它的迹是2，行列式是 $-3$，所以特征值是3和 $-1$，对应的特征向量是 $(1, 2)$ 和 $(1, -2)$。取 $\mathbf{x}_0 = (1, 0) = \tfrac12(1, 2) + \tfrac12(1, -2)$，
$$ \mathbf{x}(t) = \frac{e^{3t}}{2}\begin{bmatrix} 1 \\ 2 \end{bmatrix} + \frac{e^{-t}}{2}\begin{bmatrix} 1 \\ -2 \end{bmatrix} = \begin{bmatrix} (e^{3t} + e^{-t})/2 \\ e^{3t} - e^{-t} \end{bmatrix} . $$
检验：$x_1' = (3e^{3t} - e^{-t})/2$，且 $x_1 + x_2 = (3e^{3t} - e^{-t})/2$。当 $t$ 很大时，第一项占优，$\mathbf{x}(t)$ 沿着 $(1, 2)$ 所在直线向外趋于无穷。当 $t$ 是绝对值很大的负数时，第二项占优，解沿着 $(1, -2)$ 所在直线向内趋近。
:::

二阶微分方程可以写成一个一阶方程组。阻尼弹簧的方程$y'' + 3y' + 2y = 0$可写成关于$\mathbf{x} = (y, y')$和$A = \begin{bmatrix} 0 & 1 \\ -2 & -3 \end{bmatrix}$的方程组$\mathbf{x}' = A\mathbf{x}$，因为$(y)' = y'$和$(y')' = -2y - 3y'$。特征值是$\lambda^2 + 3\lambda + 2$的根，即$-1$和$-2$，所以$y(t) = c_1e^{-t} + c_2e^{-2t}$。

## 复特征值：实矩阵若没有实特征向量（只有一个复特征值），对这类矩阵，只有使用复数（即矩阵只有一个复特征值）……（本条为小标题）

实矩阵若有复特征值，就没有实特征向量；用@eq:dyn-solution求出的解会用到复数。对$2 \times 2$矩阵，我们仍可只用实数来求解。由@prop:eig-real-form可知，实$2 \times 2$矩阵若特征值为$a \pm bi$（其中$b \ne 0$），则可写成$A = PCP^{-1}$，其中
$$ C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix} . $$
像前面一样，令$\mathbf{y} = P^{-1}\mathbf{x}$，于是$\mathbf{y}' = C\mathbf{y}$。

::: proposition prop:dyn-rotation (旋转-缩放系统)
令$C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$。函数
$$ \mathbf{y}(t) = e^{at}\begin{bmatrix} \cos bt & -\sin bt \\ \sin bt & \cos bt \end{bmatrix}\mathbf{y}_0 $$
满足$\mathbf{y}' = C\mathbf{y}$，并且$\mathbf{y}(0) = \mathbf{y}_0$。
:::

::: proof
记旋转矩阵为$R(t)$，并记$J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$，于是$C = aI + bJ$。$R(t)$的导数逐项求导可得$b\begin{bmatrix} -\sin bt & -\cos bt \\ \cos bt & -\sin bt \end{bmatrix} = bJR(t)$。由乘积法则得$\mathbf{y}' = ae^{at}R(t)\mathbf{y}_0 + e^{at}bJR(t)\mathbf{y}_0 = (aI + bJ)\mathbf{y}$。
:::

解会以角速度$b$旋转，长度按因子$e^{at}$改变。@sec:matrix-exponential说明它是唯一解。在坐标$\mathbf{x} = P\mathbf{y}$下，$\mathbf{y}$中的圆变成椭圆，$\mathbf{x}$中的曲线则是椭圆或螺线。

## 相图

一个$2 \times 2$系统的相图，是把许多解$\mathbf{x}(t)$画成平面上的曲线，并在曲线上画出箭头，表示$t$增大的方向。曲线永不相交，因为每个点恰好是一条解曲线的起点。特征值决定相图的类型，@fig:phase-gallery给出了四种主要类型。

1. 鞍点有实特征值$\lambda_1 < 0 < \lambda_2$。解沿特征值$\lambda_1$的特征线趋近原点，沿特征值$\lambda_2$的特征线离开原点，如图@ex:dyn-saddle所示。只有位于第一条特征线上的解会趋于$\mathbf{0}$。
2. 节点有同号的实特征值。若两者均为负，则每条解都趋于$\mathbf{0}$；靠近$\mathbf{0}$时，它沿较小特征值的特征线运动，这条线对应较慢的运动。若两者均为正，则解远离$\mathbf{0}$。
3. 螺旋点有复特征值$a \pm bi$，其中$a \ne 0$且$b \ne 0$。解绕着$\mathbf{0}$旋转：若$a < 0$，就向内移动；若$a > 0$，就向外移动。
4. 中心有特征值$\pm bi$，其中$b \ne 0$。解是闭合的椭圆，每个椭圆在时间$2\pi/b$后回到起点。

::: figure fig:phase-gallery {fig=a1-phase-gallery width=1}
四种相图，特征线用强调色标出。（a）鞍点，$\begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$，特征值为 3 和$-1$。（b）节点，$\begin{bmatrix} -2 & 1 \\ 1 & -2 \end{bmatrix}$，特征值为$-1$和$-3$；解沿慢特征线$-1$趋近原点。（c）螺旋点，$\begin{bmatrix} -1 & -4 \\ 1 & -1 \end{bmatrix}$，特征值为$-1 \pm 2i$。（d）中心，$\begin{bmatrix} 0 & 1 \\ -4 & 0 \end{bmatrix}$，特征值为$\pm 2i$。
:::

手绘相图时，先由迹和行列式求出特征值。若特征值为实数，就画出特征线：该特征值$\mathbf{0}$时箭头向外，为负时箭头向内。然后用曲线填满平面：远处的曲线顺着较快的特征线，近处的曲线顺着较慢的特征线。若特征值为复数，就从一个箭头判断旋转方向：在$\mathbf{x} = (1, 0)$处，速度是$A$的第一列。对相图@fig:phase-gallery中的螺旋点，它是$(-1, 1)$，方向向上，所以旋转是逆时针的。

::: example ex:dyn-not-linear (不是线性系统)
方程$x' = x^2$不是线性的：一个解的 2 倍不是解。满足$x(0) = 1$的解是$x(t) = 1/(1 - t)$，它在$t = 1$处趋于无穷大。线性系统的任何解都不会这样：由@eq:dyn-solution可知，每个解对一切$t$都有定义。系统$\mathbf{x}' = A\mathbf{x} + \mathbf{b}$（其中$\mathbf{b} \ne \mathbf{0}$为常向量）也不是线性的，但如果$A$可逆，在新变量$\mathbf{x} - \mathbf{x}^*$（其中$A\mathbf{x}^* = -\mathbf{b}$）下它就变成线性系统了。
:::

::: pitfall pit:dyn-signs (正负，而非大小)
对$\mathbf{x}' = A\mathbf{x}$，决定增长还是衰减的是特征值的符号，而不是其大小：$e^{-0.1t}$衰减，$e^{0.1t}$增长。对$\mathbf{u}_{k+1} = A\mathbf{u}_k$，起作用的则是其大小：$0.9^k$衰减，$(-1.1)^k$增长。不要把这两条规则弄混。
:::

::: check chk:dyn-odes
1. 解$\mathbf{x}' = \begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix}\mathbf{x}$，满足$\mathbf{x}(0) = (3, 4)$。
2. 矩阵$A$的特征值为$-2$和$-5$。系统$\mathbf{x}' = A\mathbf{x}$的相图是什么类型？解沿哪条特征线趋近$\mathbf{0}$？
3. 把$y'' + y = 0$写成系统$\mathbf{x}' = A\mathbf{x}$。它的相图是什么类型？
:::
