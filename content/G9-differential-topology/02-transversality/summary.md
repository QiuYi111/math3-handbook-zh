---
title: 本章小结
---

- 如果$f$和$\partial f$与$Z$横截相交，那么$f^{-1}(Z)$是带边界的子流形，余维数为$Z$，并且它的边界位于$\partial X$中。横截族中几乎每个成员都是横截的（@thm:trnv-preimage-boundary，@thm:trnv-parametric）。
- $\mathbb{R}^K$的子流形有一个含光滑收缩的邻域。因此在它附近，连续映射同伦于光滑映射，并且可以在映射已经光滑的闭集上保持不动（@lem:trnv-retraction，@thm:trnv-whitney-approximation，@cor:trnv-smooth-homotopy）。
- 每个光滑映射在自身附近都同伦于横截映射。在映射已经是好的闭集上，同伦可以保持不变（@thm:trnv-homotopy，@thm:trnv-extension）。
- 设子流形为闭集。若其余维数至少为2，则它不会使连通流形断开；若余维数至少为3，则它不会改变流形的基本群（@prop:trnv-complement）。
- 当维数至少为5时，紧致曲面上的映射可以变成嵌入，并且在边界附近保持不动（@prop:trnv-discs）。
- 在紧致流形上，浸入、淹没、嵌入、微分同胚以及与闭$Z$横截的映射在$C^1$拓扑中构成开集（@thm:trnv-stability）。如果$Z$的余维数为$\dim M$，那么在横截映射的同伦过程中，$Z$的原像个数保持不变（@cor:trnv-constant-count）。
- 微小改变可使映射的$r$-射流与$J^r(M, N)$中可数多个子流形横截（@thm:trnv-jet）。
- 秩为$i$的矩阵余维数为$(m - i)(n - i)$。所以一般情况下，满足$n \geq 2m$的映射是浸入，函数只有黑塞矩阵可逆的临界点，曲面间的映射有折叠和尖点（@prop:trnv-rank，@cor:trnv-generic，@def:trnv-fold-cusp）。
- 区间算术能验证两条曲线的交点数，以及它们附近所有曲线对的交点数（@alg:trnv-crossings，@alg:trnv-certificate）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f \pitchfork Z$ | 映射$f$与子流形$Z$横截 | @sec:trnv-opening |
| $\partial f$ | $f$在其定义域边界上的限制 | @sec:trnv-opening |
| $\nu_Z$ | 流形中$Z$的法丛 | @sec:trnv-approximation |
| $D_c\nu_Z$ | 长度小于 $c$ 的法向量 | @sec:trnv-approximation |
| $d_r(f, g)$ | 两个映射及其直到$r$阶导数的距离 | @sec:trnv-stability |
| $J^r(M, N)$ | 从$M$到$N$的映射的$r$-射流流形 | @sec:trnv-jets |
| $j^r f$ | $f$的$r$-射流，是从$M$到射流流形的映射 | @sec:trnv-jets |
| $L_i(M, N)$ | 秩为$i$的1-射流 | @sec:trnv-generic |
| $S(f)$ | 曲面映射中秩为$1$的点组成的曲线 | @sec:trnv-generic |
