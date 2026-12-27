---
title: 本章小结
---

- 在余可数直线和$[0, \omega_1]$中，序列找不到闭包：$\omega_1$在$[0, \omega_1)$的闭包中，但没有由可数序数构成的序列收敛于它（@prop:fil-omega-one）。在序列空间中，序列闭集是闭集（@def:fil-sequential-space），而每个第一可数空间都是序列空间（@prop:fil-first-countable-sequential）。
- 网是定义在有向集上的函数（@def:fil-directed-set，@def:fil-net）。当它最终处于$x$的每个邻域中时，它收敛于$x$（@def:fil-net-limit）。在任一空间中，网都可用来刻画闭包、检验连续性和检验 Hausdorff 性质（@thm:fil-closure-nets，@thm:fil-continuity-nets，@thm:fil-hausdorff-nets）。
- 一个子网的索引来自一个新的有向集（@def:fil-subnet）。一个点是某个网的聚点，当且仅当存在一个子网收敛于该点（@def:fil-cluster-point，@thm:fil-cluster-subnet）。
- 一个滤基生成一个滤子（@def:fil-filter-base）。$x$的邻域构成邻域滤子$\mathcal{N}(x)$（@def:fil-neighbourhood-filter）；当滤子包含$\mathcal{N}(x)$时，它收敛于$x$（@def:fil-filter-limit）。滤子的聚点是某个更细滤子的极限（@lem:fil-cluster-finer）。滤子可用于刻画闭包、检验连续性和检验 Hausdorff 性质，且无需选择（@thm:fil-closure-filters）。
- 一个网给出其尾滤子，一个滤子给出其网。两者具有相同的极限和聚点（@thm:fil-nets-filters）。Mathlib 使用滤子来处理所有极限，使用`Filter.Tendsto`和`nhds`。
- 超滤子收敛于它的每个聚点（@lem:fil-ultra-cluster），且它在映射下的像是超滤子（@prop:fil-image-ultrafilter）。全序网与超滤子相对应（@def:fil-universal-net）。
- 一个空间是紧致的，当且仅当其上的每一个超滤子都收敛（@thm:fil-compact-ultrafilters），当且仅当其中每一个网都有一个收敛的子网（@thm:fil-compact-nets）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{N}(x)$ | 点$x$的邻域滤子 | @sec:fil-filters |
