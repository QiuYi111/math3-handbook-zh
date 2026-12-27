---
title: 可定向超曲面
---

$\mathbb{R}^3$中的球面与环面都有向外的单位法向量，我们能在空间中构造的每个闭曲面似乎也都如此。N2中的莫比乌斯带没有连续的法向量，但它有边界。本节证明：每一个没有边界的紧致超曲面$\mathbb{R}^n$都是可定向的，并把$\mathbb{R}^n$分成内部和外部。所用的工具是第4章中关于模$2$计数的方法。

## 法向量场

$\mathbb{R}^n$的一个超曲面，是一个维数为$n - 1$的嵌入子流形$M$（@def:sie-embedded-submanifold）。在每一点$p \in M$处，法线$(T_pM)^\perp$上有两个单位向量。与$T_pM$垂直的单位向量$\nu$可对$T_pM$进行定向：若$(\nu, v_1, \dots, v_{n-1})$是$\mathbb{R}^n$的一个正向基，则基$(v_1, \dots, v_{n-1})$称为正向基。这两个单位法向量给出$T_pM$的两种定向。

::: proposition prop:stk-level-set-orientable (法向量场与水平集) {lean="none: this library has orientations and volume forms, but not this result"}
1. 具有连续单位法向量场$N$的超曲面$M \subseteq \mathbb{R}^n$是可定向的；若$N$是光滑的，则$\mu = (i_N \, dx^1 \wedge \dots \wedge dx^n)|_M$是正的体积形式。
2. 若$c$是定义在开集$U \subseteq \mathbb{R}^n$上的光滑函数$f \colon U \to \mathbb{R}$的正则值，则水平集$f^{-1}(c)$是可定向的，其法向量为$N = \nabla f / |\nabla f|$。
:::

::: proof
1. 在每个点附近，一个切片图（@thm:sie-slice-chart）给出了$M$的一个定义域连通的图卡。在这个图卡上，$\det(N, \partial_1, \dots, \partial_{n-1})$连续且从不取$0$，因此它保持一个符号，该图卡是正的或负的。所以$N$的逐点定向是连续的。形式$\mu$在一组基上取值为$\det(N, v_1, \dots, v_{n-1})$，这里的基是$T_pM$的基，并且它在正基上取正值。
2. 该水平集是一个超曲面（@thm:sie-regular-level-set），其切空间为$\ker df_p = (\nabla f(p))^\perp$。因此$N$是光滑的单位法向量场，第1部分适用。
:::

球面$S^{n-1} = f^{-1}(1)$（其中$f(x) = |x|^2$）取$N(p) = p$，即外向定向。旋转环面是水平集$(\sqrt{x^2 + y^2} - R)^2 + z^2 = r^2$，它是$0 < r < R$在去掉$z$轴的开集上的正则水平集，因此是可定向的。

## 模 2 的计数

设紧致超曲面$M \subseteq \mathbb{R}^n$满足$n \ge 2$，取一点$x \notin M$，令
$$ u_x \colon M \to S^{n-1}, \qquad u_x(q) = \frac{q - x}{|q - x|} , \qquad W(x) = \deg_2 u_x \in \{0, 1\} . $$ {#eq:stk-winding}
值$W(x)$是@def:pou-mod2-degree对模$2$的度数，因为$M$是紧致的，而$S^{n-1}$是连通且维数相同的。点$q$位于$u_x^{-1}(y)$中，当且仅当它在从$x$出发、方向为$y$的射线上。映射$du_x$在$q$处是满射，当且仅当$y \notin T_qM$成立，即射线在$q$处以横截方式穿过$M$。因此，对于一个正则值$y$，$W(x)$是射线从$x$出发、方向为$y$与$M$相交的点的个数的奇偶性。图@fig:stk-hypersurface展示了一条射线穿过曲面三次的情形。

::: figure fig:stk-hypersurface {fig=g4-stk-hypersurface width=1.0}
模 $2$的计数。（a）一个位于 $\mathbb{R}^3$中的紧致曲面，形状像豆子，内部有一个点 $x$，从点 $x$引出的一条射线穿过它三次，因此 $W(x) = 1$。（b）一个平面截面：从外部一点引出的射线穿过曲线两次，从内部一点引出的射线穿过曲线一次或三次。
:::

::: lemma lem:stk-crossing (计数在$M$处发生变化。) {lean="none: the proof is long and is left to a later pass"}
设$M \subseteq \mathbb{R}^n$为一个紧致超曲面，$n \ge 2$。

1. $W$在$\mathbb{R}^n \setminus M$的每个连通分支上为常数，且当$|x|$很大时$W(x) = 0$。
2. 存在$s_0 > 0$，使得对每个$p \in M$、在$p$处的每个单位法向量$\nu$以及$0 < |t| \le s_0$，点$p + t\nu$都不在$M$上。
3. 对每个$p \in M$以及在$p$处的每个单位法向量$\nu$，当$0 < s \le s_0$时，$W(p + s\nu) \ne W(p - s\nu)$。
:::

::: proof
1. 如果$x$和$x'$位于一个不与$M$相交的球内，则$H(q, t) = u_{(1 - t)x + tx'}(q)$是从$u_x$到$u_{x'}$的光滑同伦，因此$W(x) = W(x')$由@thm:pou-mod2-degree得出。所以$W$在局部是常数，并且在连通分支上为常数。若$M$位于半径为$R$且以$|x| > R$为中心的球内，则$u_x$避开$x/|x|$，因为从$x$出发沿该方向的射线始终在球外。此值是正则的且无反像，所以$W(x) = 0$。

在一点$p \in M$附近，作旋转和平移，使得$p = 0$和$T_pM = \mathbb{R}^{n-1} \times \{0\}$成立。由@thm:sie-slice-chart及隐函数定理（@thm:implicit-function），存在$\delta > 0$，使得在柱体$C = \{|x'| < \delta, |x_n| < \delta\}$中，$M$是光滑函数$h$的图像，满足$h(0) = 0$、$|h| < \delta/4$和$|\nabla h| < 1/4$。

2. 假设不成立。那么存在$q_k \ne q_k'$的$M$上的点$q_k' - q_k = t_k \nu_k$，$\nu_k$在$q_k$处的单位法向量为$t_k \to 0$。由紧致性，可假设$q_k \to p$和$\nu_k \to \nu$，在$p$处有单位法向量。在$p$的圆柱体中，连接图上两点的弦具有$|\Delta x_n| \le |\Delta x'|/4$，因此其方向远离$\pm\nu = \pm e_n$。这与$(q_k' - q_k)/|t_k| = \pm\nu_k \to \pm\nu$矛盾。

3. 取$p$处的柱体，其中$\nu = e_n$，并取$x_\pm = \pm(\delta/2) e_n$。由@thm:pou-sard可知，$u_{x_+}$存在正则值$y$，满足$|y - e_n| < 1/8$。令$x_-' = x_+ - \delta y$，并对$0 \le t \le \delta$令$\sigma(t) = x_-' + ty$。把$\sigma(t)$和$y$的前$n - 1$个坐标记为$\sigma_{x'}(t)$和$y'$。函数$g(t) = \sigma_n(t) - h(\sigma_{x'}(t))$满足$g(0) < 0 < g(\delta)$和$g' = y_n - \nabla h \cdot y' > 0$。因此$\sigma$与$M$恰好横截地交于一点$q$。从$x_-'$出发、方向为$y$的射线，就是这条线段再接上从$x_+$出发的射线。所以$u_{x_-'}^{-1}(y) = u_{x_+}^{-1}(y) \cup \{q\}$，$y$是$u_{x_-'}$的正则值，且$W(x_-') \ne W(x_+)$。当$s \le \min(s_0, \delta/2)$时，从$x_+$到$s e_n$的线段，以及从$x_-'$经$x_-$到$-s e_n$的线段，都位于$C$中图像的上方和下方。所以由第1部分得$W(se_n) \ne W(-se_n)$；而对更大的$s \le s_0$，点$p \pm s\nu$可用不碰到$M$的线段与这些点相连，这由第2部分得出。
:::

## 紧致超曲面是可定向的。

::: theorem thm:stk-compact-hypersurface (紧致超曲面是可定向的) {lean="none: the proof is long and is left to a later pass"}
$\mathbb{R}^n$中每个无边界的紧致超曲面$M$都是可定向的。
:::

::: proof
只需对每个分支定向即可，因此设 $M$ 是连通的，并假设它不可定向。固定 $p \in M$ 以及在 $p$ 处的一个单位法向量 $\nu_0$。沿着从 $p$ 出发的一条路径 $c \colon [0, 1] \to M$，单位法向量可以通过一种方式延拓。把 $[0, 1]$ 切成若干短段，使其像位于带有连续单位法向量场的连通集合中。在每一段上选择与前一段在公共端点处一致的那个场。如果延拓到 $c(1)$ 处的法向量不依赖于路径，那么它将是 $M$ 上的连续单位法向量场，那么由 @prop:stk-level-set-orientable 可知它是可定向的。所以，$p$ 处的某个环路 $c$ 把 $\nu_0$ 带到 $\nu(1) = -\nu_0$。

令$\sigma(t) = c(t) + s_0 \nu(t)$，其中$s_0$来自@lem:stk-crossing。这是从$p + s_0 \nu_0$到$p - s_0 \nu_0$的一条道路，且由引理第2部分，它不碰到$M$。所以由第1部分得$W(p + s_0 \nu_0) = W(p - s_0 \nu_0)$，这与第3部分矛盾。
:::

证明的思想是：从超曲面的一侧离开、再从另一侧回来，走这样一条路径。这一思想归功于 Samelson [@samelson1969]。Samelson 对$\mathbb{R}^n$的每个闭子集超曲面证明了这一结论；本章沿用他的思想证明了紧致的情形。证明没有用到积分，也没有用到模$2$度数之外的拓扑知识。由于$\mathbb{R}P^2$是紧致的且不可定向（@prop:stk-projective），所以它不是$\mathbb{R}^3$的超曲面，这正是第4章在 Whitney 嵌入定理之后所预告的。克莱因瓶是平面在映射$(t, v) \mapsto (t + 2\pi, -v)$和$(t, v) \mapsto (t, v + 2\pi)$下的商，其中包含条带$|v| < \pi/2$的像，即一个开莫比乌斯带。因此它不可定向，也不是$\mathbb{R}^3$的超曲面。N2中的开莫比乌斯带是$\mathbb{R}^3$的超曲面，但它不是紧致的。

## Jordan-Brouwer 分离定理

这个计数$W$还能区分$M$的内部和外部。这就是**Jordan-Brouwer 分离定理**。

::: theorem thm:stk-jordan-brouwer (Jordan-Brouwer 分离定理) {lean="none: Mathlib has no Jordan-Brouwer separation theorem"}
设$M$是$\mathbb{R}^n$中无边界、连通且紧致的超曲面，$n \ge 2$。则$\mathbb{R}^n \setminus M$恰好有两个连通分支：一个有界的分支，即内部，其中$W = 1$；一个无界的分支，即外部，其中$W = 0$。集合$M$是这两个分支的边界。
:::

::: proof
由@thm:stk-compact-hypersurface可知，$M$有连续的单位法向量场$N$。两个集合$M_\pm = \{p \pm tN(p) : p \in M, \ 0 < t \le s_0\}$都是$M \times (0, s_0]$的像，所以是连通的，且不碰到$M$。因此每个集合都落在某个连通分支中，而且这两个分支不同，因为$W$在它们之间相差@lem:stk-crossing。

设$U$是任意连通分支。它的边界包含在$M$中，且不为空，因为$U \ne \mathbb{R}^n$。设$p$是$U$的一个边界点。在@lem:stk-crossing的证明中位于$p$处的柱形$C$中，位于图上方和下方的点分别构成两个连通集，它们分别含有$M_+$和$M_-$中的点。这两个连通集之一与$U$相交，所以$U$含有$M_+$或$M_-$。所以恰有两个连通分支。$M$的每个点都是$M_+$和$M_-$中点的极限，所以$M$是这两个分支各自的边界。在某个大球之外，$\mathbb{R}^n$去掉该球后仍连通且满足$W = 0$，所以它位于含有$W = 0$的无界分支中。另一个分支位于该球内。
:::

Jordan于1887年提出并证明了情形$n = 2$的情形[@jordan1887]，Brouwer于1911年在$\mathbb{R}^n$中证明了拓扑球面情形的结论[@brouwer1911c]。对于光滑超曲面，上述证明已经足够了。值$W(x)$是穿越次数的奇偶性，就像计算机程序中用测试判断一个点是否位于闭合多边形内部时所用的那样。

::: check chk:stk-hypersurfaces
1. 求双曲面$x^2 + y^2 - z^2 = 1$的单位法向量场。
2. 设$M$为$\mathbb{R}^2$中的单位圆，且$x = (0.5, 0)$。数出从$x$出发、沿方向$(0, 1)$的射线与$M$的交点个数，并求出$W(x)$。
3. 为何@thm:stk-compact-hypersurface的证明对$\mathbb{R}^3$中的闭莫比乌斯带不成立？
:::
