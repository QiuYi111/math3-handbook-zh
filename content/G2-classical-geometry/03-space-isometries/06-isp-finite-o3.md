---
title: 有限个等距变换群
---

立方体的全对称群有$48$个元素，是$24$个旋转的两倍；它包含反射和点反射$-I$。本节求$O(3)$的所有有限子群。每个这样的子群都是由@thm:isp-finite-so3中一个或两个旋转群构成的。

一个有限的等距变换群$G$固定一个点。轨道的重心$\{g(x) : g \in G\}$也被固定，因为每个$g$对轨道进行置换，且等距变换是仿射的。将该点平移到$0$。于是$G$是$O(3)$的一个子群。

::: lemma lem:isp-index-two (直接部分)
设$G$是$O(3)$的一个子群，且$H = G \cap SO(3)$。则$H = G$，或$H$在$G$中的指数为$2$。
:::

::: proof
行列式是一个同态映射 $G \to \{1, -1\}$，其核为 $H$。它的像包含一个或两个元素，因此 $[G : H]$是 $1$ 或 $2$。
:::

::: lean lem:isp-index-two
:::

点反射$-I$与每一个矩阵可交换，其行列式为$-1$。它决定了$G$的结构。

::: theorem thm:isp-finite-o3 (三维空间旋转群 O(3) 的有限子群) {lean="none: the proof is long and is left to a later pass"}
设$G$是$O(3)$和$H = G \cap SO(3)$的有限子群，则下列情形恰好成立之一。

1. $G = H$，$SO(3)$的一个有限子群。
2. $-I$属于$G$，且$G = H \cup (-H)$同构于$H \times \{\pm 1\}$。
3. 若$-I$不在$G$中，且$G \ne H$，则$K = H \cup (-(G \setminus H))$是$SO(3)$的有限子群，其中$H$的指数为$2$，并且$G = H \cup (-(K \setminus H))$。

反之，对$SO(3)$中的每个有限子群$H$，以及$SO(3)$中每个具有指数为$2$的子群$H$的有限子群$K$，第2条和第3条中的集合都是群。
:::

::: proof
设$G \ne H$。若$-I$属于$G$，则$G$中元素的相反元素是$-h$（其中$h$∈$H$），因为$-g$是$g$的直和。所以$G = H \cup (-H)$。映射$(h, \varepsilon) \mapsto \varepsilon h$（从$H \times \{\pm 1\}$出发）是同态，因为$-I$与每个矩阵都可交换，并且它是双射。

若$-I$不在$G$中，设$\pi(g) = (\det g)\, g$。这个映射是同态$G \to SO(3)$，因为$\det(gh) = \det g \det h$，且标量与矩阵可交换。它的核由满足$(\det g) g = I$的$g$组成，即$g = I$或$g = -I$，而后者不在$G$中。所以$\pi$是单射，其像为$K$。于是$K \cong G$，$H = \pi(H)$在$K$中的指数为$2$。$G$中的相反元素$g$是$-\pi(g)$，其中$\pi(g)$∈$K \setminus H$。

反之，$H \cup (-H)$对乘积封闭，因为$-I$与每个矩阵都可交换。在情况3中，映射$k \mapsto k$（定义在$H$上）和映射$k \mapsto -k$（定义在$K \setminus H$上）共同构成同态$k \mapsto \chi(k)\, k$，其中$\chi$是同态$K \to K/H \cong \{\pm 1\}$。其像为$H \cup (-(K \setminus H))$，因此它是一个群。
:::

我们把第3类中的群记作$M(K, H)$，称为$K$中$H$的**混合群**。满足$H$的指数为$2$的配对$(K, H)$来自@thm:isp-finite-so3。群$C_{2n}$、$D_n$、$D_{2n}$分别有指数为$2$的子群$C_n$、$C_n$、$D_n$。八面体群$\mathcal{O} \cong S_4$有$\mathcal{T} \cong A_4$。群$\mathcal{T}$和$\mathcal{I}$都没有指数为$2$的子群。$A_4$中指数为$2$的子群会有阶$6$，而$A_4$没有这样的子群。群$A_5$是单群。因此，$O(3)$的有限子群在共轭意义下分为这些类型。

| 种类 | 类型 |
|---|---|
| 旋转 | $C_n$, $D_n$, $\mathcal{T}$, $\mathcal{O}$, $\mathcal{I}$ |
| 含有$-I$ | $C_n \times \{\pm I\}$、$D_n \times \{\pm I\}$、$\mathcal{T} \times \{\pm I\}$、$\mathcal{O} \times \{\pm I\}$、$\mathcal{I} \times \{\pm I\}$ |
| 混合 | $M(C_{2n}, C_n)$, $M(D_n, C_n)$, $M(D_{2n}, D_n)$, $M(\mathcal{O}, \mathcal{T})$ |

这就得到$7$个含参数$n$的族，以及另外$7$个群；当$n$较小时，有些类型相同。化学家和晶体学家称这些群为点群。晶体中只能出现$n = 1, 2, 3, 4, 6$，第4章对平面的讨论说明了这一点；赫尔曼·魏尔解释了这些群如何在晶体中产生[@weyl1952]。

::: example ex:isp-full-tetrahedral
设$\mathcal{T}_d$为以$v_1, \ldots, v_4$（取自@thm:isp-tetrahedral）为顶点的四面体的全对称群。四面体在$-I$下不映到自身，因为$-v_1 = (-1, -1, -1)$不是顶点。关于平面$x = y$的反射$\sigma$固定$v_1$和$v_4$，交换$v_2$和$v_3$，所以$\mathcal{T}_d \ne \mathcal{T}$，且$\mathcal{T}_d$属于混合类型。在坐标中$\sigma(x, y, z) = (y, x, z)$，所以$-\sigma(x, y, z) = (-y, -x, -z)$。这是关于过$(1, -1, 0)$的直线的半转，即$\mathcal{O} \setminus \mathcal{T}$中的元素。因此$K = \mathcal{O}$，且$\mathcal{T}_d = M(\mathcal{O}, \mathcal{T})$，共有$24$个元素。

群$\mathcal{T}_d$像前面一样忠实地作用在四个顶点上。关于六个平面的反射给出六个对换，这些平面各过一条棱和与它相对的一条棱的中点；这些对换生成$S_4$。所以$\mathcal{T}_d \cong S_4$。抽象群$S_4$在点群中出现了两次，分别是$\mathcal{O}$和$\mathcal{T}_d$，而这两种存在方式在空间中的作用不同。在$\mathcal{O}$中，没有任何阶为$2$的元素保持一个平面不动；在$\mathcal{T}_d$中，有六个这样的元素。
:::

::: check chk:isp-finite-o3
1. 群 $\{I, -I\}$是什么类型？
2. 一个具有三条不同边的长方体的群包含 $-I$。它的类型和阶数是什么？
3. 为什么$\mathcal{I} \times \{\pm I\}$不与$S_5$同构？（提示：找出它的中心。）
:::
