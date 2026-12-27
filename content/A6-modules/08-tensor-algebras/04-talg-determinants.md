---
title: 交换环上的行列式
---

## 从最高次幂出发的行列式

设$A$是$R$上的$n \times n$矩阵。映射$(x_1, \dots, x_k) \mapsto Ax_1 \wedge \dots \wedge Ax_k$是交替的，因此给出$\Lambda^k(R^n)$上的线性映射$\Lambda^k(A)$，且$\Lambda^k(AB) = \Lambda^k(A)\Lambda^k(B)$。模$\Lambda^n(R^n)$是以$e_{1 \dots n} = e_1 \wedge \dots \wedge e_n$为基的自由模。

::: proposition prop:talg-det-top (最高次幂上的行列式) {lean="none: this library has not stated the formula for the wedge product yet"}
对$R$上的每个$n \times n$矩阵$A$，
$$ Ae_1 \wedge Ae_2 \wedge \dots \wedge Ae_n = (\det A)\, e_1 \wedge e_2 \wedge \dots \wedge e_n . $$ {#eq:talg-det-top}
所以对$R$上任意$n \times n$矩阵$A$和$B$，有$\det(AB) = \det A \det B$。
:::

::: proof
展开时使用$Ae_j = \sum_i a_{ij} e_i$。含有重复$e_i$的项是$0$和$e_{\sigma(1)} \wedge \dots \wedge e_{\sigma(n)} = \operatorname{sgn}(\sigma)\, e_{1 \dots n}$。因此系数是$\sum_\sigma \operatorname{sgn}(\sigma) a_{\sigma(1)1} \cdots a_{\sigma(n)n}$，即@eq:det-formula与$\sigma^{-1}$的乘积，对应于$\sigma$。然后$\Lambda^n(AB) = \Lambda^n(A)\Lambda^n(B)$得出乘积法则。
:::

这就是环上的@thm:wedge-det-top，与@thm:det-product不同，它不需要除法。

## 伴随（经典伴随）矩阵

@def:adjugate的伴随矩阵在$R$上是有定义的。

::: proposition prop:talg-adjugate (环上的伴随（经典伴随）矩阵)
对交换环$R$上的每个$n \times n$矩阵$A$，
$$ A \operatorname{adj}(A) = \operatorname{adj}(A) A = (\det A)\, I . $$ {#eq:talg-adjugate}
:::

::: proof
设$X = (x_{ij})$是$P = \mathbb{Z}[x_{11}, \dots, x_{nn}]$上的变量矩阵。$X \operatorname{adj}(X) - (\det X) I$的每个元素$g$都是这样的多项式：它由@prop:adjugate在$\mathbb{Q}$上可知在每个整数点处为零。因此$g = 0$，这是由@thm:pring-roots和对变量个数作归纳得到的。现在应用同态$P \to R$，令$x_{ij} \mapsto a_{ij}$（对每个变量各用一次@prop:pring-universal）。另一个乘积同样成立。
:::

::: lean prop:talg-adjugate
:::

::: proposition prop:talg-det-unit (可逆矩阵)
$R$上的$n \times n$矩阵$A$可逆，当且仅当$\det A$是$R$中的单位。此时$A^{-1} = (\det A)^{-1} \operatorname{adj}(A)$。
:::

::: proof
若$AB = I$，则由@prop:talg-det-top知$\det A \det B = \det I = 1$，所以$\det A$是单位。若$\det A$是单位，设其为$u$，则由@eq:talg-adjugate，$u^{-1} \operatorname{adj}(A)$是$A$的双侧逆。
:::

::: lean prop:talg-det-unit
:::

::: example ex:talg-adjugate-zt ($\mathbb{Z}[t]$上的一个矩阵)
设
$$ A = \begin{bmatrix} t & 1 & 0 \\ 0 & t & 1 \\ 1 & 0 & t \end{bmatrix} , \qquad \operatorname{adj}(A) = \begin{bmatrix} t^2 & -t & 1 \\ 1 & t^2 & -t \\ -t & 1 & t^2 \end{bmatrix} . $$
第一行给出$\det A = t \cdot t^2 - 1 \cdot (0 - 1) = t^3 + 1$，@fig:talg-adjugate核对@eq:talg-adjugate。$\mathbb{Z}[t]$中的单位是$\pm 1$，所以$A$不可逆。当$t = 0$时，它是置换矩阵，逆为$\operatorname{adj}(A)$；当$t = 1$时，行列式为$2$，所以它在$\mathbb{Q}$上可逆，但在$\mathbb{Z}$上不可逆。
:::

::: figure fig:talg-adjugate {fig=a6-talg-adjugate width=0.95}
$A \operatorname{adj}(A)$的乘积等于@ex:talg-adjugate-zt。对角线以外的项相互抵消，如$(1, 2)$处所标记的。
:::

## Cayley-Hamilton 定理在环上的情形

特征多项式$\chi_A(x) = \det(xI - A)$（@def:characteristic-polynomial）是首一的，次数为$n$。第A4卷在域上证明了@thm:canf-cayley-hamilton；伴随矩阵使其对每个交换环成立。

::: theorem thm:talg-cayley-hamilton (Cayley-Hamilton 定理在交换环上的情形)
设$A$为定义在$R$上的$n \times n$矩阵，满足$\chi_A(x) = x^n + c_{n-1}x^{n-1} + \dots + c_0$。则
$$ \chi_A(A) = A^n + c_{n-1} A^{n-1} + \dots + c_1 A + c_0 I = 0 . $$
:::

::: proof
对环$R[x]$中的矩阵$xI - A$应用@prop:talg-adjugate：
$$ (xI - A)\, B(x) = \chi_A(x)\, I , \qquad B(x) = \operatorname{adj}(xI - A) . $$
$B(x)$的各项次数都不超过$n - 1$。写出$B(x) = \sum_{k=0}^{n-1} B_k x^k$，并记$B_{-1} = B_n = 0$、$c_n = 1$。比较$x^k$的系数：
$$ B_{k-1} - AB_k = c_k I \qquad (0 \leq k \leq n) . $$
在左边乘以$A^k$后相加；各项依次相消，和式为一望远镜和：
$$ \chi_A(A) = \sum_{k=0}^{n} c_k A^k = \sum_{k=0}^{n} \left( A^k B_{k-1} - A^{k+1} B_k \right) = A^0 B_{-1} - A^{n+1} B_n = 0 . $$
:::

::: lean thm:talg-cayley-hamilton
:::

对于@ex:talg-adjugate-zt中的$A$，有$\chi_A(x) = (x - t)^3 - 1$，因此$(A - tI)^3 = I$：的确，$A - tI$是某个$3$-循环的矩阵。

## 有限生成模的满射

::: proposition prop:talg-surjective-injective (满射意味着单射)
设$M$是有限生成的$R$-模，$f: M \to M$是$R$-线性映射且是满射。则$f$是单射，因此是同构。
:::

::: proof
令$M$通过$x \cdot m = f(m)$成为$R[x]$-模。设$m_1, \dots, m_n$生成$M$。因为$f$是满射，所以存在某个$b_{ij} \in R$，使$m_i = \sum_j b_{ij} x \cdot m_j$成立。取$P = (b_{ij}x)$，$(I - P)$把$m_j$这一列消为零。乘以$\operatorname{adj}(I - P)$，由@eq:talg-adjugate得$\det(I - P)\, m_j = 0$。于是$\det(I - P) = 1 + x q(x)$，因此对每个$m$都有$m + q(f)(f(m)) = 0$。如果$f(m) = 0$，那么$m = 0$。
:::

::: lean prop:talg-surjective-injective
:::

在@prop:injf-prufer的普吕弗群上，乘以$p$是满射，核有$p$个元素：这个群不是有限生成的。在$\mathbb{Z}$上，乘以$2$是单射，但不是满射。由此可得一个推论：能生成$R^n$的$n$个元素构成一组基。

::: check chk:talg-determinants
1. 在$\mathbb{Z}/6$上，$\begin{bmatrix} 1 & 2 \\ 3 & 1 \end{bmatrix}$可逆吗？$\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$可逆吗？
2. 写出$\chi_A$，并在$\mathbb{Z}[t]$上对$A = \begin{bmatrix} 0 & 1 \\ t & 0 \end{bmatrix}$检验$\chi_A(A) = 0$。
3. 设$f$是定义在$\bigoplus_{i \geq 1} \mathbb{Z}$上的映射，满足$f(e_1) = 0$和$f(e_{i+1}) = e_i$。证明$f$是满射且不单射。哪一个@prop:talg-surjective-injective的条件不成立？
:::
