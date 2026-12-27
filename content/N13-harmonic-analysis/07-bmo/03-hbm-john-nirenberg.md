---
title: John–Nirenberg 不等式
---

若$|f - f_Q|$在$Q$上的平均值至多为$1$，则马尔可夫不等式给出$Q$中满足$|f - f_Q| > \alpha$的部分至多为$\frac1\alpha |Q|$。但BMO中的函数在$Q$内的所有立方体上也满足这样的界。因此该部分呈指数衰减，就像@eq:hbm-log-levels中的对数那样。

对立方体$Q$，设$\mathcal{D}(Q)$为$Q$的家族，包括它的$2^n$个子立方体（把它分成边长为$\frac12 \ell(Q)$的立方体所得的）、子立方体的子立方体，依此类推。若$Q$是二进立方体，这些就是位于$Q$内的二进立方体。

::: theorem thm:hbm-john-nirenberg (John–Nirenberg 不等式) {lean="none: the dyadic case is new and can go to the Lean file of the volume; Mathlib has no BMO"}
设$Q$为立方体，设$f \in L^1(Q)$，并设$A > 0$满足：对所有$R \in \mathcal{D}(Q)$有$\frac{1}{|R|} \int_R |f - f_R| \, dx \le A$。则对所有$\alpha > 0$，
$$ |\{ x \in Q : |f(x) - f_Q| > \alpha \}| \le e \, \exp\Big( - \frac{\alpha}{2^n e A} \Big) \, |Q| . $$ {#eq:hbm-john-nirenberg}
特别地，若这些数有限且不为$0$，则可取$A = \lVert f \rVert_{\mathrm{BMO}}$（对所有立方体$Q$成立），以及$A = \lVert f \rVert_{\mathrm{BMO}_d}$（对所有二进立方体$Q$成立）。
:::

这就是**John–Nirenberg 不等式**。其思路是反复选取停时立方体。设$A = 1$。从$Q$向下走，直到$|f - f_Q|$的平均值超过$e$。停时立方体$Q_j$至多占$Q$的$\frac1e$部分，且从$Q$到$Q_j$，$f$的平均值至多变化$2^n e$。在每个$Q_j$中问题重新开始（@fig:hbm-john-nirenberg）。因此，每走一步（长度$2^n e$，在$\alpha$中），就损失一个因子$\frac1e$。

::: figure fig:hbm-john-nirenberg {fig=n13-hbm-john-nirenberg width=0.95}
单位正方形$Q$中停时立方体的前两代。该函数是$\log |x - p| + \log |x - q|$的倍数，且$A = 1$。为看得更清楚，高度用$1.4$代替$e$，所以每一代至多占前一代的$\frac{1}{1.4}$部分。左：立方体$Q_j$在$Q$中。右：位于立方体$Q_j$中的第二代立方体。
:::

::: proof
将$f$除以$A$。因此可设$A = 1$。对$\alpha \ge 0$，设$F(\alpha)$为$|R|^{-1} \, |\{ x \in R : |f(x) - f_R| > \alpha \}|$在$R \in \mathcal{D}(Q)$上的上确界。则$F(\alpha) \le 1$。我们来证明
$$ F(\alpha) \le \frac1e \, F(\alpha - 2^n e) \qquad (\alpha \ge 2^n e) . $$ {#eq:hbm-jn-step}

*停时立方体。* 固定$R \in \mathcal{D}(Q)$。设$R_1, R_2, \dots$为$\mathcal{D}(R)$中使$|f - f_R|$的平均值高于$e$的极大立方体。它们除零测集外互不相交。$R$不在其中，因为它的平均值至多为$1$。所以$R_j$的父立方体也在$\mathcal{D}(R)$中，且其平均值至多为$e$。因此$|f - f_R|$在$R_j$上的平均值高于$e$且至多为$2^n e$。第一个界给出
$$ \sum_j |R_j| \le \frac1e \int_R |f - f_R| \, dx \le \frac1e |R| . $$ {#eq:hbm-jn-measure}
第二个界给出$|f_{R_j} - f_R| \le 2^n e$。如同@eq:hmx-stopping-outside，在$R$上除去立方体$R_j$后，$|f - f_R| \le e$几乎处处成立。

*步骤。* 设$\alpha \ge 2^n e$。由$\alpha \ge e$，几乎所有满足$|f(x) - f_R| > \alpha$的$x \in R$都落在某个$R_j$中。在那里有$|f(x) - f_{R_j}| > \alpha - 2^n e$。由$R_j \in \mathcal{D}(Q)$，这在$R_j$中测度至多为$F(\alpha - 2^n e) |R_j|$的部分上成立。对$j$和@eq:hbm-jn-measure求和得
$$ |\{ x \in R : |f(x) - f_R| > \alpha \}| \le F(\alpha - 2^n e) \sum_j |R_j| \le \frac1e \, F(\alpha - 2^n e) \, |R| . $$
除以$|R|$，并对$R$取上确界。

*结尾。* 设$\alpha > 0$，设$k \ge 0$为$\frac{\alpha}{2^n e}$的整数部分。我们将@eq:hbm-jn-step用$k$次，然后再用$F \le 1$。由于$k > \frac{\alpha}{2^n e} - 1$，得到$F(\alpha) \le e^{-k} \le e \, \exp(-\frac{\alpha}{2^n e})$。对$R = Q$，这就是结论。
:::

为何是高度 $e$？具有高度 $s > 1$时，证明得到衰减率 $\frac{\log s}{2^n s}$，且在 $s = e$处取得最大值。

## 所有指数都等价

::: corollary cor:hbm-lp-norms (指数与指数函数) {lean="none: new; Mathlib has no BMO"}
设$f \in \mathrm{BMO}(\mathbb{R}^n)$。

1. 对于$1 \le p < \infty$和$C_p = 2^n e \, (e \, \Gamma(p + 1))^{1/p}$
$$ \lVert f \rVert_{\mathrm{BMO}} \le \sup_Q \Big( \frac{1}{|Q|} \int_Q |f - f_Q|^p \, dx \Big)^{1/p} \le C_p \, \lVert f \rVert_{\mathrm{BMO}} . $$ {#eq:hbm-lp-norms}
2. 设 $\lVert f \rVert_{\mathrm{BMO}} > 0$。对于 $0 < c < \frac{1}{2^n e \lVert f \rVert_{\mathrm{BMO}}}$ 和每一个立方体 $Q$，满足 $a = 2^n e \, c \, \lVert f \rVert_{\mathrm{BMO}} < 1$，
$$ \frac{1}{|Q|} \int_Q e^{c |f - f_Q|} \, dx \le 1 + \frac{e a}{1 - a} . $$ {#eq:hbm-exponential}
所以$e^{c|f|}$在每个立方体上可积。
:::

::: proof
设$\lVert f \rVert_{\mathrm{BMO}} > 0$，设$b = 2^n e \lVert f \rVert_{\mathrm{BMO}}$，设$d(\alpha)$为$Q$中$|f - f_Q| > \alpha$的份额。由@eq:hmx-layer-cake和@thm:hbm-john-nirenberg
$$ \frac{1}{|Q|} \int_Q |f - f_Q|^p \, dx = \int_0^\infty p \alpha^{p-1} d(\alpha) \, d\alpha \le e \int_0^\infty p \alpha^{p-1} e^{-\alpha/b} \, d\alpha = e \, \Gamma(p + 1) \, b^p . $$
这是第一部分的右半部分。左半部分是霍尔德不等式。同样地，利用$t = e^{c \alpha} - 1$，$e^{c|f - f_Q|} - 1$的平均值是
$$ \int_0^\infty c \, e^{c \alpha} d(\alpha) \, d\alpha \le e c \int_0^\infty e^{(c - 1/b) \alpha} \, d\alpha = \frac{e c}{1/b - c} = \frac{e a}{1 - a} . $$
最后 $e^{c|f|} \le e^{c|f_Q|} e^{c|f - f_Q|}$。
:::

第2部分的逆命题也成立。如果$e^{c|f - f_Q|}$的平均值对某个$c > 0$有上界$K$，则$c \, |f - f_Q| \le e^{c|f - f_Q|}$给出$\lVert f \rVert_{\mathrm{BMO}} \le \frac Kc$。对数表明，不可能有比指数更优的上界。在N11，第7.7节中，相同的立方选择在哈纳克不等式证明的一个步骤中给出了类似@eq:hbm-exponential的上界。

这个界限与真实份额有多接近？@fig:hbm-decay将其与三个函数进行比较。

::: figure fig:hbm-decay {fig=n13-hbm-decay width=0.95}
$[0, 1)$中满足$|f - f_Q| > \alpha$的部分（对数刻度），取$Q = [0, 1)$，并对在$\mathcal{D}(Q)$上满足$\lVert f \rVert_{\mathrm{BMO}_d} = 1$的三个函数。第一个是$\log x$的倍数。第二个是一个函数的周期希尔伯特变换的倍数，该函数在$64$个等长区间上随机取值$1$和$-1$。第三个是Haar函数的随机和的倍数。直线是界@eq:hbm-john-nirenberg。
:::

对$(0, 1)$上的$f = \log x$，可取$A = \frac2e$。这是区间$(0, 2^{-j})$上的平均振荡。在$\mathcal{D}(Q)$的每个其他区间上，函数至多变化$\log 2$，所以其平均振荡至多为$\frac12 \log 2 < \frac2e$。该界以速率$\frac{1}{2eA} = \frac14$衰减，而真实衰减速率是$1$。

::: check chk:hbm-john-nirenberg
1. 设$n = 1$，且$\lVert f \rVert_{\mathrm{BMO}} = 1$。对哪些$\alpha$，@eq:hbm-john-nirenberg能给出信息？
2. 证明中在哪里使用了小立方体的平均振荡的界？
3. 计算$|\log x + 1|^2$在$(0, 1)$上的平均值，并与$(\frac2e)^2$进行比较。
:::
