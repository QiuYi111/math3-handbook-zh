---
title: 本章小结
---

- $U(L) = T(L)/J$ 是由 $L$ 生成的代数，遵循规则 $xy - yx = [x, y]$ (@def:pbw-enveloping)。同态 $L \to A$ 以唯一方式扩展到 $U(L)$ (@thm:pbw-universal)，且 $L$-模是左 $U(L)$-模 (@prop:pbw-modules)。
- $U(L)$按词长进行滤过，而$S(L)$映射到$\operatorname{gr} U(L)$（@prop:pbw-surjection）。根据PBW定理，此映射是同构，且有序单项式是$U(L)$（@thm:pbw-theorem）的一组基。
- 所以 $L$ 在 $U(L)$（@cor:pbw-injective）中，$U(L)$没有零因子（@cor:pbw-domain），且 $\dim U_p(L) = \binom{n+p}{p}$ 对于 $\dim L = n$成立。
- $U(\mathfrak{sl}_2)$具有基底$f^ah^be^c$。在$\mathbb{C}$上，它的中心是$\mathbb{C}[c]$，其中$c = ef + fe + \tfrac12h^2$（@prop:pbw-center-sl2）。在特征$p$中，$e^p$、$f^p$和$h^p - h$也是中心的（@prop:pbw-char-p）。
- $\mathcal{L}(X)$的包络代数是自由代数$k\langle X \rangle$（@thm:pbw-free-envelope）。有$n$个字母时，$\ell_m = \frac1m\sum_{d \mid m} \mu(d)n^{m/d}$（@prop:pbw-witt）。
- 李代数$\langle X \mid R \rangle$是$\mathcal{L}(X)$的一个商代数，括号表给出了$\mathfrak{sl}_2$（@prop:pbw-sl2-presentation）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $U(L)$ | 李代数的普遍包络代数 $L$ | @sec:pbw-universal |
| $\iota$ | 从李代数到其普遍包络代数的映射 | @sec:pbw-universal |
| $U_p(L)$ | $U(L)$中由$L$的至多$p$个元素的乘积张成的空间 | @sec:pbw-filtrations |
| $\operatorname{gr} A$ | 过滤代数$A$的结合分次代数 | @sec:pbw-filtrations |
| $\mathcal{L}(X)$ | 集合$X$上的自由李代数；带下标$m$时，表示其$m$次部分 | @sec:pbw-free |
| $\ell_m$ | $n$个字母上的自由李代数中$m$次部分的维数 | @sec:pbw-free |
