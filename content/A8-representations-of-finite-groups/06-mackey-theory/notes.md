---
title: 补充阅读
---

## 历史

弗罗贝尼乌斯于1887年研究了两个子群的双陪集 [@frobenius1887]。克利福德于1937年证明，不可约表示在正规子群上的限制是若干共轭表示的和，并且这些共轭表示的重数相同，均等于 @thm:mck-clifford [@clifford1937]。麦克基于1951年按照双陪集分解了诱导表示的限制，并给出了检验准则 @thm:mck-criterion [@mackey1951]。乔丹与舒尔于1907年计算了有限域上度数为 $2$ 的线性群的特征标 [@jordan1907; @schur1907]。斯坦伯格于1951年通过一般线性群在子空间旗上的作用，构造了有限域上一般线性群的度数为 $q^{n(n-1)/2}$ 的表示 [@steinberg1951]。他1956年和1957年的论文将其推广到其他群。

## 本节讲解什么

第7章对满足 $H \cap sHs^{-1} = 1$ 对所有 $s \notin H$ 成立的子群 $H$ 使用麦克基公式，并证明弗罗贝尼乌斯关于这类群的定理。第8章对 Young 子群使用麦克基公式，并对从 $S_n$ 到 $A_n$ 的限制使用克利福德理论。第6.6节的方法，即利用环面、抛物子群和尖点特征标的方法，是有限李型群特征标理论的起点。

在 Mathlib [@mathlib2026] 中，双陪集 $HaK$ 是 `DoubleCoset.doubleCoset a H K`，集合 $H \backslash G / K$ 是 `DoubleCoset.Quotient`，而 `DoubleCoset.iUnion_quotToDoubleCoset` 表明双陪集覆盖了 $G$。@exr:mck-lean-double-coset 使用了 `DoubleCoset.mem_doubleCoset_self`。麦克基公式、克利福德定理以及有限域上 $\mathrm{GL}_2$ 的特征标目前尚未包含在 Mathlib 中。

## 其他参考书

[@serre1977，第7.3、7.4、8.1和8.2节] 证明了麦克基公式、判别准则、克利福德关于正规子群的结果以及小群方法。[@fultonharris1991，第5.2节] 构建了有限域上 $\mathrm{GL}_2$ 的特征标表，包含全部四个族及其取值。[@isaacs1976，第6章] 进一步发展了克利福德理论。[@curtisreiner1962] 证明了麦克基关于任意域上模的限制和张量积的定理。
