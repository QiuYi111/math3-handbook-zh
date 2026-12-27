---
title: 补充阅读
---

## 历史

黎曼积分出现在1867年，当时他在关于三角级数的论文中提出了它[@riemann1867]。几年之内，它的积分限就被明确下来。亨利·史密斯于1875年构造了一个没有内点、但长度为正的集合[@smith1875]，也就是@fig:riem-volterra中的“胖康托集”。维托·沃尔泰拉于1881年利用这样的集合构造了一个导数有界、却不黎曼可积的函数[@volterra1881]。托马斯·霍金斯追溯了这些例子、三角级数理论以及对容度的研究如何引向测度理论[@hawkins1970]。

亨利·勒贝格在1902年的论文中定义了他的测度和积分 [@lebesgue1902]。他以@exr:riem-lebesgue-problem的形式提出测度问题，并对可测集解决了该问题，但没有说明每一个集合是否都可测。他在1904年的讲座中通过值域的切片来解释积分，如@fig:riem-opening所示，并给出了沃尔泰拉问题的解答 [@lebesgue1904]。朱塞佩·维塔利于1905年用@sec:riem-vitali这一集合回答了这个尚未解决的问题 [@vitali1905]。

费利克斯·豪斯多夫于1914年发现，球面去掉一个可数集后，在旋转下是悖论分拆的 [@hausdorff1914]。斯蒂芬·巴拿赫于1923年证明，直线和平面在所有子集上都存在有限可加的不变测度 [@banach1923]，并与阿尔弗雷德·塔斯基于1924年证明了@thm:riem-banach-tarski [@banachtarski1924]。

## 其他书籍

[@tao2011，第1章] 从乔丹测度（即乔丹容度）出发，N2 和 N3 也是如此，并通过维塔利集说明勒贝格测度不能定义在所有集合上。[@tomkowiczwagon2016] 完整讨论了悖论分拆。在 Mathlib 中，$\mathbb{R}$上的勒贝格测度是 `MeasureTheory.volume`，可数集由 `Set.Countable.measure_zero`可知是零测集，平移不变性由类 `MeasureTheory.Measure.IsAddLeftInvariant` [@mathlib2026] 给出。
