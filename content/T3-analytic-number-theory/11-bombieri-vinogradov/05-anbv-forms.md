---
title: 其他形式
---

应用要求用$\pi$代替$\psi$，要求带权，并要求其他不同于$\Lambda$的函数。前两种形式由定理推出。第三种需要新的证明。

## 素数的形式

::: corollary cor:anbv-pi-form ($\theta$和$\pi$的形式)
设$A > 0$和$B = A + 5$。对于$x \ge 3$和$Q \le \sqrt x \, (\log x)^{-B}$
$$ \sum_{q \le Q} \ \max_{2 \le y \le x} \ \max_{\gcd(a, q) = 1} \Big| \pi(y; q, a) - \frac{\operatorname{li}(y)}{\varphi(q)} \Big| = O_A\Big( \frac{x}{(\log x)^A} \Big) . $$ {#eq:anbv-pi-form}
同样的情况也适用于$\theta(y; q, a)$和$\frac{y}{\varphi(q)}$。
:::

::: proof
*$\theta$的形式。* 对于$y \le x$，差$\psi(y; q, a) - \theta(y; q, a)$至少为0。它至多是$\log p$对所有满足$j \ge 2$的幂$p^j \le x$之和。一个素数$p \le \sqrt x$最多给出$\log x$，因此由@thm:cheb-bounds，这至多是$\pi(\sqrt x) \log x = O(\sqrt x)$。对所有$q \le Q$合起来，它是$O(Q \sqrt x) = O(x (\log x)^{-B})$。

*$\pi$的形式。* 固定$q$和$a$，令$\Delta(t) = \theta(t; q, a) - \frac{t}{\varphi(q)}$。令$\Delta^*$为$|\Delta(t)|$在$2 \le t \le x$上以及所有$a$上的最大值。分部求和（@thm:ands-partial-summation）和分部积分给出
$$ \pi(y; q, a) = \frac{\theta(y; q, a)}{\log y} + \int_2^y \frac{\theta(t; q, a)}{t \log^2 t} \, dt , \qquad \operatorname{li}(y) = \frac{y}{\log y} - \frac{2}{\log 2} + \int_2^y \frac{dt}{\log^2 t} . $$
我们将第二个公式除以$\varphi(q)$后再相减：
$$ \pi(y; q, a) - \frac{\operatorname{li}(y)}{\varphi(q)} = \frac{\Delta(y)}{\log y} + \int_2^y \frac{\Delta(t)}{t \log^2 t} \, dt + \frac{2}{\varphi(q) \log 2} . $$ {#eq:anbv-pi-from-theta}
由于$\frac{1}{\log y} + \int_2^y \frac{dt}{t \log^2 t} = \frac{1}{\log 2}$，对所有$y$和$a$，右边的绝对值至多为$\frac{\Delta^*}{\log 2} + \frac{2}{\varphi(q) \log 2}$。现在我们对$q$求和。第一项给出$\theta$的形式，第二项由@lem:anbv-phi-sum给出$O(\log x)$。
:::

@eq:anbv-pi-from-theta中的积分需要对所有$t \le y$成立$\Delta(t)$。因此即使在$y = x$时，证明也要用到定理中关于$y$的最大值。

## 前面的权

在筛法中，若干对$(d, d')$得到相同的模$q$，于是$q$的误差被计了$\tau(q)$次或更多。

::: corollary cor:anbv-weighted (带权重的形式)
设$A > 0$，设$k \ge 1$为整数，且设$B = 2A + 4^k + 6$。对于$x \ge 3$和$Q \le \sqrt x \, (\log x)^{-B}$
$$ \sum_{q \le Q} \tau(q)^k E^*(x, q) = O_{A, k}\Big( \frac{x}{(\log x)^A} \Big) . $$ {#eq:anbv-weighted}
:::

::: proof
设$L = \log x$和$Q \ge 2$。对于$Q < 2$，只出现$q = 1$，其权为1。

*平凡界。* 模 $q \le x$ 的类在 $x$ 上至多有 $\frac xq + 1 \le \frac{2x}{q}$ 个元素，因此 $\psi(y; q, a) \le \frac{2xL}{q}$。由 @lem:anbv-phi-sum 的证明，$\frac{q}{\varphi(q)} = \sum_{d \mid q} \frac{\mu(d)^2}{\varphi(d)} \le \sum_{d \le q} \frac{1}{\varphi(d)} \le C(1 + L)$。所以 $\frac{y}{\varphi(q)} \le C(1 + L) \frac xq$，且 $E^*(x, q) \le C_1 \frac{xL}{q}$，其中 $C_1$ 是绝对常数。

*柯西不等式。* 我们写出 $\tau(q)^k E^* = \tau(q)^k \sqrt{E^*} \cdot \sqrt{E^*}$，并使用 @thm:cauchy-schwarz：
$$ \sum_{q \le Q} \tau(q)^k E^*(x, q) \le \Big( C_1 x L \sum_{q \le Q} \frac{\tau(q)^{2k}}{q} \Big)^{1/2} \Big( \sum_{q \le Q} E^*(x, q) \Big)^{1/2} . $$ {#eq:anbv-cauchy}

*关于$\tau$的和。* 函数$\tau(q)^{2k}$是乘性的，且$\tau(p) = 2$。所以
$$ \sum_{q \le Q} \frac{\tau(q)^{2k}}{q} \le \prod_{p \le Q} \Big( 1 + \frac{4^k}{p} + \sum_{j \ge 2} \frac{(j + 1)^{2k}}{p^j} \Big) \le \exp\Big( \sum_{p \le Q} \frac{4^k}{p} + O_k(1) \Big) = O_k\big( L^{4^k} \big) . $$
这里使用了$1 + u \le e^u$和梅滕斯公式@eq:ands-mertens-second。包含$j \ge 2$的项是$O_k(p^{-2})$。

*结尾。* 用$A_1 = 2A + 4^k + 1$代替$A$代入@thm:anbv-bombieri-vinogradov，@eq:anbv-cauchy中的最后一个和对$Q \le \sqrt x \, L^{-A_1 - 5}$是$O(x L^{-A_1})$，且$A_1 + 5 = B$。因此两个根的乘积是$O_{A,k}\big( x L^{(1 + 4^k - A_1)/2} \big) = O_{A,k}(x L^{-A})$。
:::

对于$k = 1$和$A = 1$我们得到$B = 12$。在应用中，任意一个固定的$B$就足够了。

## 莫比乌斯函数

各类中$\mu(n)$的和没有主项，但同样形式的定理成立。为什么它不是推论？对于$\Lambda$，从$\chi$到$\chi^*$几乎没有代价，因为与$q$有公因子的$n$中很少是素数幂。但对于许多这样的$n$，$\mu(n) \ne 0$。代价将是$y$的量级。因此我们需要一个精确的变换公式。

::: lemma lem:anbv-mobius-change (回到本原特征)
设$M(y, \chi) = \sum_{n \le y} \mu(n) \chi(n)$。设$\chi$为模$q$的特征，由模$r$的本原特征$\chi^*$诱导而来。则
$$ M(y, \chi) = \sum_{d} \chi^*(d) \, M\Big( \frac yd, \chi^* \Big) , $$ {#eq:anbv-mobius-change}
其中$d$遍历那些所有素因子都整除$q$且不整除$r$的整数$1 \le d \le y$。
:::

::: proof
若$d$的所有素因子都整除$q$，设$h(d) = \chi^*(d)$，否则设$h(d) = 0$。若$d$的某个素因子整除$r$，则$\chi^*(d) = 0$。该命题是说$\mu\chi = (\mu\chi^*) * h$。两边都是乘性的，所以我们看一个素数幂$p^j$，其中$j \ge 1$。若$p \nmid q$，则$h(p^i) = 0$对$i \ge 1$成立，且两边都是$\mu(p^j) \chi^*(p^j)$。若$p \mid q$，左边为0。右边是$h(p^j) - \chi^*(p) h(p^{j - 1}) = \chi^*(p^j) - \chi^*(p) \chi^*(p^{j - 1}) = 0$。
:::

::: example ex:anbv-mobius-change
设$q = 2$，于是$\chi^* = 1$，且$d = 1, 2, 4, \dots$。用$M(y) = \sum_{n \le y} \mu(n)$，我们有$M(10) = -1$、$M(5) = -2$、$M(2) = 0$和$M(1) = 1$。这四个数之和是$-2$。对奇数$n \le 10$求和得到$\mu(1) + \mu(3) + \mu(5) + \mu(7) + \mu(9) = 1 - 3 = -2$。
:::

::: theorem thm:anbv-mobius (莫比乌斯函数的定理)
设$A > 0$和$B = A + 5$。对于$x \ge 3$和$Q \le \sqrt x \, (\log x)^{-B}$
$$ \sum_{q \le Q} \ \max_{y \le x} \ \max_{\gcd(a, q) = 1} \Big| \sum_{\substack{n \le y \\ n \equiv a \, (q)}} \mu(n) \Big| = O_A\Big( \frac{x}{(\log x)^A} \Big) . $$ {#eq:anbv-mobius}
这个证明无法算出常数。
:::

::: proof
设 $L = \log x$ 和 $R_1 = L^{A + 5}$。

*第一步：平均值。* 对所有实数$z \ge 1$和整数$R \ge 1$
$$ \sum_{r \le R} \frac{r}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, \max_{y \le z} |M(y, \chi)| = O\big( (z + z^{5/6} R + z^{1/2} R^2) \log^4 2z \big) . $$ {#eq:anbv-mobius-mean}
对于$z < 2$，左边至多为$R^2$，所以设$z \ge 2$。我们照着@thm:anbv-vaughan-mean的证明，用@lem:anex-vaughan-mobius和$V = U$。

- 对于$R > \sqrt z$，在步骤1中取$b_n = \mu(n)$。对于$r = 1$，使用$|M(y)| \le z$。
- 项$\mu_{\le U}$和$\mu_{\le V}$对每个$\chi$最多给出$2U$，代替$T_1$。
- 这里没有带对数的和，因此$T_2$不见了。
- $c_k$的位置上是$c_k' = \sum \mu(m) \mu(d)$，对$md = k$求和，其中$m, d \le U$，且$|c_k'| \le \tau(k)$。对于$k \le U$，我们有$\sum \tau(k) \le U(1 + \log U)$，所以步骤5中的界$O(U R^{5/2} \log^2 2z)$保持。在块中，$A^2 = O(K \log^3 2z)$，所以$\log^2 2z$在那里变为$\log^{5/2} 2z$。
- 在$T_4$中，系数$\Lambda(m)$变为$\mu(m)$，且$A^2 \le 2M$。这比之前要小。

用$O(\log 2z)$的块时，对数的幂不超过四次。步骤7不需要改变。

*第二步：所有模数。* 由@eq:anch-class-sum可知，一个类上的求和不超过$\frac{1}{\varphi(q)} \sum_\chi |M(y, \chi)|$对所有模$q$的特征（包括主特征）的求和。我们插入@eq:anbv-mobius-change。当$r \mid q$、$\gcd(d, r) = 1$以及$d$的所有素因子都整除$q$时，出现一对$r$和$d$，共$q$种情况。设$\operatorname{rad}(d)$为整除$d$的所有素因子的乘积，则该条件为$r \operatorname{rad}(d) \mid q$。由@lem:anbv-phi-sum可知，这些$q \le Q$个$\frac{1}{\varphi(q)}$的和不超过$\frac{C(1 + L)}{\varphi(r) \, \varphi(\operatorname{rad}(d))}$。因此，@eq:anbv-mobius左边的值至多为
$$ C(1 + L) \sum_{d \le x} \frac{1}{\varphi(\operatorname{rad}(d))} \sum_{r \le Q} \frac{1}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, \max_{y \le x/d} |M(y, \chi)| . $$ {#eq:anbv-mobius-collected}
对于$d$的求和，我们利用
$$ K_0 = \sum_{d = 1}^\infty \frac{1}{\sqrt d \, \varphi(\operatorname{rad}(d))} = \prod_p \Big( 1 + \frac{1}{p - 1} \sum_{j \ge 1} p^{-j/2} \Big) = \prod_p \Big( 1 + \frac{1}{(p - 1)(\sqrt p - 1)} \Big) $$ {#eq:anbv-rad-sum}
是有限的，因为$\sum_p p^{-3/2}$收敛。

*第三步：大模数。* 对于$R_1 < r \le Q$，我们采用证明@thm:anbv-bombieri-vinogradov时第三步中的分块，现在改用$z = \frac xd$和@eq:anbv-mobius-mean。对于一个$d$，这些分块给出$O\big( (\frac{z}{R_1} + z^{5/6} L + z^{1/2} Q) L^4 \big)$。$d^{-1}$、$d^{-5/6}$和$d^{-1/2}$都不超过$d^{-1/2}$。因此由@eq:anbv-rad-sum可知，对$d$求和带来因子$K_0$，再乘以前面的$C(1 + L)$，得到$O\big( (\frac{x}{R_1} + x^{5/6} L + x^{1/2} Q) L^5 \big) = O_A(x L^{-A})$。

*第四步：小模数和小$d$。* 设$r \le R_1$且$d \le \sqrt x$，于是$z = \frac xd \ge \sqrt x$。我们断言，对所有$y \le z$有$|M(y, \chi)| = O_A\big( z \, e^{-\frac\kappa2 \sqrt L} \big)$。当$y < x^{1/4}$时这很显然，因为$|M(y, \chi)| \le x^{1/4} \le z x^{-1/4}$。当$x^{1/4} \le y \le z$时有$\log y \ge \frac L4$。当$x$较大时，有$r \le L^{A + 5} \le (4 \log y)^{A + 5} \le (\log y)^{A + 6}$，而@cor:ansg-mobius给出$O_A(y e^{-\kappa \sqrt{\log y}})$，其中$\sqrt{\log y} \ge \frac12 \sqrt L$。当$x$有界时，一切都显然成立。每个$r$至多有$\varphi(r)$个特征，所以在@eq:anbv-mobius-collected中这些项至多给出
$$ C(1 + L) \, R_1 \sum_{d} \frac{1}{\varphi(\operatorname{rad}(d))} \cdot O_A\Big( \frac xd \, e^{-\frac\kappa2 \sqrt L} \Big) = O_A(x L^{-A}) . $$

*第五步：小模数和大$d$。* 对于$d > \sqrt x$我们用$|M(y, \chi)| \le \frac xd \le x^{3/4} d^{-1/2}$。这些项至多给出$C(1 + L) R_1 K_0 x^{3/4} = O_A(x L^{-A})$。
:::

::: check chk:anbv-forms
1. 为什么$\pi(y; q, a) - \frac{\operatorname{li}(y)}{\varphi(q)}$在$y$较小时误差大小是1？为什么这在$q \le Q$的求和中没有坏处？
2. 从@eq:anbv-mobius-change计算模 6 的主特征对应的$M(6, \chi_0)$，再用定义验证。
:::
