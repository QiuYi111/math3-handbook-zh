---
title: 分解一个复形
---

## 同时处理整个复形

单射分解$\eta\colon M \to I$是从一个只有一项的复形出发的拟同构。现在我们对有多项的复形$C$做同样的事。如果把每个$C^i$嵌入一个单射对象，新的项会带来新的上同调。所以证明每次加一项，并用一个推出得到正确的项（@fig:resl-complex）。

::: lemma lem:resl-pushout (单态射的推出) {lean="none: the proof is long and is left to a later pass"}
在阿贝尔范畴中，设$v\colon Y \to X$是单态射，$e\colon Y \to C$是一个态射。设$S$是$(v, -e)\colon Y \to X \oplus C$的上核，带有态射$j_X\colon X \to S$和$j_C\colon C \to S$。则

1. $j_Xv = j_Ce$，且$j_C$是单态射；
2. $v$诱导同构$\ker e \to \ker j_X$；
3. $j_C$诱导同构$C/\operatorname{im} e \to S/\operatorname{im} j_X$。
:::

::: proof
第1部分中的方程是$S$的定义。我们用覆盖来追踪（@prop:chcx-covers）。设$(x, c)$是一对满足$j_Xx + j_Cc = 0$的元素。经过一个覆盖后，它是某个$y$的$(vy, -ey)$，因为$Y \to X \oplus C \to S$在$X \oplus C$处正合。如果$x = 0$，那么$y = 0$，由于$v$是单射，且$c = 0$。所以$j_C$是单射。如果$c = 0$，那么$ey = 0$且$x = vy$。所以$\ker e \to \ker j_X$是满射，并且它是单射，因为$v$是单射。对于第3部分，$S/\operatorname{im} j_X$和$C/\operatorname{im} e$都是$X \oplus C$模去$X$所得的商，并且是$(v, -e)$的像。
:::

::: theorem thm:resl-complex-injective (复形的单射分解) {lean="none: the proof is long and is left to a later pass"}
设$\mathcal{A}$是一个有足够多单射对象的阿贝尔范畴，设$C$是满足对所有$i < m$都有$C^i = 0$的复形。存在一个由单射对象构成的复形$I$，使得对所有$i < m$都有$I^i = 0$，且存在一个在每一维都是单射的准同构$u\colon C \to I$。
:::

::: figure fig:resl-complex {fig=a10-resl-complex width=0.95}
证明的阶梯图。彩色的步骤由$I^n/B^n(I)$和$C^{n+1}$在$C^n/B^n(C)$上的推出$S$得到$I^{n+1}$。$I$的微分与新的竖直箭头均经过$S$。
:::

::: proof
我们使用归纳法。假设对所有$i \leq n$，都有$I^i$、$u^i$和$d^{i-1}\colon I^{i-1} \to I^i$，使得$u$与$d$可交换，每个$u^i$都是单射，并且

- （a）$H^i(u)$是$i < n$的同构；
- （b）$u^n$诱导一个单射$v\colon C^n/B^n(C) \to I^n/B^n(I)$。

对于$n = m - 1$，所有对象都是$0$。下一步设$Y = C^n/B^n(C)$且$X = I^n/B^n(I)$。令$e\colon Y \to C^{n+1}$由$d$诱导。那么$\ker e = H^n(C)$且$\operatorname{im} e = B^{n+1}(C)$。令$S$如@lem:resl-pushout中所述，并选择一个到单射对象的单射$S \to I^{n+1}$。将$d^n$和$u^{n+1}$定义为复合
$$ I^n \to X \xrightarrow{j_X} S \to I^{n+1}, \qquad C^{n+1} \xrightarrow{j_C} S \to I^{n+1} . $$
然后 $d^nd^{n-1} = 0$，且 $u^{n+1}$是单射。由 $j_Xv = j_Ce$得 $d^nu^n = u^{n+1}d$。$X \to I^{n+1}$的核是 $H^n(I)$，且它是 $\ker j_X$。因此引理的第2部分说明 $H^n(u)$是同构，且（a）对 $n + 1$成立。$d^n$的像是 $\operatorname{im} j_X$，所以第3部分给出 $C^{n+1}/B^{n+1}(C) \cong S/\operatorname{im} j_X \subseteq I^{n+1}/B^{n+1}(I)$，这是 $n + 1$的（b）。
:::

## 单射对象的复形

在有下界的单射对象复形之间，准同构是同伦等价。原因在于比较定理的另一种形式。

::: lemma lem:resl-acyclic-maps (从无环复形出发的映射) {lean="none: the proof is long and is left to a later pass"}
设$A$是一个无环复形，设$I$是一个有下界的单射对象复形。那么每个态射$f\colon A \to I$都与$0$同伦。
:::

::: proof
我们用 $f^i = ds^i + s^{i+1}d$ 构造 $s^i\colon A^i \to I^{i-1}$，对所有 $i$ 成立。当 $i$ 较小时，有 $I^i = 0$ 和 $I^{i-1} = 0$，并取 $s^i = 0$。假设 $s^i$ 在 $i \leq n$ 上已给定，且满足 $i < n$ 的方程。令 $g = f^n - ds^n\colon A^n \to I^n$。则 $gd = df^{n-1} - ds^nd = df^{n-1} - d(f^{n-1} - ds^{n-1}) = 0$ 成立。因此 $g$ 在 $A^n/B^n(A) = A^n/Z^n(A)$ 上有定义，它是 $A^{n+1}$ 的一个子对象，通过 $d$ 实现。由于 $I^n$ 是单射的，$g$ 可以延拓到 $s^{n+1}\colon A^{n+1} \to I^n$，且满足 $s^{n+1}d = g$。
:::

::: theorem thm:resl-injective-qis (单射复形的准同构) {lean="none: the proof is long and is left to a later pass"}
设$I$和$J$是有下界的单射对象复形。那么每个准同构$f\colon I \to J$都是同伦等价。
:::

::: proof
$f$的锥$E$的各项为$I^{i+1} \oplus J^i$。它们是单射对象，且$E$有下界。由@cor:lexh-cone-qis，$E$无环，所以它的恒等映射与$0$同伦（见@lem:resl-acyclic-maps）。因此$E$可缩，而$f$是同伦等价（@thm:lexh-cone-contractible）。
:::

::: proposition prop:resl-qis-hom (到单射对象复形的映射) {lean="none: the proof is long and is left to a later pass"}
设$s\colon A \to B$是复形间的准同构，设$I$是有下界的单射对象复形。那么满足$g \mapsto gs$的映射$\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(B, I) \to \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(A, I)$是双射。
:::

::: proof
$s$的锥$E$（@cor:lexh-hom-sequence）的同伦类的长正合序列中，有$\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(E, I)$与$\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(E, I[1])$之间的给定映射。锥$E$无环（@cor:lexh-cone-qis），所以由@lem:resl-acyclic-maps，两个群都是$0$。
:::

现在设$u\colon C \to I$和$u'\colon C \to I'$是两个到有下界的单射对象复形的准同构。该命题给出$\mathsf{K}(\mathcal{A})$中满足$gu = u'$的一个类$g\colon I \to I'$，它是$\mathsf{K}(\mathcal{A})$中的同构。态射$C \to C'$以同样的方式给出一个类$I \to I'$。第12章由这两个事实构建导出范畴。

::: example ex:resl-two-term (有两项的复形)
设$C$是$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$，位于次数$0$和$1$。我们按证明来做。

1. 在次数$0$处取$I^0 = \mathbb{Q}$，其中$u^0$是包含映射。
2. 推出是 $S = (\mathbb{Q} \oplus \mathbb{Z})/\langle (1, -2) \rangle$。映射 $(x, c) \mapsto (2x + c,\ c + 2\mathbb{Z})$是从 $S$ 到 $\mathbb{Q} \oplus \mathbb{Z}/2$ 的同构。我们将它嵌入到 $I^1 = \mathbb{Q} \oplus \mathbb{Q}/\mathbb{Z}$ 中，得到 $d^0(x) = (2x, 0)$ 和 $u^1(c) = (c, \tfrac{c}{2})$。
3. 现在$X = I^1/\operatorname{im} d^0 = \mathbb{Q}/\mathbb{Z}$且$C^2 = 0$。所以$S$是$\mathbb{Q}/\mathbb{Z}$模去$\{0, \tfrac12\}$所得的商。它仍然是$\mathbb{Q}/\mathbb{Z}$，其中$j_X = 2$。所以$I^2 = \mathbb{Q}/\mathbb{Z}$且$d^1(q, r) = 2r$，且$d^1$是满射。

结果是$\mathbb{Q} \to \mathbb{Q} \oplus \mathbb{Q}/\mathbb{Z} \to \mathbb{Q}/\mathbb{Z}$。它唯一的上同调是次数$1$处的$\{r : 2r = 0\} \cong \mathbb{Z}/2$，与$C$的情况一样。第一个映射分出一个可缩复形$\mathbb{Q} \to \mathbb{Q}$。剩下的是$\mathbb{Z}/2$的单射分解$\mathbb{Q}/\mathbb{Z} \xrightarrow{2} \mathbb{Q}/\mathbb{Z}$，移到次数$1$。
:::

## 对偶命题

在$\mathcal{A}^{\mathrm{op}}$中，本节的命题表述如下。

::: corollary cor:resl-complex-projective (复形的投射分解) {lean="none: the proof is long and is left to a later pass"}
设$\mathcal{A}$是一个阿贝尔范畴。

1. 若$\mathcal{A}$有足够多投射对象，且对所有$i > m$有$C^i = 0$，则存在由投射对象构成的复形$P$，使得对所有$i > m$有$P^i = 0$，且存在一个在每一维都是满射的准同构$P \to C$。
2. 设$P$是有上界的投射对象复形。从$P$到无环复形的每个态射都与$0$同伦。对于每个准同构$s\colon A \to B$，映射$\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, A) \to \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, B)$是双射。
3. 有上界的投射对象复形之间的准同构是同伦等价。
:::

这些界限是必需的。@prop:chcx-not-contractible中的无环复形在每个次数处都有项$\mathbb{Z}/4$，且所有映射都是乘以$2$。在$\mathbb{Z}/4$上，这个模既是投射的又是单射的（@exr:resl-zn-injective）。到$0$的映射是准同构，但不是同伦等价，因为该复形不可缩。

::: check chk:resl-complexes
1. 设$C$无环且有下界。关于由@thm:resl-complex-injective构成的复形$I$，你能说什么？
2. @lem:resl-acyclic-maps的证明在哪里用到了$I$有下界？
3. 由@prop:resl-qis-hom推出单射分解的@cor:resl-unique。
:::
