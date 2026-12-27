---
title: 从等差数列到原始特征
---

模$q$的类$a$是特征的平均，其中大多数特征属于较小的模。

## 模 12 的四个字符

设 $\psi(y, \chi) = \sum_{n \le y} \Lambda(n) \chi(n)$。模 12 有四个字符，其中仅有一个是本原字符（@ex:anch-conductors）。其余的来自模 1、3 和 4 的本原字符，如 @fig:anbv-reduction所示。若将 $\chi$替换为它后面的本原字符 $\chi^*$，情况会如何变化？

::: figure fig:anbv-reduction {fig=t3-anbv-reduction width=0.9}
模 12 的四个特征，按行列出它们在 $1 \le n \le 12$ 处的取值；每个特征下面给出诱导它的本原特征及其导体。实心点表示 1，空心点表示 $-1$，小十字表示 0。阴影列是两行可能不同的 $n$。
:::

| $\chi$的导体 | $\psi(10^6, \chi)$ | $\psi(10^6, \chi^*)$ | 差值大小 |
| --- | --- | --- | --- |
| 1 | 999560.244 | 999586.597 | 26.353 |
| 3 | 715.697 | 715.004 | 0.693 |
| 4 | -835.822 | -835.822 | 0 |
| 12 | 386.774 | 386.774 | 0 |

$\chi$与$\chi^*$的求和仅在满足$\gcd(n, 12) > 1$的$n$处不同。在这些$n$中，只有 2 的幂和 3 的幂满足$\Lambda(n) \ne 0$。在$10^6$以内，2 的幂有 19 个，3 的幂有 12 个，且$19 \log 2 + 12 \log 3 = 26.353$。对于导体 3，只有 2 的幂起作用，符号为$-1, 1, -1, \dots$，只剩下一项$\log 2$。

::: lemma lem:anbv-reduction (降阶为原始特征)
设 $q \ge 1$ 和 $y \ge 1$。

1. 设$\chi$为模$q$的特征，$\chi^*$为诱导它的本原特征。则
$$ |\psi(y, \chi) - \psi(y, \chi^*)| \le \sum_{p \mid q} \Big\lfloor \frac{\log y}{\log p} \Big\rfloor \log p \le \omega(q) \log y = O(\log^2 qy) . $$ {#eq:anbv-change}
2. 设 $\gcd(a, q) = 1$。则
$$ |E(y; q, a)| \le \frac{1}{\varphi(q)} \Big( |\psi(y) - y| + \sum_{\chi \ne \chi_0} |\psi(y, \chi^*)| \Big) + \omega(q) \log y . $$ {#eq:anbv-class-bound}
求和遍历模 $q$的非主特征。
:::

::: proof
1. 设$r$为$\chi$的导体。当$\gcd(n, q) = 1$时，有$\chi(n) = \chi^*(n)$。当$\gcd(n, q) > 1$时，有$\chi(n) = 0$，且$|\chi^*(n)| \le 1$。若再有$\Lambda(n) \ne 0$，则$n$是素数$p \mid q$的幂。不超过$y$的这种幂共有$\lfloor \frac{\log y}{\log p} \rfloor$个，每个都有$\Lambda(n) = \log p$。这给出前两个界。由于$2^{\omega(q)} \le q$，最后一个界不超过$\frac{\log q \, \log y}{\log 2}$。

2. 在@eq:anch-class-sum中取$n \le y$上的$c_n = \Lambda(n)$和$n > y$上的$c_n = 0$，得
$$ E(y; q, a) = \frac{1}{\varphi(q)} \Big( \psi(y, \chi_0) - y + \sum_{\chi \ne \chi_0} \overline{\chi(a)} \, \psi(y, \chi) \Big) . $$ {#eq:anbv-class-formula}
主项$y$属于主特征。$\chi_0$背后的本原特征是模 1 的特征 1，且$\psi(y, 1) = \psi(y)$。我们把$\varphi(q)$个求和逐个换成对应本原特征的求和。由第一部分，每一步的代价至多为$\omega(q) \log y$，而因子$\frac{1}{\varphi(q)}$把总代价化为这样一项。最后$|\overline{\chi(a)}| = 1$。
:::

@eq:anbv-class-bound右边不再包含$a$。因此从此时起，对$a$的最大化不再产生任何成本。

## 按导体汇集

现在对$q \le Q$求和。模$r$的本原特征$\chi$恰好诱导出每个倍数$q$的模$r$的一个特征，而每个模$q$的特征也恰好来自一个本原特征（@thm:anch-primitive）。所以，对每个满足$r \mid q$的$q \le Q$，$\chi$出现一次，并带上因子$\frac{1}{\varphi(q)}$。当$1 \le Q \le x$、$x \ge 2$时，有$\omega(q) \log y \le \frac{\log^2 x}{\log 2} \le 2 \log^2 x$，于是得到
$$ \sum_{q \le Q} E^*(x, q) \le \max_{y \le x} |\psi(y) - y| \sum_{q \le Q} \frac{1}{\varphi(q)} + \sum_{1 < r \le Q} \Big( \sum_{\substack{q \le Q \\ r \mid q}} \frac{1}{\varphi(q)} \Big) {\sum_{\chi \bmod r}}^{\!\!*} \, \max_{y \le x} |\psi(y, \chi)| + 2 Q \log^2 x . $$ {#eq:anbv-collected}
第一项是主部，其中$r = 1$。

对$r$的倍数求和有多大？当$r = 1$时，分别为$Q = 10, 100, 1000$。每当$Q$增大 10 倍，它就依次增长 4.3 和 4.5，所以它看起来像$c \log Q$，其中$c$约为 1.94。

::: lemma lem:anbv-phi-sum (欧拉函数的求和)
设
$$ C = \sum_{d = 1}^\infty \frac{\mu(d)^2}{d \, \varphi(d)} = \prod_p \Big( 1 + \frac{1}{p(p - 1)} \Big) = \frac{\zeta(2) \zeta(3)}{\zeta(6)} = 1.9436\ldots $$ {#eq:anbv-constant}
对所有实数$K \ge 1$和$Q \ge 1$以及所有整数$r \ge 1$

1. $\displaystyle \sum_{k \le K} \frac{k}{\varphi(k)} \le CK$;
2. $\displaystyle \sum_{k \le K} \frac{1}{\varphi(k)} = C \log K + O(1)$，且该和至多为$C(1 + \log K)$；
3. 当$r \le Q$时，$\displaystyle \sum_{q \le Q, \, r \mid q} \frac{1}{\varphi(q)} \le \frac{C}{\varphi(r)} \Big( 1 + \log \frac Qr \Big)$；当$r > Q$时，该和为空。
:::

::: proof
*常数。* 我们有 $\varphi(d)^2 \ge \frac d2$。两边在因子 $\frac12$下是乘性的，且 $\frac{\varphi(p^j)^2}{p^j} = p^{j - 2}(p - 1)^2$。这至少为 1，除了 $p^j = 2$，此时为 $\frac12$。所以 $\frac{1}{d \, \varphi(d)} \le \sqrt2 \, d^{-3/2}$，级数收敛。该乘积是其欧拉乘积（@thm:ands-euler-product），由函数 $\zeta$给出的值为 @exr:anbv-zeta-product。

*第 1、2 部分。* 由$\frac{k}{\varphi(k)} = \prod_{p \mid k} \big( 1 + \frac{1}{p - 1} \big)$得到$\frac{k}{\varphi(k)} = \sum_{d \mid k} \frac{\mu(d)^2}{\varphi(d)}$。不超过$K$的$d$的倍数至多有$\frac Kd$个，所以第一个和至多为$\sum_d \frac{\mu(d)^2}{\varphi(d)} \cdot \frac Kd = CK$。对第二个和，写成$k = dm$：
$$ \sum_{k \le K} \frac{1}{\varphi(k)} = \sum_{k \le K} \frac1k \sum_{d \mid k} \frac{\mu(d)^2}{\varphi(d)} = \sum_{d \le K} \frac{\mu(d)^2}{d \, \varphi(d)} \sum_{m \le K/d} \frac1m . $$
内层和至多为$1 + \log K$，这就证明了该界。由@prop:ands-basic-sums也可知它等于$\log K - \log d + O(1)$。带$\log d$的项和带$O(1)$的项加起来等于$O(1)$，因为$\sum d^{-3/2} \log d$收敛。因子$\log K$等于$C$减去一个尾部，而该尾部为$O(K^{-1/2})$，且$K^{-1/2} \log K$有界。

*第 3 部分。* 写成$q = rk$，其中$k \le \frac Qr$。在$\varphi(rk) = rk \prod_{p \mid rk} (1 - \frac1p)$中，每个整除$rk$的素数都整除$r$或$k$，所以$\varphi(rk) \ge \varphi(r) \varphi(k)$。其余部分就是第 2 部分的界，取$K = \frac Qr$。
:::

所以模$r$的本原特征以权重$\frac{1}{\varphi(r)}$计入，充其量差一个对数因子；这样的特征至多有$\varphi(r)$个。

## 小导体

对于$r \le (\log x)^D$我们使用西格尔与瓦尔菲茨定理，且需要它对所有$y \le x$成立。对于小的$y$，条件$r \le (\log y)^D$可能不成立，但此时平凡界已足够。

::: lemma lem:anbv-small-conductors (小导体)
设$D > 0$，并设$\kappa$是@eq:ansg-kappa中的常数。当$x \ge 3$、$1 < r \le (\log x)^D$时，对每个模$r$的本原特征$\chi$，
$$ \max_{1 \le y \le x} |\psi(y, \chi)| = O_D\big( x \, e^{-\frac\kappa2 \sqrt{\log x}} \big) , \qquad \max_{1 \le y \le x} |\psi(y) - y| = O_D\big( x \, e^{-\frac\kappa2 \sqrt{\log x}} \big) . $$ {#eq:anbv-small-conductors}
这个证明无法计算出大$D$时的常数。
:::

::: proof
设$L = \log x$。当$L < 2^{D + 1} + 3$时，量$x$被一个依赖于$D$的常数所界定，结论显然成立。所以设$L \ge 2^{D + 1} + 3$。

*小的$y$。* 当$y < \sqrt x$时，我们使用$\sum_{n \le y} \Lambda(n) \le 4y$（@thm:cheb-bounds）。两个左端都至多为$5 \sqrt x$。由于$\kappa \le \frac12$且$L > 1$，我们有$\frac\kappa2 \sqrt L \le \frac L2$，以及$\sqrt x \le x e^{-\frac\kappa2 \sqrt L}$。

*大 $y$。* 对 $\sqrt x \le y \le x$，我们有 $\log y \ge \frac L2 \ge 2^D$。因此 $r \le L^D \le 2^D (\log y)^D \le (\log y)^{D + 1}$，取 @thm:ansg-siegel-walfisz与 $A = D + 1$得到 $\psi(y; r, a) = \frac{y}{\varphi(r)} + O_D(y e^{-\kappa \sqrt{\log y}})$。对 $r = 1$，这就是第二个结论。对 $r > 1$，值 $\chi(a)$在模 $r$的各类上总和为 0，所以
$$ \psi(y, \chi) = \sum_{\substack{a \bmod r \\ \gcd(a, r) = 1}} \chi(a) \Big( \psi(y; r, a) - \frac{y}{\varphi(r)} \Big) = O_D\big( \varphi(r) \, y \, e^{-\kappa \sqrt{\log y}} \big) . $$
这里 $y \le x$，和 $\sqrt{\log y} \ge \sqrt{L/2} \ge 0.7 \sqrt L$。因子 $\varphi(r) \le L^D$ 是 $O_D(e^{0.2 \kappa \sqrt L})$。合起来我们得到指数 $-0.5 \kappa \sqrt L$。
:::

比 $\log x$ 的幂还大的导体仍需保留。

::: check chk:anbv-reduction
1. 模 8 的哪些特征不是本原的？它们的导体各是多少？
2. 为什么@eq:anbv-change对主特征成立？
3. 计算 $\sum_{q \le 12, \, 3 \mid q} \frac{1}{\varphi(q)}$，并与 $\frac{1}{\varphi(3)} \sum_{k \le 4} \frac{1}{\varphi(k)}$ 比较。
:::
