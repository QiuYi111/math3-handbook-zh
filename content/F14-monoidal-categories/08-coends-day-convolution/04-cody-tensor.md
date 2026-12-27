---
title: 函子的张量积
---

一个右模和一个左模有张量积。一个预层和一个函子也有张量积吗？

## 定义与例子

::: definition def:cody-tensor (函子的张量积)
设$\mathcal{C}$为一个小范畴，$W \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$为一个预层，$F \colon \mathcal{C} \to \mathcal{E}$为到余完备范畴的函子。**函子的张量积**$W$和$F$是对象
$$ W \otimes_{\mathcal{C}} F = \int^c W(c) \cdot F(c) \quad \text{of } \mathcal{E} . $$ {#eq:cody-tensor}
:::

对于$\mathcal{E} = \mathsf{Set}$，我们记$w \otimes x$为数对$(w, x)$的类。则@eq:cody-functor-gluing是规则$w f \otimes x = w \otimes f x$。

::: example ex:cody-tensors (五个张量积)
1. 对于$\mathcal{C} = \mathsf{B}G$和$\mathcal{E} = \mathsf{Set}$，它是集合$X \times_G Y$。@fig:cody-gluing展示了$1 \otimes a = 2 \otimes b$、$1 \otimes b = 2 \otimes a$和$3 \otimes a = 3 \otimes b$。
2. 对于$W = \mathcal{C}(-, a)$我们有$\mathcal{C}(-, a) \otimes_{\mathcal{C}} F \cong F(a)$，由$h \otimes x \mapsto h x$（@thm:cody-co-yoneda）。同样地$W \otimes_{\mathcal{C}} \mathcal{C}(a, -) \cong W(a)$。比较$R \otimes_R N \cong N$和$M \otimes_R R \cong M$。
3. 对于$W(c) = \{\ast\}$，规则变为$x \sim f x$，因此$W \otimes_{\mathcal{C}} F = \operatorname{colim} F$。
4. 设$\mathcal{C}$有一个对象，其自同态环为$R$，并将集合替换为阿贝尔群，将$\times$替换为$\otimes_{\mathbb{Z}}$，将函子替换为加性函子。则$W$是右模，$F$是左模，余端是$M \otimes_R N$。@exr:cody-ring-tensor要求给出细节。
5. 对于$F = \mathsf{y} \colon \mathcal{C} \to [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$我们得到$W \otimes_{\mathcal{C}} \mathsf{y} \cong W$，由每个对象上的@eq:cody-co-yoneda-presheaf得出。
:::

::: proposition prop:cody-tensor-hom (张量与 Hom)
设$\mathcal{C}$很小，且设$\mathcal{E}$是余完备且局部小的。对于预层$W$、函子$F \colon \mathcal{C} \to \mathcal{E}$和对象$Z$，存在一个双射
$$ \mathcal{E}(W \otimes_{\mathcal{C}} F, Z) \cong \operatorname{Nat}\bigl( W, \mathcal{E}(F(-), Z) \bigr) , $$ {#eq:cody-tensor-hom}
在$W$和$Z$中是自然的。所以$- \otimes_{\mathcal{C}} F$是$Z \mapsto \mathcal{E}(F(-), Z)$的左伴随函子，并保持余极限。
:::

::: proof
由@prop:cody-hom和@eq:cody-copower，左边为$\int_c \mathcal{E}(W(c) \cdot F(c), Z) \cong \int_c \mathsf{Set}( W(c), \mathcal{E}(F(c), Z) )$。由@prop:kan-end-nat，此端等于右边。所有步骤关于$W$和$Z$自然。左伴随保持余极限（@thm:adj-preserves-limits）。
:::

由例 2，函子$- \otimes_{\mathcal{C}} F$把$\mathsf{y}(a)$映到$F(a)$。它是@thm:kan-yoneda-extension的扩张$\operatorname{Lan}_{\mathsf{y}} F$。

## 迹作为余端

一个 hom 函子是二元函子，所以它有余端。在向量空间中它是什么？余楔是一族映射$v_V$，作用于$V$的自同态，满足$v_V(g \circ f) = v_{V'}(f \circ g)$，对所有$f \colon V \to V'$和$g \colon V' \to V$成立。你知道一个例子：迹。为用数值验证，令
$$ f = \begin{pmatrix} 1 & 2 \\ 0 & 1 \\ 3 & 0 \end{pmatrix} \colon K^2 \to K^3 , \qquad g = \begin{pmatrix} 1 & 0 & 2 \\ 1 & 1 & 0 \end{pmatrix} \colon K^3 \to K^2 . $$
矩阵$g f$的对角线是$7, 3$，$f g$的对角线是$3, 1, 6$。两个迹都是$10$。

对$n \ge 0$，空间$K^n$构成有限维空间的小满子范畴$\mathcal{M}$，每个同构类对应一个对象。我们在向量空间中取余端，因此映射$v_V$是线性的。

::: proposition prop:cody-trace (迹是一个万有余楔)
设$K$为一个域，设$T \colon \mathcal{M}^{\mathrm{op}} \times \mathcal{M} \to \mathsf{Vect}_K$为函子$T(V', V) = \operatorname{Hom}_K(V', V)$。则
$$ \int^{V} \operatorname{Hom}_K(V, V) \cong K , $$ {#eq:cody-trace}
万有余楔是迹族$\operatorname{tr}_V \colon \operatorname{Hom}_K(V, V) \to K$。
:::

::: proof
对于$f \colon V \to V'$和$g \in T(V', V)$我们有$T(f, V)(g) = g \circ f$和$T(V', f)(g) = f \circ g$。所以余楔条件是
$$ v_V(g \circ f) = v_{V'}(f \circ g) . $$ {#eq:cody-trace-cowedge}
迹是线性的且满足该式，因为两边都是 $\sum_{i, j} g_{ij} f_{ji}$。

设$v_V \colon \operatorname{Hom}_K(V, V) \to Z$为满足@eq:cody-trace-cowedge的线性映射。若线性映射$u \colon K \to Z$满足$u \circ \operatorname{tr}_V = v_V$，且对所有$V$成立，则它必须满足$u(1) = v_K(1)$，因为$\operatorname{tr}_K$是$K$上的恒等映射。所以$u$是唯一的。令$z = v_K(1)$和$u(t) = t z$。我们必须证明$v_V(h) = \operatorname{tr}(h) z$对$V = K^n$成立。两边关于$h$都是线性的，因此可取$h$为矩阵单位$E_{ij}$。

它通过$K$分解：我们有$E_{ij} = \iota_i \circ \pi_j$，其中$\iota_i \colon K \to K^n$, $t \mapsto t e_i$, 且$\pi_j \colon K^n \to K$是第$j$个坐标。由@eq:cody-trace-cowedge，
$$ v_V(E_{ij}) = v_V(\iota_i \circ \pi_j) = v_K(\pi_j \circ \iota_i) = v_K(\delta_{ij}) = \delta_{ij} \, z = \operatorname{tr}(E_{ij}) \, z . $$
对于$n = 0$无须证明，因为$\operatorname{Hom}_K(0, 0) = 0$。
:::

对于同一个$n$，比较@prop:dual-trace-unique。在$\mathsf{Set}$中，迹不是同一函子的万有余楔。映射$h \mapsto \det(1 + h)$也满足@eq:cody-trace-cowedge：由行$(1, -f)$和$(g, 1)$构成的块矩阵的行列式为$\det(1 + g f)$，也是$\det(1 + f g)$，可通过消去其中一个块得到。但$h = 0$和$h = \operatorname{diag}(1, -1)$的迹为$0$，此时值分别为$1$和$0$。因此这些映射不通过迹分解。

::: check chk:cody-tensor
1. 设$\mathcal{C}$是只有一个箭头$f \colon 0 \to 1$的范畴。将集合上的$W \otimes_{\mathcal{C}} F$描述为$W(0) \times F(0) \amalg W(1) \times F(1)$的一个商。
2. 计算$\operatorname{tr}(gf)$和$\operatorname{tr}(fg)$，其中$f = (1, 2)^{\top} \colon K \to K^2$和$g = (3, 4) \colon K^2 \to K$。
3. @prop:cody-trace的证明在哪里用到了$v_V$是线性的？
:::
