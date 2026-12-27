---
title: 本章小结
---

- 一个整数$n$是合同数，当且仅当它是边长为有理数的直角三角形的面积。只需考虑无平方因子的$n$。数字5、6和7是合同数，而1、2和3不是（@prop:cnum-five-six-seven，@prop:cnum-one-two-three）。
- 带符号的面积为$n$的三角形，与满足$y \neq 0$的$E_n : y^2 = x^3 - n^2x$中的点对应，这由双向的显式映射给出（@def:cnum-curve，@thm:cnum-triangles-points）。
- 所以$n$是合同数，恰好当$E_n(\mathbb{Q})$的秩为正时（@thm:cnum-congruent-rank）。
- 由模满足$p \equiv 3 \pmod 4$的素数约化可知，$E_n(\mathbb{Q})$的挠点总是这四个点：$O$、$(0, 0)$、$(\pm n, 0)$。所以一个三角形可以产生无穷多个三角形，而且它们的大小增长很快，就像$E_6$上$(-3, 9)$的倍数那样；即使第一个三角形也可能很大，例如$n = 157$（@thm:cnum-torsion，@prop:cnum-infinitely-many）。
- 曲线$E_n$是$E_1$关于$n$的二次扭转，且$\#E_n(\mathbb{F}_p) = p + 1 - (n/p)\,a_p(E_1)$（@def:cnum-twist，@prop:cnum-twist-count）。
- 对满足$n$的数，$E_n$的根数恰好当$n \equiv 5, 6, 7 \pmod 8$时为$-1$。若 Ш 有限，则秩恰好在这些类中为奇数（@thm:cnum-parity，已陈述）。
- Tunnell 定理：一个无平方因子的合同数$n$满足$A(n) = 2B(n)$（当$n$为奇数时）或$C(n/2) = 2D(n/2)$（当$n$为偶数时）。逆命题在 Birch 和 Swinnerton-Dyer 猜想下成立。这些计数确定了一切满足$n \leq 50$的无平方因子数（@thm:cnum-tunnell，已陈述，@prop:cnum-tunnell-table）。
- 满足$p \equiv 5, 7 \pmod 8$的素数，以及满足$p \equiv 3 \pmod 4$的$2p$，都是合同数。Tian 发现，在类 5、6、7 的每一类中，都有无穷多个具有任意个素因子的合同数（@prop:cnum-heegner，@prop:cnum-tian，均已陈述）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $E_n$ | 合同数曲线 $y^2 = x^3 - n^2 x$ | @sec:cnum-curve |
| $\mathcal{T}_n$ | 有理三元组 $(a, b, c)$ 满足 $a^2 + b^2 = c^2$ 和 $ab = 2n$ | @sec:cnum-curve |
| $T_1, T_2, T_3$ | $E_n$上的 2 阶点$(0, 0)$、$(n, 0)$、$(-n, 0)$ | @sec:cnum-curve |
| $E^{(d)}$ | $E$关于$d$的二次扭转 | @sec:cnum-twists |
| $a_p(E)$ | 迹 $p + 1 - \#E(\mathbb{F}_p)$ | @sec:cnum-twists |
| $w(E)$ | 根数 $E$，其函数方程的符号 | @sec:cnum-twists |
| $s$ | $E_n$的 2-Selmer 秩，2-Selmer 群中有$2^{s + 2}$个元素 | @sec:cnum-twists |
| $A(m)$ | $x^2 + 2y^2 + 8z^2 = m$的整数点个数 | @sec:cnum-tunnell |
| $B(m)$ | $x^2 + 2y^2 + 32z^2 = m$的整数点个数 | @sec:cnum-tunnell |
| $C(m)$ | $x^2 + 4y^2 + 8z^2 = m$的整数点个数 | @sec:cnum-tunnell |
| $D(m)$ | $x^2 + 4y^2 + 32z^2 = m$的整数点个数 | @sec:cnum-tunnell |
