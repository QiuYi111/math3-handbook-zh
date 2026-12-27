---
title: 格
---

在集合的子集之中，两个集合$S$和$T$具有一个位于两者之上的最小集合，即它们的并集，以及一个位于两者之下的最大集合，即它们的交集。在$n$的因数中，最小公倍数和最大公约数扮演这些角色。本节命名具有这种性质的偏序集，并介绍本章的四个格。

## 交与并

::: definition def:mob-lattice (格)
**格**是偏序集$L$：其中任意两个元素$s, t$都有最小上界$s \vee t$（它们的并），也有最大下界$s \wedge t$（它们的交）。
:::

::: lean def:mob-lattice
:::

由F1可知，最小上界若存在则唯一，因此$s \vee t$和$s \wedge t$定义明确。用归纳法可知，$L$的每个有限非空子集都有并和交。因此，有限格有最小元$\hat{0}$（所有元素的交）和最大元$\hat{1}$。格的每个区间仍是格，交和并都不变。

并非每一个具有$\hat{0}$和$\hat{1}$的偏序集都是格。取两个元素$a, b$位于$\hat{0}$之上，两个元素$c, d$分别覆盖$a$和$b$，且$\hat{1}$位于$c$和$d$之上。则$a$和$b$有两个上界$c$和$d$，这两个上界不可比，因此$a \vee b$不存在。

## 四种格

集合$S$的所有子集按包含关系排序，构成**布尔格**$B_S$，其中$T \vee U = T \cup U$，$T \wedge U = T \cap U$。记$B_n$为$B_{[n]}$。它有$2^n$个元素，秩为$n$。@fig:mob-boolean画出了$B_4$。

::: figure fig:mob-boolean {fig=d2-mob-boolean width=0.75}
由$\{1, 2, 3, 4\}$的子集构成的布尔格$B_4$，最下面是空集。各行依次是大小为0到4的集合，元素个数为$1, 4, 6, 4, 1$。区间$[\{1\}, \{1, 2, 3\}]$已着色。它是一个正方形，与$B_2$同构。
:::

正整数$n$的所有因数按整除关系排序，构成**因数格**$D_n$，其中$a \vee b = \operatorname{lcm}(a, b)$，$a \wedge b = \gcd(a, b)$。由@ex:mob-divisors-product可知，它是链的乘积，$n$的每个素因子对应一条链。@fig:mob-divisor画出了$D_{60}$，标出$60 = 2^2 \cdot 3 \cdot 5$，形状是盒子$C_2 \times C_1 \times C_1$。

::: figure fig:mob-divisor {fig=d2-mob-divisor width=0.7}
因数格$D_{60}$，画成盒子。乘以2、乘以3和乘以5的边各有自己的颜色，分别指向三个方向。12个因数位于两个叠放的方块的顶点上。
:::

$\mathbb{F}_p^n$的子空间按包含关系排列，构成格$L_n(p)$，包含$U \vee W = U + W$和$U \wedge W = U \cap W$。其秩函数是维数，由@thm:qan-subspace-count可知，它有$\binom{n}{k}_p$个秩为$k$的元素。@fig:mob-subspace绘制了$L_3(2)$，其中包含第4章芬诺平面的7条直线和7个平面。

::: figure fig:mob-subspace {fig=d2-mob-subspace width=1.0}
$\mathbb{F}_2^3$的子空间格$L_3(2)$。每条直线用它唯一的非零向量来命名，每个平面用它所含的三个非零向量来命名。平面$\{001, 010, 011\}$和它包含的三条直线用彩色标出。每条直线恰好落在 3 个平面里，每个平面恰好含有 3 条直线。
:::

第四个格是@fig:mob-opening中的格。

::: definition def:mob-partition-lattice (划分格)
设$\sigma$和$\tau$是$[n]$的集合划分。如果$\sigma$的每个块都包含在$\tau$的某个块中，则称$\sigma$细化$\tau$，记作$\sigma \le \tau$。$[n]$的集合划分按细化关系排序，构成**划分格**$\Pi_n$。
:::

::: lean def:mob-partition-lattice
:::

细化是一个偏序。$\Pi_n$的最小元$\hat{0}$是把$n$分成单元素块的划分，最大元$\hat{1}$是只有一个块的划分。交$\sigma \wedge \tau$的块是$\sigma$的块与$\tau$的块的所有非空交集。并$\sigma \vee \tau$把$i$和$j$放在同一个块中，条件是存在序列$i = i_0, i_1, \dots, i_m = j$，使每两个相邻项都在$\sigma$或$\tau$的同一个块中。因此$\Pi_n$是格。它的元素个数是D1中的贝尔数。它是分次格，分成$k$个块的划分的秩为$n - k$。秩为$n - k$的元素有$S(n, k)$个。

$\Pi_n$的区间是较小的划分格的乘积，这一事实用于@sec:mob-computing中的计算。

::: proposition prop:mob-partition-intervals (划分格中的区间) {lean="none: lattice isomorphisms of `Finpartition`, long"}
设$\sigma \le \tau$在$\Pi_n$中，$T_1, \dots, T_m$是$\tau$的块，其中包含$\sigma$的$c_1, \dots, c_m$个块。则$[\sigma, \tau]$与$\Pi_{c_1} \times \dots \times \Pi_{c_m}$同构。特别地，$[\sigma, \hat{1}]$与$\Pi_k$同构，其中$k$是$\sigma$的块数。
:::

::: proof
先设$\tau = \hat{1}$。划分$\pi \ge \sigma$的每个块都是$\sigma$的若干个块的并，因此它是$\sigma$的$k$个块所成集合的集合划分。从$[\sigma, \hat{1}]$到这个$k$元集合的划分的映射是双射，并且两个方向都保持细化序。所以$[\sigma, \hat{1}] \cong \Pi_k$。

一般地，划分$\pi$满足$\sigma \le \pi \le \tau$，它把$\tau$的每个块$T_j$分成若干块，这些块是$\sigma$的若干块的并。因此$\pi$是一个由划分组成的元组：对每个$j$，$c_j$个块对应的划分是$\sigma$在$T_j$中的块划分。每个这样的元组恰好对应一个$\pi$。序在两个方向上都保持。
:::

## 分配格

集合的交和并满足规律$S \cap (T \cup U) = (S \cap T) \cup (S \cap U)$。如果对所有$s, t, u$都有$s \wedge (t \vee u) = (s \wedge t) \vee (s \wedge u)$，则称格是[分配的]{.idx}。布尔格是分配格。因数格也是分配格，因为$\gcd(a, \operatorname{lcm}(b, c)) = \operatorname{lcm}(\gcd(a, b), \gcd(a, c))$对每个素数分别成立。另外两种格不是。在$L_2(p)$中取三条不同的直线$U, W, Z$。则$U \cap (W + Z) = U$，但$(U \cap W) + (U \cap Z) = \{\mathbf{0}\}$。在$\Pi_3$中，含有一对元素的三个划分也以同样方式不满足分配律。以后讲偏序集和格的某一卷会研究分配格，并证明每个有限分配格都是某个偏序集的向下封闭子集所成的格。

::: check chk:mob-lattices
1. 计算$12 \vee 18$和$12 \wedge 18$在$D_{36}$中的值，求出区间$[2, 36]$的元素。
2. 在$\Pi_4$中计算$\{1, 2\} \{3, 4\}$与$\{1, 3\} \{2\} \{4\}$的交与并。
3. 设$\sigma = \{1, 2\} \{3\} \{4, 5, 6\}$在$\Pi_6$中。满足$\tau \ge \sigma$的划分有多少个？
:::
