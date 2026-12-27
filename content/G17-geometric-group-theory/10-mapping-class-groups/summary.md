---
title: 本章小结
---

- 两条曲线交点数最少，当且仅当它们没有大圆（@thm:mcgs-bigon）。在环面上，这个数是$|ps - qr|$（@prop:mcgs-torus-curves）。
- 该群对圆盘是平凡的，对环面是$\mathbb{Z}$，对环面是$\mathrm{SL}(2, \mathbb{Z})$（@lem:mcgs-alexander、@prop:mcgs-annulus、@thm:mcgs-torus）。一个类由割开曲面为圆盘的弧的像确定（@lem:mcgs-arcs）。
- 德恩扭转满足$i(T_a^k(b), b) = |k|\,i(a, b)^2$（@prop:mcgs-twist-formula）。它们可交换当且仅当$i(a, b) = 0$（@cor:mcgs-twist-facts），满足辫关系当且仅当$i(a, b) = 1$（@prop:mcgs-braid-relation）。
- 有限个扭转生成$\operatorname{Mod}(S_g)$（@thm:mcgs-dehn-lickorish）。对于$g \geq 3$，灯笼关系表明每个阿贝尔商群都是平凡的（@prop:mcgs-lantern，@thm:mcgs-perfect）。
- 群在同调上的作用满射到$\mathrm{Sp}(2g, \mathbb{Z})$，其核是特里利群（@thm:mcgs-symplectic，@def:mcgs-torelli）。
- 弧图是双曲的，且所有曲面都可用同一个常数（@thm:mcgs-arc-graph），但$\operatorname{Mod}(S_g)$在$g \geq 2$上不是双曲的（@prop:mcgs-not-hyperbolic）。
- 一个类是周期的、可约的或伪阿诺索夫的（@thm:mcgs-nielsen-thurston）。在环面上，迹决定其类型（@prop:mcgs-torus-classes）。

## 记号

| 记号 | 含义 | 章节 |
| --- | --- | --- |
| $S_g$, $S_{g,n}$ | 亏格为$g$的闭可定向曲面，分别不带和带有$n$个标记点 | @sec:mcgs-curves |
| $i(a, b)$ | 几何交数 | @sec:mcgs-curves |
| $x \cdot y$ | 代数交数，其中在环面上有$b \cdot a = 1$ | @sec:mcgs-curves |
| $\operatorname{Mod}(S)$, $\operatorname{PMod}(S)$ | 映射类群，及其保持每个标记点的子群 | @sec:mcgs-definition |
| $T_a$ | 关于$a$的左德恩扭转 | @sec:mcgs-twists |
| $\mathcal{I}(S_g)$ | 特里利群 | @sec:mcgs-homology |
| $\mathcal{A}(S)$, $\mathcal{C}(S_g)$ | 弧图和曲线图 | @sec:mcgs-graphs |
| $\mathcal{P}(a, b)$ | 从$a$到$b$的独角兽路径 | @sec:mcgs-graphs |
