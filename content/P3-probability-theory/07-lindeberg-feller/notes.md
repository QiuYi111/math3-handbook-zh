---
title: 补充阅读
---

## 历史

亚历山大·李雅普诺夫于1901年对分布各异的独立项证明了中心极限定理，条件是他的矩条件，阶为$2 + \delta$[@lyapunov1901]。贾尔·瓦尔德马·林德伯格于1922年找到了更弱的条件，这个条件现在以他的名字命名[@lindeberg1922]。威廉·费勒于1936年证明，当每一项都很小时，该条件也是必要的[@feller1936]；保罗·莱维大约在同一时期得到了同样的结果。

卡尔·皮尔逊于1900年引入卡方统计量，用来检验数据是否符合某个模型 [@pearson1900]。正是@prop:lind-pearson的极限分布启发他提出这一检验。安德鲁·贝里于1941年、卡尔-古斯塔夫·埃森于1942年各自独立证明了正态近似误差的这一界 [@berry1941] [@esseen1942]。

莱维在1925年的书中研究了稳定分布 [@levy1925]。博里斯·格尼登科与安德雷·柯尔莫哥洛夫在1949年的书中系统整理了独立变量之和的极限理论，包括吸引域和无穷可分分布 [@gnedenkokolmogorov1954]。约翰·钱伯斯、科尔·马洛斯和伯纳德·斯图克给出了 Go 程序模拟稳定分布所用的方法 [@chambersmallowsstuck1976]。

## 后续章节

第8章对同样的和提出另一个问题。中心极限定理描述数量级为$\sqrt{n}$的偏离，克拉默定理描述数量级为$n$的偏离所对应的指数小概率。针对相依项（如鞅差分）的中心极限定理沿用@thm:lind-lindeberg-feller的证明结构，只是把独立的条件换成关于条件方差的条件。第13章的布朗运动是随机游走的极限，它的增量是高斯向量。

## 进一步阅读

Rick Durrett（2019）证明了林德伯格-费勒定理、Berry-Esseen 定理以及收敛到稳定分布的结果，并给出许多例子[@durrett2019，第3.4节和第3.8节]。Patrick Billingsley（1995）给出了林德伯格定理、李雅普诺夫定理以及多元版本[@billingsley1995，第27节和第29节]。William Feller 的第二卷证明了平滑不等式和不同分布项的 Berry-Esseen 界，并深入讨论了稳定分布和无穷可分分布[@feller1971]。

## 兰兰

Mathlib 在文件 `CentralLimitTheorem.lean` 中证明了：同分布的独立实值变量满足中心极限定理，极限如 `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum`。@exr:lind-lean 用到了这个结果。用特征函数的步骤是 `charFun_inv_sqrt_mul_sum`。高斯向量是 `EuclideanSpace ℝ ι` 上的 `ProbabilityTheory.multivariateGaussian μ S`，当 `S` 半正定时，其特征函数是 `charFun_multivariateGaussian`。类 `IsGaussian` 要求每个连续线性泛函服从正态分布，如 @prop:lind-gaussian-linear 的第3部分所述。克拉默-沃尔德方法就是 `tendstoInDistribution_iff_tendstoInDistribution_inner`。帕累托分布和柯西分布分别是 `paretoMeasure` 和 `cauchyMeasure`。在 Mathlib 中没有找到林德伯格条件、Berry-Esseen 定理和稳定分布。
