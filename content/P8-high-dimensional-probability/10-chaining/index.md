---
title: 链式方法与Dudley不等式
---

对于布朗运动在$[0, 1]$上的网格中取到的$N$个值，联合界随$N$增长；尽管这些值都来自同一条连续路径，而这条路径的最大值有限。@fig:chn-opening展示了这一差距。

::: figure fig:chn-opening {fig=p8-chn-opening width=1.0 panels=2}
(a) 布朗运动在$[0, 1]$上的一条路径及其最大值（圆点）。(b) 网格$\frac1N, \frac2N, \ldots, 1$上最大值的均值（圆点）、其极限$\sqrt{2/\pi}$（虚线），以及第1.8节的界$\sqrt{2 \log N}$（实线）。$N$轴为对数坐标。
:::

联合界没有用到相邻点近似相等这一性质。在链式方法中，每个点都通过一条由短步组成的链，经过越来越细的网，连到某个粗网中的点。结果是用指标集的覆盖数来界住过程的上确界。

## 目标

学完本章后，你可以：

- 找出一个距离，并找出一个具有次高斯增量的过程版本；
- 用熵积分界住上确界的均值和尾部；
- 证明过程有连续路径，并界住路径的振幅；
- 同时界住样本对所有利普希茨函数的误差，以及对VC类的误差（不需要对数）；
- 用一个例子说明熵积分可能过大；
- 计算有限点集的熵和。

## 先决条件

第一章：@thm:sgv-equivalence，@prop:sgv-sum，@prop:sgv-maximum，@prop:sgv-gaussian-maximum。第六章：@def:rmn-covering，@prop:rmn-packing，@prop:rmn-volume。第八章：@def:gcp-canonical-metric，@thm:gcp-sudakov，@lem:gcp-maurey。第九章：@thm:vcu-symmetrization，@thm:vcu-covering。P1：@lem:lln-hoeffding-lemma，@thm:borel-cantelli-first。P3：@def:brown-brownian，@prop:brown-maximum。N3：@thm:cmpl-extension。N6：@thm:mct-monotone，@prop:lsp-riesz-subsequence。

本章中，$T$是非空的指标集，$d$是距离，$\Delta(T)$是它的直径。和第8章一样，我们允许两个不同点满足$d(s, t) = 0$。$N(T, d, \varepsilon)$是覆盖数；不带自变量的$N$表示样本或网格的大小。只有在对$\varepsilon$积分时，我们才把$\sqrt{\log N(T, d, \varepsilon)}$简写为$\sqrt{\log N}$。若覆盖数具有某性质，则函数$\sqrt{\log N(T, d, \varepsilon)}$也具有该性质（这里写的是$\infty$）。字母$C$和$c$是正的一般常数。

程序位于`examples/P8/chaining/`。
