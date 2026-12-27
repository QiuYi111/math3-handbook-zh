---
title: 像乘法一样的积
---

本节汇集了一些对象的积。它们结合，并且在自然同构意义下有单位元，先从向量空间的张量积开始。

## 向量空间的张量积

设$K$是域。A2 构造两个向量空间在$K$上的张量积$V \otimes W$，并在@thm:tp-isomorphisms中证明存在唯一线性同构
$$ \alpha \colon (U \otimes V) \otimes W \to U \otimes (V \otimes W) , \qquad \lambda \colon K \otimes V \to V , \qquad \sigma \colon V \otimes W \to W \otimes V $$
满足$\alpha((u \otimes v) \otimes w) = u \otimes (v \otimes w)$、$\lambda(c \otimes v) = c v$和$\sigma(v \otimes w) = w \otimes v$。A2 表明这些都是自然同构。张量积是函子$\otimes \colon \mathsf{Vect}_K \times \mathsf{Vect}_K \to \mathsf{Vect}_K$，它把一对线性映射$f \colon V \to V'$和$g \colon W \to W'$送到满足$(f \otimes g)(v \otimes w) = f(v) \otimes g(w)$的映射$f \otimes g$（@prop:tp-map-product）。因此$(U \otimes V) \otimes W$和$U \otimes (V \otimes W)$是两个函子$\mathsf{Vect}_K^3 \to \mathsf{Vect}_K$，而$\alpha$是它们之间的一族映射，每组三个空间对应一个。

这族映射$\alpha$是自然变换（@def:fnt-natural）。对于线性映射$f \colon U \to U'$、$g \colon V \to V'$和$h \colon W \to W'$，这个方块
$$ \alpha_{U', V', W'} \circ ((f \otimes g) \otimes h) = (f \otimes (g \otimes h)) \circ \alpha_{U, V, W} $$
可交换，因为两边都把$(u \otimes v) \otimes w$送到$f(u) \otimes (g(v) \otimes h(w))$，而这些向量张成$(U \otimes V) \otimes W$。每个$\alpha_{U, V, W}$都是同构，所以$\alpha$是自然同构（@def:fnt-natural-iso）。对$c \otimes v$和$v \otimes w$做同样的计算，可知$\lambda$和$\sigma$是自然的。

在坐标表示中，以克罗内克积的基顺序排列（@def:tp-kronecker）时，矩阵$\alpha_{U, V, W}$是单位矩阵（@sec:mcc-monoidal）。交换$\sigma$对应的置换矩阵，在两个空间的维数均至少为$2$时，并非单位矩阵。

## 另外三个乘积

同样的情形也见于其他范畴。

1. *集合。* 在$\mathsf{Set}$中，映射$((a, b), c) \mapsto (a, (b, c))$是双射$(A \times B) \times C \to A \times (B \times C)$。对于单点集$1 = \{\ast\}$，映射$(\ast, a) \mapsto a$是双射$1 \times A \to A$。这些双射是自然的，理由与上面把纯张量换成元素的运算相同。在$\mathsf{Top}$中，同样的映射在乘积拓扑下是同胚。
2. *直和。* 在$\mathsf{Vect}_K$中，直和$V \oplus W$也在自然同构$((u, v), w) \mapsto (u, (v, w))$的意义下满足结合律，且零空间是单位元。它是$\mathsf{Vect}_K$的乘积（@ex:lim-products），张量积则不是，因为$\dim (V \otimes W) = \dim V \cdot \dim W$。
3. *自函子。* 设$\mathcal{C}$是一个范畴。函子$\mathcal{C} \to \mathcal{C}$组成函子范畴$[\mathcal{C}, \mathcal{C}]$（@def:fnt-functor-category）。复合是其对象上的乘积，单位是恒等函子$1_{\mathcal{C}}$。这里$(H \circ G) \circ F = H \circ (G \circ F)$和$1_{\mathcal{C}} \circ F = F$作为等式成立，不需要同构。复合也通过@def:fnt-horizontal的水平复合作用于$[\mathcal{C}, \mathcal{C}]$的态射。

与其他三种情况不同，自函子一般没有自然同构$G \circ F \cong F \circ G$。对于$\mathsf{Set}$上的函子$F(X) = X \times X$和$G(X) = X + X$，二点集给出$|G(F(X))| = 8$和$|F(G(X))| = 16$。因此单子范畴不要求交换，而@sec:mcc-braided把它作为额外的结构加上。

## 为什么要用同构而不是等式

在$\mathsf{Set}$中，我们可以像许多教材那样把$(A \times B) \times C$与$A \times (B \times C)$等同起来。但这两个集合是不同的，把二者等同起来的计算，每一步都要用到双射$\alpha$。单子范畴把$\alpha$记录为数据，要求它具有自然性，并要求对四个因子重新加括号的两种方式一致。@sec:mcc-coherence的相干定理随后为这种等同提供了依据。

::: check chk:mcc-opening
1. 证明$\lambda \colon K \otimes V \to V$关于$V$是自然的。
2. 写出交换$\sigma \colon K^2 \otimes K^2 \to K^2 \otimes K^2$在基$e_1 \otimes e_1, e_1 \otimes e_2, e_2 \otimes e_1, e_2 \otimes e_2$下的矩阵。
3. 另找两个不同于上面的函子$F, G \colon \mathsf{Set} \to \mathsf{Set}$，满足$G \circ F \not\cong F \circ G$。
:::
