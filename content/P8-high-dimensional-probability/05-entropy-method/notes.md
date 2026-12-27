---
title: 补充阅读
---

## 历史

布拉德利·埃弗隆和查尔斯·斯坦在1981年一篇关于刀切法（jackknife）的论文中，证明了对对称函数的不等式[@efronstein1981]。迈克尔·斯蒂尔于1986年给出了适用于一般函数的形式[@steele1986]。

伦纳德·格罗斯在1975年证明了对数 Sobolev 不等式[@gross1975]。他的证明从两个点出发，经过立方体和中心极限定理，如@sec:lsi-gross所示。他还指出，这类不等式等价于像@exr:lsi-hypercontractive那样的界。阿琳·博纳米已在1970年证明了立方体上的这类界[@bonami1970]。

伊拉·赫布斯特的论证写在他写给格罗斯的一封信中。该论证首次正式发表，是在布赖恩·戴维斯和巴里·西蒙1984年的论文中[@daviessimon1984]。米歇尔·勒杜利用乘积的熵，证明了塔拉格兰德的一些不等式[@ledoux1997]。

卡塔琳·马顿在1986年用耦合和相对熵来研究集中性[@marton1986; @marton1996]。高斯变量最大值的方差是超集中性的一个例子，该主题见[@chatterjee2014]。

## 本章与后续章节的联系

第8章用@thm:lsi-herbst处理高斯过程的上确界。P5 用@exr:lsi-subadditivity的不等式处理信息源的熵。对数 Sobolev 不等式也给出马尔可夫链混合时间的界，这是 P14 的主题。N21 讨论运输代价。

## 其他书籍

斯特凡·布歇龙、加博尔·卢戈西和帕斯卡·马萨特完整发展了熵方法[@boucheron2013]。我们在@sec:lsi-self-bounding中的证明遵循他们第6章的内容。米歇尔·勒杜把熵、运输和等周性联系起来[@ledoux2001]。多米尼克·巴克里、伊万·让蒂尔和勒杜研究了扩散的不等式[@bakrygentilledoux2014]。

## 兰兰

Mathlib 中有相对熵的表示`InformationTheory.klDiv`，以及定理`InformationTheory.klDiv_eq_zero_iff`[@mathlib2026]。其中未找到本章的熵泛函及其不等式。计划把两个变量的@lem:lsi-two-points和@thm:lsi-efron-stein作为新的引理加入。
