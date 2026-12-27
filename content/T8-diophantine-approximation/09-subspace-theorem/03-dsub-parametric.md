---
title: 参数形式
---

证明考虑一族带参数$Q$的凸体，以及它们关于$\mathbb{Z}^n$的相继极小值（@def:dgeo-successive-minima）。本节中，$L_1, \dots, L_n$是$n$个线性无关的实线性型，$M$是它们的系数矩阵，使得$L(x) = Mx$，且$D = \det M$。

## 这些凸体

::: definition def:dsub-parametric-body (参数凸体) {lean="none: Mathlib has no successive minima of a lattice"}
设$c = (c_1, \dots, c_n) \in \mathbb{R}^n$，且$c_1 + \dots + c_n = 0$；又设$Q \geq 1$。*参数凸体*是
$$ \Pi_c(Q) = \{x \in \mathbb{R}^n : \lvert L_i(x)\rvert \leq Q^{c_i} \text{ for } i = 1, \dots, n\} . $$
它的极小值$\lambda_i(Q) = \lambda_i(\Pi_c(Q), \mathbb{Z}^n)$称为*在$Q$处的相继极小值*。
:::

这个凸体是一个长方体在$M^{-1}$下的像，因此是平行六面体。它的范数对一切$Q$为$\lvert x\rvert_{\Pi_c(Q)} = \max_i\lvert L_i(x)\rvert Q^{-c_i}$，体积为$2^n\prod_iQ^{c_i}/\lvert D\rvert = 2^n/\lvert D\rvert$。@thm:dgeo-second-theorem的第1部分和@cor:dgeo-second-general给出
$$ \frac{\lvert D\rvert}{n!} \leq \lambda_1(Q)\cdots\lambda_n(Q) \leq \frac{C_n}{2^n}\,\lvert D\rvert . $$ {#eq:dsub-product}
当$n = 3$时，两个常数是$\frac16$和$C_3/8 = 9.923\ldots$。满足$\lvert x\rvert_{\Pi_c(Q)} \leq Q^{-\delta}$的点$x$也满足$\lvert L_1(x)\cdots L_n(x)\rvert \leq Q^{-n\delta}$。

@fig:dsub-body显示了$n = 2$的凸体、线性型$x_1$和$\sqrt2\,x_1 - x_2$，以及$c = (1, -1)$。

::: figure fig:dsub-body {fig=t8-dsub-body width=0.9}
平行四边形$\lvert x_1\rvert \leq Q$，$\lvert\sqrt2\,x_1 - x_2\rvert \leq 1/Q$，对应$Q = 3, 8, 20$，画在坐标$x_1/Q$和$Q(\sqrt2\,x_1 - x_2)$中；每个都是正方形$\lvert u\rvert \leq 1$。点$(2, 3)$、$(5, 7)$和$(12, 17)$分别达到第一极小值$\frac23$、$\frac58$和$\frac35$。
:::

::: example ex:dsub-minima (空间中凸体的极小值)
取线性型$x_0$、$\sqrt2\,x_0 - x_1$、$\sqrt3\,x_0 - x_2$和$c = (1, -\frac12, -\frac12)$。这里$\lvert D\rvert = 1$。这个凸体是$\lvert q\rvert \leq Q$，$\lvert q\sqrt2 - p_1\rvert \leq Q^{-1/2}$，$\lvert q\sqrt3 - p_2\rvert \leq Q^{-1/2}$，如同对两个数情形下的狄利克雷定理。一个程序求出这些极小值以及达到这些极小值的向量。

| $Q$ | $\lambda_1$ | $\lambda_2$ | $\lambda_3$ | 乘积 |
| --- | --- | --- | --- | --- |
| $10$ | $0.7$ 在 $(7, 10, 12)$ | $0.7672\ldots$ 在 $(3, 4, 5)$ | $0.9920\ldots$ 在 $(8, 11, 14)$ | $0.5328\ldots$ |
| $100$ | $0.41$ 在 $(41, 58, 71)$ | $0.9618\ldots$ 在 $(75, 106, 130)$ | $1.1269\ldots$ 在 $(22, 31, 38)$ | $0.4444\ldots$ |
| $1000$ | $0.5453\ldots$ 在 $(41, 58, 71)$ | $0.8150\ldots$ 在 $(280, 396, 485)$ | $1.142$ 在 $(1142, 1615, 1978)$ | $0.5075\ldots$ |

所有乘积介于$\frac16$和$9.92$之间，正如@eq:dsub-product所说。
:::

对于一个向量$x$，函数$t \mapsto \log\lvert x\rvert_{\Pi_c(e^t)} = \max_i(\log\lvert L_i(x)\rvert - c_it)$是线性函数的最大值。因此$\log\lambda_i(e^t)$是在$t$中的折线，由@eq:dsub-product可知，$n$条折线的和是有界的。@fig:dsub-minima-graph展示了它们在@ex:dsub-minima的情况。

::: figure fig:dsub-minima-graph {fig=t8-dsub-minima-graph width=0.95}
$\log\lambda_1(Q)$、$\log\lambda_2(Q)$和$\log\lambda_3(Q)$为@ex:dsub-minima的数值，对抗$\log Q$的$1 \leq Q \leq 10^4$。每条图线都是折线。它们的和，以虚线绘制，介于$\log\frac16$与$\log 9.92$之间。
:::

极体在@sec:dsub-three中所需。设$L^*_i(y) = (M^{-\mathsf T}y)_i$为*对偶形式*，因此$y \cdot x = \sum_iL^*_i(y)L_i(x)$。由@prop:dgeo-polar的第2部分可知，$\Pi_c(Q)$的极是$M^{\mathsf T}$倍于盒子$\lvert u_i\rvert \leq Q^{c_i}$的极。由第4部分可知，它位于$\frac1n\Pi^\dagger$与$\Pi^\dagger$之间，其中$\Pi^\dagger$是形式$L^*_i$的参数体，其指数为$-c$。$\mathbb{Z}^n$的对偶格是$\mathbb{Z}^n$。设$\mu_i(Q)$为$\Pi^\dagger$的极小值。则$\mu_i \leq \lambda_i^* \leq n\mu_i$，且@thm:dgeo-dual-minima给出
$$ \frac1n \leq \lambda_i(Q)\,\mu_{n+1-i}(Q) \leq c(n) , \qquad c(3) = 10.94\ldots . $$ {#eq:dsub-dual-minima}

## 参数定理

::: theorem thm:dsub-parametric (参数子空间定理) {lean="none: rests on the subspace theorem, which is not in Mathlib"}
设$L_1, \dots, L_n$为具有实代数系数的独立形式，设$c \in \mathbb{R}^n$与$\sum c_i = 0$，且设$\delta > 0$。包含每一个$x \in \mathbb{Z}^n$、$x \neq 0$的$\mathbb{Q}^n$的真子空间是有限个，且对某些$Q \geq 1$有$\lvert x\rvert_{\Pi_c(Q)} \leq Q^{-\delta}$。
:::

这是**参数子空间定理**。它由@thm:dsub-subspace推出，因为$\lvert x\rvert \leq AQ^{\max c_i}$对常数$A$成立。$n = 3$的证明则相反进行。

::: proposition prop:dsub-reduction (从参数定理到定理) {lean="none: Mathlib has no successive minima of a lattice"}
设$L_1, \dots, L_n$为具有实代数系数的独立形式。若对任意$c$和任意$\delta > 0$，@thm:dsub-parametric对它们成立，则@thm:dsub-subspace对它们成立。
:::

::: proof
设$x \neq 0$满足@eq:dsub-subspace。设$K$为由系数、$d = [K : \mathbb{Q}]$生成的域，设$b \geq 1$为整数，使得所有$b$乘以系数均为代数整数。

*有些$L_i(x) = 0$的点。* 实超平面$L_i = 0$上的整数点张成$\mathbb{Q}^n$的一个子空间$V_i$。它是真子空间，因为$V_i \otimes \mathbb{R}$位于该超平面内。这样得到$n$个子空间。

*形式的大小。* 对所有$i$，都有$L_i(x) \neq 0$。数$L_i(x) \in K$的分母整除$b$，其共轭值至多为$B\lvert x\rvert$。其中$B$是某个系数的最大共轭值的$n$倍。刘维尔不等式（@lem:dgsc-liouville）给出$\lvert L_i(x)\rvert \geq b^{-d}(B\lvert x\rvert)^{-(d-1)}$。因此对$\lvert x\rvert \geq Q_0$，其中$Q_0 \geq 2$只依赖于这些形式，
$$ \lvert x\rvert^{-d} \leq \lvert L_i(x)\rvert \leq \lvert x\rvert^2 \qquad (i = 1, \dots, n) . $$
具有$\lvert x\rvert < Q_0$的点是有限个，每个点都在它所确定的直线上。

*指数。* 设 $\lvert x\rvert \geq Q_0$, $Q = \lvert x\rvert$, 和 $a_i = \log\lvert L_i(x)\rvert/\log Q$，使得 $a_i \in [-d, 2]$。由 @eq:dsub-subspace得 $s = a_1 + \dots + a_n < -\delta$。令 $c_i = a_i - s/n$。则 $\sum c_i = 0$，且
$$ \lvert L_i(x)\rvert = Q^{c_i + s/n} < Q^{c_i - \delta/n} . $$
所以$x$在$Q^{-\delta/n}\Pi_c(Q)$中。

*紧性。*指数$c$落在紧集$H = \{c : \sum c_i = 0, \lvert c_i\rvert \leq d + 2\}$中。用上确界范数下的有限多个球$\lvert c - c'\rvert \leq \delta/(2n)$覆盖$H$，球心为$c' \in H$。若$c$在以$c'$为球心的球内，则$\lvert L_i(x)\rvert < Q^{c'_i - \delta/(2n)}$，从而$x$属于$Q^{-\delta/(2n)}\Pi_{c'}(Q)$。对有限多个球心$c'$中的每一个，用$\frac{\delta}{2n}$代入@thm:dsub-parametric，得到有限多个子空间。
:::

对于$R > 0$我们有$\Pi_c(Q) = \Pi_{c/R}(Q^R)$和$Q^{-\delta} = (Q^R)^{-\delta/R}$。所以@thm:dsub-parametric对于$c$和$\delta$是$c/R$和$\delta/R$的定理，我们可以假设$\lvert c_i\rvert \leq 1$对所有$i$成立。

::: check chk:dsub-parametric
1. 由形式的矩阵计算$\Pi_c(Q)$在@ex:dsub-minima中的体积。
2. 在@prop:dsub-reduction的证明中，为何指数$a_i$有下界？
3. 哪个常数能替代@eq:dsub-product中的$9.92$以满足$n = 2$？
:::
