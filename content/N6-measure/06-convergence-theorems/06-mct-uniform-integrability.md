---
title: 一致可积性
---

控制收敛性要求一个可积函数支配整个序列。这通常过于苛刻。在$(0, 1]$中，设
$$ u_n = (n + 1) \, \mathbf{1}_{(1/(n + 1), 1/n]} \qquad (n \ge 1). $$
然后在每一点处有$u_n \to 0$，且有$\int u_n = (n + 1) \big(\frac1n - \frac{1}{n + 1}\big) = \frac1n \to 0$。因此积分收敛到极限函数的积分。但最小包络是$k + 1$在$(\frac{1}{k + 1}, \frac1k]$上，至少为$\frac1x$，其积分是$\sum_k \frac1k = \infty$。占优收敛无法看到这一点。本节的条件可以做到。

## 定义

$|f|$在水平线$M$上方的质量为$\int_{\{|f| > M\}} |f| \, d\mu$。对一个可积的$f$，当$M \to \infty$趋近于某值时，它趋于$0$，由@thm:mct-dominated与包络$|f|$相关。一致可积要求整个族中的每一个成员都以相同速率满足这一趋势。

::: definition def:mct-uniformly-integrable
一个在$X$上可积的函数族$\mathcal{F}$是**一致可积**的，如果
$$ \tau(M) = \sup_{f \in \mathcal{F}} \int_{\{|f| > M\}} |f| \, d\mu \to 0 \quad \text{as } M \to \infty. $$ {#eq:mct-tail}
我们称$\tau$为$\mathcal{F}$的尾函数。
:::

@fig:mct-tails画出了序列$(u_n)$和@sec:mct-escape的尖峰$t_n = n \mathbf{1}_{(0, 1/n)}$的尾函数。

::: figure fig:mct-tails {fig=n6-mct-tails width=0.9}
$\tau(M)$是两个序列在$(0, 1]$上的尾函数@eq:mct-tail。对于尖峰$t_n$，当$t_n$满足$n > M$时，它在$M$以上的质量就是其全部质量$1$，因此$\tau(M) = 1$。对于序列$u_n$，只有在$n + 1 > M$成立时，$u_n$在$M$以上的质量才非零，而且这些质量$\frac1n$很小，所以对$M \ge 1$有$\tau(M) = \frac{1}{\lfloor M \rfloor}$。
:::

所以$(u_n)$一致可积，而尖峰不一致可积。下面三条性质给出更多例子。

- 以可积函数$g$为包络的族一致可积，因为$\int_{\{|f| > M\}} |f| \le \int_{\{g > M\}} g \to 0$。
- 若$\mu(X) < \infty$且$\sup_f \int |f|^2 = C < \infty$，则该族一致可积。在$\{|f| > M\}$上，有$|f| \le \frac{|f|^2}{M}$，所以$\tau(M) \le \frac{C}{M}$。
- 若$\mu(X) < \infty$，则一致可积族有积分上界：取$M$使$\tau(M) \le 1$，则族中每个$f$都满足$\int |f| \le M \mu(X) + 1$。

尖峰表明，仅有$\int |f|$的界不能保证一致可积。

## 维塔利定理

::: theorem thm:mct-vitali (维塔利收敛定理)
设 $\mu(X) < \infty$，设 $(f_n)$为一列可测函数，且在几乎处处意义下一致可积，设 $f$为可测函数，且在几乎处处意义下满足 $f_n \to f$。则 $f$可积，且
$$ \int |f_n - f| \, d\mu \to 0, \qquad \text{so} \qquad \int f_n \, d\mu \to \int f \, d\mu . $$
:::

::: proof
由上面第三条性质，对每个$n$有$\int |f_n| \le C$。对$|f_n|$用 Fatou 引理（@thm:mct-fatou），得$\int |f| \le \liminf_n \int |f_n| \le C$。所以$f$可积。

设$M > 0$，令$\varphi_M(y) = \max(-M, \min(y, M))$把数值截断到水平$\pm M$。则$|y - \varphi_M(y)| \le |y| \mathbf{1}_{\{|y| > M\}}$，由三角不等式得
$$ |f_n - f| \le |f_n| \mathbf{1}_{\{|f_n| > M\}} + |\varphi_M(f_n) - \varphi_M(f)| + |f| \mathbf{1}_{\{|f| > M\}} . $$
设$\varepsilon > 0$。取足够大的$M$，使$\tau(M) < \varepsilon$且$\int_{\{|f| > M\}} |f| < \varepsilon$。第二个选择能做到，是因为$f$可积。中间项几乎处处趋于$0$：一方面$\varphi_M$连续，另一方面它不超过$2M$。由$\mu(X) < \infty$和@cor:mct-bounded，得$\int |\varphi_M(f_n) - \varphi_M(f)| \to 0$。所以
$$ \limsup_n \int |f_n - f| \le \varepsilon + 0 + \varepsilon . $$
由于$\varepsilon$是任意的，因此$\int |f_n - f| \to 0$。最后，$|\int f_n - \int f| \le \int |f_n - f|$。
:::

定理需要$\mu(X) < \infty$。在$[0, \infty)$上，平台$w_n = \frac1n \mathbf{1}_{[0, n]}$在$M \ge 1$时满足$\tau(M) = 0$，但$\int w_n = 1$且$w_n \to 0$。逆命题也成立：若$\mu(X) < \infty$，$f_n \to f$几乎处处成立，且所有函数都可积，则$\int |f_n - f| \to 0$蕴含$(f_n)$一致可积（@exr:mct-vitali-converse）。所以，在有限测度空间上，一致可积正是恰当的条件。

::: check chk:mct-uniform-integrability
1. 求有限测度空间上族$\{\mathbf{1}_A : A \in \mathcal{A}\}$的尾函数。
2. $\{n \mathbf{1}_{(0, 1/n^2)} : n \ge 1\}$在$(0, 1]$上是否一致可积？用上面的第二条性质。
3. 为什么@thm:mct-vitali的证明对$w_n$这样的平台不成立？
:::
