---
title: 本章小结
---

- 对于速度为$\ell$的测地线，能量的二阶变分为$I(V, V) + \langle Z, \gamma' \rangle |_a^b$。仅长度考虑$V^\perp$，带有因子$\frac{1}{\ell}$（@thm:svar-second-variation）。若$I(V, V) < 0$在具有$V(a) = 0$和$V(b) = 0$的场中成立，则在$\gamma$附近存在更短的曲线（@cor:svar-minimum）。
- 没有共轭点时，在两端取定值的雅可比场使$I$取最小值（@lem:svar-index-lemma）。经过第一个共轭点后，测地线在邻近曲线中不再最短（@thm:svar-jacobi）。在此之前它是最短的（@prop:svar-near）。
- 测地线的指数是其内部共轭点的个数（含重数）（@thm:svar-morse-index）。
- 切点是第一个共轭点，或两条最短测地线的公共终点（@thm:svar-cut-characterization）。集合$M \setminus \operatorname{Cut}(p)$与$\mathbb{R}^n$微分同胚，且$\operatorname{Cut}(p)$的测度为$0$（@thm:svar-cut-domain）。若最近的切点不是共轭点，则通往它的两条最短测地线在该点正面相交（@lem:svar-klingenberg）。
- 若$M$完备且满足$\operatorname{Ric} \ge (n-1)k > 0$，则$M$是紧致的，$\operatorname{diam} M \le \pi/\sqrt{k}$，且$\pi_1(M)$有限（@thm:svar-bonnet-myers，@cor:svar-finite-group）。因此$S^1 \times S^{n-1}$与$T^n$上都不存在满足$\operatorname{Ric} > 0$的度量。
- 设$M$是紧致的且具有$K > 0$。若$n$为偶数且$M$是定向的，则它是单连通的。若$n$为奇数，则它是定向的（@thm:svar-synge）。具有$\dim A + \dim B \ge n$的紧致全测地子流形会相交（@thm:svar-frankel）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $I(V, W)$ | 测地线的指数形式 | @sec:svar-second |
| $\mathcal{V}$ | 沿$\gamma$且在两端为$0$的法向量场 | @sec:svar-second |
| $i(\gamma)$ | 测地线的指数 | @sec:svar-index |
| $c(\xi)$ | 方向$\xi$上的割距离 | @sec:svar-cut |
| $\operatorname{Cut}(p)$ | $p$的割迹 | @sec:svar-cut |
| $\Omega_p$ | 切点集内的定义域在$T_pM$ | @sec:svar-cut |
| $\operatorname{diam} M$ | 直径 | @sec:svar-bonnet-myers |
