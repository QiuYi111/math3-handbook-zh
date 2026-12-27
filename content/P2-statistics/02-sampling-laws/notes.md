---
title: 补充阅读
---

## 历史

样本方差的卡方分布比它的名字更早出现。1876年，大地测量学家Friedrich Robert Helmert用@def:sdist-helmert-matrix中的正交变量替换，求出了正态误差的平方偏差之和的分布[@helmert1876]。1900年，Karl Pearson在拟合优度检验中遇到了同一个分布，并把该统计量记作$\chi^2$，这个分布的得名也来自他的符号[@pearson1900]。

William Sealy Gosset在吉尼斯公司工作，以笔名“Student”发表论文[@hanley2008]。他1908年的论文推导了学生化均值的分布，但没有给出完整证明，而是从卡片中抽取750组大小为4的样本，用模拟来验证[@student1908]。1912年，Fisher用本章的几何方法把完整证明寄给了他，并在1915年发表[@fisher1915]；@exr:sdist-fisher-geometry沿用了这一证明。字母$t$出现在20世纪20年代初，Fisher 1925年的著作推广了它的数值表[@miller2026s; @fisher1925]。Fisher曾用$z = \frac12 \ln F$处理两个方差之比。1934年，George Snedecor把两个方差的比值本身列成表，并为了纪念Fisher，把它命名为$F$，尽管Fisher本人并不喜欢这个字母[@snedecor1934; @miller2026f]。@thm:sdist-normal-sample的逆命题由Eugene Lukacs于1942年提出[@lukacs1942]。

Evgeny Slutsky于1925年在一篇讨论随机序列极限的长文中证明了他的定理[@slutsky1925]。Jay Ver Hoef把delta方法追溯到Robert Dorfman 1938年的一篇短文[@verhoef2012]。

## 本章在后续章节中的应用

P2的其余部分都建立在本章之上。第五章把学生化均值和$\frac{(n - 1)S^2}{\sigma^2}$变成置信区间，第六章用它们做检验。第十至第十二章把@thm:sdist-projection-chi-squared用于线性模型的残差，残差的平方和等于$\sigma^2$乘以一个$\chi^2(n - p)$变量。方差分析中的$F$统计量是两个独立卡方变量之比。第十二章的科克伦定理把$\lVert \mathbf{Z} \rVert^2$一次分解成许多相互独立的部分。

P7《数理统计》把delta方法推广到多维，并证明了分位数的渐近分布。P18《无分布推断》用置换和秩的方法代替本章的分布结论。

## 延伸阅读

乔瑟夫·布利茨斯坦与杰西卡·韩（2019）以大量实例介绍了多元正态分布、卡方分布、$t$和$F$分布[@blitzstein2019]。阿德·范德瓦特（1998）全面阐述了斯卢茨基引理、delta方法以及分位数的渐近定律[@vandervaart1998]。DLMF第8章列出了不完全伽马函数和不完全贝塔函数的性质[@olver2026]，《数值 recipes》解释了@sec:sdist-chi-squared和@sec:sdist-f的级数展开及连分数表示[@press2007]。

## 兰

$\mathbb{R}^p$ 上的正态分布记为 `ProbabilityTheory.multivariateGaussian`，其定义如 @def:sdist-mvn 所述：标准高斯分布 `ProbabilityTheory.stdGaussian` 在 $\mathbf{x} \mapsto \boldsymbol\mu + \Sigma^{1/2}\mathbf{x}$ 下的像。`ProbabilityTheory.stdGaussian_eq_map_pi_orthonormalBasis` 表明，标准高斯分布在任意一组正交归一基下的坐标都相互独立，这就是 @prop:sdist-orthogonal-invariance。Slutsky 定理记为 `MeasureTheory.TendstoInDistribution.prodMk_of_tendstoInMeasure_const`，针对数对 $(X_n, Y_n)$，其中 `MeasureTheory.TendstoInDistribution.continuous_comp_prodMk_of_tendstoInMeasure_const` 是数对的一个连续函数。Mathlib 中有伽马分布 `ProbabilityTheory.gammaMeasure`，但没有卡方分布、$t$ 或 $F$，因此 @def:sdist-t、@def:sdist-f、@thm:sdist-projection-chi-squared 和 @thm:sdist-normal-sample 是新增内容。
