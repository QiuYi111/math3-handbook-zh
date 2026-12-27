---
title: 本章小结
---

- 一个代数簇的维数是其最长的一条不可约闭子集链的长度（@def:vdim-dimension）。对于不可约代数簇，其维数是函数域的超越次数，且所有无法再细分的链都具有这个长度（@thm:vdim-trdeg）。
- 不可约代数簇的非空开子集、双有理的代数簇以及射影闭包具有相同的维数。乘积的维数相加（@prop:vdim-product），仿射锥的维数多一（@lem:vdim-cone）。
- 有限态射是闭映射，纤维有限，并保持闭集的维数（@prop:vdim-finite）。纤维有限不足以保证一个态射是有限态射（@pit:vdim-finite-fibres），但在射影簇上可以保证（@prop:vdim-finite-fibres）。
- 每个维数为$r$的射影簇都有一个到$\mathbb{P}^r$的有限满射，由线性形式给出（@thm:vdim-projection）。
- 若一个方程在维数为$r$的不可约簇上不是$0$（即不是零函数），则其零点集的每个分支的维数都是$r - 1$（@thm:vdim-hypersurface）。对于$m$个方程，每个分支的维数至少为$r - m$（@cor:vdim-many-equations）。
- 在$\mathbb{A}^n$和$\mathbb{P}^n$中，$X \cap Y$的各个分量的维数至少为$r + s - n$。在$\mathbb{P}^n$中，若$r + s \ge n$（@thm:vdim-intersection），则交集非空。
- 不可约簇之间支配态射的纤维维数至少为$r - s$，且在某个非空开集上等于该值（@thm:vdim-fibres）。像集是可构造的（@prop:vdim-image）。
- 如果到不可约簇的闭满射的纤维都是一维的不可约簇，则其定义域也是不可约的（@thm:vdim-irreducible）。秩至多为$r$的矩阵构成一个不可约簇，其余维数为$(m - r)(n - r)$（@prop:vdim-determinantal）。
- 每个不可约簇都与某个超曲面双有理（@thm:vdim-hypersurface-model）。
- 扭三次曲线是两个形式的零点集，但它的理想需要三个生成元（@prop:vdim-twisted-cubic）。在$\mathbb{F}_q$上，一个维数为$r$且在$k$上不可约的簇大约有$q^r$个点（@sec:vdim-computing）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\dim X$ | 簇 $X$ 的维数，其中 $\dim \emptyset = -1$ | @sec:vdim-definition |
| $\pi_p$ | 从点 $p$ 出发的投影 | @sec:vdim-finite |
| $M_r$ | 秩至多为$r$的$m \times n$矩阵构成的簇 | @sec:vdim-irreducible |
