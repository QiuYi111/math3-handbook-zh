---
title: 三元戈莱码
---

第二个例外的计数，是在有三个字母的字母表上进行的：
$$ V_3(11, 2) = 1 + 11 \cdot 2 + 55 \cdot 4 = 1 + 22 + 220 = 243 = 3^5 . $$ {#eq:hgol-ball-11}
所以$3^6$个$d = 5$的码字会填满$\mathbb{F}_3^{11}$。构造步骤与二元情形相同。

## 用模5的平方数构造的矩阵

模 5 的非零平方数是 1 和 4。给各剩余类赋符号$\chi(0) = 0$、$\chi(1) = \chi(4) = 1$和$\chi(2) = \chi(3) = -1$。设$S$为$6 \times 6$矩阵，行和列编号为$0, \dots, 5$，其中$s_{00} = 0$，$s_{0j} = s_{i0} = 1$，且对$i, j \ge 1$有$s_{ij} = \chi(j - i)$。在$\mathbb{F}_3$中$-1 = 2$，所以
$$ S = \begin{bmatrix} 0 & 1 & 1 & 1 & 1 & 1 \\ 1 & 0 & 1 & 2 & 2 & 1 \\ 1 & 1 & 0 & 1 & 2 & 2 \\ 1 & 2 & 1 & 0 & 1 & 2 \\ 1 & 2 & 2 & 1 & 0 & 1 \\ 1 & 1 & 2 & 2 & 1 & 0 \end{bmatrix} . $$ {#eq:hgol-ternary-matrix}

::: definition def:hgol-ternary-golay (三元戈莱码)
**扩展三元戈莱码**$\mathcal{G}_{12}$是$\mathbb{F}_3$上的码，其生成矩阵为$[\, I_6 \mid S \,]$。**三元戈莱码**$\mathcal{G}_{11}$是$\mathcal{G}_{12}$在第12位删去一位得到的码。
:::

::: lean def:hgol-ternary-golay
:::

::: proposition prop:hgol-ternary-self-dual (扩展三元戈莱码是自对偶的)
矩阵$S$是对称的，且在$\mathbb{F}_3$上$S S^{\mathsf T} = -I_6$。码$\mathcal{G}_{12}$是一个自对偶$[12, 6]_3$码，且其所有权值都能被3整除。
:::

::: proof
这个矩阵是对称的，因为 $\chi(-a) = \chi(a)$ 对所有 $a$ 模 5 成立。

计算以$0, 1, -1$为元素的行所对应的整数乘积。每行有五个非零项，因此该行与自身的内积为 5。行 0 与行$i \ge 1$的乘积为$\chi(0) + \dots + \chi(4) = 0$。对于两个不同的行$i \ne i'$，且$i, i' \ge 1$，第一列给出 1。其余部分给出$\sum_x \chi(x) \chi(x + a)$，其中$a = i - i'$。值$\chi(0), \dots, \chi(4)$为$0, 1, -1, -1, 1$。当$a = 1$时，和为$0 - 1 + 1 - 1 + 0 = -1$。当$a = 2$时，其为$0 - 1 - 1 + 0 + 1 = -1$。由$x \mapsto x - a$，$a = 4$和$a = 3$的和相同。因此各行的乘积为$1 - 1 = 0$。合起来$S S^{\mathsf T} = 5 I$，并且$5 = -1$在$\mathbb{F}_3$中。

所以生成矩阵$G = [\, I \mid S \,]$满足$G G^{\mathsf T} = I + S S^{\mathsf T} = 0$，且$k = 6 = 12/2$。该码是自对偶的。在$\mathbb{F}_3$中，每个非零字母的平方为 1，因此$c \cdot c$模 3 等于$\operatorname{wt}(c)$。它为 0，所以 3 整除权重。
:::

::: lean prop:hgol-ternary-self-dual
:::

## 距离 6 和 5

::: theorem thm:hgol-ternary-perfect (三元戈莱码)
$\mathcal{G}_{12}$是一个$[12, 6, 6]_3$码。$\mathcal{G}_{11}$是一个$[11, 6, 5]_3$码，它是半径为 2 的完美码。
:::

::: proof
$\mathcal{G}_{12}$的所有权重都能被 3 整除，且$G$的每一行权重为$1 + 5 = 6$。因此必须排除权重 3。由于$S S^{\mathsf T} = -I$且$S$是对称的，$-S \, [\, I \mid S \,] = [\, -S \mid I \,]$，并且$-S$可逆。所以码字是形如$(u, uS)$的词，以及形如$(-vS, v)$的词。设$c = (u, v)$是一个权重为 3 的码字。

- $\operatorname{wt}(u) = 0$给出$v = uS = 0$和$c = 0$。
- $\operatorname{wt}(u) = 1$使$c$成为$[\, I \mid S \,]$的一行的非零倍数，该行的权重为6。
- $\operatorname{wt}(u) = 2$给出$\operatorname{wt}(v) = 1$，所以$c$是$[\, -S \mid I \,]$的一行的非零倍数，该行的权重为6。
- $\operatorname{wt}(u) = 3$给出$v = 0$，所以$u = -vS = 0$和$c = 0$。

每种情况都导致矛盾，所以 $d = 6$。第一行 $(1, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1)$ of $G$ 的权值为 6，且在第 12 位非零。因此 $\mathcal{G}_{11}$ 是一个 $[11, 6, 5]_3$ 码，由 @prop:hgol-modify 得出。由 @eq:hgol-ball-11，$3^6 \cdot V_3(11, 2) = 3^6 \cdot 3^5 = 3^{11}$，即 @eq:hgol-perfect-count 与 $t = 2$。
:::

::: lean thm:hgol-ternary-perfect
:::

## 权重

@alg:hgol-weights与$p = 3$遍历每个码的$3^6 = 729$个词。

| 权重 | 0 | 5 | 6 | 8 | 9 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathcal{G}_{12}$ | 1 | | 264 | | 440 | | 24 |
| $\mathcal{G}_{11}$ | 1 | 132 | 132 | 330 | 110 | 24 | |

::: example ex:hgol-ternary-extend (给出距离 6 的检查)
$\mathcal{G}_{12}$中一个词的最后一位字母由其余十一位决定，因此$\mathcal{G}_{12}$在$\mathcal{G}_{11}$的基础上增加一个校验字母。这个字母不是$-(c_1 + \dots + c_{11})$。程序用这个普通和值来扩展$\mathcal{G}_{11}$，结果有 30 个权重为 5 的词。所以这里$\widehat{d} = d = 5$，与@pit:hgol-extend-q中相同。$\mathcal{G}_{12}$的校验即其自身的第一行，例如：$c_1 + c_8 + c_9 + c_{10} + c_{11} + c_{12} = 0$。
:::

::: pitfall pit:hgol-signs (符号很重要)
在$\mathbb{F}_3$上，$S$中的元素 2 不能替换为 1。若把@eq:hgol-ternary-matrix中的所有元素 2 都变成 1，则行 0 和行 1 的乘积为$4 = 1$，此时该码不是自对偶的。
:::

::: check chk:hgol-ternary
1. 手算验证@eq:hgol-ternary-matrix中第 1 行和第 2 行在$\mathbb{F}_3$中的乘积为 0。
2. 求$[\, I_6 \mid S \,]$的前两行之和的权重。
3. $\mathcal{G}_{11}$有多少个伴随式？它们分别对应多少个权重 1 和权重 2 的错误？
:::
