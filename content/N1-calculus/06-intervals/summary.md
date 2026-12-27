---
title: 本章小结
---

- 介值定理：在$[a, b]$上连续的函数会取到$f(a)$与$f(b)$之间的每一个值（@thm:intermediate-value）。区间的像是区间（@cor:int-image-interval）。
- 二分法保持符号变化，并在每一步把区间长度减半（@alg:bisection）。经过$n$步后，区间长度为$(b - a)/2^n$，其中点与某个根的距离不超过该长度的一半。
- 每个奇数次多项式都有实根（@prop:odd-degree-root）。
- 每个从$[a, b]$到$[a, b]$的连续映射都有不动点，即满足$f(p) = p$的点（@prop:fixed-point-interval）。
- 若$f$在$[0, 1]$上连续且$f(0) = f(1)$，则存在长度为$\tfrac12$的水平弦（@prop:int-half-chord）；对每个$n$，都存在长度为$1/n$的水平弦。
- 在$[a, b]$上的连续函数是有界的（@lem:int-bounded），且有最大值和最小值（@thm:extreme-value）。它的像集是$[m, M]$（@cor:int-image-closed）。该定理在开区间或无界区间上，以及对于不连续函数时不成立。
- $f$在$D$上是一致连续的，当且仅当一个$\delta$对$D$中的所有点同时成立（@def:uniformly-continuous）。两个具有$x_n - y_n \to 0$和$|f(x_n) - f(y_n)| \ge \varepsilon$的序列表明这一点不成立（@prop:int-not-uniform）。
- 海涅–康托尔定理：闭区间$[a, b]$上的连续函数一致连续（@thm:heine-cantor）。
- 区间上的连续单射函数是严格单调的（@prop:int-injective-monotone）；区间上连续严格单调函数的反函数也是连续的（@thm:continuous-inverse）。所以$\sqrt[n]{x}$是连续的。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f^{-1}$ | 单射函数 $f$ 的反函数 | @sec:int-inverse |
| $\sqrt[n]{x}$ | $x \ge 0$的$n$次方根，即$x^n$的反函数 | @sec:int-inverse |
