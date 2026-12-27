---
title: 一般的隐函数定理
---

含$m$个方程、$n$个未知数且满足$m < n$的方程组，通常有$n - m$个未知数保持自由，并确定其余$m$个。对于线性方程组$A\mathbf{u} + B\mathbf{w} = \mathbf{c}$，其中$\mathbf{u}$在$\mathbb{R}^{n-m}$中，$\mathbf{w}$在$\mathbb{R}^m$中，且$m \times m$矩阵$B$可逆，这一点是精确的：对每个$\mathbf{u}$，恰有一个$\mathbf{w}$，即$\mathbf{w} = B^{-1}(\mathbf{c} - A\mathbf{u})$。隐函数定理说明，当非线性方程组雅可比矩阵中的分块$B$可逆时，它在某一点附近的表现方式与此相同。

## 符号说明

设$U \subseteq \mathbb{R}^n$为开集，且设$\mathbf{F} \colon U \to \mathbb{R}^m$满足$1 \le m < n$。我们将$\mathbb{R}^n$中的每一个点分解为$\mathbf{x} = (\mathbf{u}, \mathbf{w})$，其中前$n - m$个坐标属于$\mathbf{u}$，后$m$个坐标属于$\mathbf{w}$。函数$\mathbf{F}$在一点处的雅可比矩阵以相同方式分解为两个块。
$$ D\mathbf{F}(\mathbf{x}) = \begin{bmatrix} A(\mathbf{x}) & B(\mathbf{x}) \end{bmatrix} , $$
其中，$A(\mathbf{x})$ 是 $\mathbf{u}$ 对坐标变量的偏导数构成的 $m \times (n - m)$ 矩阵，$B(\mathbf{x})$ 是 $\mathbf{w}$ 对坐标变量的偏导数构成的 $m \times m$ 矩阵。对于 $m = 1$ 和 $n = 2$，$A = F_x$ 和 $B = F_y$，条件 $B \ne 0$ 是条件 $F_y \ne 0$ 对 @thm:implicit-function-two-variables 的条件。

## 定理

::: theorem thm:implicit-function (隐函数定理)
设$U \subseteq \mathbb{R}^n$为开集，设$\mathbf{F} \colon U \to \mathbb{R}^m$为$C^1$类映射且满足$1 \le m < n$，设$\mathbf{a} = (\mathbf{b}, \mathbf{a}_2)$是$U$中的一点，并设$\mathbf{c} = \mathbf{F}(\mathbf{a})$。按上面的方式写出$D\mathbf{F}(\mathbf{a}) = \begin{bmatrix} A & B \end{bmatrix}$，并假设$m \times m$矩阵$B$可逆。则存在$\mathbb{R}^{n-m}$的开集$V$满足$\mathbf{b} \in V$，存在开集$W \subseteq U$满足$\mathbf{a} \in W$，以及$C^1$类映射$\boldsymbol{\varphi} \colon V \to \mathbb{R}^m$满足$\boldsymbol{\varphi}(\mathbf{b}) = \mathbf{a}_2$，使得
$$ \{ \mathbf{x} \in W : \mathbf{F}(\mathbf{x}) = \mathbf{c} \} = \{ (\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) : \mathbf{u} \in V \} . $$ {#eq:inv-implicit-graph}
对于$V$中的每个$\mathbf{u}$，块$B(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u}))$可逆，且
$$ D\boldsymbol{\varphi}(\mathbf{u}) = -B\big(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})\big)^{-1} A\big(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})\big) , \qquad \text{in particular} \qquad D\boldsymbol{\varphi}(\mathbf{b}) = -B^{-1} A . $$ {#eq:inv-implicit-jacobian}
如果$\mathbf{F}$属于$C^k$类，则$\boldsymbol{\varphi}$属于$C^k$类。
:::

::: lean thm:implicit-function
:::

证明的思路是向系统中加入$n - m$个方程，使其方程个数等于未知数个数，然后使用反函数定理。所增加的方程说明$\mathbf{u}$保持不变。

::: proof
定义$\mathbf{G} \colon U \to \mathbb{R}^n$为$\mathbf{G}(\mathbf{u}, \mathbf{w}) = \big(\mathbf{u}, \mathbf{F}(\mathbf{u}, \mathbf{w})\big)$。它属于$C^1$类，其雅可比矩阵具有块矩阵形式
$$ D\mathbf{G}(\mathbf{x}) = \begin{bmatrix} I & 0 \\ A(\mathbf{x}) & B(\mathbf{x}) \end{bmatrix} , $$
在左上角有$(n - m) \times (n - m)$单位矩阵$I$。

矩阵$D\mathbf{G}(\mathbf{x})$可逆当且仅当$B(\mathbf{x})$可逆。我们有$D\mathbf{G}(\mathbf{x})(\mathbf{p}, \mathbf{q}) = \big(\mathbf{p}, A(\mathbf{x})\mathbf{p} + B(\mathbf{x})\mathbf{q}\big)$。若$B(\mathbf{x})$可逆且此式为零，则$\mathbf{p} = \mathbf{0}$，因此$B(\mathbf{x})\mathbf{q} = \mathbf{0}$和$\mathbf{q} = \mathbf{0}$。若$B(\mathbf{x})\mathbf{q} = \mathbf{0}$满足$\mathbf{q} \ne \mathbf{0}$，则$D\mathbf{G}(\mathbf{x})(\mathbf{0}, \mathbf{q}) = \mathbf{0}$。在两种情况下，@thm:invertible-matrix都得出该结论。

*局部逆。* 在$\mathbf{a}$处块$B$可逆，所以$D\mathbf{G}(\mathbf{a})$可逆。由反函数定理（@thm:inverse-function），存在开集$W \subseteq U$满足$\mathbf{a} \in W$，以及$\mathbb{R}^n$中的开集$W'$满足$\mathbf{G}(\mathbf{a}) = (\mathbf{b}, \mathbf{c}) \in W'$，使得$\mathbf{G}$把$W$一一映射到$W'$上。逆映射$\mathbf{H} \colon W' \to W$是$C^1$类的。映射$\mathbf{G}$不改变前$n - m$个坐标，所以$\mathbf{H}$也不改变：若$\mathbf{H}(\mathbf{v}, \mathbf{z}) = (\mathbf{u}, \mathbf{w})$，则$(\mathbf{v}, \mathbf{z}) = \mathbf{G}(\mathbf{u}, \mathbf{w}) = (\mathbf{u}, \mathbf{F}(\mathbf{u}, \mathbf{w}))$，所以$\mathbf{u} = \mathbf{v}$。因此，对于一个$C^1$类映射$\mathbf{h} \colon W' \to \mathbb{R}^m$，$\mathbf{H}(\mathbf{v}, \mathbf{z}) = (\mathbf{v}, \mathbf{h}(\mathbf{v}, \mathbf{z}))$的后$m$个分量是$\mathbf{H}$。

*隐函数。* 设$V = \{\mathbf{u} \in \mathbb{R}^{n-m} : (\mathbf{u}, \mathbf{c}) \in W'\}$。它是连续映射$\mathbf{u} \mapsto (\mathbf{u}, \mathbf{c})$下开集$W'$的原像，所以是开集（@prop:top-preimages），并且包含$\mathbf{b}$。对于$V$中的$\mathbf{u}$，令$\boldsymbol{\varphi}(\mathbf{u}) = \mathbf{h}(\mathbf{u}, \mathbf{c})$。由链式法则，它是$C^1$类的，并且$\boldsymbol{\varphi}(\mathbf{b}) = \mathbf{a}_2$，因为$\mathbf{H}(\mathbf{b}, \mathbf{c}) = \mathbf{a}$。

@eq:inv-implicit-graph中的两个集合相同。设$\mathbf{u} \in V$。则$(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = \mathbf{H}(\mathbf{u}, \mathbf{c})$在$W$中，且$\mathbf{G}(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = (\mathbf{u}, \mathbf{c})$，所以$\mathbf{F}(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = \mathbf{c}$。反之，设$\mathbf{x} = (\mathbf{u}, \mathbf{w})$在$W$中满足$\mathbf{F}(\mathbf{x}) = \mathbf{c}$。则$\mathbf{G}(\mathbf{x}) = (\mathbf{u}, \mathbf{c})$在$\mathbf{G}(W) = W'$中，所以$\mathbf{u} \in V$，且$\mathbf{x} = \mathbf{H}(\mathbf{u}, \mathbf{c}) = (\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u}))$。

*导数。* 对$V$中的$\mathbf{u}$，点$\mathbf{x} = (\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u}))$位于$W$中，其中$\mathbf{G}$有可微的逆映射$\mathbf{H}$。由@prop:inverse-derivative-rn，$D\mathbf{G}(\mathbf{x})$可逆，所以$B(\mathbf{x})$可逆。对恒等式$\mathbf{F}(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = \mathbf{c}$用链式法则求导（@thm:chain-rule-rn）。映射$\mathbf{u} \mapsto (\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u}))$的雅可比矩阵是$\begin{bmatrix} I \\ D\boldsymbol{\varphi}(\mathbf{u}) \end{bmatrix}$，所以
$$ A(\mathbf{x}) + B(\mathbf{x}) \, D\boldsymbol{\varphi}(\mathbf{u}) = 0 , $$
即得@eq:inv-implicit-jacobian。若$\mathbf{F}$是$C^k$类的，则$\mathbf{G}$也是，并且由@rem:inv-ck，$\mathbf{H}$和$\boldsymbol{\varphi}$也是。
:::

实际计算时不必求出$\boldsymbol{\varphi}$。你可以在$\mathbf{b}$处用@eq:inv-implicit-jacobian计算它的雅可比矩阵，或者等价地，对方程求导并解关于导数的线性方程组来计算。

定理解出最后$m$个变量。任意$m$个变量都可以，只要$D\mathbf{F}(\mathbf{a})$中属于它们的$m$列构成可逆矩阵：把变量重新编号，使它们排在最后。当$D\mathbf{F}(\mathbf{a})$的秩为$m$时，它有$m$个线性无关的列，定理适用于相应的变量。你能选哪$m$个变量取决于该点。

## 例子

::: example ex:inv-sphere-plane (空间中的一个圆)
球面 $x^2 + y^2 + z^2 = 6$ 与平面 $x + y + z = 4$ 相交于一个圆，该圆经过点 $\mathbf{a} = (1, 2, 1)$。这里 $n = 3$ 和 $m = 2$，与
$$ \mathbf{F}(x, y, z) = \begin{bmatrix} x^2 + y^2 + z^2 - 6 \\ x + y + z - 4 \end{bmatrix}, \qquad D\mathbf{F}(\mathbf{a}) = \begin{bmatrix} 2 & 4 & 2 \\ 1 & 1 & 1 \end{bmatrix} . $$
为了用$x$表示$(y, z)$，取$\mathbf{u} = x$和$\mathbf{w} = (y, z)$：
$$ A = \begin{bmatrix} 2 \\ 1 \end{bmatrix}, \qquad B = \begin{bmatrix} 4 & 2 \\ 1 & 1 \end{bmatrix}, \qquad \det B = 2 . $$
由定理可知，在$\mathbf{a}$附近，圆是$C^1$映射$x \mapsto (\varphi_1(x), \varphi_2(x))$的图像，且
$$ \begin{bmatrix} \varphi_1'(1) \\ \varphi_2'(1) \end{bmatrix} = -B^{-1}A = -\frac12 \begin{bmatrix} 1 & -2 \\ -1 & 4 \end{bmatrix} \begin{bmatrix} 2 \\ 1 \end{bmatrix} = \begin{bmatrix} 0 \\ -1 \end{bmatrix} . $$
所以$y' = 0$和$z' = -1$在$\mathbf{a}$处，圆在该点的切向方向是$(1, 0, -1)$。对于$x = 1.1$，线性近似得到$(y, z) \approx (2, 0.9)$，精确值为$(1.9908, 0.9092)$。

能否用$y$表示$(x, z)$？由$x$和$z$的列构成的矩阵$\begin{bmatrix} 2 & 2 \\ 1 & 1 \end{bmatrix}$是奇异的，所以定理不适用。事实上，$y$在$\mathbf{a}$附近不能作为参数：$y = 2$是$y$在圆上的最大值。所以当$y$略小于$2$时，圆上在$\mathbf{a}$附近有两个点；当$y > 2$时，一个也没有。由$x$和$y$的列构成的矩阵$\begin{bmatrix} 2 & 4 \\ 1 & 1 \end{bmatrix}$，其行列式为$-2$，所以在$\mathbf{a}$附近也可以把$(x, y)$解成$z$的函数。
:::

::: example ex:inv-which-variables (解出合适的变量)
方程组
$$ x^2 - y^2 + uv = 1, \qquad 2xy + u - v = 0 $$
在$(x, y, u, v) = (1, 0, 0, 0)$处成立。左端表达式的雅可比矩阵，按顺序$(x, y, u, v)$排列为
$$ \begin{bmatrix} 2x & -2y & v & u \\ 2y & 2x & 1 & -1 \end{bmatrix} = \begin{bmatrix} 2 & 0 & 0 & 0 \\ 0 & 2 & 1 & -1 \end{bmatrix} \quad \text{at } (1, 0, 0, 0) . $$
由$(x, y)$的列构成的可逆矩阵是$2I$，所以在这点附近，方程组把$x$和$y$定义为$(u, v)$的$C^1$函数。记$A = \begin{bmatrix} 0 & 0 \\ 1 & -1 \end{bmatrix}$和$B = 2I$，
$$ D\boldsymbol{\varphi}(0, 0) = -\tfrac12 \begin{bmatrix} 0 & 0 \\ 1 & -1 \end{bmatrix}, \qquad \text{so} \qquad \frac{\partial x}{\partial u} = \frac{\partial x}{\partial v} = 0, \quad \frac{\partial y}{\partial u} = -\frac12, \quad \frac{\partial y}{\partial v} = \frac12 . $$
$(u, v)$的列构成矩阵$\begin{bmatrix} 0 & 0 \\ 1 & -1 \end{bmatrix}$，该矩阵是奇异的。因此，此时定理无法将$u$和$v$用$x$和$y$表示。$(x, u)$的列构成$\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$，因此可以将$x$和$u$用$y$和$v$表示。
:::

::: check chk:inv-implicit
1. 在原点处方程 $xyz + \sin(x + y + z) = 0$ 成立。证明在原点附近，它将 $z$ 表示为 $C^1$ 关于 $(x, y)$ 的 $\partial z/\partial x$ 函数，并求出 $\partial z/\partial y$ 在原点的值。
2. 一个$3$个方程、$5$个未知数的方程组，在解$\mathbf{a}$处的雅可比矩阵秩为$3$。在$\mathbf{a}$附近，可以自由选择几个未知数？其余多少个未知数是它们的函数？
:::
