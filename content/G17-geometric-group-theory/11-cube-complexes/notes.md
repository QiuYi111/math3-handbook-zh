---
title: 补充阅读
---

## 历史

Baudisch 于1981年研究了这些群，称之为半自由群[@baudisch1981]。Charney 做了综述[@charney2007]。Salvetti 于1987年构造了超平面补集的复形[@salvetti1987]。同年，Gromov 陈述了旗链环上的条件[@gromov1987]。Sageev 于1995年由余维1子群构造出立方复形[@sageev1995】。Davis 和 Januszkiewicz 于2000年证明，每个直角Artin群都以有限指数包含于某个直角Coxeter群中[@davisjanuszkiewicz2000】。Haglund 和 Wise 引入了特殊立方复形和完备化[@haglundwise2008】，Haglund 研究了更一般的沿图乘积中的有限指数子群[@haglund2008】。Kahn–Markovic、Bergeron–Wise 和 Agol 的定理出现在2012年至2013年@kahnmarkovic2012; @bergeronwise2012; @agol2013。

## 延伸阅读

A25卷详细讨论了作用在立方复形上的群以及 Sageev 的构造。G25涉及 Coxeter 群及其复形，G31涉及$3$-流形的几何。

## 其他书籍

Bridson 和 Haefliger 的 II.5 章与 III.$\Gamma$章讨论了立方复形及其群@bridsonhaefliger1999。Wise 的书是 Agol 定理背后层级结构的来源@wise2021。关于一般群的几何，参见@drutukapovich2018。

Mathlib 有`PresentedGroup`，可用它定义$A_\Gamma$，还有`Group.ResiduallyFinite`[@mathlib2026]。定义`Equiv.extendSubtype`在一个字母情形下是@thm:spcc-completion。它选取新箭头时没有规则，所以对相连的字母，这些排列未必可交换。我们在那里没有找到立方复形和可分（separable）子群。
