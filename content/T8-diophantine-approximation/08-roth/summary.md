---
title: 本章小结
---

- 对代数无理数$\alpha$和$\varepsilon > 0$，只有有限多个分数满足$\lvert\alpha - p/q\rvert < q^{-2-\varepsilon}$（@thm:drot-roth）。
- 权重为$1/d_1, \dots, 1/d_m$的指数对乘积可加，且下降不超过一个导数的权重（@prop:drot-index-rules）。
- 盒子中权重至多为$m(\frac12 - \varepsilon)$的点所占的比例至多为$e^{-2\varepsilon^2m}$（@lem:drot-counting）。
- 西格尔引理给出一个整系数多项式，其系数至多为$c^{d_1+\dots+d_m}$，在$(\alpha, \dots, \alpha)$处的指数至少为$m(\frac12 - \varepsilon)$（@prop:drot-polynomial）。
- 在满足$q_h^{d_h}$的近似分数处，指数保持很大（@prop:drot-index-at-fractions）。
- 广义韦朗斯基行列式用于检验线性无关性（@lem:drot-wronskian）。利用它们，罗特引理表明，若次数迅速下降，则分母较大的分数处的指数很小（@thm:drot-roth-lemma）。
- 选项的顺序是：$\varepsilon$、$m$、$\omega$、分数、次数。这个证明给出了解的个数的上界（@thm:drot-davenport-roth），但没有给出解的大小的上界。
- 里杜特定理降低了分子和分母只含给定素数的分数的指数（@thm:drot-ridout）。它给出@cor:drot-lacunary和@cor:drot-mahler。朗定理适用于数域（@thm:drot-lang）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\partial_JP$ | 多索引$J$下$P$的除法导数，$\frac1{j_1!\cdots j_m!}\frac{\partial^{j_1+\dots+j_m}P}{\partial x_1^{j_1}\cdots\partial x_m^{j_m}}$ | @sec:drot-index |
| $\operatorname{ind}P$ | 多变量多项式$P$在一点处、给定变量权重下的指数 | @sec:drot-index |
| $H(x)$ | 数域中元素$x$的绝对高度，即$\max(1, \lvert x\rvert_v)$对所有位$v$的乘积 | @sec:drot-places |
