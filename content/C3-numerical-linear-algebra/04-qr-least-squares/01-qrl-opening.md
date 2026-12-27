---
title: 计算 QR 的三种方法
---

设$A$是一个$m \times n$矩阵，满足$m \ge n$，且各列线性无关。QR 分解写成$A = QR$，其中$Q$是$m \times n$的矩阵，各列标准正交，$R$是上三角矩阵。在精确算术中，只要$R$的对角线元素为正，分解就是唯一的（@thm:qr）。在计算机上，每种方法都返回带舍入误差的$\hat{Q}$和$\hat{R}$，于是产生两个问题。$\hat{Q} \hat{R}$是否接近$A$？$\hat{Q}$的各列是否接近标准正交？第二个问题用**正交性损失**$\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2$来衡量。各列标准正交时，它为 0。

## 实验

`qr`包中的函数`WithCond`用随机$U$和具有标准正交列的$V$构造$A = U \Sigma V^{\mathsf T}$。$\Sigma$的对角元素从 1 均匀递减到$1/\kappa$，按十的幂标度均匀分布，因此$\kappa_2(A) = \kappa$。测试`TestOpening`接收$m = 60$、$n = 12$和$\kappa = 10^{6}$。它用四种方法对$A$做分解，并打印每种方法的正交性损失：

| 方法 | $\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2$ | 预测 |
| --- | --- | --- |
| 经典格拉姆-施密特方法 | $1.0 \cdot 10^{-5}$ | $u \kappa^{2} = 1.1 \cdot 10^{-4}$ |
| 改进的格拉姆-施密特方法 | $7.8 \cdot 10^{-11}$ | $u \kappa = 1.1 \cdot 10^{-10}$ |
| 经典格拉姆-施密特方法运行两次 | $7.9 \cdot 10^{-16}$ | $u = 1.1 \cdot 10^{-16}$ |
| 豪斯霍尔德 QR | $9.5 \cdot 10^{-16}$ | $u = 1.1 \cdot 10^{-16}$ |

这里$u = 2^{-53}$是单位舍入误差，预测值为数量级，而非界限。

## 两个Gram-Schmidt方法

两种格拉姆-施密特方法都使$A$的第$j$列与之前找到的列$q_1, \dots, q_{j - 1}$正交，然后把它缩放到长度为 1。两者只有一处不同。**经典格拉姆-施密特方法**从原始列$a_j$计算所有系数$r_{ij} = q_i^{\mathsf T} a_j$。**改进格拉姆-施密特方法**先减去沿$q_1$方向的分量，再由到目前为止已更新的列计算下一个系数：
$$ w \leftarrow a_j , \qquad r_{ij} \leftarrow q_i^{\mathsf T} w , \qquad w \leftarrow w - r_{ij} q_i \qquad (i = 1, \dots, j - 1) . $$
在精确算术中$q_i^{\mathsf T} w = q_i^{\mathsf T} a_j$，因为之前去掉的部分与$q_i$正交，所以两种方法得到相同的$Q$和$R$（@exr:qrl-cgs-mgs-same）。在浮点运算中则不同，而@sec:qrl-gram-schmidt解释了为何改进的Gram-Schmidt方法具有$\kappa$倍的优势。

## 损失来自何处

取列向量$a_1 = (1, 0)$和$a_2 = (1, \varepsilon)$，并用一个小的$\varepsilon > 0$。它们之间的夹角约为$\varepsilon$，矩阵$A = [a_1 \; a_2]$的条件数约为$2/\varepsilon$。Gram-Schmidt 计算$w = a_2 - (q_1^{\mathsf T} a_2) q_1 = (0, \varepsilon)$。一般而言，此减法的舍入误差大小约为$u \lVert a_2 \rVert$，结果的长度约为$\varepsilon \lVert a_2 \rVert$。缩放后，$q_2$在未受控方向上的相对误差为$u/\varepsilon$，其在$q_1$方向上的分量也为此大小。因此，单步运算中正交性的损失量级为$u \kappa$。经典 Gram-Schmidt 使这些误差在各步间相互影响，并付出$u \kappa^{2}$的代价。Householder QR 从不减去近似相等的向量以形成$Q$。它的$Q$是若干个反射的乘积，每个反射在工作精度下都是正交的。

兰兰认为经典Gram-Schmidt法仍被使用，因为它通过一次乘积$Q^{\mathsf T} a_j$计算列向量$j$的所有系数：一次二级BLAS调用，以及并行计算机上的一次全局规约。运行两次时，其精度与本章中的Householder QR方法相同，而第10章中Arnoldi方法常以这种形式使用它。

::: check chk:qrl-opening
1. 只需知道$\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2 = 0$的方向，因此程序库把它缩放到$\hat{Q}$。这样该向量就能放在对角线下方，替代它变为零的那些元素，而只需另外保存一个数。
2. 在表中，经修改的Gram-Schmidt方法的舍入误差超过Householder QR方法多少倍？这与$\kappa$相比如何？
3. 在精确运算中，为何修改的Gram-Schmidt方法中成立$q_i^{\mathsf T} w = q_i^{\mathsf T} a_j$？
:::
