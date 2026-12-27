---
title: 补充阅读
---

## 历史

大卫·希尔伯特在一系列始于1904年的论文中，研究了对称核的积分方程作为线性系统极限的问题 [@hilbert1904]。1906年的第四篇论文研究了在无穷多个变量中保持有界性的线性与二次型，这些型在平方和有限的序列上成立 [@hilbert1906]。这个空间现在是 $\ell^2$。

兰兰于1883年陆续构造出正交函数，以最小二乘法将它们展开为级数@gram1883。本在1907年的论文中给出了这一过程的现行形式@schmidt1907。1908年，他用几何语言描述了平方可和序列，涉及距离、正交性和投影@schmidt1908。

1907年，法国科学院院报上发表了四篇短文，构建了$L^2$一个几何空间。恩斯特·菲舍尔证明了$L^2$是完备的[@fischer1907]。弗里吉斯·赖斯证明，每一个正交系的平方可和系数序列都对应一个函数[@riesz1907a]。赖斯与莫里斯·弗雷歇同时发现，每一个在$L^2$上的有界线性泛函都是与某个固定函数的内积[@riesz1907; @frechet1907]。阿尔弗雷德·哈亚在1910年的博士论文中建立了他的分段常值函数体系[@haar1910]。

兰兰于1930年提出了抽象希尔伯特空间的公理[@vonneumann1930]，并在1932年的著作中将其应用于量子力学[@vonneumann1932]。帕斯夸尔·乔丹与兰兰于1935年通过平行四边形法则刻画了由内积产生的范数[@jordanvonneumann1935]。彼得·拉克斯与阿瑟·米尔格拉姆于1954年证明了关于 coercive 双线性型的引理，用于求解抛物型方程[@laxmilgram1954]。

## 它去了哪里

由@cor:hilb-dual可知，希尔伯特空间在第3章的意义下等于其自身对偶空间，且需考虑共轭。第4章通过Hahn-Banach定理扩展泛函，而@prop:hilb-extension是希尔伯特空间情形，其中扩展是唯一的。第8章通过@thm:hilb-riesz-frechet定义有界算子的伴随算子。

第九和第十章研究紧算子，并证明紧自伴算子具有完备的正交归一特征向量系。算子$K$，其核为$\min(x, t) - xt$，属于@sec:hilb-riesz，是第一个例子，其特征向量为$\sqrt{2} \sin(n \pi x)$。后续关于偏微分方程的著作中，使用了如$H_0^1$和@thm:hilb-lax-milgram这样的索伯列夫空间来处理多变量椭圆方程。

## 其他书籍

[@folland1999, 第5章] 证明了投影定理、雷兹表示定理和帕塞瓦尔恒等式。[@brezis2011, 第5章] 证明了闭凸集的投影定理、斯塔姆帕奇亚定理和拉克斯-米尔格拉姆定理，并证明了希尔伯特基的存在性。[@evans2010, 第6.2节] 利用拉克斯-米尔格拉姆定理求解二阶椭圆方程的弱解。

在 Mathlib [@mathlib2026] 中，`parallelogram_law_with_norm` 等于 @def:hilb-parallelogram-law，`Submodule.orthogonalProjectionOnto` 是正交投影，`Submodule.orthogonal_orthogonal_eq_closure` 等于 @prop:hilb-perp-perp。映射 $y \mapsto \langle y, \cdot \rangle$ 等于 `InnerProductSpace.toDual`。一个完备正交系是 `HilbertBasis`，其中 `HilbertBasis.tsum_inner_mul_inner` 用于帕塞瓦尔等式，`exists_hilbertBasis` 用于 @prop:hilb-zorn。三角函数系是 `fourierBasis`，`hasSum_zeta_two` 等于 @prop:hilb-basel。一个 coercive 形式是 `IsCoercive`，`IsCoercive.continuousLinearEquivOfBilin` 给出 @thm:hilb-lax-milgram。
