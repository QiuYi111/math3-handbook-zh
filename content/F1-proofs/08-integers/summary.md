---
title: 本章小结
---

- 整数$\mathbb{Z}$遵循算术法则（@def:integers）和序规则（@def:int-order），并具有良序原理。由此可得$a \cdot 0 = 0$、$(-a)(-b) = ab$，非零因子的消去法则以及不等式的法则。
- 若存在整数$k$使$b = ak$（@def:divides），就说整数$a$整除$b$，记作$a \mid b$。$b$和$c$的公因数能整除它们的每个整数组合$bx + cy$（@prop:divides-rules）。
- 当$b > 0$时，每个整数$a$都能写成$a = qb + r$，其中$q$和$0 \leq r < b$唯一（@thm:division-algorithm）。良序原理证明存在性，对$r$的界给出唯一性。
- $a$和$b$的最大公约数是它们最大的公因数（@def:gcd）。由于$\gcd(a, b) = \gcd(b, a \bmod b)$（@lem:gcd-step），可用欧几里得算法求出它（@thm:euclid-algorithm）；每两轮数值减半（@prop:div-euclid-halving）。
- 贝祖恒等式：存在整数$x$和$y$，使$ax + by = \gcd(a, b)$；最大公约数是所有正整数组合中最小的（@thm:bezout）。扩展算法求出$x$和$y$（@alg:extended-euclid）。
- 方程 $ax + by = c$有整数解当且仅当 $\gcd(a, b) \mid c$（@prop:div-linear-solvable）。
- 互质的整数其最大公约数为 1（@def:coprime）。如果 $a \mid bc$ 和 $\gcd(a, b) = 1$，则 $a \mid c$（@lem:div-coprime-divides）。
- 每一个公倍数都是最小公倍数（@prop:div-lcm-divides）的倍数，且$\gcd(a, b) \operatorname{lcm}(a, b) = ab$适用于$a, b > 0$（@prop:gcd-times-lcm）。
- 给定底数$b \geq 2$，每个$n \geq 1$恰有一种$n = (d_k \dots d_0)_b$形式的表示（@prop:base-representation-unique）。用反复除以底数的方法可从右往左求出各位数字，再用霍纳法则把数字还原成这个数。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{Z}$ | 整数的集合 | @sec:integer-rules |
| $a \mid b$ | $a$整除$b$ | @sec:divisibility |
| $a \nmid b$ | $a$不能整除$b$ | @sec:divisibility |
| $a \bmod b$ | 除以$b$时$a$的余数 | @sec:division-algorithm |
| $\gcd(a, b)$ | $a$与$b$的最大公约数 | @sec:gcd |
| $\operatorname{lcm}(a, b)$ | $a$与$b$的最小公倍数 | @sec:bezout |
| $(d_k \dots d_0)_b$ | 数位为$d_k, \dots, d_0$的$b$进制数 | @sec:base-representation |
