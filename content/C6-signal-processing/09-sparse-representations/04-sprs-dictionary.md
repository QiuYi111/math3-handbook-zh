---
title: 字典、spark 与相干性
---

一段记录可以同时包含几个点击声和几个音调。无论用采样还是用傅里叶基，都无法简洁地描述它。两个基的$2m$个向量合在一起就可以。

::: definition def:sprs-dictionary (字典)
$\mathbb{K}^m$中的字典是一个矩阵$A = (a_1 \ \dots \ a_N)$，其各列范数为$1$，并且张成$\mathbb{K}^m$。若$N > m$，它就是**冗余字典**。$y \in \mathbb{K}^m$的一个表示是一个向量$x \in \mathbb{K}^N$，满足$Ax = y$。最稀疏的表示是下列问题的解
$$ \text{minimize } \lVert x \rVert_0 \quad \text{subject to} \quad Ax = y . $$ {#eq:sprs-l0}
:::

::: lean def:sprs-dictionary
:::

字典的列也叫*原子*。若$N > m$，则$A$的零空间维数为$N - m > 0$，所以每个$y$都有无穷多个表示。例如，列为$(1, 0)$、$(0, 1)$、$\frac{1}{\sqrt2}(1, 1)$时，向量$(2, 2)$有表示$(2, 2, 0)$和$(0, 0, 2\sqrt2)$等。第二个最稀疏。

用@sec:tfrq-frames的话说，字典是一个框架。它的标准对偶框架给出欧几里得范数最小的表示，但很少是稀疏的。

## 何时稀疏表示是唯一的？

同一个$y$的两个表示$x$和$z$相差零空间中的一个向量。所以问题在于：零空间中的非零向量能有多稀疏。

::: definition def:sprs-spark (火花)
设$A$为$m \times N$矩阵，且$N > m$。矩阵$A$的 **spark**（火花）是$A$中线性相关列的最小个数。换句话说，它是满足$Av = 0$的$v \ne 0$的最小$\lVert v \rVert_0$。记作$\operatorname{spark}(A)$。
:::

::: lean def:sprs-spark
:::

任何$m + 1$列都是相关的，因此$\operatorname{spark}(A) \le m + 1$。如果没有任何一列是$0$，那么$\operatorname{spark}(A) \ge 2$，其值在两列平行时恰好为$2$。根据定义计算需要检验所有列组，而这样的组合数量太多。下一个数值只需考虑成对的乘积即可。

::: definition def:sprs-coherence (互相干性)
字典$A$的**互相干性**为
$$ \mu(A) = \max_{i \ne j} |\langle a_i, a_j \rangle| . $$ {#eq:sprs-coherence}
:::

::: lean def:sprs-coherence
:::

字典固定时，记作$\mu$。由柯西–施瓦茨不等式（@thm:cip-cauchy-schwarz），有$0 \le \mu \le 1$。当$N > m$时，有$\mu > 0$，因为$\mathbb{K}^m$中至多有$m$个正交向量。所有两两内积是$A^* A$的元素，所以计算$\mu$约需$mN^2$次运算。三列的例子中，$\operatorname{spark}(A) = 3$，$\mu = \frac{1}{\sqrt2}$。

::: lemma lem:sprs-null-vector (零空间的向量分布广泛)
设$A$为字典，互相干性为$\mu$，并设$Av = 0$。则对每个$i$，
$$ |v_i| \le \frac{\mu}{1 + \mu} \, \lVert v \rVert_1 . $$ {#eq:sprs-null-vector}
:::

::: proof
因为 $\langle a_i, a_i \rangle = 1$，
$$ 0 = \langle a_i, Av \rangle = v_i + \sum_{j \ne i} \langle a_i, a_j \rangle v_j . $$
所以 $|v_i| \le \mu \sum_{j \ne i} |v_j| = \mu (\lVert v \rVert_1 - |v_i|)$。解这个方程求 $|v_i|$。
:::

::: lean lem:sprs-null-vector
:::

::: theorem thm:sprs-uniqueness (稀疏表示的唯一性)
设$A$为冗余字典，互相干性为$\mu$。

1. 若$\lVert x \rVert_0 < \frac12 \operatorname{spark}(A)$且$y = Ax$，则$y$的其他任一表示$z$都满足$\lVert z \rVert_0 > \lVert x \rVert_0$。
2. 若$2k \ge \operatorname{spark}(A)$，则存在两个不同的$k$-稀疏向量，它们在$A$下的像相同。
3. $\operatorname{spark}(A) \ge 1 + \frac1\mu$.

所以，非零项少于$\frac12 \big( 1 + \frac1\mu \big)$个的表示是唯一的最稀疏表示。
:::

::: proof
第 1 部分：设$Az = Ax$，$z \ne x$。则$z - x$是零空间中的非零向量，所以
$$ \operatorname{spark}(A) \le \lVert z - x \rVert_0 \le \lVert z \rVert_0 + \lVert x \rVert_0 < \lVert z \rVert_0 + \tfrac12 \operatorname{spark}(A) . $$
因此 $\lVert z \rVert_0 > \frac12 \operatorname{spark}(A) > \lVert x \rVert_0$。

第 2 部分：设$Av = 0$，且$v \ne 0$，$\lVert v \rVert_0 = \operatorname{spark}(A) \le 2k$。把$v$的支撑分成两个不相交的集合，每个至多有$k$个元素。令$v = x - z$，其中$x$和$z$分别支撑在这两个集合上。则$x \ne z$，$Ax = Az$。

第 3 部分：设$v \ne 0$，$Av = 0$，并令$s = \lVert v \rVert_0 = \operatorname{spark}(A)$。在支撑的$s$个指标上对@eq:sprs-null-vector求和：$\lVert v \rVert_1 \le \frac{s \mu}{1 + \mu} \lVert v \rVert_1$。所以$s \ge \frac{1 + \mu}{\mu}$。最后一条结论由第 1 部分和第 3 部分推出。
:::

::: lean thm:sprs-uniqueness
:::

当$N = m$时，字典的列构成一组基。此时每个表示都唯一，所以最后一条结论对$\mu > 0$也成立。

互相干性能有多小？很多单位向量不可能两两近似正交。

::: proposition prop:sprs-welch (Welch 界) {lean="none: the Welch bound needs the trace and the Frobenius norm of the Gram matrix of a dictionary with a Cauchy-Schwarz bound for its eigenvalues, which has no short proof from Mathlib"}
在$\mathbb{K}^m$中有$N \ge 2$列的字典满足 **Welch 界**（威尔斯界）。
$$ \mu(A) \ge \sqrt{\frac{N - m}{m (N - 1)}} . $$ {#eq:sprs-welch}
:::

思路是用两种方法计算矩阵$G = A^*A$的$G^2$的迹。由其元素得至多$N + N(N - 1)\mu^2$。该矩阵至多有$m$个非零特征值，特征值之和为$N$，由此得至少$\frac{N^2}{m}$。详情见@exr:sprs-welch。

这个界可以达到（@exr:sprs-three-vectors）。当$m = 64$、$N = 128$时，它为$\sqrt{\frac{1}{127}} = 0.0887$。

::: example ex:sprs-spikes-cosines (尖峰与余弦)
设列向量为$\mathbb{R}^m$中的单位向量$e_0, \dots, e_{m-1}$，以及向量
$$ c_k(n) = \sqrt{\tfrac2m} \cos\!\Big( \frac{\pi k (n + \frac12)}{m} \Big) \quad (1 \le k < m) , \qquad c_0(n) = \tfrac{1}{\sqrt m} . $$ {#eq:sprs-cosines}
向量$c_k$构成$\mathbb{R}^m$的标准正交基，也就是@sec:imgp-jpeg用于图像处理的余弦基。设$m$是 2 的幂$2$，即 2 的某次幂。则内积的最大值为$\mu = \sqrt{\frac2m} \cos \frac{\pi}{2m}$，在$n = 0$、$k = 1$等处取得。@fig:sprs-coherence中画的是$m = 16$，其中$\mu = 0.35185$。

当$m = 64$时，$\mu = 0.17672$，$\frac12 (1 + \frac1\mu) = 3.33$。所以非零项至多$3$个的表示是唯一的最稀疏表示。
:::

::: figure fig:sprs-coherence {fig=c6-sprs-coherence width=0.62}
$|\langle e_n, c_k \rangle|$的大小，即$\mathbb{R}^{16}$中尖峰和余弦之间的内积。单元格颜色深表示内积大。没有内积超过$0.352$。
:::

::: check chk:sprs-dictionary
1. 一个字典包含$a$和$-a$。它的互相干性和 spark 各是多少？
2. 为什么 spd���为$m + 1$时，@eq:sprs-l0的解仍不唯一？
3. 一个字典有$\mu = 0.1$。当$k$不超过多少时，@thm:sprs-uniqueness保证解唯一？
4. $\mathbb{R}^{10}$中能否有字典，它有$100$列，并且$\mu = 0.2$？
:::
