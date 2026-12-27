---
title: 链接：群论中的代数整数
---

A8 需要$\mathbb{Z}$上的整元素，来证明不可约特征的次数整除群的阶。它只对复数，手工构造这些元素。读过 A8 的读者可以用本章语言读它的第7章。后面的章节不依赖本节。

## 代数整数作为整元素 {#sec:intx-link-a8-integers link=A8}

代数整数（@def:bpq-algebraic-integer）是复数，它在$\mathbb{Z}$上整，这里的“整”指对$\mathbb{Z} \subseteq \mathbb{C}$按@def:intx-integral的定义。A8 第7.2节的结果是本章的特例。

- 模判别法@prop:bpq-module-criterion对$A = \mathbb{Z}$就是@thm:intx-integral-criteria。A8 用“$\mathbb{Z}^r$的子模是自由模”这一事实证明它，因为$\mathbb{Z}$是主理想整环。行列式技巧不需要这个事实，所以在任意环上都适用。
- 代数整数构成一个环（@thm:bpq-ring），这是@prop:intx-tower的第3部分。这个环是$\mathbb{Z}$在$\mathbb{C}$中的整闭包。
- @prop:bpq-rational的第1部分是关于$A = \mathbb{Z}$的@lem:intx-minpoly，而它由@prop:intx-ufd-normal整闭。第2部分指出，$\mathbb{Z}$是整闭的。A8用高斯引理证明了这两点，而本章则用唯一分解证明。

中心特征的值（@prop:bpq-central-integral）是整数，理由同@prop:intx-tower的第1部分。数$\omega_\chi(E)$的$\mathbb{Z}$-张成$M$是一个环，因为类和小乘时结构常数是整数。它是有限$\mathbb{Z}$-代数，所以所有元素都整。于是“次数整除群的阶”的证明（@thm:bpq-degree-divides）用本章一句话就完成了。数$|G|/\chi(1)$是有理数且在$\mathbb{Z}$上整，所以它属于整闭的$\mathbb{Z}$。

A8 求得$A_5$的一个中心特征值$2 + 2\sqrt 5$，它是$x^2 - 4x - 16$的根。用@prop:intx-quadratic的语言说，它属于$\mathbb{Q}(\sqrt 5)$，迹为$4$，范数为$-16$，并且是$4\varphi$，其中$\varphi = (1 + \sqrt 5)/2$。所以它属于$\mathbb{Z}[\varphi]$，即$\mathbb{Z}$在$\mathbb{Q}(\sqrt 5)$中的处于闭包，这是因为$5 \equiv 1 \pmod 4$。程序@alg:intx-quadratic对它返回$t = 4$和$n = -16$。
