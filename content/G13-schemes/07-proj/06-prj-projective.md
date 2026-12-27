---
title: 投影态射
---

## 定义与里程碑

::: definition def:prj-projective (射影态射) {lean="none: the definition uses projective space over a ring as a scheme, which Mathlib does not have"}
如果对某个$n \ge 0$，态射$f : X \to S$可以写成如下复合，就称它为**射影态射**。
$$ X \xrightarrow{\ i\ } \mathbb{P}^n_S \xrightarrow{\ \pi\ } S $$ {#eq:prj-factor}
其中$i$是闭浸入，$\pi$是投影。这时我们说$X$在$S$上是*射影的*。当$S = \operatorname{Spec} A$时，我们说“在$A$上是射影的”。
:::

如@fig:prj-factor所示，$i$在$X$上给出坐标。定义仅要求这样的$i$存在。这并非数据的一部分。

::: figure fig:prj-factor {fig=g13-prj-factor width=0.95}
一个射影态射。概形$X$是$\mathbb{P}^n_S$的闭子概形，$f$是投影。$X$在点$s$上的纤维是$\kappa(s)$上射影空间的闭子概形。
:::

::: theorem thm:prj-projective-proper (射影态射是紧合的) {lean="none: the statement uses projective morphisms, which this library has not stated yet"}
每一个射影态射都是紧合的。
:::

::: proof
闭浸入$i$是真态射（@prop:vlc-finite-proper），$\pi$也是真态射（@thm:prj-space-proper）。真态射的复合仍是真态射（@prop:vlc-proper-rules）。
:::

这是本卷前半部分的主要结果。它给出了许多紧合态射，而检验方法就是寻找齐次方程。由@prop:vlc-image可知，从$S$上的射影概形到$S$上的分离概形的每个态射，其像都是闭集。

::: corollary cor:prj-projective-affine (在环上的射影方案) {lean="none: the statement uses projective morphisms, which this library has not stated yet"}
考虑分次$A$-代数$S_\bullet$：它们由有限多个次数为$1$的元素在$S_0$上生成，且$A \to S_0$是满射。一个在$A$上的概形$X$如果在$A$上是射影的，当且仅当对其中某一个有$X \cong \operatorname{Proj} S_\bullet$。
:::

::: proof
由@thm:prj-saturation可知，$\mathbb{P}^n_A$的每个闭子概形都形如$\operatorname{Proj} A[x_0, \dots, x_n]/I$，其中$I$是齐次理想。反之，设$s_0, \dots, s_n$在$S_0$上生成$S_\bullet$，且次数为$1$。满足$x_i \mapsto s_i$的同态$A[x_0, \dots, x_n] \to S_\bullet$是满射，且@prop:prj-maps给出到$\mathbb{P}^n_A$的闭浸入。
:::

::: remark rem:prj-wider (更宽泛的定义)
Grothendieck 允许用$S$上有限型拟凝聚层的射影丛，来代替$\mathbb{P}^n_S$（见@grothendieck1961a，定义 5.5.2）。当$S$是仿射时，两种定义一致（见@grothendieck1961a，注 5.5.4）。一般来说，他的种类更大。当你在使用其他书中的定理时，要注意查看其定义。
:::

## Segre 嵌入

两个射影空间的乘积一般不是射影空间，但它是一个更大射影空间的闭子方案。设$N = (m + 1)(n + 1) - 1$，并设$z_{ij}$，其中$0 \le i \le m$和$0 \le j \le n$是$\mathbb{P}^N$上的坐标。

::: proposition prop:prj-segre (Segre 嵌入以及射影态射的规则) {lean="none: the statement uses projective morphisms, which this library has not stated yet"}
设$S$为一个方案。

1. 规则$\big( (x_i), (y_j) \big) \mapsto (x_iy_j)$定义了一个闭浸入$\sigma : \mathbb{P}^m_S \times_S \mathbb{P}^n_S \to \mathbb{P}^N_S$。它的像是满足下列方程的闭子概形
$$ z_{ij}z_{kl} = z_{il}z_{kj} \qquad (0 \le i, k \le m, \ 0 \le j, l \le n) . $$ {#eq:prj-segre}
2. 一个射影态射的基变换仍是射影的。
3. 两个射影态射的复合仍是射影的。
:::

::: proof
1. 闭浸入在基变换下保持，方程也是如此。所以设$S = \operatorname{Spec}\mathbb{Z}$。设$U_i$、$V_j$和$W_{ij}$分别为满足$x_i \ne 0$、$y_j \ne 0$和$z_{ij} \ne 0$的部分。乘积$U_i \times V_j$是仿射的，它的环$B_{ij}$是满足$k \ne i$的$x_k/x_i$与满足$l \ne j$的$y_l/y_j$的多项式环。在这一部分上，由所有$(x_k/x_i)(y_l/y_j)$组成的向量有一个分量等于$1$，因此它给出到$\mathbb{P}^N$的态射（@lem:schm-vector-map）。在两部分的交集上，这两个向量相差一个单位。因此这些态射粘合成$\sigma$。

在$U_k \times V_l$上，$W_{ij}$的原像是$(x_i/x_k)(y_j/y_l)$为单位的点集，它正是$U_i \times V_j$中的那一部分。因此$\sigma^{-1}(W_{ij}) = U_i \times V_j$，并且在那里$\sigma$由下式给出
$$ \mathbb{Z}\Big[ \frac{z_{kl}}{z_{ij}} \Big] \to B_{ij} , \qquad \frac{z_{kl}}{z_{ij}} \mapsto \frac{x_k}{x_i} \cdot \frac{y_l}{y_j} . $$ {#eq:prj-segre-pieces}
这是满射：取$l = j$或$k = i$。因此，$\sigma$在每个$W_{ij}$上是闭浸入，故是闭浸入。方程@eq:prj-segre对$z_{ij} = x_iy_j$成立。在$W_{ij}$上它们给出$z_{kl}/z_{ij} = (z_{kj}/z_{ij})(z_{il}/z_{ij})$。在模去这些关系后，左边的环由$z_{kj}/z_{ij}$和$z_{il}/z_{ij}$生成，而它们映射到$B_{ij}$的独立变量。因此，这些方程生成了核。

2. 对于$S' \to S$，@eq:prj-factor的基变更为$X \times_S S' \to \mathbb{P}^n_{S'} \to S'$，左边有一个闭浸入（@prop:fpr-immersions）。

3. 设$X \to Y$通过闭浸入$X \to \mathbb{P}^m_Y$分解，$Y \to S$通过闭浸入$Y \to \mathbb{P}^n_S$分解。我们有$\mathbb{P}^m_Y = \mathbb{P}^m_S \times_S Y$。这样就得到闭浸入
$$ X \to \mathbb{P}^m_S \times_S Y \to \mathbb{P}^m_S \times_S \mathbb{P}^n_S \xrightarrow{\ \sigma\ } \mathbb{P}^N_S . $$ {#eq:prj-composition}
它们的复合是在$S$上的闭浸入。
:::

对于簇，第 1 部分是@prop:mrat-segre。新内容是：这些方程在每个基上都成立，例如模每个素数也成立。@exr:prj-product对乘积$X \times_S Y$使用同一个嵌入。

::: example ex:prj-diagonal (直线的对角线)
设 $m = n = 1$。塞格雷嵌入使 $\mathbb{P}^1_S \times_S \mathbb{P}^1_S$ 成为 $\mathbb{P}^3_S$ 中的二次曲面$z_{00}z_{11} = z_{01}z_{10}$。对角线的方程是 $x_0y_1 = x_1y_0$。在 $U_0 \times V_0$ 上，这表示 $x_1/x_0 = y_1/y_0$；在 $U_0 \times V_1$ 上，这表示 $(x_1/x_0)(y_0/y_1) = 1$。在坐标 $z_{ij}$ 下，方程是 $z_{01} = z_{10}$。因此，对角线是二次曲面的一个平面截面。它是二次曲线$z_{00}z_{11} = z_{01}^2$，且 $(x_0 : x_1)$ 映到 $(x_0^2 : x_0x_1 : x_1^2)$。
:::

::: check chk:prj-projective
1. 为什么 $\mathbb{A}^1_S \to S$ 在 $S \ne \emptyset$ 时不是射影的？请用一个结论，不要用定义。
2. 如果去掉重复项和 $0 = 0$，对 $m = 1$ 和 $n = 2$ 有多少个方程@eq:prj-segre？
3. 设$X$在$S$上是射影的，且$Z$是$X$的一个闭子方案。$Z$在$S$上是射影的吗？
4. 环 $S_\bullet = k[x][y]$，其中 $\deg x = 0$ 和 $\deg y = 1$，在 $S_0$ 上由 $1$ 次元素生成。$\operatorname{Proj} S_\bullet$ 在 $k$ 上是射影的吗？
:::
