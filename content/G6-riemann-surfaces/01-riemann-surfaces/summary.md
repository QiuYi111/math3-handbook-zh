---
title: 本章小结
---

- 黎曼面是一个连通的豪斯多夫空间，具有可数基，并配备一个最大解析坐标卡。它是一个可定向的光滑表面，因为解析过渡映射的雅可比行列式为$|f'|^2 > 0$（@def:rsurf-complex-chart，@def:rsurf-holomorphic-atlas，@def:rsurf-riemann-surface，@prop:rsurf-orientable）。
- 第一个例子是$\mathbb{C}$的开集，球面$\mathbb{P}^1$带有图表$z$和$1/z$，以及环面$\mathbb{C}/\Lambda$，其商映射是一个覆叠（@ex:rsurf-sphere，@ex:rsurf-torus）。
- 在一点处的亚纯函数的阶数与坐标图无关。紧致曲面上的全纯函数是常数。在$\mathbb{P}^1$上的亚纯函数是有理函数，它们的阶数之和为$0$（@def:rsurf-meromorphic，@thm:rsurf-compact-constant，@prop:rsurf-sphere-functions）。
- 一个全纯映射在适当的坐标图中表示为$z \mapsto z^k$。因此它是开映射，从紧致曲面到另一空间的映射要么是满射，要么是常数。亚纯函数是除常数$\infty$外，映射到$\mathbb{P}^1$的全纯映射（@thm:rsurf-local-normal-form、@thm:rsurf-open-mapping、@prop:rsurf-onto、@prop:rsurf-meromorphic-maps）。
- $\mathbb{P}^1$的自同构是莫比乌斯变换，$\mathbb{C}$的自同构是变换$az + b$（@thm:rsurf-automorphisms）。
- 设$F(x, y) = 0$为一条平面曲线，且$F$、$F_x$与$F_y$无公共零点。每个连通分支都是黎曼面，以$x$或$y$作为每一点的坐标图。光滑射影曲线是紧致的，因此其各分支均为紧致黎曼面，费马曲线和克莱因四次曲线均为光滑的。另一坐标图将$y^2 = x^5 - 1$在无穷远处闭合（在@thm:rsurf-affine-curve、@thm:rsurf-projective-curve、@prop:rsurf-fermat-klein-smooth、@eq:rsurf-second-chart处）。
- 一个紧致黎曼面同胚于$S^2$或$M_g$，其亏格$g$满足$\chi = 2 - 2g$。球面的亏格为$0$，每个环面的亏格为$1$（@def:rsurf-genus，@eq:rsurf-euler-genus）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{P}^1$ | 黎曼球面，$\mathbb{C}$带点$\infty$，由图表$z$和$1/z$构成 | @sec:rsurf-first-examples |
| $H$ | 上半平面 $\operatorname{Im} z > 0$ | @sec:rsurf-first-examples |
| $\mathbb{D}$ | 单位圆盘 $\lvert z \rvert < 1$ | @sec:rsurf-first-examples |
| $\operatorname{ord}_p f$ | 亚纯函数$f$在点$p$处的阶 | @sec:rsurf-functions |
| $\operatorname{Aut}(X)$ | 兰兰所研究的黎曼面的自同构群 $X$ | @sec:rsurf-maps |
| $\mathbb{P}^2$ | 复射影平面，通过$0$在$\mathbb{C}^3$中的直线，具有齐次坐标$(x : y : z)$ | @sec:rsurf-projective-curves |
| $g(X)$ | 一个紧致黎曼曲面的亏格 $X$ | @sec:rsurf-genus |
| $\chi(X)$ | 共形曲面的欧拉示性数 $X$ | @sec:rsurf-genus |
