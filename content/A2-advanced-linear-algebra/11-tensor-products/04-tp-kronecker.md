---
title: 张量积映射与克罗内克积
---

两个线性映射$S : V \to V'$和$T : W \to W'$同时作用在$V \otimes W$的两个因子上。在坐标中，这给出一种不同于通常矩阵乘积的乘法。

::: proposition prop:tp-map-product (张量积映射)
设$S : V \to V'$和$T : W \to W'$是线性映射。存在唯一的线性映射$S \otimes T : V \otimes W \to V' \otimes W'$，使得
$$ (S \otimes T)(v \otimes w) = Sv \otimes Tw \quad \text{for all } v \in V, \ w \in W. $$
对于线性映射$S' : V'' \to V$和$T' : W'' \to W$，它满足$(S \otimes T)(S' \otimes T') = SS' \otimes TT'$，并且$\mathrm{id}_V \otimes \mathrm{id}_W$是$V \otimes W$上的恒等映射。如果$S$和$T$可逆，那么$S \otimes T$也可逆，其逆为$S^{-1} \otimes T^{-1}$。
:::

::: proof
映射$(v, w) \mapsto Sv \otimes Tw$是双线性的，所以泛性质给出唯一的一个这样的线性映射。乘积法则两边都是把$v \otimes w$映射到$SS'v \otimes TT'w$的线性映射，而纯张量张成整个空间，所以两边相等。恒等映射的结论用同样的方法证明，逆映射的结论则由乘积法则推出。
:::

::: lean prop:tp-map-product
:::

## 克罗内克积

::: definition def:tp-kronecker (克罗内克积)
$m \times n$矩阵$A = [a_{ij}]$与$p \times q$矩阵$B$的**克罗内克积**是一个$mp \times nq$分块矩阵
$$ A \otimes B = \begin{bmatrix} a_{11} B & a_{12} B & \cdots & a_{1n} B \\ \vdots & \vdots & & \vdots \\ a_{m1} B & a_{m2} B & \cdots & a_{mn} B \end{bmatrix}. $$ {#eq:tp-kronecker}
它在第$(i - 1)p + k$行第$(j - 1)q + l$列的元素是$a_{ij} b_{kl}$。
:::

::: lean def:tp-kronecker
:::

@fig:tp-kronecker-pattern展示了两个$2 \times 2$矩阵的分块模式。两个列向量的克罗内克积是列向量：对于$u \in F^m$和$w \in F^p$，向量$u \otimes w$的分块为$u_1 w, \dots, u_m w$。在同构@eq:tp-matrices下，它就是把矩阵$u w^{\mathsf T}$按行读出得到的列向量。

::: figure fig:tp-kronecker-pattern {fig=a2-tp-kronecker-pattern width=1}
$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$与$B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$的克罗内克积。粗线将$A \otimes B$分割成四个大小为$B$的块，其中位于位置$(i, j)$的块是$a_{ij} B$。
:::

矩阵的“张量积”这个名称也在使用，下面的定理说明了这个名称的合理性。

::: theorem thm:tp-kronecker-matrix ($S \otimes T$的矩阵)
设$S : V \to V'$在$V$的基$e_1, \dots, e_n$和$V'$的基$e'_1, \dots, e'_m$下的矩阵为$m \times n$矩阵$A$，并设$T : W \to W'$在$W$的基$f_1, \dots, f_q$和$W'$的基$f'_1, \dots, f'_p$下的矩阵为$p \times q$矩阵$B$。将$V \otimes W$的基$e_j \otimes f_l$和$V' \otimes W'$的基$e'_i \otimes f'_k$按字典序排列：
$$ e_1 \otimes f_1, \ e_1 \otimes f_2, \ \dots, \ e_1 \otimes f_q, \ e_2 \otimes f_1, \ \dots, \ e_n \otimes f_q, $$
第二个基同样排列。那么$S \otimes T$在这些基下的矩阵是$A \otimes B$。
:::

::: proof
$A$和$B$的列分别就是$Se_j = \sum_i a_{ij} e'_i$和$Tf_l = \sum_k b_{kl} f'_k$。所以
$$ (S \otimes T)(e_j \otimes f_l) = Se_j \otimes Tf_l = \sum_{i=1}^{m} \sum_{k=1}^{p} a_{ij} b_{kl} \, e'_i \otimes f'_k. $$
基向量$e_j \otimes f_l$在$V \otimes W$的顺序中是第$(j - 1)q + l$个，$e'_i \otimes f'_k$在$V' \otimes W'$的顺序中是第$(i - 1)p + k$个。所以该矩阵在第$(i - 1)p + k$行第$(j - 1)q + l$列的元素是$a_{ij} b_{kl}$，这正是$A \otimes B$在该位置的元素。
:::

::: lean thm:tp-kronecker-matrix
:::

由@prop:tp-map-product，该定理把关于映射的法则转化为关于矩阵的法则。

::: proposition prop:tp-kronecker-rules (克罗内克积的法则)
对于使乘积有定义的矩阵尺寸，

1. $(A \otimes B)(C \otimes D) = AC \otimes BD$;
2. $(A \otimes B)^{\mathsf T} = A^{\mathsf T} \otimes B^{\mathsf T}$;
3. 如果$A$和$B$可逆，则$(A \otimes B)^{-1} = A^{-1} \otimes B^{-1}$；
4. 如果$A$和$B$是方阵，则$\operatorname{tr}(A \otimes B) = \operatorname{tr} A \cdot \operatorname{tr} B$。
:::

::: proof
规则1就是通过@thm:tp-kronecker-matrix来读@prop:tp-map-product的乘积法则，其中$A$、$B$、$C$、$D$都是列空间之间映射的矩阵。规则3由规则1推出。对于规则2，$(A \otimes B)^{\mathsf T}$在第$(j - 1)q + l$行第$(i - 1)p + k$列的元素是$a_{ij} b_{kl}$，这也正是$A^{\mathsf T} \otimes B^{\mathsf T}$在该位置的元素。对于规则4，$A \otimes B$的对角块是$a_{11} B, \dots, a_{nn} B$，所以迹为$\sum_i a_{ii} \operatorname{tr} B$。
:::

::: lean prop:tp-kronecker-rules
:::

克罗内克积不满足交换律，但@thm:tp-isomorphisms中的同构$V \otimes W \to W \otimes V$会置换基向量，所以对两个置换矩阵$P$和$Q$，有$B \otimes A = P (A \otimes B) Q$；当$A$和$B$是方阵时，有$P = Q^{-1}$。

`examples/A2/tensor/kron.go`中的 Go 函数`Kron`从下标 0 开始，填入@def:tp-kronecker的元素$a_{ij} b_{kl}$。它的测试在随机矩阵上检验了@fig:tp-kronecker-pattern的例子和@prop:tp-kronecker-rules的规则1。

## 特征值与行列式

::: proposition prop:tp-kronecker-eigen ($A \otimes B$的特征值) {lean="none: the proof needs the triangular form of A and B over C and the Kronecker product of two triangular matrices, and it is long"}
设$A$是复$n \times n$矩阵，其特征值为$\lambda_1, \dots, \lambda_n$；$B$是复$m \times m$矩阵，其特征值为$\mu_1, \dots, \mu_m$；每组特征值都按代数重数列出。那么$A \otimes B$的$nm$个特征值是乘积$\lambda_i \mu_k$，而$A \otimes I_m + I_n \otimes B$的特征值是$\lambda_i + \mu_k$。
:::

::: proof
根据@thm:inv-triangularization，以及取上三角矩阵$R$和$R'$的$A = P R P^{-1}$与$B = Q R' Q^{-1}$。根据@prop:tp-kronecker-rules的规则1和规则3，$A \otimes B$与$R \otimes R'$相似，后者是上三角矩阵，且对角线元素为$\lambda_i \mu_k$；@exr:tp-kronecker-eigen-proof验证了这一点以及关于和式的结论。
:::

行列式不需要复数，它在每个域上都成立。

::: proposition prop:tp-kronecker-det (克罗内克积的行列式)
对于$F$上的$n \times n$矩阵$A$和$m \times m$矩阵$B$，
$$ \det(A \otimes B) = (\det A)^m (\det B)^n. $$ {#eq:tp-kronecker-det}
:::

::: proof
由@prop:tp-kronecker-rules的规则1，$A \otimes B = (A \otimes I_m)(I_n \otimes B)$。第二个因子是以$n$个$B$为对角块的分块对角矩阵。由法则后面的注记，第一个因子是$P^{-1}(I_m \otimes A)P$，其中$P$是置换矩阵。由乘积法则@thm:det-product，得到$(\det A)^m (\det B)^n$。
:::

::: lean prop:tp-kronecker-det
:::

## vec 恒等式

许多矩阵方程的未知量都夹在乘积中间，例如$AXB = C$。张量积可以把这类方程变成普通的线性方程组。用$\operatorname{vec} X$表示把$n \times p$矩阵$X$的各列堆叠起来（第一列在最上面）得到的长度为$np$的列向量，如@fig:tp-vec-trick(a) 所示。那么$\operatorname{vec}$是从$F^{n \times p}$到$F^{np}$的同构，并且对列向量$u \in F^n$和$w \in F^p$有$\operatorname{vec}(u w^{\mathsf T}) = w \otimes u$，因为$u w^{\mathsf T}$的第$j$列是$w_j u$。

::: proposition prop:tp-vec (vec 恒等式)
对于$m \times n$矩阵$A$、$n \times p$矩阵$X$和$p \times q$矩阵$B$，
$$ \operatorname{vec}(AXB) = (B^{\mathsf T} \otimes A) \operatorname{vec} X. $$ {#eq:tp-vec}
:::

::: proof
两边关于$X$都是线性的，而矩阵$u w^{\mathsf T}$张成$F^{n \times p}$，所以只需取$X = u w^{\mathsf T}$。此时$AXB = (Au)(B^{\mathsf T} w)^{\mathsf T}$，而且
$$ \operatorname{vec}(AXB) = B^{\mathsf T} w \otimes Au = (B^{\mathsf T} \otimes A)(w \otimes u) = (B^{\mathsf T} \otimes A) \operatorname{vec} X, $$
由@prop:tp-kronecker-rules的规则1，对列向量$w$和$u$，
:::

::: lean prop:tp-vec
:::

::: figure fig:tp-vec-trick {fig=a2-tp-vec-trick width=1}
(a) 映射$\operatorname{vec}$把$X$的各列堆叠起来。(b) 对于$3 \times 3$矩阵$A$和$2 \times 2$矩阵$B$，@eq:tp-vec中的形状：$6 \times 6$矩阵$B^{\mathsf T} \otimes A$有四个块$b_{ji} A$，它作用在长度为6的列$\operatorname{vec} X$上。
:::

这个恒等式在反方向也成立，而这个方向能节省时间。要用$mq \times np$矩阵$B^{\mathsf T} \otimes A$乘以向量$v$，程序不必构造这个矩阵。它把$v$切成矩阵$X$的各列，并计算$AXB$。

::: algorithm alg:tp-vec-trick (与克罗内克矩阵的乘积)
1. 设$A$为$m \times n$，$B$为$p \times q$，并设$v$的长度为$np$
2. 将$v$切成$p$列，每列长度为$n$：具有$n \times p$的$X$矩阵$\operatorname{vec} X = v$
3. 计算 $Y = (AX)B$
4. 返回 $\operatorname{vec} Y$
:::

`examples/A2/tensor/kron.go`中的 Go 函数`KronMulVec`遵循以下步骤。

当四个阶数都等于$n$时，运算次数从$2n^4$降到$4n^3$，内存从$n^4$个数降到$n^2$个。当$n = 40$时，该包的基准测试测得：先构造矩阵为 28.5 ms，用@alg:tp-vec-trick为 0.59 ms。运算次数解释了 20 倍的差距，其余来自内存：构造出的矩阵占用 20 MB，超过了缓存容量。

## 赛尔维斯特方程

方程$AX + XB = C$，其中$A$的尺寸为$m \times m$，$B$的尺寸为$n \times n$，未知量$X$的尺寸为$m \times n$，称为西尔维斯特方程。它出现在控制理论以及微分方程稳定性研究中。由@eq:tp-vec，结合$AX = AXI_n$与$XB = I_m X B$，得到线性系统
$$ (I_n \otimes A + B^{\mathsf T} \otimes I_m) \operatorname{vec} X = \operatorname{vec} C $$ {#eq:tp-sylvester}
尺寸为$mn$。

::: corollary cor:tp-sylvester (当西尔维斯特方程有唯一解时) {lean="none: the proof needs the eigenvalues of the Kronecker sum, which this library has not stated yet"}
设$A$和$B$为复方阵。方程$AX + XB = C$对每一个$C$都有唯一解$X$，当且仅当$A$的特征值$\lambda$与$B$的特征值$\mu$不满足$\lambda + \mu = 0$。等价地，$A$和$-B$没有公共特征值。
:::

::: proof
系统@eq:tp-sylvester对每个右端项都有且仅有一个解，当且仅当其矩阵可逆，即 0 不是特征值。矩阵$B^{\mathsf T}$与$B$有相同的特征值$\mu_k$，因此根据@prop:tp-kronecker-eigen，按$B^{\mathsf T}$、$A$的顺序取因子，$I_n \otimes A + B^{\mathsf T} \otimes I_m$的特征值是$\mu_k + \lambda_i$。
:::

::: check chk:tp-kronecker
1. 计算 $\begin{bmatrix} 1 & -1 \end{bmatrix} \otimes \begin{bmatrix} 2 \\ 3 \end{bmatrix}$ 和 $\begin{bmatrix} 2 \\ 3 \end{bmatrix} \otimes \begin{bmatrix} 1 & -1 \end{bmatrix}$。
2. 一个$3 \times 3$矩阵$A$的行列式为 2，一个$2 \times 2$矩阵$B$的行列式为 5。若$\operatorname{tr} B = 4$，求$\det(A \otimes B)$和$\operatorname{tr}(I_3 \otimes B)$。
3. 写出$\operatorname{vec}\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$，以及当$B = I$时，$AX$在@eq:tp-vec中变成的矩阵。
:::
