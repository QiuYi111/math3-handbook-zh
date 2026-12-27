---
title: 戈卢布-卡汉双对角化
---

对称矩阵的QR算法先把矩阵约化为三对角形式，这样每一步只需$O(n)$次浮点运算，而不是$O(n^{3})$次。SVD的第一步与此相同。两侧的正交变换不改变奇异值。戈卢布和卡汉用它们把$A$化为只有两条对角线的形式，这就是**戈卢布-卡汉双对角化**[@golub1965]。

::: definition def:svdc-bidiagonal (双对角矩阵)
一个方阵$B$是**上双对角矩阵**，如果除$j = i$或$j = i + 1$外都有$b_{ij} = 0$。我们用$d_i = b_{ii}$表示主对角线元素，用$f_i = b_{i, i + 1}$表示上对角线元素。若每个$f_i$都非零，则称该矩阵是未约化的。
:::

阶数为$n$的双对角矩阵最多有$2n - 1$个可能非零的元素，它的SVD有$n$个奇异值。若某个$f_i = 0$，则$B$是块对角矩阵，由两个双对角块组成，它的SVD也随之分成两个较小的SVD。

## 两侧的反射

约化过程交替使用两种豪斯霍尔德反射（@alg:qrl-householder-qr）。从左侧施加的反射$P_k$使第$k$列对角线以下的元素变为零。从右侧施加的反射$Q_k$作用于第$k + 1$至第$n$列，使第$k$行超对角线以外的元素变为零。它不改变第$k$列，因此保留了$P_k$造成的零。

::: algorithm alg:svdc-bidiagonalize (戈卢布-卡汉双对角化)
1. 对$k = 1, \dots, n$：
2. | $(p_k, \beta_k, d_k) \leftarrow \operatorname{House}(A(k{:}m, k))$; $A(k{:}m, k{+}1{:}n) \leftarrow P_k A(k{:}m, k{+}1{:}n)$
3. | 如果 $k \le n - 2$：
4. | | $(q_k, \gamma_k, f_k) \leftarrow \operatorname{House}(A(k, k{+}1{:}n)^{\mathsf T})$; $A(k{+}1{:}m, k{+}1{:}n) \leftarrow A(k{+}1{:}m, k{+}1{:}n) Q_k$
5. | 否则如果 $k = n - 1$：$f_k \leftarrow a_{k, k + 1}$
6. $U \leftarrow P_1 \cdots P_n$和$V \leftarrow Q_1 \cdots Q_{n - 2}$，若需要，用存储的向量构成
:::

@fig:svdc-bidiagonal-steps依次展示了在一个$6 \times 4$矩阵上进行的各次反射。

::: figure fig:svdc-bidiagonal-steps {fig=c3-svdc-bidiagonal-steps width=0.95}
@alg:svdc-bidiagonalize：一个$6 \times 4$矩阵。每个分图展示再一次反射之后的矩阵，依次为$P_1$、$Q_1$、$P_2$、$Q_2$、$P_3$、$P_4$。该次反射改变的元素用强调色标出；它产生的零是空心的，并标有0；此前产生的零是空心的；保持不变的元素为灰色。
:::

::: theorem thm:svdc-golub-kahan (戈卢布-卡汉双对角化)
设$A$为一个实$m \times n$矩阵，满足$m \ge n$。存在阶数为$m$的正交矩阵$U$和阶数为$n$的正交矩阵$V$，使得
$$ U^{\mathsf T} A V = \begin{pmatrix} B \\ 0 \end{pmatrix} , $$ {#eq:svdc-gk}
其中$B$是阶数为$n$的上双对角矩阵，$A$和$B$有相同的奇异值。@alg:svdc-bidiagonalize计算$B$需要约$4 m n^{2} - \tfrac43 n^{3}$次浮点运算。再算出$U$的前$n$列还需$2 m n^{2} - \tfrac23 n^{3}$次，算出$V$还需$\tfrac43 n^{3}$次。
:::

::: proof
在第$k$步之前，假设第$1, \dots, k - 1$列对角线以下为零，第$1, \dots, k - 1$行超对角线以外为零。反射$P_k$作用于第$k$至第$m$行，因此前面的行使保持原有模式，同时使第$k$列第$k$行以下为零。第$1, \dots, k - 1$列在第$k$至第$m$行均为零，$P_k$保持这些零不变。然后$Q_k$只作用于第$k + 1$至第$n$列。在第$1, \dots, k - 1$行中，这些列本来就是零，第$k$列也不受影响。因此$Q_k$保持原有模式，并使第$k$行超对角线以外为零。第$n$步之后，矩阵是$P_n \cdots P_1 A Q_1 \cdots Q_{n - 2}$，这给出@eq:svdc-gk。奇异值相同，因为$B$与$A$只相差正交因子。@exr:svdc-bidiag-cost计算浮点运算次数。
:::

运算量是豪斯霍尔德QR（@prop:qrl-householder-cost）的两倍，因为每列、每行各需要一次反射。把@thm:qrl-householder-stable的论证用于两侧的反射，可知计算出的$B$是$A + \Delta A$的精确双对角形式，其中$\lVert \Delta A \rVert_F$是$u \lVert A \rVert_F$的一个不大的倍数。因此由@thm:svdc-perturbation，第一步对奇异值的改变至多这么多。

## 矩阵又高又窄时，先做QR

当$m \gg n$时，@alg:svdc-bidiagonalize中的大部分工作量花在左侧很长的反射上。Chan提出先计算$A = Q R$，再对阶数为$n$的三角矩阵$R$做双对角化[@chan1982]。豪斯霍尔德QR需要$2 m n^{2} - \tfrac23 n^{3}$次浮点运算，$R$的双对角化需要$\tfrac83 n^{3}$次。当$m > \tfrac53 n$时（@exr:svdc-chan），总运算量$2 m n^{2} + 2 n^{3}$小于$4 m n^{2} - \tfrac43 n^{3}$。取$m = 10 n$时，两者分别是$22 n^{3}$和$\tfrac{116}{3} n^{3}$。

## 两个含有相同信息的对称矩阵

矩阵$B^{\mathsf T} B$是对称三对角矩阵，对角线元素为$d_i^{2} + f_{i - 1}^{2}$（其中$f_0 = 0$），非对角线元素为$d_i f_i$。它的特征值是$\sigma_i^{2}$。可以对它运行对称QR算法，但要构造它就把奇异值平方了。这时，满足$\sigma_i < \sqrt{u}\, \sigma_1$的值会落在大小为$\sigma_1^{2}$的元素的舍入误差以下，从而丢失。

乔丹-维兰特矩阵不需要平方就能给出奇异值。把$J(B)$中的未知量按@eq:svdc-jw中的顺序$(v_1, u_1, v_2, u_2, \dots, v_n, u_n)$排列，交替写出两部分的坐标。经过这种对称置换，$J(B)$变成三对角矩阵
$$ T_{\mathrm{GK}} = \begin{pmatrix} 0 & d_1 & & & & \\ d_1 & 0 & f_1 & & & \\ & f_1 & 0 & d_2 & & \\ & & d_2 & 0 & \ddots & \\ & & & \ddots & \ddots & d_n \\ & & & & d_n & 0 \end{pmatrix} $$ {#eq:svdc-tgk}
其阶数为$2n$，对角线为零，非对角线元素为$d_1, f_1, d_2, \dots, f_{n - 1}, d_n$。由@prop:svdc-jordan-wielandt，它的特征值是$\pm \sigma_1, \dots, \pm \sigma_n$。这些元素就是$B$的元素，没有平方。这个矩阵把双对角SVD与兰佐斯过程联系起来：从一个向量出发的戈卢布-卡汉双对角化，就是对$J(A)$的第10章（@eq:arn-lanczos）中的兰佐斯递推。

::: check chk:svdc-bidiagonal
1. @alg:svdc-bidiagonalize在$6 \times 4$矩阵上分别使用多少次左反射和右反射？
2. 写出$B$的$B^{\mathsf T} B$，使用$d = (1, 2)$和$f_1 = 3$。
3. 对于$m = n$，先做QR值得吗？
:::
