---
title: 补充阅读
---

## 历史背景

“一个量在另一个量的每个取值下的均值”这一概念来源于数据。1886年，弗朗西斯·高尔顿比较了928名成年子女与各自父母的身高[@galton1886]。他把发现的现象称为“向平庸回归”。

以概率为0的事件为条件曾长期带来麻烦。埃米尔·博雷尔在1909年的教科书中讨论了球面上的点[@borel1909elements]。安德烈·柯尔莫哥洛夫于1933年借助拉东-尼科迪姆定理给出了@sec:ce-general的一般定义[@kolmogorov1933]。约瑟夫·杜布在1953年关于随机过程的书中，把给定σ-代数的条件期望作为主要工具，并由此建立了鞅论[@doob1953]。

亚伯拉罕·瓦尔德于1944年证明了在随机时间停止的求和的恒等式@thm:wald-identity[@wald1944]。他在序贯分析中用到它：检验一次取一个观测，当证据足够充分时停止。

## 后续内容

第9章以项数为条件，求随机和的生成函数。第12章建立马尔可夫链，如机器人例子中的首步分析，可求其命中概率和平均命中时间。在统计学中，最佳预测给出最小二乘回归，而硬币例子中的后验均值是一种贝叶斯估计。P3研究给定σ-代数的条件期望、鞅以及可选停止定理，其中最包含@exr:ce-wald-proof。

## 进一步阅读

约瑟夫·布利茨斯坦与杰西卡·黄（2019）给出了许多关于条件化的例子，以及许多关于塔法则的例子；他们把塔法则称为亚当定律，把@thm:total-variance称为伊芙定律@blitzstein2019。杰弗里·格里梅特与戴维·斯蒂扎克（2020）在第3.7节和第4.6节讨论了这一主题[@grimmett2020]。威廉·费勒（1968）在许多关于游戏和等待时间的问题中使用了条件化和第一步分析法[@feller1968]。查尔斯·格林斯特德与劳丽·斯内尔（1997）给出了条件分布的模拟@grinstead1997。帕特里克·比灵斯利（1995）证明了条件期望的存在性，并在第33节讨论了博雷尔与柯尔莫哥洛夫悖论[@billingsley1995]。

## 兰兰

在 Mathlib 中，给定一个 σ-代数的条件期望`m`是`MeasureTheory.condExp`，记作`P[Y | m]`；它是一个关于`m`可测的函数，按@thm:conditional-expectation-exists中的方式定义，仅在零测集上相差。随机变量`X`的 σ-代数是`MeasurableSpace.comap X`，因此$\mathbb{E}[Y \mid X]$是`P[Y | MeasurableSpace.comap X inferInstance]`。塔法则为`MeasureTheory.integral_condExp`，用于@exr:ce-lean-tower，其对两个 σ-代数的形式为`MeasureTheory.condExp_condExp_of_le`。@prop:independent-conditioning是`MeasureTheory.condExp_indep_eq`。条件方差是`ProbabilityTheory.condVar`。给定$X$时，$Y$的条件分布是核`ProbabilityTheory.condDistrib`。当`Y`不可积时，`P[Y | m]`按约定为 0，因此 Lean 的表述需要`Integrable Y P`，而书中说“如果$Y$有期望”。
