---
title: 本章小结
---

- 一个$H^1$原子支撑在立方体$Q$上，其积分为$0$，且满足$|a| \le \frac{1}{|Q|}$（@def:hhs-atom）。空间$H^1$由和$\sum_j c_j a_j$组成，其中$\sum_j |c_j| < \infty$。其范数是这些和的下确界（@def:hhs-hardy-space），且它是一个巴拿赫空间（@prop:hhs-complete）。
- 对$1 < q \le \infty$，$L^q$原子给出相同的空间（@prop:hhs-l2-atoms）。
- 设$T$在$L^2$上有界，且其核满足Hörmander条件。则$T$把$H^1$映射到$L^1$（@thm:hhs-singular）。
- 对于$f \in L^1$，下列每个条件都等价于$f \in H^1$：$M_\Phi f \in L^1$，$\mathcal{G} f \in L^1$（@thm:hhs-maximal），以及对所有$j$成立的$R_j f \in L^1$（@thm:hhs-riesz）。在直线上，最后一个条件是$Hf \in L^1$。
- $H^1$的对偶空间是BMO。若$fb \in L^1$，该泛函为$\int fb$；一般情况下为$\sum_j c_j \int a_j b$（@thm:hhs-duality）。
- 设 $n \ge 2$, $1 < p < \infty$, $E \in L^p$, $B \in L^{p'}$, $\operatorname{div} E = 0$ 和 $\operatorname{curl} B = 0$。则 $E \cdot B \in H^1$（@thm:hhs-div-curl）。所以 $\det Du \in H^1$对实数 $u_i \in W^{1,n}$（@cor:hhs-jacobian）。
- 一个在$L^2$上有界、且从$H^1$到$L^1$有界的线性算子，对$1 < p < 2$在$L^p$上也有界（@thm:hhs-interpolation）。
- @alg:hhs-hilbert-l1计算阶跃函数的$\lVert Hf \rVert_1$，@alg:hhs-atoms则对表的二进制原子进行计算。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $H^1(\mathbb{R}^n)$ | 实Hardy空间 | @sec:hhs-atoms |
| $\lVert f \rVert_{H^1}$ | 对$f$的所有原子分解取$\sum_j \lvert c_j \rvert$所得的下确界 | @sec:hhs-atoms |
| $\mathcal{G} f$ | 极大函数 | @sec:hhs-maximal |
| $M_\Phi f$ | 单个核$\Phi$的极大函数 | @sec:hhs-maximal |
| $\ell_b$ | 由函数$b \in \mathrm{BMO}$在$H^1$上定义的泛函 | @sec:hhs-duality |
