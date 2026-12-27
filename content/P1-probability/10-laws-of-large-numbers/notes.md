---
title: 补充阅读
---

## 历史

雅各布·伯努利花了大约二十年时间研究一个定理：在许多独立试验中，事件发生的频率接近它的概率。该定理在伯努利去世后的 1713 年发表，见他的书《猜度术》第四部分[@bernoulli1713]。伯努利不满足于极限：他计算了要以给定的把握让频率落入给定区间需要多少次试验，而他得到的次数比实际需要的大得多。切比雪夫在 1867 年用第 4 章的不等式，证明了方差有界的独立变量的弱大数定律[@chebyshev1867]。亚历山大·辛钦在 1929 年去掉了方差条件：均值有限就够了[@khinchin1929]。

强大数定律始于埃米尔·博雷尔。1909 年，他证明了：随机数的二进制数字中 1 的频率几乎必然趋于$\frac12$，并且几乎所有数都是正规数[@borel1909]。弗朗切斯科·坎泰利在 1917 年证明了四阶矩存在时的强大数定律，与@thm:strong-law-fourth-moment接近[@cantelli1917]。安德烈·柯尔莫哥洛夫在 1930 年证明了只需均值有限的强大数定律，并把它写进 1933 年的书[@kolmogorov1933]。纳斯鲁拉·艾特马迪在 1981 年找到了一个只需两两独立性的简短证明[@etemadi1981]。

赛尔盖·伯恩斯坦于1912年在一篇两页的论文中给出了魏尔斯特拉斯定理的证明 [@bernstein1912]。指数界是后来才出现的。赫尔曼·切尔诺夫于1952年研究了和的尾部的精确指数衰减率，用于统计检验的比较 [@chernoff1952]。界 @thm:chernoff-bound 在他之前就已经为人所知，因此习惯上以他的名字命名。瓦西里·霍夫丁于1963年证明了适用于有界的随机变量的不等式 [@hoeffding1963]。蒙特卡洛方法由尼古拉斯·梅特罗波利斯和斯坦尼斯拉夫·乌拉姆提出，并在洛斯阿拉莫斯使用该方法，他们1949年的论文首次公开描述了该方法 [@metropolis1949]。

## 它去了哪里

第11章探讨了$\overline{X}_n$在尺度$\frac{\sigma}{\sqrt n}$上与$\mu$之间的距离，并得出正态分布规律：中心极限定理。它还给出了蒙特卡洛方法的误差区间，其长度短于霍夫丁的误差区间，但仅在极限情况下成立。第12章证明了马尔可夫链的大数定律，其中变量相互依赖：系统处于某一状态的时间比例趋于其平稳概率。第13章使用计算机生成的随机数进行蒙特卡洛模拟。

N6号分析课程证明了@thm:strong-law在均值有限的情况下成立，并表明三种收敛方式是测度论中函数收敛方式的三种形式。统计学利用大数定律证明估计量收敛到真实值，学习理论则使用霍夫丁不等式来限制分类器在新数据上的误差。

## 进一步阅读

威廉·费勒（1968）讨论了弱大数定律、伯努利试验以及赌徒的谬误，并提供了许多例子 [@feller1968]。格雷戈里·格里姆特和戴维·斯蒂扎克（2020）完整地阐述了收敛方式和强大数定律，并给出了通过截断法证明的证明 [@grimmett2020]。帕特里克·比灵斯利（1995）在其第一章节证明了博雷尔的正常数定理，之后又证明了具有有限均值时的强大数定律 [@billingsley1995]。乔瑟夫·布利茨斯坦和杰西卡·韩（2019）给出了不等式和定律，并结合模拟进行了说明 [@blitzstein2019]。查尔斯·格里宁斯和劳里·斯内尔（1997）通过读者可以运行的程序来讲解大数定律 [@grinstead1997]。霍夫丁1963年的论文简短且易读 [@hoeffding1963]。

## 兰兰

在 Mathlib 中，以概率收敛为`MeasureTheory.TendstoInMeasure`，而`MeasureTheory.tendstoInMeasure_of_tendsto_ae`是@prop:as-implies-probability。分布收敛为`MeasureTheory.TendstoInDistribution`。强定律是`ProbabilityTheory.strong_law_ae`，适用于取值于赋范空间的变量，而对于实值变量，强定律是`ProbabilityTheory.strong_law_ae_real`，两者均具有两两独立性及`ProbabilityTheory.IdentDistrib`。`ProbabilityTheory.strong_law_Lp`给出了$L^p$中均值的收敛性。Mathlib 没有名为“弱定律”的定理。它可由强定律结合`MeasureTheory.tendstoInMeasure_of_tendsto_ae`推出，或由切比雪夫不等式`ProbabilityTheory.meas_ge_le_variance_div_sq`结合`ProbabilityTheory.IndepFun.variance_sum`推出。切尔诺夫界为`ProbabilityTheory.measure_ge_le_exp_mul_mgf`，其以累积生成函数形式表示为`ProbabilityTheory.measure_ge_le_exp_cgf`。霍夫丁不等式通过子高斯变量得出：`ProbabilityTheory.HasSubgaussianMGF`说明矩生成函数不超过正态变量的矩生成函数，而`ProbabilityTheory.HasSubgaussianMGF.measure_sum_ge_le_of_iIndepFun`则对独立此类变量之和的尾部进行界定。
