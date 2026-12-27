---
title: 本章小结
---

- 对$a, b \in \mathbb{Q}^\times$，所有位置上的希尔伯特符号之积是$1$（@thm:lhmk-product-formula）。这正是带两个补充律的高斯互反律。所以二次曲线的坏位置有偶数个，只需检查一个位置（@cor:lhmk-one-place）。
- 如果几乎所有的符号都是$1$，符号之积是$1$，且每个位置都有自己的解（@thm:lhmk-given-symbols），那么存在一个有理数，在所有位置处具有给定的符号。证明用到弱逼近和狄利克雷的一个素数。
- $\mathbb{Q}$上的二次型有有理零点，当且仅当它在$\mathbb{R}$和每个$\mathbb{Q}_p$（@thm:lhmk-hasse-minkowski）中都有零点。秩至少为$5$的不定型总有零点（@cor:lhmk-meyer）。
- 形式在$\mathbb{Q}$上表示一个数，当且仅当它在每个位置上都表示这个数（@cor:lhmk-represents）。两个形式在$\mathbb{Q}$上等价，当且仅当它们在每个位置上都等价（@thm:lhmk-equivalence）。@thm:lhmk-existence说明了哪些不变量会出现。
- 整数$n \geq 1$是三个平方数之和，当且仅当它不具有形式$4^a(8b + 7)$（@thm:lhmk-three-squares）。达文波特–卡塞尔斯引理把有理数解变成整数解（@lem:lhmk-davenport-cassels）。
- 方程$2y^2 = x^4 - 17z^4$在所有位置上都有解，但在$\mathbb{Q}$中无解（@thm:lhmk-lind-reichardt）。所以该原理对次数为$4$的方程不成立。
- $\mathbb{Z}$上的两个形式可以在$\mathbb{R}$上和每个$\mathbb{Z}_p$上等价，但在$\mathbb{Z}$上不等价（@prop:lhmk-genus-example）。
- 有限个符号决定一个形式是否有有理零点（@alg:lhmk-decide），而下降法可以找出二次曲线的零点（@alg:lhmk-conic）。

## 符号

本章中$v$是素数或$\infty$，$Q$是定义在$\mathbb{Q}$上的二次型。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{Q}_\infty$ | 场 $\mathbb{R}$，作为在地方 $\infty$ 上的完备化 | 章节页码 |
| $(a, b)_v$ | 兰兰在$\mathbb{Q}_v$中的希尔伯特符号 | @sec:lhmk-product-formula |
| $e(u)$ | $\frac{u - 1}2$对$2$的类，对于$u \in \mathbb{Z}_2^\times$ | @sec:lhmk-product-formula |
| $o(u)$ | $\frac{u^2 - 1}8$对$2$的类，对于$u \in \mathbb{Z}_2^\times$ | @sec:lhmk-product-formula |
| $d(Q)$ | 判别式，属于$\mathbb{Q}^\times/\mathbb{Q}^{\times 2}$ | 章节页码 |
| $\varepsilon_v(Q)$ | $Q$ 在 $\mathbb{Q}_v$ 上的哈塞不变量 | 章节页码 |

## 还剩哪些条件需要满足？

| 排名 | 实数域 | 需检验的素数 | 说明 |
| --- | --- | --- | --- |
| 排名 $2$ | 符号不同 | $2$ 以及所有整除系数的素数 | $-d(Q)$ 必须是平方数 |
| 排名 $3$ | 符号不同 | $2$ 以及所有整除系数的素数 | 一个位置是自由的 |
| 排名 $4$ | 符号不同 | $2$ 以及所有整除系数的素数 | 零可能缺失的位置仅当 $d(Q)$ 是平方数时 |
| 排名 $5$ 或以上 | 符号不同 | 无 | 米耶定理 |

## “处处”决定什么？

| 问题 | 答案在所有地方都足够吗？ | 地点 |
| --- | --- | --- |
| 二次型在$\mathbb{Q}$上的零点 | 是 | @thm:lhmk-hasse-minkowski |
| 二次型在$\mathbb{Q}$上的值 | 是 | @cor:lhmk-represents |
| 在$\mathbb{Q}$上的形式等价 | 是 | @thm:lhmk-equivalence |
| 在$\mathbb{Z}$上的形式等价 | 否 | @prop:lhmk-genus-example |
| 次数为$3$或$4$的方程的解 | 否 | @sec:lhmk-failure |
