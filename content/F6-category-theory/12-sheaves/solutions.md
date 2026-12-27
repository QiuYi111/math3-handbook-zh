---
title: 答案与解法
---

## 自我检测

::: answer chk:shv-opening
1. 是的。粘合后的函数$f$是连续的，且对任意满足$x \in U_i$的$i$，有$f(x) = f_i(x) > 0$。正性是局部条件。
2. 局部常值函数在$3$个区间上各自是常值的，因此共有$2^3 = 8$个区间，其中$2$个是常值函数。
3. 若$|f_i| \le M_i$在$U_i$上对于$i = 1, \dots, n$，则拼接后的函数满足$|f| \le \max(M_1, \dots, M_n)$。
:::

::: answer chk:shv-presheaves
1. 每对子集$U \subseteq V$对应一个态射。每个点要么不在任何子集中，要么只在$V$中，要么同时在两者中，因此共有$3^3 = 27$个态射。
2. 是的，因为恒等映射的复合仍是恒等映射。它不是层，因为$F(\varnothing)$有$2$个元素。
3. 开集 $W$ 具有 $W \cap \{a, b\} = \{a\}$。由于 $X \cap \{a, b\} = \{a, b\}$，仅 $W = \{a\}$。
:::

::: answer chk:shv-sheaves
1. 不对，它是常量预层$P_{\mathbb{R}}$，而$(0, 1) \cup (2, 3)$是一个非空但不连通的开集，因此@prop:shv-constant-connected适用。
2. 是的。$F(\varnothing)$是一个点，因此由@prop:shv-sierpinski可知它是一个层。
3. 由@ex:shv-span可知，$F(\{a, b\}) \cong F(\{a\}) \times F(\{b\})$，共有$2 \cdot 3 = 6$个元素。
:::

::: answer chk:shv-stalks
1. 它们相同。连续函数在$[-1/2, 1/2]$上有界，所以它在$0$处的芽是定义在$(-1/2, 1/2)$上的有界函数的芽。因此映射$B_0 \to C_0$是双射。
2. $U_0 = S$ 和 $U_1 = \{1\}$，所以 $F_0 = F(S)$ 和 $F_1 = F(\{1\})$。
3. 在$0$处，否：对$x > 0$，有$\max(0, x) > 0$，因此两条函数在$0$周围的每个区间上都不相同。在$-1$处，是：两条函数在$(-2, 0)$上都是常数$0$。
:::

::: answer chk:shv-etale
1. 这个集合有$3$个连通分支，因此有$2^3 = 8$个截面。
2. 映射$t \mapsto t^2$在$\mathbb{R}$上围绕$0$的任意开集上都不是单射，因此它不是局部同胚。在$\mathbb{R} \setminus \{0\}$上，它把两条半直线各自同胚地映到开集$(0, \infty)$上，因此它是局部同胚。
3. $\pi$将$s \in F(U)$的基本开集映射到$U$，且$\operatorname{Et}(F)$的每一个开集都是基本开集的并。
:::

::: answer chk:shv-sheafification
1. 有界连续函数层$C$。连续函数在每个点的某个开邻域上是有界的，因此包含映射$B \to C$在茎上是双射。所以它诱导的态射$B^{\#} \to C$在茎上是双射，由@thm:shv-stalks-iso可知它是同构。
2. $(a_\ast A)(\{b\})$是一个单点，因为$a \notin \{b\}$。在$c$处的茎是$(a_\ast A)(U_c) = (a_\ast A)(X) = A$。
3. 是的。由@thm:shv-abelian，余核的茎是$G_x / \varphi_x(F_x) = 0$，所以由@thm:shv-stalks-iso，余核是$0$，而余核为$0$的态射是满态射。
:::

::: answer chk:shv-images
1. $f_\ast F = F(p) \times F(q)$，一个有$6$个元素的集合，其中$f^{-1}$是具有该值的常值层。其在$p$和$q$处的茎有$6$个元素，其全局截面$36$。
2. $j_\ast \underline{\mathbb{Z}}((-1, 2)) = \underline{\mathbb{Z}}((-1, 2) \cap (0, 1)) = \underline{\mathbb{Z}}((0, 1)) = \mathbb{Z}$.
3. 由@eq:shv-inverse-stalk可知，茎在每个$x$处为$G_y$。
:::

## 练习题

::: solution exr:shv-continuous-presheaf
连续函数的和、积以及常数都是连续的，限制运算保持这些性质，因此限制是一种环同态。函数$0$和$\max(0, x - 1)$在$(0, 1)$上相等，所以限制不是单射的。函数$1/x$在$(0, 1)$上无界，而连续函数在$\mathbb{R}$上于$[0, 1]$上有界，因此限制不是满射的。
:::

::: solution exr:shv-two-components
这些区间不相交，且$P(\varnothing)$是一个单点，因此所有$4$对都是相容的。$P(X) = \{0, 1\}$有$2$个元素，它们的限制是常值对。由@prop:shv-constant，$P^{\#}(X)$是局部常值函数的集合，共有$2^2 = 4$个元素。
:::

::: solution exr:shv-constant-stalks
局部常值函数$f$在一个含$x$的开集$V$上是常值的，所以它在$x$处的芽是常值$f(x)$的芽。因此$[f]_x \mapsto f(x)$是良定义的映射$\underline{A}_x \to A$。它是满射，因为常值函数是局部常值的。若$f(x) = g(x)$，则$f$和$g$在$x$附近的一个开集上相等，且在这个开集上两者都是常值的，所以该映射是单射。
:::

::: solution exr:shv-section-restriction
$U$上的截面$s$对每个$x \in U$满足$s(x) = x$，因此它仅在$U \subseteq E$时存在，且此时它就是包含映射，而包含映射对子空间拓扑是连续的。对于$V \subseteq U$，限制映射在$U \subseteq E$时把点映到点，在$U \not\subseteq E$时是空映射。在$x$处的茎非空，当且仅当存在开集$U$满足$x \in U \subseteq E$，也就是当$x$是内点时；此时茎是一个单点。
:::

::: solution exr:shv-indiscrete
$X$的覆盖的并集是$X$，因此它包含$X$，不施加任何条件。所以唯一的条件是$\varnothing$的空覆盖：即$F(\varnothing)$是一个单点。于是层的态射就是映射$F(X) \to G(X)$，因为它在$\varnothing$处的分量已被确定。对满足$F(X) = A$且$F(\varnothing)$为单点的层，每个集合$A$都是$F(X)$，因此$F \mapsto F(X)$是等价。含$x$的唯一开集是$X$，所以$F_x = F(X)$。
:::

::: solution exr:shv-sierpinski-morphisms
$S$的每个覆盖都包含$S$，因为只有$S$包含$0$；$\{1\}$的每个覆盖都包含$\{1\}$。包含$U$本身的覆盖不施加任何条件，因为相容族由其$U$上的分量限制得到。所以$F$是层，当且仅当$F(\varnothing)$是一个单点，此时$F$是映射$F(S) \to F(\{1\})$。态射有分量$\varphi_S$和$\varphi_{\{1\}}$，在$\varnothing$处的分量已确定，而关于$\{1\} \subseteq S$的自然性说明这个正方形交换。当$|F(S)|, |F(\{1\})| \in \{1, 2\}$时，映射的个数是$1^1 + 1^2 + 2^1 + 2^2 = 8$。
:::

::: solution exr:shv-locally-bounded
设$L(U)$是$U$上局部有界函数的集合。限制保持函数的局部有界性。函数满足局部性。粘合后的函数在某个$U_i$内、围绕$x$的开集上有界，所以粘合成立。包含映射$B' \to L$在茎上是单射，也是满射，因为局部有界函数在$x$附近的一个开集上有界。所以态射$B'^{\#} \to L$在茎上是双射，由@thm:shv-stalks-iso可知它是同构。函数$1/x$在$(0, 1)$上局部有界但无界。
:::

::: solution exr:shv-skyscraper-image
$(i_\ast A)(U) = A(i^{-1}(U))$：当$x \in U$时它是$A$，当$x \notin U$时它是单点集$A(\varnothing)$。这些是$x_\ast A$的集合和映射。由@thm:shv-image-adjunction和@eq:shv-inverse-stalk，态射$O \to a_\ast A$对应于映射$O_a \to A$。这里$O_a = O(\{a\}) = \{\varnothing, \{a\}\}$，因此有$2^2 = 4$个态射。
:::

::: solution exr:shv-germ-units
若$f(x) \ne 0$，则在$x$附近的开集$V$上$f \ne 0$，且$1/f \in C(V)$给出逆元的芽。若$[f]_x [g]_x = 1$，则$f(x) g(x) = 1$，所以$f(x) \ne 0$。满足$f(x) = 0$的芽构成赋值映射$C_x \to \mathbb{R}$的核，这是一个理想，其商是域$\mathbb{R}$，所以它是极大理想。每个真理想都由非单位组成，因此包含在这个核中，所以该核是唯一的极大理想。
:::

::: solution exr:shv-equalizer-ab
对同态来说，$(p - q)(t) = 0$当且仅当$p(t) = q(t)$，所以$p - q$的核是相容族的集合。在$F(U)$处的正合性说明$e$是单射，在$\prod F(U_i)$处的正合性说明它的像是这个核。两者合起来说明$e$是到相容族集合上的双射，这正是@thm:shv-equalizer的条件。
:::

::: solution exr:shv-separated
设局部性成立，并设$\eta_U(s) = \eta_U(t)$。则$s$和$t$在每个$x \in U$处有相同的芽，所以它们在这些点周围的开集$W_x$上一致，而这些开集覆盖$U$。局部性给出$s = t$。反之，设每个$\eta_U$都是单射，并对覆盖有$s|_{U_i} = t|_{U_i}$。则$s$和$t$有相同的芽，所以$\eta_U(s) = \eta_U(t)$和$s = t$。
:::

::: solution exr:shv-double-cover
在开弧$A = \{ e^{i \theta} : \alpha < \theta < \beta \}$上，当$\beta - \alpha \le 2 \pi$时，映射$e^{i \theta} \mapsto \pm e^{i \theta / 2}$是两个截面，且$p$将$p^{-1}(A)$的两条弧分别同胚地映到$A$上。因此$p$是局部同胚。对于$A$上的两个连续平方根$s$和$s'$，商$s / s'$在连通集上连续取值于$\pm 1$，所以是常数，故恰好有$2$个截面。若$S^1$上有一个截面$s$，则会给出$s(e^{i \theta}) = \varepsilon e^{i \theta / 2}$，对$0 \le \theta < 2 \pi$有常数符号$\varepsilon$。当$\theta \to 2 \pi$时，这趋于$-\varepsilon \ne s(1)$，矛盾。在带平方根$r$的弧$A$上，$s \mapsto s / r$是到$\{\pm 1\}$上局部常值函数的同构，所以该层是局部常值的。一个在弧上具有$2$个截面的常值层，在连通的$S^1$上应有$2$个截面，而不是$0$个。
:::

::: solution exr:shv-polynomial
两次限制等于一次限制，所以$\mathrm{Pol}$是预层；因为截面是函数，局部性成立。局部多项式函数构成层$L$，因为这个条件是局部的。包含映射$\mathrm{Pol} \to L$在茎上是双射，所以诱导映射$\mathrm{Pol}^{\#} \to L$在茎上也是双射，由@thm:shv-stalks-iso得$\mathrm{Pol}^{\#} \cong L$。在区间上，$f$等于某个固定多项式$q$的点附近的点集是开集，其补集也是开集，因为两个多项式在开集上相等就相等。所以在整个区间上$f = q$。在$(0, 1) \cup (2, 3)$上，在$(0, 1)$上取$0$、在$(2, 3)$上取$x$的函数属于$L$；而在$(0, 1)$上为零的多项式是$0$。
:::

::: solution exr:shv-images-compose
$(g \circ f)_\ast F(W) = F(f^{-1}(g^{-1}(W))) = (g_\ast f_\ast F)(W)$，且限制映射相同。由@thm:shv-image-adjunction可知，$f^{-1} \circ g^{-1}$是$g_\ast \circ f_\ast = (g \circ f)_\ast$的左伴随，$(g \circ f)^{-1}$也是。同一个函子的两个左伴随彼此同构。对开集$W \subseteq U$，由@ex:shv-images得$j^{-1} G(W) = G(W)$，所以$j^{-1} j_\ast F(W) = j_\ast F(W) = F(W \cap U) = F(W)$，且限制映射相同。因此$j^{-1} j_\ast F \cong F$。
:::

::: solution exr:shv-leray
$K$的补集是不相交开区间的并。在每个有界间隙$(a, b)$（$a, b \in K$）上，线性延拓$f$；在无界间隙上，延拓为常数。在点$x \in K$处，延拓从两侧都连续。在终点为$x$的间隙上，该线性函数趋于$f(x)$；否则，邻近的新值介于$f$在$K$上靠近$x$的点处的取值之间。把这个延拓限制到每个开集$U \supseteq K$上，可知从余极限出发的映射是满射。当$K = \{0\}$时，余极限是茎$C_0$，$0$与$x$的芽都映到$0 \in C(\{0\}) = \mathbb{R}$，但它们不同。
:::

::: solution exr:shv-godement
在以$z_0$为圆心的圆盘$D$上，从$g(z_0)$的一个固定对数出发，沿$\exp$提升$t \mapsto g(z_0 + t (z - z_0))$。提升是唯一的；紧性论证表明终点连续依赖于$z$，所以$g$在$D$上连续，并且$Q(D) = 0$。对$X$上的$g$，同样的论证给出$[0, 2 \pi]$上的提升$L$，且$\exp(L(2 \pi)) = \exp(L(0))$，所以数$(L(2 \pi) - L(0)) / (2 \pi i)$是整数。它在乘积下相加；对$g = \exp \circ f$，当$L(t) = f(e^{it})$时它为$0$，所以它在$Q(X)$上有定义。对$g(z) = z^n$它为$n$，所以是满射。若它为$0$，沿从圆周出发的射线提升，就得到$g$在$X$上的连续对数，所以该映射是单射。
:::

::: solution exr:shv-compute
程序打印$904$和$26$。由@ex:shv-span可知，层满足$F(\{a, b\}) \cong F(\{a\}) \times F(\{b\})$，所以当集合至多有$2$个元素时，$F(\{a\})$和$F(\{b\})$中有一个是点。若两者都是点，则$F(X)$有$1$或$2$个元素：共$2$个层。若$|F(\{b\})| = 2$，则映射$F(\{a, b\}) \to F(\{b\})$是$2$个双射之一，而$F(X) \to F(\{a, b\})$是$2 + 4$个映射之一：共$12$个层。情形$|F(\{a\})| = 2$给出$12$种更多情况，所以$2 + 12 + 12 = 26$。在 Sierpiński 空间上，$\sum o^s e^o = 36$取决于$F(\varnothing)$的大小$e, o, s \in \{1, 2\}$，$F(\{1\})$和$F(S)$，而$8$个层是满足$e = 1$的项。
:::

::: solution exr:shv-lean
定理`TopCat.Sheaf.eq_of_locally_eq`的陈述正是这个，所以证明只有一行。

```lean
example {X : TopCat.{0}} (F : TopCat.Sheaf (Type 0) X) {ι : Type} (U : ι → Opens X)
    (s t : F.1.obj (op (iSup U)))
    (h : ∀ i, F.1.map (Opens.leSupr U i).op s = F.1.map (Opens.leSupr U i).op t) :
    s = t :=
  F.eq_of_locally_eq U s t h
```
:::
