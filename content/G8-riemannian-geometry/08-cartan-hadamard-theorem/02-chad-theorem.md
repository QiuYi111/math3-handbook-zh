---
title: 定理
---

::: theorem thm:chad-cartan-hadamard (卡坦与哈达玛)
设$M$为一个完备连通的黎曼流形，满足$K \le 0$，且设$p \in M$。

1. 指数映射 $\exp_p \colon T_pM \to M$ 是一个覆叠映射。
2. 若$M$也是单连通的，则$\exp_p$是微分同胚。每两个点$q, r \in M$由一条唯一的测地线$c \colon [0, 1] \to M$连接。它是从$q$到$r$的最短曲线，至多在参数上成立。
:::

这是**Cartan-Hadamard定理**。*思路*：将度量回拉至$T_pM$。经过$0$的直线则是测地线，因此新度量是完备的。从完备流形到局部等距映射是一个覆叠。

::: proof
对于1，$\exp_p$在$T_pM$上定义，因为$M$是完备的。由@eq:chad-expand可知，其导数在每个$v$处是单射的，所以$\exp_p$是一个局部微分同胚。因此$\hat{g} = \exp_p^* g$是$T_pM$上的黎曼度量，且$\exp_p \colon (T_pM, \hat{g}) \to (M, g)$是一个局部等距映射。曲线$t \mapsto tv$映射到$M$的测地线，所以它们是$\hat{g}$的测地线。这些曲线对所有$t$都有定义，且都是从$0$出发的$\hat{g}$的测地线。由@thm:hori-hopf-rinow知，(a)蕴含(d)，$\hat{g}$是完备的。由@thm:hori-covering知，$\exp_p$是覆盖映射。

对于 2，单连通空间被一个连通空间覆盖，则覆盖映射是同胚（@cor:covr-simply-connected-lift）。双射的局部微分同胚就是微分同胚。点$p$是任意的，所以取$p = q$。从$q$到$r$的测地线$c \colon [0, 1] \to M$是满足$\exp_q v = r$的曲线$c(t) = \exp_q(tv)$，而且这样的$v$恰好只有一个。由@thm:hori-hopf-rinow，从$q$到$r$存在一条最短曲线，并且它是测地线。所以它就是$c$。
:::

两个假设都是必需的。不含一点的平面具有$K = 0$，但$\exp_p$在$T_pM$的全体上未定义。球面是完备的，但不存在$\exp_p$将整个球面$|v| = \pi$映射到一个点。

## 哪些流形具有这样的度量？

::: corollary cor:chad-group (拓扑)
设$M$为一个维度为$n \ge 1$、具有$K \le 0$的完备连通流形。它的universal cover与$\mathbb{R}^n$微分同胚。若$M$是紧致的，则$\pi_1(M)$为无穷的。
:::

::: proof
度量提升到universal cover $\tilde{M}$，且该提升是完整的（@cor:hori-covering-complete），具有 $K \le 0$。因此 $\tilde{M}$与 $\mathbb{R}^n$微分同胚。若 $\pi_1(M)$是有限的，则覆盖空间 $\tilde{M} \to M$有有限个层。对于紧致的 $M$，空间 $\tilde{M}$将是紧致的，但 $\mathbb{R}^n$并非如此。
:::

::: example ex:chad-no-metric (没有这样的度量的流形)
一个紧致流形上的度量是完备的。因此，这些流形根本不存在具有$K \le 0$的度量。

$S^n$对于$n \ge 2$（@prop:fgrp-sphere）和$\mathbb{C}P^n$对于$n \ge 1$（@ex:cw-presentations）都是单连通且紧致的。$\mathbb{R}P^n$、$n \ge 2$的群有两个元素。

$S^1 \times S^2$具有无穷群$\mathbb{Z}$，但其universal cover是$\mathbb{R} \times S^2$。这个空间同伦于$S^2$，所以$H_2(\mathbb{R} \times S^2) \cong \mathbb{Z}$（@thm:exc-spheres）。但$H_2(\mathbb{R}^3) = 0$，因此该覆盖空间不与$\mathbb{R}^3$同胚。
:::

::: example ex:chad-flat-manifolds (具有此类度量的流形)
扁环面$\mathbb{R}^n/\mathbb{Z}^n$具有$K = 0$，而$\exp_0$是投影$\mathbb{R}^n \to \mathbb{R}^n/\mathbb{Z}^n$。映射$\alpha(x, y) = (x + \frac{1}{2}, -y)$和$\beta(x, y) = (x, y + 1)$作用于$\mathbb{R}^2$，生成一个作用恰当且无不动点的等距群，其商空间是一个带有平坦度量的克莱因瓶。每个闭合定向曲面的亏格为$g \ge 2$时，都存在一个具有$K = -1$的度量，该度量在第十章中由多边形构造得出。@fig:chad-cover展示了$g = 2$的覆盖结构。
:::

::: figure fig:chad-cover {fig=g8-chad-cover width=1.0}
(a) 把$\mathbb{H}^2$在圆盘模型中分割成角为$\frac{\pi}{4}$的八边形。(b) 将一个八边形对边粘合，得到亏格为$2$的曲面。(b) 中的闭路$a$和$b$是经过$p$、长度为$3.057$的闭测地线。它们从 (a) 中的$p$提升后，终点分别是不同的点$ap$和$bp$；而闭路$a$绕行两圈后，终点为$a^2p$。
:::

这个定理并不是说群决定了$M$。它说的是，拓扑上别的东西都没有了：$M$在某个自由作用的群作用下是$\mathbb{R}^n$。G10 定义了高阶同伦群。覆盖不改变它们，所以当$M$满足$K \le 0$时，它们全都是平凡的。

::: check chk:chad-theorem
1. 证明在何处使用了$M$的完备性，以及在何处使用了$K \le 0$的完备性？
2. $S^2 \times \mathbb{R}$是否有以$K \le 0$为度量的完备度量？
3. 该定理对于维数为$1$的连通流形说了什么？
:::
