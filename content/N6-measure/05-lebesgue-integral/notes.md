---
title: 补充阅读
---

## 历史

亨利·勒贝格在他的1902年论文中定义了他的积分 [@lebesgue1902]。对于有界可测函数，他把值域分成小区间，用每个小区间乘以它的原像的测度，再让分割变细，如@exr:lint-lebesgue-1904所示。他1904年的讲座 [@lebesgue1904] 向更广的读者介绍了这一理论，并把它与柯西积分和黎曼积分作了比较。后来的书把@def:lint-nonnegative类简单函数积分的上确界作为通常的定义。

通向同一积分的还有其他途径。珀西·丹尼尔（Percy Daniell）在1918年从简单函数空间上的一个线性映射出发，只假设一个连续性条件，并把它@daniell1918推广，见@exr:lint-daniell-1918。弗里杰什·里斯（Frigyes Riesz）在1920年不需要测度论，从阶梯函数构造了积分@riesz1920。N3 沿用他的路线，@thm:lint-riemann表明这两个积分一致。@hawkins1970讲述了这些思想的来龙去脉，以及引出它们的傅里叶级数问题与原函数问题。

柯尔莫哥洛夫在1933年把概率论建立在测度论之上时@kolmogorov1933，期望就成了本章的积分，正如上面“链接”部分所述。

## 接下来讲什么

第六章把@thm:lint-simple-increasing变成单调收敛定理，并证明Fatou引理和控制收敛定理。它还说明$A \mapsto \int_A f \, d\mu$是一个测度。第七章证明层饼公式，用它根据分布函数算出$\int |f| \, d\mu$。第八章把可积函数组成赋范空间$L^1$，其中几乎处处相等的函数视为同一个元素，正如@prop:lint-zero-ae所说。N1第10章的黎曼积分和N1第12章的反常积分，分别是@thm:lint-riemann和@thm:lint-improper的特例；N3第13章则从阶梯函数出发得到同一个积分。

## 其他书籍

@folland1999第2章像这里一样，把积分定义为简单函数的上确界，但先证明单调收敛，再证明可加性。@steinshakarchi2005第2章分四个阶段构建积分：简单函数、在有限测度集上有界的函数、非负函数、可积函数。@tao2011第1.3节比较了简单积分、下积分和上积分。@billingsley1995把期望看作对概率测度的积分。

在Mathlib中，简单函数的积分是`MeasureTheory.SimpleFunc.lintegral`，取值于$[0, \infty]$的函数的积分是`MeasureTheory.lintegral`，记作`∫⁻ x, f x ∂μ`。可积函数满足`MeasureTheory.Integrable`，其积分是`MeasureTheory.integral`。可加性和线性分别由`MeasureTheory.lintegral_add_left`、`MeasureTheory.integral_add`和`MeasureTheory.integral_smul`给出。马尔科夫不等式是`MeasureTheory.mul_meas_ge_le_lintegral`，由`MeasureTheory.ae_lt_top`可得@prop:lint-finite-ae。Mathlib没有@thm:lint-riemann的直接形式。结果`MeasureTheory.IntegrableOn.hasBoxIntegral`是反方向的：盒上勒贝格可积函数的麦克沙恩型盒积分与勒贝格积分值相同@mathlib2026。
