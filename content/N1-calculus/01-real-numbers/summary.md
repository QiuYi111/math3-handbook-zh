---
title: 本章小结
---

- 有理数有空隙：平方小于 2 的正有理数构成的集合在$\mathbb{Q}$中没有最小上界（@prop:reals-rationals-gap）。
- 有序域对$+$、$\cdot$和$<$满足十一条公理。所有不等式规则都可由这些公理推出。绝对值$\lvert x \rvert$表示距离$\lvert x - y \rvert$，$\lvert x - c \rvert < r$表示$c - r < x < c + r$。
- 三角不等式$\lvert x + y \rvert \le \lvert x \rvert + \lvert y \rvert$在每个有序域（@thm:reals-triangle）中成立。
- 上确界就是最小上界。$\mathbb{R}$是一个完备有序域：每个有上界的非空集合都有上确界。数$s$是$\sup A$，当它是上界，并且对每个$\varepsilon > 0$，集合$A$中都有某个元素大于$s - \varepsilon$（@prop:reals-sup-approx）。
- 自然数没有上界，因此当$n$很大时，$1/n < \varepsilon$成立（@thm:reals-archimedean）。每个实数$x$都有整数部分$\lfloor x \rfloor$，且任意两个实数之间都有有理数（@thm:reals-rationals-dense）。
- 每个$x > 0$恰有一个正的$n$次方根（@thm:reals-nth-root）。对精确有理数做二分法，可把$\sqrt{2}$算到任意多位小数。
- 嵌套的闭有界区间有公共点；当长度趋于 0 时，公共点恰好一个（@prop:reals-nested-intervals）。十进制展开是长度为$10^{-k}$的嵌套区间。
- $\mathbb{R}$是不可数的（@thm:reals-uncountable），所以大多数实数是无理数。
- 戴德金分割或柯西序列从$\mathbb{Q}$构造出$\mathbb{R}$；任意两个完备有序域，重新命名元素后就相同（@prop:reals-unique-field）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{R}$ | 实数域 | @sec:completeness-axiom |
| $\lvert x \rvert$ | 一个实数的绝对值 | @sec:ordered-field |
| $\sup A$ | 一个集合的上确界，它的最小上界 | @sec:completeness-axiom |
| $\inf A$ | 一个集合的下确界，它的最大下界 | @sec:completeness-axiom |
| $\lfloor x \rfloor$ | 实数的整数部分，不超过 $x$ 的最大整数 | @sec:archimedean |
| $\sqrt[n]{x}$ | 一个正实数的正 $n$ 次方根 | @sec:real-roots |
| $[a, b]$ | 从$a$到$b$的闭区间 | @sec:nested-intervals |
| $(a, b)$ | 从$a$到$b$的开区间 | @sec:nested-intervals |
