---
title: 本章小结
---

- 模$q$有$\varphi(q)$个特征，它们构成一个群（@thm:anch-count）。正交关系挑出一个剩余类（@thm:anch-orthogonality）。
- 每个特征都由一个本原特征$\chi^*$诱导得到。其模数称为导子（@thm:anch-primitive）。诱导特征的L函数等于$\chi^*$的L函数去掉$p \mid q$处的欧拉因子（@eq:anch-l-induced）。
- 模大于$1$的实本原特征是$\chi_D$，每个基本判别式$D$对应一个（@thm:anch-real-characters）。
- 对于原始特征 $\sum_n \chi(n) e(\frac{an}{q}) = \bar\chi(a) g(\chi)$，对所有 $a$成立，且 $|g(\chi)| = \sqrt q$（@thm:anch-gauss-sum）。对于 $\chi_D$，它是 $\sqrt D$ 或 $i \sqrt{|D|}$（@cor:anch-real-gauss）。
- 对于 $\chi \neq \chi_0$，一个区间上的 $\chi(n)$ 之和的绝对值小于 $2 \sqrt q \log q$（@thm:anch-polya-vinogradov）。
- 当$\chi \neq \chi_0$时，$L(s, \chi)$是整函数，它是$\varphi(q)$个Hurwitz ζ函数的线性组合（@prop:anch-continuation）。在$\sigma = 1$附近，$L$为$O(\mathcal{L})$，$L'$为$O(\mathcal{L}^2)$（@prop:anch-near-one）。
- 对于本原特征$\chi$，$\xi(s, \chi) = W(\chi) \, \xi(1 - s, \bar\chi)$，其中$|W(\chi)| = 1$（@thm:anch-functional-equation）；并且$W(\chi_D) = 1$（@cor:anch-real-root-number）。临界带内的零点关于临界线对称（@prop:anch-zeros）。对于$q > 1$，$\xi(s, \chi)$是这些零点的乘积，且$\operatorname{Re} B(\chi) = -\sum_\rho \operatorname{Re} \frac1\rho$（@thm:anch-product）。所以$\frac{L'}{L}$的实部不含$B(\chi)$（@cor:anch-log-derivative）。
- 在临界线上，对于$\chi$，有$L(s, \chi) = O_\varepsilon((q (|t| + 2))^{1/4 + \varepsilon})$（@prop:anch-convexity）。

## 符号

| 符号 | 含义 | 章节 |
|---|---|---|
| $\chi_0$ | 模$q$的主特征 | 4.2 |
| $\chi^*$，$f$ | 诱导出$\chi$的本原特征，以及它的模数，即导子 | 4.3 |
| $\varphi^*(q)$ | 模 $q$ 的本原特征个数 | 4.3 |
| $\chi_D$ | 判别式为$D$的实本原特征 | 4.4 |
| $g(\chi)$ | $\chi$的高斯和 | 4.5 |
| $L(s, \chi)$ | $\chi$ 的 L 函数 | 4.6 |
| $\zeta(s, a)$ | Hurwitz ζ函数 | 4.6 |
| $\mathcal{L}$ | $\log(q (\lvert t \rvert + 2))$ | 4.6 |
| $a$ | 偶特征时取$0$，奇特征时取$1$ | 4.7 |
| $W(\chi)$ | $\chi$的根数 | 4.7 |
| $\theta(t, \chi)$ | $\chi$的θ函数 | 4.7 |
| $\xi(s, \chi)$ | 完备的L函数 | 4.7 |
| $B(\chi)$ | 积中的常数 | 4.8 |
| $Z(t, \chi)$ | $\chi$ 的 Hardy 函数 | 4.9 |
