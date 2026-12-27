---
title: 本章小结
---

- 可逆层是秩为$1$的局部自由层。这些类构成群$\operatorname{Pic}(X)$，覆盖的交集上的单位描述它们（@prop:lbd-transition）。对于 Dedekind 整环$A$，有$\operatorname{Pic}(\operatorname{Spec} A) \cong \operatorname{Cl}(A)$（@prop:lbd-dedekind）。
- 诺特整闭环是其高度为$1$的素理想处局部化的交（@thm:lbd-intersection）。因此，在正规概形上，函数的极点只与余维一有关。
- 有理函数有有限的零点和极点除子。类群是$\operatorname{Div}(X)$模这些除子。对于唯一分解整环，它是$0$；对于$\mathbb{P}^n_k$，它是$\mathbb{Z}$（@thm:lbd-class-pn）。
- 去掉一个闭子集得到正合列（@prop:lbd-open）。如果开集的类群是$0$，那么它的单位给出所有关系（@prop:lbd-class-open）。
- 在整概形上，Cartier 除子模主除子就是线丛（@thm:lbd-cartier-pic）。有效 Cartier 除子是正则截面的零点概形（@prop:lbd-zeros）。
- 在整、正规、诺特概形$\operatorname{Pic}(X) \subseteq \operatorname{Cl}(X)$上，当且仅当$X$是局部阶乘的时取等号（@thm:lbd-factorial）。在二次锥上，这两个群分别是$0$和$\mathbb{Z}/2$（@prop:lbd-cone）。
- 到$\mathbb{P}^n_A$的态射对应一个可逆层，连同$n + 1$个生成它的截面（@thm:lbd-maps）。
- 对于诺特环上的有限型概形，$\mathcal{L}$是丰沛的当且仅当它的某次幂是非常丰沛的（@thm:lbd-ample）。
- 一个态射若使$Z$的理想可逆，则它以唯一方式经由$Z$的爆破分解（@thm:lbd-blow-up）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Pic}(X)$|$X$上可逆层的同构类群|@sec:lbd-picard |
| $\mathcal{L}^\vee$|可逆层的对偶|@sec:lbd-picard |
| $v_Y(f)$|$f$沿素除子$Y$的阶|@sec:lbd-weil |
| $\operatorname{Div}(X)$、$\operatorname{Cl}(X)$|Weil 除子群与类群|@sec:lbd-weil |
| $\operatorname{div} f$ | 有理函数的除数 | @sec:lbd-weil |
| $D \sim E$|除子的线性等价|@sec:lbd-weil |
| $\mathcal{K}$ | 函数域的常值层 | @sec:lbd-cartier |
| $\mathcal{O}_X(D)$|Cartier 除子的层|@sec:lbd-cartier |
| $1_D$ | $\mathcal{O}_X(D)$的典范截面 | @sec:lbd-cartier |
| $Z(s)$ | 一个截面的零方案 | @sec:lbd-cartier |
| $[D]$|Cartier 除子的 Weil 除子|@sec:lbd-factorial |
| $(s_0 : \dots : s_n)$|由截面给出的到$\mathbb{P}^n$的态射|@sec:lbd-maps |
| $\mathcal{O}(a, b)$|射影空间乘积上的层$p^\ast\mathcal{O}(a) \otimes q^\ast\mathcal{O}(b)$|@sec:lbd-ample |
| $\mathcal{I}\mathcal{O}_T$|闭子概形的逆像的理想层|@sec:lbd-blow-up |
| $\deg(D)$ | 曲线上一个除子的次数 | @sec:lbd-computing |
