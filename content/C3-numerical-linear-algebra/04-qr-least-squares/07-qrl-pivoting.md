---
title: 秩亏与列主元选取
---

到目前为止，$A$都具有满列秩。在实际数据中，各列往往近似相关，真正有用的问题是数值秩：有多少个奇异值高于噪声水平。第5章的奇异值分解（SVD）能回答这个问题，但代价较高。列主元QR分解在大多数情况下能以QR分解的代价回答这个问题，本节说明它可能失效的情形。

## 列主元选取

::: definition def:qrl-column-pivoting (列主元选取)
带**列主元选取**的QR分解借助置换矩阵$\Pi$计算$A \Pi = Q R$。在第$k$步，它把第$k$到$m$行中范数最大的列移到第$k$列，然后应用@alg:qrl-householder-qr第$k$步的反射。
:::

该方法属于Businger和Golub [@businger1965]。

::: algorithm alg:qrl-column-pivoting (带列主元选取的Householder QR分解)
1. $W \leftarrow A$；对$k = 1, \dots, n$：
2. | 在$p \ge k$中求使$\lVert W_{k : m, p} \rVert_2$最大的列
3. | 交换$W$的第$k$列和第$p$列，并把这次交换记录在$\Pi$中
4. | 对$W$的第$k$到$n$列，应用使$W_{k + 1 : m, k}$为零的反射
:::

函数`ColumnPivoting`在每一步重新计算各列范数，若有并列则保留靠前的列。

第$k$步的反射不改变第$k$到$m$行中各列的范数。因此，对每个$j > k$都有$\lvert r_{kk} \rvert^{2} \ge \sum_{i = k}^{j} r_{ij}^{2}$，特别有
$$ \lvert r_{11} \rvert \ge \lvert r_{22} \rvert \ge \dots \ge \lvert r_{nn} \rvert . $$ {#eq:qrl-pivot-decreasing}
若$A$的秩为$k$，则在第$k + 1$步，所有剩余列在精确算术下都是零，且$R = \begin{bmatrix} R_{11} & R_{12} \\ 0 & 0 \end{bmatrix}$，其中$R_{11}$是$k$阶非奇异矩阵。在浮点运算中，这些零变成$u \lVert A \rVert$的数量级。测试`TestKahan`把高斯$10 \times 3$和$3 \times 6$矩阵相乘，构造一个秩为3的$10 \times 6$矩阵，得到
$$ \lvert r_{ii} \rvert = 6.59 , \ 5.50 , \ 2.29 , \ 9.9 \cdot 10^{-16} , \ 6.9 \cdot 10^{-16} , \ 1.6 \cdot 10^{-16} . $$

## Kahan的例子

$R$的对角线上出现大的间隔，就意味着奇异值之间也有间隔。反之不成立：对角线可以缓慢下降，而$\sigma_n$却很小。

::: definition def:qrl-kahan-matrix (Kahan矩阵)
设$0 < \theta < \pi/2$、$s = \sin \theta$和$c = \cos \theta$。阶数为$n$的**Kahan矩阵**是
$$ K_n(\theta) = \operatorname{diag}(1, s, \dots, s^{n - 1}) \begin{bmatrix} 1 & -c & -c & \cdots & -c \\ & 1 & -c & \cdots & -c \\ & & \ddots & \ddots & \vdots \\ & & & 1 & -c \\ & & & & 1 \end{bmatrix} . $$ {#eq:qrl-kahan}
:::

::: proposition prop:qrl-kahan (对Kahan矩阵作列主元选取)
设$K = K_n(\theta)$，其中$n \ge 2$。
1. $K$的每一列范数都是1。
2. 在精确算术中，如果并列时优先保留靠前的列，那么列主元选取不做任何交换，并且$\lvert r_{ii} \rvert = s^{i - 1}$。特别地，$\lvert r_{nn} \rvert = s^{n - 1}$。
3. 最小奇异值满足 $\sigma_n(K) \le s^{n - 1} / (c (1 + c)^{n - 2})$。因此 $\lvert r_{nn} \rvert / \sigma_n \ge c (1 + c)^{n - 2}$。
:::

::: proof
1. $j$列除对角线上$-c s^{i - 1}$（$i < j$）外，第$s^{j - 1}$个元素是……
$$ c^{2} \sum_{i = 1}^{j - 1} s^{2(i - 1)} + s^{2(j - 1)} = c^{2} \frac{1 - s^{2(j - 1)}}{1 - s^{2}} + s^{2(j - 1)} = 1 , $$
因为$c^{2} = 1 - s^{2}$。

2. 第一列是$e_1$，因此所有列平局，保留第一列。$e_1$的反射是$I - 2 e_1 e_1^{\mathsf T}$，它仅改变第1行的符号，其余不变。第2到$n$行和列所形成的子矩阵是$s K_{n - 1}(\theta)$。由第1部分可知，其各列的范数均为$s$，因此再次平局，论证重复进行。在第$i$步，对角线元素为$\pm s^{i - 1}$。

3. 写出$K = D U$，其中$D = \operatorname{diag}(1, s, \dots, s^{n - 1})$。设$w$是$U^{-1}$的最后一列，因此$U w = e_n$。于是$w_n = 1$，且$U w = e_n$的第$i < n$行给出$w_i = c \sum_{k = i + 1}^{n} w_k$。利用$S_i = \sum_{k = i}^{n} w_k$，这变成$S_i = (1 + c) S_{i + 1}$，所以$S_{i + 1} = (1 + c)^{n - i - 1}$且$w_i = c (1 + c)^{n - i - 1}$。特别地，$w_1 = c (1 + c)^{n - 2}$。矩阵$K^{-1} = U^{-1} D^{-1}$的$(1, n)$元素是$w_1 s^{-(n - 1)}$，而矩阵的2-范数至少等于任一元素的绝对值。因此$1/\sigma_n = \lVert K^{-1} \rVert_2 \ge c (1 + c)^{n - 2} s^{1 - n}$。
:::

在浮点运算中，舍入误差会打破并列，所以`Kahan(n, theta, pert)`像Higham的测试矩阵那样，把$\mathrm{pert} \cdot 2^{-52} (n - i + 1)$加到对角线的第$i$个元素上，自然顺序胜出[@higham2002]。测试`TestKahan`取$n = 50$、$\theta = 1.2$和$\mathrm{pert} = 25$，检查没有发生交换，并得到
$$ \lvert r_{nn} \rvert = s^{49} = 3.18 \cdot 10^{-2} , \qquad \sigma_{n} = 1.56 \cdot 10^{-8} , \qquad \sigma_{n - 1} = 3.98 \cdot 10^{-2} . $$
比值$\lvert r_{nn} \rvert / \sigma_n = 2.0 \cdot 10^{6}$超过第3部分的界限$c (1 + c)^{48} = 1.0 \cdot 10^{6}$。矩阵接近秩49，因为$\sigma_{50}/\sigma_{49} \approx 4 \cdot 10^{-7}$，但$R$的对角线并未显示出这一特征。@fig:qrl-kahan展示了两个序列。

::: figure fig:qrl-kahan {fig=c3-qrl-kahan width=0.95}
Kahan矩阵$K_{50}(1.2)$。黑点：列主元选取所得$R$的对角元素$\lvert r_{ii} \rvert = s^{i - 1}$。浅色点：奇异值$\sigma_i$。两者都以10的幂为刻度，横轴为$i$。两个序列在最后一个下标之前大小一致；在那里，$\sigma_{50}$降到$1.6 \cdot 10^{-8}$，而$\lvert r_{50, 50} \rvert$仍接近$3 \cdot 10^{-2}$。
:::

## 揭示秩的QR分解

把$A \Pi = Q R$写成分块形式
$$ R = \begin{bmatrix} R_{11} & R_{12} \\ 0 & R_{22} \end{bmatrix} , \qquad R_{11} \in \mathbb{R}^{k \times k} . $$ {#eq:qrl-rrqr-blocks}
对每个$\Pi$，有$\sigma_k(R_{11}) \le \sigma_k(A)$和$\lVert R_{22} \rVert_2 \ge \sigma_{k + 1}(A)$，因为$R_{11}$是$R$的子矩阵，而$R$去掉$R_{22}$后的子矩阵秩至多为$k$。按照Chan [@chan1987]的定义，**揭示秩的QR分解**是一种满足下列条件的分解：
$$ \sigma_k(R_{11}) \ge \frac{\sigma_k(A)}{p(k, n)} , \qquad \lVert R_{22} \rVert_2 \le p(k, n) \, \sigma_{k + 1}(A) , $$ {#eq:qrl-rrqr}
其中$p(k, n)$可用低次多项式界定。于是$\sigma_k$与$\sigma_{k + 1}$之间的间隔会体现在$R$中。

列主元选取在大多数情况下给出揭示秩的QR分解，但当$k = n - 1$时，Kahan矩阵表明它可能遗漏一个随$n$指数增长的因子。Gu和Eisenstat证明，对每个$f > 1$，都存在一个置换，使得$p(k, n) = \sqrt{1 + f^{2} k (n - k)}$成立，且$R_{11}^{-1} R_{12}$的所有元素绝对值都不超过$f$。找到它的代价接近列主元选取的代价[@gu1996]。这就是强揭示秩QR分解。

## 最小范数解

当$A$的秩为$k < n$时，最小二乘问题有多个解，A1选出的是范数最小的那个解，$x^{+} = A^{+} b$（@thm:pseudoinverse）。令$R_{22}$为零，列主元选取给出$A \Pi = Q \begin{bmatrix} R_{11} & R_{12} \\ 0 & 0 \end{bmatrix}$。再做一次分解，取正交矩阵$Z$，使$\begin{bmatrix} R_{11} & R_{12} \end{bmatrix} = \begin{bmatrix} T & 0 \end{bmatrix} Z^{\mathsf T}$和$T$分别是$k$阶非奇异三角矩阵，得到
$$ A = Q \begin{bmatrix} T & 0 \\ 0 & 0 \end{bmatrix} Z^{\mathsf T} \Pi^{\mathsf T} . $$ {#eq:qrl-complete-orthogonal}
这里$Z$来自$\begin{bmatrix} R_{11} & R_{12} \end{bmatrix}^{\mathsf T}$的QR分解，而$T$是其三角因子的转置。由$y = Z^{\mathsf T} \Pi^{\mathsf T} x$和$c = Q^{\mathsf T} b$可知，残差范数的平方为$\lVert T y_{1 : k} - c_{1 : k} \rVert_2^{2} + \lVert c_{k + 1 : m} \rVert_2^{2}$，无论$y_{k + 1 : n}$取何值。从$x$到$y$的映射是正交的，因此最小范数来自$y_{k + 1 : n} = 0$。
$$ x^{+} = \Pi Z \begin{bmatrix} T^{-1} c_{1 : k} \\ 0 \end{bmatrix} . $$
这比SVD便宜得多，其可靠性取决于$k$的选取。

::: check chk:qrl-pivoting
1. 为什么@eq:qrl-pivot-decreasing成立？
2. 对$n = 3$的Kahan矩阵，计算$U^{-1}$，并检查$(1, 3)$处的元素$c (1 + c)$。
3. 为何使用$y_{k + 1 : n} = 0$可得到最小范数解？
:::
