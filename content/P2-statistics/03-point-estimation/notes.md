---
title: 补充阅读
---

## 历史

1894年，卡尔·皮尔逊在一篇关于将频率曲线分解为两个正态成分的论文中引入了矩法[@pearson1894]。他的数据是那不勒斯湾的螃蟹测量值。他匹配了五个矩，把问题化为一个九次方程，得到两个可行解，并用第六矩在两者之间做出选择。阿梅德洛、法盖尔和施特姆菲尔德重新审视了这一计算[@amendola2016]。

1922年，费歇尔在一篇关于理论统计基础的长文中提出了本章的用语[@fisher1922]。他提出了三个估计的标准：一致性、有效性与充分性。他的“一致性”与我们的定义不同（@pit:pest-fisher-consistency）。

1945年，C. R. Rao 在一篇论文中提出了 Rao-Blackwell 定理，1947年 David Blackwell 也在一篇论文中提出了该定理 [@rao2008; @blackwell1947]。1950年，Erich Lehmann 和 Henry Scheffé 引入了完备统计量，证明了以他们名字命名的定理，并将早期的结果称为 Rao-Blackwell 定理 [@lehmann1950; @rao2008]。

序列号问题有一个广为人知的用途。第二次世界大战期间，理查德·鲁格尔斯、亨利·布罗迪及其伦敦同事利用缴获物品上的序列号，估算了德国生产的轮胎、坦克及其他装备的数量[@ruggles1947]。战后，这些估计与德国的记录进行了比较，结果比传统情报的估计更准确[@simon2023]。

## 它在本教材中的位置

第4章建立第二个通用方法——最大似然，并给出无偏估计量方差的下界，即克拉默-拉奥界。第5章把估计量及其标准误转化为置信区间。第7章介绍贝叶斯估计量，第9章通过重抽样来估计偏差和方差。P7一般性地讨论充分性、完备性、容许性与极小极大估计量。P15和机器学习则关注@thm:pest-bias-variance的偏差与方差之间的权衡：正则化会接受一定的偏差，以减小方差。

## 延伸阅读

莱曼和卡塞拉（1998）是点估计的标准参考书[@lehmann1998]。瓦瑟曼（2004）用几个短节涵盖了本章内容[@wasserman2004]。布利茨坦和黄（2019）提供了许多关于偏差和均方误差的练习题[@blitzstein2019]，格里姆特和斯蒂扎克（2020）则阐述了这些内容背后的概率原理[@grimmett2020]。

## 兰兰

Mathlib 包含第一批定理所需的组成部分，但没有充分性。@thm:pest-bias-variance可由将`ProbabilityTheory.variance_eq_sub`应用于$T - g(\theta)$，并结合`ProbabilityTheory.variance_sub_const`得到。@thm:pest-rao-blackwell依赖于全方差定律，即`ProbabilityTheory.integral_condVar_add_variance_condExp`，其中σ-代数为$T$。均方误差是在平方损失和$\theta$处的点质量下，`Mathlib/Probability/Decision/Risk/Defs.lean`的风险`ProbabilityTheory.avgRisk`；同一文件定义了`bayesRisk`和`minimaxRisk`。@def:pest-estimator、@thm:pest-factorization、@thm:pest-lehmann-scheffe和@def:pest-exponential-family尚未包含在 Mathlib 中，模块`Math3/P2/Ch03PointEstimation.lean`将陈述这些内容。
