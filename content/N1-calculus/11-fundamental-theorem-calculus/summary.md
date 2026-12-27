---
title: 本章小结
---

- 可积函数$f$的积分函数$F(x) = \int_a^x f$是连续的；当$|f| \le B$时（@def:integral-function，@prop:integral-function-continuous），有$|F(y) - F(x)| \le B |y - x|$。
- 第一种形式：若$f$在$c$处连续，则$F'(c) = f(c)$（@thm:ftc-first）。证明时用矩形来估计宽为$h$的窄条。在$f$跳跃的地方，函数$F$出现一个尖角；而只改变一个点处的$f$不会改变$F$。
- 由链式法则，对连续函数$f$有$\frac{d}{dx} \int_0^{u(x)} f = f(u(x)) \, u'(x)$。
- $f$在区间上的原函数是满足$G' = f$的函数$G$（@def:antiderivative）。每个连续函数都有原函数；同一区间上的两个原函数相差一个常数（@prop:antiderivatives-differ-by-constant）。
- 第二种形式：若$G$在$[a, b]$上可导，且$G'$可积，则$\int_a^b G' = [G]_a^b = G(b) - G(a)$（@thm:ftc-second）。证明对划分的每一段使用中值定理。注意$G$要在整个闭区间上可导。
- 分部积分：$\int_a^b f g' = [fg]_a^b - \int_a^b f' g$（@thm:integration-by-parts）。在图中，两个面积恰好拼成一个矩形。
- 换元公式：当$g$有连续导数、$f$连续时，$\int_a^b f(g(x)) \, g'(x) \, dx = \int_{g(a)}^{g(b)} f(u) \, du$成立（@thm:substitution）。函数$g$不必是单射。
- 函数$\ell(x) = \int_1^x dt/t$满足$\ell(ab) = \ell(a) + \ell(b)$，是递增的，并把$(0, \infty)$映到$\mathbb{R}$上（@prop:ftc-log-properties）。上和与下和给出$0.69289 < \ell(2) < 0.69340$。第16章证明$\ell = \ln$。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $[G]_{a}^{b}$ | 函数 $G$（通常是原函数）从 $a$ 到 $b$ 的变化 $G(b) - G(a)$ | @sec:ftc-second |
