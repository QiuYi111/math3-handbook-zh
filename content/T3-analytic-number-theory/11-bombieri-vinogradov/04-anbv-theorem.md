---
title: 定理
---

各部分都已就绪。导体分成若干范围，每个范围都有自己的工具。

::: theorem thm:anbv-bombieri-vinogradov (邦贝里与文诺格拉多夫)
设 $A > 0$ 和 $B = A + 5$。对所有 $x \ge 3$ 和所有 $Q \le \sqrt x \, (\log x)^{-B}$
$$ \sum_{q \le Q} \ \max_{y \le x} \ \max_{\gcd(a, q) = 1} \Big| \psi(y; q, a) - \frac{y}{\varphi(q)} \Big| = O_A\Big( \frac{x}{(\log x)^A} \Big) . $$ {#eq:anbv-bombieri-vinogradov}
该常数仅依赖于$A$，且此证明无法计算它。
:::

这就是 **Bombieri–Vinogradov 定理**。除对数的幂次以外，它达到了与广义黎曼假设相同的 $Q$。

::: proof
设 $L = \log x$，$R_1 = L^{A + 5}$，$1 \le Q \le \sqrt x \, L^{-B}$。左边是 $E^*(x, q)$ 之和。我们从 @eq:anbv-collected 出发，用 @lem:anbv-phi-sum 的第三部分估计其中的内层和，它至多为 $\frac{C(1 + L)}{\varphi(r)}$。共有三项贡献。

*第一步：约化的代价。* 它是 $2 Q L^2 \le 2 \sqrt x \, L^2 = O_A(x L^{-A})$。

*第二步：小导体。* 这些是 $r \le R_1$，其中主特征部分为 $r = 1$。模 $r$ 的本原特征至多有 $\varphi(r)$ 个，每个的权重为 $\frac{C(1 + L)}{\varphi(r)}$。由 @lem:anbv-small-conductors，取 $D = A + 5$，其贡献至多为 $R_1 \cdot C(1 + L) \cdot O_A\big( x e^{-\frac\kappa2 \sqrt L} \big) = O_A\big( x L^{A + 6} e^{-\frac\kappa2 \sqrt L} \big) = O_A(x L^{-A})$。

*第三步：大导体。* 其余部分是 $R_1 < r \le Q$。我们将它切成块 $R < r \le 2R$，每块有 $R = 2^i R_1 < Q$。在一块 $\frac{1}{\varphi(r)} \le \frac1R \cdot \frac{r}{\varphi(r)}$中。因此，该块最多贡献
$$ \frac{C(1 + L)}{R} \sum_{r \le 2R} \frac{r}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, \max_{y \le x} |\psi(y, \chi)| = O\Big( L^5 \Big( \frac xR + x^{5/6} + x^{1/2} R \Big) \Big) $$
用$\lfloor 2R \rfloor$代替$Q$代入@thm:anbv-vaughan-mean。现在把各块相加。数$\frac1R$和$R$构成等比数列，其和最多为$\frac{2}{R_1}$和$2Q$。块数是$O(L)$。大导体的贡献为
$$ O\Big( \frac{x L^5}{R_1} + x^{5/6} L^6 + x^{1/2} Q L^5 \Big) . $$ {#eq:anbv-large-conductors}
由$R_1$的选择，第一项是$x L^{-A}$。第二项是$O_A(x L^{-A})$。由$B$的选择，第三项至多是$x L^{5 - B} = x L^{-A}$。
:::

@fig:anbv-ranges展示了证明中每一步的作用。@eq:anbv-large-conductors的第三项使我们停在$\sqrt x$处。它来自大筛法中的项$Q^2$，该项统计了至一个常数的特征。对于$Q > \sqrt x$，项$Q^2$大于和的长度$x$，此时大筛法无法从中获益。第一项在另一端限制了我们：它仅在$r$大于$\log x$的某次幂时才有效。因此，大筛法在小导数情形下需要额外帮助。

::: figure fig:anbv-ranges {fig=t3-anbv-ranges width=0.95}
对数坐标上的导体$r$，各区间对应的工具：上限$(\log x)^{A + 5}$用 Siegel 和 Walfisz，然后用$U = x^{1/3}$和$U = x^{2/3} r^{-1}$的平均值定理。超过$\sqrt x$之后，界值比平凡界更差。
:::

## 可以计算什么

步骤1和步骤3中的常数最多依赖于$A$，且可以从证明中计算得出。在步骤2中，对不超过对数5次幂的模，我们使用了@thm:ansg-siegel-walfisz。那里的常数来自西格尔定理，而其证明无法算出它。因此，对给定的$x$和$Q$，该定理给不出具体的数。

::: remark rem:anbv-effective (一种有效形式)
至多有一个模有问题。由@thm:anzr-page，至多有一个模$r_1 \le R_1$、实零点$\beta_1 > 1 - \frac{c}{2 \log R_1}$的本原特征$\chi_1$。如果我们去掉所有是$r_1$倍数的$q$，那么$\chi_1$以及任何$\chi_1$的模都不会出现在步骤2中。对于其他$r \le R_1$，我们使用@thm:ansg-exceptional。那里的例外零点满足$\beta \le 1 - \frac{c}{2 \log R_1}$，其项最多为$\frac{x^\beta}{\beta} = O\big( x \exp(-\frac{cL}{2 \log R_1}) \big)$。这对每个$N$，这都是$O_{A,N}(x L^{-N})$，且常数可以计算。因此，去掉$r_1$的倍数后，定理是有效的。
:::

::: pitfall pit:anbv-empty-range
这个定理是关于大的$x$。对于$A = 1$，我们有$B = 6$。对于$x = 10^6$，这给出$(\log x)^6 = 6.95 \cdot 10^6$，而$\sqrt x$只有1000。那么没有$q$满足条件。第一个范围非空的$x > 3$大约是$9 \cdot 10^{19}$。$x = 10^6$的表不能说明这个定理。它表明事实比证明要好得多。
:::

一个更小的$B$是已知的，例如$B = A + \frac72$[@vaughan1975]，但在本章的应用中，$B$的值并不重要。$x$的指数$\frac12$很重要。

::: check chk:anbv-theorem
1. 带$A = 3$的定理给出哪些$B$？它对$x = e^{400}$，到多大的$Q$仍成立，以$e$的幂表示？
2. 为什么不能取$R_1 = 1$并省略第二步？
3. 设 $x \ge 3$ 和 $Q \le \sqrt x (\log x)^{-6}$。至多差一个常数，最多有多少个模 $q \in (\frac Q2, Q]$ 可以使 $E^*(x, q) > \frac{x}{Q \sqrt{\log x}}$ 成立？
:::
