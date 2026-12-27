---
title: 补充阅读
---

## 历史

勒贝格1902年的论文[@lebesgue1902]证明：矩形上的有界可测函数，其二重积分等于两个累次积分。

吉多·富比尼于1907年将其推广到所有可积函数，见一篇仅七页的短文[@fubini1907]。莱奥尼达·托内利于1909年证明：若函数$f \ge 0$，无需检验可积性[@tonelli1909]。他的论文讨论分部积分，这一做法在两个测度的情况下是@exr:fub-parts。

瓦茨瓦夫·谢尔平斯基于1920年构造了他的集合@sec:fub-counterexamples[@sierpinski1920]。在连续统假设下，它表明：截面可测且累次积分有限，并不能保证集合在平面上可测。去掉连续统假设后，通常的集合论公理无法判定这样的集合是否存在。

埃米尔·博雷尔于1909年证明：几乎每个数都是正规数[@borel1909]，由此开创了无限次独立试验序列的研究。@thm:fub-binary-digits的数字给出了在$[0, 1)$上以勒贝格测度为模型的这类试验。柯尔莫哥洛夫的1933年著作[@kolmogorov1933]从有限维分布出发，在无限序列空间上构建了概率。纳斯鲁拉·埃特马迪于1981年给出了@thm:fub-strong-law的简短证明[@etemadi1981]，证明只需两两独立，Mathlib也采用这一证明。

## 后续内容

第八章把@prop:fub-convolution-l1推广为杨不等式$\|f * g\|_p \le \|f\|_1 \|g\|_p$，并用卷积平滑函数。第十一章在$\mathbb{R}^n$中做变量替换，给出$\int e^{-x^2} \, dx = \sqrt\pi$的极坐标证明，并求出独立随机变量之和的密度是一个卷积。概率方面，P3一般性地讨论独立性和强大数定律。

## 其他书籍

[@folland1999，第2章]通过单调类证明富比尼定理和托内利定理。[@steinshakarchi2005，第2章]只在$\mathbb{R}^n$上使用勒贝格测度。[@tao2011，第1.7节]从@exr:fub-rectangle-algebra构成的代数上的预测度出发构造乘积测度。[@billingsley1995，第18、20节]证明定理以供概率论使用，并像@prop:fub-independent-sequences那样构造独立序列。

在Mathlib中，乘积测度是`MeasureTheory.Measure.prod`，`MeasureTheory.Measure.prod_apply`和`MeasureTheory.Measure.prod_apply_symm`是@eq:fub-cavalieri的两边[@mathlib2026]。托内利定理是`MeasureTheory.lintegral_prod`和`MeasureTheory.lintegral_lintegral_swap`，富比尼定理是`MeasureTheory.integral_prod`和`MeasureTheory.integral_integral_swap`。Mathlib要求测度是s-有限的，这一类包含σ-有限测度。分层公式是`MeasureTheory.lintegral_eq_lintegral_meas_lt`，卷积是`MeasureTheory.convolution`，强大数定律是`ProbabilityTheory.strong_law_ae`，概率测度的无穷乘积是`MeasureTheory.Measure.infinitePi`。
