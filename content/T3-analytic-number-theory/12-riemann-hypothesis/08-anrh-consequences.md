---
title: 两个推论，以及更多内容
---

该假设能在不提及零点的问题中给出很强的界。我们证明它的两个推论。一个是关于某个特征首次不取$1$的素数位置的界，另一个是最小二次非剩余的界。其余推论连同出处，我们只作陈述。

## 最小非剩余

设 $p$ 为奇素数。模 $p$ 的最小二次非剩余有多大？

::: theorem thm:anrh-ankeny (安肯尼)
设$\chi$是模$q$的特征，且$\chi \neq \chi_0$。假设$L(s, \chi)$满足$0 < \sigma < 1$的所有零点都有$\sigma = \frac12$。则存在素数$\ell$，满足$\ell \nmid q$、$\chi(\ell) \neq 1$，并且
$$ \ell \le C \log^2 q , $$ {#eq:anrh-ankeny}
其中$C$是一个绝对常数。
:::

::: proof
设$y \ge 2$，并假设对所有满足$\ell \nmid q$的素数$\ell \le y$，都有$\chi(\ell) = 1$。固定一个属于类$C^2$的权函数$w \ge 0$，它在$[\frac12, 1]$外为 0，且满足$W(1) = \int w(u) \, du = 1$。我们用两种方法计算和$\sum_n \chi(n) \Lambda(n) \, w(\frac ny)$。

*步骤 1：用素数。* 对所有与$q$互素的素数幂$n \le y$，都有$\chi(n) = 1$。整除$q$的素数的幂贡献$O(\log q \log y)$，如@eq:anxf-imprimitive所示。因此由素数定理，当$y \to \infty$时，该和为$y + o(y) + O(\log q \log y)$。

*步骤2：含零点的情况。* 让$\chi^*$为诱导出$\chi$的原始特征。它对$0 < \sigma < 1$具有相同的零点，将$\chi$替换为$\chi^*$需付出$O(\log q \log y)$。$w(\frac uy)$的梅林变换是$y^s W(s)$。由@eq:anxf-smooth-perron可知，$\chi^*$的和为
$$ - \frac{1}{2\pi i} \int_{2 - i\infty}^{2 + i\infty} \frac{L'}{L}(s, \chi^*) \, W(s) \, y^s \, ds . $$
我们把直线移到$\sigma = -\frac12$，如同@thm:anxf-smooth的证明中那样。在$1$处没有极点。带内的零点给出$-\sum_\rho W(\rho) y^\rho$，在$0$处可能存在的零点给出$O(1)$。在新直线上，由@eq:anxf-unit-interval-l和@eq:anxf-local-sum-l得$\frac{L'}{L}(s, \chi^*) = O(\log q(|t| + 2))$。由于在$W(s) = O(\frac{1}{1 + t^2})$处和在临界线上都有，积分是$O(y^{-1/2} \log q)$。所有$\rho$的实部都是$\frac12$，所以$\sum_\rho W(\rho) y^\rho = O\big( \sqrt y \sum_\rho \frac{1}{1 + \gamma_\rho^2} \big) = O(\sqrt y \log q)$。

*步骤 3：比较。* 合起来有$y + o(y) = O(\sqrt y \log q + \log q \log y) = O(\sqrt y \log q)$。所以存在绝对$y_0$，使$\sqrt y = O(\log q)$对$y \ge y_0$成立。这意味着$y = O(\log^2 q)$，对$y < y_0$也成立，因为$q \ge 3$。若$y = C \log^2 q$且$C$很大，就会产生矛盾。
:::

证明并不计算$C$。

::: corollary cor:anrh-nonresidue (最小二次非剩余)
如果广义黎曼假设成立，则模奇素数$p$的最小二次非剩余是$O(\log^2 p)$。
:::

::: proof
取$\chi(n) = \big( \frac np \big)$和$q = p$。定理中的素数$\ell$满足$\chi(\ell) = -1$。
:::

最小非剩余总是素数，因为剩余类的乘积仍是剩余类。设$n_p$为这个素数。在所有素数$100 < p \le 10^6$中，商$\frac{n_p}{\log^2 p}$在$p = 479$时最大。此时$n_p = 13$，且商为$0.3413$。由@thm:anls-linnik可知，即使没有任何假设，超出界$p^\varepsilon$的例外也很少。

- *常数*。Ankeny 在1952年证明了他的定理 [@ankeny1952]。1990年，Bach 在广义黎曼假设下明确指出 [@bach1990]：每个$(\mathbb{Z}/q\mathbb{Z})^\times$的真子群都遗漏一个素数$\ell < 2 \log^2 q$，并且遗漏一个具有$\ell \nmid q$和$\ell < 3 \log^2 q$的素数。2015年，Lamzouri、Li 和 Soundararajan 在相同的假设下证明了$n_p < \log^2 p$对所有素数$p \ge 5$成立 [@lamzourietal2015]。
- *米勒测试。* 若$n$是奇合数，则使$n$通过米勒–拉宾测试的底数都落在模$n$的一个真子群中。由 Bach 定理，存在底数$b < 2 \log^2 n$能证明$n$是合数。因此，关于模$n$特征性的广义假设给出了一种无随机性的多项式时间测试 [@miller1976]。

## 零点之间的距离

对$\alpha \in \mathbb{R}$，令
$$ F(\alpha, T) = \Big( \frac{T}{2\pi} \log T \Big)^{-1} \sum_{0 < \gamma, \gamma' \le T} T^{i\alpha(\gamma - \gamma')} \, \frac{4}{4 + (\gamma - \gamma')^2} . $$ {#eq:anrh-pair}
Montgomery 于 1973 年在黎曼假设下证明：对每个固定的$\alpha$，若$0 < |\alpha| < 1$，则当$T \to \infty$时，$F(\alpha, T) \to |\alpha|$ [@montgomery1973]。该定理仅当$r$的傅里叶变换在$(-1, 1)$外为 0 时，才说明$\sum r\big( (\gamma - \gamma') \frac{\log T}{2\pi} \big)$的性质。他的*猜想*是另一条陈述：对$|\alpha| \ge 1$，$F(\alpha, T) \to 1$。这将意味着归一化高度之差具有密度
$$ 1 - \Big( \frac{\sin \pi u}{\pi u} \Big)^2 . $$ {#eq:anrh-pair-density}
大随机厄米矩阵的特征值具有相同的密度。奥德利斯基的计算与之吻合良好 [@odlyzko1987]。

## 一个必须为零的常数

函数$\xi(\frac12 + \frac{iz}{2})$是一个傅里叶积分。在积分内引入因子$e^{tu^2}$，得到一族函数$H_t(z)$，其中$H_0(z) = \frac18 \xi(\frac12 + \frac{iz}{2})$。存在实数$\Lambda$，即*德布鲁因–纽曼常数*，使得$H_t$的所有零点都是实数当且仅当$t \ge \Lambda$ [@debruijn1950] [@newman1976]。黎曼假设等价于$\Lambda \le 0$。Rodgers 和 Tao 在 2020 年证明了$\Lambda \ge 0$ [@rodgerstao2020]，而已知$\Lambda \le 0.2$ [@platttrudgian2021]。

::: check chk:anrh-consequences
1. 为什么最小二次非剩余是素数？
2. @thm:anrh-ankeny的证明在哪里用到$\chi \neq \chi_0$？
3. @eq:anrh-pair-density中的哪一部分是定理？
:::
