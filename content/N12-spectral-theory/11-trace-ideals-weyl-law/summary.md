---
title: 本章小结
---

- 正方形可以从热迹中得知它的面积和周长（@ex:trid-square-trace）。
- $\mathcal{S}_p$是具有$\sum_n s_n^p < \infty$（@def:trid-schatten）的紧算子集合。Ky Fan不等式使其成为一个赋范理想（@thm:trid-ideal），Horn不等式给出Hölder不等式（@thm:trid-holder）。
- 迹不依赖于基（@prop:trid-trace），$\mathcal{S}_p$、$\mathcal{S}_1$以及紧算子的对偶分别是$\mathcal{S}_q$、$B(\mathcal{H})$和$\mathcal{S}_1$（@thm:trid-duality）。
- $\lVert f(x) T_g \rVert_{\mathcal{S}_2} = \lVert f \rVert_2 \lVert g \rVert_2$（@prop:trid-kss-two），而Kato-Seiler-Simon不等式将其推广到$p \ge 2$（@thm:trid-kss）。
- Birman-Schwinger 原理（@thm:trid-birman-schwinger）用$\lVert V \rVert_R^2/(16\pi^2)$（@cor:trid-bs-bound）来给出$\mathbb{R}^3$中束缚态数量的上界。
- $(4\pi t)^{n/2} \operatorname{tr} e^{t\Delta_U} \le |U|$（@prop:trid-heat-upper），当边界层很薄时（@thm:trid-heat-trace），误差为$O(\sqrt t)$。
- Karamata 定理（@thm:trid-karamata）把这一点变为每个有限测度开集的韦伊定律（@thm:trid-weyl-law）。
- 浴缸引理给出了Berezin-Li-Yau不等式（@thm:trid-li-yau）。
- 对圆盘的热迹作拟合，可以恢复它的面积和周长（@alg:trid-heat-fit）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $s_n(A)$ | $A$的第$n$个奇异值 | @sec:trid-schatten |
| $\mathcal{S}_p$ | 施特拉滕类及其范数 | @sec:trid-schatten |
| $\operatorname{tr} A$ | $A \in \mathcal{S}_1$的迹 | @sec:trid-trace |
| $T_g$ | 符号为$g$的傅里叶乘子 | @sec:trid-kss |
| $W$, $K_E$ | 函数 $\lvert V \rvert^{1/2}$ 和算子 $W R_E W$ | @sec:trid-birman-schwinger |
| $\lVert V \rVert_R$ | $V$的 Rollnik 范数 | @sec:trid-birman-schwinger |
| $N(\lambda)$ | 第9章中的特征值计数函数$N(\lambda, -\Delta_U)$ | @sec:trid-heat-trace |
| $p_I(t, x, y)$ | 区间 $I$ 的狄利克雷热核 | @sec:trid-heat-trace |
| $d(x)$ | 从$x$到$U$的补集的距离 | @sec:trid-heat-trace |
| $\omega_n$ | 单位球在$\mathbb{R}^n$中的体积 | @sec:trid-weyl |
| $j_{m,k}$ | $J_m$的第$k$个正零点 | @sec:trid-computing |
