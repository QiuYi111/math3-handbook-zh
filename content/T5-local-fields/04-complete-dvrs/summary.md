---
title: 本章小结
---

- 在完备离散赋值环上，$M/\pi M$中生成元的提升能生成每个分离模$M$（@lem:lcdv-generators）。所以，乘积$w_i\Pi^j$构成更大环（@prop:lcdv-larger-ring）的一组基，而特征为$0$的局部域是$\mathbb{Q}_p$的有限扩张，次数为$e_Kf$（@prop:lcdv-over-qp）。
- 对特征为$p$的完美剩余域，存在唯一的乘法代表元选取，即$[a] = \lim x_n^{p^n}$（@thm:lcdv-teichmuller）。对有限域而言，这些就是$0$以及$q - 1$个与$p$互素的单位根（@cor:lcdv-teichmuller-finite）。
- 若$K$与$k$具有相同的特征，且$k$是完美的，则$K \cong k((t))$（@thm:lcdv-equal-characteristic）。在特征$p$时，系数域是唯一的。
- 有$U_K/U_K^{(1)} \cong k^\times$，并且对$n \geq 1$有$U_K^{(n)}/U_K^{(n + 1)} \cong k$（@prop:lcdv-filtration）。
- 取$p$次幂会把级别为$n$的元素映到级别$\min(pn, n + e_K)$，但临界级别$\frac{e_K}{p - 1}$除外（@lem:lcdv-p-power）。只有在临界级别处，才会出现阶为$p$的单位根（@cor:lcdv-p-roots）。
- 在混合特征情形下，$\log$是$U_K^{(1)}$上的同态。它的核是由阶为$p$的幂的单位根组成的群；而对$n > \frac{e_K}{p - 1}$，对数是同构$U_K^{(n)} \to \mathfrak{m}_K^n$，其逆映射为$\exp$（@thm:lcdv-log-exp）。
- 在特征 $0$时，我们有 $U_K^{(1)} \cong \mu_{p^r} \times \mathbb{Z}_p^d$，其中包含 $d = [K : \mathbb{Q}_p]$（@thm:lcdv-units-zero）。在特征 $p$时，它是可数多个 $\mathbb{Z}_p$ 的乘积（@thm:lcdv-units-p）。
- 若特征不整除$m$，则$m$次幂在$K^\times$中的指数为$m\lvert \mu_m(K) \rvert/\lvert m \rvert_K$（@thm:lcdv-power-index）。当$q$为奇数时，有$4$个平方类；对$\mathbb{Q}_2$的次数为$d$的扩张，有$2^{d + 2}$个平方类。
- 局部域是$\mathbb{Q}_p$的有限扩张，或是域$\mathbb{F}_q((t))$（@thm:lcdv-classification）。
- $\log$的级数有$T$项，需要多取$\log_pT$位数字，并向下取整（@alg:lcdv-log）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $e_K$ | $K$的绝对分歧指数，即$p$的赋值 | @sec:lcdv-modules |
| $[a]$ | 元素$a$在剩余域中的Teichmüller代表 | @sec:lcdv-teichmuller |
| $U_K^{(n)}$ | 第$n$个高阶单位群，即在模一个素元的$n$次幂下等于 1 的单位 | @sec:lcdv-filtration |
| $\log u$ | 主单位的 $p$-进对数 $u$ | @sec:lcdv-logarithm |
| $\exp x$ | $p$-进指数，当$x$的赋值很大时，$x^n/n!$的和 | @sec:lcdv-logarithm |
| $\mu_m(K)$ | $K$中满足$x^m = 1$的元素$x$构成的群 | @sec:lcdv-powers |
