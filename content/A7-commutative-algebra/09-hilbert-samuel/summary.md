---
title: 本章小结
---

- 分次环$S = \bigoplus S_n$是诺特环，当且仅当$S_0$是诺特环，且$S$是有限生成的$S_0$-代数（@prop:hsam-graded-noetherian）。
- 相伴分次环$\operatorname{gr}_I(A)$的各层为$I^n/I^{n + 1}$。对于原点处的超曲面，它是多项式环模去最低次形式$f_s$，即切锥环（@lem:hsam-lowest-form）。
- 在由$r$个次数为$1$的元素生成的分次环上（基环为阿廷环），Hilbert级数为$N(t)/(1 - t)^r$，其中$N$是多项式；Hilbert函数在$n$充分大时是多项式（@thm:hsam-hilbert）。该锥有$2n + 1$，扭三次曲线有$3n + 1$。
- 对于诺特局部环的定义理想$\mathfrak{q}$，当$n$充分大时，$\ell(M/\mathfrak{q}^nM)$是多项式（@thm:hsam-samuel）。其次数$d(M)$与$\mathfrak{q}$无关（@prop:hsam-independent）。节点和尖点有$2n - 1$（$n \ge 1$）。
- $\dim A = d(A) = \delta(A)$：素理想链、增长与方程的最少个数三者一致（@thm:hsam-dimension）。
- 完备化保持维数（@cor:hsam-completion）。除以$f \in \mathfrak{m}$至多使维数降低$1$；若$f$是非零因子，则恰好降低$1$（@prop:hsam-hypersurface）。
- 参数系是由$\dim A$个元素组成的序列，它们生成一个定义理想。参数系一定存在，且其前缀序列就是每一步都使维数降低的序列（@prop:hsam-parameters-exist）。
- 重数是$d!$乘以$n^d$的系数。它是整数，具有可加性（@prop:hsam-multiplicity-rules），而对于超曲面，它是方程的阶（@prop:hsam-plane-curve）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\ell(M)$ | 一个模$M$的长度，即合成列的长度 | @sec:hsam-opening |
| $\operatorname{gr}_I(A)$ | 理想$I$（属于$A$）的关联分次环，即各层$I^n/I^{n+1}$之和 | @sec:hsam-graded |
| $S_+$ | 分次环$S$中由正次数元素生成的理想，即$S_n$在$n \ge 1$时的和 | @sec:hsam-graded |
| $\operatorname{ord}(g)$ | $g$在原点处的阶，即其分子中次数最低的项的次数 | @sec:hsam-graded |
| $\mathfrak{M}$ | $k[x_1, \dots, x_r]$在原点处的局部环的最大理想 | @sec:hsam-graded |
| $H_M(n)$ | 分次模$M$的希尔伯特函数，即次数$n$的那一部分的长度 | @sec:hsam-hilbert |
| $P_M$ | 分次模$M$的希尔伯特多项式 | @sec:hsam-hilbert |
| $\operatorname{HS}_M(t)$ | 一个分次模的希尔伯特级数 $M$，是 $H_M(n) t^n$ | @sec:hsam-hilbert |
| $\chi_{\mathfrak{q}, M}$ | $M$关于定义理想$\mathfrak{q}$的希尔伯特-塞姆多项式 | @sec:hsam-samuel |
| $d(M)$ | 模$M$的希尔伯特-塞姆多项式的次数 | @sec:hsam-samuel |
| $\delta(A)$ | 局部环$A$的定义理想的最少生成元个数 | @sec:hsam-three |
| $e(\mathfrak{q}, M)$ | $M$关于定义理想$\mathfrak{q}$的重数 | @sec:hsam-multiplicity |
| $e(A)$ | 局部环$A$的重数 | @sec:hsam-multiplicity |
