---
title: 本章小结
---

- 函数$g(t) = e^{-1/t}$（当$t > 0$）与$0$（当$t \le 0$）是光滑的，且在$0$处的各阶导数都为$0$（@lem:pou-flat）。由此得到光滑阶跃函数$h$（@lem:pou-step），以及$\mathbb{R}^n$上的截断函数$b_{r,R}$（@eq:pou-bump-rn）。在流形上，开集$U$内的每个闭集$A$都有截断函数，它在$A$上取值为$1$，支集包含在$U$内（@def:pou-bump，@prop:pou-cutoff）。
- 一个从属于开覆盖的光滑单位分解，是一族局部有限的光滑函数$\psi_\alpha \ge 0$，满足$1$且$\operatorname{supp} \psi_\alpha \subseteq U_\alpha$（@def:pou-partition）。每个光滑流形的开覆盖都有一个这样的单位分解，这由紧致穷竭和环上的截断函数得到（@thm:pou-partition-exists）。
- 单位分解把局部对象粘合成整体对象。它们能把光滑函数从闭集延拓出去（@prop:pou-extension），构造光滑的穷竭函数（@prop:pou-exhaustion），并使每个闭集成为某个光滑函数的零点集（@prop:pou-zero-set）。
- 流形中的零测集是指在每一张坐标图中测度为零的集合（@def:pou-measure-zero），相同维度流形之间的光滑映射保持这一性质（@prop:pou-measure-zero-invariant）。萨德定理指出，光滑映射的临界值具有零测度（@thm:pou-sard）。因此，几乎所有的值都是正则值。
- 每一个紧致光滑$n$维流形都嵌入于某个$\mathbb{R}^N$（@prop:pou-compact-embedding）中。沿几乎每一个方向投影到超平面，能将其保持为嵌入到$N = 2n + 1$，并保持为浸入到$N = 2n$：怀特尼嵌入定理（@thm:pou-whitney）。射影平面嵌入于$\mathbb{R}^4$（@prop:pou-rp2-r4），而鲍伊表面将其浸入于$\mathbb{R}^3$。
- 当一个映射与一个子流形$Z$相横截时，其微分的像与$Z$的切空间在每个相交的点$Z$处张成该点的切空间（@def:pou-transverse）。那么$Z$的原像是一个同余维数的子流形（@prop:pou-transversality）。在一个整体上与$Z$相横截的映射族中，几乎每一个成员都与$Z$相横截（@prop:pou-parametric）。
- 对于$M$紧致且$N$连通、维数相同的流形，任意正则值的原像个数的奇偶性对所有正则值都相同。它在光滑同伦下不变（@thm:pou-mod2-degree）。它是度模$2$（@def:pou-mod2-degree）。
- 不存在从$\bar{B}^n$到$S^{n-1}$的光滑收缩（@prop:pou-no-retraction）。因此每个连续映射$\bar{B}^n \to \bar{B}^n$都有不动点，这就是布劳威尔定理（@thm:pou-brouwer）。
- 每个光滑流形都有光滑三角剖分，且除细分外是唯一的（@thm:pou-triangulation）。这给出了G3在证明高斯-博内定理时所用的曲面三角剖分。
- 用计算机可以在圆上由三个隆起函数构造出单位分解（@alg:pou-partition）。圆上映射的度可以通过数角度差的符号变化来求得（@alg:pou-degree）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{supp} f$ | 函数的支撑集 $f$，集合 {$f$ 不成立的地方} 的闭包 $0$ | @sec:pou-bumps |
| $f \pitchfork Z$ | 光滑映射$f$与子流形$Z$横截 | @sec:pou-transversality |
| $\deg_2 f$ | 光滑映射$f$的模$2$度，该映射从紧致流形映射到同维数的连通流形 | @sec:pou-degree-mod-2 |
