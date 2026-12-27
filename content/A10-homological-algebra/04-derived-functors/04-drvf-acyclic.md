---
title: 无环对象
---

## 次数的平移

内射分解便于证明，却不利于计算。像$\mathbb{Q}$、$\mathbb{Q}/\mathbb{Z}$这样的内射阿贝尔群还是小的，但在群环上或对层来说，内射对象就很大了。我们需要的比内射性要少。

::: definition def:drvf-acyclic (无环对象) {lean="none: the definition is left to a later pass, with the results that use it"}
设$\mathcal{A}$有足够多的内射对象，且设$F\colon \mathcal{A} \to \mathcal{B}$左正合。若对所有$i > 0$都有$R^iF(Q) = 0$，则称$\mathcal{A}$中的对象$Q$为**关于函子$F$的无环对象**，或称$F$-无环对象。
:::

内射对象对任意$F$都是无环的。若$0 \to A \to Q \to C \to 0$正合，且$Q$是$F$-无环的，则@eq:drvf-long的每一项，在正次数上，其像都是$0$。因此对$i \geq 1$有$R^iF(C) \cong R^{i+1}F(A)$，而$R^1F(A)$是$F(Q) \to F(C)$的余核。我们重复这一做法，逐步降低次数。这种方法称为**次数平移**。

::: proposition prop:drvf-shifting (次数平移) {lean="none: the proof is long and is left to a later pass"}
设$n \geq 1$，且设$0 \to A \to Q^0 \to \cdots \to Q^{n-1} \to C \to 0$正合，其项$Q^0, \dots, Q^{n-1}$是$F$-无环的。则对所有$i \geq 1$有$R^iF(C) \cong R^{i+n}F(A)$，且$R^nF(A)$同构于$F(Q^{n-1}) \to F(C)$的余核。
:::

@exr:drvf-shifting要求给出证明。@fig:drvf-shifting展示了它所依赖的短正合序列分割。

::: figure fig:drvf-shifting {fig=a10-drvf-shifting width=0.95}
一个含无环项$Q^j$的长正合序列，被分割为若干短正合序列。每次分割使次数上升或下降一：$R^3F(A)$是$R^2F(C^1)$，而这就是$R^1F(C^2)$。
:::

## 任意无环分解都可以

::: lemma lem:drvf-acyclic-complex (无环对象构成的无环复形) {lean="none: the proof is long and is left to a later pass"}
设$C$是一个下有界的无环复形，其各项$C^i$是$F$-无环的。则$F(C)$是无环的。
:::

::: proof
这些序列$0 \to Z^i(C) \to C^i \to Z^{i+1}(C) \to 0$正合。对小的$i$，有$Z^i(C) = 0$。若$Z^i(C)$是$F$-无环的，则$Z^{i+1}(C)$也是，因为在@eq:drvf-long中$R^jF(Z^{i+1}(C))$介于$R^jF(C^i) = 0$和$R^{j+1}F(Z^i(C)) = 0$之间。因此所有$Z^i(C)$都是$F$-无环的，且对每个$i$，$0 \to F(Z^i(C)) \to F(C^i) \to F(Z^{i+1}(C)) \to 0$正合。所以$F(C^i) \to F(C^{i+1})$的核是$F(Z^i(C))$，它也是$F(C^{i-1})$的像。
:::

::: theorem thm:drvf-acyclic (无环分解计算导函子) {lean="none: the proof is long and is left to a later pass"}
设$F$左正合，且设$\mathcal{A}$有足够多的内射对象。设$A \to Q$是$A$的一个由$F$-无环对象构成的分辨，即一个拟同构，满足对$i < 0$有$Q^i = 0$，并且所有$Q^i$都是$F$-无环的。设$A \to I$是内射分解。$1_A$的每个提升$\varphi\colon Q \to I$对所有$i$都诱导出同构$H^i(F(Q)) \cong H^i(F(I)) = R^iF(A)$，且这些同构与$\varphi$的选取无关。
:::

::: proof
由@thm:resl-comparison，提升存在，且在同伦意义下唯一。两个复形在次数$0$处的上同调都是$A$，在其他次数都是$0$，因此$\varphi$是拟同构。由@cor:lexh-cone-qis，其锥是无环的。该锥下有界，其各项$Q^{i+1} \oplus I^i$是$F$-无环的。由@lem:drvf-acyclic-complex，$F(\operatorname{cone}(\varphi))$是无环的。由于$F$是可加的，该复形就是$\operatorname{cone}(F(\varphi))$。所以$F(\varphi)$是拟同构。
:::

这些同构是自然的。一个$A \to A'$若提升为无环分解之间的态射$Q \to Q'$，就给出一个交换方块，因为两条通往$H^i(F(I'))$的路径都来自同伦的态射$Q \to I'$。

::: example ex:drvf-acyclic (二阶群的分解)
@ex:drvf-c2的模$E(M)$对不变量是无环的。单态射$A \to E(A)$，即$a \mapsto (a, sa)$，其余核为$A'$，它就是群$A$，其中$s$换成了$-s$：把$(x, y)$映到$y - sx$。因此$A \to E(A) \to E(A') \to E(A) \to \cdots$是一个无环分解。$E(M)$的不变量是形如$(z, z)$的对，构成$M$的一个副本。所以计算$R^i$的复形在每个次数上都是群$A$，如@eq:drvf-c2-complex所示。
:::

## 与精确函子的复合

::: proposition prop:drvf-exact-composite (与精确函子的复合) {lean="none: the proof is long and is left to a later pass"}
设$F\colon \mathcal{A} \to \mathcal{B}$是左精确的，且$\mathcal{A}$有足够多的单射对象。

1. 若$E\colon \mathcal{B} \to \mathcal{C}$正合，则对所有$i$有$R^i(EF) \cong E(R^iF)$。
2. 设$\mathcal{A}'$有足够多的内射对象，且设$E\colon \mathcal{A}' \to \mathcal{A}$正合，并把内射对象映为$F$-无环对象。则对所有$i$有$R^i(FE) \cong (R^iF)E$。

两者都是δ函子的同构，且都在次数$0$处为恒等映射。
:::

::: proof
正合函子保持长正合序列和短正合序列。因此$E(R^iF)$和$(R^iF)E$是δ函子，在次数$0$处分别为$EF$和$FE$。当$i > 0$时，它们在正合的对象上为$0$，第二种情形由假设保证。所以它们可消去，从而可以应用@cor:drvf-universal。
:::

对第二部分，@prop:resl-adjoint是常用工具：具有正合左伴随的函子$E$保持内射对象。若两个函子都不正合，则$F$、$E$和$FE$的导函子之间由一个谱序列关联，这正是第十章的内容。

::: check chk:drvf-acyclic
1. 哪些阿贝尔群对$F(M) = \{m : 2m = 0\}$是上同调平凡的？给出一个不是单射的例子。
2. 用$0 \to \mathbb{Z} \to \mathbb{Z}[1/2] \to \mathbb{Z}[1/2]/\mathbb{Z} \to 0$计算同一个$F$的$R^iF(\mathbb{Z})$。
3. 在@lem:drvf-acyclic-complex中，为什么$C$必须有下界？（参看@prop:chcx-not-contractible。）
:::
