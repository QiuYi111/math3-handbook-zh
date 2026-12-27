---
title: 补充阅读
---

## 历史背景

“参数以某个概率落在某个范围内”这类陈述，远比“置信区间”这一名称古老。安德斯·哈尔德在拉普拉斯1774年的一篇论文中发现了这类贝叶斯分析，又在拉格朗日1776年的一篇论文中发现了非贝叶斯的类似分析 [@miller2026c]。两者都涉及伯努利试验中的成功概率。R. A. 费舍尔在1930年题为《逆概率》的论文中提出了基准区间（fiducial interval）[@fisher1930]。

杰尔齐·奈曼于1934年在一篇关于抽样代表方法的论文中首次提出这一术语。他建议把某些区间称为“置信区间”，并把选定的概率称为“置信系数”[@neyman1934; @miller2026c]。1937年，他给出了完整的理论，其中置信水平是该方法的性质，对全部样本而言都成立[@neyman1937]。这就是对@pit:cint-probability-of-mu的理解。

比例的区间有其自身的历史。埃德温·威尔逊于1927年通过解关于$p$的二次不等式，得到@def:cint-wilson[@wilson1927]。C. J. 克洛珀和E. S. 皮尔逊于1934年在一篇关于二项分布“置信限或基准限”的论文中发表了@def:cint-clopper-pearson[@clopper1934]。艾伦·阿格列斯提和布伦特·库尔在1998年发现：精确区间覆盖得太频繁，而 Wald 区间覆盖得太少。威尔逊的得分区间覆盖概率接近标称水平；加上两次成功、两次失败后的 Wald 区间也是如此[@agresti1998]。劳伦斯·布朗、蔡和达斯古普塔在2001年指出，Wald 区间覆盖概率的波动比人们认识到的要顽固得多。他们建议：较小的$n$用威尔逊区间或基于杰弗里斯先验的区间，较大的$n$用阿格列斯提和库尔的区间[@brown2001]。

方差不等的两样本问题可以追溯到学生（Student）提出的问题。F. E. 萨特思韦特于1946年发表了方差分量估计量的近似分布[@satterthwaite1946]，B. L. 韦尔奇于1947年处理了学生问题向多个不同总体方差推广的情形[@welch1947]。在@prop:cint-welch中，$\nu$的计算公式常称为 Welch-Satterthwaite 公式。本章的睡眠数据来自学生1908年的论文[@student1908]，马踢数据来自博尔特凯维奇1898年的书[@bortkiewicz1898]。

## 它去了哪里

第六章将区间转化为检验并再还原：一个值$\theta$属于置信集，当且仅当在显著性水平$\alpha$下的检验接受它。该章还给出了威尔克斯定理，这是本节似然区间中1.92这个数值的来源，已对单参数证明，并推广到多参数情形。第七章给出贝叶斯可信区间，其是对$\theta$在数据条件下的概率陈述，这正是@pit:cint-probability-of-mu所禁止的置信区间的特征。当使用均匀先验时，其对正态均值的可信区间等于本章的$t$区间。第九章在无法找到枢轴量时，通过自助法构建区间。P7讨论了渐近区间的通用形式。

## 进一步阅读

Wasserman（2004）以简短的章节介绍了本章的内容，其中包含DKW带 [@wasserman2004]。Brown、Cai 和 DasGupta（2001）对比例的区间进行了详细比较 [@brown2001]。Van der Vaart（1998）一般性地证明了@sec:cint-wald和@sec:cint-likelihood的渐近结果 [@vandervaart1998]。Efron 和 Hastie（2016）将置信区间与他们的贝叶斯和自助法替代方案并列 [@efron2016]。Neyman 1937年的论文较长，但其前几节清楚地阐述了该思想 [@neyman1937]。

## 兰兰

Mathlib 中，二项分布为`PMF.binomial`，对应的测度为`ProbabilityTheory.binomial`；正态分布为`ProbabilityTheory.gaussianReal`，伽马分布为`ProbabilityTheory.gammaMeasure`，贝塔分布为`ProbabilityTheory.betaMeasure`。在$\mathbb R$上的分布函数为`ProbabilityTheory.cdf`。证明@prop:cint-bonferroni时所用的并集界是`MeasureTheory.measure_biUnion_finset_le`。Mathlib 中没有$t$分布、卡方分布和$F$分布，所以@thm:cint-t-interval需要先引入它们。可以编写一个 Lean 模块，把置信集定义为：从样本到集合的函数，该函数具有一个覆盖概率下界；并证明@thm:cint-pivot-interval、@thm:cint-clopper-pearson-coverage和@prop:cint-bonferroni。
