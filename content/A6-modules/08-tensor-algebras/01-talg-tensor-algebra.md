---
title: 张量代数
---

## 张量幂

本章中$R$是一个交换环，模块是$R$-模。映射$f: M^k \to N$在每一变量上线性时称为$k$-线性。张量幂$T^k(M) = M \otimes \dots \otimes M$，具有$k$个因子，依照@def:tnsm-tensor-product中的方法，由在$M^k$上的自由模构造而成。每一个$k$-线性映射$f$恰好对应一个线性映射$L: T^k(M) \to N$，其作用于$L(x_1 \otimes \dots \otimes x_k) = f(x_1, \dots, x_k)$。我们定义$T^0(M) = R$和$T^1(M) = M$。纯张量$x_1 \otimes \dots \otimes x_k$生成$T^k(M)$。

::: lemma lem:talg-words (自由模的张量幂)
设$M$以$e_1, \dots, e_n$为基。则$T^k(M)$以$n^k$张量$e_{i_1} \otimes \dots \otimes e_{i_k}$为基，每个对应$\{1, \dots, n\}$中的一组数列$(i_1, \dots, i_k)$。
:::

::: proof
按$k$的线性性展开：这些张量生成。对于一个序列$w = (i_1, \dots, i_k)$，设$x_{j,i}$为$x_j$的坐标$i$。乘积$x_{1,i_1} \cdots x_{k,i_k}$是$k$-线性的。因此它在$T^k(M)$上给出一个线性形式$L_w$，该形式在$w$的张量上是$1$，在其余部分上是$0$。将每个$L_w$作用于一个关系，可看出其系数是$0$。
:::

::: lean lem:talg-words
:::

对于以$x, y$为基的$M = R^2$，我们把$T^2(R^2)$的基$x \otimes x$、$x \otimes y$、$y \otimes x$、$y \otimes y$分别记作单词$xx$、$xy$、$yx$、$yy$。

## 所有张量幂的代数

::: definition def:talg-tensor-algebra (张量代数)
设$M$为一个模。$M$的**张量代数**是直和
$$ T(M) = \bigoplus_{k \geq 0} T^k(M) = R \oplus M \oplus (M \otimes M) \oplus \dots , $$
以张量依次相接的形式写出乘积：
$$ (x_1 \otimes \dots \otimes x_p) \cdot (y_1 \otimes \dots \otimes y_q) = x_1 \otimes \dots \otimes x_p \otimes y_1 \otimes \dots \otimes y_q . $$ {#eq:talg-concatenate}
$T^k(M)$的元素是次数为$k$的齐次元素。
:::

::: lean def:talg-tensor-algebra
:::

@eq:talg-concatenate的右边关于$x_i$是$p$-线性的，关于$y_j$是$q$-线性的，所以万有性质给出一个双线性乘积$T^p(M) \times T^q(M) \to T^{p+q}(M)$。在纯张量$(uv)w$和$u(vw)$上，它等于同样的拼接，所以乘积是结合的，单位元是$1 \in R$。因此$T(M)$是一个$R$-代数（@def:tnsm-algebra）。当$M = R$时，有$T(R) = R[x]$。当$M = R^2$时，有$xy \neq yx$，所以$T(R^2)$不是交换的。

## 自由代数

由字母组成的词语对每组字母都有意义。

::: definition def:talg-free-algebra (自由代数)
设$X$是一个集合。**自由代数**$R\langle X \rangle$是以所有由字母$x_i \in X$组成的词$x_1 x_2 \cdots x_k$为基的自由$R$-模，其中$k \geq 0$。空词是$1$。两个词的乘积就是依次写出这两个词，再按双线性性延拓到$R\langle X \rangle$。对于$X = \{x_1, \dots, x_n\}$，我们记作$R\langle x_1, \dots, x_n \rangle$。
:::

::: lean def:talg-free-algebra
:::

由@lem:talg-words可知，映射$e_{i_1} \otimes \dots \otimes e_{i_k} \mapsto x_{i_1} \cdots x_{i_k}$是代数同构$T(R^n) \to R\langle x_1, \dots, x_n \rangle$（@fig:talg-words）。

::: figure fig:talg-words {fig=a6-talg-words width=0.9}
$x$和$y$中的词语以树的形式表示：每个词语$w$有子节点$wx$和$wy$。$xyx$的路径已标注。
:::

## 万有性质

::: theorem thm:talg-universal (张量代数的万有性质)
设$M$是一个模，$A$是一个$R$-代数，$f: M \to A$是一个线性映射。那么对每个$x \in M$，恰有一个$R$-代数同态$F: T(M) \to A$，使得$F(x) = f(x)$成立。它由下式给出：
$$ F(x_1 \otimes \dots \otimes x_k) = f(x_1) f(x_2) \cdots f(x_k) . $$
:::

::: proof
乘积 $f(x_1) \cdots f(x_k)$是 $k$-线性的，因此给出一个线性映射 $F_k: T^k(M) \to A$。代入 $F_0(r) = r \cdot 1$和$F = \sum_k F_k$。在纯张量 $F(uv) = F(u)F(v)$上，由于两边都是 $f$ 的值的相同乘积。两边都是双线性的，因此对所有 $u, v$ 成立。唯一性：$M$ 生成 $T(M)$ 作为代数，因为 $x_1 \otimes \dots \otimes x_k = x_1 \cdots x_k$。
:::

::: lean thm:talg-universal
:::

因此，我们可以将自由代数的元素映射到任意$R$-代数中的元素，这些元素不必可交换。参见@prop:pring-universal。

::: example ex:talg-matrix-units (两个字母作为矩阵)
令$x \mapsto E_{12}$、$y \mapsto E_{21}$分别对应$M_2(\mathbb{Z})$中的矩阵。这给出$F: \mathbb{Z}\langle x, y \rangle \to M_2(\mathbb{Z})$，其中$F(xy) = E_{11}$、$F(yx) = E_{22}$和$F(xyx) = E_{12}$成立。其取值$F(xy)$、$F(x)$、$F(y)$、$F(yx)$是矩阵单位，所以$F$是满射。但它不是单射，因为$F(x^2) = 0$。
:::

::: check chk:talg-tensor-algebra
1. 在$\mathbb{Z}\langle x, y \rangle$中展开$(x + y)^2$和$(x + y)^3$。$(x + y)^3$中有多少个词？
2. 求$T^3(\mathbb{Z}^3)$和$T^0(\mathbb{Z}^3) \oplus \dots \oplus T^3(\mathbb{Z}^3)$的秩。
3. 在@ex:talg-matrix-units中，求$F(yxy)$和$F((xy)^5)$。
:::
