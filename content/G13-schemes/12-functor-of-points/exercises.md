---
title: 练习
---

::: exercise exr:fop-integer-circle {level=1}
求圆$x^2 + y^2 = 1$在$\mathbb{Z}$上的所有点。它们构成什么群？
:::

::: exercise exr:fop-gl2-six {level=1}
$\operatorname{GL}_2(\mathbb{Z}/6)$有多少个元素？利用$\mathbb{Z}/2$上和$\mathbb{Z}/3$上的点。
:::

::: exercise exr:fop-mu4 {level=1}
描述概形$\mu_4$在$\mathbb{F}_5$、$\mathbb{F}_7$和$\mathbb{F}_2$上的点，以及这些点的次数。在每种情形下求出群$\mu_4(k)$。
:::

::: exercise exr:fop-cross {level=1}
用对偶数求$xy = 0$在原点处的切空间。再对点$(1, 0)$做同样的事。
:::

::: exercise exr:fop-idempotents {level=2}
证明函子$F(A) = \{ e \in A : e^2 = e \}$由一个仿射概形表示。对概形$T$来说，$F(T)$意味着什么？
:::

::: exercise exr:fop-squares {level=2}
设$F(A) = \{ a^2 : a \in A \}$。证明没有概形表示$F$。比较$F(\mathbb{Q})$与$F(\mathbb{Q}(\sqrt{2}))$的元素。
:::

::: exercise exr:fop-circle-gm {level=2}
设$R$是一个包含$1/2$和元素$i$且满足$i^2 = -1$的环。证明$R$和$\mathbb{G}_m$上的圆在$R$上是同构的群概形。验证$R = \mathbb{F}_{13}$时的点数。
:::

::: exercise exr:fop-characters {level=2}
设$k$为一个域。求出群概形$\mathbb{G}_m \to \mathbb{G}_m$在$k$上的所有同态。
:::

::: exercise exr:fop-count-subspaces {level=2}
设$q$为有限域的元素个数。证明$\mathbb{F}_q^n$有$\prod_{i = 0}^{r - 1}(q^n - q^i)/(q^r - q^i)$个维数为$r$的子空间。对$r = 2$、$n = 4$、$q = 2, 3$验证这一结论。
:::

::: exercise exr:fop-sequences {level=3}
设$k = \mathbb{F}_2$，设$F(A)$为$k$-代数$A$中只有有限个非零项的序列$(a_1, a_2, \dots)$的集合。

1. 证明$F$是$k$-代数上的Zariski层，并求出$T_0F$。
2. 证明没有$k$-概形能表示$F$。比较$T_0F$的维数与$\mathfrak{m}/\mathfrak{m}^2$的对偶的维数。
:::

::: exercise exr:fop-separated {level=3}
设$G$是域$k$上的群概形。

1. 证明$k$-概形的态射$\operatorname{Spec} k \to X$是闭浸入。
2. 证明$G$在$k$上是分离的。将对角线描述为单位元的逆像。
:::

::: exercise exr:fop-orthogonal {level=3}
设$k$为一个域，$\operatorname{O}_n$为满足$\operatorname{O}_n(A) = \{ M : M^{\mathsf{T}}M = 1 \}$的群概形。求其在$1$处的切空间及其维数。考虑情形$\operatorname{char} k = 2$。$\operatorname{O}_1$是否光滑？
:::

::: exercise exr:fop-alpha-mu {level=3}
1. 证明$\alpha_p$与$\mu_p$作为$\mathbb{F}_p$上的方案是同构的。
2. 证明$\mathbb{F}_p$上的每个群概形同态$\alpha_p \to \mathbb{G}_m$都是平凡的。因此$\alpha_p$与$\mu_p$作为群概形不同构。
:::

::: exercise exr:fop-distinct-points {level=3}
设$\Delta \in \mathbb{Z}[c_1, \dots, c_n]$为@eq:fop-monic中多项式的判别式，设$T$为局部Noether概形。$Z \in F_n(T)$在$T$上是平展的，当且仅当$Z$上的态射$T \to \mathbb{A}^n$的像落在满足$\Delta \neq 0$的开集内。
:::

::: exercise exr:fop-frobenius {level=3}
设$k$为特征$p$的域，设$G$为$\mathbb{G}_a$或$\mathbb{G}_m$在$k$上，带有同态$\varphi : G \to G$，$a \mapsto a^p$。

1. 求$\varphi$的核$K$，并证明$\varphi$在空间$G$的点上是双射。
2. 证明$K$非平凡，且当$A$为代数闭域时，$\varphi$作为映射$G(A) \to G(A)$是满射，但对每个$k$-代数$A$并不成立。
:::

::: exercise exr:fop-hilbert-tangent {level=4 source=grothendieck1961b}
设$k$为域，$B$为$k$-代数，$I \subseteq B$为理想。$I$的一个变形是一个理想$J \subseteq B[\varepsilon] = B \otimes_k k[\varepsilon]$，它在$B$中的像为$I$，并且$B[\varepsilon]/J$在$k[\varepsilon]$上平坦。

1. 证明：$k[\varepsilon]$上的模$M$是平坦的，当且仅当每个满足$\varepsilon m = 0$的$m \in M$都属于$\varepsilon M$。
2. 构造从$\operatorname{Hom}_B(I, B/I)$到$I$的变形集合的双射。
3. 求希尔伯特概形在$k[x, y]$中理想$I = (x, y)^2$处的切空间的维数。
:::

::: exercise exr:fop-count-mod-m {level=2 compute=true}
1. 对小的$r$、$n$和$m$，用机器计算$(\mathbb{Z}/m)^n$中秩为$r$的直和项。使用其子式生成单位理想的矩阵。
2. 找出乘积公式，并比较。对哪些$m$，$\operatorname{Gr}(1, 2)(\mathbb{Z}/m)$与$m + 1$的数目相等？
:::

::: exercise exr:fop-lean {level=2 lean=true}
在Lean中证明：Laurent多项式表示单位函子：环$A$的每个单位$u$都是恰好一个同态$\mathbb{Z}[T, T^{-1}] \to A$下$T$的像。

```lean
import Mathlib

open LaurentPolynomial

example (A : Type*) [CommRing A] (u : Aˣ) :
    ∃! f : ℤ[T;T⁻¹] →+* A, f (T 1) = u := by
  sorry
```
:::

::: lean exr:fop-lean
:::

## 谈谈这一内容。

1. “概形是它作用于环的方式。”这句话让你收获了什么？在带层的空间中，你又能更清楚地看到什么？
2. 模空间的一个点是一个对象。向朋友解释：为什么带有对称性的对象会给所有这类对象的空间带来问题。
3. 米田引理说，一个对象由到它的映射确定。举出数学以外的例子，说明我们通过一个事物与其他事物的关系来认识它，并指出这种类比在哪里失效。

项目：在空间中选取四条一般位置的直线。哪些直线与这四条都相交？用一个关于Plücker坐标的方程表示与给定直线相交的直线，并用@sec:fop-computing中的程序在有限域上计算解的个数。在$\mathbb{F}_p$上，解的个数为$0$、$1$或$2$的情形各出现多少次？
