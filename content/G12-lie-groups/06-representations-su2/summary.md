---
title: 本章小结
---

- $SU(2)$对每一个$m \ge 0$，在两个变量的次数为$m$的齐次多项式上有一个维度为$m + 1$的不可约表示$V_m$。$V_m$是$SO(3)$的表示，当且仅当$m$为偶数（@thm:sutw-irreducible）。
- $V_m$在$d(t)$处的特征是$\sin((m+1)t)/\sin t$，$d(t)$是$2t$的变换。一个类函数的平均值是$\frac2\pi\int_0^\pi f(t)\sin^2 t \, dt$（@thm:sutw-integration）。
- $\chi_m$是正交完备的（@thm:sutw-complete）。特征决定表示。
- $V_m \otimes V_n = V_{m+n} \oplus V_{m+n-2} \oplus \dots \oplus V_{|m-n|}$，带有显式映射 $T_r$（@thm:sutw-clebsch-gordan）。
- $\mathcal{P}_l = \mathcal{H}_l \oplus |v|^2\mathcal{H}_{l-2} \oplus \cdots$和$\mathcal{H}_l \cong V_{2l}$的和在$L^2(S^2)$中正交且稠密（@thm:sutw-harmonics）。
- 卡西米尔元在 $V_m$ 上的值为 $-\frac14m(m+2)$。在球面上的函数上，它就是拉普拉斯-贝尔特拉米算子，在 $\mathcal{H}_l$ 上的值为 $-l(l+1)$（@prop:sutw-casimir）。
- 威格纳矩阵有显式公式（@thm:sutw-wigner-formula），其中间项是勒让德多项式（@prop:sutw-middle）。
- 当$m$为偶数时，$V_m$属于实型；当$m$为奇数时，属于四元数型。$\chi(g^2)$的积分为$1$、$0$或$-1$，并据此判断类型（@thm:sutw-indicator）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\chi_V$, $\chi_m$ | $V$与$V_m$的特征 | @sec:sutw-representations |
| $V_m$, $p_j$ | 度为 $m$ 的 $z_1, z_2$ 多项式，及其基底 | @sec:sutw-irreducible |
| $d(t)$ | 兰兰关于$2t$绕$z$轴的$SU(2)$元素 | @sec:sutw-irreducible |
| $r(\beta)$ | 兰兰关于$\beta$绕$y$轴的$SU(2)$元素 | @sec:sutw-irreducible |
| $\Omega$, $T_r$ | 兰兰在$z, w$上的算子，以及映射$V_m \otimes V_n \to V_{m+n-2r}$ | @sec:sutw-clebsch-gordan |
| $L$, $L_S$ | $\mathbb{R}^3$的拉普拉斯算子和$S^2$上的拉普lace-贝尔特拉米算子 | @sec:sutw-harmonics |
| $\mathcal{P}_l$, $\mathcal{H}_l$ | 度为$l$的齐次与调和多项式 | @sec:sutw-harmonics |
| $C$ | 需求式元素 $X_1^2 + X_2^2 + X_3^2$ | @sec:sutw-harmonics |
| $D^m(g)$ | $g$ 在 $V_m$ 上的维格纳矩阵 | @sec:sutw-wigner |
| $P_l$ | 度为$l$的勒让德多项式 | @sec:sutw-wigner |
