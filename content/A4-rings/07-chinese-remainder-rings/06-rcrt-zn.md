---
title: 模n整数的单位与幂等元
---

设$n \geq 2$的质因数分解为$n = p_1^{k_1} p_2^{k_2} \cdots p_r^{k_r}$，其中包含$r$个不同的质数。质幂$p_i^{k_i}$两两互质，因此@cor:rcrt-f1成立。
$$ \mathbb{Z}/n \;\cong\; \mathbb{Z}/p_1^{k_1} \times \mathbb{Z}/p_2^{k_2} \times \dots \times \mathbb{Z}/p_r^{k_r} . $$ {#eq:rcrt-zn}
利用@sec:rcrt-products的结果，每个关于$\mathbb{Z}/n$的问题都转化为一个关于$\mathbb{Z}/p^k$在素数幂情形下的问题。本节便通过这种方式求出$1$的单位、幂等元和平方根。

## 单位

根据@prop:rcrt-units-product的第一部分，@eq:rcrt-zn给出了群的同构。
$$ (\mathbb{Z}/n)^\times \;\cong\; (\mathbb{Z}/p_1^{k_1})^\times \times \dots \times (\mathbb{Z}/p_r^{k_r})^\times . $$ {#eq:rcrt-units-zn}
A3只用了群，对两个互素的因子证明了这一点（@cor:sdp-units-crt）。这里它由环结构得出。一个整数与$p^k$互素，当且仅当$p$不整除它，所以$\mathbb{Z}/p^k$有$p^k - p^{k-1}$个单位。数一下@eq:rcrt-units-zn的两边：
$$ \varphi(n) = \prod_{i=1}^{r} p_i^{k_i - 1}(p_i - 1) . $$
这是F1中欧拉函数的公式，现在用环给出证明。

@fig:rcrt-units-grid展示了情况$n = 21$。一个类是单位当且仅当它对$3$取模的余数是单位，且它对$7$取模的余数是单位。

::: figure fig:rcrt-units-grid {fig=a4-rcrt-units-grid width=0.9}
$\mathbb{Z}/21$的类排成网格：行是模$3$的余数，列是模$7$的余数。阴影格是那$12$个单位。它们恰好填满行为$1$、$2$，列为$1$到$6$的那一块，共$(\mathbb{Z}/3)^\times \times (\mathbb{Z}/7)^\times$个格。
:::

A3第8章对每个素数幂求出了群$(\mathbb{Z}/p^k)^\times$（@prop:fab-units-structure）。对奇素数，它是由$p^{k-1}(p - 1)$阶元生成的循环群。对$p = 2$，当$k = 1$时它是平凡群，当$k = 2$时是$2$阶循环群，当$k \geq 3$时是$\mathbb{Z}/2 \times \mathbb{Z}/2^{k-2}$。结合@eq:rcrt-units-zn，这就给出了每个$(\mathbb{Z}/n)^\times$的结构。例如，
$$ (\mathbb{Z}/21)^\times \cong \mathbb{Z}/2 \times \mathbb{Z}/6, \qquad (\mathbb{Z}/40)^\times \cong (\mathbb{Z}/2 \times \mathbb{Z}/2) \times \mathbb{Z}/4 . $$
@cor:fab-units-cyclic指出下列各群中哪些是循环群。

## 幂等元

::: proposition prop:rcrt-idempotents-zn (模n整数的幂等元)
设$n \geq 2$有$r$个不同的质因数。则$\mathbb{Z}/n$恰好有$2^r$个幂等元。设$p^k$是质数$p$在$n$中的精确幂次。对于$n$的每一个质因数集合$S$，存在一个幂等元$e$，使得$e \equiv 1$模$p^k$当$p$属于$S$时，且$e \equiv 0$模$p^k$当其他$p$属于该集合时成立。
:::

::: proof
首先令 $n = p^k$。若 $e^2 \equiv e \pmod{p^k}$，则 $p^k$整除 $e(e - 1)$。整数 $e$ 和 $e - 1$ 互素，因此 $p$ 至多整除其中一个，且 $p^k$ 整除该一个。所以 $e \equiv 0$ 或 $e \equiv 1$，且 $\mathbb{Z}/p^k$ 只有幂等元 $0$ 和 $1$。

对于一般的$n$，乘积@eq:rcrt-zn中的幂等元是一个幂等元元组（@prop:rcrt-units-product）。每个位置是$0$或$1$，具有$1$的位置构成集合$S$。这样的元组共有$2^r$个。
:::

单位元的个数仅取决于素因子的个数，而与它们的幂无关。对于$n = 30$，有$2^3 = 8$个，即@fig:rcrt-idempotents的四个角。对于$n = 12 = 4 \cdot 3$，有$4$个：分别是$0$、$1$、$4$和$9$。这里$9 \equiv 1 \pmod 4$和$9 \equiv 0 \pmod 3$。当有@prop:rcrt-idempotent-split时，每个单位元将$\mathbb{Z}/n$分成两个因数，而具有单一$1$的单位元$e_i$将其分成$r$个@eq:rcrt-zn的因数。

## 一的平方根

域中$1$的平方根只有$1$和$-1$两个，因为$x^2 - 1 = (x - 1)(x + 1)$，而域没有零因子。在$\mathbb{Z}/n$中可以有更多。图@fig:rcrt-square-roots显示了$\mathbb{Z}/15$中$1$的四个平方根。

::: figure fig:rcrt-square-roots {fig=a4-rcrt-square-roots width=0.8}
$\mathbb{Z}/15$的网格如@fig:rcrt-opening所示。阴影单元格中包含$1$、$4$、$11$和$14$，它们的平方是$1$。这些数位于行$1$与行$2$与列$1$和列$4$的交点处，因为$\pm 1$是$1$模$3$和模$5$的平方根。
:::

::: proposition prop:rcrt-square-roots (一的平方根个数)
设$n = 2^{k_0} p_1^{k_1} \cdots p_r^{k_r}$，其中$p_1, \dots, p_r$为奇素数，$r \geq 0$，且$k_0 \geq 0$。在$\mathbb{Z}/n$中满足$x^2 = 1$的$x$共有$2^r c$个。其中当$k_0 \leq 1$时$c = 1$，当$k_0 = 2$时$c = 2$，当$k_0 \geq 3$时$c = 4$。
:::

::: proof
由@eq:rcrt-zn，$x^2 = 1$在$\mathbb{Z}/n$中当且仅当$x^2 = 1$在每个因子中。因此，$1$的平方根个数是各因子对应个数的乘积。

设$p$为奇素数。若$x^2 \equiv 1 \pmod{p^k}$，则$p^k$整除$(x - 1)(x + 1)$。这两个因子相差$2$，因此奇素数$p$至多整除其中一个，且$p^k$整除该因子。所以$x \equiv \pm 1$，且它们是两个不同的类。对于$p = 2$，$1$的平方根是$(\mathbb{Z}/2^k)^\times$中阶至多为$2$的元素。由@prop:fab-units-structure知，对$k = 1$有$1$个，对$k = 2$有$2$个，对$k \geq 3$有$4$个，即$\mathbb{Z}/2 \times \mathbb{Z}/2^{k-2}$中阶至多为$2$的元素个数。
:::

对于$n = 15$的计数是$2^2 = 4$，而对于$n = 8$则是$4$：这些数字是$1$、$3$、$5$和$7$。对于奇数$n$，$1$的平方根与幂等元相对应。若$e$是幂等元，则$u = 2e - 1$具有$u^2 = 4e^2 - 4e + 1 = 1$。反之，$e = (1 + u)/2$，因为$2$在奇数$n$模下是单位。

$1$的平方根除了$\pm 1$外，会分解$n$。若$u^2 \equiv 1$且$u \not\equiv \pm 1 \pmod n$，则$n$整除$(u - 1)(u + 1)$，但两个因子均不被整除。因此$\gcd(u - 1, n)$是$n$的一个因数，且不同于$1$和$n$。对于$n = 15$和$u = 4$，这得到$\gcd(3, 15) = 3$。多种用于分解大整数的方法会寻找这样的$u$。

::: check chk:rcrt-zn
1. 将$(\mathbb{Z}/45)^\times$表示为循环群的乘积，并求$\varphi(45)$。
2. 列出 $\mathbb{Z}/36$ 的幂等元。
3. 在$\mathbb{Z}/24$中，$1$有多少个平方根？列出它们。
:::
