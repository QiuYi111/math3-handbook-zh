---
title: 补充阅读
---

## 历史

逻辑斯蒂映射最初作为按季节繁殖种群的模型进入生物学。梅在1976年的综述[@may1976]中向生态学家表明，最简单的这种模型具有任意周期的周期轨道，以及没有周期的轨道；该文并呼吁尽早教授这些数学内容。@fig:logi-opening的分岔图成了这一领域最著名的图像之一。

Sharkovskii于1964年用俄语在一本乌克兰期刊上发表了它的定理[@sharkovskii1964]，此后十年在苏联以外鲜为人知。Li和Yorke独立发现了周期三的情形[@li1975]，并提出了打乱集；他们的标题使“混沌”一词开始有了数学上的用法。@sec:logi-sharkovskii大纲所遵循的用区间环来证明的方法，应归功于Štefan。

Metropolis、Stein和Stein[@metropolis1973]计算了几个只有一个极大值的族的超稳定参数，并发现这些族中各周期的字在每种情况下都以相同的顺序出现。Singer[@singer1978]证明，施瓦茨导数为负时，每个临界点至多允许有一个吸引周期轨道，这解释了为什么计算机在每个参数下只找到一个吸引子。Milnor和Thurston于1977年以预印本形式写成了他们的揉合理论，于1988年发表[@milnor1988]，其中给出了逻辑斯蒂族揉合序列的单调性。

费根鲍姆于1975年用可编程计算器发现了常数$\delta$，先是针对逻辑斯蒂族，后来针对$\mu \sin(\pi x)$，并借助重整化算子[@feigenbaum1978]解释了其普适性。Coullet和Tresser独立发现了同样的解释。Lanford用计算机证明了不动点的存在及其双曲性[@lanford1982]。de Melo和van Strien的专著[@demelo1993]汇集了直到20世纪90年代初的单峰映射实理论。

## 后续内容

第五章研究一般一参数族中的翻转分岔与鞍结分岔，由此解释周期轨道@sec:logi-period-doubling的产生和周期三窗口的出现。对于$\mu > 4$，留在$[0, 1]$中的点构成一个康托尔集，逻辑斯蒂映射在这个集合上与两符号移位映射共轭，第八章为此提供了相关工具。第十章用拓扑熵和李雅普诺夫指数度量逻辑斯蒂族的混沌性，并讨论那些具有绝对连续不变测度的参数。数学卷（数学生物学）以逻辑斯蒂映射及其相关映射作为世代分离的种群模型。

## 其他书籍

[@devaney2003] 在本章的程度上讨论了逻辑斯蒂族、Sharkovskii定理、Schwarzian导数和揉理论（kneading），并配有大量插图。[@strogatz2018, Chapter 10] 通过数值实验介绍逻辑斯蒂映射、倍周期分岔和Feigenbaum常数，并用计算解释重整化。[@demelo1993] 是单峰映射理论的参考书，内容包括揉理论、Singer定理、无游荡区间和重整化。

数学库把映射的周期点表示为`Function.IsPeriodicPt`，把最小周期表示为`Function.minimalPeriod`；对于非周期点，最小周期为$0$[@mathlib2026]。 `Function.IsPeriodicPt.minimalPeriod_dvd`指出，任何周期都是最小周期的倍数，见@lem:orb-prime-period。 `Function.minimalPeriod_eq_prime`指出，若一个点不是不动点，且在素数$p$步后返回，则它的最小周期为$p$。 @exr:logi-lean用到这个结论。证明@thm:logi-period-three时用到的区间来自`intermediate_value_Icc`。Sharkovskii定理、Singer定理和Feigenbaum常数不在Mathlib中。
