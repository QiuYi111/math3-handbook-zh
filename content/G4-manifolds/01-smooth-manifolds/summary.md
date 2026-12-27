---
title: 本章小结
---

- 球面、环面、射影平面和旋转群都需要不止一个坐标图。当两个坐标图重叠时，过渡映射$\varphi_\beta \circ \varphi_\alpha^{-1}$用来比较它们。对于$S^2$的两个球极投影坐标图，过渡映射是反演$\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$，其雅可比行列式为$-1/\lVert \mathbf{u} \rVert^4$（@prop:smf-stereographic-transition）。
- 如果两个坐标图之间的两个过渡映射都是光滑的，就称它们光滑相容。光滑图册是覆盖拓扑流形的一族两两相容的坐标图。每个光滑图册恰好包含在一个最大图册中（@thm:smf-maximal-atlas）。光滑流形是带有最大图册的拓扑流形，这个最大图册就是它的光滑结构（@def:smf-smooth-manifold）。
- $\mathbb{R}$的坐标图$t \mapsto t^3$与恒等映射不相容，因此给出了第二种光滑结构（@prop:smf-cube-root）。有两个原点的直线满足除豪斯多夫性质外的所有条件（@prop:smf-two-origins）。
- 光滑流形图册引理：给定一个集合和一组具有开像的映射、光滑的坐标变换、可数覆盖和分离条件，就能在该集合上构建一个流形（@thm:smf-chart-lemma）。
- 开集（例如$\mathrm{GL}_n(\mathbb{R})$）、光滑映射的图像以及流形的乘积都是流形。球面$S^n$有两个立体投影坐标图和$2n + 2$个图像坐标图，它们给出同一种光滑结构（@thm:smf-sphere）。
- 实射影空间$\mathbb{R}P^n$有$n + 1$个仿射坐标图，坐标变换是有理函数（@thm:smf-projective）。$k$维子空间的格拉斯曼流形$\mathrm{Gr}(k, \mathbb{R}^n)$以线性映射的图像作为坐标图，它是$k(n - k)$维流形（@prop:smf-grassmannian-dimension）。
- 旋转群$SO(3)$是半径为$\pi$的闭球把边界上相对的点粘合起来得到的空间，它就是$\mathbb{R}P^3$（@prop:smf-so3-ball）。凯莱坐标图使它成为$3$维紧致光滑流形，其中四个凯莱坐标图就能覆盖它（@thm:smf-so3）。
- 带边流形有到闭上半空间$\mathbb{H}^n$的坐标图。它的边界$\partial M$是一个$n - 1$维无边流形，它的内部是一个$n$维流形（@thm:smf-boundary-manifold）。闭球的边界是$S^{n-1}$，而正方形有这类坐标图不允许的角。
- G3 的每个正则曲面都是光滑的$2$维流形，其坐标图就是参数化的逆映射（@prop:smf-regular-surface）。
- 用计算机可以在许多点处检验坐标变换及其雅可比矩阵。旋转的轴与角、它在球体上的点及其凯莱向量都可以计算（@alg:smf-transition，@alg:smf-axis-angle）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{R}P^n$ | 维数为 $n$ 的实射影空间 | @sec:smf-projective |
| $\mathrm{Gr}(k, \mathbb{R}^n)$ | 格拉斯曼流形：向量空间所有$k$维子空间构成的集合，记作$\mathrm{Gr}(k, V)$ | @sec:smf-projective |
| $\mathbb{H}^n$ | $\mathbb{R}^n$的闭上半空间，即满足$x^n \geq 0$的点 | @sec:smf-boundary |
| $\partial M$ | 带边流形$M$的边界 | @sec:smf-boundary |
| $\operatorname{Int} M$ | 带边流形$M$的内部 | @sec:smf-boundary |
