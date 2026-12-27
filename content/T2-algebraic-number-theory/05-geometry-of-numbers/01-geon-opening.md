---
title: 每个理想中的一个小元素
---

理想$\mathfrak{a}$在$\mathcal{O}_K$中是主理想，当且仅当它包含一个范数为$\pm\operatorname{N}\mathfrak{a}$（@prop:idfn-norm-principal）的元素。$\mathfrak{a}$中每个其他非零元素的范数绝对值都更大，是$\operatorname{N}\mathfrak{a}$的倍数。所以$\mathfrak{a}$中的最小范数说明$\mathfrak{a}$离主理想有多远。本节我们通过作图寻找这个最小范数的上界。

## 一个理想是一个格。

取$K = \mathbb{Q}(\sqrt{-5})$和范数为$7$的理想$\mathfrak{a} = (7, 3 + \sqrt{-5})$。作为阿贝尔群，它有基$7$、$3 + \sqrt{-5}$。在复平面上，它的元素是规则排列的点，即@fig:geon-opening中的点。边为$7$和$3 + \sqrt{-5}$的平行四边形面积为$7\sqrt5 = 15.65\ldots$，它的副本铺满平面，每个副本中有一个点。

$\alpha \in K$的范数是$\alpha\bar\alpha = \lvert\alpha\rvert^2$，即$0$的距离的平方。所以范数小的元素是靠近$0$的点。问题是：以$0$为圆心的圆盘，如果其中除了$0$没有别的点，它最大能有多大？

在每个点周围放一个半径为$\rho$的圆盘。每个平行四边形对应一个圆盘。如果圆盘的面积$\pi\rho^2$大于平行四边形的面积$7\sqrt5$，空间就不够，两个圆盘必须重叠。它们的中心$\alpha$和$\beta$的距离小于$2\rho$。差$\alpha - \beta$仍在$\mathfrak{a}$中，因为$\mathfrak{a}$是一个群。所以$\mathfrak{a}$中有一个不是$0$的元素，满足
$$ \lvert\alpha - \beta\rvert^2 < 4\rho^2, \qquad \text{for each } \rho \text{ with } \pi\rho^2 > 7\sqrt5 . $$
圆盘中只有有限个点，所以其中有一个满足$\lvert\alpha\rvert^2 \leq \frac{4}{\pi} \cdot 7\sqrt5 = 19.92\ldots$。$\mathfrak{a}$中元素的范数是$7$的倍数，所以存在范数为$7$或$14$的元素。图中显示了这一点。最近的点是$\pm(3 + \sqrt{-5})$，它的范数是$14$。所以$\mathfrak{a}$不是主理想，但只是差了一个因子$2$。

这个论证没有用到数$7$。对于$\mathbb{Z}[\sqrt{-5}]$的任意理想$\mathfrak{a}$，都可以得到一组面积为$\operatorname{N}\mathfrak{a} \cdot \sqrt5$的胞，并且其中包含$\alpha \neq 0$，满足
$$ \operatorname{N}(\alpha) \leq \frac{4}{\pi}\sqrt5 \cdot \operatorname{N}\mathfrak{a} = 2.847\ldots \cdot \operatorname{N}\mathfrak{a} . $$ {#eq:geon-opening-bound}
所以这个环的每一个理想都包含一个元素，其范数是该理想的范数的$1$或$2$倍。一个数适用于无穷多个理想。

## 作图法未解决的问题

A7 和@prop:idfn-class-bound用另一种方法处理虚二次域，即二维格的向量。那个证明的常数更好，为$\frac{2}{\sqrt3} = 1.15\ldots$而不是$\frac{4}{\pi} = 1.27\ldots$。但那个证明只讨论二维。圆盘论证比较的是体积，我们将看到它对任意$n$维空间$\mathbb{R}^n$都成立。有三点需要小心。

1. “空间不够”这一说法需要证明。我们还必须说明哪些集合有体积，以及使用哪些体积的规则（@sec:geon-lattices和@sec:geon-minkowski）。
2. 对于$K = \mathbb{Q}(\sqrt2)$，单个嵌入不能形成格点，因为数$a + b\sqrt2$在直线上是稠密的。把所有嵌入放在一起，就在$\mathbb{R}^n$中得到一个格点（@sec:geon-embedding）。
3. 此时范数不再是距离的平方。我们需要一个凸体，使得其上的范数较小，且其体积（@sec:geon-bodies）。

结果是@thm:geon-small-element，它给出每个数域都成立的、类似@eq:geon-opening-bound的界。它的第一个推论关于数域本身，而不是它的理想。理想$\mathcal{O}_K$的范数是$1$，其中任何$\alpha \neq 0$的范数绝对值至少为$1$。所以这个数域的常数不能小于$1$，这迫使判别式很大。

::: check chk:geon-opening
1. 理想$(3, 1 + \sqrt{-5})$是$\mathbb{Z}[\sqrt{-5}]$中的理想，范数为$3$。找出其中范数最小且不等于$0$的元素。
2. 在$\mathbb{Z}[i]$中，理想$\mathfrak{a}$的单元格面积为$\operatorname{N}\mathfrak{a}$。关于$\mathfrak{a}$，用圆盘的论证说明了什么？
3. 为什么这个论证需要$\mathfrak{a}$是一个群？给出平面上的一组点，每个单位正方形对应一个点，使得集合中任意两点的差都不在这个集合里。
:::
