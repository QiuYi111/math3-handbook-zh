---
title: 补充阅读
---

## 历史背景

皮埃尔-西蒙·拉普拉斯计算了偏差未知的硬币在连续出现正面后再出现正面的概率，并在 1814 年的论文中提出了后继法则 $\frac{S_n + 1}{n + 2}$@prop:cexp-random-bias[@laplace1814]。在他看来，抛掷前偏差服从均匀分布，而抛掷使这个分布变成第 4 部分的贝塔分布。

奥托·尼科迪姆在 1930 年将拉东关于测度密度的定理推广到抽象测度空间 [@nikodym1930]。安德雷·柯尔莫哥洛夫在 1933 年的《概率论基本概念》第五章中使用了这个定理，来定义给定函数值的条件概率和条件期望 [@kolmogorov1933]。他在同一章中解释了博雷尔关于球面的悖论：概率为零的条件，只有作为一族条件中的一个才有意义。

约瑟夫·多布在 1953 年的著作中把给定 σ-代数的条件期望作为核心工具，并在书中证明了实值变量条件分布的存在性 [@doob1953]。第 10 章的鞅也出自这本书。鲁道夫·卡尔曼于 1960 年发表了@prop:cexp-kalman中的滤波器，用于带高斯噪声的线性系统 [@kalman1960]。它在十年内引导了阿波罗飞船，如今仍在大多数导航系统中运行。

## 本章内容去向

第 10 章将鞅定义为满足 $\mathbb{E}[M_{n+1} \mid \mathcal{F}_n] = M_n$ 的序列 $(M_n)$，开篇例子中的二进制平均值是第一个例子。第 11 章的收敛定理表明，开篇表格中的误差对每个 $X \in L^2$ 都趋于 $0$，而不只是对这个特定情况。第 12 章把 @def:cexp-kernel 作为转移律，并把 @sec:cexp-conditional-independence 的条件独立性作为整个未来的马尔可夫性。贝叶斯统计研究的是给定数据时参数的正则条件分布，如 @prop:cexp-random-bias 第 4 部分所述。卡尔曼滤波通过线性化和粒子方法推广到非线性模型。

## 延伸阅读

大卫·威廉姆斯（1991）从$L^2$中的投影出发构造条件期望，和@sec:cexp-projection一样，并仔细解释每一步 [@williams1991，第 9 章]。里克·杜雷特（2019）简明地给出了性质与正则条件分布 [@durrett2019，第 4.1 节]。帕特里克·比灵斯利（1995）先讲条件概率，再讲条件期望，并给出了许多对零概率事件条件化时出现悖论的例子 [@billingsley1995，第 33 和 34 节]。

## 兰兰

Mathlib 用 `μ[X | m]` 表示 `MeasureTheory.condExp m μ X`，即给定 σ-代数 `m` 的条件期望。@thm:cexp-l2-projection 在 $L^2$ 中的投影是 `MeasureTheory.condExpL2`。塔法则为 `MeasureTheory.condExp_condExp_of_le`，已知量可提出为 `MeasureTheory.condExp_mul_of_stronglyMeasurable_left`，条件 Jensen 不等式为 `ConvexOn.map_condExp_le`。关于与 @prop:cexp-independent 独立的 σ-代数的规则为 `MeasureTheory.condExp_indep_eq`，@exr:cexp-lean-independent 用到了它。@def:cexp-conditional-independence 的条件独立性为 `ProbabilityTheory.CondIndep`。核是 `ProbabilityTheory.Kernel`，概率核的类为 `ProbabilityTheory.IsMarkovKernel`。@def:cexp-regular 的正则条件分布为 `ProbabilityTheory.condDistrib`，`ProbabilityTheory.compProd_map_condDistrib` 是 @thm:cexp-disintegration 的联合分布分解。
