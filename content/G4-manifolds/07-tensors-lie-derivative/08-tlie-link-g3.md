---
title: G3 中的第一基本形式
---

G3 用第一基本形式测量空间中曲面的长度、角度和面积，并证明了高斯曲率只依赖这一形式。本节把这些结果表述为关于@sec:tlie-metrics的诱导度量的命题。

## 第一基本形式就是诱导度量 {#sec:tlie-link-g3-form link=G3}

设$S$是正则曲面。G3 在$\mathbf{p}$处把第一基本形式定义为切平面上$\mathbb{R}^3$的点积（@def:ffm-first-fundamental-form）。这正是@prop:tlie-induced-metric作为嵌入的$2$维流形在$S$上的诱导度量。对于参数化$\mathbf{x}$，由@eq:tlie-induced-components可知，系数$E$、$F$和$G$分别是度量$\mathbf{x}^* \bar{g}$在坐标$(u, v)$中的分量$g_{11}$、$g_{12}$和$g_{22}$。古典记号$ds^2 = E \, du^2 + 2F \, du \, dv + G \, dv^2$就是带有@eq:tlie-symmetric-product的对称乘积的@eq:tlie-metric-components。@eq:ffm-sphere中球面的系数就是经纬坐标图下的圆度量$\cos^2\varphi \, d\theta^2 + d\varphi^2$，G3 已经给出了球极投影形式@eq:tlie-round-metric。

曲面之间的等距变换（@def:ffm-isometry）是这样一个微分同胚：它的微分保持点积。对于两个诱导度量来说，这就是@def:tlie-isometry意义下的黎曼流形之间的等距变换。局部等距（@def:ffm-local-isometry）是满足$F^* \bar{g}_{\bar S} = g_S$的光滑映射$F$，它不必是一一的。@thm:ffm-isometry-criterion指出，如果两张坐标图有相同的$E$、$F$和$G$，那么该映射就是局部等距。用本章的语言说，由@eq:tlie-pullback-tensor可知，这两张坐标图把两个度量拉回到$U$上的同一个张量场。

## 从度量出发的曲率 {#sec:tlie-link-g3-curvature link=G3}

高斯曲率定理（@thm:egr-theorema-egregium）由$E$、$F$、$G$及其导数计算得出。该公式不依赖于曲面在空间中的表示。因此，它对$2$维流形上的每一个黎曼度量定义了一个函数$K$，等距变换保持这个函数。G3以@def:egr-abstract-metric的抽象曲面为起点，即$\mathbb{R}^2$的一个开集配上一个度量。一个黎曼$2$维流形，是把这样的集合通过保持度量的坐标变换粘合而成的空间。

兰兰所讨论的@ex:egr-flat-torus的平直环面，是把正方形$[0, 1]^2$的对边粘合起来，并配以度量$du^2 + dv^2$。兰兰所讨论的@eq:tlie-flat-torus的平直环面，就是把这个环面在每个方向上缩放$2\pi$倍得到的。G3 证明了它与$\mathbb{R}^3$中的曲面不等距。这里，它是带有诱导度量的嵌入子流形，嵌入在$\mathbb{R}^4$中。@ex:tlie-killing-tori的证明对旋转环面使用了高斯曲率定理，而@exr:tlie-tori-not-isometric则利用它来区分这两种度量。

G8 讨论了任意维数的黎曼流形的曲率，包括测地线、列维-奇维塔联络和曲率张量。G3 的高斯曲率是$2$维的情形。
