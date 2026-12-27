---
title: 本章小结
---

- 从$L^p$到$L^q$的界是一个点$(\frac1p, \frac1q)$，其类型如图（@def:hip-type）所示。
- 对于strip内的有界解析函数，垂直线上上确界的对数是凸函数（@thm:hip-three-lines）。允许以$a < \pi$为增长上限的$\exp(A e^{a|y|})$（@prop:hip-growth）。
- 作用于在两个点有界的复值函数的线性算子，其所有界值介于这两点之间，且具有常数$M_0^{1-\theta} M_1^\theta$（@thm:hip-riesz-thorin）。这证明了Hausdorff-Young与Young不等式（@cor:hip-hausdorff-young，@cor:hip-young）。
- 舒尔测试通过核函数和两个权重（@prop:hip-schur）来界定一个算子，并给出$\frac{1}{x + y}$（@prop:hip-hilbert-kernel）的精确范数。
- 具有在两个点处弱界条件的亚线性算子，在这两点之间有强界（@thm:hip-marcinkiewicz）。（$p_j \le q_j$与$q_0 \ne q_1$）
- 重排$f^*$具有与$f$相同的分布函数，且$t^{1/p} f^*(t)$定义了洛伦兹空间（@def:hip-rearrangement，@def:hip-lorentz）。
- 对于线性算子，若满足$p_0 \ne p_1$、$q_0 \ne q_1$、$q_j > 1$和$p \le q$（@thm:hip-restricted），指示函数的弱界已足够。
- 分数积分将 $L^p$ 映射到 $L^q$，适用于 $\frac1q = \frac1p - \frac an$ 和 $1 < p < \frac na$（@thm:hip-hls）。
- 里兹-托林定理也适用于一个解析族 $T_z$（@thm:hip-stein）。
- 幂法可以给出矩阵范数的下界；如果所有元素都是正的，并且满足$p \ge q$（@alg:hip-norm，@prop:hip-power），那么还能得到范数本身。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $S$ | 满足$\operatorname{Re} z$在0到1之间的闭带 | @sec:hip-three-lines |
| $M_0, M_1$ | 两个端点处的界限 | @sec:hip-riesz-thorin |
| $f^*$ | $f$的递减重排 | @sec:hip-lorentz |
| $L^{p,q}(\mu)$ | 洛伦兹空间 | @sec:hip-lorentz |
| $T_a$ | 与$x$的长度的$a - n$次幂作卷积 | @sec:hip-fractional |
| $T_z$ | 一族解析算子 | @sec:hip-stein |
