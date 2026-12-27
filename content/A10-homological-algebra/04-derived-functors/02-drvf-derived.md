---
title: 导出函子
---

## 配方

设$F\colon \mathcal{A} \to \mathcal{B}$是阿贝尔范畴之间的加法函子。假设$\mathcal{A}$有足够多的单射对象。单射分解$A \to I$用复形替换$A$，且不丢失信息：$A \to I$是拟同构。但$F$未必保持它。$F(I)$的上同调度量了$F$的作用。

::: definition def:drvf-right (右导出函子)
对$\mathcal{A}$中每个对象$A$，选取一个单射分解$A \to I$。**右导出函子**$F$在次数$i$处的值为
$$ R^iF(A) = H^i(F(I)) , $$ {#eq:drvf-right}
它把$a\colon A \to A'$映到$H^i(F(\tilde a))$，其中$\tilde a\colon I \to I'$是$a$到所选分解的提升。
:::

::: lean def:drvf-right
:::

第一步是忘记$A$，保留$I^0 \to I^1 \to I^2 \to \cdots$。@fig:drvf-recipe展示了三个步骤。

::: figure fig:drvf-recipe {fig=a10-drvf-recipe width=0.95}
$F(M) = \{m \in M : 2m = 0\}$和$M = \mathbb{Z}$的配方。上：$\mathbb{Z}$的单射分解$\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$。中：$F$在每一项中保留满足$2m = 0$的元素$m$。下：结果的上同调在次数$0$处为$0$，在次数$1$处为$\mathbb{Z}/2$。
:::

::: definition def:drvf-left (左导出函子)
设$\mathcal{A}$有足够多的投射对象。**左导出函子**$F$在次数$i$处的值为$L_iF(A) = H_i(F(P))$，其中$P \to A$是选定的投射分解；对提升$\tilde a\colon P \to P'$，它把$a$映到$H_i(F(\tilde a))$。
:::

::: lean def:drvf-left
:::

这是对偶范畴中的第一个定义，因此下面每个定理都有对偶。作用于$\mathcal{A}$的反变函子是作用于$\mathcal{A}^{\mathrm{op}}$的函子。在$\mathcal{A}^{\mathrm{op}}$中的单射分解是在$\mathcal{A}$中的投射分解。因此，反变左正合函子（例如$\operatorname{Hom}(-, N)$）的右导出函子可用投射分解来求。

::: proposition prop:drvf-independent (分解选取的无关性) {lean="none: this library has not stated that the derived functors do not depend on the resolution yet"}
设$F\colon \mathcal{A} \to \mathcal{B}$为可加的，且设$\mathcal{A}$有足够多的单射对象。

1. $R^iF$是良定义的加法函子。另选分解所得函子与之同构，同构来自恒等映射$1_A$的提升所诱导的同构。
2. $R^iF = 0$对$i < 0$成立。若$F$左正合，则$R^0F \cong F$。
3. 如果$A$是单射的，则$R^iF(A) = 0$对所有$i > 0$成立。
4. 一个自然变换$F \to G$诱导出自然变换$R^iF \to R^iG$。
:::

::: proof
由@thm:resl-comparison知，态射$a\colon A \to A'$有提升$\tilde a\colon I \to I'$，且两个提升同伦。由@prop:chcx-additive-homotopy知，$F$保持同伦；由@prop:chcx-homotopy-cohomology知，上同调上的映射与提升的选取无关。提升的复合与和分别是复合与和的提升。因此$R^iF$是加法函子。对$A$的两个分解$I$和$J$，$1_A$的提升$I \to J$是同伦等价（@cor:resl-unique），故给出同构$H^i(F(I)) \cong H^i(F(J))$，且该同构与提升无关。它是自然的，因为$a$的方形图中两条路径都来自$a$的提升。

第二部分中，$0 \to A \to I^0 \to I^1$正合。若$F$左正合，则$0 \to F(A) \to F(I^0) \to F(I^1)$正合，因此$F(A) \cong H^0(F(I))$。第三部分取次数$0$处的分解$I = A$。第四部分中，映射$F(I^n) \to G(I^n)$构成复形态射，并与$F(\tilde a)$和$G(\tilde a)$可交换。
:::

## 长正合序列

::: theorem thm:drvf-long-exact (导出函子的长正合序列) {lean="none: the proof is long and is left to a later pass"}
设$\mathcal{A}$具有足够多的单射对象，设$F\colon \mathcal{A} \to \mathcal{B}$是左正合的，且$0 \to A \to B \to C \to 0$在$\mathcal{A}$中正合。则存在一个长正合序列
$$ 0 \to F(A) \to F(B) \to F(C) \xrightarrow{\ \delta\ } R^1F(A) \to R^1F(B) \to R^1F(C) \xrightarrow{\ \delta\ } R^2F(A) \to \cdots . $$ {#eq:drvf-long}
这是自然的：短正合序列的态射会给出长正合序列的态射，且含有$\delta$的方块交换。
:::

::: proof
*正合性。* 由@thm:resl-horseshoe知，存在$A$、$B$、$C$的单射分解$I$、$J$、$K$，且存在一个复形的正合序列$0 \to I \to J \to K \to 0$，它延拓了给定的序列。每个$0 \to I^n \to J^n \to K^n \to 0$都分裂，因为$I^n$是单射对象。加性函子保持分裂正合序列。因此$0 \to F(I) \to F(J) \to F(K) \to 0$是复形的正合序列，且@thm:lexh-long-exact给出@eq:drvf-long。在次数$0$处使用$R^0F \cong F$。

*自然性。* 设$(a, b, c)$是映射到第二个序列$0 \to A' \to B' \to C' \to 0$的态射，其分辨式为$I'$、$J'$、$K'$，且属于同一类型。设$\tilde a\colon I \to I'$是$a$的提升。我们构造$\tilde b\colon J \to J'$作为$b$的提升，且在$I$上限制于$\tilde a$。设$Q$是$I^0$与$B$在$A$下的余推。我们证明$Q \to J^0$是单射。由于$I^0 \oplus B \to Q$是满射，任何指向$Q$的态射，在覆盖后，可表示为某个$x$到$I^0$与某个$y$到$B$的差。假设$x$与$y$在$J^0$中的像相同，则$y$映射到$0$在$K^0$中，因而也在$C$中，因为$C \to K^0$是单射。因此$y$来自某个$z$到$A$的态射，而$x$是$z$的像。所以该差值为$0$在$Q$中。态射$I^0 \to I'^0 \to J'^0$与$B \to B' \to J'^0$在$A$上一致，因此定义了$Q \to J'^0$。由于$J'^0$是单射，这可延拓至$\tilde b^0\colon J^0 \to J'^0$。

由@lem:chcx-three-by-three知，余核构成正合序列$0 \to I^0/A \to J^0/B \to K^0/C \to 0$。其各项具有分解$I$、$J$、$K$，不含次数为$0$的项。态射$\tilde a^0$和$\tilde b^0$诱导出从这个序列到第二个序列的态射。因此我们可以重复此步骤，逐次得到$\tilde b$。然后$\tilde b$在商上诱导$\tilde c\colon K \to K'$，且$\tilde c$提升$c$。我们对复形短正合序列的态射$(\tilde a, \tilde b, \tilde c)$应用$F$，并使用@prop:lexh-natural。对同一个序列的两种选择$I$、$J$、$K$，这还表明$\delta$与选择无关。
:::

这个序列如图所示@fig:drvf-long。它的对偶形式如下。设$F$是右正合的，且$\mathcal{A}$具有足够多的投射对象。则$L_0F \cong F$即$L_iF$，对$i > 0$只要$0$，且存在自然的长正合序列
$$ \cdots \to L_1F(B) \to L_1F(C) \xrightarrow{\ \delta\ } F(A) \to F(B) \to F(C) \to 0 . $$ {#eq:drvf-long-left}

::: figure fig:drvf-long {fig=a10-drvf-long width=0.95}
长正合序列就像阶梯。每一行对应一个次数。连接态射$\delta$从一行的右端出发，进入下一行的左端。第一行以$0$开始，因为$F$是左正合的。
:::

导出函子衡量正合性：左正合函子$F$正合，当且仅当$R^1F = 0$。一个方向是@eq:drvf-long。另一个方向：设$F$正合。那么$F(I)$是$F(A)$的分解，所以所有满足$i > 0$的$R^iF$都是$0$。

::: example ex:drvf-two-torsion (二阶元素)
在阿贝尔群上，设$F(M) = \{m \in M : 2m = 0\}$。把$M$嵌入一个单射群$I$。商群$I/M$是可除群，因此是单射群，且$I \to I/M$是$M$的单射分解。所以对$i \geq 2$有$R^iF = 0$，且$R^1F(M)$是$F(I) \to F(I/M)$的余核。乘以$2$是从$0 \to M \to I \to I/M \to 0$到自身的态射。蛇引理（@thm:chcx-snake）给出正合序列
$$ F(I) \to F(I/M) \to M/2M \to I/2I = 0 . $$
所以$R^1F(M) \cong M/2M$。序列$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$给出
$$ 0 \to 0 \to 0 \to \mathbb{Z}/2 \xrightarrow{\ \delta\ } \mathbb{Z}/2 \xrightarrow{\ 0\ } \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0 , $$
其中$\delta$和最后一个映射都是同构。
:::

::: check chk:drvf-derived
1. 为什么对可除群$M$有$R^1F(M) = 0$，且函子$F$来自@ex:drvf-two-torsion？
2. 设$G(M) = M/2M$是阿贝尔群上的函子。对$i \geq 2$，求$L_1G$和$L_iG$。（自由阿贝尔群的子群是自由的。）
3. 设$F$是左正合的，且$R^1F(A) = 0$。这对每个以$A$开头的短正合序列意味着什么？
:::
