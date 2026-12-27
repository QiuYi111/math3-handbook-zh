---
title: 练习
---

::: exercise exr:drvf-exact {level=1}
设$F(M) = M \otimes_{\mathbb{Z}} \mathbb{Q}$作用于阿贝尔群。由分解$\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$计算所有$R^iF(\mathbb{Z})$，并与正合函子的一般规则比较。
:::

::: exercise exr:drvf-injective {level=1}
设$F$左正合。

1. 由定义计算单射对象$I$的$R^iF(I)$。
2. 设$A \oplus A'$为$F$-无圈的。证明$A$为$F$-无圈的。
:::

::: exercise exr:drvf-constant-tower {level=1}
设$M$为一个模。对所有$M_n = M$的塔，先取所有过渡映射为$1$，再取所有过渡映射为$0$，分别求$\lim$和$R^1\lim$。
:::

::: exercise exr:drvf-flasque-sections {level=1}
设$\mathcal{F}$是定义在$X$上的松弛层。

1. 设$U \subseteq V$为开集。证明$\mathcal{F}(V) \to \mathcal{F}(U)$是满射。
2. 设$s \in \mathcal{F}(U)$和$t \in \mathcal{F}(V)$在$U \cap V$上一致。证明存在$X$上的一个截面，它同时延拓了这两个截面。
:::

::: exercise exr:drvf-hom {level=2}
设$n \geq 1$，设$F(M) = \operatorname{Hom}(\mathbb{Z}/n \oplus \mathbb{Z}, M)$是阿贝尔群上的函子。求所有$R^iF(M)$。
:::

::: exercise exr:drvf-shifting {level=2}
证明 @prop:drvf-shifting。
:::

::: exercise exr:drvf-mittag-leffler {level=2}
证明@prop:drvf-mittag-leffler。（提示：当$k$足够大时，令$M'_n \subseteq M_n$为$M_k$的像。依次处理塔$M'$和$M/M'$。）
:::

::: exercise exr:drvf-skyscraper {level=2}
证明摩天大楼层$x_\ast E$是松弛层。由此推出$H^i(X, x_\ast E)$对所有$i$成立，即使点$x$不是闭点。
:::

::: exercise exr:drvf-irreducible {level=2}
一个非空空间若任意两个非空开子集都相交，就称为不可约的。证明：不可约空间上的常值层是松弛层。$H^i(X, A)$是什么？
:::

::: exercise exr:drvf-discrete {level=2}
设$X$为离散空间。对每一个阿贝尔群层$\mathcal{F}$，求$H^i(X, \mathcal{F})$。
:::

::: exercise exr:drvf-figure-eight {level=3}
设$X \subseteq \mathbb{R}^2$为两个相交于一点的圆的并集。对所有$i$计算$H^i(X, \mathbb{Z})$。当$n$个圆都经过同一点，且除此之外互不相交时，答案是多少？
:::

::: exercise exr:drvf-finite-dimensional {level=3}
1. 证明：有限维向量空间的塔，无论线性映射如何取，都满足$R^1\lim = 0$。
2. 设$C$是向量空间复形的塔，其过渡映射均为满射，且所有$H^i(C_n)$都是有限维的。证明$H^i(\lim C_n) \cong \lim H^i(C_n)$。
3. 找出一个可数维的向量空间塔，其中映射都是单射，且$R^1\lim \neq 0$。
:::

::: exercise exr:drvf-extension-by-zero {level=3}
设$U \subseteq X$是开集，其补集$i\colon Z \to X$是闭的，并设$\mathcal{F}$是$X$上的阿贝尔群层。设$j_!(\mathcal{F}|_U)$是$\mathcal{F} \to i_\ast(\mathcal{F}|_Z)$的核。

1. 证明$0 \to j_!(\mathcal{F}|_U) \to \mathcal{F} \to i_\ast(\mathcal{F}|_Z) \to 0$是正合的，并求第一个层的茎。
2. 写出其长正合序列，其中包含群$H^n(X, \mathcal{F})$和$H^n(Z, \mathcal{F})$。
3. 设 $X = [0, 1]$、$U = (0, 1)$ 和 $\mathcal{F} = \underline{\mathbb{Z}}$。证明 $H^1(X, j_!(\mathcal{F}|_U)) \cong \mathbb{Z}$，并与 $H^1(U, \mathbb{Z})$ 比较。
:::

::: exercise exr:drvf-products {level=3}
设$\mathcal{A}$和$\mathcal{B}$有乘积，且乘积在两者中都是正合的，并设$\mathcal{A}$有足够多的单射对象。设$F\colon \mathcal{A} \to \mathcal{B}$是左正合的，并假设$F$与乘积可交换。证明$R^iF(\prod_j A_j) \cong \prod_j R^iF(A_j)$。如果乘积在$\mathcal{A}$中不正合，哪一步会失效？
:::

::: exercise exr:drvf-countable {level=4 source=gray1966}
设$M$是不满足Mittag-Leffler条件的可数阿贝尔群塔。

1. 证明存在可数群$G$和递减的子群链$G \supseteq A_1 \supseteq A_2 \supseteq \cdots$，它从不恒定，使得$R^1\lim M_n$满射到$R^1\lim A_k$。
2. 证明$R^1\lim A_k$是$G \to \lim G/A_k$的余核，并且它是不可数的。因此，一个可数阿贝尔群的塔的$R^1\lim$是$0$或不可数的。
3. 项目。对不必交换的群塔，将$R^1\lim$定义为$\prod G_n$对自身作用的轨道构成的集合。证明中还剩下多少内容？
:::

::: exercise exr:drvf-directed {level=4 source=mitchell1973}
设$I$为一个有向集。在$I$上的反系是函子$M\colon I^{\mathrm{op}} \to \mathsf{Ab}$。这样的系统具有足够多的单射对象。

1. 设$I$有最大元。证明$R^i\lim = 0$对$i > 0$成立。
2. 设$i_0 \leq i_1 \leq \cdots$是$I$中的序列，使得$I$的每个元素都位于某个$i_n$之下。证明限制到该序列的函子是正合的，且有正合的左伴随。由此推出$R^i\lim = 0$对$i \geq 2$成立。
3. 项目。米切尔说明了$R^i\lim$可能非零的最高次数，如何依赖于第2部分中类似序列的最小规模$\aleph_n$。阅读他的证明。这对大小为连续统的索引集说明了什么？
:::

::: exercise exr:drvf-compute-finite {level=2 compute=true}
对每个至多有四个点的拓扑空间$X$，计算$H^i(X, \mathbb{F}_2)$。先证明：具有相同开邻域的两个点可以合并为一个点。然后列出偏序，并使用@alg:drvf-finite-space。对哪些空间，存在某个正次数的群不等于$0$？
:::

::: exercise exr:drvf-lean-zero {level=2 lean=true}
Mathlib 把$R^iF$写作`F.rightDerived i`。证明：对于左正合函子，$R^0F$就是$F$。

```lean
import Mathlib

open CategoryTheory

example {C D : Type*} [Category C] [Category D] [Abelian C] [Abelian D]
    [EnoughInjectives C] (F : C ⥤ D) [F.Additive]
    [Limits.PreservesFiniteLimits F] :
    Nonempty (F.rightDerived 0 ≅ F) := by
  sorry
```
:::

::: lean exr:drvf-lean-zero
:::
