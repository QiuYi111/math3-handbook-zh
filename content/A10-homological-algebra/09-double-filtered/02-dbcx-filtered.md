---
title: 滤过复形
---

## 滤过

我们研究环上的模。

::: definition def:dbcx-filtered (滤过复形)
一个**滤过复形**是一个复形$C$，带有子复形$F^pC$（$p \in \mathbb{Z}$），使得对所有的$p$都有$F^pC \supseteq F^{p+1}C$。商$F^pC/F^{p+1}C$是它的*层*$p$。滤过是

1. 当对每个$n$都存在$s \leq t$，使得$F^sC^n = C^n$且$F^tC^n = 0$时，称为**有界滤过**；
2. 当对每个$n$都存在$t$使得$F^tC^n = 0$时，称为*下有界*；
3. 当$\bigcup_p F^pC = C$时，称为*穷尽的*。

滤过复形的态射是满足$f(F^pC) \subseteq F^pC'$（对所有$p$）的复形态射$f\colon C \to C'$。
:::

::: lean def:dbcx-filtered
:::

$s$和$t$可能依赖于$n$。有界滤过是下有界且穷尽的。@fig:dbcx-filtration展示了各层。$C$的滤过给出上同调的一个滤过：
$$ F^pH^n(C) = \operatorname{im}\big(H^n(F^pC) \to H^n(C)\big) . $$ {#eq:dbcx-limit-filtration}
这些是来自$F^pC$中的上循环的类。

::: figure fig:dbcx-filtration {fig=a10-dbcx-filtration width=0.95}
一个有三层的滤过复形。每一列是一个项$C^n$，分成层$0$、$1$和$2$的部分。微分作用于同一层或更后面的层，从不返回。
:::

## 各页

第8章从群$H(F^pC)$的精确对中得到了一个谱序列。对于一个滤过复形，其页面上的描述仅使用$C$的元素。对于$r \geq -1$让
$$ Z_r^{p,q} = \{x \in F^pC^{p+q} : dx \in F^{p+r}C\} . $$ {#eq:dbcx-cycles}
$Z_r^{p,q}$的元素不是上同调群的闭形式，但其微分至少下降了$r$层，如@fig:dbcx-cycles所示。对于$r = 0$和$r = -1$，该条件为空，且$Z_r^{p,q} = F^pC^{p+q}$。

::: figure fig:dbcx-cycles {fig=a10-dbcx-cycles width=0.9}
微分下降$r$层的元素。元素$x$属于$Z_2^{p,q}$，因为$dx$在两层之外。元素$z$从早$r - 1 = 1$层开始，而$dz$属于$F^pC$。在第$2$页，$dz$的类是$0$。
:::

::: theorem thm:dbcx-filtered (滤过复形的谱序列) {lean="none: Mathlib has the spectral sequence of a spectral object, but not the spectral sequence of a filtered complex with its pages"}
设$C$为滤过复形。对$r \geq 0$，令
$$ E_r^{p,q} = Z_r^{p,q} \,\big/\, \big( Z_{r-1}^{p+1,q-1} + d Z_{r-1}^{p-r+1,\,q+r-2} \big) . $$ {#eq:dbcx-page}
然后 $d$ 诱导出同态 $d_r\colon E_r^{p,q} \to E_r^{p+r,\,q-r+1}$，这些构成了一个从 $0$ 开始的谱序列的页。它的前两页是
$$ E_0^{p,q} = F^pC^{p+q}/F^{p+1}C^{p+q}, \qquad E_1^{p,q} = H^{p+q}(F^pC/F^{p+1}C) . $$ {#eq:dbcx-first-pages}
滤过复形的态射诱导谱序列的态射。
:::

::: proof
我们只写第一个上标，因为总次数决定了第二个。设$N_r^p = Z_{r-1}^{p+1} + dZ_{r-1}^{p-r+1}$为分母。它的两部分都属于$Z_r^p$。

*映射$d_r$。* 若$x \in Z_r^p$，则$dx \in F^{p+r}C$且$ddx = 0$，所以$dx \in Z_r^{p+r}$。映射$d$把$Z_{r-1}^{p+1}$映到$dZ_{r-1}^{(p+r)-r+1}$，它是$N_r^{p+r}$的一部分；并把$dZ_{r-1}^{p-r+1}$映到$0$。所以$d_r[x] = [dx]$是良定义的，且$d_rd_r = 0$。

*核*。设 $d_r[x] = 0$。则 $dx = y + dz$，其中 $y \in Z_{r-1}^{p+r+1}$ 且 $z \in Z_{r-1}^{p+1}$。所以 $x - z \in F^pC$ 且 $d(x - z) = y \in F^{p+r+1}C$。因此 $x - z \in Z_{r+1}^p$，且它与 $x$ 同类。反之，若 $x \in Z_{r+1}^p$，则 $dx \in Z_{r-1}^{p+r+1}$ 且 $d_r[x] = 0$。所以核是 $Z_{r+1}^p$ 在 $E_r^p$ 中的像。

*上同调*。$d_r$的像就是$dZ_r^{p-r}$的像。我们有$dZ_{r-1}^{p-r+1} \subseteq dZ_r^{p-r}$。因此，在该位置的上同调是$Z_{r+1}^p$模其与$Z_{r-1}^{p+1} + dZ_r^{p-r}$的交集。由于$dZ_r^{p-r} \subseteq Z_{r+1}^p$，这个交集是
$$ \big(Z_{r-1}^{p+1} \cap Z_{r+1}^p\big) + dZ_r^{p-r} = Z_r^{p+1} + dZ_r^{p-r} = N_{r+1}^p . $$
所以上同调是 $E_{r+1}^p$。

*前几页。* 对于$r = 0$，分母是$F^{p+1}C + dF^{p+1}C = F^{p+1}C$。对于$r = 1$，有$E_1^p = Z_1^p/(F^{p+1}C + dF^pC)$。分子由$F^pC$中模$F^{p+1}C$的余类中的上循环构成，分母则由模$F^{p+1}C$的余类中的边界构成。

滤过复形的态射$f$把$C$的$Z_r^p$和$N_r^p$映到$C'$的对应部分。
:::

所以第$r$页上的一个类有一个代表元$x$，具有$dx \in F^{p+r}C$，而$d_r$将其发送到$dx$的类中。一个$x$，其微分仅下降一层，可能有更优的代表元，该代表元与它相差一个较晚层的元素。

::: proposition prop:dbcx-first-differential (第一个微分) {lean="none: the statement uses the spectral sequence of a filtered complex in an abelian category, which Mathlib does not have"}
映射$d_1\colon H^{p+q}(F^pC/F^{p+1}C) \to H^{p+q+1}(F^{p+1}C/F^{p+2}C)$是连接态射的
$$ 0 \to F^{p+1}C/F^{p+2}C \to F^pC/F^{p+2}C \to F^pC/F^{p+1}C \to 0 . $$ {#eq:dbcx-two-layers}
:::

::: proposition prop:dbcx-couple-agrees (与精确偶的对应) {lean="none: the statement uses exact couples, which Mathlib does not have"}
精确偶@eq:spsq-filtered-couple的谱序列具有@eq:dbcx-page页（$r \geq 1$），微分相同。
:::

@exr:dbcx-first-differential和@exr:dbcx-couple-agrees要求给出证明。

::: example ex:dbcx-two-adic (二的幂)
设$C$在度数$\mathbb{Z}/8 \xrightarrow{m} \mathbb{Z}/8$和$0$中为$1$，且$F^pC = 2^pC$对应于$0 \leq p \leq 3$。共有三层，每一层在两个度数中均为$\mathbb{Z}/2$。第$p$层的生成元是$2^p$的类。

对$m = 2$，每一层的微分是$0$，所以$E_1 = E_0$。我们有$d(2^p) = 2^{p+1}$，所以$d_1$是从次数$0$的层$p$到次数$1$的层$p + 1$的同构（$p = 0, 1$）。第$2$页上剩下的是次数$0$、层$2$中的$4$的类，以及次数$1$、层$0$中的$1$的类。这就是$E_\infty$。事实上$H^0(C) = \{0, 4\}$且$H^1(C) = (\mathbb{Z}/8)/2$。

对$m = 4$，有$d(2^p) = 2^{p+2}$。所以$d_1 = 0$，且$d_2$是从层$0$到层$2$的同构。第$E_3 = E_\infty$页在次数$0$有层$1$和$2$，在次数$1$有层$0$和$1$。所以$H^0(C)$和$H^1(C)$的阶都是$4$。两者都是循环群，但各页并不说明这一点。
:::

## 收敛

::: theorem thm:dbcx-convergence (有界滤过) {lean="none: the statement uses the spectral sequence of a filtered complex in an abelian category, which Mathlib does not have"}
设$C$是一个具有有界滤过的复形。那么对每个位置$(p, q)$，当$r$充分大时，各页$E_r^{p,q}$都相同，且
$$ E_\infty^{p,q} \cong F^pH^{p+q}(C)/F^{p+1}H^{p+q}(C) . $$ {#eq:dbcx-limit}
每个$H^n(C)$的滤过都是有限的。所以$E_1^{p,q} = H^{p+q}(F^pC/F^{p+1}C) \Rightarrow H^{p+q}(C)$，且这对滤过复形$C$是自然的。
:::

::: proof
设$n = p + q$。设$F^tC^{n+1} = 0$，并设$F^sC^{n-1} = C^{n-1}$。对$r > t - p$，$Z_{r-1}^{p+1}$和$Z_r^p$中的元素都是上循环。对$r > p - s$，有$dZ_{r-1}^{p-r+1} = dC^{n-1} \cap F^pC$。设$Z$是次数$n$、在$B = dC^{n-1}$中的上循环模。对所有充分大的$r$，得到
$$ E_r^{p,q} = (Z \cap F^pC) \,/\, \big( (Z \cap F^{p+1}C) + (B \cap F^pC) \big) , $$ {#eq:dbcx-stable}
且在此处$d_r = 0$。在另一边$F^pH^n(C) = \big((Z \cap F^pC) + B\big)/B$。所以
$$ F^pH^n(C)/F^{p+1}H^n(C) = (Z \cap F^pC) \,/\, \big( (Z \cap F^pC) \cap ((Z \cap F^{p+1}C) + B) \big) . $$
由于$Z \cap F^{p+1}C \subseteq Z \cap F^pC$，交集是$(Z \cap F^{p+1}C) + (B \cap F^pC)$。这是@eq:dbcx-stable的分母。$H^n(C)$的滤过是有限的，因为$C^n$的滤过是有限的。
:::

如果$C^n$是无穷多个层的直和，滤过就不是有界的。下一个定理只需要一侧有界。

::: theorem thm:dbcx-bounded-below (穷尽且下有界的滤过) {lean="none: the statement uses the spectral sequence of a filtered complex in an abelian category, which Mathlib does not have"}
设$C$的滤过是穷尽且下有界的。对每个位置$(p, q)$，离开的微分$d_r$对所有充分大的$r$都是$0$，且$E_\infty^{p,q}$是满射$E_r^{p,q} \to E_{r+1}^{p,q}$的余极限。同构@eq:dbcx-limit成立。对每个$n$，存在$t$使得$F^tH^n(C) = 0$，且$\bigcup_p F^pH^n(C) = H^n(C)$。
:::

::: proof
同前面一样，$Z_r^p$和$Z_{r-1}^{p+1}$的元素是$r > t - p$的上循环。因此，在$E_r^p$上$d_r = 0$，且$E_r^p$模$(Z \cap F^{p+1}C) + dZ_{r-1}^{p-r+1}$等于$Z \cap F^pC$。这里$dZ_{r-1}^{p-r+1} = d(F^{p-r+1}C^{n-1}) \cap F^pC$。这些子模随$r$增大而增大，其并是$B \cap F^pC$，因为滤子是穷竭的。所以，余极限就是@eq:dbcx-stable中的商，最后一个证明的后半部分适用。若$F^tC^n = 0$，则$F^tH^n(C) = 0$。每个上循环都属于某个$F^pC$，因此$F^pH^n(C)$充满$H^n(C)$。
:::

这时我们也写$E_1^{p,q} \Rightarrow H^{p+q}(C)$，尽管极限页在一个总次数上可能有无穷多个位置。

::: proposition prop:dbcx-comparison (滤过复形的比较) {lean="none: the statement uses the spectral sequence of a filtered complex in an abelian category, which Mathlib does not have"}
设$f\colon C \to C'$是滤过复形之间的态射，其滤子都是穷竭的且下有界。若$f$对某个$r \geq 0$在$E_r$上诱导出同构，则$f$是拟同构。
:::

::: proof
$E_r$上的同构与$d_r$交换，因此$f$在所有后续页上以及在余极限$E_\infty$上都是同构。由@eq:dbcx-limit，它对所有$p$都是同构，给出$F^pH^n/F^{p+1}H^n$上的同构，并且对所有$n$成立。选取$t$使$F^tH^n(C) = F^tH^n(C') = 0$。由五引理（@thm:chcx-five）以及对$p$的降序归纳，映射$F^pH^n(C) \to F^pH^n(C')$对所有$p \leq t$是同构。对$p$取并，得到$H^n(C) \to H^n(C')$。
:::

::: check chk:dbcx-filtered
1. 在@ex:dbcx-two-adic中令$m = 1$。哪些页是$0$？
2. @thm:dbcx-filtered的证明在哪里用到$F^{p+1}C$是子复形？
3. 一个滤子对一切$p \leq 0$都有$F^pC = C$，对一切$p \geq 3$都有$F^pC = 0$。哪些微分$d_r$可以非零？
:::
