---
title: 维特多项式
---

::: definition def:lwit-witt-polynomial (维特多项式)
对于$n \geq 0$，素数$p$的$n$次**维特多项式**是
$$ w_n(X_0, \dots, X_n) = \sum_{i = 0}^{n} p^iX_i^{p^{n - i}} . $$ {#eq:lwit-witt-polynomial}
:::

::: lean def:lwit-witt-polynomial
:::

前几个是$w_0 = X_0$、$w_1 = X_0^p + pX_1$和$w_2 = X_0^{p^2} + pX_1^p + p^2X_2$。对于$n \geq 1$，我们有
$$ w_n(X_0, \dots, X_n) = w_{n - 1}(X_0^p, \dots, X_{n - 1}^p) + p^nX_n . $$ {#eq:lwit-recursion}

第四章的同余在环中都成立。我们把它表述为：对于包含$J$的理想$p$。情形$J = pR$和$m = 1$说明：$x \equiv y$模$p$可推出$x^{p^n} \equiv y^{p^n}$模$p^{n + 1}$。

::: lemma lem:lwit-congruence ($p$次幂把同余式加强)
设$R$为一个环，$J$是$R$的理想且满足$p \in J$。设$m \geq 1$，并设$x, y \in R$满足$x \equiv y \pmod{J^m}$。则对所有$n \geq 0$，有$x^{p^n} \equiv y^{p^n} \pmod{J^{m + n}}$。
:::

::: proof
只需研究 $n = 1$。将 $x = y + z$ 用 $z \in J^m$ 表示。然后
$$ x^p - y^p = \sum_{i = 1}^{p - 1} \binom pi y^{p - i}z^i + z^p . $$
这个和里，二项式系数能被$p \in J$和$z^i \in J^m$整除。所以这些项属于$J^{m + 1}$。最后一项属于$J^{pm}$，且$pm \geq m + 1$。
:::

::: lean lem:lwit-congruence
:::

哪些序列$u_0, u_1, \ldots$是多项式$w_0, w_1, \ldots$在某一个序列$x_0, x_1, \ldots$处的值？如果可以除以$p$，每个序列都是。下面的引理在不能除的环里回答这个问题。它归功于Dwork。

::: lemma lem:lwit-dwork (哪些序列是值) {lean="none: Mathlib has no Dwork lemma for ghost components"}
设$R$是一个环，其中$p$不是零因子。设$\varphi: R \to R$是一个环同态，对所有$x \in R$满足$\varphi(x) \equiv x^p \pmod{pR}$。$R$中的序列$u_0, u_1, \ldots$具有形式$u_n = w_n(x_0, \dots, x_n)$，其中$x_i \in R$，当且仅当
$$ u_n \equiv \varphi(u_{n - 1}) \pmod{p^nR} \qquad \text{for all } n \geq 1 . $$ {#eq:lwit-dwork}
这样的序列$x_0, x_1, \ldots$是唯一的。
:::

::: proof
首先我们证明：对所有$x_0, \dots, x_{n - 1} \in R$，
$$ w_{n - 1}(x_0^p, \dots, x_{n - 1}^p) \equiv \varphi(w_{n - 1}(x_0, \dots, x_{n - 1})) \pmod{p^nR} . $$ {#eq:lwit-dwork-step}
由于$\varphi$是同态，右边是$\sum p^i\varphi(x_i)^{p^{n - 1 - i}}$。左边是$\sum p^i(x_i^p)^{p^{n - 1 - i}}$。由@lem:lwit-congruence（取$J = pR$），这两个幂模$p^{n - i}$同余，而因子$p^i$给出结论。

设$u_n = w_n(x_0, \dots, x_n)$对所有$n$成立。由@eq:lwit-recursion得$u_n \equiv w_{n - 1}(x_0^p, \dots, x_{n - 1}^p)$模$p^n$，再由@eq:lwit-dwork-step可知它模$p^n$等于$\varphi(u_{n - 1})$。

反过来，假设@eq:lwit-dwork。我们必须取$x_0 = u_0$。设已找到$x_0, \dots, x_{n - 1}$。由@eq:lwit-recursion，我们需要一个元素$x_n$满足
$$ p^nx_n = u_n - w_{n - 1}(x_0^p, \dots, x_{n - 1}^p) . $$
由@eq:lwit-dwork-step，右边模$p^n$同余于$u_n - \varphi(u_{n - 1})$，所以它能被$p^n$整除。因为$p$不是零因子，所以恰有一个$x_n$。
:::

## 整系数

::: theorem thm:lwit-integral (多项式$\Phi_n$的存在性)
设$\Phi \in \mathbb{Z}[X, Y]$。存在唯一的多项式序列$\Phi_n \in \mathbb{Z}[X_0, \dots, X_n, Y_0, \dots, Y_n]$，$n = 0, 1, 2, \ldots$，满足
$$ w_n(\Phi_0, \dots, \Phi_n) = \Phi\big(w_n(X_0, \dots, X_n), \, w_n(Y_0, \dots, Y_n)\big) \qquad \text{for all } n \geq 0 . $$ {#eq:lwit-integral}
同样的结论适用于一个未知数或多个未知数的情况下的 $\Phi$。
:::

::: lean thm:lwit-integral
:::

系数为有理数时，定理是平凡的：我们依次由@eq:lwit-integral解出$\Phi_n$，再除以$p^n$。要点在于，这些除法没有余数。

::: proof
设$R = \mathbb{Z}[X_0, X_1, \ldots, Y_0, Y_1, \ldots]$含可数多个变量。素数$p$在$R$中不是零因子。设$\varphi: R \to R$是同态，满足$\varphi(X_i) = X_i^p$和$\varphi(Y_i) = Y_i^p$（对所有$i$）。

我们检验$\varphi$的条件。在$R/pR = \mathbb{F}_p[X_0, \ldots, Y_0, \ldots]$中，映射$g \mapsto g^p$是同态，并且固定$\mathbb{F}_p$。它在各变量处的值是$X_i^p$、$Y_i^p$，所以它是$\varphi$的约化。因此，对所有$g \in R$，$\varphi(g) \equiv g^p \pmod{pR}$。

现在令$u_n$为@eq:lwit-integral的右边。由@eq:lwit-recursion
$$ w_n(X_0, \dots, X_n) \equiv w_{n - 1}(X_0^p, \dots, X_{n - 1}^p) = \varphi(w_{n - 1}(X_0, \dots, X_{n - 1})) \pmod{p^n} , $$
且对$Y_i$同样成立。我们将此结果代入$\Phi$，其中系数为整数，且与$\varphi$可交换。因此，$u_n \equiv \varphi(u_{n - 1})$模$p^n$成立于$n \geq 1$。由@lem:lwit-dwork可知，在$R$中恰好存在一个序列$\Phi_0, \Phi_1, \ldots$满足$w_n(\Phi_0, \dots, \Phi_n) = u_n$。

这个构造由$u_n$和$\Phi_0, \dots, \Phi_{n - 1}$给出$p^n\Phi_n$。由归纳法，$\Phi_n$中不会出现下标大于$n$的变量。未知数更多或更少时，证明相同。
:::

环的三个运算给出了我们所需的多项式：

- $S_n \in \mathbb{Z}[X_0, \dots, X_n, Y_0, \dots, Y_n]$用于和，$\Phi = X + Y$；
- $P_n \in \mathbb{Z}[X_0, \dots, X_n, Y_0, \dots, Y_n]$用于乘积，$\Phi = XY$；
- $I_n \in \mathbb{Z}[X_0, \dots, X_n]$用于相反数，$\Phi = -X$。

当$n = 0$时，我们有$S_0 = X_0 + Y_0$、$P_0 = X_0Y_0$和$I_0 = -X_0$，因为$w_0 = X_0$。

::: example ex:lwit-s-one (多项式$S_1$)
当$n = 1$时，方程是$S_0^p + pS_1 = X_0^p + pX_1 + Y_0^p + pY_1$。所以
$$ S_1 = X_1 + Y_1 + \frac{X_0^p + Y_0^p - (X_0 + Y_0)^p}p = X_1 + Y_1 - \sum_{i = 1}^{p - 1} \frac1p\binom pi X_0^iY_0^{p - i} . $$ {#eq:lwit-s-one}
最后的和是@eq:lwit-carry-power的右边。对于$p = 2$和$p = 3$，它分别是
$$ S_1 = X_1 + Y_1 - X_0Y_0 , \qquad S_1 = X_1 + Y_1 - X_0^2Y_0 - X_0Y_0^2 . $$
一般地，$S_n = X_n + Y_n + Q_n$，其中$Q_n$是整系数的多项式，只含$i < n$时的$X_i, Y_i$。事实上，在@eq:lwit-integral中，变量$X_n$和$Y_n$只在右边以$p^nX_n + p^nY_n$出现。
:::

::: example ex:lwit-negative (相反数，以及素数 2)
设$p$为奇数。则$w_n(-X_0, \dots, -X_n) = -w_n(X_0, \dots, X_n)$，因为所有指数$p^{n - i}$均为奇数。所以$I_n = -X_n$对所有$n$成立。

设 $p = 2$。则 $I_0 = -X_0$，且 $I_0^2 + 2I_1 = -X_0^2 - 2X_1$给出
$$ I_1 = -X_1 - X_0^2 . $$ {#eq:lwit-negative-two}
$w_1$中的平方丢掉$X_0$的符号，下一个分量必须补回来。
:::

::: check chk:lwit-polynomials
1. 写出$p = 2$时的$w_3$。
2. 设 $R = \mathbb{Z}$ 和 $\varphi = \operatorname{id}$。为何 $\varphi$ 满足 @lem:lwit-dwork 的前提？求 $x_0, x_1, x_2 \in \mathbb{Z}$，利用 $w_n(x_0, \dots, x_n) = 3$ 对 $n = 0, 1, 2$ 和 $p = 2$。
3. $\mathbb{Z}$中的序列$1, 3, 3^2, 3^3, \ldots$和$3, 3^2, 3^4, 3^8, \ldots$，哪些在$p = 2$和$\varphi = \operatorname{id}$时满足@eq:lwit-dwork？
:::
