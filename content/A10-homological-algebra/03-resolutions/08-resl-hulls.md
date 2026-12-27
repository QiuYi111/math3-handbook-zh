---
title: 内射包
---

## 本质扩张

我们寻找包含给定模 $M$ 的最小内射模。设 $R$ 是一个环。所有模都是左 $R$-模。

::: definition def:resl-essential (本质扩张，内射包) {lean="none: Mathlib has no injective hulls of modules"}
设 $M$ 是 $E$ 的子模。若对 $E$ 的每个非零子模 $X \neq 0$，都有 $X \cap M \neq 0$，则称模 $E$ 是 $M$ 的**本质扩张**。模 $M$ 的**内射包**是 $M$ 的一个本质扩张，并且是内射模。
:::

::: lemma lem:resl-essential (三种形式) {lean="none: the proof is long and is left to a later pass"}
设 $M \subseteq E$ 为模。下列条件等价。

1. $E$ 是 $M$ 的本质扩张。
2. 对每个满足 $e \neq 0$ 的 $e \in E$，都存在 $r \in R$，使 $re \in M$ 且 $re \neq 0$。
3. 每个在 $M$ 上为单射的同态 $g\colon E \to X$ 都是单射。

若 $E$ 是 $M$ 的本质扩张，且 $E'$ 是 $E$ 的本质扩张，则 $E'$ 是 $M$ 的本质扩张。
:::

::: proof
*1 推出 2。* 对 $X = Re$ 应用 1。*2 推出 3。* 若 $e \in \ker g$ 不为 $0$，从 2 取 $r$。则 $re \in M$ 不为 $0$，且 $g(re) = 0$。*3 推出 1。* 设 $X \cap M = 0$。则 $E \to E/X$ 在 $M$ 上是单射，所以是单射，且 $X = 0$。最后一项结论由 1 得到：对 $X \neq 0$ 属于 $E'$，先取 $X \cap E \neq 0$，再取 $X \cap E \cap M \neq 0$。
:::

例如，$\mathbb{Q}$ 是 $\mathbb{Z}$ 的本质扩张，因为 $b \cdot \tfrac{a}{b} = a$。没有内射模 $M$ 有本质扩张 $E \neq M$：由 @prop:injf-injective-forms，我们有 $E = M \oplus X$，并且 $X \cap M = 0$。

## 内射包

::: theorem thm:resl-hull (内射包的存在性与唯一性) {lean="none: the proof needs injective hulls of modules, which Mathlib does not have"}
设 $M$ 是一个模。

1. $M$ 有内射包。
2. 设 $E$ 是 $M$ 的内射包，并设 $M \subseteq I$，其中 $I$ 是内射模。存在同态 $E \to I$，它在 $M$ 上是恒等映射。每个这样的同态都是单射，并且它的像是 $I$ 的直和项。
3. $M$ 的两个内射包 $E$ 和 $E'$ 之间存在同构，且该同构在 $M$ 上是恒等映射。
:::

::: proof
*第1部分。* 选取一个包含 $M$ 的内射模 $J$（@thm:injf-enough-injectives）。考虑 $J$ 的如下子模：它们是 $M$ 的本质扩张。由 @lem:resl-essential 的形式2，这样一条链的并仍是这样的子模。所以由佐恩引理，存在极大的一个，记为 $E$。我们证明 $E$ 是 $J$ 的直和项。

由佐恩引理，也存在子模 $N \subseteq J$，它是在满足 $N \cap E = 0$ 的子模中极大的。映射 $E \to J/N$ 是单射，我们断言 $J/N$ 是它的像的本质扩张。$J/N$ 的非零子模具有形式 $N'/N$，其中 $N' \supsetneq N$。由 $N$ 的选取，存在 $e \neq 0$ 属于 $N' \cap E$，它的像是 $N'/N$ 中的非零元素，也是 $E$ 的像中的非零元素。

因为 $J$ 是内射模，包含映射 $E \to J$ 可延拓为 $g\colon J/N \to J$。它在 $E$ 的像上是单射，所以由 @lem:resl-essential 的形式3，它是单射。于是 $g(J/N) \subseteq J$ 是 $E$ 的本质扩张，从而是 $M$ 的本质扩张。因为 $E$ 是极大的，所以 $g(J/N) = E$。复合映射 $J \to J/N \xrightarrow{g} E$ 在 $E$ 上是恒等映射。所以 $E$ 是 $J$ 的直和项，并且是内射模。

*第2部分。* 包含映射 $M \to I$ 可延拓为 $E$，因为 $I$ 是内射模。任何延拓在 $M$ 上都是单射，所以在 $E$ 上也是单射。它的像是内射模，所以是直和项（@prop:injf-injective-forms）。

*第三部分.* 第二部分给出$h\colon E \to E'$，它与$E' = h(E) \oplus X$一一对应。现在$X \cap M \subseteq X \cap h(E) = 0$。由于$E'$是$M$的本质扩张，$X = 0$，并且$h$是同构。
:::

我们用 $E(M)$ 表示 $M$ 的单射包。由第 2 部分可知，它是包含 $M$ 的最小单射模。第 3 部分中的同构不唯一，如下例所示。

::: example ex:resl-hulls (阿贝尔群的上包络)
1. $E(\mathbb{Z}) = \mathbb{Q}$，因为$\mathbb{Q}$可除，且是$\mathbb{Z}$的本质扩张。同样地，主理想整环作为自身的模，其包络是它的分式域。
2. 设$p$为素数。Prüfer 群$\mathbb{Z}(p^\infty)$是可除的，它的真子群构成一条链$H_k \cong \mathbb{Z}/p^k$（@prop:injf-prufer）。因此每个非零子群都包含$H_1$。所以$E(\mathbb{Z}/p) = \mathbb{Z}(p^\infty)$，这也是每个$\mathbb{Z}/p^k$（$k \geq 1$）的包络。@fig:resl-hull展示了$p = 2$的情形。
3. 乘以$3$是$\mathbb{Z}(2^\infty)$的自同构：它在每个$H_k$上都是自同构。它在$H_1 = \{0, \tfrac12\}$上是恒等映射，但在$H_2$上不是。所以$\mathbb{Z}/2$在$\mathbb{Z}/2$上有不止一个同构。
:::

::: figure fig:resl-hull {fig=a10-resl-hull width=0.95}
$\mathbb{Z}/2$作为循环群链的单射包。$H_k$中的点是$1/2^k$模$1$的倍数。彩色的点是$H_1 \cong \mathbb{Z}/2$，每个非零子群都包含它们。
:::

## 极小单射分解

一个模$M$的单射分解$I$称为*极小单射分解*，如果$I^0$是$M$的单射包，并且每个满足$n \geq 1$的$I^n$都是$I^{n-1} \to I^n$的像的单射包。我们可以这样得到一个：取$I^0 = E(M)$、$I^1 = E(I^0/M)$，依此类推。

::: proposition prop:resl-minimal-injective (每个分解都包含极小分解) {lean="none: the statement uses injective hulls of modules, which Mathlib does not have"}
设$I$是$M$的极小单射分解，$J$是$M$的任意单射分解。则$J \cong I \oplus T$，其中$T$是可缩的单射模复形。特别地，$M$的任意两个极小单射分解都同构，且$I$的长度为$\operatorname{id} M$。
:::

@exr:resl-minimal-summand要求给出证明。

::: example ex:resl-minimal-injective (两个极小分解)
解析$0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$是最小的：$\mathbb{Q}$是$\mathbb{Z}$的包络，而$\mathbb{Q}/\mathbb{Z}$是单射的，因此其自身就是包络。$\mathbb{Z}/2$的最小解析是$0 \to \mathbb{Z}/2 \to \mathbb{Z}(2^\infty) \xrightarrow{2} \mathbb{Z}(2^\infty) \to 0$。@ex:resl-z-injective的解析$\mathbb{Q}/\mathbb{Z} \xrightarrow{2} \mathbb{Q}/\mathbb{Z}$是这个解析与奇素数$p$对应的复流形$\mathbb{Z}(p^\infty) \xrightarrow{2} \mathbb{Z}(p^\infty)$之和。在这些复流形上，乘以$2$是同构，因此它们是可收缩的。
:::

模$M$的一个*投射覆盖*是一个从投射模出发的满射$f\colon P \to M$，使得不存在满足$f(X) = M$的子模$X \neq P$。这与@lem:resl-essential的形式 3 对偶。群$\mathbb{Z}/2$在$\mathbb{Z}$上没有投射覆盖，只有特殊的环才能让每个模都有投射覆盖（@exr:resl-perfect）。

::: check chk:resl-hulls
1. $\mathbb{Z}/12$在$\mathbb{Z}$上的单射包是什么？
2. $\mathbb{Q}/\mathbb{Z}$是所有素数$p$对应的$\mathbb{Z}/p$的直和的单射包吗？
3. $\mathbb{R}$是$\mathbb{Z}$的单射包吗？
:::
