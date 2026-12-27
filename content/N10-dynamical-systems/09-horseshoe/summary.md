---
title: 本章小结
---

- 兰兰地图将单位正方形拉伸$3$，压缩$\frac13$，并将其折叠回自身（@def:hors-horseshoe、@eq:hors-map、@fig:hors-construction）。在两个竖直条带内，它表现为仿射变换，其第一个坐标遵循@eq:hors-tent的帐篷映射$T$。那些整个轨道都保持在正方形内的点构成$\Lambda = C \times C$，这是一个康托集（@prop:hors-product-cantor、@fig:hors-cantor-product）。
- 一个点的编码列出它的轨道所经过的条带（@def:hors-itinerary，@fig:hors-nested）。$T$的行程编码是从$C$到$\Sigma_2$的同胚（@lem:hors-tent-itinerary），而编码是从$\Lambda$上的$f$到双边移位的共轭（@thm:hors-horseshoe-conjugacy）。因此$f$有$2^n$个周期为$n$的点，这些点在$\Lambda$中稠密，并且有一条稠密轨道（@prop:hors-periodic，@ex:hors-period-three）。
- 双曲集带有一个分解，分成收缩方向和扩张方向，并且在导数下不变（@def:hors-hyperbolic-set）。这个分解是唯一的、连续的（@thm:hors-hyperbolic）。具有一致扩张性的不变锥可以给出这种分解（@prop:hors-cones，@eq:hors-cone-bound）。阿诺索夫微分同胚在整个流形上都是双曲的，猫映射就是一个例子（@def:hors-anosov，@prop:hors-cat-anosov，@fig:hors-cat）。
- 双曲集中的每一点都有局部稳定流形和局部不稳定流形（@eq:hors-local-sets，@prop:hors-local-manifolds）。马蹄具有局部乘积结构 $[p, q] = (x_p, y_q)$（@def:hors-local-product，@ex:hors-local-product），并且是扩张性的（@prop:hors-expansive）。
- Hénon 映射$H(x, y) = (1 - a x^2 + y, bx)$是平面上的微分同胚，与@eq:hors-henon-f的$F$共轭（@def:hors-henon-map，@eq:hors-henon）。在阈值@eq:hors-threshold以上，留在正方形$Q$内的轨道由第一坐标的符号编码，编码通过序列上的压缩映射得到（@eq:hors-henon-recurrence，@eq:hors-floor，@eq:hors-contraction，@thm:hors-henon，@fig:hors-henon-square，@fig:hors-cones）。周期轨道和这个集合本身由@alg:hors-periodic和@alg:hors-henon计算。马蹄在映射的 $C^1$ 小扰动下保持不变（@thm:hors-persistence）。当$a = 1.4$和$b = 0.3$时，该映射有@fig:hors-henon-attractor所示的吸引子。
- 由 λ 引理，穿过鞍点稳定流形的曲线，在正迭代下沿不稳定流形被拉伸（@thm:hors-lambda-lemma，@fig:hors-lambda）。一个横截同宿点会在同宿轨道附近给出某个迭代的马蹄（@thm:hors-smale-birkhoff）。线性模型中的证明见@eq:hors-excursion、@eq:hors-model-map和@fig:hors-homoclinic。
- 如果流的某个庞加莱映射含有马蹄，那么这个流就有马蹄：受迫振子、带有同宿轨道的鞍焦点以及@eq:hors-shilnikov（@prop:hors-shilnikov），还有洛伦兹方程。
