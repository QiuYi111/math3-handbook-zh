---
title: 下界
---

@thm:dsc-random说明，任意由$n$个点上的$n$个集合构成的系统，都存在一个偏差至多为$\sqrt{2 n \ln(2n)}$的着色。要判断这个上界的优劣，我们需要偏差较大的系统。本节给出两类这样的系统：Hadamard 矩阵的集合系统，以及随机集合系统。两类系统的偏差都是$\sqrt{n}$阶的。

## 哈达玛矩阵

::: definition def:dsc-hadamard (哈达玛矩阵)
设$n \ge 1$。阶为$n$的**哈达玛矩阵**是一个$n \times n$矩阵$H$，其元素属于$\{-1, 1\}$，且满足$H^{\mathsf T} H = n I$。
:::

::: lean def:dsc-hadamard
:::

这个条件说明，$H$中任意两列在恰好一半的元素上相同。矩阵$Q = H/\sqrt{n}$满足$Q^{\mathsf T} Q = I$，因此是正交矩阵（@def:orthogonal-matrix）。由@prop:orthogonal-matrix还可得$H H^{\mathsf T} = n I$，并且
$$ \lVert H x \rVert^2 = n \lVert x \rVert^2 \quad \text{for every } x \in \mathbb{R}^n . $$ {#eq:dsc-hadamard-norm}
用A1的话说，对称矩阵$H^{\mathsf T} H = n I$只有一个特征值$n$，并且对任意$x \ne 0$，它的瑞利商（@def:rayleigh-quotient）都是$n$。如果把$H$的某一行乘以$-1$，乘积$H^{\mathsf T} H$不变。因此，每个哈达玛矩阵都能得到第一列全为1的哈达玛矩阵。

Sylvester 矩阵为$H_1 = (1)$；对每个阶数$k$为2的幂的情况，
$$ H_{2k} = \begin{pmatrix} H_k & H_k \\ H_k & -H_k \end{pmatrix} . $$
乘积$H_{2k}^{\mathsf T} H_{2k}$的对角线上是分块$2 H_k^{\mathsf T} H_k = 2k I$，非对角线上是分块$H_k^{\mathsf T} H_k - H_k^{\mathsf T} H_k = 0$。因此$H_{2k}$是哈达玛矩阵，且它的第一列全是1。对于$n \ge 2$，哈达玛矩阵的前两列恰好有$n/2$个位置相同，因此$n$是偶数。对于$n \ge 3$，数一数前三列都相同的行数可知，4整除$n$。哈达玛猜想是说，每个4的倍数都存在一个哈达玛矩阵；这个问题至今没有解决。

::: theorem thm:dsc-hadamard-lower (哈达玛集) {lean="none: a linear algebra argument with the Hadamard matrix; the proof is long"}
设$H$为阶数为$n$的哈达玛矩阵，其第一列为全1，且$S_i = \{j : H_{ij} = 1\}$对$i = 1, \dots, n$成立。则关于$[n]$的系统$\mathcal{S} = (S_1, \dots, S_n)$有$\operatorname{disc}(\mathcal{S}) \ge \sqrt{n}/2$。
:::

::: proof
对于$n = 1$，该系统只包含一个集合$\{1\}$，其偏差为$1 \ge 1/2$。令$n \ge 2$，于是$n$是偶数。令$A$为只取0和1的$n \times n$矩阵，并约定$A_{ij} = 1$当且仅当$j \in S_i$。则$A = (H + J)/2$，其中$J$是全1矩阵。令$x \in \{-1, 1\}^n$为一种染色，令$\mathbf{1}$为全1向量，并令$s = \sum_j x_j$。则$(A x)_i = \chi(S_i)$，且$J x = s \mathbf{1}$，所以
$$ 2 A x = H x + s \mathbf{1} . $$
$H$的各列之和组成向量$H^{\mathsf T} \mathbf{1}$。$H$的第一列是$\mathbf{1}$，所以这列的和为$n$；其余各列都与它正交。因此$H^{\mathsf T} \mathbf{1} = n e_1$，且$(H x) \cdot \mathbf{1} = x \cdot H^{\mathsf T} \mathbf{1} = n x_1$。取@eq:dsc-hadamard-norm和$\lVert x \rVert^2 = n$，则
$$ \lVert 2 A x \rVert^2 = \lVert H x \rVert^2 + 2 s \, (H x) \cdot \mathbf{1} + s^2 n = n^2 + n \bigl( (s + x_1)^2 - 1 \bigr) . $$ {#eq:dsc-hadamard-sum}
数$s$是$n$个奇数之和，而$n$是偶数，所以$s$是偶数、倒数第二项$s + x_1$是奇数。因此$(s + x_1)^2 \ge 1$，且$\lVert 2 A x \rVert^2 \ge n^2$。$n$个平方数$(2 (A x)_i)^2$中最大的一个不小于它们的平均数，而这个平均数至少为$n$。所以存在某个集合满足$\lvert \chi(S_i) \rvert \ge \sqrt{n}/2$。
:::

奇偶性这一步得到$\sqrt{n}/2$。如果不用这一步，由@eq:dsc-hadamard-sum只能得到至少$n^2 - n$，以及上界$\sqrt{n - 1}/2$；后者至少为$(\sqrt{n} - 1)/2$（@exr:dsc-hadamard-weak）。

::: example ex:dsc-sylvester-16 (16阶西尔维斯特矩阵)
对于$H_{16}$，该定理给出$\operatorname{disc}(\mathcal{S}) \ge 2$。在全部$2^{16}$种染色中逐一搜索，可以找到一种染色，使每组和都等于$-2$或$2$，如@fig:dsc-hadamard所示。所以偏差恰好是2，这里的下界可以达到。
:::

::: figure fig:dsc-hadamard {fig=d4-dsc-hadamard width=1}
西尔维斯特矩阵$H_{16}$，其中满足$H_{ij} = 1$的格子涂了阴影。第一组有16个点，其余15组各有8个点。列上方的正负号是对全部$2^{16}$种染色进行搜索时找到的第一个最佳染色；右侧的数是这种染色下各组之和。每个和都是$-2$或$2$。
:::

## 随机集合

大多数由$n$个集合组成的系统，偏差也是$\sqrt{n}$的量级。证明需要用到二项分布最大概率的上界。

::: lemma lem:dsc-central (二项分布的最大概率) {lean="none: Mathlib has no upper bound of the central binomial coefficient by `2^n/√n`; the proof is long"}
设$n \ge 1$。则对每个$k$都有$\binom{n}{k} 2^{-n} < 1/\sqrt{n}$。
:::

::: proof
对于$n = 1$，最大值是$1/2 < 1$。设$m \ge 1$和$P_m = \binom{2m}{m} 4^{-m}$。则$P_m = \prod_{k=1}^{m} (2k - 1)/(2k)$。由于$(2k - 1)(2k + 1) < (2k)^2$，每个因子都满足$(2k - 1)^2/(2k)^2 < (2k - 1)/(2k + 1)$。这些上界相乘时中间项相互抵消，所以
$$ P_m^2 < \prod_{k=1}^{m} \frac{2k - 1}{2k + 1} = \frac{1}{2m + 1} . $$
对于$n = 2m$，数$\binom{n}{k} 2^{-n}$中最大的是$P_m < 1/\sqrt{n + 1}$。对于$n = 2m + 1$，最大的是$\binom{2m+1}{m} 2^{-2m-1} = P_m (2m + 1)/(2m + 2)$。它小于$\sqrt{2m + 1}/(2m + 2) < 1/\sqrt{2m + 1}$。
:::

::: proposition prop:dsc-random-lower (随机集合) {lean="none: rests on lem:dsc-central and a union bound over colorings"}
设$n \ge 64$，且设$S_1, \dots, S_n$是$[n]$的独立均匀随机子集。则
$$ \mathbb{P} \left( \operatorname{disc}(\mathcal{S}) \le \frac{\sqrt{n}}{8} \right) \le \left( \frac{3}{4} \right)^n . $$
:::

::: proof
固定一种染色$\chi$，设$P$和$N$分别是颜色为$+1$和$-1$的点的集合。令$S$为$[n]$的均匀随机子集，则每个点都以概率$1/2$独立地属于$S$。则
$$ \chi(S) = \lvert S \cap P \rvert + \bigl( \lvert N \rvert - \lvert S \cap N \rvert \bigr) - \lvert N \rvert . $$
前两项合计的是$P$中落在$S$里的点数，以及$N$中落在$S$外的点数。这$n$个点各自被计入的概率都是$1/2$，且相互独立。所以$\chi(S) + \lvert N \rvert$服从参数为$n$和$1/2$的二项分布。由@lem:dsc-central可知，$\chi(S)$的每个取值概率都小于$1/\sqrt{n}$。令$t = \sqrt{n}/8$。区间$[-t, t]$最多包含$2t + 1$个整数，所以
$$ \mathbb{P}(\lvert \chi(S) \rvert \le t) < \frac{2t + 1}{\sqrt{n}} = \frac{1}{4} + \frac{1}{\sqrt{n}} \le \frac{3}{8} , $$
最后一步用了$\sqrt{n} \ge 8$。这些集合相互独立，所以全部$n$个集合都满足$\lvert \chi(S_i) \rvert \le t$的概率小于$(3/8)^n$。事件$\operatorname{disc}(\mathcal{S}) \le t$表示存在一种具有这一性质的染色。对全部$2^n$种染色用并集界估计，该事件的概率小于$2^n (3/8)^n = (3/4)^n$。
:::

上界$\sqrt{2 n \ln(2n)}$（来自@thm:dsc-random）与这些下界相差一个$\sqrt{\ln n}$量级的因子。@sec:dsc-spencer消去了这个因子。

::: check chk:dsc-hadamard
1. 写出西尔维斯特矩阵$H_4$的四个集合，并验证第一组有4个点，其余各组有2个点。
2. @thm:dsc-hadamard-lower的证明在哪里用到了$H$的第一列全为1？
3. 对于$n = 100$，计算@prop:dsc-random-lower中的界$(3/4)^n$。这对随机系统说明了什么？
:::
