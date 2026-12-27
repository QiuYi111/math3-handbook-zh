---
title: 本章小结
---

- 一个空间是连通的，当且仅当不存在两个不相交的非空开集把它分开（@def:tcon-connected）。等价地，它仅有$\varnothing$和整个空间这两个既开又闭的集合（@prop:tcon-clopen），并且每个到$\{ 0, 1 \}$的连续映射都是常值映射。
- 连续映射把连通集映成连通集（@thm:tcon-image）。有公共点或成链的连通集，其并集连通（@thm:tcon-union）；在连通集与其闭包之间的每个集合都连通（@thm:tcon-closure）。连通空间的商空间是连通的。
- 每个连通空间的乘积在乘积拓扑下是连通的（@thm:tcon-products）。在盒拓扑下，空间$\mathbb{R}^\omega$不连通（@prop:tcon-box）。
- 分支是最大的连通集（@def:tcon-component）。它们是闭集，并构成空间的一个划分（@prop:tcon-components-partition）。准分支是既开又闭集合的交（@def:tcon-quasi-component），每个分支都包含在某个准分支中，有时是真子集（@prop:tcon-quasi）。
- 路径连通空间是连通的（@def:tcon-path-connected，@thm:tcon-paths）。路径分支是关系“有路径连接$x$与$y$”的等价类（@def:tcon-path-component）。梳状空间是路径连通的，而去掉梳齿上某些点的梳状空间是连通的但不是路径连通的（@prop:tcon-comb）。
- 局部连通性和局部路径连通性要求每个点附近都有小的连通开集（@def:tcon-locally-connected，@def:tcon-locally-path-connected）。在这样的空间中，开集的连通分支都是开集；而在局部路径连通空间中，分支与路径分支一致（@thm:tcon-open-path-connected）。
- 割点以及去掉点后剩下的分支可以用来区分空间。当$n \ge 2$时，$\mathbb{R}$的任何非空开集都不与$\mathbb{R}^n$的任何开集同胚（@prop:tcon-r-r2）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $C(x)$ | $x$的分量 | @sec:tcon-components |
| $Q(x)$|$x$的拟连通分支|@sec:tcon-components |
| $x \simeq y$ | 有路径连接$x$与$y$ | @sec:tcon-paths |
