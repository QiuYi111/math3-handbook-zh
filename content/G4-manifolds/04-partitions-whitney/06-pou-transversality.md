---
title: 同伦与横截性
---

平面上的两条曲线可能在一点相交，也可能相切。相交在微小移动一条曲线后仍存在，而相切则不会：微小移动会消除交点或将其分裂为两个相交点。横截性是相交的一般形式。本节定义横截性，证明它能产生子流形，并利用萨德定理说明，几乎每一个映射族的成员都是横截的。

## 光滑同伦

G1 把同伦定义为一个连续映射$H \colon X \times [0, 1] \to Y$（@def:fsp-homotopy）。对于光滑映射，我们需要光滑同伦。为了保持在无边流形的范围内，我们让时间在全体$\mathbb{R}$中取值。

::: definition def:pou-smooth-homotopy (光滑同伦)
设$F, G \colon M \to N$为光滑映射。从$F$到$G$的**光滑同伦**是光滑映射$H \colon M \times \mathbb{R} \to N$，满足$H(p, 0) = F(p)$和$H(p, 1) = G(p)$对所有$p \in M$成立。当存在从$F$到$G$的光滑同伦时，映射$F$和$G$称为**光滑同伦**。记作$H_t = H(\cdot, t)$。
:::

::: lean def:pou-smooth-homotopy
:::

$H$在$t$之外$[0, 1]$处的取值不起作用，我们可以将它们设为常数。经过$h$步的@eq:pou-step操作后，映射$\tilde{H}(p, t) = H\big( p, h(3t - 1) \big)$再次是从$F$到$G$的光滑同伦。它在$t \le 1/3$时等于$F$，在$t \ge 2/3$时等于$G$，因此在$[0, 1]$的两端附近是静止的。通过这样的同伦，光滑同伦是一种等价关系（@exr:pou-homotopy-relation）：两个在端点处静止的同伦可以合并成一个光滑映射。

两个映射$F, G \colon M \to \mathbb{R}^k$通过$H(p, t) = (1 - t) F(p) + t G(p)$光滑同伦。对于映入球面的映射，这个公式可能使映射离开球面，而且$S^n$到自身的某些映射不是光滑同伦的。@sec:pou-degree-mod-2找到了一个能区分它们的不变量。

## 横截映射

设$Z$是$N$（@def:sie-embedded-submanifold）中的嵌入子流形。对于$q \in Z$，切空间$T_qZ$是$T_qN$的一个子空间。

::: definition def:pou-transverse (横截映射)
光滑映射$F \colon M \to N$与嵌入子流形$Z \subseteq N$**横截**，当
$$ dF_p(T_pM) + T_{F(p)}Z = T_{F(p)}N \qquad \text{for each } p \in F^{-1}(Z) . $$ {#eq:pou-transverse}
我们写作 $F \pitchfork Z$。两个嵌入子流形 $M, Z$ 与 $N$ 相交时，若 $M$ 的包含映射与 $Z$ 相横截，即在每个 $q \in M \cap Z$ 处满足 $T_qM + T_qZ = T_qN$，则称它们相横截。
:::

::: lean def:pou-transverse
:::

该条件只涉及$F^{-1}(Z)$中的点。若$F(M)$与$Z$不相交，则$F \pitchfork Z$。三个例子说明了定义的范围。

1. 如果$Z = \{ q \}$是一个点，那么$T_qZ = 0$，而$F \pitchfork \{ q \}$表示$dF_p$在每个$p \in F^{-1}(q)$处是满射。因此，$F$与$\{ q \}$横截，当且仅当$q$是$F$的正则值。
2. 如果$\dim M + \dim Z < \dim N$，则@eq:pou-transverse中的和在维度上至多为$\dim M + \dim Z$，这太小了。因此，只有当$F(M)$与$Z$不相交时才有$F \pitchfork Z$。$\mathbb{R}^3$中的两条曲线横截，当且仅当它们不相交。
3. 在$\mathbb{R}^2$中，设$Z$为$x$轴，$M_c$为抛物线$y = x^2 - c$。当$c > 0$时，它们在$(\pm \sqrt{c}, 0)$处相交，此处$M_c$的切线斜率为$\pm 2\sqrt{c} \ne 0$。所以两条直线张成$\mathbb{R}^2$，且相交是横截的。当$c = 0$时，它们在$\mathbf{0}$处相切，具有相同的切线，因此不横截。当$c < 0$时，它们不相交，因此是横截的。@fig:pou-transverse画出了这三种情形。

::: figure fig:pou-transverse {fig=g4-pou-transverse width=1.0}
$x$轴$Z$与抛物线$M_c$：$y = x^2 - c$。(a) 当$c = 0.6$时，两条曲线在两个点横截相交，图中画出了切线。(b) 当$c = 0$时，它们在$\mathbf{0}$处相切，只有一条公切线：并不横截。(c) 当$c = -0.4$时，它们不相交，因而是横截的。$c$的微小变化会把情形(b)变为情形(a)或情形(c)，而情形(a)和(c)保持不变。
:::

## 一个子流形的原像

第三章证明了正则值的原像是子流形（@thm:sie-regular-level-set）。由例1可知，正则值就是映射与其横截的点。该定理可从点推广到子流形。

::: proposition prop:pou-transversality (横截映射的原像) {lean="none: the proof needs the theorem on regular level sets, which this library has not stated yet"}
设$F \colon M \to N$光滑，且与余维数为$k$的嵌入子流形$Z \subseteq N$横截。则$F^{-1}(Z)$是$M$中余维数为$k$的嵌入子流形，或者为空集。它在$p$处的切空间为$dF_p^{-1}\big( T_{F(p)}Z \big)$。
:::

::: proof
设$p \in F^{-1}(Z)$和$q = F(p)$。由第三章的切图可知，$Z$接近$q$一个亚浸没的零点集：存在一个开集$W \ni q$和一个亚浸没$\Phi \colon W \to \mathbb{R}^k$，满足$Z \cap W = \Phi^{-1}(\mathbf{0})$和$\ker d\Phi_q = T_qZ$。在开集$F^{-1}(W)$上，
$$ F^{-1}(Z) \cap F^{-1}(W) = (\Phi \circ F)^{-1}(\mathbf{0}) . $$
我们证明$\mathbf{0}$是$\Phi \circ F$的正则值。对该集合中的点$p'$，设$q' = F(p')$，链式法则给出$d(\Phi \circ F)_{p'} = d\Phi_{q'} \circ dF_{p'}$。映射$d\Phi_{q'}$是满射，并且在$T_{q'}Z$上为零。由@eq:pou-transverse，
$$ d\Phi_{q'}\big( dF_{p'}(T_{p'}M) \big) = d\Phi_{q'}\big( dF_{p'}(T_{p'}M) + T_{q'}Z \big) = d\Phi_{q'}(T_{q'}N) = \mathbb{R}^k . $$
所以根据@thm:sie-regular-level-set，$F^{-1}(Z) \cap F^{-1}(W)$是余维数为$k$的嵌入子流形，其切空间为$\ker d(\Phi \circ F)_p = dF_p^{-1}(\ker d\Phi_q) = dF_p^{-1}(T_qZ)$。嵌入子流形是局部性质，因此$F^{-1}(Z)$也是嵌入子流形。
:::

两个横截子流形$M, Z \subseteq N$相交于一个维度为$\dim M + \dim Z - \dim N$的子流形。在$\mathbb{R}^3$中，两个横截的曲面相交于曲线，而平面内两个横截的曲线相交于孤立点。

## 横截性是一般情形

横截性仅在偶然情况下失效，而对映射作微小改变便可消除这种偶然性。所用工具是将萨德定理应用于映射族。

::: proposition prop:pou-parametric (族中的横截性) {lean="none: the proof needs Sard's theorem for manifolds, which Mathlib does not have"}
设$S$为光滑流形，即参数空间，并设$F \colon M \times S \to N$光滑，且与嵌入子流形$Z \subseteq N$横截。则对测度为零的集合之外的所有$s \in S$，映射$F_s = F(\cdot, s) \colon M \to N$与$Z$横截。
:::

::: proof
由@prop:pou-transversality可知，$W = F^{-1}(Z)$是$M \times S$的嵌入子流形。设$\pi \colon W \to S$为投影。由@thm:pou-sard可知，除测度为零的集合外，$S$中的每个点都是$\pi$的正则值。我们证明，对$\pi$的每个正则值$s$，都有$F_s \pitchfork Z$。

设$p \in F_s^{-1}(Z)$，则$(p, s) \in W$，并设$q = F(p, s)$和$w \in T_qN$。由$F \pitchfork Z$可知，存在$(v, e) \in T_pM \times T_sS$和$z \in T_qZ$，满足$w = dF(v, e) + z$。由于$s$是$\pi$的正则值，存在切于$W$于点$(p, s)$的向量$(u, e)$，于是由@prop:pou-transversality得$dF(u, e) \in T_qZ$。所以
$$ w = dF(v - u, 0) + \big( dF(u, e) + z \big) = d(F_s)_p(v - u) + z' , \qquad z' \in T_qZ . $$
这对每个$w$都成立，因此$F_s$在$p$处与$Z$横截。
:::

当$F$是淹没时，该命题成立，因为淹没与每个子流形都横截。对任意光滑映射$f \colon M \to \mathbb{R}^k$，族$F(p, \mathbf{s}) = f(p) + \mathbf{s}$，$\mathbf{s} \in \mathbb{R}^k$，是一个淹没。因此，对每个嵌入子流形$Z \subseteq \mathbb{R}^k$，平移$f + \mathbf{s}$与$Z$对几乎每个$\mathbf{s}$都横截，特别地，对任意小的$\mathbf{s}$也横截。对于@fig:pou-transverse中的抛物线，$F(x, c) = (x, x^2 - c)$是淹没，唯一的不良参数是$c = 0$。

## 近似定理的陈述

连续映射和连续同伦都可以用光滑映射和光滑同伦替代。我们陈述该结果，证明可参考Lee的著作，其中用单位分解把局部近似粘合起来。

::: proposition prop:pou-approximation (惠特尼逼近定理) {lean="none: the proof is long and is left to a later pass"}
设$M$和$N$为光滑流形。

1. 每一个连续映射$F \colon M \to N$都同伦于一个光滑映射。
2. 如果两个光滑映射$M \to N$同伦，那么它们是光滑同伦的。
3. 每个光滑映射$F \colon M \to N$都光滑同伦于一个与给定嵌入子流形$Z \subseteq N$横截的光滑映射。
:::

证明见[@lee2013, 定理6.26、6.29和6.36]。对于映入$\mathbb{R}^k$的映射，第3部分就是上面的平移论证；一般情形则用到$N$在某个$\mathbb{R}^K$中的一个邻域，该邻域可光滑地收缩到$N$上。因此，连续映射的同伦类与光滑映射的光滑同伦类相同，而光滑同伦不变量也是同伦不变量。

::: check chk:pou-transversality
1. 映射$\mathbb{R} \to \mathbb{R}^2$，$t \mapsto (t, t^3 - t)$，是否与$x$轴横截？那么$t \mapsto (t, t^2)$呢？
2. 设$Z$为$\mathbb{R}^3$中的$z$轴。证明单位球面$S^2$与$Z$横截，并求$S^2 \cap Z$。
3. 过$\mathbf{0}$的两个平面在$\mathbb{R}^3$中：它们何时是横截的？
:::
