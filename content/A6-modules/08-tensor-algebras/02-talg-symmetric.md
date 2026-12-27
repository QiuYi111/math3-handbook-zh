---
title: 对称代数
---

## 让字母相交换

为了使 $M$ 的元素可交换，令 $I$ 为由 $x \otimes y - y \otimes x$ 与 $x, y \in M$ 生成的 $T(M)$ 的双边理想 (@def:rng-ideal)。作为模，$I$ 由各项乘积张成。
$$ u \otimes (x \otimes y - y \otimes x) \otimes v , $$ {#eq:talg-ideal-span}
其中$u$和$v$是纯张量。这些项的次数至少为$2$，是齐次的，所以$I$是它的各分量$I_k = I \cap T^k(M)$之和，并且$I_0 = I_1 = 0$。

::: definition def:talg-symmetric-algebra (对称代数)
模$M$的**对称代数**是$S(M) = T(M)/I$。我们用$x_1 x_2 \cdots x_k$表示$x_1 \otimes \dots \otimes x_k$的类。次数为$k$的分次部分是$S^k(M) = T^k(M)/I_k$，所以
$$ S(M) = \bigoplus_{k \geq 0} S^k(M) , \qquad S^0(M) = R , \qquad S^1(M) = M . $$
:::

::: lean def:talg-symmetric-algebra
:::

$M$的元素彼此可交换并生成$S(M)$，所以$S(M)$是交换的。对于向量空间$V$，$S^k(V)$是@def:wedge-symmetric-power的对称幂。

## 多项式

::: theorem thm:talg-polynomials (对称代数与多项式)
1. 设$A$是一个交换$R$-代数，$f: M \to A$是一个线性映射。恰有一个代数同态$S(M) \to A$，它在$M$上与$f$一致。
2. 设$M$是以$e_1, \dots, e_n$为基的自由模。则$S(M) \cong R[x_1, \dots, x_n]$，其中$e_i \mapsto x_i$；并且$S^k(M)$是秩为$\binom{n+k-1}{k}$的自由模。
:::

::: proof
1. 设$F: T(M) \to A$是@thm:talg-universal中的同态。因为$A$是交换的，所以$F(x \otimes y - y \otimes x) = f(x)f(y) - f(y)f(x) = 0$。于是$I \subseteq \ker F$，而$F$给出一个如@prop:rquo-universal中所描述的同态$S(M) \to A$。它是唯一的，因为$M$生成$S(M)$。
2. 第一部分给出$\Phi: S(M) \to R[x_1, \dots, x_n]$，满足$\Phi(e_i) = x_i$；对每个变量应用一次@prop:pring-universal，得到$\Psi$，满足$\Psi(x_i) = e_i$。两个复合映射都固定生成元，所以它们都是恒等映射。$\Phi$把$S^k(M)$映为单项式$x_1^{a_1} \cdots x_n^{a_n}$的张成空间，其中$\sum a_i = k$。这样的单项式对应一行由$k$个星号和$n - 1$个竖线组成的图样，所以这样的单项式有$\binom{n+k-1}{k}$个。
:::

::: lean thm:talg-polynomials
:::

所以$S(R^n)$是不指定变量的多项式环（@fig:talg-symmetric）。

::: figure fig:talg-symmetric {fig=a6-talg-symmetric width=0.9}
(a) $S(R^2)$中的单项式$x^a y^b$对应格点；对角线$a + b = k$是$S^k$的一组基。(b) $T^2(R^2)$的四个词给出$S^2(R^2)$的三个元素。
:::

## 有挠的模

::: example ex:talg-sym-z2 ($\mathbb{Z}/2$关于$\mathbb{Z}$的对称代数)
设$R = \mathbb{Z}$，$M = \mathbb{Z}/2$由$e = 1$生成。由@prop:tnsm-cyclic-groups及归纳法，对$k \geq 1$，$T^k(M) \cong \mathbb{Z}/2$由$e^{\otimes k}$生成。因此
$$ T(\mathbb{Z}/2) = \mathbb{Z} \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \dots , $$
满足$e^{\otimes p} e^{\otimes q} = e^{\otimes (p+q)}$。$M$的每个元素都是$0$或$e$，因此$x \otimes y - y \otimes x = 0$总是成立，$I = 0$，$S(\mathbb{Z}/2) = T(\mathbb{Z}/2)$。理想$(2x)$是所有常数项为$0$且各系数均为偶数的多项式组成的理想。因此对$n \neq 0$和$x^k \notin (2x)$有$n \notin (2x)$，且$\mathbb{Z}[x]/(2x) = \mathbb{Z} \oplus \bigoplus_{k \geq 1} (\mathbb{Z}/2)\, x^k$。因此$e^{\otimes k} \mapsto x^k$给出一个同构$S(\mathbb{Z}/2) \cong \mathbb{Z}[x]/(2x)$。这个环不是整环。
:::

一般地，若$M$由$e_i$生成，且表示矩阵$(a_{ij})$给定，则$S(M) = R[x_1, \dots, x_n]/(\sum_i a_{ij} x_i)_j$（@exr:talg-presented-symmetric）。

::: check chk:talg-symmetric
1. 求$S^3(\mathbb{Z}^2)$和$S^3(\mathbb{Z}^3)$的秩，并列出各自的基。
2. 将$(x + y)^3$在$S(\mathbb{Z}^2)$中展开，并与你对@chk:talg-tensor-algebra的答案进行比较。
3. 把$\mathbb{Z}$上的$S(\mathbb{Z}/3)$描述为$\mathbb{Z}[x]$的商。
:::
