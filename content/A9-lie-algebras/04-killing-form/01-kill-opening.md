---
title: 由迹定义的形式
---

## $\mathfrak{sl}_2$上的形式

在域$k$上的$\mathfrak{sl}_2$中，我们使用基$e = E_{12}$、$h = E_{11} - E_{22}$、$f = E_{21}$，满足$[h, e] = 2e$、$[h, f] = -2f$和$[e, f] = h$。在这个基下，按此顺序，$\operatorname{ad} x$的第$j$列给出$x$与第$j$个基向量的括号：
$$ \operatorname{ad} e = \begin{bmatrix} 0 & -2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}, \qquad \operatorname{ad} h = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{bmatrix}, \qquad \operatorname{ad} f = \begin{bmatrix} 0 & 0 & 0 \\ -1 & 0 & 0 \\ 0 & 2 & 0 \end{bmatrix} . $$
置入$\kappa(x, y) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y)$。迹是线性的且$\operatorname{tr}(ab) = \operatorname{tr}(ba)$，所以$\kappa$是一个对称双线性型。我们求得
$$ \operatorname{ad} e \operatorname{ad} f = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 0 \end{bmatrix}, \qquad (\operatorname{ad} h)^2 = \begin{bmatrix} 4 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 4 \end{bmatrix} . $$
所以$\kappa(e, f) = 4$和$\kappa(h, h) = 8$。乘积$(\operatorname{ad} e)^2$、$(\operatorname{ad} f)^2$、$\operatorname{ad} e \operatorname{ad} h$和$\operatorname{ad} h \operatorname{ad} f$的对角线上元素都为零，所以其余元素是$0$。$\kappa$的矩阵就是@fig:kill-opening的矩阵，其行列式为$-4 \cdot 8 \cdot 4 = -128$。

这些$2 \times 2$矩阵本身给出另一种形式，即$\operatorname{tr}(xy)$。它具有$\operatorname{tr}(ef) = 1$和$\operatorname{tr}(h^2) = 2$，在其基上的其他值为$0$。因此，在整个$\mathfrak{sl}_2$上成立$\kappa(x, y) = 4\operatorname{tr}(xy)$。

## 可解代数上的同一个形式

::: example ex:kill-b2 ($\mathfrak{b}_2$的形式)
设$\mathfrak{b}_2$在域$k$上的基为$E_{11}$、$E_{22}$、$E_{12}$。对于$x = x_{11}E_{11} + x_{22}E_{22} + x_{12}E_{12}$，
$$ [x, E_{11}] = -x_{12}E_{12}, \qquad [x, E_{22}] = x_{12}E_{12}, \qquad [x, E_{12}] = (x_{11} - x_{22})E_{12} . $$
所以$\operatorname{ad} x$的像落在$E_{12}$所在的直线上，而$\operatorname{ad} x \operatorname{ad} y$把$E_{12}$乘以$(x_{11} - x_{22})(y_{11} - y_{22})$。这个数就是迹：
$$ \kappa(x, y) = (x_{11} - x_{22})(y_{11} - y_{22}) . $$
矩阵$\kappa$的秩为$1$。其根（@def:form-nondegenerate）是平面$x_{11} = x_{22}$，由$I$和$E_{12}$张成（@fig:kill-b2）。
:::

::: figure fig:kill-b2 {fig=a9-kill-b2 width=0.8}
左：在基$E_{11}$、$E_{22}$、$E_{12}$下，$\kappa$关于$\mathfrak{b}_2$的矩阵，其中有四个非零元。右：坐标为$x_{11}$和$x_{22}$的平面。在直线$x_{11} = x_{22}$上，也就是根上，$\kappa(x, x) = (x_{11} - x_{22})^2$等于$0$。在两侧两条细线上的每一点，它都等于$1$。
:::

在海森堡代数$\mathfrak{n}_3$中，设$x = E_{12}$、$y = E_{23}$、$z = E_{13}$，且唯一的括号为$[x, y] = z$。每个映射$\operatorname{ad} u$都把代数映入$z$所在的直线，并把$z$映成$0$。所以对所有$u$和$v$都有$\operatorname{ad} u \operatorname{ad} v = 0$，且$\kappa = 0$。

| $\mathbb{C}$上的代数 | 维数 | $\kappa$的秩 | 可解 | 半单 |
| --- | --- | --- | --- | --- |
| $\mathfrak{n}_3$ | $3$ | $0$ | 是 | 否 |
| $\mathfrak{b}_2$ | $3$ | $1$ | 是 | 否 |
| $\mathfrak{sl}_2$ | $3$ | $3$ | 否 | 是 |

这个形式在半单代数上具有最大的秩。这就引出了本章的问题：$\kappa$能否判断一个代数是否半单？第4.5节在特征为$0$时回答了这个问题，答案是肯定的。

::: check chk:kill-opening
1. 验证$(\operatorname{ad} e)^2$在$\mathfrak{sl}_2$上的迹为$0$，并给出它的一个非零元。
2. 求$\kappa(x, x)$在$\mathfrak{sl}_2$中对$x = e + f$和$x = e - f$的值。
3. 以$x$、$y$为基且括号为$[x, y] = y$的代数，其维数为$2$。求$\kappa$的矩阵。
:::
