---
title: 补充阅读
---

## 历史

亚历山大·辛钦于 1924 年发现了抛硬币的迭代对数定律 [@khinchin1924]。莫特尔斯和佩雷斯把精确连续性模归功于保罗·莱维 1937 年的著作 [@levy1937; @morters2010]，而他 1948 年的著作讲的是布朗运动 [@levy1948]。雷蒙德·佩利、诺伯特·维纳和安东尼·齐格蒙德在 1933 年证明了几乎每条路径都没有导数 [@paley1933b]。阿里耶·德沃雷茨基、保罗·埃尔德什和角谷静夫于 1961 年发表了关于上升点的定理 [@dvoretzky1961]。第 11.2 节的 0-1 律以罗伯特·布卢门塔尔的名字命名 [@blumenthal1957]。

## 后续内容

第 12 章把马尔可夫性推广到停时，求出最大值的分布，并证明几乎必然地没有孤立的零点。第 13 章把迭代对数定律推广到独立同分布随机变量之和。P6 构造关于$B$的积分。

## 进一步阅读

彼得·莫特尔斯和尤瓦尔·佩雷斯（2010）讨论了本章的大部分主题，以及例外时刻集的大小 [@morters2010]。里克·杜雷特（2019）有一章讲布朗运动 [@durrett2019]。

## 兰兰

Mathlib 证明了缩放后的、反射后的和平移后的过程都是布朗运动：`ProbabilityTheory.IsBrownianReal.smul`、`ProbabilityTheory.IsBrownianReal.neg`和`ProbabilityTheory.IsBrownianReal.shift`。平移后的过程与到固定时刻为止的过去相互独立，这是`ProbabilityTheory.IsPreBrownianReal.indepFun_shift`[@mathlib2026]。它针对的是到$s$为止的过去，而不是$\mathcal{F}_{s+}$。
