---
title: Arnoldi过程
---

向量$v, Av, A^{2} v, \dots$如幂法那样趋向主特征向量，因此它们不是$\mathcal{K}_k(A, v)$的好基。A2则通过Gram-Schmidt方法（@prop:nla-arnoldi）构造了正交归一基。我们回顾该方法，并把它的基记为$v_1, \dots, v_k$，因为$Q$将用来表示QR步骤的因子。

## 过程及其关系

设$A$为实$n \times n$矩阵且$v \ne 0$。每一步把最新的基向量乘以$A$，并将其与所有先前的向量正交化。采用修正Gram-Schmidt（即A1中每次立即减去各投影的版本），这就是**Arnoldi过程**。

::: algorithm alg:arn-arnoldi (采用修正Gram-Schmidt的Arnoldi过程)
1. $v_1 \leftarrow v / \lVert v \rVert$
2. 对$j = 1, 2, \dots, k$执行
3. | $w \leftarrow A v_j$
4. | 对于 $i = 1, \dots, j$
5. | | $h_{ij} \leftarrow v_i^{\mathsf T} w$, $\ w \leftarrow w - h_{ij} v_i$
6. | $h_{j + 1, j} \leftarrow \lVert w \rVert$
7. | 若 $h_{j + 1, j} = 0$，停止
8. | $v_{j + 1} \leftarrow w / h_{j + 1, j}$
:::

Go函数`Arnoldi`（位于`examples/C3/krylov`）将$h_{j + 1, j} \le 10^{-12} \lVert A v_j \rVert$视为零。满足$i \le j + 1$的数$h_{ij}$构成一个$(k + 1) \times k$阶上Hessenberg矩阵$\tilde{H}_k$，而$H_k$是它的方形部分，即前$k$行。下一个定理是@prop:nla-arnoldi，只是把其中的$Q_k$改名成$V_k$，并采用使用$\tilde{H}_k$的关系形式。

::: theorem thm:arn-arnoldi-relation (Arnoldi关系)
假设Arnoldi过程运行$k$步而不终止。则$v_1, \dots, v_k$是$\mathcal{K}_k(A, v)$的正交归一基，且当$V_k = [v_1 \cdots v_k]$时，
$$ A V_k = V_{k + 1} \tilde{H}_k = V_k H_k + h_{k + 1, k} \, v_{k + 1} e_k^{\mathsf T} , \qquad H_k = V_k^{\mathsf T} A V_k . $$ {#eq:arn-arnoldi}
:::

::: proof
首先说明修正Gram-Schmidt计算出$h_{ij} = v_i^{\mathsf T} A v_j$，即经典Gram-Schmidt中的数。当第5行计算$h_{ij}$时，该向量为$w = A v_j - \sum_{l < i} h_{lj} v_l$。若$v_1, \dots, v_j$是正交归一的，则对$l < i$有$v_i^{\mathsf T} v_l = 0$，因此$v_i^{\mathsf T} w = v_i^{\mathsf T} A v_j$。

我们对$j$进行归纳证明，说明$v_1, \dots, v_j$是$\mathcal{K}_j(A, v)$的一个标准正交基。对于$j = 1$，该结论成立。假设它对$j$成立。在第5行之后，
$$ w = A v_j - \sum_{l = 1}^{j} h_{lj} v_l , \qquad v_i^{\mathsf T} w = h_{ij} - h_{ij} = 0 \quad (i \le j) . $$
所以$v_{j + 1} = w / h_{j + 1, j}$是一个与$v_1, \dots, v_j$正交的单位向量。每个$v_l$位于$\mathcal{K}_j$中，因此$A v_j \in A \mathcal{K}_j \subseteq \mathcal{K}_{j + 1}$，且$v_{j + 1} \in \mathcal{K}_{j + 1}$。空间$\mathcal{K}_{j + 1}$的维数最多为$j + 1$，且包含$j + 1$个正交单位向量，因此它们构成一组基。

$v_{j + 1}$的定义给出$A v_j = \sum_{i = 1}^{j + 1} h_{ij} v_i$。这是$V_{k + 1} \tilde{H}_k$的第$j$列，由此证明了第一个等式。第二个等式分离出$\tilde{H}_k$的最后一行。在左边乘以$V_k^{\mathsf T}$，并利用$V_k^{\mathsf T} V_k = I$和$V_k^{\mathsf T} v_{k + 1} = 0$得到$H_k = V_k^{\mathsf T} A V_k$。
:::

@fig:arn-arnoldi-shape显示了@eq:arn-arnoldi中的形状。大矩阵$A$只在与高而瘦的矩阵$V_k$相乘时出现。小的Hessenberg矩阵$H_k$是算子$A$限制在$\mathcal{K}_k$上、再复合到$\mathcal{K}_k$上的正交投影后，在基$v_1, \dots, v_k$下的矩阵。

::: figure fig:arn-arnoldi-shape {fig=c3-arn-arnoldi-shape width=0.85}
$A V_k = V_{k + 1} \tilde{H}_k$中阿诺德关系对于$k = 4$的形状。$n \times n$矩阵$A$乘以$n \times k$矩阵$V_k$等于$n \times (k + 1)$矩阵$V_{k + 1}$乘以$(k + 1) \times k$上赫申伯格矩阵$\tilde{H}_k$。$\tilde{H}_4$中阴影部分的元素不为零，其最后一行只有一个元素$h_{5, 4}$。
:::

在精确算术中，经典Gram-Schmidt法和修正Gram-Schmidt法得到相同的$h_{ij}$，如证明所示。在浮点运算中，修正Gram-Schmidt法能更好地保持基向量近似正交，但当Krylov矩阵的列接近线性相关时，仍会丧失正交性。采用Householder反射的变体计算量约为两倍，且能保持$V_k$在工作精度下正交。许多程序在每一步中运行Gram-Schmidt法两次（@sec:arn-finite）。

## 中断

当$h_{j + 1, j} = 0$时，过程在第7行停止。这是幸运的情况。

::: proposition prop:arn-breakdown (中断意味着存在不变子空间)
假设Arnoldi过程运行$j - 1$步而不停止。则$h_{j + 1, j} = 0$当且仅当$\mathcal{K}_j(A, v)$在$A$下不变。这恰好发生在$j$等于$v$的最小多项式的次数时，即$p$是满足$p(A) v = 0$的次数最少的首一多项式。在这种情况下，$A V_j = V_j H_j$，$H_j$的每个特征值都是$A$的特征值，并且对于$H_j$的每个特征向量$s$，$V_j s$都是$A$的特征向量。
:::

证明见@exr:arn-breakdown。

## 计算量

步骤$j$需要一次与$A$的乘积、$j$次内积和$j$次更新$w - h_{ij} v_i$，每次$2n$次浮点运算，再加上范数和缩放的$3n$次浮点运算。因此，$k$步需要$k$次乘积和
$$ \sum_{j = 1}^{k} (4 n j + 3 n) = 2 n k (k + 1) + 3 n k \approx 2 n k^{2} $$
次浮点运算。存储需要$k + 1$个$V_{k + 1}$向量和小的$\tilde{H}_k$。正交化的计算量按$k^{2}$增长，很快就会超过乘积的计算量。@exr:arn-arnoldi-cost给出了$n = 10^{6}$的具体数值。这种增长是@sec:arn-restart需要重启的原因，也是$A$对称时@sec:arn-lanczos采用短递推的原因。

::: check chk:arn-arnoldi
1. 对$A = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$和$v = e_1$执行一步Arnoldi过程。$h_{11}$、$h_{21}$和$v_2$分别是什么？
2. 为什么$h_{ij}$在$i > j + 1$中的值为零？
3. 对$n = 10^{6}$做50步Arnoldi过程需要多少兆字节的存储空间？
:::
