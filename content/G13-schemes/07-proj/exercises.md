---
title: 练习
---

::: exercise exr:prj-clear {level=1}
求点$(3/4 : 5/6 : 1)$的原始整数向量。在模哪些素数时，该点的一个坐标变为$0$？给出此时的约化。
:::

::: exercise exr:prj-point {level=1}
设$k$为域，设$x$的次数为$1$。描述概形$\operatorname{Proj} k[x]$和$\operatorname{Proj} k[x]/(x^2)$。
:::

::: exercise exr:prj-conic-pieces {level=1}
设$C = \operatorname{Proj} A[x, y, z]/(xz - y^2)$定义在环$A$上。计算各片$D_+(x)$、$D_+(y)$和$D_+(z)$的环。其中哪两片覆盖$C$？它们如何粘合？
:::

::: exercise exr:prj-irrelevant {level=1}
证明$(x, y)$是$k[x, y]$中唯一不属于$\operatorname{Proj} k[x, y]$的点的齐次素理想。对于环$A$，$A[x, y]$中的哪些齐次素理想被排除？
:::

::: exercise exr:prj-intersection {level=2}
设$f$和$g$是分次环中次数为正的齐次元素。

1. 证明$D_+(f) \cap D_+(g) = D_+(fg)$。
2. 设$f$和$g$次数相同。证明$D_+(f + g) \subseteq D_+(f) \cup D_+(g)$，并举一例说明不等式两边可以不同。
:::

::: exercise exr:prj-empty {level=2}
证明$\operatorname{Proj} S_\bullet$为空，当且仅当$S_+$的每个元素都是幂零的。举例说明$\operatorname{Proj} S_\bullet$为空，但理想$S_+$的任何幂都不是$0$。
:::

::: exercise exr:prj-p112 {level=2}
设$k$代数闭。证明$\mathbb{P}_k(1, 1, 2)$恰有一个闭点$q$，使得向量空间$\mathfrak{m}_q/\mathfrak{m}_q^2$的维数大于$2$。这与特征有关吗？
:::

::: exercise exr:prj-saturate {level=2}
求$I = (x^2y, xy^2)$在$k[x, y]$中的饱和。$I$与$I^{\mathrm{sat}}$从哪个次数起一致？它们定义$\mathbb{P}^1_k$的哪个闭子概形？
:::

::: exercise exr:prj-product {level=2}
设$X$和$Y$在$S$上射影。证明$X \times_S Y$在$S$上射影。再设$S = \operatorname{Spec} k$、$X = V_+(x_0x_1) \subset \mathbb{P}^1_k$、$Y = \mathbb{P}^1_k$，求$X \times Y$在$\mathbb{P}^3_k$中的像的方程。
:::

::: exercise exr:prj-segre-product {level=3}
设$S_\bullet$和$T_\bullet$是$A$上的分次$S_0 = T_0 = A$代数，满足$A$，都由次数为$1$的元素生成（生成元可以有限个，也可以无限个）。令$R_\bullet = \bigoplus_n S_n \otimes_A T_n$。证明$\operatorname{Proj} R_\bullet \cong \operatorname{Proj} S_\bullet \times_{\operatorname{Spec} A} \operatorname{Proj} T_\bullet$。
:::

::: exercise exr:prj-graph {level=3}
设$X$和$Y$在域$k$上射影。证明每个$k$-态射$u : X \to Y$都是射影态射。你用到了$Y$的什么性质？
:::

::: exercise exr:prj-p23 {level=3}
证明：对每个环$A$，有$\mathbb{P}_A(2, 3) \cong \mathbb{P}^1_A$。次数为$2$和$3$的环$A[x, y]$不在次数$1$生成。哪个次数的倍数能解决这个问题？
:::

::: exercise exr:prj-finite {level=3}
设$B$是有限$A$-代数。证明$\operatorname{Spec} B$在$A$上射影。然后不用@prop:prj-quasi-proper再证一次：找齐次理想$I$，使$\operatorname{Proj} A[x_0, \dots, x_r]/I$与$\operatorname{Spec} B$同构，并证明不存在满足$x_0 = 0$的点。
:::

::: exercise exr:prj-principal {level=3}
设$f$是环$A$中的非零因子。证明$\operatorname{Spec} A$沿$(f)$的吹胀是同构。$\operatorname{Spec} k[x, y]/(xy)$沿$(x)$的吹胀是什么？
:::

::: exercise exr:prj-hilbert {level=3}
设$k$为域，$S_\bullet = k[x, y]$。设$Z$是$\mathbb{P}^1_k$中由$I$定义的闭子概形，令$P_Z$为$S_\bullet/I$的希尔伯特多项式（@thm:hsam-hilbert）。

1. 证明$P_Z$只依赖于$Z$。
2. 设$d \ge 1$。证明$F \mapsto \operatorname{Proj} S_\bullet/(F)$是从次数为$d$的非零齐次多项式（相差$k^\times$中的一个因子视为相同）到满足$P_Z = d$的闭子概形$Z$的双射。
:::

::: exercise exr:prj-chow {level=4 source=grothendieck1961a}
设$S$为诺特概形，$X$是$S$上分离且有限型的整概形。证明存在$S$上的拟射影整概形$X'$、射影满$S$-态射$\pi : X' \to X$以及非空开集$U \subseteq X$，使$\pi^{-1}(U) \cong U$。证明：若$X$在$S$上固有，则$X'$在$S$上射影。
:::

::: exercise exr:prj-compute {level=2 compute=true}
设$\mathbb{F}_p$上的$C \subset \mathbb{P}^3$是扭三次曲线，其理想为$I = (x_0x_2 - x_1^2, \ x_1x_3 - x_2^2, \ x_0x_3 - x_1x_2)$。从点$(1 : 0 : 0 : 0)$、$(0 : 1 : 0 : 0)$和$(1 : 0 : 0 : 1)$把$C$投影到$\mathbb{P}^2$，所用的坐标分别为$(x_1 : x_2 : x_3)$、$(x_0 : x_2 : x_3)$和$(x_1 : x_2 : x_0 - x_3)$。对$p = 7$和$p = 101$，用$\mathbb{F}_p$上的线性代数，求出$\mathbb{P}^2$上在像上取值为$0$的次数至多$3$的形式。这里，一个形式在像上是$0$，是指它沿$(s : t) \mapsto (s^3 : s^2t : st^2 : t^3)$的拉回作为$s$和$t$的多项式是$0$。只在$\mathbb{F}_p$上的点取零还不够。把$\mathbb{P}^2(\mathbb{F}_p)$中的零点与$C(\mathbb{F}_p)$的点的像作比较。
:::

::: exercise exr:prj-lean {level=2 lean=true}
在 Lean 中证明：闭浸入与固有态射的复合是固有的。由此推出：若$S_\bullet$是$S_0$上的有限生成代数，则$\operatorname{Proj} S_\bullet$是$\operatorname{Spec} S_0$上固有的闭子概形。
:::

::: lean exr:prj-lean
:::

## 讨论

1. 一位朋友说$\operatorname{Proj}$是齐次理想的$\operatorname{Spec}$。哪些说法正确？引入无关理想失去了什么？
2. 理想$(x)$和$(x^2, xy)$不同，却给出同一个点。这是语言的缺陷，还是有用之处？
3. 要证明一个态射是固有的，你更愿意用嵌入$\mathbb{P}^n_S$，还是赋值判别法？为每种方法各举一例。

项目：选一个曲面$uy = x^m$，找出$k[x, y]$中的理想，使其吹胀以这个曲面作为一片。再吹胀它的奇点，继续下去，直到所有片都是平面。
