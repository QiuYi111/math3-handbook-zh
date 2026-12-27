---
title: 本章小结
---

- 点的吹胀将该点替换为该点处的方向集合。对于平面，它有两个坐标图，$(x, y_1) \mapsto (x, xy_1)$和$(x_1, y) \mapsto (x_1y, y)$（@def:blw-plane，@def:blw-variety）。
- 在曲面的光滑点处，吹胀仍是光滑的，且$E$同构于$\mathbb{P}^1$（@prop:blw-local）。
- $f$的严格变换是$f_1 = f(x, xy_1)/x^m$。它与$E$交于切线方向（@prop:blw-strict）。
- 对于$X \subseteq \mathbb{A}^n$，例外集由切锥的直线组成。该锥使用$I(X)$中所有元素的最低次部分（@thm:blw-tangent-cone）。
- 有限次吹胀使没有重因式的平面曲线在任意特征下变得光滑。每一步使$\delta$减少$m(m - 1)/2$（@thm:blw-resolution）。若$\operatorname{char} k \ne 2$，则类型$A_n$变为$A_{n - 2}$（@prop:blw-double）。
- 若$F$与$G$在$p$处没有公共分支，则$i_p(F, G) = \sum_q m_q(F)m_q(G)$，求和范围是$p$及其无穷近点（@thm:blw-noether）。
- 在特征 $0$下，次数为 $d$的不可约曲线的几何亏格为 $(d - 1)(d - 2)/2 - \sum_q m_q(m_q - 1)/2$（@thm:blw-genus）。
- 二次克雷莫纳变换是三次吹胀后接三次收缩（@prop:blw-cremona）。在一个点处吹胀的二次曲面，是在两个点处吹胀的平面（@prop:blw-quadric）。
- 在$r$个点处吹胀的平面上，两条没有公共分支的曲线有$dd' - \sum_i m_im_i'$个公共交点，按重数计算（@thm:blw-classes）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\widetilde{X}$, $\sigma$ | 簇$X$在一点处的吹胀，以及它到$X$的映射 | @sec:blw-point |
| $E$, $E_i$ | 吹胀的例外曲线，以及$p_i$上方的那条 | @sec:blw-point |
| $\widetilde{C}$ | 曲线$C$的严格变换 | @sec:blw-strict |
| $C_0X$ | $X$在$0$处的切锥 | @sec:blw-strict |
| $f_*$ | 原点处$f$的最低部分 | @sec:blw-strict |
| $\delta(p)$ | 曲线在$p$处的局部环$\mathcal{O}$及其整闭包$\mathcal{O}'$所对应的$\mathcal{O}'/\mathcal{O}$的维数 | @sec:blw-resolution |
| $m_q(F)$ | $F$在无穷近点$q$处的重数 | @sec:blw-noether |
| $(d; m_1, \dots, m_r)$ | 在$r$个点处吹胀的平面上曲线的类 | @sec:blw-classes |
