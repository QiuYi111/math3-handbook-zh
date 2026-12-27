---
title: 定向
---

曲面的定向是每一点处一种不跳跃的旋转方向。本节用局部同调来陈述这一点，使其对每个流形都成立，无论是否有光滑结构。

## 局部定向

以下始终设$M$是$n \ge 1$维流形（@def:ury-manifold），$R$是满足$1$的交换环。对于$A \subseteq M$，记
$$ H_k(M \mid A; R) = H_k(M, M \setminus A; R) , $$
并记$H_k(M \mid x; R)$当$A = \{ x \}$时。当$R$时，省略$R = \mathbb{Z}$。对于$A \subseteq B$，对的包含映射$(M, M \setminus B) \to (M, M \setminus A)$给出限制映射$H_k(M \mid B) \to H_k(M \mid A)$。我们用$\alpha_x$表示类$\alpha$在$H_n(M \mid x)$中的像。

由@prop:exc-manifold-local，当$k \ne n$时，$H_n(M \mid x) \cong \mathbb{Z}$且$H_k(M \mid x) = 0$。在$\mathbb{R}^n$中，边界映射是同构$H_n(\mathbb{R}^n \mid x) \to \tilde{H}_{n-1}(\mathbb{R}^n \setminus x)$，所以一个生成元就是小球的边界球面$x$的$H_{n-1}$的一个生成元的选定。对于$n = 2$，它就是绕$x$的旋转方向。

::: definition def:pdual-local-orientation (局部定向) {lean="none: the definition uses local homology, which Mathlib does not have"}
$M$在点$x$处的**局部定向**是无限循环群$H_n(M \mid x)$的一个生成元$\mu_x$。
:::

为了比较邻近点处的局部定向，我们使用球。球是$M$中的一个开集$B = h^{-1}(D)$，其中$h \colon U \to h(U)$是坐标卡，$D$是开球，其闭包包含在$h(U)$中。这些球构成$M$拓扑的一个基。

::: lemma lem:pdual-convex (凸集) {lean="none: the statement uses relative homology, which Mathlib does not have"}
设$K$是$\mathbb{R}^n$中的有界凸子集，且$y \in K$。则对每个$k$，限制映射$H_k(\mathbb{R}^n \mid K; R) \to H_k(\mathbb{R}^n \mid y; R)$都是同构。所以$H_n(\mathbb{R}^n \mid K; R) \cong R$，其余群为$0$。在$M$中，对球$B$和点$y \in B$同样成立。
:::

::: proof
设$S$是以$y$为球心且$K$在其内部的球面。对每个点$z \ne y$，沿从$y$经$z$出发的射线，把它推到该射线与$S$的交点。若$z \notin K$，这一段推动过程不经过$K$，因为$K$是凸的且包含$y$。于是$S$是$\mathbb{R}^n \setminus K$和$\mathbb{R}^n \setminus y$的形变收缩核，并且包含映射$\mathbb{R}^n \setminus K \to \mathbb{R}^n \setminus y$在同调上诱导同构。对这两个对偶的序列应用五引理（@prop:exc-five-lemma），就得到第一个结论；@prop:exc-manifold-local给出这些群。对于球，切除（@thm:exc-excision）把$M$换成其坐标卡的$U$的定义域，然后$h$把$U$换成$\mathbb{R}^n$的一个开集，再把这个集合换成$\mathbb{R}^n$。
:::

因此，对于球$B$，$H_n(M \mid B)$的每个生成元$\mu_B$同时给出$B$的每一点处的一个局部定向（@fig:pdual-local-orientation）。

::: figure fig:pdual-local-orientation {fig=g5-pdual-local-orientation width=0.75}
曲面的局部定向。球$B$带有$H_2(M \mid B)$的生成元$\mu_B$。它在$B$的点$x$和$y$处的像，是局部定向$\mu_x$和$\mu_y$，画成旋转方向相同的小圆。
:::

::: definition def:pdual-orientation (定向) {lean="none: the definition uses local homology, which Mathlib does not have"}
$M$的一个**同调定向**（简称定向）是一个函数$x \mapsto \mu_x$，它把局部定向$\mu_x$指派给每一点$x$，并且局部相容。也就是说，每一点都有一个球$B$和一个类$\mu_B \in H_n(M \mid B)$，使得对所有$y \in B$都有$(\mu_B)_y = \mu_y$。流形若有定向，就称为可定向的；一旦选定一个定向，就称为有定向的。
:::

空间 $\mathbb{R}^n$是可定向的。设 $D_r$为以 $0$为中心、半径为 $r$的开球。由 @lem:pdual-convex可知，限制映射 $H_n(\mathbb{R}^n \mid D_r) \to H_n(\mathbb{R}^n \mid D_s)$在 $s < r$上是同构。因此，点 $0$处的一个生成元可给出这些群的相容生成元，其像构成局部定向。由割补性质，定向流形的开子集由相同的局部定向来定向。

## 环中的系数

根据同调的通用系数定理（@thm:coh-uct-homology），$H_n(M \mid x; R) \cong \mathbb{Z} \otimes R \cong R$。$R$作为$R$-模的一个生成元是$R$的单位。

::: definition def:pdual-r-orientation (带系数的定向) {lean="none: the definition uses local homology, which Mathlib does not have"}
**在环$R$中取系数的定向**，简称$R$-定向，是一个函数$x \mapsto \mu_x$，使得每个$\mu_x$都生成作为$R$-模的$H_n(M \mid x; R)$。它还必须像@def:pdual-orientation中那样局部一致。
:::

由映射$\mathbb{Z} \to R$，一个定向给出一个$R$-定向。当$R = \mathbb{Z}/2$时，对生成元没有要求，因为$1$是唯一的单位。

::: proposition prop:pdual-z2-orientable (每个流形在 Z/2 上都是可定向的) {lean="none: the statement uses orientations, which this library has not defined yet"}
每个流形恰好有一个$\mathbb{Z}/2$-定向。
:::

::: proof
设$\mu_x$为$H_n(M \mid x; \mathbb{Z}/2) \cong \mathbb{Z}/2$中的非零元素。对于球$B$，群$H_n(M \mid B; \mathbb{Z}/2)$是$\mathbb{Z}/2$，由@lem:pdual-convex知它的非零元素对每个$y \in B$都映到$\mu_y$。因此$x \mapsto \mu_x$局部一致。没有别的选择。
:::

## 定向二重覆盖

设$\hat{M}$是所有对$(x, \mu_x)$的集合，其中$x \in M$，$\mu_x$是$x$处的一个局部定向，并记$p(x, \mu_x) = x$。对球$B$和$H_n(M \mid B)$的生成元$\mu_B$，记
$$ U(\mu_B) = \{ (y, (\mu_B)_y) : y \in B \} . $$
如果$(y, \mu_y)$同时位于$U(\mu_B)$和$U(\mu_{B'})$中，就在$B \cap B'$内取以$y$为中心的球$B''$，并令$\mu_{B''}$为$\mu_B$的像。由@lem:pdual-convex，类$\mu_{B''}$与$\mu_{B'}$的像一致，因为两者都映到$\mu_y$。因此$U(\mu_{B''})$同时落在两个集合中，集合$U(\mu_B)$构成$\hat{M}$上拓扑的一组基。

::: proposition prop:pdual-orientation-cover (定向二重覆盖) {lean="none: the statement uses orientations, which this library has not defined yet"}
1. 映射$p \colon \hat{M} \to M$是两层覆叠映射。
2. $M$的一个定向等同于$p$的一个截面，即一个满足$p \circ s = \mathrm{id}$的映射$s \colon M \to \hat{M}$。
3. 设$M$连通。则$M$可定向当且仅当$\hat{M}$不连通，此时$M$恰好有两个定向。
4. 若$M$连通且$\pi_1(M)$无指数为$2$的子群，则$M$是可定向的。特别地，每一个单连通流形都是可定向的。
:::

::: proof
1. 在球$B$上，集合$p^{-1}(B)$是$U(\mu_B)$与$U(-\mu_B)$的并。它们互不相交，因为$\mathbb{Z}$中的$\mu_y \ne -\mu_y$。映射$p$分别从这两个集合到$B$都是双射。它把$U(\mu_B)$内的基本开集映到$B$内的球上，因此它是到$B$上的同胚。
2. 当$s$把$x$的每个邻域都映入包含$s(x)$的每个基本集$U(\mu_B)$时，函数$s(x) = (x, \mu_x)$在$x$处连续。这正是@def:pdual-orientation的局部一致性。
3. 一个方向$\mu$给出两个不相交的开集$s(M)$和$(-s)(M)$，它们覆盖$\hat{M}$。反之，设$W \subseteq \hat{M}$是开集、闭集，且既非空也非整个$\hat{M}$。在球$B$上，集合$W$要么包含全部$U(\mu_B)$，要么不包含任何部分，因为$B$是连通的。因此，$W$在$x$上的点数是局部常数，故在整个$M$上为常数。它等于$1$，因为$W$既非空也非$\hat{M}$。于是$W$是某个截面的像。两个方向在一个开集上一致，在另一个开集上相反，所以在一个连通的$M$上它们要么相等，要么相反。
4. 假设$M$不可定向。那么$\hat{M}$由第3部分可知是连通的，且它是局部道路连通的，因为$p$是局部同胚。所以它是道路连通的，并且由@prop:covr-sheets可知子群$p_* \pi_1(\hat{M})$在$\pi_1(M)$中的指数为$2$。
:::

所以$S^n$对$n \ge 2$是可定向的，$\mathbb{C}P^n$也是可定向的，并且是单连通的（第11.6节）。开莫比乌斯带是另一种情形的标准例子。一个带箭头的小圆，沿带的中圈移动一圈后回来时，旋转方向反了过来（@fig:pdual-orientation-cover）。这个带是条带$[0, 1] \times (-1, 1)$，把$(0, t)$粘到$(1, -t)$上，而映射$t \mapsto -t$是一个反射。由@thm:cell-degree-properties的第6部分，反射的度为$-1$，这正是旋转方向的反转。所以中圈上一点上方的两个点可由$\hat{M}$中的一条道路连接，故$\hat{M}$是连通的。第11.3节证明$\mathbb{R}P^2$和克莱因瓶都不可定向。

::: figure fig:pdual-orientation-cover {fig=g5-pdual-orientation-cover width=0.85}
把莫比乌斯带看作一个条带，两端扭转半圈后粘合。在$x$处的局部定向沿中圈移动后，回到$x$时变成相反的方向。因此，定向双覆盖$\hat{M}$是连通的。它是一个绕带两圈的圆环带。
:::

::: check chk:pdual-orientation
1. 在点$x$处，$\mathbb{R}$的两个局部定向是什么？用边界映射到$\tilde{H}_0(\mathbb{R} \setminus x)$来描述它们。
2. 为什么每个满足$\pi_1(M) \cong \mathbb{Z}/3$的流形都有定向？
3. 设$M$是两个圆的不相交并集。$M$有多少种定向，$\hat{M}$有多少个连通分量？
:::
