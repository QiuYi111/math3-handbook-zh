---
title: 本章小结
---

- 一个级数$\sum a_n$当它的部分和$s_n = a_1 + \dots + a_n$收敛时收敛；其极限就是它的和（@def:series-converges）。前几项会改变和，但不会影响收敛性（@prop:ser-tail）。
- 几何级数$\sum r^n$当$|r| < 1$时收敛于$1/(1 - r)$，当$|r| \ge 1$时发散（@prop:ser-geometric）。望远镜级数是另一类我们能手算求和的级数。
- 若$\sum a_n$收敛，则$a_n \to 0$（@prop:ser-terms-to-zero）。其逆命题不成立：调和级数$\sum 1/n$发散，且$s_{2^k} \ge 1 + k/2$（@prop:harmonic-diverges）。
- 满足$a_n \ge 0$的级数收敛当且仅当其部分和有界。比较判别法（@thm:comparison-test）、极限比较法和压缩法可判定许多这类级数。
- $p$-级数 $\sum 1/n^p$ 恰好在 $p > 1$（@prop:p-series）时收敛。
- 比值判别法（@thm:ratio-test）和根值判别法：极限$q < 1$表示收敛，$q > 1$表示发散，$q = 1$表示无结论。从$n$之后的余项至多为$a_{n+1}/(1 - q)$，这为程序提供了停止规则（@alg:series-sum）。
- 各项递减趋于0的交错级数收敛，且其和与局部和 $s_n$ 的差不超过$a_{n+1}$（@thm:alternating-series-test）。
- 绝对收敛意味着收敛（@prop:absolute-implies-convergent）。一个收敛但不绝对收敛的级数称为条件收敛。
- 每一个绝对收敛级数的重排都有相同的和。一个条件收敛级数可以被重排成任意的和（@thm:riemann-rearrangement）。
- 两个绝对收敛级数的柯西乘积$c_n = \sum_{k=0}^n a_k b_{n-k}$收敛到它们和的乘积（@thm:cauchy-product）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\sum_{n=1}^{\infty} a_n$ | 项为$a_n$的级数，或其和 | @sec:series-partial-sums |
| $\sum_{n=1}^{\infty} a_n = \infty$ | 部分和趋近于 $\infty$ | @sec:series-partial-sums |
| $\sum_{n=1}^{\infty} a_{\sigma(n)}$ | $\sum a_n$经由双射$\sigma$的重排 | @sec:series-absolute |
