---
title: 本章小结
---

- 域上的多项式可以带余除法，余式次数小于除式（@prop:minp-division）。欧几里得算法求出首一最大公因式$g$以及多项式$s, t$，满足$s a + t b = g$（@prop:minp-bezout）。每个正次数的多项式均可唯一地表示为不可约多项式的乘积，仅相差顺序和常数因子（@prop:minp-unique-factorization）。
- 对于一个算子$T$和一个多项式$p$，算子$p(T)$将$x$替换为$T$。映射$p \mapsto p(T)$保持和与积，因此$T$的多项式相互交换，它们的核和像在$T$下不变。若$Tv = \lambda v$，则$p(T) v = p(\lambda) v$，算子$p(T)$的特征值是数$p(\lambda)$（@prop:minp-spectral-mapping）。
- 使$T$为零的多项式是某个首一多项式$m_T$的倍数，即最小多项式（@thm:minp-minimal-polynomial）。它的根是$T$的特征值。向量的最小多项式$m_{T,v}$来自克雷洛序列中的第一个线性关系$v, Tv, T^2 v, \dots$，而$m_T$是基上的$m_{T,v_i}$的最小公倍数（@prop:minp-lcm）。
- 凯莱-哈密顿定理：$\chi_T(T) = 0$（@thm:minp-cayley-hamilton）。所以$m_T$整除$\chi_T$，并且两者的不可约因式相同。用伴随矩阵的证明在每个交换环上都成立。直接代入$\det(TI - T) = 0$不是证明。
- 若$m_T = p_1^{e_1} \cdots p_k^{e_k}$由互异的首一不可约因子$p_i$构成，则$V$是不变子空间$V_i = \ker p_i(T)^{e_i}$的直和，且其到各个子空间的投影是$T$的关于Bézout公式（@thm:minp-primary-decomposition）给出的多项式。
- 一个算子恰当且仅当它的最小多项式分解为互异的一次因式（@thm:minp-diagonalizable）。一个平方自由的$m_T$具有$\gcd(m_T, m_T') = 1$，这可通过欧几里得算法检验，无需求根。可对角化的算子在不变子空间上的限制仍是可对角化的。
- 若$m_T$可对角化，则$T = S + N$以一种方式分解为$S$可对角化的部分、$N$幂零的部分和$SN = NS$，且$S$与$N$是$T$（@thm:minp-jordan-chevalley）的多项式。则$e^{tT} = e^{tS} e^{tN}$成立，且$e^{tN}$的级数终止。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $F[x]$ | $x$中的域$F$上的多项式 | @sec:minp-polynomials |
| $\gcd(a, b)$ | 两个多项式的首一最大公因式 | @sec:minp-polynomials |
| $m_T$ | 运算子的最小多项式 $T$ | @sec:minp-minimal-polynomial |
| $m_{T,v}$ | 向量 $v$ 在 $T$ 下的最小多项式 | @sec:minp-minimal-polynomial |
