---
title: 本章小结
---

- 代数整数是$\mathbb{Z}[x]$中某个首一多项式的根。一个数$1$是代数整数，当且仅当它与一个有限生成的$\mathbb{Z}$-模相乘时保持该模不变（@def:bpq-algebraic-integer，@prop:bpq-module-criterion）。
- 代数整数构成一个环，有理数中的代数整数是整数，特征值都是代数整数（@thm:bpq-ring，@prop:bpq-rational，@prop:bpq-character-values）。
- 中心特征$\omega_\chi(C) = |C|\chi(g)/\chi(1)$是代数整数，所以$\chi(1)$整除$|G|$，甚至整除$[G : Z(G)]$（@prop:bpq-central-integral，@thm:bpq-degree-divides，@cor:bpq-center-degree）。
- 对本原单位根求和得到整数；如果一个单位根的平均值的伴随数都是代数整数，那么这个平均值是$0$，或者其绝对值为$1$（@prop:bpq-primitive-sums，@lem:bpq-average）。
- 若$\gcd(|C|, \chi(1)) = 1$，则$\chi(g) = 0$或$|\chi(g)| = \chi(1)$（@thm:bpq-class-lemma）。有一个阶为$p^k > 1$的共轭类的群不是单群（@thm:bpq-prime-power-class）。
- 每个阶为$p^aq^b$的群都是可解群（@thm:bpq-burnside）。
- 弗罗贝尼乌斯群的核是一个正规子群，补群为$H$，它等于特征$\theta_\psi$的核的交（@thm:bpq-frobenius-kernel）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{Z}[\alpha]$ | 由形如 $f(\alpha)$ 的数组成的环，其中 $f$ 是整系数多项式 | @sec:bpq-integers |
| $\omega_\chi(C)$ | $C$的类和（即类元素之和）在$\chi$的表示中作用的标量，等于$C$的大小乘以$\chi(g)/\chi(1)$ | @sec:bpq-degrees |
| $r_n(k)$ | 本原$n$次单位根的$k$次幂之和 | @sec:bpq-class-lemma |
| $\alpha_j$ | 单位根平均值$\alpha$的伴随数，其中每个根取$j$次幂 | @sec:bpq-class-lemma |
| $\theta_\psi$ | 弗罗贝尼乌斯群的不可约特征，它延拓了补群的特征$\psi$ | @sec:bpq-frobenius |
