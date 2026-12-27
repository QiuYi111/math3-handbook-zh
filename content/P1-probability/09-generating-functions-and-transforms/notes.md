---
title: 补充阅读
---

## 历史

1873 年，弗朗西斯·高尔顿在一份杂志上提出一个问题：如果一个家族中每个男性生 0、1、2、……个儿子的概率固定，那么家族名号消失的概率是多少？亨利·威廉·沃森给出了答案，两人于 1875 年共同发表了这一结果 [@watson1875]。沃森写出了儿子数量的生成函数$G$，并看出第$n$代的生成函数为$G_n$，即$G$的$n$次迭代。他还看出灭绝概率是$G(s) = s$的一个根。但他取了根 1，从而得出结论：每个家族名号最终都会消失。这个错误持续了几十年。完整的答案，包括最小根和存活的充分必要条件$\mu > 1$，后来才出现。戴维·肯德尔 (1966) 讲述了这段历史，并描述了分支过程如何发展成一个庞大的研究领域 [@kendall1966]。

生成函数比概率论更早出现。它们用来计算路径数、划分数以及骰子点数之和，而@ex:gf-three-dice的方法是组合数学中的经典方法。罗纳德·格雷厄姆、唐纳德·克努斯和奥伦·帕塔什尼克 (1994) 给出了许多例子 [@graham1994]。

## 后续内容

第 10 章以@sec:gf-forward中的 Chernoff 界为基础，证明 Hoeffding 不等式。第 11 章对在 0 附近有矩生成函数的分布律证明中心极限定理。证明使用@thm:mgf-moments中的级数以及矩生成函数的连续性定理。P3 第 6 章定义特征函数，证明@thm:mgf-uniqueness，并去掉对矩生成函数的条件。分支过程在第 12 章马尔可夫链的研究中再次出现，也出现在传染病、核链式反应和基因传播的模型中。

## 进一步阅读

威廉·费勒 (1968) 在第 11 章和第 12 章论述生成函数和分支过程 [@feller1968]。杰弗里·格里姆特和大卫·斯蒂扎克 (2020) 用同样的工具证明本章的定理，并增加了许多分支过程的习题 [@grimmett2020]。约瑟夫·布利茨斯坦和杰西卡·黄 (2019) 用矩生成函数求和的分布律 [@blitzstein2019]。格雷厄姆、克努斯和帕塔什尼克 (1994) 在第 7 章讲解生成函数的代数 [@graham1994]。

## 兰兰

Mathlib 中的矩生成函数为 `ProbabilityTheory.mgf X μ t`，即 $e^{tX}$关于测度 $\mu$的积分，其对数记为 `ProbabilityTheory.cgf`。@thm:mgf-sum-independent的乘积法则为 `ProbabilityTheory.IndepFun.mgf_add`，而 `ProbabilityTheory.iIndepFun.mgf_sum`处理 $n$个变量的情形。矩由 `ProbabilityTheory.deriv_mgf_zero`和`ProbabilityTheory.iteratedDeriv_mgf_zero`给出，它们要求 0 在使$e^{tX}$可积的集合的内部，如@thm:mgf-moments所示。@prop:mgf-normal等于`ProbabilityTheory.mgf_gaussianReal`，用于@exr:gf-lean-mgf-normal。Mathlib 证明了复矩生成函数$\mathbb{E}[e^{zX}]$能唯一确定分布律，见`MeasureTheory.Measure.ext_of_complexMGF_eq`。我们没有找到以@thm:mgf-uniqueness形式存在的实矩生成函数版本。Mathlib 没有概率生成函数，因此本书的 Lean 库定义了自己的版本。
