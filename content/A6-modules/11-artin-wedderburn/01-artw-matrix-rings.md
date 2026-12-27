---
title: 除环上的矩阵环
---

## 矩阵环的左理想

环$M_2(\mathbb{F}_2)$有$16$个元素，遍历它的子集可得恰有五个左理想。它们是$0$、整个环，以及三个各含$4$个元素的左理想。这三个左理想各自由所有行都在行空间$\mathbb{F}_2^2$中某条直线$W$上的矩阵组成（@fig:artw-left-ideals）。例如，两行都在$W = \langle (1, 0) \rangle$中的矩阵，就是第二列为$0$的矩阵。

::: figure fig:artw-left-ideals {fig=a6-artw-left-ideals width=0.95}
$\mathbb{F}_2^2$中过$0$的三条直线，以及$M_2(\mathbb{F}_2)$中含$4$个元素的三个左理想。当矩阵的两行都在同一条直线$W$上时，该矩阵属于同色的左理想。这里$a, b \in \mathbb{F}_2$。
:::

原因是左乘作用于行。矩阵$BA$的第$i$行是$\sum_k b_{ik} \cdot (\text{row } k \text{ of } A)$，它是矩阵$A$各行的线性组合，系数位于左侧。在每个除环$D$上同样成立。记$D^{1 \times n}$为行空间，它是一个关于$D$的左向量空间，令$E_{ij}$为矩阵单位。

::: proposition prop:artw-left-ideals (左理想与子空间) {lean="none: the bijection with subspaces needs a row by row argument with matrix units, a long argument that is not in Lean yet"}
设$D$为除环，$n \geq 1$。对于$D^{1 \times n}$的左子空间$W$，定义$M_n(D)$中所有行都属于$W$的矩阵构成集合$L_W$。则$W \mapsto L_W$是从$D^{1 \times n}$的左子空间到$M_n(D)$的左理想的一一对应，并保持包含关系。
:::

::: proof
$BA$的行是$A$的行的线性组合，因此$L_W$是一个左理想。设$L$是一个左理想，令$W$为$L$中所有元素的所有行组成的集合。若$r$是$A \in L$的第$i$行，则$E_{1i} A \in L$的第一行是$r$，其余各行是$0$。因此$E_{1i}A + E_{1j}A'$的第一行是$r + r'$，$(d E_{11})E_{1i}A$的第一行是$dr$。于是$W$是一个左子空间，且$L \subseteq L_W$由$W$的选择得出。反之，设$A \in L_W$的行是$a_1, \dots, a_n$。每一行$a_i$都是某个$A_i \in L$的第$j_i$行，因此$E_{i j_i} A_i \in L$有第$i$行等于$a_i$，其余各行是$0$。它们的和是$A$，所以$A \in L$。故得$L = L_W$。子空间$W$是$L_W$的所有行构成的集合，因此$W \mapsto L_W$是单射的。
:::

因此，$M_n(D)$的左理想构成的格，与$D^{1 \times n}$的左子空间（即行向量）构成的格相同。对于$D = \mathbb{F}_2$和$n = 2$，共有五个子空间，对应上面的五个左理想。

::: definition def:artw-minimal-left-ideal (最小左理想)
一个环$R$的**极小左理想**是指这样的左理想$L \neq 0$：除了$0$和$L$以外，它不包含任何其他左理想。
:::

::: lean def:artw-minimal-left-ideal
:::

极小左理想就是 ${}_R R$ 的简单子模。在 $M_n(D)$ 中，极小左理想是满足 $\dim W = 1$ 的 $L_W$。对于 $W = D e_1$，这就是矩阵集合 $C_1$，其中矩阵在第一列之外全为 $0$，如 @prop:ssm-matrix-simple 所示。环 $\mathbb{Z}$ 没有极小理想，因为对每个 $n \geq 1$，都有 $n\mathbb{Z} \supsetneq 2n\mathbb{Z} \neq 0$。

## 简单环

$M_n(D)$ 的双边理想远比左理想少。A4 证明了：对于域 $F$，$M_n(F)$ 除 $0$ 和自身外没有其他双边理想（@prop:rng-matrix-ideals）。同样的证明对除环也成立。

::: definition def:artw-simple-ring (简单环)
若环 $R$ 满足 $R \neq 0$，且其双边理想只有 $0$ 和 $R$，则称它为**单环**。
:::

::: lean def:artw-simple-ring
:::

除环是单环，因为每个非零元素都是单位。交换环是单环当且仅当它是域（@thm:rng-field-ideals）。单环不必是其自身的单模：$M_2(\mathbb{F}_2)$是一个单环，它除了$0$和$M_2(\mathbb{F}_2)$之外还有三个左理想。

::: theorem thm:artw-matrix-simple (除环上的矩阵环)
设 $D$ 为除环，且 $n \geq 1$。则 $M_n(D)$ 是单环，是左、右阿廷环，也是半单环。在同构意义下，它唯一的简单左模是列模 $D^n$，且 $\operatorname{End}_{M_n(D)}(D^n) \cong D^{\mathrm{op}}$。
:::

::: proof
设$J \neq 0$为双边理想，且$A \in J$与$a_{kl} \neq 0$。对所有$i, j$，
$$ (a_{kl}^{-1} I) \, E_{ik} \, A \, E_{lj} = a_{kl}^{-1} a_{kl} E_{ij} = E_{ij} , $$
而这属于 $J$。所以 $I = E_{11} + \dots + E_{nn} \in J$，且 $J = M_n(D)$。

每一个左理想都是其作为标量矩阵 $dI$ 的模下的 $M_n(D) \cong D^{n^2}$ 的左子空间，所以严格递减的左理想链长度至多为 $n^2$。右理想的情况相同。所以 $M_n(D)$ 是左、右阿廷环（参见 @def:flen-left-artinian）。最后的陈述是 @prop:ssm-matrix-ring、@prop:ssm-matrix-simple 和 @ex:ssm-end-column。
:::

::: lean thm:artw-matrix-simple
:::

本章其余部分证明其逆命题。左阿廷单环是某个 $M_n(D)$（@thm:artw-wedderburn），半单环是这类环的乘积（@thm:artw-artin-wedderburn）。

::: pitfall pit:artw-end-op
环 $\operatorname{End}_{M_n(D)}(D^n)$ 是 $D^{\mathrm{op}}$，不是 $D$。映射 $\rho_d(v) = vd$ 是线性的，并且 $\rho_d \rho_{d'}(v) = v d' d$，所以 $\rho_d \rho_{d'} = \rho_{d'd}$。对于域，或对于四元数 $\mathbb{H}$（它们通过 $q \mapsto \bar q$ 与其反环同构），这种差异不显现。一般情况下会显现，所以要注意左右。以下按照原文顺序保留这段说明：在一般情况下，差异是会显现的；除域和四元数等反环同构的情形外，要注意左右。
:::

::: check chk:artw-matrix-rings
1. $M_2(\mathbb{F}_3)$有多少个左理想？
2. $M_3(\mathbb{Q})$ 的哪个左理想对应于行向量平面 $x_3 = 0$？
3. $\mathbb{Z}/6$是单环吗？$\mathbb{Z}/7$是单环吗？
:::
