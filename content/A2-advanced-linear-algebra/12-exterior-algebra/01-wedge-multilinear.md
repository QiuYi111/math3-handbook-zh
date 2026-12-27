---
title: 多重线性映射
---

第 11 章把两个向量的映射变成了线性映射。一个$n \times n$矩阵的行列式是$n$个向量（即它的各列）的映射，而 A1 的三重积$u \cdot (v \times w)$是三个向量的映射。本节给出一般概念，然后介绍包含行列式的那一类特殊映射。

::: definition def:wedge-multilinear (多重线性映射)
设$V_1, \dots, V_k$和$W$是域$F$上的向量空间。映射$f : V_1 \times \dots \times V_k \to W$是**多重线性映射**，或称$k$-线性映射，如果当其他参数固定时，它对每个参数都是线性的：对每个$i$，
$$ f(\dots, v_i + v_i', \dots) = f(\dots, v_i, \dots) + f(\dots, v_i', \dots), \qquad f(\dots, c\, v_i, \dots) = c\, f(\dots, v_i, \dots), $$
其中省略号代表三处都相同的向量。当$W = F$时，多重线性映射称为多重线性形式。当所有$V_i$都是同一个空间$V$时，我们写$V^k$表示$V \times \dots \times V$。
:::

::: lean def:wedge-multilinear
:::

一个@def:tp-bilinear是二线性映射。以下是一些更具体的例子，每个例子都定义在域$F$上。

::: example ex:wedge-multilinear-maps (多重线性映射)
1. 对于线性形式 $\varphi_1, \dots, \varphi_k$ 在 $V$ 上，映射 $(v_1, \dots, v_k) \mapsto \varphi_1(v_1) \varphi_2(v_2) \cdots \varphi_k(v_k)$ 是 $k$-线性形式在 $V^k$ 上。
2. 矩阵$v_1, \dots, v_n$的行列式是$(F^n)^n$上的一个$n$-线性型。这是@def:determinant的第一条规则，应用于转置（@prop:det-transpose）。
3. 第11章的映射$(u, v) \mapsto u \otimes v$是双线性的，而$(v_1, \dots, v_k) \mapsto v_1 \otimes \dots \otimes v_k$是$k$-线性的，其值在张量积$V_1 \otimes \dots \otimes V_k$中。
:::

最后一个例子是通用情形。对$k$个因子，@sec:tp-construction的构造也不需修改。在$V_1 \times \dots \times V_k$上的每个$k$线性映射$f$都恰好对应唯一一个线性映射$L$，使得$L(v_1 \otimes \dots \otimes v_k)$。并且，基向量的张量$e^{(1)}_{i_1} \otimes \dots \otimes e^{(k)}_{i_k}$构成一组基。因此，当$\dim V = n$时，在$V^k$上的$k$线性形式构成一个维数为$n^k$的空间。

## 交错映射

行列式还有两条性质：两列相等时行列式为零；两列互换位置时行列式变号。A1把第一条作为规则，并由此推导出第二条。我们也这样做。

::: definition def:wedge-alternating (交错映射)
一个$k$-线性映射$f : V^k \to W$是**交错的**，如果$f(v_1, \dots, v_k) = 0$每当$v_i = v_j$对某个$i \ne j$成立。
:::

::: lean def:wedge-alternating
:::

::: proposition prop:wedge-alternating-rules (交错映射的规则)
让$f : V^k \to W$是交错的。

1. 如果两个变量交换位置，$f$变号：$f(\dots, v_j, \dots, v_i, \dots) = -f(\dots, v_i, \dots, v_j, \dots)$。
2. 对于每个排列 $\sigma$ 的 $\{1, \dots, k\}$, $f(v_{\sigma(1)}, \dots, v_{\sigma(k)}) = \operatorname{sgn} \sigma \; f(v_1, \dots, v_k)$。
3. 若一个论元的倍数加到另一个论元上，$f$不会改变。
4. 如果$v_1, \dots, v_k$线性相关，则$f(v_1, \dots, v_k) = 0$。
:::

::: proof
第一部分中，仅写出$i$和$j$的位置，并在两者中都填入$v_i + v_j$。地图是交替的，因此得到 0，且在每个位置上具有线性性质，故有
$$ 0 = f(v_i + v_j, v_i + v_j) = f(v_i, v_i) + f(v_i, v_j) + f(v_j, v_i) + f(v_j, v_j) = f(v_i, v_j) + f(v_j, v_i) . $$
第2部分，把$\sigma$写成对换的乘积。每个对换按第1部分改变符号，且对换个数的奇偶性恰好由$\operatorname{sgn} \sigma = 1$（@def:permutation-sign）决定。第3部分，$f(\dots, v_i + c v_j, \dots, v_j, \dots) = f(\dots, v_i, \dots, v_j, \dots) + c f(\dots, v_j, \dots, v_j, \dots)$，最后一项为0。第4部分，其中一个向量，比如$v_i$，是其余向量的线性组合$\sum_{j \ne i} c_j v_j$。在第$i$个位置上的线性性给出$f(v_1, \dots, v_k) = \sum_{j \ne i} c_j f(\dots, v_j, \dots)$，其中$v_j$位于第$i$个位置，而每一项中$v_j$出现两次，所以为0。
:::

::: lean prop:wedge-alternating-rules
:::

@fig:wedge-dependent展示了空间体积的第4部分：当长方体的第三条边落在另外两条边所在的平面内时，长方体是扁平的。第4部分还说明：在维数为$n < k$的空间上，交错$k$-线性映射恒为零，因为这样的空间中的$k$个向量总是线性相关的。

::: figure fig:wedge-dependent {fig=a2-wedge-dependent width=0.95}
$h = 1.2$、$0.6$和$0$时的方框分别在$u = (1.4, 0, 0)$、$v = (0.4, 1.3, 0)$和$w = (0.3, 0.4, h)$处。行列式$\det[u \; v \; w] = 1.82 h$是三条边上的交错形式。在（c）中，三个向量位于同一平面内，它们线性相关，体积为0。
:::

::: pitfall pit:wedge-antisymmetric (在特征为2时，改变符号不能得到交错映射)
具有第1部分性质的$k$-线性映射称为斜对称的。如果$1 + 1 \ne 0$在$F$中成立，则它是交错的，因为$f(v, v) = -f(v, v)$推出$2 f(v, v) = 0$。在$\mathbb{F}_2$上，形式$f(x, y) = x_1 y_1$是斜对称的，因为$-1 = 1$，但$f(e_1, e_1) = 1$。这就是为什么@def:wedge-alternating要求两个参数相等时取值为零，而不是要求改变符号。
:::

## 作为交错形式的行列式

在$F^n$上的交错$n$-线性形式都是其中一个的倍数。这是A1中唯一性定理的新形式。

::: proposition prop:wedge-top-forms ($F^n$中$n$个向量的交错形式)
设$D$是定义在$(F^n)^n$上的交错$n$-线性形式。则$D(v_1, \dots, v_n) = D(e_1, \dots, e_n) \det[v_1 \; \cdots \; v_n]$对所有$v_1, \dots, v_n$成立。因此这些形式构成一个一维空间，由行列式张成。
:::

::: proof
写出$v_j = \sum_i a_{ij} e_i$。按各位置的线性性展开$D(v_1, \dots, v_n)$：
$$ D(v_1, \dots, v_n) = \sum_{i_1, \dots, i_n} a_{i_1 1} a_{i_2 2} \cdots a_{i_n n} \, D(e_{i_1}, \dots, e_{i_n}) . $$
下标重复的项为0，因为$D$是交错的。在其余各项中，$j \mapsto i_j$是一个排列$\sigma$，而@prop:wedge-alternating-rules的第2部分给出$D(e_{\sigma(1)}, \dots, e_{\sigma(n)}) = \operatorname{sgn} \sigma \, D(e_1, \dots, e_n)$。所以
$$ D(v_1, \dots, v_n) = D(e_1, \dots, e_n) \sum_{\sigma} \operatorname{sgn} \sigma \; a_{\sigma(1) 1} \cdots a_{\sigma(n) n} , $$
根据@thm:det-formula和@prop:det-transpose，这个和就是矩阵$A = [a_{ij}]$的行列式。
:::

::: lean prop:wedge-top-forms
:::

该证明适用于任意域，并说明了带排列的公式从何而来：展开式中的$n^n$项减少为下标互异的$n!$项。下一节把这个计算变成一个空间。

::: check chk:wedge-multilinear
1. $(u, v, w) \mapsto u \cdot (v \times w)$在$(\mathbb{R}^3)^3$上是交错的吗？$(u, v) \mapsto u \times v$是交错的吗？
2. 设$f$是一个交替的三线性形式，且满足$f(e_1, e_2, e_3) = 2$。求$f(e_3, e_1, e_2)$和$f(e_1 + e_2, e_2, e_3)$。
3. $(F^2)^3$上所有三线性形式构成的空间维数是多少？交错三线性形式构成的空间维数又是多少？
:::
