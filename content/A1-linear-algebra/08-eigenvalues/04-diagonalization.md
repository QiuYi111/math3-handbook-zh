---
title: 对角化
---

回到 $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ 及其特征向量 $\mathbf{v}_1 = (1, 1)$ 和 $\mathbf{v}_2 = (1, -2)$。写出一个向量 $\mathbf{x}$，以该基表示，即 $\mathbf{x} = c_1\mathbf{v}_1 + c_2\mathbf{v}_2$。则 $A\mathbf{x} = 5c_1\mathbf{v}_1 + 2c_2\mathbf{v}_2$。在坐标 $(c_1, c_2)$ 中，矩阵只是将第一个坐标乘以 5，将第二个坐标乘以 2。这就是对角矩阵 $\begin{bmatrix} 5 & 0 \\ 0 & 2 \end{bmatrix}$ 的作用。@fig:eigenbasis-grid 绘出了这些坐标的网格，在变换 $A$ 前后的情形。

::: figure fig:eigenbasis-grid {fig=a1-eigenbasis-grid}
(a) $A$的特征向量坐标网格，以$\mathbf{v}_1 = (1, 1)$和$\mathbf{v}_2 = (1, -2)$为基，按一半比例画出。(b) $A$作用下的像。每个格子沿$\mathbf{v}_1$方向拉伸为5倍，沿$\mathbf{v}_2$方向拉伸为2倍，网格线的方向不变。在这些坐标中，$A$表现为一个对角矩阵。
:::

## 分解

把特征向量放入矩阵$P = [\mathbf{v}_1 \; \mathbf{v}_2]$的各列。根据列法则，$AP = [A\mathbf{v}_1 \; A\mathbf{v}_2] = [5\mathbf{v}_1 \; 2\mathbf{v}_2]$。把$P$的各列分别乘以5和2，等同于用对角矩阵$D = \begin{bmatrix} 5 & 0 \\ 0 & 2 \end{bmatrix}$右乘$P$。所以$AP = PD$。$P$的各列线性无关，所以$P$可逆，因此
$$ A = PDP^{-1} , \qquad \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & -2 \end{bmatrix} \begin{bmatrix} 5 & 0 \\ 0 & 2 \end{bmatrix} \frac{1}{3}\begin{bmatrix} 2 & 1 \\ 1 & -1 \end{bmatrix} . $$ {#eq:eig-factor-a}

::: definition def:diagonalizable (可对角化矩阵)
一个$n \times n$矩阵$A$是**可对角化**的，如果存在一个可逆$n \times n$矩阵$P$和一个对角矩阵$D$使得
$$ A = PDP^{-1} . $$ {#eq:eig-diagonalization}
对$A$进行对角化，就是求出这样的$P$和$D$。
:::

从右往左看@eq:eig-diagonalization：它对向量$\mathbf{x}$分三步作用。第一步，$P^{-1}\mathbf{x}$给出$\mathbf{x}$在$P$的各列所构成的基下的坐标。第二步，$D$把每个坐标进行缩放。第三步，$P$把这些坐标还原为向量。用第六章的话说，$D$是同一映射在另一组基下的矩阵。

::: theorem thm:diagonalizable-criterion (当一个矩阵可以对角化时)
设$A$为一个$n \times n$矩阵。下列条件等价。

1. $A$是可对角化的。
2. $\mathbb{R}^n$有由$A$的特征向量构成的一组基。
3. $A$的各特征子空间的维数之和等于$n$。

这些条件成立时，$A = PDP^{-1}$。其中，$P$的各列构成一组特征向量基，$D$的对角线元素就是这些列对应的特征值，顺序相同。
:::

::: proof
（1 推出 2。）设$A = PDP^{-1}$，其中$P$的各列为$\mathbf{p}_1, \dots, \mathbf{p}_n$，$D$的对角线元素为$d_1, \dots, d_n$。则$AP = PD$。$AP$的第$j$列是$A\mathbf{p}_j$，$PD$的第$j$列是$d_j\mathbf{p}_j$。所以$A\mathbf{p}_j = d_j\mathbf{p}_j$。因为$P$可逆，由@thm:invertible-elementary可知，它的各列线性无关且非零。所以每个$\mathbf{p}_j$都是$d_j$的特征向量，这$n$列构成$\mathbb{R}^n$的一组基。

（2 推出 1。）设$\mathbf{p}_1, \dots, \mathbf{p}_n$是一组特征向量构成的基，满足$A\mathbf{p}_j = d_j\mathbf{p}_j$。令$P$的各列为这些特征向量，令$D$的对角线元素为$d_1, \dots, d_n$。同样的列运算给出$AP = PD$。$P$的各列线性无关，所以$P$可逆，因此$A = PDP^{-1}$。

（2 推出 3。）按特征值把基向量分组：$\lambda_1, \dots, \lambda_k$。属于$\lambda_i$的$m_i$个向量在$E_{\lambda_i}$中线性无关，所以$m_i \le \dim E_{\lambda_i}$。于是$n = m_1 + \dots + m_k \le \sum \dim E_{\lambda_i}$，而由@prop:eig-union-independent得$\sum \dim E_{\lambda_i} \le n$。所以总和为$n$。

（3 推出 2。）将所有特征空间的基合并。由@prop:eig-union-independent可知该向量组线性无关，且包含$n$个向量。因此，它构成$\mathbb{R}^n$的一个基，且由特征向量组成。
:::

::: lean thm:diagonalizable-criterion
:::

最常遇到的情况是一个特殊情形。

::: corollary cor:distinct-eigenvalues (不同的特征值)
有$n$个不同实特征值的$n \times n$矩阵可对角化。
:::

::: proof
为$n$个特征值各选一个特征向量。由@thm:eigenvectors-independent可知，它们是$\mathbb{R}^n$中$n$个线性无关的向量，所以构成一组基。应用@thm:diagonalizable-criterion。
:::

逆命题不成立。单位矩阵$I$只有一个特征值1，而且它本身就是对角矩阵。矩阵$B$（见@ex:eig-eigenspaces-b）有重特征值1，它的特征子空间维数分别为2和1，之和为3。所以$B$可对角化，其中$P$由$(-1, 1, 0)$、$(-1, 0, 1)$、$(1, 1, 1)$和$D = \operatorname{diag}(1, 1, 4)$构成。

::: example ex:eig-not-diagonalizable (一个反例)
剪切$S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$不可对角化。由@ex:eig-eigenspaces-shear可知，它唯一的特征子空间是$x$轴，维数为1，且$1 < 2$。旋转$Q = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$也不能用实矩阵对角化，因为它根本没有实特征向量。@sec:complex-eigenvalues说明，允许复数时$Q$可对角化，但$S$不行。
:::

## 幂

有了这个分解，矩阵的幂就转化为数的幂。在$A^2 = PDP^{-1}PDP^{-1}$中，中间两个因子相乘得$I$，所以$A^2 = PD^2P^{-1}$。同样地，对$k$用归纳法可得
$$ A^k = PD^kP^{-1} , \qquad D^k = \operatorname{diag}(d_1^k, \dots, d_n^k) . $$ {#eq:eig-powers}
对于$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$和@eq:eig-factor-a，
$$ A^k = \begin{bmatrix} 1 & 1 \\ 1 & -2 \end{bmatrix} \begin{bmatrix} 5^k & 0 \\ 0 & 2^k \end{bmatrix} \frac{1}{3}\begin{bmatrix} 2 & 1 \\ 1 & -1 \end{bmatrix} = \frac{1}{3}\begin{bmatrix} 2 \cdot 5^k + 2^k & 5^k - 2^k \\ 2 \cdot 5^k - 2 \cdot 2^k & 5^k + 2 \cdot 2^k \end{bmatrix} . $$ {#eq:eig-powers-a}
对于$k = 1$，这得到$\frac{1}{3}\begin{bmatrix} 12 & 3 \\ 6 & 9 \end{bmatrix} = A$，正如预期。对于$k = 10$，它给出$A^{10}$的四项幂且无矩阵乘积的项。

这个公式还显示了当$k$很大时$A^k\mathbf{x}$的变化趋势。写出$\mathbf{x} = c_1\mathbf{v}_1 + c_2\mathbf{v}_2$。则
$$ A^k\mathbf{x} = c_1 5^k\mathbf{v}_1 + c_2 2^k\mathbf{v}_2 = 5^k\Big(c_1\mathbf{v}_1 + c_2 (2/5)^k\mathbf{v}_2\Big) . $$
因为$(2/5)^k \to 0$，当$c_1 \neq 0$时，$A^k\mathbf{x}$的方向趋近于$\mathbf{v}_1$的方向。模最大的特征值起主导作用。@fig:diagonal-powers以矩阵$A/4$为例说明了这一点，它的特征值是$5/4$和$1/2$，所以点始终留在页面内。

::: figure fig:diagonal-powers {fig=a1-diagonal-powers width=0.85}
点列$\mathbf{x}_k = (A/4)^k\mathbf{x}_0$，其中$\mathbf{x}_0 = (0, 1.5) = 0.5\,\mathbf{v}_1 - 0.5\,\mathbf{v}_2$，$k = 0, \dots, 8$。(a) 在通常坐标中，路径弯向$\mathbf{v}_1$的特征直线。(b) 在特征向量坐标$(c_1, c_2)$中，每一步第一个坐标乘以$5/4$，第二个坐标乘以$1/2$，两者互不混合。
:::

::: example ex:eig-diagonalize-three (对$3 \times 3$矩阵进行对角化)
矩阵$C = \begin{bmatrix} 3 & 0 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}$（见@ex:eig-method）的特征子空间为$E_3$（维数为1）和$E_2$（维数为2）。维数之和为3，所以
$$ C = PDP^{-1} , \qquad P = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} , \quad D = \begin{bmatrix} 3 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix} . $$
你可以逐列验证$CP = PD$：$C(1, 1, 0) = (3, 3, 0)$、$C(0, 1, 0) = (0, 2, 0)$和$C(0, 0, 1) = (0, 0, 2)$。然后由$C^k = PD^kP^{-1}$，其中$P^{-1} = \begin{bmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$，得到
$$ C^k = \begin{bmatrix} 3^k & 0 & 0 \\ 3^k - 2^k & 2^k & 0 \\ 0 & 0 & 2^k \end{bmatrix} . $$
:::

## 方法

对一个$n \times n$矩阵$A$进行对角化：

1. 如@sec:eigenspaces那样，求出特征值以及每个特征空间的一组基。
2. 把维数相加。若和小于$n$，就停止：因为$A$不可对角化。
3. 将基向量放入$P$的列中，将每个列对应的特征值放在$D$对角线的相同位置上。
4. 验证$AP = PD$。这个检查不需要求逆。

::: pitfall pit:eig-order
$P$的各列顺序必须与$D$的对角线顺序一致。若取$P = [\mathbf{v}_2 \; \mathbf{v}_1]$，就必须取$D = \operatorname{diag}(2, 5)$。若取$P = [\mathbf{v}_1 \; \mathbf{v}_2]$和$D = \operatorname{diag}(2, 5)$，则乘积$PDP^{-1}$是另一个矩阵，不再是$A$。
:::

::: pitfall pit:eig-diag-invertible
可对角化与可逆是两个不同的性质。投影$\frac{1}{5}\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}$（见@ex:eig-gallery）可对角化，$D = \operatorname{diag}(1, 0)$，但它不可逆。剪切$S$可逆，$\det S = 1$，但它不可对角化。零特征值决定是否可逆（@prop:eig-zero-singular）；各特征子空间的维数决定是否可对角化。
:::

::: pitfall pit:eig-a-not-d
矩阵$A$和$D$不相等，$A^k$也不等于$D^k$。$D$的幂容易计算，但要回到$A^k$，必须乘以$P$和$P^{-1}$。
:::

::: check chk:eig-diagonalization
1. 对$\begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}$进行对角化。
2. 一个$3 \times 3$矩阵的特征值是1、2和3。它可以对角化吗？请说明理由。
3. 设$A = PDP^{-1}$，其中$D = \operatorname{diag}(1, -1)$。不用$P$，求$A^{2}$。
:::
