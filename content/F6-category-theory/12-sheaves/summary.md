---
title: 本章小结
---

- 空间$X$上的预层是开集范畴$\mathsf{Open}(X)$的反范畴上的函子，截面为$F(U)$，限制映射为$s \mapsto s|_V$（@def:shv-presheaf）。
- 层是对每个覆盖都有局部性和粘合性的预层（@def:shv-sheaf），即对每个覆盖都有等化子（@thm:shv-equalizer）。连续映射、可微函数和映射的截面构成层（@prop:shv-continuous）。有界函数和常值不构成层；常值预层是层，当且仅当非空开集都连通（@prop:shv-constant-connected）。
- 离散空间上的层是集合族（@prop:shv-discrete），Sierpiński 空间上的层是集合间的映射（@prop:shv-sierpinski）。有限空间上的层由它在最小开集$U_x$上的取值决定（@prop:shv-finite）。
- 茎$F_x$是$x$附近开集上集合$F(U)$的滤过余极限，其元素是芽（@def:shv-stalk）。在层中，芽决定截面（@prop:shv-germs-equal）；层的态射是同构，当且仅当它在茎上都是同构（@thm:shv-stalks-iso）。
- étalé 空间 $\operatorname{Et}(F)$ 是 $X$（@def:shv-etale）上的局部同胚，sheaves 等价于局部同胚（@thm:shv-etale-equivalence）。常值 sheaf $\underline{A}$ 由局部常数函数组成（@def:shv-constant），而圆上的螺旋给出一个不是常值的局部常数 sheaf。
- 层化$F^{\#}$由$\operatorname{Et}(F)$的连续截面组成，保持茎，并使层构成反射子范畴（@thm:shv-sheafification）。它把$P_A$变为$\underline{A}$（@prop:shv-constant）。
- 阿贝尔群的层构成阿贝尔范畴，核逐截面取，余核层化后取（@thm:shv-abelian）。指数在茎上是满射，但在全局截面上不是（@prop:shv-exponential）。
- 连续映射$f$给出直接像$f_\ast$和逆像$f^{-1}$（@def:shv-images），满足$f^{-1} \dashv f_\ast$（@thm:shv-image-adjunction）。全局截面、常值层、茎和摩天楼层都是例子。
- 程序包`sheaf`检查所有覆盖上的层条件（@alg:shv-check），并在有限空间上进行层化（@alg:shv-sheafify）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathsf{Open}(X)$ | 空间 $X$ 的开集构成的范畴，当 $U$ 包含于 $V$ 时，存在从 $U$ 到 $V$ 的一个态射 | @sec:shv-presheaves |
| $s\vert_V$ | 预层的截面$s$在开集$V$上的限制 | @sec:shv-presheaves |
| $\mathsf{PSh}(X)$ | 空间$X$上集合预层的范畴 | @sec:shv-presheaves |
| $\mathsf{Sh}(X)$ | 空间$X$上集合层的范畴 | @sec:shv-sheaves |
| $F_x$ | 点 $x$ 处预层 $F$ 的茎，即包含 $x$ 的所有开集 $U$ 上的集合 $F(U)$ 的余极限 | @sec:shv-stalks |
| $[s]_x$ | 预层的截面$s$在点$x$处的芽 | @sec:shv-stalks |
| $\operatorname{Et}(F)$ | 预层$F$的 étalé 空间，即其所有茎的不交并，配以由截面给出的拓扑 | @sec:shv-etale |
| $F^{\#}$ | 预层$F$的层化 | @sec:shv-sheafification |
| $\underline{A}$ | 值为$A$的常值层，即到$A$的局部常值函数 | @sec:shv-etale |
| $x_\ast A$ | 在点$x$处取值为$A$的摩天楼层 | @sec:shv-sheafification |
| $f_\ast F$ | 层$F$沿连续映射$f$的直接像，其在$V$上的截面为$F(f^{-1}(V))$ | @sec:shv-images |
| $f^{-1} G$ | 层$G$沿连续映射$f$的逆像 | @sec:shv-images |
