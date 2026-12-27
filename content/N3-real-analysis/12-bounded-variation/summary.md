---
title: 本章小结
---

- 总变差$V_a^b(f)$是所有分割（@def:bv-variation）对应的和$\sum |f(x_i) - f(x_{i-1})|$的上确界，当它为有限值时（@def:bv-bounded-variation），称$f$具有有界变差。单调函数和利普希茨函数具有有界变差，且$V_a^b(f) = \int_a^b |f'|$对于$f$成立，其中@prop:bv-lipschitz具有连续导数。函数$x \sin(1/x)$在$[0, 1]$上连续，但变差无限（@ex:bv-xsin）。变差在区间上可叠加（@prop:bv-additive），当$f$连续时，它是当分割的细度趋于$0$时的和的极限（@prop:bv-mesh-limit，@alg:bv-variation）。
- 变差函数 $v(x) = V_a^x(f)$（@def:bv-variation-function）给出约当分解：一个函数具有有界变差，当且仅当它是两个增函数 $p = \frac12 (v + f - f(a))$ 和 $n = \frac12 (v - f + f(a))$（@thm:bv-jordan）的差。函数 $v$在 $f$连续处也连续（@prop:bv-variation-continuous）。
- 一个递增函数至多有可数多个跳跃，这些跳跃的总和不超过其整体增加量（@lem:bv-jump-sum）。它等于其跳跃函数与一个连续递增函数之和（@def:bv-jump-function，@thm:bv-jumps）。
- 兰兰函数是$C[0, 1]$（@eq:bv-cantor-equation）的压缩映射的不动点。它在$0$到$1$之间连续且单调递增，但在构造康托集时被移除的每个区间上保持常数（@prop:bv-cantor-function）。
- 黎曼-斯蒂尔杰斯积分$\int_a^b f \, d\alpha$是当网度趋于$0$（@def:bv-rs-sum，@def:bv-rs-integral）时，和式$\sum f(t_i)(\alpha(x_i) - \alpha(x_{i-1}))$的极限。分段积分器给出有限和（@prop:bv-step-integrator），而具有连续导数的积分器给出$\int f \alpha' \, dx$（@prop:bv-smooth-integrator）。对于递增的$\alpha$，上和与下和决定积分的存在性（@prop:bv-darboux-criterion）。
- 该积分对连续的$f$和$\alpha$成立，且为有界变差的@thm:bv-rs-exists，满足$|\int f \, d\alpha| \le \lVert f \rVert_\infty V_a^b(\alpha)$（@prop:bv-rs-bound）。它在区间上可叠加（@prop:bv-rs-additive），满足$\int f \, d\alpha + \int \alpha \, df = f(b)\alpha(b) - f(a)\alpha(a)$（@thm:bv-parts），并允许变量替换（@prop:bv-change-variables）。
- 一个具有分布函数$F$的随机量的期望值为$\int g \, dF$，无论其是离散型、连续型还是混合型分布（@eq:bv-mean，@ex:bv-mixed-distribution）。阿贝尔求和公式是带步长积分器的分部积分法（@prop:bv-abel-summation），它给出$0 \le H_N - \ln N - \gamma \le 1/N$（@ex:bv-harmonic）。第二个平均值定理将$\int_a^b \sin(x)/x \, dx$有界于$4/a$（@prop:bv-second-mean-value）。
- 在 $C[a, b]$ 上的正线性泛函 $\Lambda$ 是对一个单调函数的积分，该函数的变差为 $\Lambda(1)$（@prop:bv-riesz-positive）。Riesz 表示定理：$C[a, b]$ 上的每个有界线性泛函都是对一个有界变差函数的积分，且该函数的变差等于其范数（@thm:bv-riesz）。
