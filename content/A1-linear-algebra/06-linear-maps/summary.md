---
title: 本章小结
---

- 一个线性映射$T \colon V \to W$保持和与倍数。它将$\mathbf{0}$映射为$\mathbf{0}$，并将每一个线性组合映射为像的相同线性组合。矩阵、导数、积分、求值、转置、迹以及序列的移位都是线性映射。
- 一个线性映射由其在基上的取值决定，这些取值可以任意选择（@prop:map-from-basis）。
- 核 $\ker T$ 和像 $\operatorname{im} T$ 都是子空间。映射是单射当且仅当 $\ker T = \{\mathbf{0}\}$。方程 $T\mathbf{v} = \mathbf{w}$ 的解等于一个特解加上核。
- 秩-零度定理：$\dim V = \dim \ker T + \dim \operatorname{im} T$，其中$V$是有限维的。单射不能降低维数，满射不能提高维数；在维数相同的有限维空间之间，单射和满射等价。
- 每个从$\mathbb{R}^n$到$\mathbb{R}^m$的线性映射都对应一个矩阵，各列依次是$T\mathbf{e}_j$。在基$\mathcal{B}$和$\mathcal{C}$下，矩阵$[T]_{\mathcal{C}\mathcal{B}}$的各列是$[T\mathbf{v}_j]_{\mathcal{C}}$，且$[T\mathbf{v}]_{\mathcal{C}} = [T]_{\mathcal{C}\mathcal{B}}[\mathbf{v}]_{\mathcal{B}}$。复合映射的矩阵是这些矩阵的乘积。
- 基变换矩阵$P$的各列是新基向量在旧坐标下的坐标。它把新坐标变成旧坐标，而算子在新基下的矩阵是$P^{-1}AP$。
- 同一个算子在不同基下的矩阵是相似的。相似矩阵具有相同的迹和相同的秩，但具有相同迹和相同秩的矩阵不一定相似。
- 同构是可逆的线性映射，其逆映射也是线性的。两个有限维空间同构，当且仅当它们的维数相同。
- 对于方阵$A$，以下七个说法描述的是同一个性质：$A$可逆，$A\mathbf{x} = \mathbf{0}$只有零解$\mathbf{0}$，列向量线性无关，列向量张成整个空间，满秩，简化行阶梯形为$I$，且$A$是初等矩阵的乘积。
- 齐次坐标在末尾增加一个分量 1。平移、绕任意点的旋转以及相机的透视效果，就都可以写成矩阵，一整串步骤也就变成一个乘积。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\ker T$ | 线性映射的核，即它映射为 0 的那些向量 | @sec:kernel-and-image |
| $\operatorname{im} T$ | 线性映射的像，即它能得到的向量 $T\mathbf{v}$ | @sec:kernel-and-image |
| $[T]_{\mathcal{C}\mathcal{B}}$ | $T$在定义域的基$\mathcal{B}$和目标空间的基$\mathcal{C}$下的矩阵 | @sec:matrix-of-a-map |
| $V \cong W$ | 向量空间 $V$ 和 $W$ 是同构的 | @sec:isomorphisms |
