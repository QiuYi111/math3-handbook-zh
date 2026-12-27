---
title: 本章小结
---

- $\lim_{x \to a} f(x) = L$表示：对每一个$\varepsilon > 0$，都存在一个$\delta > 0$，使得$|f(x) - L| < \varepsilon$对定义域中所有满足$0 < |x - a| < \delta$（@def:function-limit）的$x$成立。在$a$处的值不起作用。
- 单侧极限只用一侧的$x > a$或$x < a$（@def:one-sided-limit）。极限存在，当且仅当两个单侧极限都存在且相等（@prop:cont-two-sides）。无穷远处的极限把$\delta$换成一个界$M$（@def:limit-at-infinity）。
- 序列准则：$\lim_{x \to a} f(x) = L$当且仅当$f(x_n) \to L$对每一个序列$x_n \to a$，满足$x_n \ne a$（@thm:sequential-criterion）。两个具有不同极限的$f(x_n)$序列表明极限不存在。
- 极限的和、积与商等于极限的和、积与商，当这些极限存在且分母的极限不为 0 时（@prop:cont-limit-algebra）。挤压定理对函数成立（@prop:cont-squeeze）。
- $f$在$a$处连续当且仅当$|f(x) - f(a)| < \varepsilon$对于$|x - a| < \delta$（@def:continuous-at）；在域中其他点附近有定义的某一点处，这意味着$\lim_{x \to a} f(x) = f(a)$。等价地，$x_n \to a$意味着$f(x_n) \to f(a)$（@cor:cont-sequential）。
- 和、积、商（@thm:continuity-algebra）的连续函数以及连续函数的复合（@thm:composition-continuous）都是连续的。多项式与有理函数在其定义域上连续（@prop:polynomials-continuous），$|x|$和$\sqrt x$也是如此。
- 在$f(a) > 0$处取正值的连续函数，在$a$附近的某个区间上为正（@prop:cont-sign）。
- 若间断点的左、右极限都存在但不相等，称为跳跃间断点（@def:jump-discontinuity）；若极限存在但不等于函数值，称为可去间断点；其他情形称为本质间断点。
- 一个单调函数在每一点都有单侧极限，因此它的间断点都是跳跃间断点，且至多可数个（@prop:monotone-discontinuities-countable）。
- 狄利克雷函数处处不连续；托迈函数恰好在无理数点处连续（@prop:cont-thomae）；而$x \sin(1/x)$在0处取值为0，在其他点均不为0。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lim_{x \to a} f(x)$ | 函数$f$在$a$处的极限 | @sec:cont-function-limits |
| $\lim_{x \to a^+} f(x)$ | $f$在$a$处的右极限；$a^-$表示左极限 | @sec:cont-function-limits |
| $\lim_{x \to \infty} f(x)$ | 当$x$无限增大时$f$的极限 | @sec:cont-function-limits |
