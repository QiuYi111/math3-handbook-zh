---
title: 链接：弧长作为变分
---

本节把总变差与 N2 中曲线的弧长作比较。后面的章节不依赖本节。

## 弧长与变化量 {#sec:bv-arc-length link=N2}

N2 把曲线$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$的弧长定义为内接多边形长度$\ell(\boldsymbol{\gamma}, P) = \sum_i \lVert \boldsymbol{\gamma}(x_i) - \boldsymbol{\gamma}(x_{i-1}) \rVert$的上确界；若这个上确界有限，就称该曲线为可求长曲线（@def:arc-length，@eq:cur-polygon-length，@fig:cur-inscribed-polygons）。当$n = 1$时，多边形的长度是各边长之和@eq:bv-variation-sum，因此实函数的弧长就是它的总变差。在$\mathbb{R}^n$中，一条边的长度介于坐标变化的最大值与各坐标变化之和之间（@fig:bv-arc-length）：
$$ \max_j |\Delta \gamma_{j, i}| \le \lVert \Delta \boldsymbol{\gamma}_i \rVert \le \sum_{j = 1}^{n} |\Delta \gamma_{j, i}| . $$
对$i$求和，并对$P$取上确界。这得到
$$ \max_j V_a^b(\gamma_j) \le L(\boldsymbol{\gamma}) \le \sum_{j = 1}^{n} V_a^b(\gamma_j) . $$ {#eq:bv-arc-length}
一条曲线是可求长的，当且仅当其每个坐标都有有界变差。

::: figure fig:bv-arc-length {fig=n3-bv-arc-length width=0.8}
平面上的一条曲线及其内接多边形。多边形的一条边标出了它的水平变化$|\Delta \gamma_1|$和竖直变化$|\Delta \gamma_2|$。这条边的长度不小于这两个变化中的任一个，也不大于它们之和。
:::

N2 中关于弧长的结果就是本章关于曲线的相应结果。长度的可加性（@prop:cur-length-additive）即@prop:bv-additive。对$C^1$曲线，速度的积分（@thm:arc-length-integral）等于@eq:bv-variation-integral，这就是$n = 1$的情形。弧长函数$t \mapsto L(\boldsymbol{\gamma}|_{[a, t]})$是@def:bv-variation-function的变差函数，且在$\boldsymbol{\gamma}$连续的地方连续，如@prop:bv-variation-continuous所述。

函数$f$的图像为曲线$t \mapsto (t, f(t))$。其第一个坐标是递增的，因此由@eq:bv-arc-length可知，该图像的长度有限当且仅当$f$具有有界变差。函数$x \sin(1/x)$在$[0, 1]$上的@ex:bv-xsin图像是一条连续但无限长的曲线。
