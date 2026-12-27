---
title: 补充阅读
---

## 历史

弗拉基米尔·瓦普尼克和阿列克谢·切尔沃年基斯于 1971 年提出了增长函数，并证明了该一致定律[@vapnikchervonenkis1971]。他们的证明用到了第二个样本，以及@thm:vcu-sauer的较弱形式。诺伯特·绍尔解决了组合数学中的一个问题[@sauer1972]，萨哈龙·谢拉赫解决了逻辑学中的一个问题[@shelah1972]。关于被打碎集合个数的引理见阿兰·帕若的书[@pajor1985]。理查德·达德利为这类集合类命名，并给出了它们覆盖数的上界[@dudley1978]；戴维·豪斯勒找到了精确的阶[@haussler1995]。

豪斯勒和埃莫·韦尔茨证明了@prop:vcu-net可用于几何中的搜索问题[@hausslerwelzl1987]。对半直线，阿里耶·德沃雷茨基、杰克·基弗和雅各布·沃尔福维茨于 1956 年对每个$N$证明了指数上界[@dvoretzky1956]，帕斯卡尔·马萨尔于 1990 年找到了最佳常数[@massart1990]。压缩原理见米歇尔·勒杜和米歇尔·塔拉格兰的书[@ledouxtalagrand1991]。

## 后续内容

第 10 章一次为所有尺度构造网，并从@thm:vcu-uniform中去掉因子$\log N$。C12（机器学习的数学）从@prop:vcu-learning出发。

## 其他参考书

Vershynin 的书第 8 章讨论同一主题[@vershynin2018]。Luc Devroye 和 Gábor Lugosi 给出了简短而精确的论述[@devroyelugosi2001]。Aad van der Vaart 和 Jon Wellner 讨论了经验过程的极限定理，以及上确界不可测的类[@vandervaartwellner1996]。

## 兰兰

Mathlib 中有有限族的打碎关系`Finset.Shatters`、维数`Finset.vcDim`，以及第 9.4 节的两个计数[@mathlib2026]。其中有拉东定理，但没有无限类的 VC 维。
