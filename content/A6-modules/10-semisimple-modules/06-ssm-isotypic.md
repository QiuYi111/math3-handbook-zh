---
title: 同型分量与基座
---

## 把简单分量分组

一个半单模可以用许多方式分解为单模的直和。在域$k$上的$k^2$中，每一对不同的直线给出一种分解。与这种选择无关的是每类分量的个数。我们按同构类给分量分组。

::: definition def:ssm-isotypic (同型分量)
设$M$是左$R$-模，$S$是左$R$-模单模。$M$中类型为$S$的**同型分量**$M_S$，是$M$中所有与$S$同构的子模之和。
:::

::: lean def:ssm-isotypic
:::

::: proposition prop:ssm-isotypic (同型分解)
设$M = \bigoplus_{i \in I} S_i$，其中$S_i$是单子模，并设$S$是单模。则
$$ M_S = \bigoplus_{i \,:\, S_i \cong S} S_i , $$ {#eq:ssm-isotypic}
以及$M = \bigoplus_S M_S$，每个同构类贡献一个$S$。
:::

::: proof
设子模$T \subseteq M$满足$T \cong S$，并设$\pi_i : M \to S_i$是直和的投影。由@thm:ssm-schur，当$S_i \cong T \cong S$不成立时，$\pi_i$在$T$上的限制为$0$。每个$t \in T$都是它各分量之和$\pi_i(t)$，所以$T \subseteq \bigoplus_{S_i \cong S} S_i$。这给出了@eq:ssm-isotypic的一个包含关系，另一个显然成立。每个$S_i$恰好落在一个$M_S$中，所以$M = \bigoplus_S M_S$。
:::

::: lean prop:ssm-isotypic
:::

所以同型分量不依赖于所选的分解。当$M$是有限直和时，满足$S_i \cong S$的指标$i$的个数$n_S$也不依赖于分解。单模的直和$S_1 \oplus \dots \oplus S_r$有合成列$S_1 \oplus \dots \oplus S_r \supset S_2 \oplus \dots \oplus S_r \supset \dots \supset 0$，其因子为$S_1, \dots, S_r$。由若尔当–赫尔德定理（@thm:flen-jordan-holder），$n_S$是$M$中与$S$同构的合成因子的个数。这就是$S$在$M$中的*重数*，且$M_S \cong S^{n_S}$。

重数不必先求分解就能算出。令$D = \operatorname{End}_R(S)$。映射$S \to M$构成$D$上的右向量空间$\operatorname{Hom}_R(S, M)$，其中$\varphi \cdot d = \varphi \circ d$。

::: proposition prop:ssm-multiplicity (重数作为维度) {lean="none: the proof needs Hom out of a direct sum and Schur's lemma over a division ring, a long argument that is not in Lean yet"}
设$M = S_1 \oplus \dots \oplus S_r$，其中$S_i$是单模，并设$S$是单模，满足$D = \operatorname{End}_R(S)$。则$n_S = \dim_D \operatorname{Hom}_R(S, M)$。
:::

::: proof
映入有限直和的映射就是它的各分量，所以作为右$D$-空间有$\operatorname{Hom}_R(S, M) \cong \bigoplus_i \operatorname{Hom}_R(S, S_i)$。由@thm:ssm-schur，当$S_i \not\cong S$时$\operatorname{Hom}_R(S, S_i) = 0$。当$\alpha : S \to S_i$是同构时，每个映射$S \to S_i$都是对某个$d \in D$而言的$\alpha \circ d$。因此该分量的维数为$1$，各维数之和为$n_S$。
:::

设$A$是$V$上的算子，$S = k[x]/(x - \lambda)$。映射$S \to V_A$被$1$的像$v$固定，而$v$可以是满足$Av = \lambda v$的任意向量。所以$\operatorname{Hom}(S, V_A)$是$\lambda$的特征子空间；当$A$可对角化时，其重数就是这个维数。对$M = \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/3$和$S = \mathbb{Z}/2$，映射$S \to M$由满足$2v = 0$的元素$v$给出。它们构成$(\mathbb{Z}/2)^2$，因此$n_S = 2$。

设算子$A$在$\mathbb{C}^n$上可对角化，则$V_A$的简单分量是直线$\mathbb{C}[x]/(x - \lambda)$，每种类型对应一个特征值$\lambda$。同型分量就是特征子空间，重数就是它们的维数。当$\mathbb{Q}[C_6]$作为自身上的模时，@eq:ssm-x6的四个分量有四种类型，所以每个同型分量就是其中一个分量，重数为$1$。

## 自同态

::: theorem thm:ssm-end-isotypic (半单模的自同态)
设$S_1, \dots, S_r$是两两不同构的简单左$R$-模，其中$D_i = \operatorname{End}_R(S_i)$，并设$M = S_1^{n_1} \oplus \dots \oplus S_r^{n_r}$。则
$$ \operatorname{End}_R(M) \cong M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r) . $$ {#eq:ssm-end-isotypic}
:::

::: proof
写成$M = T_1 \oplus \dots \oplus T_N$，其中$N = n_1 + \dots + n_r$，每个$T_a$都是某个$S_i$的副本。设$\iota_a : T_a \to M$和$\pi_a : M \to T_a$是包含映射和投影，于是$\sum_a \iota_a \pi_a = \mathrm{id}_M$。自同态$f$给出映射矩阵$f_{ab} = \pi_a f \iota_b : T_b \to T_a$，且$f = \sum_{a, b} \iota_a f_{ab} \pi_b$。则
$$ (fg)_{ac} = \pi_a f \Bigl(\sum_b \iota_b \pi_b\Bigr) g \iota_c = \sum_b f_{ab} \, g_{bc} , $$
所以复合就是矩阵的乘积。于是$f \mapsto (f_{ab})$是从$\operatorname{End}_R(M)$到满足$f_{ab} \in \operatorname{Hom}_R(T_b, T_a)$的矩阵环的环同构。

由@thm:ssm-schur，当$T_a$和$T_b$是不同$S_i$的副本时，$f_{ab} = 0$。所以矩阵是对角分块的，每个$i$对应一块，如@fig:ssm-isotypic所示。$S_i$对应的块是元素在$\operatorname{Hom}_R(S_i, S_i) = D_i$中的$n_i \times n_i$矩阵，块的乘积就是$D_i$上的矩阵乘积。由此得到@eq:ssm-end-isotypic。
:::

::: lean thm:ssm-end-isotypic
:::

::: figure fig:ssm-isotypic {fig=a6-ssm-isotypic width=0.85}
模$M = S_1^2 \oplus S_2$（$S_1 \not\cong S_2$）及一个自同态的矩阵。两个$S_1$之间的条目属于$D_1 = \operatorname{End}(S_1)$，$S_2$对应的条目属于$D_2$；由舒尔引理，$S_1$与$S_2$之间的条目为$0$。所以$\operatorname{End}(M) \cong M_2(D_1) \times D_2$。
:::

@fig:ssm-isotypic展示了矩阵的形状。例如，设 $A = \operatorname{diag}(2, 2, 3)$在$\mathbb{Q}$上。则 $V_A \cong S_1^2 \oplus S_2$满足$S_1 = \mathbb{Q}[x]/(x - 2)$和$S_2 = \mathbb{Q}[x]/(x - 3)$，且$D_1 = D_2 = \mathbb{Q}$。定理指出，与$A$可交换的矩阵构成$M_2(\mathbb{Q}) \times \mathbb{Q}$，其维数为$5$。这些是具有任意$2 \times 2$块和$1 \times 1$块的分块对角矩阵，直接计算可验证这一点。

## 基座

不是半单的模仍有一个最大的半单子模。

::: definition def:ssm-socle (基座)
左$R$-模$M$的**基座**$\operatorname{soc}(M)$，是$M$中所有单子模之和；若没有单子模，则$0$。
:::

::: lean def:ssm-socle
:::

socle 按定义是半单的，且每个半单子模都包含在其中。因此 $M$ 是半单的，当且仅当 $\operatorname{soc}(M) = M$。一个 $R$-线性映射 $f : M \to N$ 把每个单子模映到 $0$ 或一个单子模，所以 $f(\operatorname{soc} M) \subseteq \operatorname{soc} N$。

::: proposition prop:ssm-socle-zn (循环群的 socle) {lean="none: the proof needs the simple subgroups of a finite cyclic group, a long argument that is not in Lean yet"}
设 $n \geq 2$，且设 $r$为整除 $n$的互异素数的乘积。则 $\operatorname{soc}(\mathbb{Z}/n)$是由 $n/r$生成的子群，且是阶为 $r$的循环群。因此，$\mathbb{Z}/n$是半单的，当且仅当 $n$没有平方因子。同样地，对于一个域 $k$及非常数多项式 $f \in k[x]$，$\operatorname{soc}(k[x]/(f)) = (f/r)/(f)$，其中 $r$是 $f$的互异首一不可约因式的乘积。
:::

::: proof
$\mathbb{Z}/n$的简单子模是阶为素数$p$的子群，其中$p \mid n$。循环群$\mathbb{Z}/n$对每个整除$n$的阶恰有一个子群，阶为$p$的那个由$n/p$生成。所以 socle 是由所有$n/p$（其中$p \mid n$）生成的子群，也就是由它们的最大公因数生成的子群。如果$q^e$是$q$在$n$中的精确幂次，那么$n/p$当中最小的$q$的幂是$q^{e-1}$。所以最大公因数是$n/r$，它生成的子群阶为$r$。它恰好是整个$\mathbb{Z}/n$，当且仅当$r = n$。对$k[x]/(f)$的证明相同，只需把子模换成$(g)/(f)$，其中$g$是$f$的首一因式；把阶换成$\dim k[x]/(h) = \deg h$，其中$h$是首一不可约的；其余不变。
:::

对于$n = 72 = 2^3 \cdot 3^2$我们得到$r = 6$，而$\operatorname{soc}(\mathbb{Z}/72)$是由$12$生成的子群，阶为$6$（@fig:ssm-socle）。它的两个简单子模分别由$36$和$24$生成，阶为$2$和$3$。对于$f = x^n$我们得到$r = x$，而$k[x]/(x^n)$的 socle 是由$x^{n-1}$张成的直线。用算子的语言说，它是幂零 Jordan 块的核，是一条直线，而该模的维数为$n$。

::: figure fig:ssm-socle {fig=a6-ssm-socle width=0.9}
$\mathbb{Z}/72$的十二个子群，其中$(d)$是由$d$生成的子群，按包含关系排序。两个简单子群$(36)$和$(24)$，阶分别为$2$和$3$，以斜体标出，它们的和构成社$(12)$，阶为$6$。
:::

::: check chk:ssm-isotypic
1. 求 $\mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/3$ 的同型分量及其自同态环。
2. 求 $\operatorname{soc}(\mathbb{Z}/100)$ 和 $\operatorname{soc}(\mathbb{Z}/4 \oplus \mathbb{Z}/2)$。
3. 与$\operatorname{diag}(1, 1, 1, 2)$交换的矩阵的维数是多少？
:::
