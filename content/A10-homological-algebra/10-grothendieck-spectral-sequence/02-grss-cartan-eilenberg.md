---
title: 两次分解复形
---

设$F$和$G$是两个依次应用的函子。$F$在$A$处的导函子是复形$F(I)$的上同调。第二个函子必须作用于一个复形，而不是单个对象。因此，我们首先将导函子推广到复形上。本节中$\mathcal{A}$和$\mathcal{B}$是阿贝尔范畴，$\mathcal{A}$有足够多的单射对象，$F\colon \mathcal{A} \to \mathcal{B}$是可加的，且复形是有下界的。

## 复合的导函子

由@thm:resl-complex-injective可知，存在一个到有下界的内射对象复形的准同构$u\colon C \to I$。

::: definition def:grss-hyperderived (超导出函子) {lean="none: Mathlib has no hyperderived functors"}
$F$关于复形$C$的$n$次**超导出函子**是$R^nF(C) = H^n(F(I))$，其中$C \to I$是到有下界的内射对象复形$I$的准同构。
:::

设$u'\colon C' \to I'$为另一个对象，设$f\colon C \to C'$为一个态射。由@prop:resl-qis-hom可知，存在一个态射$\varphi\colon I \to I'$，满足$\varphi u \simeq u'f$，且该态射在同伦意义下是唯一的。因此$R^nF(f) = H^n(F(\varphi))$是良定义的，且$R^nF$是一个函子。对于$f = 1$，它是同构，所以$R^nF(C)$与$I$无关。若$f$是准同构，则$\varphi$也是准同构。由@thm:resl-injective-qis知，$\varphi$是同伦等价，且$R^nF(f)$是同构。若$C$是度为$0$的对象$A$，则$R^nF(C) = R^nF(A)$成立。在第13章中，复形$F(I)$本身将作为导函子。

## 所有部分的分解

要计算$R^nF(C)$，我们需要一个分解$I$，它也包含$C$的上同调的分解。我们用$B^p$、$Z^p$和$H^p$表示$C$的余边界、余循环和上同调。

::: definition def:grss-cartan-eilenberg (Cartan-Eilenberg 分解) {lean="none: Mathlib has no Cartan Eilenberg resolutions"}
$C$的一个**Cartan-Eilenberg 分解**是一个内射对象双复形$I$，满足：若$q < 0$或$C^p = 0$，则$I^{p,q} = 0$；并带有复形态射$\eta\colon C \to I^{\bullet,0}$，使得$d_{II}\eta = 0$。对每个$p$，$I$在位置$p$处各行的余边界、余循环和上同调构成方向为$q$的复形。我们要求这三个复形以及列$I^{p,\bullet}$分别是$B^p$、$Z^p$、$H^p$和$C^p$的内射分解，映射由$\eta$诱导。
:::

::: theorem thm:grss-cartan-eilenberg (Cartan-Eilenberg 分解存在。) {lean="none: the statement uses Cartan Eilenberg resolutions, which Mathlib does not have"}
1. 每个有下界的复形$C$都有一个 Cartan-Eilenberg 分解$I$。
2. 映射$\eta\colon C \to \operatorname{Tot}(I)$是准同构。所以$R^nF(C) \cong H^n(\operatorname{Tot}(F(I)))$。
3. 设$I'$是$C'$的 Cartan-Eilenberg 分解。每个态射$C \to C'$都可延拓为双复形态射$I \to I'$。
:::

::: proof
*第一部分。* 取$B^p$的内射分解$J_B^p$，以及$H^p$的内射分解$J_H^p$，并对对象$0$取$0$。由@thm:resl-horseshoe，正合列
$$ 0 \to B^p \to Z^p \to H^p \to 0 , \qquad 0 \to Z^p \to C^p \to B^{p+1} \to 0 $$ {#eq:grss-pieces}
有内射分解$0 \to J_B^p \to J_Z^p \to J_H^p \to 0$和$0 \to J_Z^p \to I^{p,\bullet} \to J_B^{p+1} \to 0$。设$d_I$为复合映射
$$ I^{p,\bullet} \to J_B^{p+1} \to J_Z^{p+1} \to I^{p+1,\bullet} . $$ {#eq:grss-horizontal}
所有这些映射都是复形态射，所以$d_I$与$d_{II}$可交换。复合映射$J_Z^{p+1} \to I^{p+1,\bullet} \to J_B^{p+2}$是$0$，所以$d_I^2 = 0$。@eq:grss-horizontal中的第一个映射是满射，其余是单射。因此，某一行的余循环是$J_Z^{p,q}$，$p + 1$处的余边界是$J_B^{p+1,q}$，上同调是$J_H^{p,q}$。增广映射$\eta$拼成一个态射$C \to I^{\bullet,0}$。

*第二部分.* 将$C$视为行$q = 0$中的双复形。态射$\eta$在每一列上都是拟同构。由@cor:chcx-rows-qis知，$C \to \operatorname{Tot}(I)$是拟同构。$\operatorname{Tot}(I)$的对象是有限个单射对象的直和，因此@def:grss-hyperderived适用于它。加性函子保持有限直和，所以$F(\operatorname{Tot}(I)) = \operatorname{Tot}(F(I))$。

*第三部分。* 首先设$f$是从精确序列$0 \to A' \to A \to A'' \to 0$到另一个精确序列$0 \to D' \to D \to D'' \to 0$的态射。设$0 \to J' \to J \to J'' \to 0$和$0 \to K' \to K \to K'' \to 0$分别是这两个序列的单射分解序列，设$\varphi'\colon J' \to K'$是$f'$的一个提升。我们断言$\varphi'$可以延拓为$f$的一个提升$\varphi\colon J \to K$。$J$中的和$A + J'$是子复形，且$A \cap J' = A'$。因此$f$和$\varphi'$定义了一个态射$g\colon A + J' \to K$。商复形$J/(A + J') = J''/A''$是无环的，所以$A + J' \to J$是拟同构。由@prop:resl-qis-hom可知存在$\varphi_0\colon J \to K$，其在$A + J'$上的限制是$g + ds + sd$，其中$s$为某个元素。由于$K$由单射对象构成，$s$可延拓至$J$，于是$\varphi = \varphi_0 - ds - sd$就是我们想要的态射。

现在从左到右遍历序列@eq:grss-pieces，从两个复形都为$0$的地方开始。在$J_B^p$上的提升延拓到$J_Z^p$，再延拓到$I^{p,\bullet}$，这在$J_B^{p+1}$上诱导出一个提升。由构造可知，这些提升与@eq:grss-horizontal可交换。
:::

@fig:grss-resolution展示了这些部分。单射对象的精确序列会分裂。因此，$I^{p,q}$是单射对象$J_B^{p,q}$、$J_H^{p,q}$和$J_B^{p+1,q}$的直和，而$d_I$是从最后一部分到下一个对象第一部分的恒等映射。

::: figure fig:grss-resolution {fig=a10-grss-resolution width=0.95}
Cartan-Eilenberg 分解的一行。每个方框是一个对象$I^{p,q}$，包含它的三个部分。微分$d_I$将一个方框的上部映到下一个方框的下部。中间部分是该行的上同调。
:::

## 两个谱序列

::: theorem thm:grss-hyperderived (一个复形的两个谱序列) {lean="none: the statement uses hyperderived functors, which Mathlib does not have"}
设$F$为加性函子，且$C$有下界。存在两个收敛的谱序列：
$$ {}^{I}E_2^{p,q} = H^p(R^qF(C)) \Rightarrow R^{p+q}F(C) , \qquad {}^{II}E_2^{p,q} = (R^pF)(H^q(C)) \Rightarrow R^{p+q}F(C) . $$ {#eq:grss-two}
左边的$R^qF(C)$是由对象$R^qF(C^p)$构成的复形。从第$2$页开始，两者都是$C$的函子。
:::

::: proof
设$I$是$C$的 Cartan-Eilenberg 分解。两个谱序列分别是双复形$F(I)$在@thm:dbcx-double中的两个谱序列。两者都收敛于$H^{p+q}(\operatorname{Tot}(F(I))) = R^{p+q}F(C)$，因为$C$有下界。

对于第一个，我们先取列的上同调。列$I^{p,\bullet}$是$C^p$的单射分解，因此得到$R^qF(C^p)$。沿方向$p$的上同调是$H^p(R^qF(C))$。

对于第二个，我们先取行的上同调。序列$0 \to J_Z \to I \to J_B \to 0$和$0 \to J_B \to J_Z \to J_H \to 0$在每一处都分裂，因此$F$保持其精确性。所以行$F(I^{\bullet,q'})$在位置$p'$处的上同调是$F(J_H^{p',q'})$。复形$J_H^{p',\bullet}$是$H^{p'}(C)$的单射分解。因此它沿方向$q'$的上同调是$(R^{q'}F)(H^{p'}(C))$。在第二个谱序列中，方向$q'$用$p$计数，而$p'$用$q$计数。

态射$C \to C'$通过@thm:grss-cartan-eilenberg给出双复形的态射，因而给出两个谱序列以及极限的态射。在第$2$页和极限处，这些态射正是@eq:grss-two中函子所诱导的态射。因此它们不依赖于选择，之后各页也不依赖。
:::

::: example ex:grss-two-terms (含有两项的复形)
设$C$为复形$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$，它在度数$0$和$1$上非零，并对阿贝尔群$M$取$F = \operatorname{Hom}(M, -)$。$C$的上同调在度数$1$处为$\mathbb{Z}/2$。因此${}^{II}E_2$只有一行，即$q = 1$，且$R^nF(C) \cong \operatorname{Ext}^{n-1}(M, \mathbb{Z}/2)$。第一个谱序列有列$0$和$1$，以及行$0$和$1$。将$\operatorname{Ext}^q$代入$\operatorname{Ext}^q(M, \mathbb{Z})$，由@prop:spsq-two-columns可知
$$ 0 \to \operatorname{Ext}^{q}/2\operatorname{Ext}^{q} \to \operatorname{Ext}^q(M, \mathbb{Z}/2) \to {}_2\operatorname{Ext}^{q+1} \to 0 $$
是正合的，其中${}_2\operatorname{Ext}^{q+1}$是乘以$2$的核。这是$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$的长正合序列的一部分。
:::

::: check chk:grss-cartan-eilenberg
1. 设$C$的所有微分都为$0$。描述$C$和$R^nF(C)$的 Cartan-Eilenberg 分解。
2. 设$C$无环。两个谱序列中哪一个能直接说明$R^nF(C) = 0$对所有$n$成立？
3. 设每个$C^p$都是$F$-无环的，且$F$是左正合的。${}^{I}E_2$对$R^nF(C)$说明了什么？
:::
