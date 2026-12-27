---
title: 补充阅读
---

## 历史

期望比概率更早出现。1657年，克里斯蒂安·惠更斯把游戏的公平价格计算为收益的加权平均，他的书的拉丁文译本把这个价格称为“期望”[@huygens1657]。在一个世纪里，概率问题都是关于公平价格的问题，而期望先于事件的概率出现。

圣彼得堡游戏表明了这种观点的局限。丹尼尔·伯努利于1738年在圣彼得堡科学院的论文中讨论了它，并提出用金钱的对数来衡量价值[@bernoulli1738]。这种效用思想至今仍是经济学的基础。威廉·费勒于1945年给出了@exr:exp-st-petersburg的答案，即一个具有特殊归一化$n \log_2 n$的大数定律[@feller1945]。

@thm:chebyshev-inequality不等式最早出现在伊雷内-朱尔·比安奈梅1853年的论文中[@bienayme1853]。帕夫努季·切比雪夫于1867年再次发现它，并用它证明了独立随机变量的大数定律[@chebyshev1867]。更简单的@thm:markov-inequality不等式以他的学生安德烈·马尔可夫的名字命名，马尔可夫多年研究这类界及其应用[@markov1906]。约翰·詹森于1906年证明了凸函数的不等式，针对的是有限均值[@jensen1906]。

@sec:exp-general的一般定义来自亨利·勒贝格于1902年建立的积分[@lebesgue1902]。安德雷·柯尔莫哥洛夫于1933年把期望定义为这个积分，从而每个关于均值的定理都成了积分理论的定理[@kolmogorov1933]。

## 后续内容

第五章和第六章计算经典分布的均值和方差，主要使用指示变量、尾部公式和@thm:lotus。第七章引入协方差，并证明独立随机变量乘积的期望等于期望的乘积，因此它们的方差可以相加。第八章定义条件期望。第九章把所有矩汇集到生成函数中。第十章把切比雪夫不等式应用于多次试验的均值，并证明弱大数定律。第十一章说明标准差确定了均值偏差的尺度。分析课程N6建立勒贝格积分，并证明@thm:exp-general-agrees的第1部分、一般线性性和一般尾部公式。

## 延伸阅读

威廉·费勒（1968）深入讨论了圣彼得堡游戏和离散变量的期望[@feller1968]。约瑟夫·布利斯坦与杰西卡·韩（2019）给出了许多指示变量线性性的例子，如@ex:exp-hats[@blitzstein2019]。查尔斯·格林斯泰德与劳丽·斯内尔（1997）用模拟讨论均值和方差[@grinstead1997]。杰弗里·格里姆特与大卫·斯蒂泽克（2020）用逼近给出一般定义，与本书相同[@grimmett2020]。帕特里克·比林斯利（1995）证明了我们为N6陈述的定理[@billingsley1995]。

## 兰兰

在Mathlib中，期望就是Bochner积分 `∫ ω, X ω ∂P`，在`open ProbabilityTheory`下记作`P[X]`，`MeasureTheory.Integrable X P`说明$X$可积。线性性是`MeasureTheory.integral_add`，搭配`MeasureTheory.integral_smul`；单调性是`MeasureTheory.integral_mono`。马尔可夫不等式是`MeasureTheory.mul_meas_ge_le_integral_of_nonneg`，切比雪夫不等式是`ProbabilityTheory.meas_ge_le_variance_div_sq`，用于@exr:exp-lean-chebyshev。方差是`ProbabilityTheory.variance`，而`ProbabilityTheory.variance_eq_sub`是@prop:variance-formula。有一个区别很重要。按约定，不可积函数的Bochner积分为0。所以，关于`P[X]`的Lean陈述需要条件`Integrable X P`，而书中说的是“如果$X$有期望”。
