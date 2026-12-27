---
title: 序列的 Koszul 复形
---

## 由张量积得到的分解

A6 通过一个秩为 $1, 2, 1$（@thm:proj-koszul）的复形，将 $k$ 在 $k[x, y]$ 上分解。复形的张量积说明了它的来源，并给出 $n$ 个变量时的同样结果。本节中，$R$ 是一个交换环。

对于$x \in R$，设$K(x)$是在度数$-1$和$0$处的复形$R \xrightarrow{x} R$。对于$R$中的序列$x_1, \dots, x_n$以及一个$R$-模$M$，令
$$ K(x_1, \dots, x_n) = K(x_1) \otimes_R \cdots \otimes_R K(x_n), \qquad H_i(x_1, \dots, x_n; M) = H_i(K(x_1, \dots, x_n) \otimes_R M) . $$ {#eq:exto-koszul}
这是该序列的 Koszul 复形，右边的模是它的以$M$为系数的*Koszul 同调*。

设$e_i$是$K(x_i)$在度$-1$处的生成元。对于$S = \{i_1 < \dots < i_p\}$，设$e_S$为：把$e_i$与$i \in S$的张量积，同其他位置处度为$0$的生成元$1$，作张量积。这些元素构成度$-p$处的一组基。@def:chcx-tensor-complex的符号给出
$$ d(e_S) = \sum_{j=1}^p (-1)^{j-1} x_{i_j}\, e_{S \setminus \{i_j\}} . $$ {#eq:exto-koszul-d}
所以度$-p$处的模是$\Lambda^p(R^n)$，基为$e_S = e_{i_1} \wedge \dots \wedge e_{i_p}$（@thm:talg-exterior-basis），它是秩为$\binom{n}{p}$的自由模（@fig:exto-koszul）。当$n = 2$时，我们得到$d(e_{12}) = x_1e_2 - x_2e_1$，如同 A6 中那样。

::: figure fig:exto-koszul {fig=a10-exto-koszul width=0.95}
两个元素和三个元素上的 Koszul 复形。顶点是集合$S$，一条边删去$S$中的一个元素。彩色边带有符号$-1$。每个方块有奇数条彩色边，所以$d^2 = 0$。
:::

第一个和最后一个同调模是
$$ H_0(x_1, \dots, x_n; M) = M/(x_1, \dots, x_n)M, \qquad H_n(x_1, \dots, x_n; M) = \{m \in M : x_im = 0 \text{ for all } i\} . $$
每个$x_i$在所有同调模上都作用为$0$。确实，$d(e_i \wedge u) = x_iu - e_i \wedge du$，所以$e_i \wedge -$是从乘以$x_i$到$0$的一个同伦。

## 正则序列

一个序列$x_1, \dots, x_n$在$M$上是*正则*的，当且仅当对每个$i$，乘以$x_i$在$M/(x_1, \dots, x_{i-1})M$上是单射的。例如，$R = k[x_1, \dots, x_n]$的变量在$R$上是正则的，因为$R/(x_1, \dots, x_{i-1})$是其余变量的多项式环。

::: lemma lem:exto-koszul-step (再加一个元素) {lean="none: the statement uses the Koszul complex as a resolution, which Mathlib does not have"}
设$C$是$R$-模的复形，且$y \in R$。对每个$i$，有正合列
$$ 0 \to H_i(C)/yH_i(C) \to H_i(K(y) \otimes_R C) \to \{h \in H_{i-1}(C) : yh = 0\} \to 0 . $$ {#eq:exto-koszul-step}
:::

::: proof
$K(y)$的度$0$部分是子复形。所以$C$是$K(y) \otimes_R C$的子复形，商复形是$C[1]$。设$c \in C$是一个循环，设$e$是$K(y)$在度$-1$处的生成元。元素$e \otimes c$把$c$提升，且$d(e \otimes c) = yc$。所以连接映射$H_{i-1}(C) \to H_{i-1}(C)$是乘以$y$（@prop:lexh-delta-formula）。长正合列给出了该结论。
:::

::: theorem thm:exto-koszul-regular (正则序列的Koszul复形) {lean="none: the proof needs the exactness of the Koszul complex of a regular sequence, which Mathlib does not have"}
设$x_1, \dots, x_n$在$M$上正则。则对$i > 0$有$H_i(x_1, \dots, x_n; M) = 0$。当$M = R$时，复形$K(x_1, \dots, x_n)$是$R/(x_1, \dots, x_n)$的自由分解。
:::

::: proof
我们对$n$用归纳法。当$n = 0$时，复形在度$0$处是$M$。设$C = K(x_1, \dots, x_{n-1}) \otimes_R M$。在同构意义下，因子的顺序无关（@exr:chcx-swap），所以$K(x_1, \dots, x_n) \otimes_R M \cong K(x_n) \otimes_R C$。由归纳法，对$i > 0$和$H_0(C) = M/(x_1, \dots, x_{n-1})M$有$H_i(C) = 0$。在@eq:exto-koszul-step中，当$i \geq 2$时两个外项都是$0$。当$i = 1$时，左项是$0$，右项是$x_n$在$H_0(C)$上的核，即$0$。
:::

Koszul复形不关心序列的顺序，但正则性条件会。因此，该定理的逆命题一般不成立（@exr:exto-order）。

::: corollary cor:exto-koszul-tor (域在多项式环上的 Tor 与 Ext) {lean="none: the statement uses the Koszul complex as a resolution, which Mathlib does not have"}
设$k$为一个域，$S = k[x_1, \dots, x_n]$，且变量在$k$上的作用为$0$。

1. 对每个$S$-模$M$，有$\operatorname{Tor}_i^S(k, M) \cong H_i(x_1, \dots, x_n; M)$，并且当$i > n$时，这是$0$。
2. $\operatorname{Tor}_i^S(k, k) \cong \Lambda^i(k^n)$，且$\operatorname{Ext}_S^i(k, k)$在$k$上的维数是$\binom{n}{i}$。
3. $\operatorname{pd}_S k = n$.
:::

::: proof
复形$K = K(x_1, \dots, x_n)$是$k = S/(x_1, \dots, x_n)$的自由分解，长度为$n$。所以$\operatorname{Tor}_i^S(k, M) = H_i(K \otimes_S M)$。当$M = k$时，$K \otimes_S k$和$\operatorname{Hom}(K, k)$的微分都是$0$，因为它们的矩阵元素为$\pm x_i$和$0$。维数就是各项的秩。由于$\operatorname{Ext}_S^n(k, k) \neq 0$，长度$n$是最小的（@prop:exto-dimension）。
:::

当$n = 2$时，$\operatorname{Tor}_i^S(k, k)$的维数是$1, 2, 1$。

::: check chk:exto-koszul
1. 用这三个矩阵写出$(a, b, c)$上的 Koszul 复形。
2. 求所有$i$下的$H_i(2; \mathbb{Z}/4)$。$2$在$\mathbb{Z}/4$上正则吗？
3. 设理想$(x_1, \dots, x_n)$等于整个$R$。证明 Koszul 同调在每一度都是$0$。
:::
