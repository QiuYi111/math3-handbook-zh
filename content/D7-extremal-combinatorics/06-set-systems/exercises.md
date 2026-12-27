---
title: 练习
---

::: exercise exr:sset-two-sizes {level=1}
考虑 $[4]$ 的子集组成的斯珀纳族，其成员恰好有两种不同的大小。证明成员数的最大值为4。这个值在哪几对大小下达到？
:::

::: exercise exr:sset-chains-by-hand {level=1}
1. $\mathcal{P}([3])$有多少个对称链分解？列出它们。
2. 一个$n = 5$的对称链分解中，每种长度的链各有多少条？验证这些长度之和为32。
3. 使用@eq:sset-two-chains求出从$\{5\}$开始的$n = 5$的链。
:::

::: exercise exr:sset-ten-triples {level=1}
1. 不看书，按 colex 顺序写出前十个三元组。它们在二进制中表示哪些数？
2. 若$\{1, 2, 3\}$的位置是1，$\{2, 4, 7\}$在所有三元组中处于什么位置？
3. 哪一个三元组的位置是50？
:::

::: exercise exr:sset-cascade-hundred {level=1}
将100写成$k = 4$的级联形式。100个4元集合的最小影子大小是多少？在 colex 顺序中，位置为101的是哪个4元集合？
:::

::: exercise exr:sset-lym-equality {level=2}
设$\mathcal{F}$是$[n]$的子集组成的 Sperner 族，且在@eq:sset-lym中取等号。证明$\mathcal{F}$恰好是一个完整层$\binom{[n]}{k}$。

*提示。* 设$k$为成员的最大大小。对大小$k$和$k - 1$，使用@thm:sset-sperner的证明中的交换论证。
:::

::: exercise exr:sset-divisors {level=2}
一个正整数$N$的约数集合称为“自由”的，当且仅当其中没有一个约数能整除另一个约数。

1. 设$N$是$n$个不同质数的乘积。自由集的最大大小是多少？
2. 设$N = 360 = 2^3 \cdot 3^2 \cdot 5$。将$N$的24个因数分成6条链，每条链中每个数整除下一个数。推出自由集的最大大小，并找出一个自由集。
:::

::: exercise exr:sset-half {level=2}
设$k \ge 1$，$n = 2k$。证明在$[2k]$中恰好有$2^{\binom{2k-1}{k-1}}$个由$k$元集合组成的相交族，其大小为最大值$\binom{2k-1}{k-1}$。其中有多少个是星形族？将答案与@sec:sset-computing中的表格比较。
:::

::: exercise exr:sset-any-size {level=2}
设$\mathcal{F}$是$[n]$的子集组成的相交族，子集大小不限，且$n \ge 1$。

1. 证明 $\lvert \mathcal{F} \rvert \le 2^{n-1}$。
2. 假设不能再向$\mathcal{F}$添加其他$[n]$的子集。证明$\lvert \mathcal{F} \rvert = 2^{n-1}$。
3. 为何第二部分的陈述对$k$元集合组成的族不成立？使用$n = 5$和$k = 2$。
:::

::: exercise exr:sset-two-families {level=2}
设$\mathcal{A}$和$\mathcal{B}$是$[n]$的两个子集族，使得对所有$A \in \mathcal{A}$和$B \in \mathcal{B}$都有$A \cap B \ne \emptyset$。

1. 证明 $\lvert \mathcal{A} \rvert + \lvert \mathcal{B} \rvert \le 2^n$，并推导出 $\lvert \mathcal{A} \rvert \cdot \lvert \mathcal{B} \rvert \le 4^{n-1}$。
2. 现在设两个族的每个成员大小都是$k$，且$n \ge 2k$，$k \ge 1$。证明较小的族至多有$\binom{n-1}{k-1}$个成员。

*第二部分的提示。* 参照@sec:sset-kruskal-katona末尾@thm:sset-ekr的第二个证明。
:::

::: exercise exr:sset-seven-pairs {level=2}
设$k = 2$。由二元集合组成的族是一个图，其影子是所有与边相连的顶点组成的集合。

1. 7个二元集合的最小影子是什么？与$\partial_2(7)$比较。
2. 在同构意义下，有多少个具有7条边的图达到这个最小值？
3. 一个有7条边的图最多有多少个三角形？对三元组使用@thm:sset-kruskal-katona。
:::

::: exercise exr:sset-cube-equality {level=2}
设$\mathcal{A}$是$n$-立方体的一个非空顶点集，且在@eq:sset-edges中取等号。证明$\mathcal{A}$是某个子立方体的顶点集：存在集合$B \subseteq C \subseteq [n]$满足$\mathcal{A} = \{A : B \subseteq A \subseteq C\}$。

*提示。* 对哪些$b$，$g(b) = 0$在@eq:sset-entropy中成立？对立方体的$n$个方向逐一判断。
:::

::: exercise exr:sset-shatters-nothing {level=2}
1. 哪些$[n]$的子集族不能打碎任何大小为1的集合？
2. 在一条直线上取$n$个不同的点。用闭区间能切出这些点的多少个不同子集？空集也计入。证明任何3个点的集合都不会被打碎，并将这个数目与@eq:sset-sauer比较。
:::

::: exercise exr:sset-no-long-chain {level=3}
设$1 \le k \le n + 1$。设$\mathcal{F}$是$[n]$的子集族，其中不包含任何全不相同的$k + 1$个集合$F_0 \subset F_1 \subset \dots \subset F_k$。

1. 证明 $\sum_{F \in \mathcal{F}} \binom{n}{\lvert F \rvert}^{-1} \le k$。
2. 推出$\lvert \mathcal{F} \rvert$至多是$k$个最大的二项式系数$\binom{n}{i}$的和，其中$0 \le i \le n$取满足范围，并且这个界是最好的。
3. 设$x_1, \dots, x_n \ge 1$为实数。证明半开区间$[a, a + k)$至多包含这么多个和$\sum_{i \in S} x_i$，每个$S \subseteq [n]$计一次。
:::

::: exercise exr:sset-lovasz-steps {level=3}
设$1 \le j \le k$。对由$k$元集合组成的族$\mathcal{F}$，令$\partial^j \mathcal{F}$为所有包含于$\mathcal{F}$中某个成员的$(k-j)$元集合组成的族。

1. 设 $\lvert \mathcal{F} \rvert = \binom{x}{k}$，其中 $x \ge k$ 为实数。证明 $\lvert \partial^j \mathcal{F} \rvert \ge \binom{x}{k-j}$。
2. 设$G$是一个有$\binom{x}{2}$条边的图，其中$x \ge 2$为实数。证明：对满足$2 \le r \le x$的每个$r$，$G$至多有$\binom{x}{r}$个具有$r$个顶点的完全子图。
3. 这个图有100条边。第2部分给出的三角形数量是多少？@thm:sset-kruskal-katona给出的是多少？
:::

::: exercise exr:sset-ekr-ratio {level=3}
设 $k \ge 1$ 和 $n \ge 2k$。*克尼斯尔图* 的顶点是 $[n]$ 中的 $k$-集，若两个集合互不相交，则它们之间有边相连。其特征值为
$$ (-1)^j \binom{n-k-j}{k-j} \quad \text{for } j = 0, 1, \dots, k . $$
这一结果可以直接使用，无需证明。

1. 哪一个特征值是最小的？
2. 由比值界（@thm:gmx-ratio-bound）推出界@eq:sset-ekr。
3. 设$a_1, \dots, a_n$为和是0的实数。若$a_x$不全为0，证明$f(S) = \sum_{x \in S} a_x$是$j = 1$的特征向量。
:::

::: exercise exr:sset-complexes {level=3}
$[n]$上的一个*单纯复形*是$[n]$的子集组成的向下集$\mathcal{K}$，且包含$\emptyset$。设$f_i$是其中大小为$i$的成员个数。

1. 设$f_0 = 1$，且设$f_1, \dots, f_r$为正整数。这样的数构成的单纯复形（其中没有大小超过$r$的成员），对某个$n$存在，当且仅当对$1 \le i < r$有$\partial_{i+1}(f_{i+1}) \le f_i$。
2. 是否存在一个有5个点、9条边、7个三角形和2个4元集合的单纯复形？有5个点、9条边和8个三角形的呢？
:::

::: exercise exr:sset-kk-equality {level=4 source=mors1985}
设$k \ge 2$，且设$m \ge 1$的级联为@eq:sset-cascade。若$m$个大小为$k$的集合组成的族，其影子有$\partial_k(m)$个成员，则称这个族为*极值族*。若所有极值族只在元素名称上不同，则称$m$对$k$是*刚性的*。M. Mörs 找出了所有刚性数 [@mors1985]。本题给出部分答案。

1. 证明对所有整数$a \ge k$，$m = \binom{a}{k}$都是刚性的。
2. 证明对所有整数$a > k$，$m = \binom{a}{k} - 1$都是刚性的。
3. 设$s = 1$在$m$的级联中，且设$q = a_2 - a_1$。证明前$m + q$个集合的影子与前$m$个集合的大小相同。
4. 设 $s = 1$，且假设 $m$ 不具有第二部分中的形式。证明 $m$ 不是刚性的。
:::

::: exercise exr:sset-count-families {level=2 compute=true}
1. 编写一个程序，找出$[6]$中的三元组里所有大小最大的相交族。共有多少个？
2. 按元素名称分组：如果$[6]$的一个排列把一个族映成另一个，则两个族属于同一类型。共有多少种类型？描述族数最少的两种类型。
3. 有一种类型，每个元素恰好出现在5个三元组中。这种类型有多少个族？
:::

::: exercise exr:sset-lean-sperner {level=2 lean=true}
Mathlib 中有斯珀纳定理，形式为`IsAntichain.sperner`，适用于有限类型上的有限集族。

1. 在 Lean 中证明：一个包含 4 个元素的集合的 Sperner 家族至多有 6 个成员。
2. 在 Lean 中证明 6 可以达到。
:::

## 谈谈它

1. 向朋友解释：为什么从$\{1, 2, 3, 4\}$中最多只能选出 6 个子集，使其中任意两个都没有包含关系。只需使用四个元素的 24 种排列顺序。
2. 卡托纳的圆、卢贝尔的链和移位法都能为集合族给出上界。这些方法中，哪些还能指出哪些集合族最大？每种方法分别还需要什么？
3. 移位可能丢失信息：集合族$123, 145, 246$变成了一个星形的一部分。给出一个每次移位后都保持的性质，再给出一个可能被移位破坏的性质。
4. 小项目：在$[8]$中随机选取$m$个三元组，其中$m = 10, 20, 30, 40$，并比较其影子的大小与$\partial_3(m)$。然后依次进行移位，画出每一步之后的影子大小。
