---
title: 本章小结
---

- 从光滑射影曲线到射影簇的任何有理映射都是态射（@prop:cdiv-extend）。以$k$为基域、次数为$1$的任何有限生成域，都与某条光滑射影曲线的函数域同构（@thm:cdiv-model）。
- 次数为$n$的非恒常态射在每个纤维中都有$n$个点，按分歧指数计重数（@thm:cdiv-degree）。因此函数的除子次数为$0$（@cor:cdiv-degree-zero）。
- 亏格$g$是缺陷$\deg D + 1 - l(D)$的最大值。当$\deg D$足够大时，缺陷等于$g$（@thm:cdiv-riemann）。
- 特殊指数$i(D) = l(D) - \deg D - 1 + g$是极部上独立条件的个数（@prop:cdiv-index）。在$\Omega$中，分铸（repartition）上的线性形式构成一个维数为$1$的$k(C)$向量空间（@prop:cdiv-dual），它们的除子是典范除子。
- 黎曼-罗赫定理：$l(D) - l(K - D) = \deg D + 1 - g$（@thm:cdiv-riemann-roch）。所以$l(K) = g$且$\deg K = 2g - 2$，并且当$\deg D \ge 2g - 1$时有$l(D) = \deg D + 1 - g$（@cor:cdiv-canonical-degree）。
- 若$\deg D \ge 2g + 1$，则$\varphi_D$把曲线嵌入射影空间（@prop:cdiv-large-degree）。亏格为$0$的曲线同构于$\mathbb{P}^1$，亏格为$1$的曲线同构于光滑平面三次曲线（@prop:cdiv-low-genus）。
- 在特征$0$下，微分的留数之和为$0$（@prop:cdiv-residues），并且非零微分的除子都是典范除子（@prop:cdiv-canonical）。
- 一条光滑平面曲线的次数为$d$时，其亏格为$(d - 1)(d - 2)/2$（@thm:cdiv-plane-genus）。
- 在特征$0$下，次数为$n \ge 1$的态射$C \to C'$给出$2g(C) - 2 = n(2g(C') - 2) + \sum_p(e_p - 1)$（@thm:cdiv-hurwitz）。
- 在$\mathbb{C}$上，亏格是黎曼曲面的柄的数量（@prop:cdiv-link）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{ord}_p f$ | 在点 $p$ 处 $f$ 的阶 | @sec:cdiv-curves |
| $\operatorname{div} f$ | 函数 $f$ 的除子 | @sec:cdiv-degree |
| $n_p(D)$ | 除子$D$中$p$的系数 | @sec:cdiv-degree |
| $e_p$ | 在$p$处的分歧指数 | @sec:cdiv-degree |
| $D \sim E$ | $D - E$是某个函数的除子 | @sec:cdiv-degree |
| $\operatorname{Cl}(C)$ | 除子类的群，以及其中次数为$0$的$\operatorname{Cl}^0(C)$部分 | @sec:cdiv-degree |
| $L(D)$ | 黎曼-罗赫空间：满足$\operatorname{div} f + D \ge 0$的函数$f$，以及$0$ | @sec:cdiv-spaces |
| $l(D)$ | $L(D)$的维度 | @sec:cdiv-spaces |
| $\lvert D\rvert$ | 有效除子的线性系$E \sim D$ | @sec:cdiv-spaces |
| $\varphi_D$ | 由$L(D)$的一组基给出的到射影空间的映射 | @sec:cdiv-spaces |
| $s(D)$ | 缺陷 $\deg D + 1 - l(D)$ | @sec:cdiv-riemann |
| $g$ | 亏格 | @sec:cdiv-riemann |
| $\mathcal{R}$ | 分铸（分式的主部数据） | @sec:cdiv-repartitions |
| $\mathcal{R}(D)$ | 极点受$D$限制的分铸 | @sec:cdiv-repartitions |
| $i(D)$ | 特殊指数 | @sec:cdiv-repartitions |
| $\Omega(D)$ | 分铸上的线性形式，在$\mathcal{R}(D)$上为零，在$k(C)$上取值为$0$ | @sec:cdiv-repartitions |
| $\Omega$ | $\Omega(D)$空间的并集 | @sec:cdiv-repartitions |
| $K$ | 一个典范除子 | @sec:cdiv-repartitions |
| $\operatorname{Res}_p\omega$ | $\omega$在$p$处的留数 | @sec:cdiv-differentials |
