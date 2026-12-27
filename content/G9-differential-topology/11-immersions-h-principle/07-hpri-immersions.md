---
title: 浸入
---

关于充分关系的定理现在给出了流入更高维流形的流入映射的分类。对于空间中的球面，剩下的就是在$SO(3)$中的计算。

## 浸入的关系

::: proposition prop:hpri-immersions-ample (浸入是一种充分关系) {lean="none: Mathlib has no relations as sets of jets; the Lean project on the sphere eversion proves this outside of Mathlib"}
若$m < n$，则浸入关系$\mathcal{R}_{\mathrm{imm}} \subseteq J^1(M, N)$是开关系，也是充分关系。
:::

::: proof
一个线性映射是单射，当且仅当它的矩阵有一个$m \times m$阶子式不等于$0$。因此$\mathcal{R}_{\mathrm{imm}}$是开集。设$L$、$H$和$v$如@def:hpri-ample中所述。若$L$在$H$上不是单射，则该切片为空集。设$L$在$H$上是单射。则$W = L(H)$是$T_yN$的一个维数为$m - 1 \leq n - 2$的子空间。映射$L'$是单射，当且仅当$L'(v) \notin W$。因此该切片就是$T_yN \setminus W$。

*该切片是连通的。* 商空间$T_yN / W$的维数至少为$2$，所以去掉点$0$后仍然连通。设$w_0, w_1 \notin W$。用$(T_yN / W) \setminus \{0\}$中的一条路径把它们的类连接起来，再用投影的右逆线性映射$T_yN / W \to T_yN$把这条路径提升。提升后路径的两端与$w_0$和$w_1$分别相差$W$中的向量。平行于$W$的线段把它们分别连接到$w_0$和$w_1$，且位于$W$之外。

*它的凸包是$T_yN$。* 点$w \notin W$位于切片中。对$w \in W$，取向量$z \notin W$。则$w \pm z \notin W$，并且$w = \frac{1}{2}(w + z) + \frac{1}{2}(w - z)$。
:::

当$m = n$时，空间$W$的余维数为$1$，切片由两个半空间组成。对于$T^2 \to \mathbb{R}^2$或直线中的闭曲线，该定理必然失效。环面与圆是可平行化的，所以形式浸入存在。但维数为$n \geq 1$的闭流形不能浸入$\mathbb{R}^n$：否则它的像既开又紧。

::: theorem thm:hpri-smale-hirsch (Smale-Hirsch 定理) {lean="none: Mathlib has immersions, but no formal immersions and no regular homotopies"}
设$M$和$N$都是无边界流形，无论紧致与否，并满足$m < n$。

1. $M$到$N$的每个形式浸入$(f, A)$都可以通过形式浸入的同伦连接到一个浸入$g \colon M \to N$的微分。映射$g$与$f$的距离可以任意小。
2. 两个浸入$f_0, f_1 \colon M \to N$正则同伦，当且仅当形式浸入$(f_0, df_0)$和$(f_1, df_1)$同伦。只要它们能通过连续的单射丛同态实现同伦即可。
:::

所以$f \mapsto df$是从浸入类（按正则同伦分类）到形式浸入类（按同伦分类）的一个双射。这就是**Smale-Hirsch定理**。它把一个关于非线性微分条件的问题转化为同伦论中的问题。

::: proof
由@thm:msrd-whitney，可取$N$为某个$\mathbb{R}^K$的闭子流形。第1部分是对关系$\mathcal{R}_{\mathrm{imm}}$应用@thm:hpri-ample，其中$P$是一个点，且$C = \varnothing$。

2. 正则同伦$f_t$给出同伦$(f_t, df_t)$。反之，设给定从$(f_0, df_0)$到$(f_1, df_1)$的形式浸入的同伦。由@lem:hpri-smoothing，可以取它是光滑的。用步长$h$使它对于$t \leq 1/3$和$t \geq 2/3$保持不变，并把它延拓到所有$t \in \mathbb{R}$。这是以$P = \mathbb{R}$为参数流形的形式解族$F_t$。它在$t < 1/3$和$t > 2/3$上全纯。对闭集$C = \bigl( (-\infty, 1/4] \cup [3/4, \infty) \bigr) \times M$应用@thm:hpri-ample。同伦结束时，新族的所有成员都是全纯的，因此它们是一个浸入的微分$g_t$，并且$g_t(x)$关于$(t, x)$是光滑的。由于在$C$附近没有变化，所以有$g_0 = f_0$和$g_1 = f_1$。因此$g_t$是从$f_0$到$f_1$的正则同伦。
:::

这个证明把族本身用作皱褶的载体，参数$t$是环路的一个坐标。无需纤维化定理。同样的证明取其他参数空间还能得到更多：从浸入空间到形式浸入空间的映射$f \mapsto df$是弱同伦等价[@eliashberg2002]。这里只陈述这一点。

## 空间中的球体

::: corollary cor:hpri-smale-sphere (斯马尔) {lean="none: Mathlib has no regular homotopies; the Lean project on the sphere eversion proves the eversion outside of Mathlib"}
所有浸入$S^2 \to \mathbb{R}^3$都是正则同伦的。
:::

::: proof
*思路。* 我们证明$S^2$到$\mathbb{R}^3$的所有形式浸入都同伦。加上法向量后，它们成为映射$S^2 \to SO(3)$。这样的映射可提升到$S^3$，并在那里同伦于常值映射。

*从浸入到矩阵。* 形式浸入是映射$f \colon S^2 \to \mathbb{R}^3$，带有单射线性映射$A_x \colon T_xS^2 \to \mathbb{R}^3$。同伦$((1 - t) f, A)$把$f$移到$\mathbf{0}$，所以只有$A$重要。设$(u, v)$是$T_xS^2$的一组正交规范基。把$A_x$延拓为线性映射$B_x \colon \mathbb{R}^3 \to \mathbb{R}^3$，使得
$$ B_x(x) = A_x(u) \times A_x(v) . $$
这与基的选择无关。$x, u, v$的像满足$\det(A_x(u) \times A_x(v), A_x(u), A_x(v)) = |A_x(u) \times A_x(v)|^2 > 0$。因此$B$是从$S^2$到由行列式为正的矩阵构成的群$GL_3^+$的连续映射。若$B$和$B'$在$GL_3^+$中同伦，则映射$B_{x,t}$到$T_xS^2$的限制给出从$A$到$A'$的单射丛同态的一个同伦。

*从矩阵到旋转。* 写成$B_x = R_x T_x$，其中$R_x \in SO(3)$，$T_x$是对角元为正的上三角矩阵。Gram-Schmidt 正交化给出$R_x$和$T_x$，它们连续依赖于$x$。矩阵$R_x \bigl( (1 - t) T_x + t I \bigr)$保持在$GL_3^+$中，并把$B$连接到映射$R \colon S^2 \to SO(3)$。

*从旋转到$S^3$。* 由@thm:lgp-su2-so3，映射$\rho \colon S^3 \to SO(3)$是对$\{1, -1\}$的商映射，并且是局部微分同胚。所以它是二叶覆盖映射。球面$S^2$是单连通的（@prop:fgrp-sphere）。由@cor:covr-simply-connected-lift，存在连续的$\tilde{R} \colon S^2 \to S^3$，满足$\rho \circ \tilde{R} = R$。由@exr:trnv-sphere-null，$\tilde{R}$同伦于常值映射：在$\tilde{R}$附近为光滑的映射会漏掉一个点，而$S^3$去掉这个点后可缩。因此$R$同伦于常值映射。群$SO(3)$是连通空间$S^3$的像，所以到它的任意两个常值映射都同伦。

因此$S^2$到$\mathbb{R}^3$的所有形式浸入通过连续的地像彼此同伦。由@thm:hpri-smale-hirsch，所有浸入都是正则同伦的。
:::

用高维同伦群的语言来说（本章并不需要），最后一步说的是$\pi_2(SO(3)) = 0$。圆没有这样的论证：$\pi_1(S^1) = \mathbb{Z}$是转数构成的群。

::: theorem thm:hpri-eversion (球面翻转) {lean="none: Mathlib does not have it; the Lean project on the sphere eversion proves it outside of Mathlib"}
存在从包含映射$\iota \colon S^2 \to \mathbb{R}^3$到映射$-\iota \colon x \mapsto -x$的正则同伦。
:::

这样的正则同伦称为**球面翻转**。由@sec:hpri-opening可知，它会把球面翻转为里外颠倒。

::: proof
这是@cor:hpri-smale-sphere的一个情形。不过，形式同伦有公式，因此我们不需要把映射到$SO(3)$。对于$x \in S^2$和$v \in T_xS^2$，令
$$ f_t(x) = (1 - 2t) x, \qquad A_{t,x}(v) = \cos(\pi t) \, v + \sin(\pi t) \, x \times v . $$ {#eq:hpri-formal-eversion}
映射$A_{t,x}$是把平面$T_xS^2$绕轴$x$旋转角度$\pi t$。因此它是单射。我们有$A_{0,x}(v) = v = d\iota_x(v)$和$A_{1,x}(v) = -v = d(-\iota)_x(v)$。所以$(f_t, A_t)$是从$(\iota, d\iota)$到$(-\iota, d(-\iota))$的形式浸入之间的同伦。由@thm:hpri-smale-hirsch的第2部分可知，浸入$\iota$和$-\iota$正则同伦。
:::

公式显示了维度$2$在哪里起作用。$S^2$的切平面有一个从$1$到$-1$的旋转，它连续依赖于$x$。对于平面内的圆，切线只有两个方向，不存在一条旋转路径能让直线从$1$变到$-1$。我们可以在平面内旋转，但此时角度$\pi t$对所有$x$都相同。这会把圆的切线环变成它的反向，其扭转数仍为$1$。反向的圆具有$-1$。

维度为$2$的图画也掩盖了证明中构造的曲面有多大。@thm:hpri-ample的证明在每个坐标图中波上叠波，每次叠加一个很大的$N$。没有人能从这样的曲面中认出球面。@sec:hpri-computing给出了一种可以画出来的翻转。

::: pitfall pit:hpri-antipodal (里外颠倒取决于维度)
在$S^2$上，映射$x \mapsto -x$把红色的一面放到内侧。在$S^1$上，以及在每个$n$为奇数的$S^n$上，它做不到这一点：此时$-I$在$\mathbb{R}^{n+1}$上的行列式为$1$，且旋转能把它与恒等映射连起来。在这些维数下，翻转的球面是镜像$x \mapsto r(x)$，其中$r$是$\mathbb{R}^{n + 1}$关于超平面的反射。对$S^2$，映射$-\iota$和$r \circ \iota$相差一个旋转。
:::

::: check chk:hpri-immersions
1. 有多少类浸入$S^1 \to \mathbb{R}^3$在正则同伦意义下各不相同？必须比较哪些形式浸入？
2. 在@thm:hpri-smale-hirsch第2部分的证明中，为何$C$不是满足$t \leq 1/3$或$t \geq 2/3$的集合？
3. 在北极点处，以基$(1, 0, 0), (0, 1, 0)$表示成矩阵，计算@eq:hpri-formal-eversion的$A_{1/2, x}$。
:::
