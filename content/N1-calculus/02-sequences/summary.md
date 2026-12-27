---
title: 本章小结
---

- 一个数列是定义在自然数上的函数。它的后项决定了它是否收敛，而有限项不会改变它的极限。
- $a_n \to L$表示：对每一个$\varepsilon > 0$，都存在一个$N$，使得$\lvert a_n - L \rvert < \varepsilon$对所有$n \ge N$（@def:sequence-limit）成立。要证明$a_n \to L$不成立，只需给出一个$\varepsilon$，它没有对应的$N$满足条件。
- 极限是唯一的（@thm:limit-unique），收敛数列是有界的（@prop:convergent-bounded）。
- 极限保持和、积与商（商的极限见@thm:limit-algebra，要求分母极限非零）。这些规则需要各部分的极限存在。
- 极限保持弱不等式，而非严格不等式（@prop:limit-preserves-le）。一个被两个具有相同极限的序列夹在中间的序列也具有该极限（@thm:squeeze）。
- 当$\lvert r \rvert < 1$时$r^n \to 0$（@prop:geometric-sequence-limit），$\sqrt[n]{c} \to 1$，$\sqrt[n]{n} \to 1$；当$r > 1$时$n^k/r^n \to 0$。伯努利不等式和二项式定理给出这些界。
- $a_n \to \infty$表示每个高度$M$都最终被越过（@def:tends-to-infinity）。无界数列未必趋于无穷，而$\infty - \infty$与$0 \cdot \infty$没有运算法则。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lim_{n \to \infty} a_n$ | 收敛数列的极限 | @sec:seq-limit-definition |
| $(a_n) \to L$ | 趋于，表示数列趋向其极限 | @sec:seq-limit-definition |
| $\infty$ | 无穷，指一个趋于无穷的数列的极限；不是实数 | @sec:seq-infinity |
