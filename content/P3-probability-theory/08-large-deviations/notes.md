---
title: 补充阅读
---

## 历史

菲利普·伦德伯格在其1903年的论文中提出了泊松索赔的保险公司模型[@lundberg1903]，后来又得到@prop:ldev-lundberg的指数界。哈拉尔德·克拉默多年研究同一问题。1938年，他证明了如今以他命名的关于样本均值的定理，使用了倾斜分布律（后来称为共轭分布）[@cramer1938]。他的目的是修正远尾部的正态近似，精算师需要这种修正。

赫尔曼·切尔诺夫于1952年给出了两个假设检验之间的界$e^{-nI(x)}$，并发现了最优检验的指数@eq:ldev-chernoff-information [@chernoff1952]。瓦西里·霍夫丁于1963年对有界项证明了他的不等式 [@hoeffding1963]。伊万·萨诺夫于1957年证明了关于经验分布律的定理 [@sanov1957]。S. R. S. 瓦拉丹于1966年给出了大偏差原理的一般定义，并给出了以他命名的积分渐近式$\int e^{nF} \, d\nu_n$ [@varadhan1966]。

## 后续内容

第10章用鞅再次证明伦德伯格不等式，并给出增量有界的鞅的指数界，推广了霍夫丁不等式。第13章介绍布朗运动。施尔德尔给出的大偏差原理描述布朗运动路径的"代价最小"路径，同样的思想支配着随机动力系统的小噪声极限。在统计物理中，@thm:ldev-contraction和@exr:ldev-gibbs-die解释了为何大系统在平衡时服从吉布斯定律。信息论卷P5用类型方法进行编码和检验。

## 进一步阅读

Rick Durrett（2019）给出了克拉默定理的一个简短证明[@durrett2019，第2.7节]。Amir Dembo与Ofer Zeitouni（1998）是大偏差的标准著作。它证明克拉默定理时不对$\Lambda$作任何条件，证明了波兰空间上的萨诺夫定理、收缩原理和瓦拉丹引理，并给出许多应用[@dembozeitouni1998]。William Feller的第二卷讨论了破产问题，以及$\psi(u)$的精确公式背后的更新方程[@feller1971]。

## 兰兰

Mathlib 在文件 `Moments/Basic.lean` 中定义了矩生成函数 `ProbabilityTheory.mgf` 和累积量生成函数 `ProbabilityTheory.cgf`。切尔诺夫界是 `measure_ge_le_exp_mul_mgf`，其变体是 `measure_ge_le_exp_cgf`，独立和的规则是 `iIndepFun.mgf_sum`；@exr:ldev-lean 将它们组合起来。倾斜测度是 `MeasureTheory.Measure.tilted`。文件 `Moments/Tilted.lean` 证明了倾斜分布律的均值是累积量生成函数的导数（`integral_tilted_mul_self`），其方差是二阶导数（`variance_tilted_mul`），如 @prop:ldev-tilted-mean 的第一部分所示。相对熵是 `InformationTheory.klDiv`。在 Mathlib 中未找到 $\Lambda$ 的勒让德变换、克拉默定理和萨诺夫定理。
