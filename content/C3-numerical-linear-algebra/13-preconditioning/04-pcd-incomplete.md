---
title: 不完全因子分解
---

第8章精确分解了一个稀疏矩阵，并用好的排序来抑制填充。不完全分解则放弃精确性。它在指定的模式上计算$L$和$U$，并丢弃落在模式之外的所有元素。得到的$M = L U$便于应用，并且在$A$较大的地方接近$A$。

## 在给定模式上的因子分解

::: definition def:pcd-ilu0 (在给定模式上的不完全LU分解)
设$\mathcal{S}$是包含对角线的位置$(i, j)$的集合。**不完全LU分解**（在模式$\mathcal{S}$上对$A$进行）是指：单位下三角矩阵$L$和上三角矩阵$U$，满足对$(i, j) \notin \mathcal{S}$有$l_{ij} = u_{ij} = 0$，且对$(i, j) \in \mathcal{S}$有$(L U)_{ij} = a_{ij}$。若$\mathcal{S}$取为$A$的模式并加上对角线，则称为ILU(0)。
:::

所以$A = L U - R$，其中余项$R$在$\mathcal{S}$上为零。当$A$和$\mathcal{S}$对称，且存在对角线$D$为正的$U$的因子分解时，由唯一性得$U = D L^{\mathsf T}$，且$M = (L D^{1/2})(L D^{1/2})^{\mathsf T}$。这就是**不完全Cholesky分解**；对$A$的模式，记作IC(0)。它只存储不超过$A$的内容，用$M$求解只需一次前代和一次回代。

这些因子来自高斯消元，但跳过$\mathcal{S}$之外的每次更新。下面的行形式，采用IKJ顺序，先完成$L$和$U$的第$i$行，再开始第$i + 1$行。

::: algorithm alg:pcd-ic0 (IKJ顺序下的IC(0)和ILU(0))
1. 对于$i = 2, \dots, n$
2. | 对$k = 1, \dots, i - 1$满足$(i, k) \in \mathcal{S}$的，按递增顺序
3. | | $a_{ik} \leftarrow a_{ik} / a_{kk}$
4. | | 对$j = k + 1, \dots, n$满足$(i, j) \in \mathcal{S}$的：$\ a_{ij} \leftarrow a_{ij} - a_{ik} a_{kj}$
5. $L$是严格下三角部分且主对角线为1，$U$是上三角部分。
:::

第4行中的每次更新减去$(L U)_{ij}$的一个项$l_{ik} u_{kj}$，且凡满足$(i, j) \in \mathcal{S}$和$u_{kj} \ne 0$的项都会被减去。因此在$\mathcal{S}$上有$(L U)_{ij} = a_{ij}$。在模型问题中，$\mathcal{S}$有五条对角线，IC(0) 给出@fig:pcd-opening的计数。

Gustafsson的修正不完全Cholesky分解不会丢弃被跳过的更新 [@gustafsson1978]。

::: algorithm alg:pcd-mic (修正不完全Cholesky分解)
1. 与@alg:pcd-ic0相同，但第4行遍历所有满足$j > k$和$u_{kj} \ne 0$的项
2. | 若 $(i, j) \in \mathcal{S}$: $\ a_{ij} \leftarrow a_{ij} - a_{ik} a_{kj}$
3. | 否则：$\ a_{ii} \leftarrow a_{ii} - a_{ik} a_{kj}$
:::

现在每个被丢弃的元素都加到它所在行的对角线上，所以$R$的每行元素之和为零，且对全1向量$e$有$L U e = A e$。这就是**修正不完全Cholesky分解**，简称MIC。使CG变慢的光滑特征向量在少数相邻点上几乎不变，因此对常数精确的因子能很好地处理它们。

## M-矩阵的存在性

对于一般的对称正定矩阵，主元可能是负数。例如
$$ A = \begin{pmatrix} 3 & -2 & 0 & 2 \\ -2 & 3 & -2 & 0 \\ 0 & -2 & 3 & -2 \\ 2 & 0 & -2 & 3 \end{pmatrix} , $$ {#eq:pcd-breakdown}
其特征值为$3 \pm 2 \sqrt{2} > 0$。IC(0)在位置$(2, 4)$和$(4, 2)$处丢弃填充元素$4/3$，其主元为$3$、$5/3$、$3/5$和$-5$。所以$M = L U$不是正定的，IC(0)的平方根失效。Meijerink和van der Vorst找到了不会发生这种情况的一类矩阵 [@meijerink1977]。

::: theorem thm:pcd-meijerink (梅杰林克与范德沃斯特)
设$A$为M-矩阵（@def:cit-m-matrix），并设$\mathcal{S}$包含对角线。则$A$在$\mathcal{S}$上的不完全LU分解存在，其主元$u_{kk}$为正，且$L$和$U$都是M-矩阵。此外，$A = L U - R$且$R \ge 0$构成正则分裂，所以$\rho((L U)^{-1} R) < 1$。若$A$对称且$\mathcal{S}$对称，则$\mathcal{S}$上的IC存在。
:::

::: proof
关于Z-矩阵的两个事实来自@thm:cit-m-matrix的各种形式。第一，若Z-矩阵$B \ge S$满足$S$是M-矩阵，则它是M-矩阵。事实上，取$x > 0$满足$S x > 0$（形式3），则$B x \ge S x > 0$。第二，M-矩阵的Schur补是M-矩阵。写成$S = \begin{pmatrix} a & u^{\mathsf T} \\ v & C \end{pmatrix}$，其中$a > 0$且$u, v \le 0$。$C - v u^{\mathsf T} / a$的非对角元素至多等于$C$的非对角元素，所以它是Z-矩阵。它的逆是$S^{-1} \ge 0$的尾块，因此由形式2可知它是M-矩阵。

现在逐列消去，得到与@alg:pcd-ic0相同的因子，因为$(i, j)$要到步骤$\min(i, j)$才会用到。设$S_1 = A$。在第$k$步，当前的Schur补$S_k$是M-矩阵。把其第一行和第一列中位置在$\mathcal{S}$之外的元素置为零。这些是非对角元素，且都不大于零，所以结果满足$\tilde{S}_k = S_k + R_k$和$R_k \ge 0$。由第一个事实，$\tilde{S}_k$是M-矩阵，因此其对角元素为正。它的第一行是$U$的第$k$行，主元为$u_{kk} > 0$。它的第一列除以$u_{kk}$得到$L$的第$k$列。两者在非对角位置都不大于零。于是$S_{k + 1}$是$\tilde{S}_k$的Schur补，由第二个事实可知它是M-矩阵。

所以$L U = A + R$，其中$R \ge 0$收集了$R_k$。对角元素为正的三角Z-矩阵可以写成$D(I - N)$，其中$N \ge 0$是幂零的，且其逆$(I + N + \dots + N^{n - 1}) D^{-1}$非负。所以$L^{-1}, U^{-1} \ge 0$和$(L U)^{-1} \ge 0$。分裂$A = L U - R$是正则的，且$A^{-1} \ge 0$，所以由@thm:cit-regular-splitting得$\rho((L U)^{-1} R) < 1$。在对称情形下，$U = D L^{\mathsf T}$且$D > 0$。
:::

5点矩阵是M-矩阵（@prop:cit-five-point-m），所以IC(0)以及它的所有不完全因子分解都存在。矩阵@eq:pcd-breakdown的正元素为$a_{14} = a_{41} = 2$，所以它不是Z-矩阵。

## 填充层次与丢弃容差

更大的模式能以更高的代价得到更好的$M$。扩展$\mathcal{S}$的经典方法是计算每个填充元素的间接程度。

::: definition def:pcd-ilu-level (填充层次)
**填充层次** $\operatorname{lev}_{ij}$ 定义如下。给$A$的每个非零元素和每个对角元素赋层次0，其他位置赋层次$\infty$。当消元用$a_{ik} a_{kj}$更新$a_{ij}$时，令$\operatorname{lev}_{ij} \leftarrow \min(\operatorname{lev}_{ij}, \operatorname{lev}_{ik} + \operatorname{lev}_{kj} + 1)$。ILU($p$)保留层次不超过$p$的位置。
:::

层次是一种图距离。由两个$A$中的元素生成的填充元素，层次为1。一般地，$\operatorname{lev}_{ij}$是从$i$到$j$的填充路径（按@thm:spm-fill-path的意义）上内部顶点的最少个数。所以ILU($p$)保留内部顶点不超过$p$个的填充路径，而ILU($\infty$)就是精确LU分解。@fig:pcd-ilu-pattern给出了$8 \times 8$网格的因子。采用单位对角线时，$L$在层次0、1和2下分别有176、225和267个非零元素，而精确因子有519个。层次0就是$A$的下三角部分。

::: figure fig:pcd-ilu-pattern {fig=c3-pcd-ilu-pattern width=0.95}
$8 \times 8$网格上5点矩阵的$L + U$模式，$n = 64$：ILU(0)、ILU(1)、ILU(2)和精确因子。$L$分别有176、225、267和519个非零元素。层次1和2各向$L$添加一条对角线，偏移量分别为7和6，并向$U$添加其镜像。
:::

层次只看模式，不看元素的大小。对于远离对角占优的矩阵，小的元素可能被保留，而大的元素可能被丢弃。阈值法ILUT按大小丢弃 [@saad2003]。

::: algorithm alg:pcd-ilu (ILU(0)、ILU($p$)和ILUT)
1. 对$i = 1, \dots, n$：$\ w \leftarrow$取$A$的第$i$行，并令$\tau_i \leftarrow \tau \lVert a_i \rVert_2$用于ILUT
2. | 对每个满足$w_k \ne 0$的$k < i$，按递增顺序
3. | | $w_k \leftarrow w_k / u_{kk}$；对ILUT，若$\lvert w_k \rvert < \tau_i$，则令$w_k \leftarrow 0$，并转到下一个$k$
4. | | 对$j > k$执行$w_j \leftarrow w_j - w_k u_{kj}$，其中ILU($p$)仅在新填充元素的层次不超过$p$时保留它
5. | 对ILUT，丢弃每个满足$j \ne i$和$\lvert w_j \rvert < \tau_i$的$w_j$
6. | $L$的第$i$行对$j < i$为$w_j$，$U$的第$i$行对$j \ge i$为$w_j$
:::

萨德的ILUT同样限制每行最多保留给定数量的非零元素。我们的程序只使用容差。@fig:pcd-ilut对@fig:pcd-flexible的对流扩散矩阵采用右预条件的GMRES方法。填充比率是$L$和$U$中存储的非零元素数量与$A$中非零元素数量之比。ILU(0)、ILU(1)和ILU(2)分别需要15、10和9步。ILUT在$\tau = 3 \times 10^{-2}$时需要13步，在$\tau = 10^{-4}$时只需4步，填充率为4.47。在$\tau = 0.1$时，其填充比率为0.205，需要68步，与不使用预条件时相同。

::: figure fig:pcd-ilut {fig=c3-pcd-ilut width=0.85}
达到精度$10^{-8}$所需的GMRES迭代步数与填充比率的关系。ILU(0)、ILU(1)和ILU(2)分别需要15、10和9步；当$\tau$从$3 \times 10^{-2}$变到$10^{-4}$时，ILUT分别需要13、13、9、6和4步。不使用预条件时，GMRES需要68步。
:::

## 条件数如何增长

@fig:pcd-kappa-h给出了在$m \times m$网格上、对$m = 7, 15, 31, 63$各情形所画的$\kappa(M^{-1} A)$。不使用预条件时，$h$减半会使$\kappa$增长约4倍，如$h^{-2}$所示。对于IC(0)，增长比分别为3.24、3.76和3.94，因此IC(0)降低了常数，但保持了阶数$h^{-2}$。对于MIC，这三个比约为2。在$m = 63$时，$\kappa$分别为1659.38、147.53和19.58。Gustafsson证明了对角线作小改动时的阶数为$h^{-1}$。

::: theorem thm:pcd-mic (古斯塔夫森)
设$A$为模型问题的5点矩阵，$c > 0$固定，$M$为$A + c h^{2} \operatorname{diag}(A)$的MIC分解。则$\kappa(M^{-1} A) \le C h^{-1}$，其中$C$与$h$无关。更一般地，这对$-\nabla \cdot (a \nabla u)$的5点离散化也成立，只要$a > 0$光滑[@gustafsson1978]。
:::

我们不加证明地给出这一点。我们的程序使用$c = 0$。在我们的运行中，这也表现出阶$h^{-1}$（@fig:pcd-kappa-h）。根据@prop:cgm-steps，对IC(0)而言，$\kappa = O(h^{-1})$意味着$O(h^{-1/2})$步，而$O(h^{-1})$步。

::: figure fig:pcd-kappa-h {fig=c3-pcd-kappa-h width=0.85}
对于无预条件、IC(0)、MIC和SSOR在$\omega_{\mathrm{opt}}$时的模型问题，取对数坐标画出$\kappa(M^{-1} A)$对$1/h$的关系。前两条斜率接近2，后两条接近1。在$m = 63$时，值分别为1659.38、147.53、19.58和16.20。
:::

## 不完全Cholesky分解在C1中 {#sec:pcd-link-c1 link=C1}

C1在模型问题（@fig:itm-preconditioning）中用过IC(0)，并用一个趋于$\sqrt{2 + \sqrt{2}}$的递推式计算其对角线。这些主元为正，是五点矩阵情形下@thm:pcd-meijerink的特例。C1数得52步，而$m = 64$为119步；这里我们数得51步，而$m = 63$为118步。@thm:pcd-mic解释了它为什么说MIC提高了阶。

::: check chk:pcd-incomplete
1. 由$A$的两个元素构成的填充元素，其层次是多少？
2. 为何MIC保留$L U e = A e$？
3. 为什么@thm:pcd-meijerink不适用于矩阵@eq:pcd-breakdown？
:::
