---
title: 本章小结
---

- 里德-所罗门码的有界距离解码返回距离至多为$t = \lfloor (n - k)/2 \rfloor$的唯一码字，或返回失败。
- Berlekamp-Welch算法：解$N(\alpha_i) = y_i E(\alpha_i)$，其中$E$是次数为$t$的首一多项式，且$\deg N < t + k$。在至多$t$个错误的情况下，每个解都满足$N/E = f$，且$E$在错误点处为零。
- 伴随式为$S_j = \sum_l Y_l X_l^j$。错误定位多项式和错误计算多项式满足$\Lambda S \equiv \Omega \pmod{x^{2t}}$。
- 三条途径都可得到$\Lambda$：最大的可逆Hankel矩阵，对$x^{2t}$和$S$使用欧几里得算法，以及寻找生成伴随式的最短寄存器。
- Forney公式：$Y_l = -\Omega(X_l^{-1})/\Lambda'(X_l^{-1})$。
- 长度为$L$的寄存器在第$s_M$项处失效，则长度至少为$M + 1 - L$。线性复杂度至多为$L$的序列由其前$2L$项唯一确定。
- 里德-所罗门码可纠正$e$个错误和$s$个擦除，若$2e + s \le n - k$。同样的解码器对BCH码也适用，最多可纠正$\lfloor (\delta - 1)/2 \rfloor$个错误。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $t$、$w$ | 唯一解码半径和错误数 | @sec:bwd-opening |
| $E$、$N$ | Berlekamp-Welch算法中的未知多项式 | @sec:bwd-welch |
| $X_l$、$Y_l$ | 错误的位置与值 | @sec:bwd-syndromes |
| $S_j$、$S(x)$ | 一个伴随式和伴随式多项式 | @sec:bwd-syndromes |
| $\Lambda$、$\Omega$ | 错误定位多项式和错误计算多项式 | @sec:bwd-syndromes |
| $H_\nu$ | 伴随式$S_1, \dots, S_{2\nu-1}$的Hankel矩阵 | @sec:bwd-pgz |
| $C(x)$, $L$ | 连接多项式和寄存器的长度 | @sec:bwd-massey |
