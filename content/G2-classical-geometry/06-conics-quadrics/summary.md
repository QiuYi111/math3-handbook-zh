---
title: 本章小结
---

- 一个焦点为$F$、准线为$d$、离心率为$e$的圆锥曲线，是所有满足$|PF| = e \operatorname{dist}(P, d)$的点的集合。当$e < 1$、$e = 1$或$e > 1$（@def:cnq-conic-focus，@def:cnq-eccentricity）时，它分别是椭圆、抛物线或双曲线，椭圆和双曲线有两个焦点（@thm:cnq-two-foci）。
- 达兰贝尔球证明平面截圆锥面得到一个圆锥曲线（@thm:cnq-dandelin）。椭圆的切线与两个焦点的连线所成的角相等（@prop:cnq-reflective）。
- 二次曲线 $q = x^{\mathsf T} A x + 2 b^{\mathsf T} x + c$ 的矩阵$3 \times 3$为 $\hat A$(@def:cnq-conic-matrix)。仿射变换使 $\hat A$ 按合同变换改变(@eq:cnq-change)，而 $q$ 恰是两条直线的乘积当且仅当 $\det \hat A = 0$(@prop:cnq-degenerate-det)。
- 一个等距变换将每条圆锥曲线移动到九种欧几里得标准形式之一（@thm:cnq-euclidean-normal-form），由$\operatorname{tr} A$、$\det A$和$\det \hat A$（@prop:cnq-invariants）所固定。
- 在仿射变换下，圆锥曲线有九种类型，由$A$和$\hat A$（@thm:cnq-affine-classification）的符号决定。每个椭圆都是一个圆的像（@cor:cnq-ellipse-image-circle）。
- 在空间中，二次曲面有十七种仿射类型（@thm:cnq-quadric-classification）。单叶双曲面与双曲抛物面都具有两条由直线构成的直纹（@thm:cnq-rulings）。
- 一个非退化的圆锥曲线的点$P$有切线$\hat P^{\mathsf T} \hat A \hat x = 0$（@prop:cnq-tangent）。五个点，其中没有四个共线，恰在唯一一个圆锥曲线上（@thm:cnq-five-points），且通过四个点（其中没有三个共线）的圆锥曲线构成一个束，包含三组直线对（@prop:cnq-pencil）。
- @alg:cnq-classify 通过精确的对称消元法判定二次曲线的类型，@alg:cnq-five-points 通过求一个 $5 \times 6$ 矩阵的零空间，找出过五点的二次曲线。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $e$ | 椭圆的偏心率 | @sec:cnq-conics |
| $\hat x$ | 点$x$加上坐标$1$ | @sec:cnq-matrices |
| $\hat A$ | 二次曲线或二次曲面的矩阵 | @sec:cnq-matrices |
| $Z(q)$ | 二次曲线或二次曲面的点的集合 $q$ | @sec:cnq-matrices |
| $(n_+, n_-)$ | 对称矩阵的符号 | @sec:cnq-affine |
| $s q_1 + t q_2$ | $q_1$与$q_2$张成的笔矢的一个成员 | @sec:cnq-five-points |
