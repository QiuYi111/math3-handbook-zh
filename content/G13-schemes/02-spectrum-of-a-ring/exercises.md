---
title: 练习
---

::: exercise exr:aff-eighty-four {level=1}
1. 求$84$在$\operatorname{Spec}\mathbb{Z}$上的零点及其重数，并求其在$5$、$11$、$13$以及点$(0)$处的值。
2. 求最小的数$n > 0$，使它和$84$的零点相同（不计重数），并求$1$在$5$处的值。
:::

::: exercise exr:aff-real-points {level=1}
1. 求$f = x^4 - 1$在$\operatorname{Spec}\mathbb{R}[x]$及在$\operatorname{Spec}\mathbb{C}[x]$上的零点，并给出其剩余域。
2. 求$x^3$在$\operatorname{Spec}\mathbb{R}[x]$的点$(x^2 + x + 1)$处的值。
3. 设$f \in \mathbb{R}[x]$，且$f \ne 0$。证明$\operatorname{ord}_x(f) \, [\kappa(x) : \mathbb{R}]$对所有闭点$x$求和等于$\deg f$。这里$\operatorname{ord}_x(f)$是$f$中生成$\mathfrak{p}_x$的首一多项式的指数。
:::

::: exercise exr:aff-z12-open-sets {level=1}
对$\operatorname{Spec}\mathbb{Z}/12$的每个开集$U$，找出所有满足$D(f) = U$的$f \in \mathbb{Z}/12$。然后求每个$U$上的函数环。哪些$f$是幂等的？
:::

::: exercise exr:aff-value-fraction {level=1}
设$s = (x^2 + 1)/x$在$\operatorname{Spec}\mathbb{Q}[x]$的开集$D(x)$上成立。

1. 求$s$在$(x - 2)$和$(x^2 - 2)$处的值。
2. $s$在哪些点处取值为$0$？在哪些点处取值为$2$？
:::

::: exercise exr:aff-empty-basic {level=2}
设$A$为一个环，$s, f \in A$。

1. 证明：恰在$f$幂零时$D(f)$为空。再证明：$s$恰在$fs$幂零时在$D(f)$的所有点处都取值为$0$。
2. 证明：$f^ns = 0$对某个$n \ge 0$成立，当且仅当$s$作为$D(f)$上的函数恒为$0$。
3. 在$k[x, y]/(x^2, xy^3)$中，对$s = x$和$f = y$求$n$。描述使$x$为$0$的开集。
:::

::: exercise exr:aff-product {level=2}
设$A$和$B$为环。

1. 证明$\operatorname{Spec}(A \times B)$是两个开子空间的不相交并，且这两个开子空间分别同构于$\operatorname{Spec} A$和$\operatorname{Spec} B$。将此结论推广到有限积环的情形。
2. 证明：无穷多个非零环的乘积$A_i$的谱，含有并集$\operatorname{Spec} A_i$之外的点。
:::

::: exercise exr:aff-injective {level=2}
设$f : \operatorname{Spec} B \to \operatorname{Spec} A$是$\varphi : A \to B$的态射。

1. 证明$\varphi$是单射当且仅当$f^\flat : \mathcal{O}_{\operatorname{Spec} A} \to f_\ast\mathcal{O}_{\operatorname{Spec} B}$是单射。
2. 证明此时$f$的像稠密。只要$f$的像稠密，$\varphi$就一定单射吗？
:::

::: exercise exr:aff-contact {level=2}
设$k$是一个域。

1. 求方案论交集$y = x^2$与$y = x^3$的环。证明其在原点处的局部环的长度为$2$。
2. 设$F, G \in k[x]$互不相同，且满足$F(0) = G(0)$。求$y = F(x)$与$y = G(x)$的交在$(0, F(0))$处的局部环的长度。
:::

::: exercise exr:aff-reducible-curve {level=2}
设 $B = \mathbb{Z}[x]/(4x - 2)$。求 $\operatorname{Spec} B$的所有点。证明 $B \cong \mathbb{F}_2[x] \times \mathbb{Z}[1/2]$，并找出属于该乘积的 $B$的幂等元。
:::

::: exercise exr:aff-infinite-cover {level=3}
1. 设$(f_i)_{i \in I}$是$A$中的任意一族，生成单位理想，且$M$是$A$-模。由@thm:aff-exact可推得$0 \to M \to \prod_i M_{f_i} \to \prod_{i, j} M_{f_if_j}$是精确的。
2. 设$A = k[x]$，并取只含一个元素$f_1 = x$的族。找一个使第一个映射不是单射的模，再找一个使序列在中间不精确的模。
:::

::: exercise exr:aff-punctured-ring {level=3}
设$A$为任意环，$X = \operatorname{Spec} A[x, y]$和$U = D(x) \cup D(y)$。

1. 证明限制$A[x, y] \to \Gamma(U, \mathcal{O}_X)$是同构。
2. 对于哪些环 $A$，$U$是一个仿射方案？
:::

::: exercise exr:aff-quasi-compact {level=3}
设$U$是$\operatorname{Spec} A$的一个开子集。

1. 证明$U$是准紧的，当且仅当它是有限多个基本开集的并，当且仅当它的补集是$V(J)$，其中$J$是有限生成的理想。
2. 设$A$是$\mathbb{F}_2$中所有序列$(a_1, a_2, \dots)$构成的环，并设$I$是由只有有限多项等于$1$的序列构成的理想。证明$U = \operatorname{Spec} A \setminus V(I)$是无穷离散空间，但它不是拟紧的。
3. 证明限制$A \to \Gamma(U, \mathcal{O})$仍然是同构。
:::

::: exercise exr:aff-ultrafilters {level=3}
集合$S$上的*超滤*是$S$的一族子集$F$，满足三条性质。如果$P, Q \in F$，则$P \cap Q \in F$。如果$P \in F$且$P \subseteq Q \subseteq S$，则$Q \in F$。对每个$P \subseteq S$，$P$和$S \setminus P$中恰有一个属于$F$。设$A$是所有函数$\mathbb{N} \to \mathbb{F}_2$构成的环，并设$1_P \in A$是在$P$上取$1$、在$P$之外取$0$的函数。

1. 证明$\mathfrak{p} \mapsto \{ P : 1_P \notin \mathfrak{p} \}$是从$\operatorname{Spec} A$到$\mathbb{N}$上超滤子集合的双射。
2. 哪些超滤子位于$D(1_P)$？哪些属于$n \in \mathbb{N}$中的数？证明还存在其他的。
:::

::: exercise exr:aff-unit-counit {level=3}
由@thm:aff-adjunction，从局部环空间到环范畴的反范畴的函子$\Gamma$有右伴随$\operatorname{Spec}$（@def:adj-adjunction）。

1. 描述单位$u_X : X \to \operatorname{Spec}\Gamma(X, \mathcal{O}_X)$在点上的作用，并描述余单位。验证两条三角恒等式。
2. 求$u_X$，其中$X$是无穷多个$\operatorname{Spec}\mathbb{F}_2$的无交并，每个$n \in \mathbb{N}$对应一个。问$u_X$是开映射吗？
:::

::: exercise exr:aff-hausdorff {level=3}
1. 证明$\operatorname{Spec} A$是Hausdorff空间当且仅当$A$中的每一个素理想都是极大理想。可使用@exr:prsp-reduced-dim-zero。
2. 设$A$是约化的，且谱是 Hausdorff 空间。证明结构层的每个茎都是域。$A$一定是域的乘积吗？
:::

::: exercise exr:aff-finite-space {level=4 source=hochster1969}
设$X$是有限的$T_0$空间。证明$X$同胚于某个环$A$的$\operatorname{Spec} A$。提示：对点数归纳，使用$\mathbb{Q}$-代数。取一点$w$，使$\{ w \}$是开集，再取一个环$C$，其谱为$X \setminus \{ w \}$。然后把$C$与某个整环的子环结合起来，这个整环有有限多个极大理想，且其中$w$是素理想$(0)$。
:::

::: exercise exr:aff-five-fractions {level=2 compute=true}
使用 @alg:aff-glue。

1. 在$\operatorname{Spec}\mathbb{Z}$上粘合五个分数$\frac{19635}{1155}$、$\frac{13090}{770}$、$\frac{7854}{462}$、$\frac{5610}{330}$、$\frac{3570}{210}$。可以去掉其中一个吗？
2. 在$\mathbb{F}_7[x]$中，令$f_i = \prod_{j \ne i}(x - j)$对于$i, j = 0, \dots, 4$，令$g = 5x^3 + x^2 + 3$，并将$gf_i/f_i$粘贴到$\operatorname{Spec}\mathbb{F}_7[x]$上。然后将$v_if_i/f_i$与$v = (3, 2, 5, 0, 3)$沿闭子方案$x(x - 1)(x - 2)(x - 3)(x - 4) = 0$粘贴在一起。结果为何相同？
3. 设$m = 27720 = 8 \cdot 9 \cdot 5 \cdot 7 \cdot 11$。在$\operatorname{Spec}\mathbb{Z}/m$上取$f_i = m/q_i$，其中$q = (8, 9, 5, 7, 11)$，并粘合分数$i f_i/f_i$、$i = 1, \dots, 5$。结果能同时解出哪五个同余式？
:::

::: exercise exr:aff-lean {level=2 lean=true}
证明$D(fg) = D(f) \cap D(g)$，先在纸上进行，然后在Lean中实现。在Mathlib中，`PrimeSpectrum R`中的点是素数`x.asIdeal`，而`⊓`是开集的交集。不得使用`PrimeSpectrum.basicOpen_mul`。

```lean
import Mathlib.RingTheory.Spectrum.Prime.Topology

open PrimeSpectrum in
example (R : Type*) [CommRing R] (f g : R) :
    basicOpen (f * g) = basicOpen f ⊓ basicOpen g := by
  sorry
```
:::

::: lean exr:aff-lean
:::

## 谈谈它

- 向朋友解释：一个数怎样能成为函数，以及$7/12$在$3$处的极点是什么。
- 与小组讨论：当你将$(0)$计为$\operatorname{Spec}\mathbb{Z}$的一个点时，你获得了什么？
- 教一位已了解分析中单位分解的人，如何粘合$42/6$、$70/10$和$105/15$。被凸函数替换的是什么？
- 项目：在一张图上画出$\operatorname{Spec}\mathbb{Z}[x]$及其曲线$x^3 - x - 1 = 0$，覆盖不超过$13$的素数。用程序找出它的点。再找出$23$上的纤维，并解释你看到的情形。
