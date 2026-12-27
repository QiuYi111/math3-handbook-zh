---
title: 截面与框架
---

在$M$上的向量场在每个点处选择一个切向量（@def:vff-vector-field）。同样的想法也适用于每个丛。

::: definition def:vbd-section (截面)
设$\pi \colon E \to M$为一个向量丛。**丛的截面**$E$是映射$s \colon M \to E$，满足$\pi \circ s = \mathrm{id}_M$，使得对每个$p$有$s(p) \in E_p$。当$s$为光滑函数时，称为光滑截面。在开集$U$上的截面是丛$\pi^{-1}(U) \to U$的截面，称为局部截面。$E$的光滑截面构成一个向量空间$\Gamma(E)$，其运算在每一纤维上进行，且可乘以光滑函数：$(fs)(p) = f(p) s(p)$。
:::

::: lean def:vbd-section
:::

每束都有零截面$p \mapsto 0_p$，$E_p$的零点。它光滑，因为在局部平凡化中表示为$p \mapsto (p, \mathbf{0})$。一般地，一个局部平凡化$\Phi$在$U$上，将一个在$U$上的截面$s$转化为一个映射$\sigma \colon U \to \mathbb{R}^k$，其满足$\Phi(s(p)) = (p, \sigma(p))$，而$s$光滑当且仅当$\sigma$光滑。$TM$的截面是第五章的向量场，$T^*M$的截面是余向量场，第八章称之为$1$-形式。

::: definition def:vbd-frame (局部标架)
设$E$为一个秩为$k$的向量丛。在开集$U$上，$E$的一个**局部标架**是定义在$U$上的光滑截面族$s_1, \dots, s_k$，使得对每个$p \in U$，$s_1(p), \dots, s_k(p)$构成$E_p$的一组基。当$U = M$时，称为全局标架。
:::

::: lean def:vbd-frame
:::

::: example ex:vbd-coordinate-frame (坐标系)
图$(U, (x^i))$给出了$TM$在$U$上的局部标架$\partial/\partial x^1, \dots, \partial/\partial x^n$和$T^*M$的局部标架$dx^1, \dots, dx^n$。在$U$上的局部平凡化$\Phi$给出了局部标架$s_i(p) = \Phi^{-1}(p, \mathbf{e}_i)$。对于平凡化@eq:vbd-tangent-trivialization，这又是坐标标架。
:::

::: definition def:vbd-trivial (平凡丛)
一个秩为$k$、在$M$上的向量丛$E$称为**平凡丛**，如果它同构于乘积$M \times \mathbb{R}^k$，即存在全局平凡化。我们用$\varepsilon^k$表示乘积丛$M \times \mathbb{R}^k$。
:::

::: lean def:vbd-trivial
:::

::: theorem thm:vbd-frame-trivial (标架与平凡化) {lean="none: this library has not stated it yet"}
设$E$是秩为$k$、在$M$上的向量丛，且$U \subseteq M$为开集。对于每个在$U$上的局部标架$s_1, \dots, s_k$，存在唯一的在$U$上的局部平凡化$\Phi$，满足$\Phi(s_i(p)) = (p, \mathbf{e}_i)$。特别地，$E$平凡当且仅当它具有全局标架。
:::

::: proof
设 $F \colon U \times \mathbb{R}^k \to \pi^{-1}(U)$为 $F(p, c) = \sum_i c^i s_i(p)$。它在每一纤维上是线性的，并且是双射，因为 $s_i(p)$是 $E_p$的一组基。它是光滑的：在一个定义在集合 $V \subseteq U$上的局部平凡化 $\Psi$中，且满足 $\Psi(s_i(p)) = (p, \sigma_i(p))$，其表达式为 $(p, c) \mapsto (p, S(p) c)$，其中 $S(p)$是列向量为 $\sigma_i(p)$的矩阵。因此 $F$是覆盖 $U$上的丛同态，在每一纤维上是同构，并由 @lem:vbd-fibrewise-iso可知是丛同构。其逆映射 $\Phi = F^{-1}$是一个局部平凡化，满足 $\Phi(s_i(p)) = (p, \mathbf{e}_i)$，这一条件通过线性性在每一纤维上确定了 $\Phi$。反之，一个全局平凡化 $\Phi$给出了 @ex:vbd-coordinate-frame的全局标架 $\Phi^{-1}(p, \mathbf{e}_i)$。
:::

一个线丛恰好在存在一个光滑且无零点的截面时才是平凡的。根据@ex:vbd-mobius-section，莫比乌斯带没有这样的截面，因此它不是平凡的。

## 可平行化流形

::: definition def:vbd-parallelizable (可平行化流形)
一个光滑流形$M$是**可平行化**的，当且仅当它的切丛$TM$是平凡的，即$TM$具有全局标架。
:::

::: lean def:vbd-parallelizable
:::

每一个开集$\mathbb{R}^n$都是可平行化的，其标架为$\partial/\partial x^1, \dots, \partial/\partial x^n$。圆是可平行化的，其标架为$\partial_\theta$，属于@sec:vbd-pictures。在旋转环面@eq:smf-torus上，角度场$\partial/\partial u$和$\partial/\partial v$在整个$T^2$上都是光滑的，因为两个角度图之间相差一个平移，且它们构成每个切平面的一组基。因此，该环面是可平行化的（@exr:vbd-tt2）。球面$S^3$是下一个例子。将$\mathbb{R}^4$上的一个点表示为四元数$q = x_1 + x_2 i + x_3 j + x_4 k$，其中$i^2 = j^2 = k^2 = ijk = -1$。

::: proposition prop:vbd-ts3-trivial (三维球面 S³ 是可平行化的。) {lean="none: this library has not stated it yet"}
对于$q \in S^3$，令$X_1(q) = iq$、$X_2(q) = jq$和$X_3(q) = kq$，其中乘法是四元数的乘法。在坐标表示中，
$$ X_1 = (-x_2, x_1, -x_4, x_3) , \quad X_2 = (-x_3, x_4, x_1, -x_2) , \quad X_3 = (-x_4, -x_3, x_2, x_1) . $$ {#eq:vbd-s3-frame}
这些是$S^3$上的光滑向量场，在每个点$q$处它们构成$T_qS^3$的一个正交归一基。因此$TS^3$是平凡的。
:::

::: proof
展开：$iq = x_1 i - x_2 + x_3 ij + x_4 ik = -x_2 + x_1 i - x_4 j + x_3 k$，因为$ij = k$和$ik = -j$。这就是$X_1$，而$X_2$和$X_3$的展开方式相同。这些映射是线性的，因此在$\mathbb{R}^4$上是光滑的。$\mathbb{R}^4$的内积是$\langle a, b \rangle = \operatorname{Re}(a\bar{b})$，且$\lvert ab \rvert = \lvert a \rvert \lvert b \rvert$。所以$\lvert X_m(q) \rvert = 1$对$q \in S^3$成立。另外$\langle iq, q \rangle = \operatorname{Re}(i q \bar{q}) = \operatorname{Re}(i) = 0$，且$\langle iq, jq \rangle = \operatorname{Re}(i q \bar{q} \bar{j}) = \operatorname{Re}(-ij) = \operatorname{Re}(-k) = 0$。其他配对情况类似。因此$q, X_1(q), X_2(q), X_3(q)$是正交归一的。由于$T_qS^3 = q^\perp$由@thm:sie-regular-level-set得出，这三个场与$S^3$相切，且由@prop:vff-restriction可知，它们是$S^3$上的光滑向量场。它们构成$3$维空间$T_qS^3$的一组基，且@thm:vbd-frame-trivial成立。
:::

这些是@exr:vff-s3-frame中的场。$X_1$是@prop:vff-odd-spheres的霍普夫场，与霍普夫映射的圆相切。@fig:vbd-ts3-frame将$S^3$立体投影到$\mathbb{R}^3$后，沿着这样一个圆绘制了标架。

::: figure fig:vbd-ts3-frame {fig=g4-vbd-ts3-frame width=0.8}
在$S^3$的一条霍普夫圆上，@prop:vbd-ts3-trivial的标架$X_1, X_2, X_3$在八个点处的取值，这些点通过从$(0, 0, 0, 1)$出发的球极投影画在$\mathbb{R}^3$中。$X_1$的箭头与该圆相切。沿圆一周，标架在转动，但在每一点它始终是一组基。
:::

同样的构造用八元数表明$S^7$是可平行化的。1958年，由博特、米尔诺和凯尔维尔各自得出的一项定理指出，$S^0$、$S^1$、$S^3$和$S^7$是仅有的可平行化球面。球面$S^2$不可平行化。

::: theorem thm:vbd-ts2-nontrivial (S² 的切丛) {lean="none: the proof needs the hairy ball theorem, which Mathlib does not have"}
切丛$TS^2$不是平凡的：在$S^2$上不存在两个光滑向量场，它们在每个点$p$处构成$T_pS^2$的一个基。
:::

::: proof
证明用到了赤道上的过渡函数@eq:vbd-ts2-transition以及矩阵回路的绕数。这一证明在@sec:vbd-clutching的末尾给出，位于@prop:vbd-clutching-degree之后。概要如下：如果存在全局标架，我们就能通过可逆矩阵把赤道上的过渡函数连续变形为常值矩阵。但它的第一列绕原点转了两圈，而任何变形都无法改变这一点。
:::

若$S^2$上存在处处非零的光滑向量场$X$，就会给出标架$X(p)$、$p \times X(p)$，因为$p \times X(p)$与$X(p)$相切且正交。因此@thm:vbd-ts2-nontrivial也说明：$S^2$上每个光滑向量场都有零点。奇数维球面的情况不同：@prop:vff-odd-spheres在每一个奇数维球面上都给出一个处处非零的向量场。

::: check chk:vbd-sections
1. 设$s = (-y, x)$在$S^1$上，视为$TS^1$的一个截面，且$f(x, y) = 2 + x$。把$fs$写成$c(p) \, \partial_\theta|_p$。这是一组标架吗？
2. 证明$\partial/\partial x$和$x \, \partial/\partial y$不是$T\mathbb{R}^2$的框架，而$\partial/\partial x$和$\partial/\partial y + x \, \partial/\partial x$是。
3. 计算 $X_1$、$X_2$ 和 $X_3$ 在 @eq:vbd-s3-frame 中于 $q = (1, 0, 0, 0)$ 的值。
:::

## 一个来自G3的初等证明 {#sec:vbd-sections-g3 link=G3}

G3 证明了毛球定理（@thm:ggb-hairy-ball）：紧致定向曲面$S$上的每个向量场，若$\chi(S) \ne 0$，就有零点；而$S^2$就是这样的曲面。这由庞加莱-霍普夫定理（@thm:ggb-poincare-hopf）得出，因为零点的指标之和等于欧拉示性数$\chi(S^2) = 2 \ne 0$。结合@thm:vbd-ts2-nontrivial之后的注记，这就给出了$TS^2$非平凡的第一个证明：全局标架中的第一个场将没有零点。同样的论证表明，紧致定向曲面的切丛若$\chi \ne 0$，就不是平凡的。
