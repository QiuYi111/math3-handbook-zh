---
title: 准等距与Švarc-Milnor引理
---

从越来越远的地方看$\mathbb{Z}^2$中的点。近看，你看到的是彼此有间隔的单个点。远看，间隔太小，看不见了，整个图就是一个完整的正方形（@fig:qiso-opening）。词度量也是这样：换一组新的生成元会改变小距离，但远处的形状不变。本章将把这一点讲清楚。

::: figure fig:qiso-opening {fig=g17-qiso-opening width=1.0}
$\mathbb{Z}^2$中位于正方形$[-3, 3]^2$、$[-9, 9]^2$和$[-27, 27]^2$内的点，正方形的大小相同，点的大小也相同。
:::

准等距保持距离，只差一个倍数和一个误差。主要定理指出，一个群与它良好作用的每个空间都准等距。

## 目标

学完本章后，你可以：

- 用明确的常数说明一个映射是准等距，或者不是；
- 检验Švarc-Milnor引理的假设，并把它用于紧空间的基本群；
- 构造能密铺双曲平面的八边形，以及能移动这些八边形的曲面群；
- 证明两个群不是准等距的，办法是找出一个准等距会保持不变的性质；
- 计算$\mathbb{Z}^n$的渐近锥。

## 预备知识

第1章需要用到词度量（@def:wmet-word-metric）、测地空间（@def:wmet-geodesic-space）、可公度群（@def:wmet-commensurable）和Dehn函数（@def:wmet-dehn-function）。A3需要用到Cayley图和群的表示（@def:cos-cayley-graph、@def:pres-presentation），G5需要用到覆盖空间（@def:covr-covering、@thm:covr-deck-group）和曲面群（@prop:svk-surfaces）。第2.4节用到G3中的双曲平面（@def:ccs-hyperbolic-plane），第2.7节用到超滤子（@def:club-ultrafilter）。

本章中所有度量空间均非空。$B(x, r)$是半径为$r$、以$x$为中心的闭球。有限生成群$G$具有词度量$d(g, h) = |g^{-1}h|$。Cayley图$\mathrm{Cay}(G, S)$的边长为$1$，且$G$从左作用于该图，作为等距变换。
