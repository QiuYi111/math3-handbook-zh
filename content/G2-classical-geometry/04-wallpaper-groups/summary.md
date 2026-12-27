---
title: 本章小结
---

- 一个等距变换的离散群在每个圆盘中都只有有限个每个点的像（@def:wpg-discrete）。它的平移组成一个正规子群$T$，其向量为$\Lambda$，而$G/T$是由线性部分构成的点群$G_0$（@def:wpg-translation-subgroup、@def:wpg-point-group、@prop:wpg-exact-sequence）。点群把$\Lambda$映到自身（@prop:wpg-point-group-acts），且$\Lambda$是$\{0\}$、循环群或平面格（@lem:wpg-discrete-translations）。
- 一个带状群在一个方向上有平移，共有七个（@def:wpg-frieze-group，@thm:wpg-seven-friezes）。
- 每个平面格点都有一个简化基，它给出格点的最短向量（@def:wpg-lattice，@def:wpg-reduced-basis，@prop:wpg-reduced-basis）。存在五种类型的格点（@thm:wpg-five-lattices，@def:wpg-lattice-type）。保持格点的旋转其阶数为$1$，$2$，$3$，$4$或$6$（@thm:wpg-crystallographic）。
- 一个墙纸群在两个方向上有平移（@def:wpg-wallpaper-group）。它的点群是十个群之一，且它决定了晶格的类型（@thm:wpg-ten-point-groups）。对称性群是半直积$T \rtimes G_0$（@def:wpg-symmorphic，@prop:wpg-symmorphic-split）。
- 在仿射等价意义下，恰好有十七个墙纸群（@lem:wpg-reflection-lattice，@thm:wpg-seventeen）。其中有四个不是对称性群：pg、pmg、pgg 和 p4g。
- 一张问题表可以指出图案所属的群（@fig:wpg-flowchart）。基本域的面积等于一个单元格的面积除以$\lvert G_0 \rvert$（@def:wpg-fundamental-domain，@prop:wpg-domain-area）。每个群的轨形标记具有成本$2$（@def:wpg-orbifold-signature，@thm:wpg-cost）。
- 一个程序约化一个基（@alg:wpg-lattice-reduce），并从其生成元中命名一组（@alg:wpg-identify）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Lambda$ | 一个群的平移向量的格 | @sec:wpg-discrete |
| $G_0$ | 一个等距变换群的点群，即其线性部分的群 | @sec:wpg-discrete |
