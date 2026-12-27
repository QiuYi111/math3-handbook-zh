---
title: 补充阅读
---

## 历史

Baire 在其 1899 年的博士论文中证明了他的定理，用于连续函数极限的分类[@baire1899]。Banach 与 Steinhaus 于 1927 年证明了一致有界原理[@banachsteinhaus1927]。他们论文的标题是“奇点的凝聚”，结果见@exr:omap-condensation-1927，主要例子是 Fourier 级数的发散。Hellinger 与 Toeplitz 早在 1910 年就针对无限矩阵发现了 5.5 节的定理，远早于 Banach 在泛函分析中使用 Baire 定理[@hellingertoeplitz1910]。

Banach 于 1929 年在关于线性泛函的论文第二部分中证明了有界逆定理[@banach1929b]。Schauder 于 1930 年用第 2 步中的逐次逼近法证明了开映射定理[@schauder1930c]。Banach 1932 年的著作汇集了这些结果和闭图像定理，并把 Baire 定理作为共同的工具[@banach1932]。

Pólya 于 1933 年证明了@prop:omap-quadrature中的判据，并指出 Newton-Cotes 公式对某些连续函数失效[@polya1933]。Phillips 于 1940 年证明了$c_0$在$\ell^\infty$中不是补子空间[@phillips1940]。

## 后续章节中的应用

7.2 节用@prop:omap-weakly-bounded证明弱收敛序列有界。8.3 节把算子的谱分成三部分，有界逆定理表明这三部分覆盖整个谱。12.3 节对 Fréchet 空间叙述开映射定理和一致有界原理，同样使用 Baire 定理。

N12 研究具有稠密定义域的闭算子，如 5.5 节中的导数和位置算子，并证明它们的谱定理。G1 第 11 章中 Baire 定理的证明在每个完备度量空间中都成立，N3 第 9 章把它应用于实函数。数值分析卷 C1 研究 Gauss 公式，并证明其权重为正。

## 其他书籍

[@brezis2011, 第 2 章] 证明了统一有界原理、开映射定理和闭图像定理，并讨论了补子空间和无界算子。[@folland1999, 第 5.3 节] 证明了 Banach 空间中的 Baire 范畴三个定理。[@albiackalton2016, 第 2 章] 证明了$c_0$在$\ell^\infty$中不是补子空间，并且每个可分的 Banach 空间都是$\ell^1$的商空间。

Mathlib 中 Banach-Steinhaus 定理是 `banach_steinhaus`，范数上界是 `banach_steinhaus_iSup_nnNorm`，开映射定理是 `ContinuousLinearMap.isOpenMap`[@mathlib2026]。有界逆定理是 `ContinuousLinearEquiv.ofBijective`，闭图像定理是 `LinearMap.continuous_of_isClosed_graph`。带定义域的闭算子是 `LinearPMap.IsClosed`，Hellinger-Toeplitz 定理是 `LinearMap.IsSymmetric.continuous`，补子空间是 `Submodule.ClosedComplemented`。引理 `ContinuousLinearMap.closed_complemented_range_of_isCompl_of_ker_eq_bot`使用了有界逆定理。它表明：若单射算子有闭的代数补，则其值域为闭。
