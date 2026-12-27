---
title: 导出范畴丢失了什么
---

## 在小集合上为零的态射

层可以粘合：只要知道一个层映射在开覆盖的各个集合上的值，就知道了这个映射。导出范畴中的态射不具备这一性质。

::: example ex:tdrf-gluing (粘合不成立)
用两个开弧$U$和$V$覆盖圆周。由@thm:dcat-ext
$$ \operatorname{Hom}_{\mathsf{D}(\mathsf{Sh}(S^1))}(\mathbb{Z}, \mathbb{Z}[1]) = H^1(S^1, \mathbb{Z}) \cong \mathbb{Z} . $$
设$\varepsilon$为一个生成元。在弧$U$上，它是$H^1(U, \mathbb{Z}) = 0$中的一个元素；在弧$V$上也是如此。因此$\varepsilon$和$0$在$U$上和$V$上相等，但$\varepsilon \neq 0$。

它们的锥也不同。$0$的锥是$(\mathbb{Z} \oplus \mathbb{Z})[1]$。$\varepsilon$的锥是$\mathcal{E}[1]$，其中$0 \to \mathbb{Z} \to \mathcal{E} \to \mathbb{Z} \to 0$的扩张类是$-\varepsilon$（@thm:dcat-ext）。这个层在每条弧上都是$\mathbb{Z}^2$，绕圆周一圈的作用由行为$(1, 1)$和$(0, 1)$的矩阵给出，对角元以外的项可相差一个符号。因此这两个锥在$U$上和$V$上同构。但它们在圆周上不同构，因为$H^0(S^1, \mathbb{Z}^2) = \mathbb{Z}^2$而$H^0(S^1, \mathcal{E}) = \mathbb{Z}$。
:::

@fig:tdrf-gluing展示了丢失了哪些信息。

::: figure fig:tdrf-gluing {fig=a10-tdrf-gluing width=0.9}
圆上的态射$\mathbb{Z} \to \mathbb{Z}[1]$。在弧$U$和$V$上各有一个从$\varepsilon$到$0$的同伦。在同伦在重叠部分的两部分上，同伦的差分别是整数$0$和$1$，而这个差正是导出范畴所丢失的。
:::

在每条弧上，$\varepsilon$是$0$，这是有原因的，原因就在于同伦，而导出范畴只保留这一事实。不函子性的锥（@prop:tria-cone-not-functor）是同一信息丢失的另一种表现形式。

## 增强

这些信息在复形$\operatorname{Hom}^\bullet(A, B)$中仍然存在。一个 *dg 范畴* $\mathcal{C}$有对象，每两个对象之间有一个复形$\operatorname{Hom}_{\mathcal{C}}(A, B)$，还有结合性的复合，它是复形之间的态射$\operatorname{Hom}_{\mathcal{C}}(B, C) \otimes \operatorname{Hom}_{\mathcal{C}}(A, B) \to \operatorname{Hom}_{\mathcal{C}}(A, C)$，并含有单位元。它的同伦范畴$H^0(\mathcal{C})$有相同的对象，态射是群$H^0(\operatorname{Hom}_{\mathcal{C}}(A, B))$。如果$\mathcal{C}$具有移位和锥，那么$H^0(\mathcal{C})$是三角范畴。

::: definition def:tdrf-enhancement (增强) {lean="none: Mathlib has no dg categories and their enhancements"}
三角范畴$\mathcal{T}$的一个**dg 增强**，是一个具有移位和锥的 dg 范畴$\mathcal{C}$，连同三角范畴之间的一个等价$H^0(\mathcal{C}) \simeq \mathcal{T}$。
:::

例如，取$R$-模的 K-内射复形，它们之间的态射复形为$\operatorname{Hom}^\bullet_R$。由@thm:dcat-unbounded，它们是$\mathsf{D}(R)$的一个增强。在增强结构中，锥是关于次数为$0$的闭态射的函子，并且只要保留同伦，粘合就成立@keller2006。

::: theorem thm:tdrf-lunts-orlov (Lunts 与 Orlov) {lean="none: the statement uses dg categories and their enhancements, which Mathlib does not have"}
设$k$是一个域。$k$-代数$A$的导出范畴$\mathsf{D}(A)$有$k$-线性增强，并且在准等价意义下唯一。对于$k$上的拟射影概形$X$，其拟凝聚层的导出范畴、其完美复形的导出范畴，以及凝聚层的有界导出范畴，也都有同样的性质。
:::

一个*准等价*是具有两个性质的 dg 范畴之间的函子。它在所有态射复形上都是拟同构，并且在$H^0$上是等价。如果这样一串函子能把两个增强连接起来，就认为这两个增强相同。证明见[@luntsorlov2010]。我们只把这个定理当作信息来使用。

这个定理并非对所有三角范畴都成立。@exr:tria-no-model的范畴没有增强。Rizzardo 与 Van den Bergh 发现，存在一个域上的三角范畴，它有两种不同的增强[@rizzardovandenbergh2019]。

## 更新的形式

增强是*稳定无穷范畴*的一种形式。许多现代文献把它作为首要概念，再由此得到三角范畴。Clausen 与 Scholze 的凝聚数学就是这样做的。在那里，凝聚阿贝尔群的导出范畴替代了表现不佳的拓扑群范畴[@scholze2022]。其关于液态向量空间的核心定理断言，某些群$\operatorname{Ext}^i$是$0$[@scholze2021]。这个定理已于 2022 年 7 月在 Lean 中验证[@commelin2022]。该项目需要把本卷的长正合序列和$\operatorname{Ext}$群在 Lean 中形式化。

::: check chk:tdrf-beyond
1. 找出$\mathbb{Z} \oplus \mathbb{Z}[1]$在圆周上两个不同的自同态，它们在$U$上和$V$上相等。
2. dg 范畴中的哪些态射给出$H^0(\mathcal{C})$中的态射？
3. 为什么@ex:tdrf-gluing不与层的粘合矛盾？
:::
