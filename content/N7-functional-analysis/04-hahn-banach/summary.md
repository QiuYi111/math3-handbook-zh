---
title: 本章小结
---

- 扩张问题要求在 $X$ 上找一个有界线性泛函，它是子空间上有界线性泛函 $f$ 的扩张，且范数相同（@sec:hahn-examples）。在平面上，扩张可能唯一，也可能不唯一，这取决于范数（@ex:hahn-plane）。对 $c \subseteq \ell^\infty$ 的极限，没有显然的扩张（@ex:hahn-limit）。
- 次线性泛函是次可加的，也是正齐次的（@def:hahn-sublinear）。一步可以把泛函 $f \le p$ 扩充到再高一维，其取值在区间 $[a, b]$ 内任取（@prop:hahn-one-step），而 @alg:hahn-one-step 计算了多面体 $p$ 的这个区间。Zorn引理给出Hahn-Banach定理，即把泛函扩张到整个 $X$（$F \le p$@thm:hahn-dominated）。可分空间不需要选择公理（@prop:hahn-separable-case），复形式可由实形式推出（@thm:hahn-complex）。
- 子空间上的每个有界线性泛函都能以相同范数扩张，且每个 $x_0 \ne 0$ 都有一个范数化泛函（@thm:hahn-norming）。因此对偶空间分离点，并且对于满足 $\lVert f \rVert \le 1$ 的线性泛函 $|f(x)|$，$\lVert x \rVert$ 是最大的 （@cor:hahn-separates-points）。到子空间的距离是其零化子上的最大值（@prop:hahn-distance）。有限维子空间都是可补的（@prop:hahn-finite-complemented），对偶空间可分则空间可分（@prop:hahn-dual-separable）。
- 二共轭空间 $X^{**}$ 是对偶空间的对偶，标准嵌入 $J$ 把 $X$ 映入其中，满足 $(J x)(f) = f(x)$（@def:hahn-bidual）。$J$ 保持范数（@prop:hahn-bidual-isometry）。对于满足 $1 < p < \infty$ 的 $\ell^p$，它是满射；对 $c_0$ 不是，其二共轭空间是 $\ell^\infty$（@ex:hahn-bidual-c0）。$J(X)$ 的闭包是 $X$ 的完备化。
- 凸吸收集 $C$ 的Minkowski泛函 $p_C$ 是次线性的（@def:hahn-gauge，@prop:hahn-gauge）。当 $C$ 是开集时，$C = \{ p_C < 1 \}$。@alg:hahn-gauge 计算凸多边形的这个泛函。
- 一个开凸集和一个不相交的凸集，位于某个闭超平面的两侧（@thm:hahn-separation-open）。一个闭凸集和一个不相交的紧凸集可以严格分离（@thm:hahn-separation-strict），因此每个闭凸集都是若干闭半空间的交（@cor:hahn-closed-convex）。稠密子空间不能与一个点分离（@ex:hahn-dense-subspace）。@alg:hahn-separate 在平面上找到分居两个有限点集的直线。
- Banach极限是 $\ell^\infty$ 上的正线性泛函，满足 $L(\mathbf{1}) = 1$，且在平移下不变（@def:hahn-banach-limit）。Banach极限存在，取值介于 $\liminf$ 与 $\limsup$ 之间（@thm:hahn-banach-limit-exists）。在每个Banach极限下，平方数列的极限是 $0$（@ex:hahn-squares）。$\ell^\infty$ 的对偶空间比 $\ell^1$ 大（@cor:hahn-ellinfty-dual）。
- 在 $\mathbb{R}^n$ 中，凸优化的分离定理可由最近点得出。在赋范空间中，它们需要用到Hahn-Banach定理，其中有些在无穷维时不再成立。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $p_C$ | 兰兰集合的闵可夫斯基函数 $C$、$p_C(x) = \inf \{ t > 0 : x \in tC \}$ | @sec:hahn-minkowski |
| $X^{**}$ | 一个赋范空间的二共轭 $X$，其对偶空间的对偶 | @sec:hahn-bidual |
| $J$ | 赋范空间$X$到其双对偶的典则嵌入，$(Jx)(f) = f(x)$ | @sec:hahn-bidual |
