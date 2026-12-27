---
title: 补充阅读
---

## 历史

泊松和基尔霍夫的公式早于任何关于基本解的理论。施瓦茨的分布理论为这一概念提供了精确形式 [@schwartz1950]。埃伦布雷伊斯 [@ehrenpreis1954] 和马朗日 [@malgrange1956] 证明了每一个常系数算子都具有一个（@exr:pfs-malgrange1956）。瓦格纳于2009年发表了@thm:pfs-malgrange的简洁公式 [@wagner2009]。

不久之后，莱维让专家们大吃一惊。他的阶为$1$的方程，系数为$1$次，右端光滑，但在任何开集上都没有解[@lewy1957]（@exr:pfs-lewy1957）。

索末菲于1912年研究了亥姆霍兹方程的格林函数，并发现了无穷远处的条件[@sommerfeld1912]。克莱因[@klein1926]和戈登[@gordon1926]于1926年写出@prop:pfs-klein-gordon的方程，作为符合相对论的电子波动方程。

## 后续内容

对于变系数情形，在某一点固定系数，取该点的基本解，再修正误差。@eq:pfs-parametrix的参数核是该方法的第一步。色散是非线性波理论的起点：在非线性波理论中，波包的扩散可以平衡其陡峭化。

## 其他书籍

[@evans2010, 第4.3节] 讲变换方法，并涉及本章的方程。[@folland1995, 第4章和第5章] 用分布方法推导热核和波核。[@hormander1983, 第七章] 讲一般理论。

Mathlib 有缓增分布的变换，其中有`TemperedDistribution.fourier_delta_zero`表示$\hat\delta = 1$，以及`TemperedDistribution.laplacian_eq_fourierMultiplierCLM`表示拉普拉斯算子的符号[@mathlib2026]。Malgrange–Ehrenpreis 定理不在 Mathlib 中。
