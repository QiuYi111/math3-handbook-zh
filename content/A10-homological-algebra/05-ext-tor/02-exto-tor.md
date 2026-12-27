---
title: 托尔
---

## 张量积的导出函子

本章中$R$是一个环，若未特别说明，模块指左模块。对于右模块$M$，从左模块到阿贝尔群的函子$M \otimes_R -$是右精确的（@thm:tnsm-right-exact），且存在足够多的投射模。

::: definition def:exto-tor (托函子)
设$M$为右$R$-模，$N$为左$R$-模。度数为$i$的**托函子**是$M \otimes_R -$的左导出函子：
$$ \operatorname{Tor}_i^R(M, N) = L_i(M \otimes_R -)(N) = H_i(M \otimes_R Q) , $$ {#eq:exto-tor}
其中$Q \to N$是一个投射分解。
:::

::: lean def:exto-tor
:::

所以 $\operatorname{Tor}_0^R(M, N) \cong M \otimes_R N$。短正合序列 $0 \to N' \to N \to N'' \to 0$ 给出长正合序列
$$ \cdots \to \operatorname{Tor}_1^R(M, N) \to \operatorname{Tor}_1^R(M, N'') \xrightarrow{\ \delta\ } M \otimes_R N' \to M \otimes_R N \to M \otimes_R N'' \to 0 , $$ {#eq:exto-tor-long}
由@thm:drvf-long-exact的对偶得到。同态$M \to M'$给出$M \otimes_R Q \to M' \otimes_R Q$，因此$\operatorname{Tor}_i^R$是两个变量的函子。

还有一个长正合序列。设$0 \to M' \to M \to M'' \to 0$为正合。每个$Q_n$是投射模，因此是平坦的（@prop:injf-projective-flat）。所以$0 \to M' \otimes_R Q \to M \otimes_R Q \to M'' \otimes_R Q \to 0$是复形的正合序列，而@thm:lexh-long-exact给出
$$ \cdots \to \operatorname{Tor}_1^R(M, N) \to \operatorname{Tor}_1^R(M'', N) \xrightarrow{\ \delta\ } M' \otimes_R N \to M \otimes_R N \to M'' \otimes_R N \to 0 . $$ {#eq:exto-tor-long-first}

## 平衡

我们也可以分解$M$。下一定理说明结果相同，而且平坦模就够了。$N$的一个*平坦分解*是由平坦模构成的复形$Q$，满足对$n < 0$有$Q_n = 0$，并且有拟同构$Q \to N$。一个双变函子若可分别对每个变量求导出函子而结果相同，就称为**平衡双函子**。

::: theorem thm:exto-tor-balance (Tor 的平衡性) {lean="none: Mathlib has Tor by a projective resolution of either variable, but not the balance of the two ways in this form"}
设$P \to M$是右模$M$的平坦分解，$Q \to N$是左模$N$的平坦分解。那么态射
$$ P \otimes_R N \leftarrow P \otimes_R Q \to M \otimes_R Q $$ {#eq:exto-tor-balance}
是拟同构。所以对所有$i$都有$\operatorname{Tor}_i^R(M, N) \cong H_i(P \otimes_R N) \cong H_i(M \otimes_R Q)$。固定$P$时，第一个同构对$N$是自然的；固定$Q$时，复合映射对$M$是自然的。同态到分解的提升也给出一个交换方块。
:::

::: proof
复形$P \otimes_R Q$是双复形$P_p \otimes_R Q_q$的总复形，而$M \otimes_R Q$是只有一个列的非零双复形的总复形。固定$q$。因为$Q_q$是平坦的，$- \otimes_R Q_q$是正合函子，所以$P \otimes_R Q_q \to M \otimes_R Q_q$是拟同构（@prop:chcx-exact-functors）。这对每一行都成立。

所有项都在次数$\leq 0$中。把双复形放在阿贝尔群的反范畴中看。在那里它们位于次数$\geq 0$，且总复形的符号相同，因为$(-1)^{-p} = (-1)^p$。因此@cor:chcx-rows-qis适用，$P \otimes_R Q \to M \otimes_R Q$是拟同构。同理，按行看时，$P \otimes_R Q \to P \otimes_R N$也是拟同构，因为每个$P_p$都是平坦的。

若$Q$是投射分解，则依定义$H_i(M \otimes_R Q)$是$\operatorname{Tor}_i^R(M, N)$。因此对每个平坦模$P$都有$H_i(P \otimes_R N) \cong \operatorname{Tor}_i^R(M, N)$。固定这个$P$后，第一个命题给出对每个平坦模$Q$的结论。对投射分解，每个同态都有提升（@thm:resl-comparison）。@eq:exto-tor-balance中的态射与$M$和$N$的同态的提升相容，这就给出了最后的结论。
:::

在@fig:exto-balance中，这条路径是一级级的楼梯。对于$i = 1$，取$P_1 \otimes N$中的一个循环。把它提升到$P_1 \otimes Q_0$，再映射到$P_0 \otimes Q_0$，把结果提升到$P_0 \otimes Q_1$，再映射到$M \otimes Q_1$。

::: figure fig:exto-balance {fig=a10-exto-balance width=0.95}
具有两条边$P_p \otimes_R N$和$M \otimes_R Q_q$的双复形$P_p \otimes_R Q_q$。加上这两条边后，行和列都是正合的。因此一个类可以沿着对角线从一条边走到另一条边。
:::

若$R$可交换，则所有$\operatorname{Tor}_i^R(M, N)$都是$R$-模，而且交换两个因子得到$\operatorname{Tor}_i^R(M, N) \cong \operatorname{Tor}_i^R(N, M)$。

## 平坦性检验

::: theorem thm:exto-flat (用Tor刻画平坦性) {lean="none: this library has not stated the conditions with Tor yet"}
对左$R$-模$N$，以下条件等价。

1. $N$是平的。
2. 对所有右模$M$和所有$i > 0$，$\operatorname{Tor}_i^R(M, N) = 0$。
3. 对$R$的每个有限生成右理想$I$，$\operatorname{Tor}_1^R(R/I, N) = 0$。
4. 对每个有限生成右理想$I$，映射$I \otimes_R N \to N$、$r \otimes n \mapsto rn$都是单射。
:::

::: proof
*1 推出 2。* 模$N$在次数$0$处是它自身的平坦分解。用@thm:exto-tor-balance。

*2 推出 3*，因为 3 是特殊情况。*3 等价于 4*，由@eq:exto-tor-long-first对$0 \to I \to R \to R/I \to 0$得出，因为$\operatorname{Tor}_1^R(R, N) = 0$且$R \otimes_R N = N$。

*4 推出 1。* 首先，设$I$为任意右理想，并设在$N$中$\sum_j a_j \otimes n_j$映到$0$。设$I_0$为由有限多个$a_j$生成的理想。在$I_0 \otimes_R N$中，同一个和映到$N$中的$0$，因此它在$0$中，从而也在$I \otimes_R N$中。于是对每个右理想$I$，$I \otimes_R N \to N$都是单射。

设$N^+ = \operatorname{Hom}_{\mathbb{Z}}(N, \mathbb{Q}/\mathbb{Z})$为特征模，它是右$R$-模。由@thm:chcx-adjunction的伴随关系，第1部分给出$\operatorname{Hom}_R(A, N^+) \cong (A \otimes_R N)^+$，它对右模$A$自然成立。因此限制映射$\operatorname{Hom}_R(R, N^+) \to \operatorname{Hom}_R(I, N^+)$是$I \otimes_R N \to N$的对偶。这个映射是单射，所以它的对偶是满射（@prop:injf-character）。由Baer判别法（@thm:injf-baer），$N^+$是单射右模。

现在设$A \to B$是右模的单射映射。则$\operatorname{Hom}_R(B, N^+) \to \operatorname{Hom}_R(A, N^+)$是满射。它是$A \otimes_R N \to B \otimes_R N$的对偶，因此由@prop:injf-character可知这个映射是单射。故$N$是平坦的。
:::

A6在交换环上给出了利用特征模的检验（@prop:injf-lambek）。这里$R$是任意环。

## 整数上的托尔和模4上的托尔

::: proposition prop:exto-tor-z (阿贝尔群的Tor) {lean="none: the proof is long and is left to a later pass"}
设$A$和$B$为阿贝尔群。

1. $\operatorname{Tor}_i^{\mathbb{Z}}(A, B) = 0$对于$i \geq 2$。
2. 对$n \geq 1$，$\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}/n, B) \cong {}_nB$；并且$\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Q}/\mathbb{Z}, B)$同构于$B$的挠子群。
3. $\operatorname{Tor}_1^{\mathbb{Z}}(A, B)$是挠群；若$A$或$B$是无挠的，则它是$0$。
:::

::: proof
设$F$自由，$F \to B$是满射，且设$K$是它的核。群$K$是无挠的，因此是平坦的（@thm:injf-flat-torsion-free）。所以$K \to F$是$B$的平坦分解，这给出第1部分；而$\operatorname{Tor}_1(A, B)$是$A \otimes K \to A \otimes F$的核。

对第2部分，把$\mathbb{Z}/n$的分解$\mathbb{Z} \xrightarrow{n} \mathbb{Z}$与$B$张量。在$B$上，$n$的核是${}_nB$。序列$0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$和$\operatorname{Tor}_1(\mathbb{Q}, B) = 0$表明$\operatorname{Tor}_1(\mathbb{Q}/\mathbb{Z}, B)$是$B \to \mathbb{Q} \otimes B$的核。由@thm:injf-localization-tensor，它由满足下列条件的$b$组成：对某个$n \neq 0$有$nb = 0$。

对第3部分，无挠群是平坦的，所以@thm:exto-flat和平衡性给出第二个结论。函子$\mathbb{Q} \otimes -$是正合的，因此$\mathbb{Q} \otimes \operatorname{Tor}_1(A, B)$是$(\mathbb{Q} \otimes A) \otimes K \to (\mathbb{Q} \otimes A) \otimes F$的核。群$\mathbb{Q} \otimes A$是平坦的，所以这个核是$\operatorname{Tor}_1(\mathbb{Q} \otimes A, B) = 0$。因此$\operatorname{Tor}_1(A, B)$中的每个元素都被某个非零整数消灭。
:::

Tor这个名字意为挠。在@sec:exto-opening中，在$\mathbb{Z}/4$上$6$的核是$\operatorname{Tor}_1(\mathbb{Z}/6, \mathbb{Z}/4)$，它有$\gcd(6, 4) = 2$个元素。

::: example ex:exto-tor-z4 (永不终止的Tor)
设$R = \mathbb{Z}/4$。复形$\cdots \xrightarrow{2} R \xrightarrow{2} R \xrightarrow{2} R$是$\mathbb{Z}/2$的自由分解。把它与$\mathbb{Z}/2$张量。所有映射都变成$0$，所以
$$ \operatorname{Tor}_i^{\mathbb{Z}/4}(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2 \qquad \text{for all } i \geq 0 . $$
在$\mathbb{Z}$上，对这些群，当$i = 0, 1$时是$\mathbb{Z}/2$，当$i \geq 2$时是$0$。因此上标$R$是有影响的。
:::

::: check chk:exto-tor
1. 求 $\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}/12, \mathbb{Z}/8 \oplus \mathbb{Z})$。
2. 设$I$是右理想，$J$是$R$的左理想。证明$\operatorname{Tor}_1^R(R/I, R/J) \cong (I \cap J)/IJ$。
3. 当$M$是平坦的时，为什么对$i > 0$有$\operatorname{Tor}_i^R(M, N) = 0$？
:::
