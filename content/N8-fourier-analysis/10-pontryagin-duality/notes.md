---
title: 补充阅读
---

## 历史

哈尔于1933年构造了具有可数基的群上的不变测度@haar1933。次年，庞特里亚金证明了具有可数基的紧群与离散群之间的对偶性@pontryagin1934。范·坎彭把它推广到局部紧阿贝尔群@vankampen1935。魏尔1940年的书给出了每个局部紧群上的哈尔测度，并以此为基础建立了傅里叶变换和对偶理论@weil1940。直线上的博赫纳定理见他的傅里叶积分专著@bochner1932。盖尔范德和赖科夫用正定函数证明了每个局部紧群都有足够多的不可约酉表示@gelfandraikov1943。对阿贝尔群而言，这些酉表示就是特征。

## 它去了哪里

第N26卷在群非交换时，用幺正表示替代字符。在数论中，紧局部紧群上的泊松公式给出黎曼ζ函数的函数方程。正定函数在概率论中以平稳过程的协方差形式重新出现。

## 参考书目

[@folland1999] 讨论了$\mathbb{R}^n$上的变换及其在环面侧的对应关系。威尔的著作[@weil1940]阐述了通用理论。

Mathlib 包含从连续同态到 `Circle`的群 `PontryaginDual G`，配备紧开拓扑，以及将同态 [@mathlib2026] 映射为 `PontryaginDual.map`的映射。两个圆的识别是 `AddCircle.toCircle`，哈尔测度是 `MeasureTheory.Measure.haar`。@thm:pont-duality的有限情形是 `AddChar.doubleDualEquiv`。
