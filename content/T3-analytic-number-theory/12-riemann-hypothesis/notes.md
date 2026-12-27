---
title: 补充阅读
---

## 历史

1912 年，利特伍德证明了它与$M(x)$的一个界等价[@littlewood1912]。1914 年有两个关于零点本身的结论：哈代证明了有无穷多个零点落在这条直线上[@hardy1914]；玻尔和兰道证明了几乎所有零点都靠近这条直线[@bohrlandau1914]。哈代本人的证明用了 θ 函数（@exr:anrh-hardy-theta）。我们的证明是[@titchmarsh1986，第 10 章]中的几种证明之一。

巴克伦德发现了林德勒夫的问题与零点之间的联系[@backlund1919]。1921 年，卡尔森第一个省下了一个幂次$T$[@carlson1921]；1930 年，霍海泽尔把这样的界用到了素数上[@hoheisel1930]。1953 年，图灵发表了他的漏检零点测试[@turing1953]。半个世纪里，赫胥黎的指数$\frac{12}{5}$[@huxley1972]一直是短区间素数问题的最佳结果。2026 年，古思和梅纳德改进了它[@guthmaynard2026]。

## 后续安排

这是本卷的最后一章。计划中的 T18 卷（黎曼 ζ 函数）将继续讨论直线上的零点、矩量和大值（@sec:anrh-t18-link）。

## 其他书籍

[@titchmarsh1986] 是标准参考书，第 9、10、13、14 章属于这里的主题。[@edwards1974，第 6 至 9 章]解释了$S(T)$的计算方法和大小。[@iwanieckowalski2004，第 10 章]证明了更强的密度定理，第 24 章讨论直线上的零点。[@montgomery1971]中有狄利克雷多项式的大值。

Mathlib [@mathlib2026] 中有命题`RiemannHypothesis`，但没有它的证明或反证。全部零点的集合是`riemannZetaZeros`。函数`hardyZ`就是$Z(t)$，对应定理`hardyZ_eq_zero_iff`。我们在其中没有找到哈代定理、利特伍德引理或密度估计。本章的 Lean 模块将是`Math3/T3/Ch12RiemannHypothesis.lean`；其中新增的内容将是@thm:anrh-mobius、@thm:anrh-hardy和@lem:anrh-littlewood。
