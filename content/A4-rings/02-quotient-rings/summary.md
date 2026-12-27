---
title: 本章小结
---

- 对于$R$的理想$I$，陪集$a + I$构成商环$R/I$，其中$(a + I) + (b + I) = (a + b) + I$和$(a + I)(b + I) = ab + I$（@def:rquo-quotient-ring）。乘积定义良好当且仅当$I$是双边理想（@prop:rquo-well-defined）。商映射$R \to R/I$是满射，其核为$I$，所以理想恰好是这些核。
- 第一个同构定理：$R/\ker\varphi \cong \varphi(R)$（@thm:rquo-first-isomorphism）。所以$\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$，$F[x]/(x - a) \cong F$，$\mathbb{Z}[x]/(x^2 - 2) \cong \mathbb{Z}[\sqrt 2]$和$\mathbb{Z}[i]/(2 + i) \cong \mathbb{Z}/5$。
- $R/I$的理想与$R$中包含$I$的理想一一对应（@thm:rquo-correspondence）。第三同构定理：$(R/I)/(J/I) \cong R/J$。第二同构定理：对子环$S$，$S/(S \cap I) \cong (S + I)/I$。
- 在交换环中，$P$是素理想当且仅当$R/P$是整环，$M$是极大理想当且仅当$R/M$是域（@thm:rquo-prime-maximal）。极大理想一定是素理想。$\mathbb{Z}$的素理想是$(0)$以及$(p)$。在$\mathbb{Z}[x]$中，$(x)$是素理想但不是极大理想，而$(2, x)$是极大理想。
- 由佐恩引理，每个真理想都包含在一个极大理想中（@prop:rquo-maximal-exists）。这需要环有$1$。$C[0, 1]$的极大理想是那些在某点取值为零的函数构成的理想$M_c$。
- 对于域$F$上次数为$n$的$f$，商环$F[x]/(f)$是域当且仅当$f$不可约。此时它包含$F$，$x$的类$\alpha$是$f$的一个根，且$1, \alpha, \dots, \alpha^{n-1}$是一组基（@thm:rquo-adjoin-root）。由此得到$\mathbb{Q}(\sqrt 2)$、$\mathbb{F}_4$、$\mathbb{F}_8$和$\mathbb{F}_9$。逆元由扩展欧几里得算法给出（@alg:rquo-quotient-field）。
- 商空间、商群和商环是同一种构造，具有相同的同构定理。对于算子$T$，$F[T] \cong F[x]/(m_T)$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $R/I$ | 环$R$对理想$I$的商环 | @sec:rquo-quotients |
| $a + I$ | $R/I$中$a$的类，即包含$a$的理想$I$的陪集 | @sec:rquo-quotients |
