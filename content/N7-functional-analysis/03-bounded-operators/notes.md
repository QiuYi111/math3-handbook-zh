---
title: 补充阅读
---

## 历史

有界算子源于积分方程。1903年，伊瓦尔·弗雷德霍姆（Ivar Fredholm）通过有限线性系统的极限，解决了第二类积分方程$f - T_k f = g$（核连续）[@fredholm1903]。大卫·希尔伯特（David Hilbert）1904年至1910年的通信始于积分方程[@hilbert1904]。1906年的第四篇通信把它们化为无穷多个变量的型，并把对$\sum x_i^2 \le 1$有界的型称为有界[@hilbert1906]。1911年，伊萨伊·舒尔（Issai Schur）证明了@prop:bop-schur的判别法，并证明了$\pi$是希尔伯特不等式（@thm:bop-hilbert-inequality）中的最佳常数[@schur1911]。

对偶空间最早发现于1907年。弗里杰什·里斯（Frigyes Riesz）和莫里斯·弗雷歇（Maurice Fréchet）各自独立地证明了：$L^2$上的每个有界线性泛函都是一个内积[@riesz1907;@frechet1907]。1909年，里斯用斯蒂尔杰斯积分描述了$C[a, b]$的对偶[@riesz1909]；1910年，他又用$L^q$描述了$L^p$的对偶[@riesz1910]。他1918年关于方程$x - K x = y$的论文在带算子范数的赋范空间$C[a, b]$中工作，开启了紧算子理论[@riesz1918]。

斯特凡·巴拿赫（Stefan Banach）1932年的著作[@banach1932]建立了巴拿赫空间之间的有界算子空间，并把一个空间的对偶称为它的共轭空间。书中列出了序列空间和函数空间上的有界泛函，与本章相同，并用对偶空间来比较空间。

## 展望

第 4 章用 Hahn-Banach 定理证明每个赋范空间都有许多有界泛函。它构造了$\ell^\infty$上的一个泛函，它不具有$\varphi_b$的形式；第 4.7 节把它作为 Banach 极限。第 5 章在第 5.4 节证明有界逆定理，并由此得到@thm:bop-closed-range的逆命题。第 6 章求出空间$L^p$的对偶，第 7 章研究对偶上的弱*拓扑，第 7.5 节是 Alaoglu 定理。第 8 章定义算子的伴随和谱，第 8.5 节证明谱半径公式。第 9 章和第 10 章研究紧算子，如$V$和$K$，并把$K$和$V^* V$对角化。

## 其他书籍

[@folland1999, 第 5.1 节]定义了有界算子和对偶空间，[@folland1999, 第 7.3 节]求出了$C_0(X)$的对偶。[@brezis2011, 第 4 章]求出了空间$L^p$的对偶；空间$\ell^p$对应计数测度的情形。

在 Mathlib [@mathlib2026] 中，有界算子是连续线性映射`E →L[𝕜] F`，其范数为`ContinuousLinearMap.opNorm`，相应的界是`le_opNorm`。赋范空间的对偶是`StrongDual 𝕜 E`。定理`SeparatingDual.completeSpace_continuousLinearMap_iff`对应@thm:bop-complete。`Units.isOpen`说明完备赋范环中的可逆元构成开集，`NormedRing.inverse_one_sub`是 Neumann 级数。等距同构是`LinearIsometryEquiv`。$\ell^q$与$\ell^p$的配对是`lp.dualPairing`的特例，其界为`lp.norm_dualPairing`。这个映射满射到对偶上，也就是@thm:bop-dual-ellp，这一点 Mathlib 中还没有。
