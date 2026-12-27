---
title: 本章小结
---

- $k^n$的$r$维子空间构成一个射影簇，即格拉斯曼簇。一个子空间对应它的普吕克坐标，即一个以该子空间的一组基为行的矩阵@thm:grsm-embedding的$r \times r$阶子式。
- 坐标卡$p_I \ne 0$是仿射空间$\mathbb{A}^{r(n - r)}$。因此$\mathrm{Gr}(r, n)$是光滑的、不可约的有理簇，维数为$r(n - r)$（@prop:grsm-charts）。
- $\mathbb{P}^3$中的直线构成$\mathbb{P}^5$中的克莱因二次曲面$Q = 0$。两条直线相交或重合，当且仅当$B(p, p') = 0$。该二次曲面中的平面是集合$\Pi_a$和$\Pi_h$，其中的直线是线丛（@prop:grsm-klein）。
- 关联簇由处于给定位置的子空间对构成。一个投影的纤维给出它的维数，并说明它不可约；另一个投影则回答了问题（@prop:grsm-incidence）。
- $\mathbb{P}^3$中每个次数为$3$的曲面都含有一条直线，一般的曲面只含有限条直线。一般地，次数为$d \ge 4$的曲面不含任何直线（@thm:grsm-lines-surfaces）。
- 简化阶梯形将子空间分为$\binom{n}{r}$施布特胞腔，每个胞腔是一个仿射空间。在$\mathbb{F}_q$上，这给出了子空间的个数（@thm:grsm-cells）。
- 如果$\Delta \ne 0$，恰好有两条直线与$\mathbb{P}^3$中给定的四条直线都相交。在适当的坐标下，这些截线属于一个$2 \times 2$矩阵的特征直线（@thm:grsm-four-lines）。
- Schubert 演算把“且”写成乘积，把“或”写成和。对于$\mathbb{P}^3$中的直线，它给出$\sigma_1^4 = 2\sigma_{22}$（@prop:grsm-rules）。在特征$0$下，这些数对每个格拉斯曼簇中的一般旗标都正确（@thm:grsm-schubert，已陈述）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $T_a$ | 点$[sa : ta]$所在的直线，是$L_1$、$L_2$和$L_3$的公截线 | @sec:grsm-opening |
| $\mathrm{Gr}(r, n)$ | 格拉斯曼簇，即$k^n$的$r$维子空间构成的簇 | @sec:grsm-variety |
| $p_I$, $p_{ij}$ | 子空间、直线的普吕克坐标 | @sec:grsm-variety |
| $G_I$ | 坐标卡$p_I \ne 0$ | @sec:grsm-variety |
| $Q$ | 克莱因二次曲面的二次型 | @sec:grsm-klein |
| $B$ | $Q$的对称双线性型 | @sec:grsm-klein |
| $\Pi_a$, $\Pi_h$ | 过点$a$的直线，平面$h$内的直线 | @sec:grsm-klein |
| $\mathrm{Fl}(r_1, \dots, r_m; n)$ | 这些维数的子空间链构成的簇 | @sec:grsm-incidence |
| $\mathcal{L}(X)$ | 曲面$X$上的直线构成的簇 | @sec:grsm-lines |
| $C_I$ | 主元为$I$的子空间构成的 Schubert 胞腔 | @sec:grsm-schubert |
| $d(I)$ | 胞腔$C_I$的维数 | @sec:grsm-schubert |
| $X_I$ | Schubert 簇，即$C_I$的闭包 | @sec:grsm-schubert |
| $\Delta$ | 决定四条直线是否恰好有两条截线的行列式 | @sec:grsm-four-lines |
| $\sigma_1$, $\sigma_2$, $\sigma_{11}$, $\sigma_{21}$, $\sigma_{22}$ | Schubert 演算中对一条直线的条件 | @sec:grsm-four-lines |
