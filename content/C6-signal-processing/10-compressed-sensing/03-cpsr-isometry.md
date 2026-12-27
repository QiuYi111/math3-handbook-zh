---
title: 几乎保持长度的矩阵
---

假设两个不同的$k$-稀疏向量$x$和$z$具有几乎相同的数值。那么在存在噪声的情况下，没有任何方法能够区分它们。它们的差是$2k$-稀疏的。因此，一个好的矩阵不应使稀疏向量变得显著更短，为方便起见，我们要求它也不应使其变得显著更长。

::: definition def:cpsr-isometry (受限的等距常数)
设$A$为一个$m \times N$矩阵且$1 \le k \le N$。矩阵$A$的**受限等距常数**$\delta_k$是最小的数$\delta \ge 0$，使得
$$ (1 - \delta) \lVert x \rVert^2 \le \lVert Ax \rVert^2 \le (1 + \delta) \lVert x \rVert^2 \quad \text{for all } k\text{-sparse } x \in \mathbb{K}^N . $$ {#eq:cpsr-isometry}
如果$\delta_k$小于上下文给出的界限，我们就说$A$满足阶数为$k$的**受限等距性质**。
:::

::: lean def:cpsr-isometry
:::

当线性映射对所有$x$都满足$\delta = 0$在@eq:cpsr-isometry中时，它是等距映射。它的零空间是$\{0\}$，所以当$m < N$时这是不可能的。条件只对稀疏的$x$提出，所以用了*受限*一词。阶数增大时，这些常数不会减小：$\delta_1 \le \delta_2 \le \dots \le \delta_N$。第一个，即$\delta_1$，比较列向量平方范数与$1$。若$\delta_{2k} < 1$，则两个不同的$k$-稀疏向量不会具有相同的观测数据（@exr:cpsr-injective）。

对于由$k$个指标组成的集合$S$，令$A_S$包含指标属于$S$的列。对于支撑集在$S$中的非零向量$x$，商$\frac{\lVert A x \rVert^2}{\lVert x \rVert^2}$是矩阵$A_S^* A_S$的瑞利商。所以它的取值范围从该矩阵的最小特征值到最大特征值（对实矩阵见@thm:rayleigh，对复矩阵见@eq:man-rayleigh-average）。因此，$\delta_k$是满足$|S| = k$的矩阵$A_S^* A_S$的特征值离$1$的最大距离。

::: example ex:cpsr-tetrahedron (一个有3行4列的矩阵)
设
$$ A = \frac{1}{\sqrt3} \begin{pmatrix} 1 & 1 & -1 & -1 \\ 1 & -1 & 1 & -1 \\ 1 & -1 & -1 & 1 \end{pmatrix} . $$
这些列是正四面体中心到各顶点的单位向量。两个不同列的乘积是$-\frac13$，因此$\delta_1 = 0$和$\mu = \frac13$。对于由$s$列组成的集合$S$，有$A_S^{\mathsf T} A_S = \frac43 I - \frac13 J$，其中$J$的所有元素都是$1$。它的特征值是：对应向量$(1, \dots, 1)$的$\frac43 - \frac s3$，以及对应与它正交的向量的$\frac43$。

对于$s = 2$，它们是$\frac23$和$\frac43$，所以是$\delta_2 = \frac13$。对于$s = 3$，它们是$\frac13$和$\frac43$，所以是$\delta_3 = \frac23$。对于$s = 4$，出现特征值$0$，因此$\delta_4 = 1$。在每一个行数少于列数的矩阵中，特征值$0$都会在$s = N$处出现，所以$\delta_N \ge 1$。
:::

在这个例子中$\delta_k = (k - 1)\mu$。一般地，这个数是一个上界。

::: proposition prop:cpsr-coherence (等距常数与相干性) {lean="none: the bound on the isometry constant needs the Gershgorin bound for the Gram matrix of the columns on a support, which Mathlib does not give in this form"}
设$A$的各列范数为$1$，并设$\mu$是满足$i \ne j$的最大$|\langle a_i, a_j \rangle|$。则$\delta_k \le (k - 1) \mu$。
:::

想法是展开 $\lVert Ax \rVert^2 = \sum_{i,j} \overline{x_i} x_j \langle a_i, a_j \rangle$。含有 $i = j$ 的项得到 $\lVert x \rVert^2$，其余项至多为 $\mu |x_i| |x_j|$。@exr:cpsr-coherence 要求证明。

根据 Welch 界（@prop:sprs-welch），当$N \ge 2m$时，相干性至少为$\frac{1}{\sqrt m}$的量级。所以该命题只能对满足$k$不超过$\sqrt m$的情形证明$\delta_{2k} < \frac13$。随机矩阵表现好得多，但要用另一种方法来证明。

## 近乎正交的像

等距变换保持内积以及长度。一个具有小等距常数的矩阵几乎保持稀疏向量的内积。

::: lemma lem:cpsr-disjoint (稀疏向量的乘积) {lean="none: the bound for products of sparse vectors needs the polarization identity with the isometry constant on the union of the supports, which has no short proof from Mathlib"}
设 $u, v \in \mathbb{K}^N$，且假设 $\operatorname{supp} u \cup \operatorname{supp} v$至多有 $t$个元素。则
$$ |\langle Au, Av \rangle - \langle u, v \rangle| \le \delta_t \lVert u \rVert \lVert v \rVert . $$ {#eq:cpsr-products}
特别地，如果$u$和$v$的支撑集不相交，分别含$r$个和$s$个元素，则$|\langle Au, Av \rangle| \le \delta_{r+s} \lVert u \rVert \lVert v \rVert$。
:::

证明将两个向量的内积用它们和与差的平方范数表示，并对两者都应用@eq:cpsr-isometry（@exr:cpsr-disjoint）。

## 实验结果说明了什么

我们无法直接按定义计算具有$256$列的矩阵的$\delta_8$，因为这样的集合$S$共有$\binom{256}{8} \approx 4.1 \cdot 10^{14}$个。随机搜索可以给出下界。@fig:cpsr-isometry展示了$A_S^{\mathsf T} A_S$在$1000$个随机集合$S$上的极端特征值。具有$64$行的矩阵与@ex:cpsr-vector中的矩阵类型相同，只是随机元素不同。它使某些$8$-稀疏向量的平方范数放大到$2.09$倍。因此，对这个矩阵有$\delta_8 \ge 1.09$。有$128$行时，搜索给出$\delta_8 \ge 0.77$。

::: figure fig:cpsr-isometry {fig=c6-cpsr-isometry width=0.85}
$A_S^{\mathsf T} A_S$的最大与最小特征值，对应于$1000$个随机集合$S$的$8$列，每列按大小排序。矩阵有$256$列和$m$行，其元素为相互独立的正态分布，方差为$\frac1m$。
:::

对于矩阵@ex:cpsr-vector，这样的搜索得到$\delta_8 \ge 1.1$，而基追踪仍从其$64$个测量值中恢复出运行向量。该性质要求不止一个良好的向量：它必须对最坏的集合$S$成立。我们将发现，这是一个可以证明的充分条件，且在它成立之前实验就已经成功了。

::: check chk:cpsr-isometry
1. 如果$A$的各列范数分别为$1$、$1$和$\frac12$，$\delta_1$是多少？
2. 设 $c > 0$。当我们将 $A$ 替换为 $cA$ 时，$A_S^* A_S$ 的特征值如何变化？零空间性质是否发生变化？
3. 矩阵$A$满足$\delta_{2k} = 0.1$，且$x$与$z$都是$k$-稀疏的，并满足$\lVert Ax - Az \rVert \le 0.01$。$\lVert x - z \rVert$最大能有多大？
:::
