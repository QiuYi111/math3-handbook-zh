---
title: 本章小结
---

- 一个域扩张$L/K$是域$L$带有子域$K$（@def:fext-extension）。那么$L$是$K$上的向量空间，其维数称为次数$[L : K]$。当次数为有限时，称为有限扩张。中间域构成中间域的格；$\mathbb{Q}(\sqrt 2, \sqrt 3)$有五个这样的中间域。
- $K(S)$是$L$中包含$K$和$S$的最小子域（@def:fext-adjoin）。当$S$中只有一个元素时，它是单扩张。$\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2 + \sqrt 3)$（@prop:fext-sqrt2-sqrt3）。
- 一个元素$\alpha$在$K$上是代数的，当且仅当它是$K$上的一个非常数多项式的根，否则称为超越的（@def:fext-algebraic）。它的最小多项式$m_\alpha$是$f \mapsto f(\alpha)$核的首一生成元，且不可约。
- $K(\alpha) \cong K[x]/(m_\alpha)$，基底为$1, \alpha, \dots, \alpha^{n-1}$，因此$[K(\alpha) : K] = \deg m_\alpha$（@thm:fext-simple-structure，@thm:fext-degree-minpoly）。对超越元$\alpha$，$K(\alpha)$是有理函数域的一个副本。
- $K(\alpha)$中的乘法都是模$m_\alpha$的乘法，逆元由扩展欧几里得算法给出：$1/(1 + \sqrt[3]{2} + \sqrt[3]{4}) = \sqrt[3]{2} - 1$。
- 乘以$\alpha$是一个线性映射，它的最小多项式是$m_\alpha$；在$K(\alpha)$的基下，它的矩阵是$m_\alpha$的友矩阵。它的行列式和迹分别是域范数和域迹（@def:fext-norm-trace）。范数是乘性的，并且$N(1 + \sqrt[3]{2}) = 3$。
- 塔律$[L : K] = [L : E][E : K]$说明次数可以整除。所以$[\mathbb{Q}(\sqrt[3]{2}, \omega) : \mathbb{Q}] = 6$，且$\sqrt 2 + \sqrt[3]{3}$的次数为6。复合域$EF$满足$[EF : F] \le [E : K]$，当这些次数互素时（@prop:fext-compositum-degree）还满足$[EF : K] = [E : K][F : K]$。
- 有限扩张是代数扩张（@thm:fext-finite-algebraic）。最小多项式是幂之间的第一个线性关系。代数元构成一个子域（@thm:fext-algebraic-subfield），因此代数数构成一个域$\overline{\mathbb{Q}}$，它在$\mathbb{Q}$上是代数扩张，但不是有限扩张。代数元在代数扩张上仍是代数元（@thm:fext-algebraic-tower）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $L/K$ | 域扩张：带有子域$K$的域$L$ | @sec:fext-extensions |
| $[L : K]$ | $L$相对于$K$的次数，即$L$作为$K$上向量空间的维数 | @sec:fext-extensions |
| $K(S)$，$K(\alpha)$ | $L$中包含$K$和$S$的最小子域，或包含$K$和$\alpha$的最小子域 | @sec:fext-adjoin |
| $m_\alpha$，$m_{\alpha, K}$ | 元素$\alpha$在$K$上的最小多项式 | @sec:fext-algebraic |
| $\mu_\beta$ | $L$在$K$上的线性映射$x \mapsto \beta x$ | @sec:fext-compute |
| $N_{L/K}(\beta)$ | $\beta$的域范数，即乘以$\beta$的行列式 | @sec:fext-compute |
| $\operatorname{Tr}_{L/K}(\beta)$ | $\beta$的域迹，即乘以$\beta$的迹 | @sec:fext-compute |
| $EF$ | 域中两个子域$E$和$F$的复合域 | @sec:fext-tower |
| $\overline{\mathbb{Q}}$ | 复数域中的代数数构成的域 | @sec:fext-finite-algebraic |
