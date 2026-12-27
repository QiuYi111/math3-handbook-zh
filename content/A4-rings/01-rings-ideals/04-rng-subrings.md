---
title: 子环
---

高斯整数在$\mathbb{C}$里面，使用$\mathbb{C}$的运算。A3 把群中在同样运算下仍构成群的子集称为子群。子环对环来说就是一回事。

## 子环判定

::: definition def:rng-subring (子环)
环$R$的子集$S$是$R$的**子环**，如果$S$在$R$的加法和乘法下构成一个环，并且单位元$1$与$R$的单位元相同。
:::

::: lean def:rng-subring
:::

和子群一样，我们不必检验所有公理。结合律和分配律在$S$中成立，因为它们在$R$中成立。

::: proposition prop:rng-subring-test (子环判定)
一个环$R$的子集$S$是子环当且仅当：

1. $1 \in S$;
2. 对所有$a, b \in S$，$a - b \in S$；
3. 对所有$a, b \in S$，$ab \in S$。
:::

::: proof
子环具有这些性质，因为它对运算封闭，并且含有$1$以及各元素的负元。反之，设$S$具有这三条性质。由第 1 条和第 2 条，$S$非空且对$a - b$封闭，所以由 A3 的子群判定（@prop:cos-subgroup-test），它是$(R, +)$的子群。因为$R$是交换的，所以它是阿贝尔群。由第 3 条，$R$的乘法可以限制为$S$上的乘法。乘法满足结合律，并对加法满足分配律，因为这些定律对$R$的所有元素都成立。最后，$1 \in S$是$S$的单位元。
:::

::: lean prop:rng-subring-test
:::

::: example ex:rng-subrings (子环)
1. 链$\mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}$中的每一个环都是下一个环的子环。
2. $\mathbb{Z}[i]$是$\mathbb{C}$的子环，$\mathbb{Z}[\sqrt{2}]$是$\mathbb{R}$的子环：它们都包含$1$，而@sec:rng-examples中的公式说明它们对差和乘积封闭。
3. 设$R$是交换环。对角矩阵构成$M_n(R)$的子环。上三角矩阵也构成子环，因为两个上三角矩阵的乘积仍是上三角矩阵。严格上三角矩阵不构成子环，因为它们不含$I_n$。
4. 连续函数构成从$[0, 1] \to \mathbb{R}$到实数集的全体函数所成环的子环$C[0, 1]$。多项式函数构成$C[0, 1]$的子环。
5. 常数多项式构成$R[x]$的子环，它是$R$的一个拷贝。我们把$R$与这个子环等同起来。
:::

## 不是子环的子集

条件$1 \in S$很重要。偶数$2\mathbb{Z}$对差和乘积封闭，但不含$1$，所以它们不是$\mathbb{Z}$的子环。

::: pitfall pit:rng-other-identity (含有其他单位元的环内的子环)
一个子集可以自成一个环并带有自己的单位元，却不是子环。在$\mathbb{Z}/6$中，集合$S = \{0, 3\}$对和与乘积封闭，并且$3 \cdot 3 = 9 = 3$。所以$S$是以$3$为单位元的环，是$\mathbb{Z}/2$的一个拷贝。但$\mathbb{Z}/6$的单位元是$1$，它不在$S$中，所以$S$不是子环。同样，$R \times R$中的$R \times \{0\}$是以$(1, 0)$为单位元的环；当$R$中存在$1 \neq 0$时，它不是子环。
:::

## 交集与生成子环

任意一族$R$的子环的交仍是子环，因为@prop:rng-subring-test的三条性质在族中每个子环中都成立。对$R$的子集$X$，所有包含$X$的子环的交是包含$X$的最小子环。我们称它为$X$生成的子环。

例如，$\mathbb{C}$中由$i$生成的子环是$\mathbb{Z}[i]$。确实，包含$i$的子环也包含$1$，因而包含所有形如$a + bi$的和，其中$a$和$b$是整数。反之，$\mathbb{Z}[i]$是包含$i$的子环。同样，$\mathbb{R}$中由$\sqrt{2}$生成的子环是$\mathbb{Z}[\sqrt{2}]$。$\mathbb{R}$中由$\sqrt[3]{2}$生成的子环还需要$\sqrt[3]{4}$，它是所有形如$a + b\sqrt[3]{2} + c\sqrt[3]{4}$的数构成的集合，其中$a, b, c$是整数。

## 中心

::: definition def:rng-center (环的中心)
环$R$的中心是集合$Z(R) = \{a \in R : ab = ba \text{ for all } b \in R\}$。
:::

::: lean def:rng-center
:::

中心是一个子环。它包含$1$。如果$a$和$a'$与每一个$b$可交换，那么$(a - a')b = ab - a'b = ba - ba' = b(a - a')$和$(aa')b = a(ba') = (ab)a' = b(aa')$。因此$Z(R)$通过子环检验。环$R$可交换，当且仅当$Z(R) = R$。群$R^{\times}$（按A3中的含义）的中心是另一个集合：单位群的中心。

::: proposition prop:rng-matrix-center (矩阵环的中心)
设$F$是一个域，并设$n \geq 1$。$M_n(F)$的中心是由所有数量矩阵$cI_n$构成的集合，其中$c \in F$。
:::

::: proof
标量矩阵与每一个矩阵都可交换，因为$(cI_n)B = cB = B(cI_n)$。反过来，设$A$与每一个矩阵都可交换，并使用@eq:rng-matrix-units中的矩阵$E_{ij}$。乘积$AE_{ij}$的第$j$列与$A$的第$i$列相同，其他位置为$0$。乘积$E_{ij}A$的第$i$行与$A$的第$j$行相同，其他位置为$0$。比较两者在$(i, j)$处以及第$i$行、第$j$列其余位置的值。当$i \neq j$时，由此得到$A_{ii} = A_{jj}$，以及关于$k \neq i$的$A_{ki} = 0$。所以$A$是对角矩阵，且对角线元素相等。
:::

::: lean prop:rng-matrix-center
:::

四元数的中心是 $\mathbb{R}$，四元数 $a + 0i + 0j + 0k$。实数与所有四元数可交换。反之，如果 $q = a + bi + cj + dk$ 与 $i$ 可交换，则 $c = d = 0$；如果它也与 $j$ 可交换，则 $b = 0$。

::: check chk:rng-subrings
1. $\{a + 2bi : a, b \in \mathbb{Z}\}$是$\mathbb{Z}[i]$的子环吗？$\{2a + bi : a, b \in \mathbb{Z}\}$呢？
2. 由$2 \times 2$个实矩阵组成、且行列式为$1$的集合，是$M_2(\mathbb{R})$的子环吗？
3. 由满足$a, b \in \mathbb{R}$的矩阵$\begin{bmatrix} a & b \\ 0 & a \end{bmatrix}$构成的集合，是$M_2(\mathbb{R})$的子环吗？它是交换的吗？
4. 证明$q = a + bi + cj + dk$与$i$可交换当且仅当$c = d = 0$。
:::
