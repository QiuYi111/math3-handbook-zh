---
title: 本章小结
---

- 若 $\lVert B x \rVert \le a \lVert A x \rVert + b \lVert x \rVert$，则称 $B$ 是 $A$-有界的；相对界是 $\lVert B (A - i\mu)^{-1} \rVert$ 的极限（@prop:krel-relative-resolvent）。
- Kato-Rellich：对称扰动若相对界小于 $1$，则保持自伴性、定义域、核心及下界（@thm:krel-kato-rellich）。因此，若 $V \in L^2(\mathbb{R}^3) + L^\infty(\mathbb{R}^3)$，则 $-\Delta + V$ 在 $H^2$ 上自伴，氢原子即属此例（@thm:krel-kato）。
- KLMN：型界小于 $1$ 的型给出有下界的自伴算子（@thm:krel-klmn）。借助 Hardy 不等式，它给出了 $c < \frac14$ 时的 $-\Delta - c/|x|^2$（@thm:krel-hardy）；点相互作用是型和（@prop:krel-delta）。
- 瑞斯投影将圆内的谱部分分离出来（@prop:krel-riesz-projection），孤立的有限重特征值是稳定的（@thm:krel-stability）。
- 在类型（A）的解析族中，简单孤立特征值是解析的（@thm:krel-rellich），其雷利-施罗德INGER系数为@prop:krel-rayleigh-schrodinger，导数为@prop:krel-hellmann-feynman。耦合可避免交叉（@ex:krel-crossing）。
- 非谐级数的收敛半径为 $0$，但它是渐近的（@eq:krel-anharmonic-series，@eq:krel-bender-wu）。
- 强预解极限不能增加谱，范数预解极限也不能减少谱（@thm:krel-spectral-continuity）；在核心上收敛可推出强预解收敛（@eq:krel-core-test，@ex:krel-boxes）。
- Hermite 基给出精确的矩阵和基态；Bender-Wu 递推精确地给出级数（@alg:krel-hermite-matrix，@alg:krel-bender-wu）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $c(\mu)$ | $B (A - i \mu)^{-1}$的范数 | @sec:krel-relative |
| $H_\alpha$ | 点相互作用 $-\frac{d^2}{dx^2} + \alpha \delta$ | @sec:krel-klmn |
| $P_\Gamma$ | 圆的里斯投影 $\Gamma$ | @sec:krel-riesz |
| $T(\beta)$ | 一种类型（A）的解析族 | @sec:krel-analytic |
| $E_k$ | Rayleigh-Schrödinger 级数的第 $k$ 个系数 | @sec:krel-analytic |
| $H_{osc}$ | 振子 $-\frac{d^2}{dx^2} + x^2$ | @sec:krel-anharmonic |
| $H(\beta)$ | 非谐振子 $-\frac{d^2}{dx^2} + x^2 + \beta x^4$ | @sec:krel-anharmonic |
| $H_L$ | $(-L, L)$ 上的狄利克雷拉普拉斯算子加上 $-1$ 外部部分 | @sec:krel-convergence |
