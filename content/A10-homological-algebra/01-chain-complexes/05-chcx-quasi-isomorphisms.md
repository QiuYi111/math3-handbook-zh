---
title: 准同构
---

## 定义

::: definition def:chcx-quasi-isomorphism (准同构)
设$\mathcal{A}$为阿贝尔范畴。若$H^i(f)$对每个$i$都是同构，则复形态射$f\colon A \to B$是**准同构**。
:::

::: lean def:chcx-quasi-isomorphism
:::

所以$C$无环，当且仅当$0 \to C$是准同构。两个可复合的态射及它们的复合具有“三中取二”性质：若其中两个是准同构，则第三个也是。同伦等价是准同构，因为$H^i$是$\mathsf{K}(\mathcal{A})$上的函子。逆命题不成立。

::: example ex:chcx-no-inverse (没有逆的同构)
设$P$为$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$，位于次数$-1$和$0$，并设$f\colon P \to \mathbb{Z}/2$为次数$0$中的商映射。则$H^{-1}(P) = 0$且$H^0(P) = \mathbb{Z}/2$，所以$f$是准同构。每个同态$\mathbb{Z}/2 \to \mathbb{Z}$都是$0$。因此唯一的态射$\mathbb{Z}/2 \to P$是$0$，而$f$在$\mathsf{K}(\mathsf{Ab})$中没有逆。准同构不一定给出反方向的态射。函子$- \otimes \mathbb{Z}/2$把$f$映为从$\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2$到$\mathbb{Z}/2$的态射，而这不是准同构。
:::

复形$P$是模$\mathbb{Z}/2$的另一种形式，具有自由项。第 3 章为每个模构造这样的$P$。

::: proposition prop:chcx-not-contractible (无环但不可收缩的复形) {lean="none: the proof is long and is left to a later pass"}
由@eq:chcx-periodic给出的复形$C$，对每个$i \in \mathbb{Z}$有$C^i = \mathbb{Z}/4$和$d^i = 2$，它是无环的，且不可收缩。
:::

::: proof
由@sec:chcx-opening可知它无环。同伦$s$由乘某些元素$s^i \in \mathbb{Z}/4$构成。等式$1 = ds + sd$意味着在$\mathbb{Z}/4$中有$1 = 2s^i + 2s^{i+1}$。右边是$0$或$2$，所以无解。
:::

还有另一种证明。若$C$可收缩，则由@prop:chcx-additive-homotopy可知$C \otimes \mathbb{Z}/2$也可收缩。但它在每个次数上的上同调都是$\mathbb{Z}/2$。@fig:chcx-periodic展示了这两个复形。

::: figure fig:chcx-periodic {fig=a10-chcx-periodic width=0.95}
所有映射都是$2$的复形$\mathbb{Z}/4$，以及它在$- \otimes \mathbb{Z}/2$下的像。上图：每个映射把$1$和$3$映到$2$，把$0$和$2$映到$0$，所以核$\{0, 2\}$等于像。下图：每个映射都是$0$，每个次数上的同调都是$\mathbb{Z}/2$。
:::

## 哪些函子保持准同构

::: proposition prop:chcx-exact-functors (精确函子) {lean="none: the proof is long and is left to a later pass"}
设$F\colon \mathcal{A} \to \mathcal{B}$为阿贝尔范畴之间的正合函子。则$H^i(F(C)) \cong F(H^i(C))$，关于复形$C$自然成立，并且$F$保持准同构和无环复形。
:::

::: proof
正合函子保持核、余核和像。所以它把$Z^i(C)$、$B^i(C)$及它们的商映到$F(C)$的相应对象。关于准同构的结论随之成立。
:::

逆命题也成立（@exr:chcx-keeps-qis）。所以，像$- \otimes \mathbb{Z}/2$或$\operatorname{Hom}(\mathbb{Z}/2, -)$这样的函子一定会破坏某些准同构。

在两类复形上，这种差别消失了。向量空间的无环复形是可收缩的（@exr:chcx-vector-spaces），有界上有界的投射模无环复形也是可收缩的（@exr:chcx-bounded-projective）。复形@prop:chcx-not-contractible的各项是$\mathbb{Z}/4$上的自由模，而且它不是上有界的。第 3 章证明：有界上有界的投射对象复形之间的准同构是同伦等价。第 12 章在导出范畴中使所有准同构都可逆。

::: check chk:chcx-quasi-isomorphisms
1. 设$f\colon A \to B$和$g\colon B \to C$为复形态射，且$gf$和$g$是准同构。为什么$f$也是准同构？
2. 从$\mathbb{Z} \xrightarrow{1} \mathbb{Z}$到$0$的态射是同伦等价吗？
3. 将$\operatorname{Hom}(\mathbb{Z}/2, -)$应用于$f$中的@ex:chcx-no-inverse。结果是否是准同构？
:::
