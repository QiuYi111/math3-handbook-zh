---
title: 边界处的梯度
---

## 每一点都有两个平面

设$u$是覆盖$U$的薄膜，边界导线为$g$，并设$x_0 \in \partial U$。假设有一个平面经过点$(x_0, g(x_0))$，且整根导线都在该平面上或下方。这个平面也是一张薄膜。所以由比较定理，薄膜$u$位于该平面下方。如果经过该点的第二个平面位于导线下方，那么$u$被夹在这两个平面之间（@fig:eql-slope）。

::: figure fig:eql-slope {fig=n11-eql-slope width=0.95}
单位圆盘边界点$x_0$处的两个平面，对应细丝$g = x_1^2$。(a)沿$x_1$轴从$x_0 = (1, 0)$穿过圆盘的截线，解$u$满足$\Delta u = 0$，位于$l^-$和$l^+$的图形之间。(b)把圆上的细丝展开，$x_0$在角度$\theta_0 = \frac\pi3$处。两个函数$l^\pm$都在$\theta_0$处接触$g$。
:::

::: definition def:eql-bounded-slope (有界斜率条件)
一个函数$g \colon \partial U \to \mathbb{R}$满足常数$K$的**有界斜率条件**，如果对每一个$x_0 \in \partial U$，都存在仿射函数$l^-$和$l^+$，使得
$$ l^\pm(x_0) = g(x_0) , \qquad l^- \le g \le l^+ \ \text{ on } \partial U , \qquad |\nabla l^\pm| \le K . $$ {#eq:eql-bounded-slope}
:::

::: proposition prop:eql-boundary-gradient (边界梯度估计)
设$g$满足有界斜率条件，常数为$K$。设$u \in C^2(U) \cap C(\bar U)$满足$Qu = 0$于$U$，且$u = g$于$\partial U$，其中$Q$如@def:eql-quasilinear所示。则
$$ |u(x) - u(x_0)| \le K \, |x - x_0| \qquad \text{for all } x \in \bar U , \ x_0 \in \partial U . $$ {#eq:eql-boundary-gradient}
:::

::: proof
仿射函数满足这个方程。由@thm:eql-comparison$l^- \le u \le l^+$在$\bar U$中，且三者在$x_0$处相等。所以$|u(x) - u(x_0)| \le K |x - x_0|$。
:::

这种不等式称为**边界梯度估计**。这是唯一一步用到定义域的地方。常数$K$对所有方程$Q$都相同，因为平面满足所有这些方程。

## 向外弯曲的区域

何时函数满足该条件？设$x_0$，且另外两个边界点共线，例如在正方形的一条边上。在这条边上，$l^- \le g \le l^+$，并在内部点$x_0$处取等号。若两个仿射函数在一线段上有序且在这条线段的内部点相交，则它们相等。所以$g$在这条边上必须是仿射函数。因此，边界不能包含线段。边界也不能向内弯曲：若$x_0$是其他边界点的平均值$\sum t_i x_i$，且满足$t_i > 0$，则$g(x_0) = \sum t_i \, g(x_i)$。下一个条件用一个数同时排除这两种情况。

::: definition def:eql-uniformly-convex (一致凸域)
有界开凸集$U \subset \mathbb{R}^n$若具有半径$R$，则称为**一致凸域**：对每个$x_0 \in \partial U$，存在一个半径为$R$的球，它包含$U$，且$x_0$在该球的边界上。
:::

如果$x_0 - R \nu$是球的中心，方向为单位向量$\nu$，则$|x - x_0 + R \nu|^2 \le R^2$在$x \in \bar U$中成立。这意味着
$$ |x - x_0|^2 \le 2R \, (x_0 - x) \cdot \nu \qquad \text{for all } x \in \bar U . $$ {#eq:eql-ball}
所以$U$位于平面的一侧，该平面过$x_0$且垂直于$\nu$，并且它远离该平面时至少像抛物线一样。半径为$R$的球具有这种参数为$R$的一致凸性。半轴为$a \ge b$的椭圆的最大曲率半径为$\frac{a^2}{b}$；在平面内，一条曲率至少为$\frac1R$的光滑曲线围成一个包含这种区域边界的区域（@exr:eql-curvature）。

::: lemma lem:eql-bounded-slope (在均匀凸域上的光滑函数)
设$U$是以$R$为半径的一致凸集，且$g \in C^2(\bar U)$。则$g$满足有界斜率条件，斜率为
$$ K = \sup_U |\nabla g| + R \, \sup_U |D^2 g| . $$ {#eq:eql-slope-constant}
:::

::: proof
设$x_0 \in \partial U$，设$\nu$如@eq:eql-ball所述，且设$k = R \sup |D^2 g|$。定义
$$ l^\pm(x) = g(x_0) + \nabla g(x_0) \cdot (x - x_0) \pm k \, (x_0 - x) \cdot \nu . $$
设 $x \in \bar U$。从 $x_0$ 到 $x$ 的线段位于 $\bar U$ 内。由泰勒公式及 @eq:eql-ball
$$ \big| g(x) - g(x_0) - \nabla g(x_0) \cdot (x - x_0) \big| \le \tfrac12 \sup |D^2 g| \, |x - x_0|^2 \le k \, (x_0 - x) \cdot \nu . $$
这是$l^- \le g \le l^+$。$l^\pm$的斜率最多为$|\nabla g(x_0)| + k$。
:::

::: example ex:eql-disc-slope (盘$x_1^2$上的丝)
设$U$为单位圆盘，$g(x) = x_1^2$。在@eq:eql-slope-constant、$R = 1$、$\sup |\nabla g| = 2$和$\sup |D^2 g| = 2$中，$K = 4$。现在我们来寻找最佳平面。设$x_0 = (\cos \theta_0, \sin \theta_0)$，设$x$为圆上角度为$\theta_0 + s$的点。$l^\pm$沿圆在$x_0$处的斜率必须等于$g$的斜率，即$-\sin 2\theta_0$。所以
$$ l^+(x) = \cos^2 \theta_0 - \sin 2\theta_0 \, \sin s + k \, (1 - \cos s) $$
有一个数 $k$，和 $1 - \cos s = (x_0 - x) \cdot x_0$。从 $g(x) - g(x_0) = - \cos 2\theta_0 \sin^2 s - \sin 2\theta_0 \sin s \cos s$ 我们看到，$l^+ \ge g$ 在圆上当且仅当 $k \ge - \cos 2\theta_0 - \cos (2 \theta_0 + s)$ 对所有 $s \ne 0$ 成立。这样的最小数是 $k = 1 - \cos 2\theta_0$。然后
$$ |\nabla l^+|^2 = \sin^2 2\theta_0 + (1 - \cos 2\theta_0)^2 = 4 \sin^2 \theta_0 , $$
同样地，最佳$l^-$的斜率为$2 |\cos \theta_0|$。所以$K = 2$时条件成立，且没有更小的数能满足。该引理的常数不是最优的，但它的常数不需要计算。
:::

::: pitfall
边界梯度估计给出了边界点的 $u(x) - u(x_0)$ 有界性 $x_0$。它并不说明内部点的 $|\nabla u| \le K$。对于调和函数，这可以通过最大值原理得出，因为每个 $\partial_k u$ 都是调和的。这里 $\partial_k u$ 也满足一个线性方程，但该方程的椭圆性依赖于我们想要的界。下一节将找到一种无需该方程的方法。
:::

::: check chk:eql-boundary-gradient
1. 设$g$为仿射函数。在任意定义域上，有界斜率条件需要哪一$K$？
2. 正方形是均匀凸域吗？半圆盘是吗？
3. 设$U$是以$R$为半径的一致凸集。证明它包含在一个半径为$R$的球内，并且对每个更大的半径都一致凸。
4. $g = |x_1|$在单位圆上是否满足有界斜率条件？
:::
