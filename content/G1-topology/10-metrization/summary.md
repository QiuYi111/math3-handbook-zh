---
title: 本章小结
---

- 当一个空间的拓扑由一个度量给出时，该空间称为可度量化的（@def:metz-metrizable）。可度量化的空间是 Hausdorff 的、正规的且一阶可数的；对于这类空间，第二可数性、可分性和 Lindelöf 性是等价的（@prop:metz-necessary）。Sorgenfrey 线，$[0, \omega_1]$，$[0, \omega_1)$和$[0, 1]^{\mathbb{R}}$不是可度量化的。
- 一个正则的可数基空间可通过可数个乌尔松函数嵌入到立方体$[0, 1]^{\mathbb{N}}$中，因此是可度量的（@thm:metz-urysohn）。在正则空间中，具有可数基的空间正是可分的可度量空间（@cor:metz-separable）。
- 可数个度量空间的乘积具有兼容的度量 $\sum_n 2^{-n} \min(d_n, 1)$（@thm:metz-countable-product）。不可数多个具有两个或更多点的豪斯多夫空间的乘积不是第一可数的（@prop:metz-uncountable-product）。
- 一个家族是局部有限的，当每个点都有一个邻域，它仅与其中有限个集合相交，且此时并集的闭包等于各个闭包的并集（@def:metz-locally-finite，@lem:metz-closure-union）。一个空间是紧致的，当每个开覆盖都有一个局部有限的开精化（@def:metz-paracompact）。
- 一个紧致豪斯多夫空间是正常的（@thm:metz-paracompact-normal），并且对任意开覆盖都有划分单位（@thm:metz-partition）。每一个度量空间都是紧致的，根据斯通定理及鲁丁的证明（@thm:metz-stone）。
- 一个空间恰当且仅当它是正则的，并具有一个σ-局部可数基（@thm:metz-nagata-smirnov），或一个σ-离散基（@thm:metz-bing）。一个紧致豪斯多夫空间恰当且仅当它是局部可度量的（@thm:metz-smirnov）。长线是局部可度量的但不可度量的，因此它不是紧致的（@prop:metz-long-line）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $L$ | 长直线：对每个可数序数都有一个$[0, 1)$的副本 | @sec:metz-nagata-smirnov |
