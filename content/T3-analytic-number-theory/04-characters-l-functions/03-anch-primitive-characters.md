---
title: 本原特征
---

模$12$的特征在$1, 5, 7, 11$处的取值为$1, -1, 1, -1$，它就是满足$\chi(2) = -1$的模$3$特征；模$12$的添加只在偶数处为零。高斯和与$L(s, \chi)$的公式只有在没有这种添加时才简洁。

## 诱导特征

设$d$整除$q$，设$\psi$为模$d$的特征。函数
$$ \chi(n) = \begin{cases} \psi(n) & \text{if } \gcd(n, q) = 1 , \\ 0 & \text{otherwise} \end{cases} $$
是模$q$的特征。它称为$\psi$的**模 q 诱导特征**，并说$\psi$*诱导*$\chi$。

::: lemma lem:anch-induced (一个特征何时是诱导特征)
设$d \mid q$，设$\chi$为模$q$的特征。模$d$的特征诱导$\chi$当且仅当
$$ \chi(n) = 1 \quad \text{for all } n \text{ with } \gcd(n, q) = 1 \text{ and } n \equiv 1 \pmod d . $$ {#eq:anch-induced-test}
这个模$d$的特征是唯一的。
:::

::: proof
若$\psi$诱导出$\chi$，则对这样的$n$有$\chi(n) = \psi(n) = \psi(1) = 1$。

现在假设@eq:anch-induced-test。每个模$d$与$\gcd(n, d) = 1$互素的类$n$都含有一个与$q$互素的数。为此，令$r$为只整除$q$而不整除$d$也不整除$n$的素数的乘积，并令$m = n + dr$。$q$的任一素因子$p$恰好整除$n$和$dr$中的一个。因此$p \nmid m$，且$\gcd(m, q) = 1$。

令$\psi(n) = \chi(m)$。它不依赖于$m$的选择。若$m'$是另一个选择，令$u$为同余式$m' \equiv mu$模$q$的一个解。则$u$与$q$互素，且$u \equiv 1$模$d$成立，因此$\chi(u) = 1$，且$\chi(m') = \chi(m)$。对$\gcd(n, d) > 1$取$\psi(n) = 0$，我们得到模$d$的特征，因为两种选择的乘积仍对应乘积的选择。它诱导出$\chi$。任何其他诱导出$\chi$的特征在$m$处取相同的值。
:::

::: example ex:anch-induced-twelve (两个检验)
模$12$的特征$1, -1, 1, -1$在$n \equiv 1$模$3$的两个类$1$和$7$处的值都是$1$，因此它由模$3$诱导而来。特征$1, -1, -1, 1$在$7 \equiv 1 \pmod 6$和$5 \equiv 1 \pmod 4$处的值都是$-1$。因此它不由模$6$或模$4$诱导而来，也不由它们的任何因数诱导而来。
:::

## 导子

::: theorem thm:anch-primitive (特征背后的本原特征)
设$\chi$为模$q \ge 1$的特征。

1. 若$\chi$由模$d$和模$d'$诱导而来，则它也由模$\gcd(d, d')$诱导而来。
2. 存在一个最小的模$f$，$\chi$由它诱导而来。它整除所有其他这样的模。
3. 模$f$的特征$\chi^*$若诱导出$\chi$，则它是唯一的，并且它不由$f$的任何真因数诱导而来。
:::

::: proof
对于第 1 部分，令$e = \gcd(d, d')$，并令$n$与$q$互素，且满足$n \equiv 1$模$e$。由@lem:anch-induced，我们必须证明$\chi(n) = 1$。由于$e$整除$n - 1$，存在整数$x$使得$dx \equiv n - 1 \pmod{d'}$。令$m = 1 + dx$。那么$m \equiv 1 \pmod d$且$m \equiv n \pmod{d'}$。因此$m$与$d$以及与$d'$都互素，从而也与它们的最小公倍数$l$整除$q$。按照@lem:anch-induced证明的第一步，$m$模$l$的类中含有一个与$q$互素的数，我们取这个数作为$m$。这两个同余式仍然成立。第一个给出$\chi(m) = 1$。令$u$为$n \equiv mu$模$q$的一个解。第二个给出$u \equiv 1$模$d'$，所以$\chi(u) = 1$。因此$\chi(n) = \chi(m) \chi(u) = 1$.

第二部，设$f$为诱导出$\chi$的所有模的最大公约数，并用第一部的结论。第三步中，唯一性体现在@lem:anch-induced。一个诱导出$\chi^*$的特征也诱导出$\chi$，所以它的模不小于$f$。
:::

数$f$称为特征$\chi$的**导子**。若一个特征的导子等于它的模，就称它为**本原特征**。模$q$的主特征（即主特征）的导子为$1$，所以它仅在$q = 1$时是本原特征。总有$\chi^*(-1) = \chi(-1)$。

::: example ex:anch-conductors (导子)
按@ex:anch-five-eight-twelve的顺序，导子依次为：模$5$的$1, 5, 5, 5$，然后模$8$的$1, 4, 8, 8$，再模$12$的$1, 3, 4, 12$。
:::

::: pitfall pit:anch-period (导子与最小周期)
模$6$的主特征是$1, 0, 0, 0, 1, 0$。它的最小周期是$6$，但它的导子是$1$。
:::

## 乘积与计数

::: lemma lem:anch-conductor-product (乘积的导子)
设$\gcd(q_1, q_2) = 1$，并设$\chi_1$和$\chi_2$分别是模$q_1$和$q_2$的特征，导子分别为$f_1$和$f_2$。则$\chi_1\chi_2$的导子是$f_1 f_2$。因此它本原当且仅当两个因子都本原。
:::

::: proof
模$f_1 f_2$的特征$\chi_1^* \chi_2^*$诱导出$\chi_1 \chi_2$。所以导子$f$整除$f_1 f_2$，且$f = d_1 d_2$满足$d_1 \mid f_1$和$d_2 \mid f_2$。设$n$与$q_1$互素，且$n \equiv 1$模$d_1$。令$n' \equiv n \pmod{q_1}$和$n' \equiv 1 \pmod{q_2}$。则$n' \equiv 1$模$d_1 d_2$，所以$\chi_1(n) = (\chi_1\chi_2)(n') = 1$。由@lem:anch-induced，$\chi_1$是由$d_1$诱导出的，且$f_1 \mid d_1$。同样地，$f_2 \mid d_2$。
:::

::: proposition prop:anch-primitive-count (本原特征的个数)
设$\varphi^*(q)$为模$q$的本原特征个数。则对每个$q \ge 1$，有$\sum_{d \mid q} \varphi^*(d) = \varphi(q)$，且
$$ \varphi^*(q) = q \prod_{p \mid q, \, p^2 \nmid q} \Big( 1 - \frac2p \Big) \prod_{p^2 \mid q} \Big( 1 - \frac1p \Big)^2 . $$ {#eq:anch-primitive-count}
所以当$p$为素数时，$\varphi^*(p) = p - 2$；而$\varphi^*(q) = 0$当且仅当$q \equiv 2 \pmod 4$。
:::

::: proof
模$q$的特征与模数整除$q$的本原特征一一对应。这是第一个公式。第二个公式由莫比乌斯反演（@exr:anch-primitive-count）得到。因子$1 - \frac2p$仅在$p = 2$时等于$0$。
:::

@fig:anch-conductor展示了$q = 24$的情形。共有$3044$个模不超过$q \le 100$的特征，其中$1816$个是本原特征。

::: figure fig:anch-conductor {fig=t3-anch-conductor width=0.75}
$24$的因数，若$\frac{d'}{d}$为素数，则在$d$与$d'$之间画一条线。每个因数$d$下方的数表示模$d$的本原特征个数。所有这些数的和是$\varphi(24) = 8$。
:::

::: check chk:anch-primitive-characters
1. $15$的一个特征满足$\chi(11) = 1$和$\chi(7) = -1$。它的导子可以是$3$吗？可以是$5$吗？
2. 设模$35$的特征$\chi$为本原特征。$\chi^2$和$\bar\chi$是否总是模$35$的本原特征？
:::
