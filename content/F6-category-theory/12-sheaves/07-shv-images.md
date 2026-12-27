---
title: 直接像与逆像
---

本节将层沿连续映射$f \colon X \to Y$移动。在$X$上的层通过开集的原像进行推进，而在$Y$上的层通过芽进行拉回，这两个函子互为伴随。

## 两个函子

::: definition def:shv-images (直接像与逆像)
设$f \colon X \to Y$连续。设$F$是$X$上的层。**层的直接像**$f_\ast F$是$Y$上的层，其取值为$f_\ast F(V) = F(f^{-1}(V))$，限制映射来自$F$。设$G$是$Y$上的层。**层的逆像**$f^{-1} G$是下列预层的层化：
$$ P(U) = \operatorname{colim}_{V \supseteq f(U)} G(V) , $$ {#eq:shv-inverse-image}
其中，余极限取遍$Y$中包含$f(U)$的开集$V$，按反包含关系排序。
:::

::: lean def:shv-images
:::

这些集合$f^{-1}(V)$是开集，因为$f$是连续的（@def:tmap-continuous），且$V$的一个覆盖的原像覆盖了$f^{-1}(V)$，所以$f_\ast F$是一个层。在@eq:shv-inverse-image中的余极限是过滤的，如同在茎处一样。对于每一个开集$V \ni f(x)$，开集$f^{-1}(V)$包含$x$和$f(f^{-1}(V)) \subseteq V$。因此，$P$在$x$处的茎的双重余极限是$V \ni f(x)$的余极限，以及$P$的茎，由@thm:shv-sheafification可知，也是$f^{-1} G$的茎。
$$ (f^{-1} G)_x \cong G_{f(x)} . $$ {#eq:shv-inverse-stalk}
用不连续截面空间（étalé 空间）来表述，$f^{-1} G$是映射$\{ (x, g) : g \in G_{f(x)} \} \subseteq X \times \operatorname{Et}(G)$→$X$的连续截面的层。

::: theorem thm:shv-image-adjunction (逆像是直接像的左伴随)
对于连续映射$f \colon X \to Y$，逆像$f^{-1} \colon \mathsf{Sh}(Y) \to \mathsf{Sh}(X)$是直接像$f_\ast \colon \mathsf{Sh}(X) \to \mathsf{Sh}(Y)$的左伴随（@def:adj-adjunction）。
:::

::: proof
设$G$是$Y$上的层，$F$是$X$上的层。由@def:shv-sheafification，态射$f^{-1} G \to F$与预层态射$P \to F$一一对应。由余极限的泛性质，这样的态射就是一族映射$\alpha_{U, V} \colon G(V) \to F(U)$（对满足$f(U) \subseteq V$的取值），并与$U$和$V$中的限制映射相容。态射$G \to f_\ast F$则是一族映射$\beta_V \colon G(V) \to F(f^{-1}(V))$，关于$V$自然。而$f(U) \subseteq V$恰好在$U \subseteq f^{-1}(V)$时成立。因此，$\beta$给出$\alpha_{U, V}(t) = \beta_V(t)|_U$，而$\alpha$给出$\beta_V = \alpha_{f^{-1}(V), V}$。两个对应互为逆映射，并且关于$F$和$G$自然。
:::

::: lean thm:shv-image-adjunction
:::

@fig:shv-images画出了这两个函子，并在一个小例子中验证了伴随关系。

::: figure fig:shv-images {fig=f6-shv-images width=0.95}
沿连续映射的直接像与逆像。左：连续映射$f \colon X \to Y$给出直接像$f_\ast \colon \mathsf{Sh}(X) \to \mathsf{Sh}(Y)$和逆像$f^{-1} \colon \mathsf{Sh}(Y) \to \mathsf{Sh}(X)$，满足$f^{-1} \dashv f_\ast$。右：对从离散空间$\{p, q\}$到一点的映射$f$，$\{p, q\}$上的层$F$是一对集合，且$f_\ast F = F(p) \times F(q)$。当$|A| = 2$、$|F(p)| = 2$和$|F(q)| = 3$时，程序统计出$2^2 \cdot 3^2 = 36$个态射$f^{-1} A \to F$和$6^2 = 36$个映射$A \to f_\ast F$，并验证伴随关系的双射与它们相符。
:::

::: example ex:shv-images (三对像)
1. *开子集。* 对开集的包含映射$j \colon U \to X$，有$j_\ast F(V) = F(V \cap U)$。对开集$W \subseteq U$，$W$是$X$中包含$W$的最小开集，因而$j^{-1} G(W) = G(W)$，即$G$限制到$U$的开子集上。
2. *到一点的映射。* 对$f \colon X \to \{\ast\}$，$f_\ast F$是全局截面的集合$F(X)$。@eq:shv-inverse-image的预层是常值预层$P_A$，所以由@prop:shv-constant得$f^{-1} A = \underline{A}$。伴随关系说明，态射$\underline{A} \to F$就是一个映射$A \to F(X)$，如@fig:shv-images所示。
3. *一个点。* 对包含映射$i \colon \{x\} \to X$，$i_\ast A$是@def:shv-skyscraper的上层（skyscraper）层$x_\ast A$，这解释了它的记号。由@eq:shv-inverse-stalk，$i^{-1} G = G_x$。伴随关系给出$\operatorname{Hom}(G_x, A) \cong \operatorname{Hom}(G, x_\ast A)$。
:::

对$g \colon Y \to Z$，等式$(g \circ f)^{-1}(W) = f^{-1}(g^{-1}(W))$给出$(g \circ f)_\ast = g_\ast \circ f_\ast$。于是左边的伴随在同构意义下一致：$(g \circ f)^{-1} \cong f^{-1} \circ g^{-1}$，因为伴随在同构意义下唯一。

## 解析函数 {#sec:shv-link-n5 link=N5}

本节把本章与 N5 联系起来，书中其余部分不依赖本节。$\mathbb{C}$的开集上的全纯函数构成一个层$\mathcal{O}$，因为全纯性是局部条件，如@prop:shv-continuous所示。$z_0$处的芽是关于$z - z_0$的幂级数，且收敛半径为正。由恒等定理，连通开集上的截面由它在某一点的芽唯一确定。因此，与$C$不同，$\mathcal{O}$的étalé 空间是豪斯多夫的。一个芽沿路径的解析延拓会描出$\operatorname{Et}(\mathcal{O})$的一个连通分支。对对数在$1$处的芽，这个分支就是对数的黎曼面，它是$\mathbb{C} \setminus \{0\}$上的一个“空间”，就像@fig:shv-covering中的螺旋面一样。复指数函数以及@prop:shv-exponential的环绕数将在 N5 中再次出现。

G13 用环的层来构造概形，G7 研究簇上的正则函数，它们构成一个层。G4 处理流形上的光滑函数，它们也构成一个层；G5 研究覆盖空间和局部常值层。

::: check chk:shv-images
1. 对图中的$f \colon \{p, q\} \to \{\ast\}$与层$F$，$f^{-1} f_\ast F$是什么？
2. 对$(0, 1)$到$\mathbb{R}$的包含映射$j$，$j_\ast \underline{\mathbb{Z}}$在$(-1, 2)$上的截面是什么？
3. 当$f$是值为$y$的常值映射时，$f^{-1} G$在$x$处的茎是什么？
:::
