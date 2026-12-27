---
title: 模的图示
---

设 $\mathfrak{g} = \mathfrak{sl}_3$。一个权重是$H$上的线性函数，且$\dim H = 2$。因此，我们可以把模的权重画成平面上的点。三个函数$\varepsilon_1, \varepsilon_2, \varepsilon_3$在$H$上的和为$0$。我们把它们画成等长，夹角为$120$度，如图@ex:rtsp-hexagon所示。

## 两个三角形

在$\mathbb{C}^3$中，向量$e_i$的权重为$\varepsilon_i$，因为对$h = \operatorname{diag}(h_1, h_2, h_3)$有$he_i = h_ie_i$。这些权重是一个三角形的顶点，位于@fig:hwm-opening的左侧。

对偶模的作用为$(xf)(v) = -f(xv)$（@prop:lalg-new-modules）。设$e_1^*, e_2^*, e_3^*$为对偶基。则$he_i^* = -h_ie_i^*$，其权重为$-\varepsilon_1, -\varepsilon_2, -\varepsilon_3$。它们是另一个三角形的顶点。同构模具有相同的权重，所以这两个模不同构。

一个根向量会移动点的位置。如果$v$的权重为$\mu$，那么$E_{ij}v$是$0$或权重为$\mu + \varepsilon_i - \varepsilon_j$。因此，点之间的步长是根。

## 一个有中心的六边形

伴随模的权重为六个根，重数为$1$。第七个权重是$0$，其权重空间为$H$，维数为$2$（@fig:hwm-adjoint-sl3）。

::: figure fig:hwm-adjoint-sl3 {fig=a9-hwm-adjoint-sl3 width=0.8}
$\mathfrak{sl}_3$的伴随模的权重。六边形的每个顶点重数为$1$，中心重数为$2$。箭头表示先减去简单根$\alpha_1$和$\alpha_2$，从最高权重$\alpha_1 + \alpha_2$开始。
:::

## 三角形上的六个点

对称平方$S^2\mathbb{C}^3$的基由六个乘积$e_ie_j$构成，其中$i \leq j$（@thm:wedge-symmetric-basis）。元素$x$的作用为$x(vw) = (xv)w + v(xw)$。因此$e_ie_j$的权重为$\varepsilon_i + \varepsilon_j$。这些是三个点$2\varepsilon_i$以及三个点
$$ \varepsilon_1 + \varepsilon_2 = -\varepsilon_3, \qquad \varepsilon_1 + \varepsilon_3 = -\varepsilon_2, \qquad \varepsilon_2 + \varepsilon_3 = -\varepsilon_1 . $$
前三个点是一个三角形的顶点，该三角形的大小是$\mathbb{C}^3$的两倍。其余三个点是它各边的中点（@fig:hwm-sym2）。这六个重数都是$1$。

::: figure fig:hwm-sym2 {fig=a9-hwm-sym2 width=0.7}
$S^2\mathbb{C}^3$的六个权重，各自对应一个基向量。它们是三角形的三个顶点及三条边的中点。这三个中点也是$\mathbb{C}^3$的对偶的权重。
:::

## 每幅图中的一个顶点

在每幅图中找一个权重向量，它被$E_{12}$、$E_{23}$和$E_{13}$都映为零。

| 模 | 维数 | 向量 | 权重 |
|---|---|---|---|
| $\mathbb{C}^3$ | $3$ | $e_1$ | $\varepsilon_1$ |
| $(\mathbb{C}^3)^*$ | $3$ | $e_3^*$ | $-\varepsilon_3$ |
| 伴随 | $8$ | $E_{13}$ | $\varepsilon_1 - \varepsilon_3$ |
| $S^2\mathbb{C}^3$ | $6$ | $e_1^2$ | $2\varepsilon_1$ |

第二行，$(E_{ij}e_3^*)(v) = -e_3^*(E_{ij}v)$，而$E_{ij}v$只有在$i = 3$时才有第三个坐标。在每个模中，这个向量在相差一个因子的意义下是唯一的。其他所有权重都可由它减去$\alpha_1 = \varepsilon_1 - \varepsilon_2$和$\alpha_2 = \varepsilon_2 - \varepsilon_3$若干次得到。对于$\mathbb{C}^3$，它们是$\varepsilon_1$、$\varepsilon_1 - \alpha_1$和$\varepsilon_1 - \alpha_1 - \alpha_2$。

直和会把两个图形叠在一起，因此我们研究不可约模。根据韦伊定理（@thm:ssla-weyl），它们是所有有限维模的基本构件。表格启发我们提出两个问题。

- 什么决定一个图形？最后一列的权重是否决定不可约模，包括它的所有权重和重数？
- 哪些图形会出现？最后一个格子可以填哪些$\lambda \in H^*$？

对于$\mathfrak{sl}_2$，第2章给出了答案。最后一列的权重是整数$m \geq 0$，每个$m$都会出现，而$m$决定模$V(m)$。如果允许无限维模，那么每个$\lambda \in H^*$都会出现。

::: check chk:hwm-opening
1. 求张量积 $\mathbb{C}^3 \otimes (\mathbb{C}^3)^*$ 的权重及其重数。将其与伴随模比较。
2. 求$S^3\mathbb{C}^3$的权重并画出来。$E_{12}$、$E_{23}$和$E_{13}$将哪个向量映为零？
3. 证明：在$S^2\mathbb{C}^3$中，被$E_{12}$和$E_{23}$映为零的每个向量都是$e_1^2$的倍数。
:::
