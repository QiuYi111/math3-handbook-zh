---
title: Profunctor（双函子）
---

从集合$A$到集合$B$的关系是一个真值表，关系可以复合。如果$A$和$B$是范畴，且表中各项是集合，我们会得到什么？

## 通过中间的复合

::: definition def:cody-profunctor (Profunctor（双函子）)
设$\mathcal{A}$和$\mathcal{B}$为范畴。从$\mathcal{A}$到$\mathcal{B}$的 **profunctor（双函子）**$P$是函子$P \colon \mathcal{B}^{\mathrm{op}} \times \mathcal{A} \to \mathsf{Set}$。profunctor 的态射是自然变换。设$Q$是从$\mathcal{B}$到$\mathcal{C}$的 profunctor，且$\mathcal{B}$为小范畴。复合$Q \circ P$是从$\mathcal{A}$到$\mathcal{C}$的 profunctor，其
$$ (Q \circ P)(c, a) = \int^b Q(c, b) \times P(b, a) . $$ {#eq:cody-profunctor}
对于局部小的$\mathcal{A}$，从$\mathcal{A}$到$\mathcal{A}$的 profunctor$H_{\mathcal{A}}(a', a) = \mathcal{A}(a', a)$是单位。
:::

把$p \in P(b, a)$看作从$b$到$a$的箭头。对于$g \colon b' \to b$和$f \colon a \to a'$有$p g \in P(b', a)$和$f p \in P(b, a')$。复合的元素是$q \otimes p$，即两个在$b$处相接的箭头$q \in Q(c, b)$和$p \in P(b, a)$。规则是
$$ g q \otimes p = q \otimes p g \qquad \text{for } g \colon b \to b' , \; q \in Q(c, b) , \; p \in P(b', a) . $$ {#eq:cody-profunctor-rule}
所以$\mathcal{B}$中间的态射可以通向任一侧（@fig:cody-profunctor）。中间的范畴必须小，因为一大族集合的余端未必是集合。

::: figure fig:cody-profunctor {fig=f14-cody-profunctor width=0.9}
两个 profunctor 的复合。一个态射$g \colon b \to b'$连接$q$和$p$。经过$b$的路径与经过$b'$的路径是复合中的一个元素。
:::

::: example ex:cody-relations (关系与矩阵)
设$A = \{1, 2\}$、$B = \{u, v, w\}$和$C = \{x, y\}$为集合，视为仅有恒等态射的范畴。集合$P$和$Q$的大小为
$$ P = \begin{pmatrix} 1 & 0 \\ 1 & 1 \\ 0 & 1 \end{pmatrix} \begin{matrix} u \\ v \\ w \end{matrix} \, , \qquad Q = \begin{pmatrix} 1 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix} \begin{matrix} x \\ y \end{matrix} \, , $$
其中$P$的列是$1, 2$，$Q$的列是$u, v, w$。中间范畴没有可用来粘合的态射，因此@eq:cody-profunctor是对$b$的不相交并，大小按矩阵相乘。积$Q P$的行是$2, 1$和$0, 1$。元素$2$表示从$x$到$1$，经过$u$以及经过$v$的路径数。

一个关系只知道是否存在一条路径。当集合取真值时，用"and"表示积，用"or"表示余积，于是余端变为$\bigvee_b ( Q(c, b) \wedge P(b, a) )$，即通常的关系复合。这里它包含行$1, 1$和$0, 1$。
:::

双模是加法版本。将环$R$和$S$视为只有一个对象的范畴。从$R$到$S$的加法 profunctor 是一个群，带有左$R$作用和右$S$作用，且二者可交换。复合是关于中间环的张量积。

::: proposition prop:cody-composition (profunctor 的复合)
设$\mathcal{A}$、$\mathcal{B}$、$\mathcal{C}$和$\mathcal{D}$为小范畴，设$P$、$Q$、$R$为从$\mathcal{A}$到$\mathcal{B}$、从$\mathcal{B}$到$\mathcal{C}$以及从$\mathcal{C}$到$\mathcal{D}$的 profunctor。规则$(r \otimes q) \otimes p \mapsto r \otimes (q \otimes p)$、$g \otimes p \mapsto p g$和$p \otimes f \mapsto f p$定义了同构$\alpha \colon (R \circ Q) \circ P \to R \circ (Q \circ P)$、$\lambda \colon H_{\mathcal{B}} \circ P \to P$和$\rho \colon P \circ H_{\mathcal{A}} \to P$，它们对$P$、$Q$和$R$自然。这些同构满足五边形律和三角律。特别地，从$\mathcal{A}$到$\mathcal{A}$的 profunctor 构成一个单子范畴，乘积为$\circ$，单位为$H_{\mathcal{A}}$。
:::

::: proof
由@eq:cody-product-rule及@thm:cody-fubini的对偶，$((R \circ Q) \circ P)(d, a)$与$(R \circ (Q \circ P))(d, a)$都是关于$\mathcal{C} \times \mathcal{B}$的$R(d, c) \times Q(c, b) \times P(b, a)$的余端，其中三元组$(r, q, p)$的类为$(r \otimes q) \otimes p$和$r \otimes (q \otimes p)$。由此得到$\alpha$。映射$\lambda$与$\rho$是@eq:cody-co-yoneda-presheaf与@eq:cody-co-yoneda的同构。

四个 profunctor 的复合中的每个元素都具有形式$((s \otimes r) \otimes q) \otimes p$。沿五边形的两种走法都把它送到$s \otimes (r \otimes (q \otimes p))$。对于三角形，取$(q \otimes g) \otimes p \in (Q \circ H_{\mathcal{B}}) \circ P$。映射$\rho$得到$g q \otimes p$。映射$\alpha$再接$\lambda$，得到$q \otimes p g$。由@eq:cody-profunctor-rule可知两者相等。
:::

## 把函子看作 profunctor

正如集合的映射是一种特殊的关系，函子$F \colon \mathcal{A} \to \mathcal{B}$给出从$\mathcal{A}$到$\mathcal{B}$的 profunctor $F_*(b, a) = \mathcal{B}(b, F(a))$，以及反向的$F^*(a, b) = \mathcal{B}(F(a), b)$。

从$\mathcal{A}$到$\mathcal{B}$的 profunctor$L$是从$\mathcal{B}$到$\mathcal{A}$的 profunctor$R$的*左伴随*，如果存在态射$\eta \colon H_{\mathcal{A}} \to R \circ L$和$\varepsilon \colon L \circ R \to H_{\mathcal{B}}$，使得复合
$$ L \to L \circ (R \circ L) \to (L \circ R) \circ L \to L , \qquad R \to (R \circ L) \circ R \to R \circ (L \circ R) \to R $$ {#eq:cody-profunctor-triangles}
都是恒等态射。第一个复合是$\lambda \circ (\varepsilon \circ 1) \circ \alpha^{-1} \circ (1 \circ \eta) \circ \rho^{-1}$，第二个是$\rho \circ (1 \circ \varepsilon) \circ \alpha \circ (\eta \circ 1) \circ \lambda^{-1}$。比较@def:adj-unit-counit。

::: proposition prop:cody-representable (一个函子的伴随对)
设$F \colon \mathcal{A} \to \mathcal{B}$是两个小范畴之间的函子。则$F_*$是$F^*$的左伴随。对于一个指向小范畴的函子$G \colon \mathcal{B} \to \mathcal{C}$，有$G_* \circ F_* \cong (G \circ F)_*$。
:::

::: proof
余Yoneda引理给出 $(F^* \circ F_*)(a', a) = \int^b \mathcal{B}(F(a'), b) \times \mathcal{B}(b, F(a)) \cong \mathcal{B}(F(a'), F(a))$。这里 $q \otimes p$ 映射到 $p \circ q$。令 $\eta$ 将 $f \in \mathcal{A}(a', a)$ 映射到$F(f)$，即映射到$F(f) \otimes 1$。令$\varepsilon$将$p \otimes q$（其中$p \in \mathcal{B}(b', F(a))$且$q \in \mathcal{B}(F(a), b)$）映射到$q \circ p \in \mathcal{B}(b', b)$。这定义良好，因为$(q \circ F(f)) \circ p = q \circ (F(f) \circ p)$。

设$p \in F_*(b, a)$。第一个复合将它送到$p \otimes 1_a$，再送到$p \otimes (1_{F(a)} \otimes 1_{F(a)})$，接着送到$(p \otimes 1_{F(a)}) \otimes 1_{F(a)}$，然后送到$p \otimes 1_{F(a)}$，最后送到$p$。对于$q \in F^*(a, b)$，第二个复合给出$1_a \otimes q$，然后依次给出$(1_{F(a)} \otimes 1_{F(a)}) \otimes q$、$1_{F(a)} \otimes (1_{F(a)} \otimes q)$、$1_{F(a)} \otimes q$和$q$。

对于最后一个结论，$\int^b \mathcal{C}(c, G(b)) \times \mathcal{B}(b, F(a)) \cong \mathcal{C}(c, G(F(a)))$由@thm:cody-co-yoneda对函子$\mathcal{C}(c, G(-))$得出。
:::

对于集合，$F_*$是映射$F$的图，而$F^*$是反向读的图。每个有右伴随的 profunctor 是否都具有形式$F_*$？这取决于幂等元（@sec:cody-karoubi）。

::: check chk:cody-profunctors
1. 从只有一个对象和一个态射的范畴$\mathsf{1}$到$\mathcal{C}$的 profunctor 是什么？从$\mathcal{C}$到$\mathsf{1}$的 profunctor 是什么？这两个 profunctor 从$\mathsf{1}$到$\mathsf{1}$的复合是什么？
2. 设$G$和$H$为群。从$\mathsf{B}G$到$\mathsf{B}H$的 profunctor 是什么？
3. 在@ex:cody-relations中，向$B$添加一个态射$u \to v$。假设它将$Q(x, u)$的元素映射到$Q(x, v)$的元素，将$P(v, 1)$的元素映射到$P(u, 1)$的元素。现在$(Q \circ P)(x, 1)$的大小是多少？
:::
