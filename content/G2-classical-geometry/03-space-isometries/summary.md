---
title: 本章小结
---

- 空间的等距变换是满足$A$在$O(3)$中的映射$x \mapsto Ax + b$（@def:isp-orthogonal、@prop:isp-affine）。它是最多四个平面反射的乘积（@thm:isp-four-reflections）。
- $SO(3)$的每一个元素都是关于一条轴的旋转（@thm:isp-euler，@def:isp-axis）。它的旋转角来自$\operatorname{tr} A = 1 + 2\cos\theta$，旋转轴来自$A - A^{\mathsf{T}}$（@prop:isp-trace-angle）。罗德里格斯公式根据轴和角度给出旋转矩阵（@thm:isp-rodrigues）。
- 两个平面反射产生一个旋转或一个平移（@prop:isp-two-reflections）。每一个直接等距变换是恒等变换、平移、旋转或螺旋运动，每一个反演等距变换是反射、滑动反射或旋反射（@def:isp-screw、@def:isp-rotary-reflection、@thm:isp-classification）。
- 一个正多面体 $\{p, q\}$ 满足 $1/p + 1/q = 1/2 + 1/E$（@def:isp-regular-polyhedron，@def:isp-schlafli，@prop:isp-schlafli-inequality）。 正好有五个：$\{3, 3\}$，$\{4, 3\}$，$\{3, 4\}$，$\{5, 3\}$ 和 $\{3, 5\}$（@thm:isp-five-solids）。 $\{p, q\}$ 的对偶是 $\{q, p\}$，具有相同的旋转群（@def:isp-dual，@prop:isp-dual-group）。
- 一个把每条有向边都映到其他任意一条有向边的旋转群有$2E$个元素（@prop:isp-order）。立体的旋转群是$\mathcal{T} \cong A_4$、$\mathcal{O} \cong S_4$和$\mathcal{I} \cong A_5$，阶分别为$12$、$24$和$60$（@thm:isp-tetrahedral、@thm:isp-octahedral、@thm:isp-icosahedral）。
- 有限旋转群的极点满足 $2(1 - 1/N) = \sum (1 - 1/n_i)$（@def:isp-pole，@prop:isp-pole-counting）。因此，$SO(3)$的每一个有限子群都是 $C_n$、$D_n$、$\mathcal{T}$、$\mathcal{O}$ 或 $\mathcal{I}$（@thm:isp-finite-so3）。
- $O(3)$的有限子群是旋转群$H$，或$H \times \{\pm I\}$，或是混合群$M(K, H)$（@lem:isp-index-two、@thm:isp-finite-o3）。
- 在$\mathbb{Q}(\sqrt{5})$中进行精确运算，可求得轴与角度（@alg:isp-axis-angle），并从其生成元生成群（@alg:isp-closure）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $O(3)$, $SO(3)$ | $3 \times 3$矩阵的正交群和特殊正交群 | @sec:isp-space |
| $E(3)$ | 空间等距变换群 | @sec:isp-space |
| $\sigma_\Pi$ | 关于平面$\Pi$的反射 | @sec:isp-space |
| $R_{\mathbf{u}, \theta}$ | 绕单位向量$\mathbf{u}$旋转$\theta$ | @sec:isp-space |
| $\left\{p, q\right\}$ | 正多面体的施莱夫利符号 | @sec:isp-platonic |
| $\operatorname{Rot}(P)$ | 多面体$P$的旋转群 | @sec:isp-solid-groups |
| $\mathcal{T}$ | 正四面体群，正四面体的旋转群 | @sec:isp-solid-groups |
| $\mathcal{O}$ | 正八面体群，立方体的旋转群 | @sec:isp-solid-groups |
| $\mathcal{I}$ | 二十面体群，正二十面体的旋转群 | @sec:isp-solid-groups |
| $C_n$ | 循环群，由绕某一轴旋转$2\pi/n$的倍数生成 | @sec:isp-finite-subgroups |
| $D_n$ | 阶为$2n$的二面体群，是空间中正$n$边形的旋转群 | @sec:isp-finite-subgroups |
| $M(K, H)$ | $K$中由$H$得到的混合群 | @sec:isp-finite-o3 |
