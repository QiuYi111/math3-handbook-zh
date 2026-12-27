---
title: 本章小结
---

- 在完备域上，有限维向量空间上的任意两个范数都等价，且该空间是完备的（@thm:lext-norms）。因此，一个完备域的有限扩张$L$至多有一个绝对值能扩展给定的绝对值（@cor:lext-unique）。
- 当$K$完备且非阿基米德时，这样的绝对值存在：$\lvert a \rvert = \lvert N_{L/K}(a) \rvert^{1/n}$，且$\mathcal{O}_L$是$\mathcal{O}_K$的整闭包（@thm:lext-extension）。共轭元素的大小相同（@cor:lext-conjugates）。
- 对于一个具有离散赋值的完备域，有$n = ef$，且元素$w_i\Pi^j$是$\mathcal{O}_L$在$\mathcal{O}_K$上的一组基（@thm:lext-ef）。在域的塔中，指数$e$和次数$f$都是乘性的（@prop:lext-tower）。
- 如果绝对值的扩张是唯一的，其缺陷为$\frac n{ef}$。当$K$不完备，或赋值不是离散的（@ex:lext-defect，@ex:lext-defect-complete）时，缺陷可能大于$1$。
- 斜率为$-m$、长度为$l$的牛顿多边形的一条边恰好对应$l$个赋值为$m$的根（@thm:lext-newton-polygon）。在完备域上，每个斜率都对应一个因式（@cor:lext-slopes），而剩余多项式的一个单因式会给出一个不可约因式，其$e$和$f$已知（@prop:lext-residual）。
- 若$a$可分，且$b$比$a$的所有其他共轭都更接近$a$，则$K(a) \subseteq K(b)$（@thm:lext-krasner）。因此，接近的多项式给出同一个域（@prop:lext-near-polynomials），而$\mathbb{Q}_p$的每个有限扩张都是某个数域的完备化（@cor:lext-number-field）。
- 对任意域$K$的有限可分扩张$L$，若有位$v$，则代数$L \otimes_K K_v$是完备化$L_w$的乘积，其中$w \mid v$（@thm:lext-tensor）。次数和迹是各局部通项的和，范数是各局部范数的乘积（@cor:lext-local-norm）。
- 在伽罗瓦扩张中，伽罗瓦群可迁地置换$v$上的位，并且$D_w \cong \operatorname{Gal}(L_w/K_v)$（@thm:lext-decomposition）。
- 域$\bar{\mathbb{Q}}_p$不完备（@prop:lext-not-complete）。它的完备化$\mathbb{C}_p$是代数闭的（@thm:lext-complex）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lVert x \rVert$ | 赋值域上向量空间的一个范数 | @sec:lext-norms |
| $e(L/K)$ | 分歧指数，即$K$的值群在$L$的值群中的指数 | @sec:lext-ef |
| $f(L/K)$ | 剩余次数，即剩余域扩张的次数 | @sec:lext-ef |
| $L_w$ | $L$在$w$处的完备化 | @sec:lext-several |
| $w \mid v$ | $L$的位$w$是$K$的位$v$的延拓 | @sec:lext-several |
| $D_w$ | $w$的分解群，即$w$在伽罗瓦群中的稳定子 | @sec:lext-galois |
| $\mathbb{C}_p$ | $p$进复数，即$\mathbb{Q}_p$的代数闭包的完备化 | @sec:lext-complex |
