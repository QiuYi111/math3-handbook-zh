---
title: 补充阅读
---

## 历史

Henri Lebesgue 在1902年的学位论文和1904年的讲座中建立了他的积分理论[@lebesgue1904]，并证明了有界序列的控制收敛定理。Beppo Levi 于1906年证明了非负函数级数的单调收敛定理[@levi1906]，Pierre Fatou 在同一年提出了他的引理。Giuseppe Vitali 于1907年发现了使积分的极限等于极限函数的积分的一致绝对连续性条件。Charles de la Vallée Poussin 于1915年用函数$G$给出了这一条件的形式[@vallee1915]。

Aleksandr Lyapunov 于1901年证明了@prop:pexp-lyapunov不等式，作为其中心极限定理证明中的一步[@lyapunov1901]。Kolmogorov 于1933年把期望定义为关于概率的勒贝格积分[@kolmogorov1933]，从此，测度论中的收敛定理就成了概率论中的定理。Henry Scheffé 于1947年发表了他的引理[@scheffe1947]。用密度改变概率就是 Radon-Nikodym 定理（1913年和1930年）。指数倾斜可追溯到 Esscher（1932年）和 Cramér（1938年）。

## 后续去向

第3章利用乘积空间上的变量替换公式，证明独立随机变量乘积的期望等于各期望的乘积。第4章在均值有限的条件下证明了强大数定律，而样本均值的一致可积性来自@exr:pexp-ui-sums，它把强大数定律转化为$L^1$中的收敛。第5章研究依分布收敛，第7章在 Lindeberg 条件下证明中心极限定理，Lindeberg 条件是平方的一致可积性条件。第8章用指数倾斜证明 Cramér 定理。第9章用 Radon-Nikodym 定理定义条件期望，第10章和第11章用一致可积性判断：鞅何时在$L^1$中收敛，以及可选停止何时保持均值不变。

## 进一步阅读

Rick Durrett（2019）在其第1章中讲解了积分、不等式和收敛定理，一致可积性则见第4.6节“鞅”[@durrett2019，第1章和第4.6节]。David Williams（1991）有一章简短清晰地讲一致可积性，并从有界情形出发证明了 Vitali 定理[@williams1991，第13章]。Patrick Billingsley（1995）讲解了积分、各种收敛方式和 Scheffé 引理，并配有许多例题[@billingsley1995，第15至21节]。

## 兰兰

在 Mathlib 中，`X : Ω → ℝ`在`P : Measure Ω`下的期望是 Bochner 积分`∫ ω, X ω ∂P`，概率记法写作`P[X]`。@thm:pexp-change-variables的变量替换公式是`MeasureTheory.integral_map`，用于@exr:pexp-lean。马尔可夫不等式是`MeasureTheory.mul_meas_ge_le_integral_of_nonneg`，Hölder 不等式是`integral_mul_le_Lp_mul_Lq_of_nonneg`，Jensen 不等式是`ConvexOn.map_integral_le`。尾部公式是`MeasureTheory.Integrable.integral_eq_integral_meas_lt`，下积分的版本是`MeasureTheory.lintegral_eq_lintegral_meas_lt`。

收敛定理中，单调收敛是`MeasureTheory.lintegral_iSup`，Fatou 引理是`MeasureTheory.lintegral_liminf_le`，控制收敛是`MeasureTheory.tendsto_integral_of_dominated_convergence`。一致可积性是`MeasureTheory.UniformIntegrable`，这个结构集成了可测性、$L^p$中的界和`MeasureTheory.UnifIntegrable`（即@prop:pexp-ui-forms的第二种形式）。Vitali 定理是`MeasureTheory.tendstoInMeasure_iff_tendsto_Lp_finite`，而`MeasureTheory.tendsto_Lp_finite_of_tendstoInMeasure`是在@thm:pexp-vitali中证明的方向。依概率收敛是`MeasureTheory.TendstoInMeasure`，而`MeasureTheory.TendstoInMeasure.exists_seq_tendsto_ae`是@prop:pexp-subsequence。改变概率是`MeasureTheory.Measure.withDensity`，而`integral_withDensity_eq_integral_smul`是@prop:pexp-change-law的第1部分。
