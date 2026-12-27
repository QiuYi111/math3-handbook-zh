---
title: 本章小结
---

- $C(x)$是$U$对$x$的最短程序的长度。不变性定理使它在换用不同的$U$时至多只相差一个常数（@def:kolm-complexity，@thm:kolm-invariance，@prop:kolm-upper）。
- 有$2^n - 1$个比$n$短的程序，因此存在不可压缩的字符串，且大多数字符串接近不可压缩（@def:kolm-incompressible，@thm:kolm-incompressible，@alg:kolm-count）。
- 贝里悖论表明，$C$的每个可计算下界都是有界的。$C$是可从上计算的（@thm:kolm-uncomputable，@prop:kolm-from-above）。
- 一个一致的可枚举理论$T \supseteq \mathsf{Q}$仅对$L < L_T$（@thm:kolm-chaitin）证明$C(x) > L$。
- 前缀机满足克拉夫特不等式。$\Omega$的前$n$位决定了长度不超过$n$的程序哪些会停机（@def:kolm-prefix-free，@prop:kolm-kraft，@def:kolm-omega，@thm:kolm-omega-halting）。
- 不可压缩字符串证明了素数有无穷多个，还证明了单带机器需要$n^2$量级的时间步数来识别回文（@prop:kolm-primes，@thm:kolm-palindromes）。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathrm{str}(n)$, $\mathrm{num}(x)$ | 字符串编号 $n$, 字符串的序号 $x$ | @sec:kolm-descriptions |
| $\hat{s}$ | 代码 $1^{\lvert s \rvert} 0 s$ | @sec:kolm-descriptions |
| $C_M(x)$, $C(x)$ | $M$和$U$的复杂度 | @sec:kolm-descriptions |
| $C_s(x)$ | 阶段$s$时$C(x)$的近似值 | @sec:kolm-uncomputable |
| $L_T$ | 查塔林定理对 $T$ 的界限 | @sec:kolm-chaitin |
| $K_M(x)$, $K(x)$ | 前缀自由复杂度 | @sec:kolm-prefix |
| $\Omega_M$, $\Omega$ | 停机概率 | @sec:kolm-prefix |
