---
title: 本章小结
---

- 若$p \mid a^n - 1$，则$a$模$p$的阶整除$n$和$p - 1$（@prop:oly-order-divides）。取$n$的最小素因子，这表明$n \mid 2^n - 1$仅对$n = 1$成立（@prop:oly-n-divides-2n）。
- 对于奇素数$p$，若$p \mid a - b$且$p \nmid ab$，则$v_p(a^n - b^n) = v_p(a - b) + v_p(n)$（@thm:oly-lte）。对于$p = 2$和偶数的$n$，要加上项$v_2(a + b) - 1$（@thm:oly-lte-two）。
- 维塔跳跃将二次方程的一个根替换为另一个根，并下降到一个较小的解（@def:oly-vieta-jump）。它证明当$(x^2 + y^2)/(xy + 1)$为整数时，@prop:oly-imo1988是完全平方数，且它从$(1, 1, 1)$构建出所有的马尔科夫三元组（@thm:oly-markov-tree）。
- $a^n - b^n$有一个质因数，它不整除任何更早的$a^k - b^k$；但$2^6 - 1$以及$n = 2$中$a + b$为2的幂的情形除外（@thm:oly-zsigmondy）。$\Phi_n(a)$的非本原质因数只有$n$的最大质因数，且只出现一次（@prop:oly-zsigmondy-weak）。
- 选一个好的模数，幂就只会取很少几个值：平方模8，四次方模16，立方模7和模9（@prop:oly-cubes-mod-9）。同余不能排除有解的方程；这时再用因式分解和大小关系来完成证明。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Phi_n(x)$ | 第$n$个分圆多项式 | @sec:oly-zsigmondy |
