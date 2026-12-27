---
title: 局部可逆性
---

我们从线性映射开始，其结论是完整的。设$T \colon \mathbb{R}^n \to \mathbb{R}^n$为线性映射，其矩阵为$A$。根据A1中的可逆矩阵定理（@thm:invertible-matrix），下列陈述等价：$T$是一对一的，$T$是满射的，$A$是可逆的，$\det A \ne 0$。则其逆映射是线性的，其矩阵为$A^{-1}$。一个仿射映射$\mathbf{x} \mapsto \mathbf{c} + A\mathbf{x}$在相同条件下是可逆的，其逆映射为$\mathbf{y} \mapsto A^{-1}(\mathbf{y} - \mathbf{c})$。

对于线性映射，这一条件是全局性的：如果$A$可逆，则$T$是整个空间$\mathbb{R}^n$到自身的双射。仅在某一点可微的映射，在该点附近近似于一个线性映射，我们只能期望在该点附近存在反函数。本节为这种局部反函数命名，并找出它所需要的条件。

## 微分同胚

一个可微映射的逆不一定可微。函数$x \mapsto x^3$是$\mathbb{R}$到$\mathbb{R}$的双射，其逆函数$y \mapsto y^{1/3}$在$0$处不可导。我们希望得到与原映射一样良好的逆。

::: definition def:local-diffeomorphism (局部微分同胚)
设$V$和$W$是$\mathbb{R}^n$的开集。映射$\mathbf{f} \colon V \to W$是$V$到$W$的微分同胚，当且仅当$\mathbf{f}$是双射，$\mathbf{f}$属于$C^1$类，且逆映射$\mathbf{f}^{-1} \colon W \to V$属于$C^1$类。

设$U \subseteq \mathbb{R}^n$为开集，设$\mathbf{f} \colon U \to \mathbb{R}^n$属于$C^1$类，且$\mathbf{a} \in U$。映射$\mathbf{f}$在$\mathbf{a}$处是**局部微分同胚**，当存在开集$V \subseteq U$和$W$，使得$\mathbf{a} \in V$且$\mathbf{f}(\mathbf{a}) \in W$，并且$\mathbf{f}$在$V$上的限制是$V$到$W$的微分同胚。
:::

::: lean def:local-diffeomorphism
:::

$\mathbf{f}$限制在$V$上的逆，是$\mathbf{f}$在$\mathbf{a}$附近的局部逆。一个可逆的仿射映射$\mathbb{R}^n$是$\mathbb{R}^n$到自身的微分同胚，因为该映射及其逆的雅可比矩阵都是常矩阵。函数$x^3$是$C^1$类的双射，但它不是$\mathbb{R}$到$\mathbb{R}$的微分同胚，在$0$处也不是局部微分同胚。

## 链式法则的一个条件

如果$\mathbf{f}$有可微逆$\mathbf{g}$，则$\mathbf{g} \circ \mathbf{f}$是恒等式，链式法则将此转化为雅可比矩阵的方程。这是N1（@thm:inverse-derivative）的规则$(f^{-1})'(f(a)) = 1/f'(a)$，现以矩阵形式表达。

::: proposition prop:inverse-derivative-rn (反函数的导数)
设$V$和$W$是$\mathbb{R}^n$的开集，设$\mathbf{f} \colon V \to W$是具有逆映射$\mathbf{g} \colon W \to V$的双射。设$\mathbf{a} \in V$和$\mathbf{b} = \mathbf{f}(\mathbf{a})$。若$\mathbf{f}$在$\mathbf{a}$可微，且$\mathbf{g}$在$\mathbf{b}$可微，则矩阵$D\mathbf{f}(\mathbf{a})$可逆，且
$$ D\mathbf{g}(\mathbf{b}) = D\mathbf{f}(\mathbf{a})^{-1} . $$ {#eq:inv-inverse-derivative}
:::

::: proof
对于$V$中的一切$\mathbf{x}$，都有$\mathbf{g}(\mathbf{f}(\mathbf{x})) = \mathbf{x}$。映射$\mathbf{f}$在$\mathbf{a}$处可微，且$\mathbf{g}$在$\mathbf{f}(\mathbf{a})$处可微，因此链式法则（@thm:chain-rule-rn）给出$D\mathbf{g}(\mathbf{b}) \, D\mathbf{f}(\mathbf{a}) = I$，这是恒等映射的雅可比矩阵。同样地，对$W$上的$\mathbf{f}(\mathbf{g}(\mathbf{y})) = \mathbf{y}$有$D\mathbf{f}(\mathbf{a}) \, D\mathbf{g}(\mathbf{b}) = I$。所以这两个方阵互为逆矩阵。
:::

::: lean prop:inverse-derivative-rn
:::

因此，一个映射只有在$\det D\mathbf{f}(\mathbf{a}) \ne 0$时，才可能在$\mathbf{a}$附近有可微的局部反函数。这个行列式就是第五章的雅可比行列式。对于$x^3$，在$0$处导数为$0$，所以反函数在$0$处不可能可微。该命题并没有说这个条件是充分的。@sec:inv-inverse的反函数定理指出，对于属于$C^1$类的映射，这个条件是充分的。

## 平面上的例子

接下来的例子说明了行列式能告诉我们什么，以及它不能告诉我们什么。

::: example ex:inv-square-map (平方映射)
设$\mathbf{f}(x, y) = (x^2 - y^2, \ 2xy)$。由$z = x + iy$，这是映射$z \mapsto z^2$，因为$(x + iy)^2 = x^2 - y^2 + 2ixy$。它的雅可比矩阵和行列式是
$$ D\mathbf{f}(x, y) = \begin{bmatrix} 2x & -2y \\ 2y & 2x \end{bmatrix}, \qquad \det D\mathbf{f}(x, y) = 4(x^2 + y^2) . $$
行列式只在原点处为零。在每一点都不在原点的点附近，@fig:inv-local-inverse表明存在局部反函数。$\mathbf{a} = (1, 0.5)$周围的小正方形$V$一一地映到$\mathbf{f}(\mathbf{a}) = (0.75, 1)$周围的弯曲区域$W$。但$\mathbf{f}(-x, -y) = \mathbf{f}(x, y)$，所以正方形$-V$也映到同一区域$W$。映射$\mathbf{f}$在平面上不是一一的，也没有全局反函数。它在$(0.75, 1)$附近有两个局部反函数，即复数的两个平方根。
:::

::: figure fig:inv-local-inverse {fig=n2-local-inverse width=0.95}
平方映射$\mathbf{f}(x, y) = (x^2 - y^2, 2xy)$。(a) $\mathbf{a} = (1, 0.5)$周围的小正方形$V$，以及相反的小正方形$-V$。(b) 这个映射把两者各自一一地映到同一个弯曲区域$W$，该区域围绕$\mathbf{f}(\mathbf{a}) = (0.75, 1)$。所以$\mathbf{f}$在$\mathbf{a}$附近有局部反函数，但在平面上没有反函数。
:::

第5章的极坐标映射$\mathbf{P}(r, \theta) = (r\cos\theta, r\sin\theta)$（@def:polar-map）情形相同。它的雅可比行列式为$r > 0$，但$\mathbf{P}(r, \theta + 2\pi) = \mathbf{P}(r, \theta)$，所以它不是一一的。

::: example ex:inv-fold (对折)
设$\mathbf{f}(x, y) = (x^2, y)$。它的雅可比行列式为$2x$，在直线$x = 0$上为零。在$x > 0$的点附近，映射有局部反函数$(u, v) \mapsto (\sqrt{u}, v)$；在$x < 0$的点附近，它有局部反函数$(u, v) \mapsto (-\sqrt{u}, v)$。在直线上的点$(0, b)$附近，没有局部反函数：以$(0, b)$为中心的每个圆盘，都包含两个点$(\pm t, b)$（$t > 0$很小时），而$\mathbf{f}$把这两个点都映到$(t^2, b)$。图@fig:inv-fold-map展示了$\mathbf{f}$如何把平面沿直线$x = 0$折到半平面$u \ge 0$。
:::

::: figure fig:inv-fold-map {fig=n2-fold-map width=0.9}
对折$\mathbf{f}(x, y) = (x^2, y)$。(a) 平面，其中直线$x = 0$（虚线）上$\det D\mathbf{f} = 2x$为零。(b) 像是半平面$u \ge 0$。直线$x = \pm\tfrac12$都映到直线$u = \tfrac14$，直线$x = \pm 1$都映到$u = 1$，直线$x = 0$映到边$u = 0$。
:::

行列式为零并不总是意味着没有局部反函数。映射$(x, y) \mapsto (x^3, y)$是平面到自身的双射，其反函数$(u, v) \mapsto (u^{1/3}, v)$连续，但它的雅可比行列式$3x^2$在直线$x = 0$上为零。由@prop:inverse-derivative-rn，反函数在这条直线的点处不可微。

::: pitfall pit:inv-local-global
每一点处雅可比行列式都非零，也不使映射成为一一的。去掉原点的平方映射、极坐标映射以及@exr:inv-exp-map中的映射$(x, y) \mapsto (e^x \cos y, e^x \sin y)$，在定义域内每一点都是局部微分同胚，但都不是一一的。行列式给出的是局部信息。要证明映射在较大集合上是一一的，需要别的论证，例如计算反函数，或用@exr:inv-global-lipschitz的凸性论证。在一元情形下，情况不同，正如@exr:inv-one-variable所示。
:::

::: check chk:inv-local
1. 求映射$\mathbf{f}(x, y) = (x + y, \ xy)$的雅可比行列式为零的点。证明$\mathbf{f}(x, y) = \mathbf{f}(y, x)$，并说明为什么$\mathbf{f}$在直线$y = x$上任一点附近没有局部反函数。
2. 映射$\mathbf{f}$是$V$到$W$的双射，它在$\mathbf{a}$处可微，且$D\mathbf{f}(\mathbf{a}) = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$。它的反函数$\mathbf{g}$在$\mathbf{f}(\mathbf{a})$处可微。求$D\mathbf{g}(\mathbf{f}(\mathbf{a}))$。
:::
