---
title: 练习
---

::: exercise exr:shv-continuous-presheaf {level=1}
证明连续函数在$\mathbb{R}$上构成一个环预层$C$，限制映射为环同态。证明限制映射$C(\mathbb{R}) \to C((0, 1))$既不是单射也不是满射。
:::

::: exercise exr:shv-two-components {level=1}
设$X = (0, 1) \cup (2, 3)$，并设$P$是$X$上取值为$\{0, 1\}$的常值预层。对$X$用它自己的两个区间构成的覆盖，数出相容族和$P(X)$的元素。$P^{\#}(X)$有多少个元素？
:::

::: exercise exr:shv-constant-stalks {level=1}
证明常值层$\underline{A}$的每个茎都是$A$，并且两个局部常值函数在$x$处有相同的芽，当且仅当它们在$x$处取值相同。
:::

::: exercise exr:shv-section-restriction {level=1}
设$E \subseteq X$是一个子空间，$p \colon E \to X$是它的包含映射。证明$\Gamma(U, p)$在$U \subseteq E$时是一个单点，否则为空集，并给出限制映射。证明在$x$处的茎当$x$是$E$的内点时是一个单点，否则为空集。
:::

::: exercise exr:shv-indiscrete {level=2}
设$X$的拓扑只有开集$\varnothing$和$X$。证明$F \mapsto F(X)$是从$\mathsf{Sh}(X)$到$\mathsf{Set}$的等价，并计算层的茎。
:::

::: exercise exr:shv-sierpinski-morphisms {level=2}
证明@prop:shv-sierpinski。说明 Sierpiński 空间[1]上的层态射就是一个交换方块，并手算出：在其集合分别有$1$个或$2$个元素的$S$上，共有多少个$8$层。
:::

::: exercise exr:shv-locally-bounded {level=2}
设$B'(U)$为所有从$U \to \mathbb{R}$到有界函数的集合，无论是否连续。证明：在每一点附近有界的函数（即在每一点处都存在一个开邻域使其有界）构成一个层，且该层是$B'$的层化。给出一个定义在$(0, 1)$上的截面，该截面不属于$B'((0, 1))$。
:::

::: exercise exr:shv-skyscraper-image {level=2}
设$i \colon \{x\} \to X$为一点的包含映射。证明$i_\ast A \cong x_\ast A$。对于跨度空间上的开子集预层$O$以及$|A| = 2$，计算满足@thm:shv-image-adjunction的态射$O \to a_\ast A$的个数。
:::

::: exercise exr:shv-germ-units {level=2}
连续函数层在$\mathbb{R}$上的茎$C_x$是一个环。证明：$f$的芽是单位当且仅当$f(x) \ne 0$。由此推出：具有$f(x) = 0$的芽构成$C_x$的唯一极大理想。
:::

::: exercise exr:shv-equalizer-ab {level=3}
设$F$为一个阿贝尔群的预层。证明$F$是一个层，当且仅当，对每个开集$U$的覆盖，序列$0 \to F(U) \to \prod F(U_i) \to \prod F(U_i \cap U_j)$是精确的，其中映射$e$和$p - q$来自@eq:shv-equalizer。
:::

::: exercise exr:shv-separated {level=3}
证明一个预层$F$满足@def:shv-sheaf中的局部性条件，当且仅当每个映射$\eta_U \colon F(U) \to F^{\#}(U)$是单射。
:::

::: exercise exr:shv-double-cover {level=3}
设$p \colon S^1 \to S^1$是单位圆在$\mathbb{C}$中的映射$z \mapsto z^2$。证明$p$是局部同胚，且其截面层在每个开弧$A \ne S^1$上有$2$个元素，在$S^1$上则没有元素。由此推出它是局部常值的，但不是常值的。
:::

::: exercise exr:shv-polynomial {level=3}
设$\mathrm{Pol}(U)$为开集$U \subseteq \mathbb{R}$上由多项式限制得到的函数组成的集合。证明$\mathrm{Pol}$是满足局部性的预层，且其层化是“在每个点附近都是多项式”的函数层。证明二者在每个开区间上一致，但在$(0, 1) \cup (2, 3)$上不一致。
:::

::: exercise exr:shv-images-compose {level=3}
设$f \colon X \to Y$和$g \colon Y \to Z$连续。证明$(g \circ f)_\ast = g_\ast \circ f_\ast$和$(g \circ f)^{-1} \cong f^{-1} \circ g^{-1}$。对于开集$U$的包含$j$，说明$j^{-1} j_\ast F \cong F$。
:::

::: exercise exr:shv-leray {level=4 source=leray1946}
兰兰的第一批层将模分配给空间的闭集。对于闭集$K \subseteq \mathbb{R}$，证明：定义在$K$上的每个连续函数都能通过对有界间隙作线性插值延拓到$\mathbb{R}$。证明从$\operatorname{colim}_{U \supseteq K} C(U)$到$C(K)$的映射是满射，并且当$K = \{0\}$时它不是单射。
:::

::: exercise exr:shv-godement {level=4 source=godement1958}
戈德曼的书构建了层上同调，它用来衡量@prop:shv-exponential中的粘贴何时失效。设$Q$是那里$\exp$的预层余核。证明对每个开圆盘$D \subseteq \mathbb{C} \setminus \{0\}$，都有$Q(D) = 0$。对于$g \in C(X, \mathbb{C}^\times)$，将$t \mapsto g(e^{it})$沿$\exp$提升为$[0, 2 \pi]$上的连续函数$L$，并证明$g \mapsto (L(2 \pi) - L(0)) / (2 \pi i)$给出同构$Q(X) \cong \mathbb{Z}$。
:::

::: exercise exr:shv-compute {level=2 compute=true}
使用包`sheaf`，列出跨度空间上集合有$1$个或$2$个元素的预层，并验证$904$个中有$26$个是层。用@ex:shv-span解释数字$26$。对 Sierpiński 空间重复此过程，它有$36$个预层和$8$个层；再对一个你选择的、有$3$个点的拓扑重复此过程。
:::

::: exercise exr:shv-lean {level=2 lean=true}
在 Mathlib 中，空间`X`上的类型层是一个`TopCat.Sheaf (Type) X`，而`Opens.leSupr U i`是`U i`到并集中的包含映射。用`TopCat.Sheaf.eq_of_locally_eq`证明@def:shv-sheaf的局部性条件。

```lean
import Mathlib.Topology.Sheaves.SheafCondition.UniqueGluing
open CategoryTheory TopologicalSpace Opposite

example {X : TopCat.{0}} (F : TopCat.Sheaf (Type 0) X) {ι : Type} (U : ι → Opens X)
    (s t : F.1.obj (op (iSup U)))
    (h : ∀ i, F.1.map (Opens.leSupr U i).op s = F.1.map (Opens.leSupr U i).op t) :
    s = t := by
  sorry
```
:::

::: lean exr:shv-lean
:::

## 谈谈它

- 连续性、可微性和局部常数性是局部性质，而有界性不是。找出另一个关于函数的条件，并判断它是否构成一个层。
- 一个层是一个函子、一个关于$X$的空间，以及通过截面粘合的一族茎。三种观点中，哪种观点使本章的每项证明最为简便？
- 一个小项目：使用包`sheaf`，计算$3$个点上的$29$种拓扑上的随机预层的层化，并验证每个单位映射$\eta \colon P \to P^{\#}$在茎上有双射作用。
