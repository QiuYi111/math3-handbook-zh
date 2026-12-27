---
title: 补充阅读
---

## 历史

Zariski 给代数函数域的所有赋值构成的集合赋予了拓扑，并证明这个空间是拟紧的 [@zariski1944]。Weil 用仿射部分拼出簇 [@weil1946]。这样的簇不必位于射影空间中。Nagata 证明每个这样的簇都是一个完备簇的开部分 [@nagata1962b]。

Grothendieck 讨论的是态射，不只是簇。他在《Éléments》第一部分用对角线定义了分离态射 [@grothendieck1960，第 I 章，定义 5.4.1]。proper（恰当）态射的定义和两个准则在第二部分 [@grothendieck1961a，定义 5.4.1，以及第 7.2 和 7.3 节]。那里的推论 7.3.10 是整概形的准则：它要求，如果$X$的函数域的一个赋值环支配基的某个局部环，那么它也支配$X$的一个局部环。注记 7.3.12 指出，经典代数几何把这一点当作 proper 态射的定义。

## 本章的地位

第 7 章构造基上的射影概形，它们都是 proper 的。第 9 章使用@prop:vlc-constants中的常量和@prop:vlc-graph中的闭图。由@thm:vlc-extend可知，域$k$上的 proper 正规曲线由其函数域（@exr:vlc-curves-isomorphic）决定。赋值环及支配定理在 A7 的第 10 章。拓扑方面的内容见 G1 的第 5.6 节。本章的簇见 G7 的第 3.5 节以及第 12.4、12.5 节。

在 Mathlib [@mathlib2026] 中，这些性质是`AlgebraicGeometry.IsSeparated`、`UniversallyClosed`和`IsProper`。赋值图是`ValuativeCommSq`，而`ValuativeCriterion`说每个图恰好有一个提升。这两个定理是`IsSeparated.eq_valuativeCriterion`和`IsProper.eq_valuativeCriterion`。@prop:vlc-agree就是`ext_of_isDominant_of_isSeparated`。@lem:vlc-spread是`spread_out_of_isGermInjective'`的一个情形，@exr:vlc-quasi-finite是`IsFinite.iff_isProper_and_locallyQuasiFinite`的一个情形。@thm:vlc-extend我们没有在库中找到。

## 其他书

Hartshorne 在第 II 章第 4 节证明了 Noether 概形的两个准则 [@hartshorne1977]。Vakil 第 11 章从对角线开始，准则在后面第 13 章 [@vakil2025]。Görtz 和 Wedhorn 在第 9 章讲分离态射，第 12 章讲 proper（恰当）态射，第 15 章讲准则 [@gortzwedhorn2010]。Stacks 项目证明了拟分离且拟紧态射的准则 [@stacksproject2026]。
