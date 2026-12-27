---
title: 初等矩阵
---

第二章通过行变换来改变矩阵。每一次行变换也都是一个乘积：它是从左边乘以一个矩阵。这将消元过程转化为矩阵的代数运算，并给出了可逆性的主要判据。

::: definition def:elementary-matrix (初等矩阵)
**初等矩阵**是由单位矩阵$I_n$经一次行变换得到的$n \times n$矩阵。共有三种：

1. $P_{ij}$，由$I$通过交换$R_i \leftrightarrow R_j$得到；
2. $D_i(c)$，由$I$通过$R_i \to cR_i$利用$c \neq 0$；
3. $E_{ij}(c)$，由$I$通过$R_i \to R_i + cR_j$利用$i \neq j$得出。
:::

对于$n = 3$，有三个例子是
$$ P_{12} = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad D_2(5) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 5 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad E_{31}(-2) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ -2 & 0 & 1 \end{bmatrix}. $$

::: proposition prop:row-operation-product (行变换是一个乘积)
设$A$为一个$n \times p$矩阵，设$E$是通过对$I_n$实施初等行变换得到的初等矩阵。则同样的行变换也使$EA$由$A$得到。
:::

::: proof
按矩阵乘法的行观点，$EA$的第$i$行是$E$的第$i$行乘以$A$。也就是说，它以$E$第$i$行的元素为权重，对$A$的各行做线性组合。如果一次行变换不改变第$i$行，那么$E$的第$i$行是$\mathbf{e}_i$，$EA$的第$i$行是$A$的第$i$行。对于交换，$P_{ij}$的第$i$行是$\mathbf{e}_j$，因此$P_{ij}A$的第$i$行是$A$的第$j$行，反之亦然。对于$D_i(c)$，$D_i(c)$的第$i$行是$c\mathbf{e}_i$，所以它等于$A$第$i$行的$c$倍。对于$E_{ij}(c)$，$i$是$\mathbf{e}_i + c\mathbf{e}_j$，因此$A$的第$i$行等于$A$的第$j$行加上$c$倍的它。
:::

因此，做一次行变换，就是在左边乘以它的初等矩阵。右乘则作用于列：$AE$是对$A$的列做同一操作的结果。对于$E_{ij}(c)$，$i$和$j$的角色互换。

## 平面的三个基本变换

在平面中，有三种基本变换。交换$P_{12}$是关于直线$y = x$的反射。缩放$D_1(c)$沿$x$轴以因子$c$拉伸，并在$c < 0$时翻转平面。矩阵$E_{12}(c)$是一种剪切：它保持$x$轴，并将每条水平线向右或向左滑动$c$倍于其高度。图@fig:elementary-matrices展示了这三种变换。

::: figure fig:elementary-matrices {fig=a1-elementary-matrices width=1.0}
三种初等矩阵作用于网格和一所房子。（a）交换矩阵$P_{12}$关于直线$y = x$反射。（b）缩放矩阵$D_1(2)$沿$x$轴拉伸。（c）矩阵$E_{12}(1)$向右错切。每个变换都有同类型的逆变换。
:::

## 初等矩阵的逆矩阵

第二章表明，每一种行变换都可以通过同类型的另一种行变换来撤销。用矩阵的语言来说，这表示：
$$ P_{ij}^{-1} = P_{ij}, \qquad D_i(c)^{-1} = D_i(1/c), \qquad E_{ij}(c)^{-1} = E_{ij}(-c). $$ {#eq:elementary-inverses}
例如，$E_{ij}(-c)E_{ij}(c)$是$R_i \to R_i - cR_j$在$E_{ij}(c)$上的@prop:row-operation-product的结果。该运算撤销$R_i \to R_i + cR_j$并得到$I$。因此，每个初等矩阵都是可逆的，其逆矩阵也是初等矩阵。

## 消元写成乘积

对$A$进行行化简，就是依次做一系列行变换。如果这些行变换对应的初等矩阵依次是$E_1, E_2, \dots, E_k$，那么由@prop:row-operation-product
$$ E_k \cdots E_2 E_1 A = R , $$ {#eq:elimination-product}
其中$R$是$A$的行简化阶梯形。由@prop:inverse-product可知，乘积$E = E_k \cdots E_1$可逆，且$EA = R$。

::: example ex:elimination-product (消元写成乘积)
设 $A = \begin{bmatrix} 2 & 1 \\ 6 & 4 \end{bmatrix}$。运算 $R_2 \to R_2 - 3R_1$ 得到 $\begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$。则 $R_1 \to R_1 - R_2$ 得到 $\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$，且 $R_1 \to \tfrac12 R_1$ 得到 $I$。所以
$$ D_1(\tfrac12)\, E_{12}(-1)\, E_{21}(-3)\, A = I . $$
由@thm:one-sided-inverse和$A^{-1} = D_1(\tfrac12) E_{12}(-1) E_{21}(-3) = \begin{bmatrix} 2 & -\tfrac12 \\ -3 & 1 \end{bmatrix}$可得，它与@eq:inverse-two一致。按相反的顺序逐个撤销各因子：
$$ A = E_{21}(3)\, E_{12}(1)\, D_1(2) . $$
所以$A$是三个初等矩阵的乘积：一个伸长、一个剪切和另一个剪切。
:::

这个例子对每个可逆矩阵都成立。这给出了本节的主要定理。

::: theorem thm:invertible-elementary (可逆矩阵)
对于一个$n \times n$矩阵$A$，这些陈述是等价的：

1. $A$可逆；
2. 方程组$A\mathbf{x} = \mathbf{0}$只有解$\mathbf{x} = \mathbf{0}$；
3. $A$的简化阶梯形是$I$；
4. $A$是初等矩阵的乘积。
:::

::: proof
由①到②：由$A\mathbf{x} = \mathbf{0}$可得$\mathbf{x} = A^{-1}A\mathbf{x} = \mathbf{0}$。由②到③：没有自由变量，$n$列中的每一列都有主元，所以方阵$A$的行化简阶梯形是$I$。由③到④：由@eq:elimination-product得$E_k \cdots E_1 A = I$，两边左乘$E_1^{-1} \cdots E_k^{-1}$，得到$A = E_1^{-1} \cdots E_k^{-1}$，再由@eq:elementary-inverses可知它是初等矩阵的乘积。由④到①：由@prop:inverse-product，初等矩阵都可逆，可逆矩阵的乘积也可逆。
:::

::: lean thm:invertible-elementary
:::

结合@fig:elementary-matrices来看，第4条陈述给出了一个直观图景：平面中的每个可逆线性变换都可看成若干次反射、伸缩和剪切的依次作用。第6章会给这份清单增加更多陈述，第7章会再增加一条关于行列式的陈述。

::: pitfall pit:left-or-right
因子的顺序很重要。在@eq:elimination-product中，第一次行变换对应的矩阵是$E_1$，它位于乘积中$E$的最右侧，紧挨着$A$。右乘$E$进行的是列变换，而不是行变换。
:::

::: check chk:elementary-matrices
1. 写出对应$R_3 \to R_3 + 4R_1$的$3 \times 3$初等矩阵，并写出它的逆矩阵。
2. 计算 $P_{12} \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ 和 $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} P_{12}$。哪一个交换了行？
3. 将$\begin{bmatrix} 1 & 0 \\ 3 & 2 \end{bmatrix}$表示为初等矩阵的乘积。
:::
