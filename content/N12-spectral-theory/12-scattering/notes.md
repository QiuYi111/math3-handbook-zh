---
title: 补充阅读
---

## 历史

Møller 于 1945 年引入了波算子，并通过它们写出了海森堡散射矩阵 [@moller1945]。Jost 于 1947 年引入解$f_\pm$，用来解释散射矩阵中不是束缚态的零点 [@jost1947]。Levinson 于 1949 年发现，对径向问题，$k = 0$处的相位与束缚态数目之间存在关系 [@levinson1949b]。Cook 1957 年的短文给出了@sec:scat-cook的方法 [@cook1957]。同年，Kato 和 Rosenblum 证明了迹类定理 [@kato1957; @rosenblum1957]。Agmon 对实轴附近预解式的估计为一大类短程势给出了完备性 [@agmon1975]，Enss 于 1978 年给出了跟踪波包随时间的证明 [@enss1978]。

## 后续安排

C14 在波算子和散射矩阵的基础上构建截面与分波。公式@thm:scat-short-range背后的色散估计来自 N8 第 12 章；N13 在第 10、11 章中借助驻相法和抛物面限制再次讨论它。共振引出 Dyatlov 和 Zworski 的理论 [@dyatlovzworski2019]，其中预解式被延拓为算子。

## 其他书籍

里德和西蒙[@reedsimon1979]在第十一章讨论了波算子、库克方法、Kato-Rosenblum 定理和恩斯方法。亚法耶夫[@yafaev1992]完整阐述了抽象理论。特施尔[@teschl2014]在第9章讨论一维情形，在第12章讨论散射。戴亚特洛夫和兹沃尔斯基[@dyatlovzworski2019]在第2章讨论一维的共振，希斯洛普和西格尔[@hislopsigal1996]在第16至23章用谱变形讨论量子共振。

## Mathlib（玛斯利布）

Mathlib [@mathlib2026] 包含星幺半群的酉元，以及 `unitary` 和 `field_simp`，这些都用于 @exr:scat-lean。它没有波算子，没有散射算子，也没有约斯特解。
