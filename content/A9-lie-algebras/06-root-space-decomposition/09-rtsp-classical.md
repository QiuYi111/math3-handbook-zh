---
title: 经典代数的根
---

对于$\mathfrak{sl}_n$，对角矩阵充当了$H$。在反对称矩阵的代数中，唯一的对角矩阵是$0$。我们首先改变$\mathfrak{so}_m$的模型，使得$H$变为对角矩阵。

## $\mathfrak{so}_m$和$\mathfrak{sp}_{2n}$的一种模型

对于一个方阵$S$，具有$x^TS + Sx = 0$的矩阵$x$构成一个李代数（@def:lalg-classical）。它对$S = I$是$\mathfrak{so}_m$的，对$S = J_n$是$\mathfrak{sp}_{2n}$的。我们记$i' = n + i$为$1 \leq i \leq n$和$o = 2n + 1$，并采用以下形式$B$。在第一章中，该形式的字母是$\beta$，此处即为其根。

- 对于$\mathfrak{so}_{2n}$，取对称形式，满足$B(e_i, e_{i'}) = B(e_{i'}, e_i) = 1$，其余值都是$0$，所以$S = \begin{bmatrix} 0 & I \\ I & 0 \end{bmatrix}$；
- 对于$\mathfrak{so}_{2n+1}$，取相同的值，再多一个基向量$e_o$，且$B(e_o, e_o) = 1$；
- 对于$\mathfrak{sp}_{2n}$，取交错形式，满足$B(e_i, e_{i'}) = 1 = -B(e_{i'}, e_i)$，所以$S = J_n$，与第一章中一样。

它与斜对称矩阵有什么关系？在$\mathbb{C}^{2n}$中，取标准形式$\mathbf{v}^T\mathbf{w}$和标准基$u_1, \dots, u_{2n}$，向量
$$ e_k = \tfrac{1}{\sqrt2}(u_k + iu_{n+k}), \qquad e_{k'} = \tfrac{1}{\sqrt2}(u_k - iu_{n+k}) $$ {#eq:rtsp-change-basis}
满足$e_k^Te_k = \tfrac12(1 - 1) = 0$和$e_k^Te_{k'} = \tfrac12(1 + 1) = 1$。设$P$是以这些向量为列的矩阵；当$m$为奇数时，再加一列$u_o$。则$P^TP = S$，由第一章可知，映射$x \mapsto P^{-1}xP$是从斜对称矩阵到$S$的代数上的同构。这需要$i \in \mathbb{C}$。在$\mathbb{R}$上，当$m \geq 3$时，这两个代数不同构。斜对称矩阵$E_{n+k,k} - E_{k,n+k}$把$u_k$映到$u_{n+k}$，把$u_{n+k}$映到$-u_k$。所以它有特征向量$e_k$，特征值为$-i$；也有特征向量$e_{k'}$，特征值为$i$。在新模型中，它是$-i(E_{kk} - E_{k'k'})$，即对角矩阵。

在三种情形中，都设$H$为满足下列条件的矩阵组成的集合
$$ h = \sum_{i=1}^n h_i(E_{ii} - E_{i'i'}), \qquad \varepsilon_i(h) = h_i . $$ {#eq:rtsp-classical-h}
所以$e_i$的权重是$\varepsilon_i$，$e_{i'}$的权重是$-\varepsilon_i$，$e_o$的权重是$0$。我们有$\dim H = n$。

## 四份清单

::: proposition prop:rtsp-classical-roots (经典代数的根) {lean="none: a computation of the roots of the classical algebras; Mathlib does not have them"}
设$L$是表中的代数之一，定义在$\mathbb{C}$上。$H$是迹为$0$的对角矩阵（当$\mathfrak{sl}_{n+1}$时），对其他代数，$H$如@eq:rtsp-classical-h所示。则$H$是维数为$n$的极大环子代数，根就是表中列出的那些。

| $L$ | 条件 | 根，含 $i \neq j$ | 个数 |
| --- | --- | --- | --- |
| $\mathfrak{sl}_{n+1}$ | $n \geq 1$ | $\varepsilon_i - \varepsilon_j$ | $n(n + 1)$ |
| $\mathfrak{so}_{2n+1}$ | $n \geq 1$ | $\pm\varepsilon_i \pm \varepsilon_j$ 和 $\pm\varepsilon_i$ | $2n^2$ |
| $\mathfrak{sp}_{2n}$ | $n \geq 1$ | $\pm\varepsilon_i \pm \varepsilon_j$ 和 $\pm2\varepsilon_i$ | $2n^2$ |
| $\mathfrak{so}_{2n}$ | $n \geq 2$ | $\pm\varepsilon_i \pm \varepsilon_j$ | $2n(n - 1)$ |

在$\pm\varepsilon_i \pm \varepsilon_j$中，四种符号组合均出现。
:::

::: proof
代数 $\mathfrak{sl}_{n+1}$是 @ex:rtsp-sln-roots。设 $L$为其余三个中的一个。它由 @ex:kill-semisimple可知是半单的。

*$H$是极大环面。* 每个$h \in H$都是对角矩阵，并且属于$L$，因为$B(he_i, e_{i'}) + B(e_i, he_{i'}) = h_i - h_i = 0$且$he_o = 0$。因此，$\operatorname{ad} h$在$\mathfrak{gl}_m$上可对角化，在不变子空间$L$上也可对角化（@lem:inv-restriction-diagonalizable）。所以$H$是环面。设$x \in L$与$H$可交换。那么$x$把$\mathbb{C}^m$的每个权空间映到自身。权$\pm\varepsilon_1, \dots, \pm\varepsilon_n$和$0$（在$m$为奇数时）互不相同，所以这些空间都是基向量张成的直线。因此，$x$是对角矩阵，其对角元为$d_i$、$d_{i'}$、$d_o$。条件$B(xe_i, e_{i'}) + B(e_i, xe_{i'}) = 0$给出$d_{i'} = -d_i$，而$2B(xe_o, e_o) = 0$给出$d_o = 0$。所以$x \in H$。

*根向量。* 以下矩阵都属于$L$，并且都是每个$\operatorname{ad} h$的特征向量。下标满足$i \neq j$；在$\varepsilon_i + \varepsilon_j$的行中，取$i < j$。

| 根 | $\mathfrak{so}_m$中的向量 | $\mathfrak{sp}_{2n}$中的向量 |
| --- | --- | --- |
| $\varepsilon_i - \varepsilon_j$ | $E_{ij} - E_{j'i'}$ | $E_{ij} - E_{j'i'}$ |
| $\varepsilon_i + \varepsilon_j$ | $E_{ij'} - E_{ji'}$ | $E_{ij'} + E_{ji'}$ |
| $-\varepsilon_i - \varepsilon_j$ | $E_{j'i} - E_{i'j}$ | $E_{j'i} + E_{i'j}$ |
| $\varepsilon_i$，$-\varepsilon_i$ | $E_{io} - E_{oi'}$，$E_{i'o} - E_{oi}$，对$m = 2n + 1$ | 无 |
| $2\varepsilon_i$，$-2\varepsilon_i$ | 无 | $E_{ii'}$，$E_{i'i}$ |

我们检查第二行。矩阵 $x = E_{ij'} \mp E_{ji'}$将 $e_{j'}$映射到 $e_i$，将 $e_{i'}$映射到 $\mp e_j$，其他基向量映射到 $0$。唯一产生条件的一对是 $e_{j'}, e_{i'}$：
$$ B(xe_{j'}, e_{i'}) + B(e_{j'}, xe_{i'}) = B(e_i, e_{i'}) \mp B(e_{j'}, e_j) = 1 \mp B(e_{j'}, e_j) . $$
在对称情况下$B(e_{j'}, e_j) = 1$，取上号得$0$。在交错情况下$B(e_{j'}, e_j) = -1$，取下号得$0$。两个位置$(i, j')$和$(j, i')$的权重均为$\varepsilon_i + \varepsilon_j$，因此$x$是特征向量。其余行的检验方式相同。

*没有其他根。* 表中的函数互不相同，且都不等于$0$，因此这些向量与$H$的一组基线性无关。我们来数一数：前三行给出$n(n - 1) + 2 \cdot \tfrac12n(n - 1) = 2n(n - 1)$个向量，最后几行在各自的代数和情形下再给出$2n$个。再加上$H$，$\mathfrak{so}_{2n}$中一共有$2n(n - 1) + n = n(2n - 1)$个线性无关元素，$\mathfrak{so}_{2n+1}$中有$2n(n - 1) + 2n + n = n(2n + 1)$个，$\mathfrak{sp}_{2n}$中也有对应的一整组（@prop:lalg-classical-dimensions）。这些就是相应代数的维数。因此，这些向量构成$L$的一组基，所有根都在表中。
:::

## 共轭根与长度

共轭根由@alg:rtsp-root-spaces得出。对于$\varepsilon_i$在$\mathfrak{so}_{2n+1}$中的情形，其计算等同于@ex:rtsp-root-so3。以$H$中的元素$a_i = E_{ii} - E_{i'i'}$来表示，它们是
$$ h_{\varepsilon_i - \varepsilon_j} = a_i - a_j, \qquad h_{\varepsilon_i + \varepsilon_j} = a_i + a_j, \qquad h_{\varepsilon_i} = 2a_i, \qquad h_{2\varepsilon_i} = a_i . $$ {#eq:rtsp-classical-coroots}
由@prop:kill-classical可知，Killing 形式在$\mathfrak{so}_m$上是$(m - 2)\operatorname{tr}(xy)$，在$\mathfrak{sp}_{2n}$上是$(2n + 2)\operatorname{tr}(xy)$，并且$\operatorname{tr}(a_ia_j) = 2\delta_{ij}$。因此$t_{\varepsilon_i}$是$\tfrac{1}{2(m-2)}a_i$或$\tfrac{1}{4(n+1)}a_i$，所以
$$ (\varepsilon_i, \varepsilon_j) = \frac{\delta_{ij}}{2(m - 2)} \ \text{ in } \mathfrak{so}_m, \qquad (\varepsilon_i, \varepsilon_j) = \frac{\delta_{ij}}{4(n + 1)} \ \text{ in } \mathfrak{sp}_{2n} . $$ {#eq:rtsp-classical-form}
所以$\varepsilon_1, \dots, \varepsilon_n$是$E$的一个正交基，其向量长度相等。我们可以在$\mathbb{R}^n$中以$\varepsilon_i$为标准基绘制根，至多相差一个公共因子。

::: example ex:rtsp-so5 ($\mathfrak{so}_5$的根)
这里$n = 2$，且$m = 5$。八个根是$\pm\varepsilon_1$、$\pm\varepsilon_2$和$\pm\varepsilon_1 \pm \varepsilon_2$（@fig:rtsp-so5），以及$2 + 8 = 10 = \dim\mathfrak{so}_5$。由@eq:rtsp-classical-form可知，短根$\pm\varepsilon_i$满足$(\alpha, \alpha) = \tfrac16$，长根满足$\tfrac13$。长度之比为$\sqrt2$。取$\alpha = \varepsilon_2$和$\beta = \varepsilon_1 - \varepsilon_2$。$\beta$沿$\alpha$的根串是$\varepsilon_1 - \varepsilon_2$、$\varepsilon_1$、$\varepsilon_1 + \varepsilon_2$，所以$r = 0$、$q = 2$、$\langle\beta, \alpha\rangle = -2$。这与$\beta(2a_2) = -2$一致。另一方向上有$\langle\alpha, \beta\rangle = \varepsilon_2(a_1 - a_2) = -1$。和$\alpha + \beta = \varepsilon_1$的余根是$2a_1$，但$h_\alpha + h_\beta = a_1 + a_2$。所以余根不能像根本身那样直接相加。
:::

::: figure fig:rtsp-so5 {fig=a9-rtsp-so5 width=0.6}
$\mathfrak{so}_5$的八个根：四个短根$\pm\varepsilon_i$位于坐标轴上，四个长根$\pm\varepsilon_1 \pm \varepsilon_2$位于对角线上。每个根下方对应其根向量，分别为$1' = 3$、$2' = 4$和$o = 5$。
:::

::: example ex:rtsp-sp4 ($\mathfrak{sp}_4$的根)
八个根是$\pm2\varepsilon_1$、$\pm2\varepsilon_2$和$\pm\varepsilon_1 \pm \varepsilon_2$（@fig:rtsp-sp4）。现在坐标轴上的根是长根，满足$(\alpha, \alpha) = \tfrac{4}{12} = \tfrac13$；对角线上的根是短根，满足$\tfrac{2}{12} = \tfrac16$。这图形相当于把$\mathfrak{so}_5$旋转$45$度，因此坐标轴与对角线互换位置。第九章将证明这两个代数是同构的。
:::

::: figure fig:rtsp-sp4 {fig=a9-rtsp-sp4 width=0.6}
$\mathfrak{sp}_4$的八个根：四个长根$\pm2\varepsilon_i$位于坐标轴上，四个短根$\pm\varepsilon_1 \pm \varepsilon_2$位于对角线上。每个根下方对应其根向量，分别为$1' = 3$和$2' = 4$。
:::

::: example ex:rtsp-so4 ($\mathfrak{so}_4$的根)
四个根$\pm(\varepsilon_1 - \varepsilon_2)$和$\pm(\varepsilon_1 + \varepsilon_2)$位于两条互相垂直的直线上（@fig:rtsp-so4）。来自不同直线的任意两个根，其和与差都不是根，所以两个$\mathfrak{sl}_2$副本之间的括号为零$0$。它们合起来维数为$6 = \dim\mathfrak{so}_4$。因此，$\mathfrak{so}_4 = S_{\varepsilon_1 - \varepsilon_2} \oplus S_{\varepsilon_1 + \varepsilon_2}$是两个同构于$\mathfrak{sl}_2$的理想的直和。这就是从图形中读出的@prop:lalg-so4所述同构。
:::

::: figure fig:rtsp-so4 {fig=a9-rtsp-so4 width=0.45}
$\mathfrak{so}_4$在两条正交直线上的四个根。每条直线属于一个同构于$\mathfrak{sl}_2$的理想。
:::

## 小情形

- $\mathfrak{so}_2$的维数为$1$，所以它是阿贝尔代数，不是半单的。矩阵$h_1(E_{11} - E_{22})$就是整个代数，没有根。这就是表中最后一行要求$n \geq 2$的原因。
- $\mathfrak{so}_3$的根是$\pm\varepsilon_1$，而$\mathfrak{sp}_2 = \mathfrak{sl}_2$的根是$\pm2\varepsilon_1$。在两种情况下都满足$L = S_\alpha \cong \mathfrak{sl}_2$。

::: check chk:rtsp-classical
1. $\mathfrak{so}_6$和$\mathfrak{sl}_4$各有几个根？也对比一下$H$的维度。
2. 求$\varepsilon_1 - \varepsilon_2$沿$2\varepsilon_2$在$\mathfrak{sp}_4$中的根串长度，并与余根核对。
3. 写出 $\mathfrak{so}_4$ 对应 $\varepsilon_1 + \varepsilon_2$ 和 $\varepsilon_1 - \varepsilon_2$ 的根向量，并验证它们可交换。
:::
