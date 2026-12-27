---
title: 给原像定向
---

符号定理是关于约定的陈述。我们在这里一次性固定这些约定，本节末尾的表格逐一列出。向量空间$V$的一个定向是一类基，其中任意两个基之间的变换满足$\det > 0$（@def:stk-orientation）。当$V = \{\mathbf{0}\}$时，定向是一个符号：$+1$或$-1$。相反定向记作$-V$和$-M$。

## 带次序的和

设 $V = A \oplus B$，其中 $\dim A = a$，$\dim B = b$。若 $A$ 和 $B$ 已定向，则$A$的一组正基接上$B$的一组正基，就是$V$的一组正基。若 $A$ 或 $B$ 的维数为$0$，则再乘上它的符号。因此，三个空间中两个的定向决定第三个的定向。次序很重要。要把$B$移到$A$前面，它的每个$b$个向量都要越过$a$个向量，所以
$$ B \oplus A = (-1)^{ab} \, A \oplus B . $$ {#eq:oint-swap}

## 规则

本节中，$X$是定向流形，可以带边也可以不带边；$N$是带边流形；$Z \subseteq N$是余维数为$k$的带边子流形。映射$f \colon X \to N$光滑，满足$f \pitchfork Z$和$\partial f \pitchfork Z$，并且$W = f^{-1}(Z)$。由@thm:trnv-preimage-boundary可知，$W$是带边流形，$\partial W = W \cap \partial X$，而$T_xW$是$T_{f(x)}Z$在$df_x$下的原像。因此，$df_x$给出一个单射映射
$$ T_xX / T_xW \longrightarrow T_{f(x)}N / T_{f(x)}Z . $$ {#eq:oint-normal-iso}
由横截性，它是满射。我们称$T_zN / T_zZ$为$Z$在$z$处的法空间。法丛的一个定向，是给每个法空间定一个定向，并让这些定向随$z$连续变化。

::: definition def:oint-preimage-orientation (原像定向) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$Z$的法丛已定向。在点$x \in W$处，选取$T_xW$在$T_xX$中的一个补空间$H$。由@eq:oint-normal-iso，$df_x$把$H$同构地映到$Z$的法空间上，这就给$H$一个定向。$W$的**原像定向**是$T_xW$的如下定向：
$$ T_xX = H \oplus T_xW . $$ {#eq:oint-normal-first}
如果$N$和$Z$有定向，则$z$处的法空间获得补空间$\nu$的定向，该补空间是$T_zZ$的$T_zN = \nu \oplus T_zZ$。
:::

换句话说：法空间排在最前面。*$H$的选取无关紧要。* 设$h_1, \dots, h_k$是$H$的一组基，$H'$是另一个补空间。在法空间中像相同的向量$h_i' \in H'$，满足$h_i' = h_i + w_i$，其中$w_i \in T_xW$。因此，从$(h, w)$到$(h', w)$的变换，其行列式为$1$。同样，法空间的定向也不依赖$\nu$。*它随点连续变化。* 在$z \in Z$附近，存在淹没$\Phi \colon U \to \mathbb{R}^k$，使得$Z \cap U = \Phi^{-1}(\mathbf{0})$，并且在法空间上（反射后）为正；当$k = 0$时，符号局部不变。在$x$附近，有$W = (\Phi \circ f)^{-1}(\mathbf{0})$，并且有光滑向量场$h_i$满足$d(\Phi \circ f)(h_i) = \mathbf{e}_i$。它们在$x$附近的每一点张成补空间$H$。

最重要的情形是$\dim X = k$。这时$W$由若干点组成，$H = T_xX$，而点的定向是一个符号。取$\nu = df_x(T_xX)$，它是$T_zZ$的补空间。如果$N$和$Z$已定向，规则变为：点$x$的定向为
$$ \text{the sign } +1 \text{ exactly if } df_x(T_xX) \oplus T_zZ = T_zN \text{ as oriented spaces,} \qquad z = f(x) . $$ {#eq:oint-sign}
先写$df_x(T_xX)$的一组正基，再写$T_zZ$的一组正基，然后取行列式的符号。@fig:oint-orientation(a) 在平面上展示了这一点。

::: figure fig:oint-orientation {fig=g9-oint-orientation width=0.95}
(a)$Z$的法向量$\mathbf{n}$和切向量$\mathbf{z}$构成平面的正基$(\mathbf{n}, \mathbf{z})$。$X$在点$+1$处沿$\mathbf{n}$的方向穿过，在点$-1$处逆着它穿过。(b) 原像$W$终止于$\partial X$上。因为$(H, W)$为正，它的定向就是箭头的方向。外指向量$\mathbf{n}$与$W$相切，但方向与箭头相反，所以终点在$\partial W$中的符号为$-1$。在$\partial X$中它的符号为$+1$，因为$(\mathbf{n}, H)$为正。
:::

::: example ex:oint-sphere (球面)
设 $f \colon \mathbb{R}^{n} \to \mathbb{R}$，$f(\mathbf{x}) = |\mathbf{x}|^2$，$Z = \{1\}$，符号为$+1$。则$W = S^{n-1}$，并且$H$由$\mathbf{x}$张成，因为$df_{\mathbf{x}}(\mathbf{x}) = 2 > 0$。因此，$T_{\mathbf{x}}S^{n-1}$的基$w$为正，当且仅当$(\mathbf{x}, w)$在$\mathbb{R}^n$中为正。向量$\mathbf{x}$指向球外，所以原像定向就是$S^{n-1}$作为球的边界的定向。本章中，球面总是采用这个定向。
:::

## 原像的边界

集合$\partial W$有两个定向：一是作为$W$的边界的定向，二是作为$Z$在$\partial f \colon \partial X \to N$下的原像的定向。@fig:oint-orientation(b) 给出了两者不同的例子。

::: lemma lem:oint-boundary-sign (原像的边界) {lean="none: Mathlib has no transversality of maps to a submanifold and no orientation of a manifold with boundary"}
设$Z$的法丛已定向，设$k = \operatorname{codim} Z$，并如上面一样设$W = f^{-1}(Z)$。则
$$ \partial \bigl( f^{-1}(Z) \bigr) = (-1)^k \, (\partial f)^{-1}(Z) $$ {#eq:oint-boundary-sign}
作为有向流形相等。左边是原像定向所诱导的边界定向，右边是按$\partial X$的边界定向取的原像定向。
:::

::: proof
设$x \in \partial W$。由于$\partial f \pitchfork Z$，存在$T_x\partial W$在$T_x\partial X$中的补空间$H$，且$\dim H = k$。我们有$T_xW \cap T_x\partial X = T_x \partial W$，因为两边都由$T_x\partial X$中$df_x$映到$T_{f(x)}Z$的向量组成。所以$H \cap T_xW = \{\mathbf{0}\}$，再由维数可知，$H$也是$T_xW$在$T_xX$中的补空间。设$h$为$H$的一组正基。

设$n \in T_xW$对$W$是外向的。它是$W \subseteq X$中一条在$x$处终止的曲线的速度，并且与$\partial X$不相切。所以$n$对$X$也是外向的。设$a$是$T_x\partial W$的一组基，它对于$\partial W$的边界定向是正的。那么$(n, a)$在$T_xW$中是正的，由@eq:oint-normal-first，$(h, n, a)$在$T_xX$中也是正的。把$n$越过$h$的$k$个向量。于是$(n, h, a)$在$T_xX$中的符号为$(-1)^k$，$(h, a)$在$T_x\partial X$中的符号为$(-1)^k$。因此，$a$对于$(\partial f)^{-1}(Z)$的原像定向的符号为$(-1)^k$。如果$\partial W$由点组成，$a$为空，就由它的符号来替代。
:::

这个引理对曲线最有用。维数为$1$的紧致定向流形$W$由圆周和弧（@prop:pou-one-manifolds）组成。弧有方向，按边界规则，它的终点带符号$+1$，起点带符号$-1$。所以
$$ \sum_{x \in \partial W} \operatorname{sign}(x) = 0 . $$ {#eq:oint-sum-zero}
如果$W = f^{-1}(Z)$是一条这样的曲线，那么@lem:oint-boundary-sign表明$(\partial f)^{-1}(Z)$的符号之和也是$0$，因为公共因子$(-1)^k$不影响结果。

## 本卷的约定

| 对象 | 约定 | 位置 |
| --- | --- | --- |
| 和 $A \oplus B$ | $A$的一组基，再接$B$的一组基 | @eq:oint-swap |
| 乘积 $X \times Y$ | $X$先；所以 $[0, 1] \times X$有 $\partial_t$先 | @eq:oint-swap |
| 边界 | 外向法向量优先；$\partial([0, 1] \times X) = \{1\} \times X - \{0\} \times X$若$\partial X = \emptyset$ | @def:stk-boundary-orientation |
| 前像 | 正常空间首先 | @def:oint-preimage-orientation |
| $f$与$Z$的交点 | 先$df(TX)$，再$TZ$ | @eq:oint-sign |
| $f$的度数 | $f$的个数与一个点，所以$\det df$的符号和 | @lem:oint-degree-homology |
| 两个地图 $f$, $g$ | $df(TX)$ 先，然后 $dg(TY)$ | @prop:oint-symmetry |
| 对偶形式 $\eta_S$ | $\int_S \omega = \int_M \eta_S \wedge \omega$ | @prop:oint-dual-form |
| 向量丛的总空间 | 先纤维，再底空间 | @def:oint-euler-number |
| 固定点为 $f$ | $\det(1 - df)$ 的符号 | @thm:oint-lefschetz-count |
| $K$与$L$的连接 | $(x, y) \mapsto (y - x)/\lvert y - x \rvert$在$K \times L$上的度数 | @def:oint-linking-number |

边界规则与G4相同。G5的单纯形也遵循相同的规则。边界公式@eq:shom-boundary给第一个顶点对面的面赋予符号$+1$，且该面的外法向量后接其边构成正基。不同书籍在其余行的处理上有所不同。Bott和Tu@bott1982将纤维置于最后，并对$\omega \wedge \eta_S$进行积分。第4.6节说明了这一改变。

::: check chk:oint-orientation
1. 设$N = \mathbb{R}^3$，设$Z$为$z$轴，方向向上，设$X$为平面$z = 0$，以$(\mathbf{e}_2, \mathbf{e}_1)$为基。交叉的符号是什么？
2. 如果将$X$的定向反转，那么@fig:oint-orientation(b)中$W$的终点符号会如何变化？在$\partial W$中，以及在$(\partial f)^{-1}(Z)$中呢？
3. 设$X$为带$(\mathbf{e}_1, \mathbf{e}_2)$的闭上半平面。$\partial X$的方向是怎样的？
:::
