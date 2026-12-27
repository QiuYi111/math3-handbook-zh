---
title: 练习
---

::: exercise exr:prsp-primes-zn {level=1}
求$\mathbb{Z}/12$和$\mathbb{Z}/30$的素理想。其中哪些是极大理想？求元素$7$在两个谱的每个点上的值。
:::

::: exercise exr:prsp-nilradical-examples {level=1}
求 $\mathbb{Z}/72$ 的幂零根，并列出它的元素。然后对域 $k$，求 $k[x]/(x^3 - x^2)$ 的素理想和幂零根。
:::

::: exercise exr:prsp-field-product {level=1}
设$k$为一个域。求$\operatorname{Spec} k$和$\operatorname{Spec}(k \times k)$及其拓扑。哪些点是闭点？
:::

::: exercise exr:prsp-spec-z-topology {level=1}
1. 证明$\operatorname{Spec}\mathbb{Z}$中任意两个非空开集相交。
2. 证明无限个非零素数的闭包是$\operatorname{Spec}\mathbb{Z}$。
3. 给非零素数的集合赋予子空间拓扑。它是否准紧？任意两个不同的点是否有互不相交的开邻域？
:::

::: exercise exr:prsp-closed-sets {level=2}
证明 @prop:prsp-closed-sets。
:::

::: exercise exr:prsp-idempotents {level=2}
分三步证明@prop:prsp-idempotents。

1. 设$e$和$e'$为幂等元，满足$D(e) = D(e')$。证明$e(1 - e')$是幂等元，且在每一点处为零。由此推出$e = ee' = e'$。
2. 设$\operatorname{Spec} A = V(I) \cup V(J)$，且设$V(I) \cap V(J) = \emptyset$。证明$I + J = A$，且$IJ \subseteq \operatorname{nil}(A)$。
3. 写出$1 = a + b$，其中$a \in I$，$b \in J$。选取$n$，使得$(ab)^n = 0$。证明$(a^n) + (b^n) = A$。利用中国剩余定理求一个幂等元$e$，满足$V(1 - e) = V(J)$。
:::

::: exercise exr:prsp-dual-numbers {level=2}
证明$\operatorname{Spec} k[x]/(x^2)$与$\operatorname{Spec} k$同胚，尽管这两个环不同构。更一般地，证明对每个环$A$，商映射$A \to A/\operatorname{nil}(A)$都给出谱之间的同胚。
:::

::: exercise exr:prsp-real-line {level=2}
设$\operatorname{ev}_z : \mathbb{R}[x] \to \mathbb{C}$表示在$z \in \mathbb{C}$处的取值映射。

1. 证明$\ker\operatorname{ev}_z$是$\mathbb{R}[x]$的一个极大理想，并找出其生成元。
2. 证明$\operatorname{Spec}\mathbb{R}[x]$中的每一个闭点都是$\ker\operatorname{ev}_z$，对应某个$z$。
3. 证明$\ker\operatorname{ev}_z = \ker\operatorname{ev}_w$当且仅当$w = z$或$w = \bar{z}$。因此，闭点就是实点以及共轭复点对。
:::

::: exercise exr:prsp-nil-polynomial {level=2}
证明$A[x]$的幂零根是$\operatorname{nil}(A)[x]$，即所有系数都是幂零元的多项式构成的集合。
:::

::: exercise exr:prsp-basic-open {level=2}
设$f, g \in A$。

1. 证明$D(f) \subseteq D(g)$当且仅当$f \in \operatorname{rad}(g)$，即当且仅当存在$n \ge 1$和$a \in A$，使得$f^n = ag$成立。
2. 证明$D(f)$是准紧的。
:::

::: exercise exr:prsp-correspondence {level=3}
证明@thm:prsp-correspondence的第2和第3部分。
:::

::: exercise exr:prsp-dim-zx {level=3}
本题按类型列出$\mathbb{Z}[x]$的素理想，并完成@prop:prsp-dim-zx的证明。

1. 设$P \neq 0$为素理想，且$P \cap \mathbb{Z} = 0$。设$f \in P$为非零元素，且次数最低。证明可取$f$为本原多项式，$f$是不可约的，且次数为正，并且$P = (f)$。利用高斯引理（A4，@thm:pring-gauss-lemma）。
2. 证明每一个严格包含$(f)$的素理想都包含一个素数。提示：考虑$\mathbb{Q}[x]$中的公因数。
3. 设 $P \cap \mathbb{Z} = (p)$。证明 $P = (p)$ 或 $P = (p, g)$，对于一个首一多项式 $g$，其模 $p$ 的约化不可约。
4. 由此推出$\mathbb{Z}[x]$的每个素理想都是@sec:prsp-opening中四种类型之一，并且$\dim\mathbb{Z}[x] = 2$。
:::

::: exercise exr:prsp-reduced-dim-zero {level=3}
设$A$为维数是$0$的约化环，且设$f \in A$。

1. 设$\mathfrak{p}$为素理想，且$f \in \mathfrak{p}$。证明存在$s \notin \mathfrak{p}$，使得$sf = 0$成立。提示：如果$0$不具有$sf^n$的形式（其中$s \notin \mathfrak{p}$为整数），则可在$\mathfrak{p}$内找到一个素理想，避开所有这些元素，如同@thm:prsp-nilradical的证明。
2. 由此推出$D(f)$是闭集。
3. 证明存在幂等元$e$，使得$(f) = (e)$成立。
:::

::: exercise exr:prsp-localization-image {level=3}
设$p$为素数，设$\mathbb{Z}_{(p)} \subseteq \mathbb{Q}$为由所有满足$p \nmid b$的分数$a/b$构成的环。

1. 证明$\mathbb{Z}_{(p)}$的素理想为$(0)$和$p\mathbb{Z}_{(p)}$。
2. 证明包含映射$\mathbb{Z} \to \mathbb{Z}_{(p)}$将$\operatorname{Spec}\mathbb{Z}_{(p)}$映射到$\{(0), (p)\}$。
3. 证明$\{(0), (p)\}$在$\operatorname{Spec}\mathbb{Z}$中既不是开集也不是闭集。因此，谱空间上连续映射的像不必是开集或闭集。
:::

::: exercise exr:prsp-hochster {level=4 source=hochster1969}
证明$\operatorname{Spec} A$是一个谱空间。也就是说，需证明它是准紧的、$T_0$的，其准紧开集构成一个基且在有限交下封闭，并且每个不可约闭集都有唯一的泛点。
:::

::: exercise exr:prsp-krull-transfinite {level=4 source=krull1929}
证明：环$A$的每个真理想$I$都包含在一个极大理想中。这就是克鲁尔在1929年所做的证明，其中对$A$的良序使用超限归纳，而不是使用佐恩引理。
:::

::: exercise exr:prsp-compute-65 {level=2 compute=true}
利用@alg:prsp-fibre-zx列出$\mathbb{Z}[x]$中同时包含$65$和$x^2 + 1$的素理想。验证共有四个，并且它们都是极大理想。
:::

::: exercise exr:prsp-lean {level=2 lean=true}
在 Mathlib 中，交换环的零因子根`R`是`nilradical R`，一组理想之交是它们的`sInf`。以`nilradical_eq_sInf`证明@thm:prsp-nilradical的形式。

```lean
import Mathlib

example (R : Type*) [CommRing R] :
    nilradical R = sInf {J : Ideal R | J.IsPrime} := by
  sorry
```
:::
