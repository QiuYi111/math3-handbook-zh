---
title: 本章小结
---

- 次数为$n$的多项式$f \in K[x]$在$L$上分裂，是指它在$L$上等于常数乘$n$个一次因子的乘积（@def:splf-splits）。多项式$f$的分裂域是$f$在其中分裂、且其根生成该域的扩张（@def:splf-splitting-field）。
- 克罗内克的构造一次加入一个根，把它看作$K_{i-1}[x]/(p)$中的一个类。因此，每个多项式都有分裂域，其次数至多为$n!$（@thm:splf-existence）；其次数实际上整除$n!$。分裂域是有限扩张，因而是代数扩张。
- 在$\mathbb{Q}$上：$x^3 - 2$给出6次的$\mathbb{Q}(\sqrt[3]{2}, \omega)$，$x^4 - 2$给出8次的$\mathbb{Q}(\sqrt[4]{2}, i)$，$x^p - 1$给出$p - 1$次的$\mathbb{Q}(\zeta_p)$，$x^4 + 1$给出4次的$\mathbb{Q}(\zeta_8) = \mathbb{Q}(i, \sqrt 2)$，$x^3 - 3x + 1$给出3次的$\mathbb{Q}(2\cos\frac{2\pi}{9})$。
- 同构$\sigma \colon K \to K'$可延拓为$K(\alpha) \to K'(\alpha')$，当且仅当$\alpha'$是$m_\alpha^\sigma$的根；每个这样的根各对应一种延拓方式（@thm:splf-extension）。由归纳法，它可延拓为分裂域之间的同构，方式至多有$[L : K]$种；当根互不相同时，方式恰有$[L : K]$种（@thm:splf-uniqueness）。因此分歧域在同构意义下唯一。
- $L$的 K-自同构会置换域$L$中各多项式的所有根，而这些多项式的系数在$K$中；在分裂域上，这种置换唯一决定该自同构（@prop:splf-roots-permuted）。对于分裂域，$\lvert\operatorname{Aut}(L/K)\rvert \le [L : K]$，当根互不相同时取等号（@thm:splf-aut-bound）。
- $\operatorname{Aut}(\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}) \cong V_4$（通过符号变化），$\operatorname{Aut}(\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}) = 1$，以及$\operatorname{Aut}(\mathbb{Q}(\sqrt[3]{2}, \omega)/\mathbb{Q}) \cong S_3$，也就是三次单位根的三角形的对称（@prop:splf-cbrt2-s3）。
- 每个对称多项式都是基本对称多项式$e_1, \dots, e_n$的多项式，而且表示唯一（@thm:splf-symmetric-fundamental）。证明的做法是用$c\,e_1^{a_1 - a_2}\cdots e_n^{a_n}$消去最高次项。因此，方程$f \in K[x]$的根的对称表达式属于$K$；例如$x^3 + y^3 + z^3 = e_1^3 - 3e_1e_2 + 3e_3$。
- 牛顿恒等式$p_m - e_1p_{m-1} + \dots + (-1)^m m\,e_m = 0$可由$e_k$求出幂和，并可将幂和还原为@prop:splf-newton-identities。
- 结果式$\operatorname{Res}(f, g) = a^n\prod g(\alpha_i)$为零，当且仅当$f$和$g$有公共根；它是西尔维斯特矩阵的行列式。$\operatorname{Res}_x(f(x), g(y - x)) = \prod(y - \alpha_i - \beta_j)$（@prop:splf-resultant-sum），由此得到$y^6 - 6y^4 - 6y^3 + 12y^2 - 36y + 1$（$\sqrt 2 + \sqrt[3]{3}$）。

## 符号

| 符号 | 含义 | 小节 |
| --- | --- | --- |
| $f^\sigma$ | 多项式$f$的每个系数作用$\sigma$后所得的多项式 | @sec:splf-extend |
| $\operatorname{Aut}(L/K)$ | 域扩张$L/K$的K-自同构群 | @sec:splf-automorphisms |
| $e_k$ | $x_1, \dots, x_n$的第$k$个初等对称多项式 | @sec:splf-symmetric |
| $p_k$ | 幂和 $x_1^k + \dots + x_n^k$ | @sec:splf-symmetric |
| $\operatorname{Res}(f, g)$ | 两个多项式$f$和$g$的结果式 | @sec:splf-symmetric |
| $S(f, g)$ | 两个多项式$f$和$g$的西尔维斯特矩阵 | @sec:splf-symmetric |
