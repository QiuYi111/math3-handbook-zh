---
title: 补充阅读
---

## 历史

Lebesgue1904年的讲义[@lebesgue1904]已对具有共同界的函数序列在积分号下取极限。这是新积分相对于黎曼积分的最早收获之一。Beppo Levi在1906年证明了非负函数项级数可以逐项积分[@levi1906]，这正是@prop:mct-series，也就是单调收敛定理。同年，Pierre Fatou在其关于三角级数与幂级数的论文中证明了@thm:mct-fatou不等式[@fatou1906]。

朱塞佩·维塔利于1907年提出：当级数的项无界时，何时可以逐项积分@vitali1907？他的答案是一个条件：积分的绝对连续性是一致的。结合$\int |f|$的有界性，@exr:mct-ui-equivalent表明，在有限测度空间上，这就是一致可积性，并给出@thm:mct-vitali的收敛结果。

埃米尔·博雷尔于1909年证明了现在以他名字命名的第一个引理，适用于独立事件@borel1909，弗朗西斯科·保罗·坎蒂利于1917年证明了该引理，无需独立性条件@cantelli1917。

## 后续章节如何使用这些定理

第七章利用单调收敛定理证明托内利定理，该定理可以在乘积空间上以任意顺序对函数$f \ge 0$积分。第八章运用这三个定理研究空间$L^p$。第九章证明：在适当条件下，凡是不给$\mu$的零测集赋予质量的测度，都是具有密度$g \cdot \mu$的测度，如@prop:mct-density-measure所示。

## 其他教材

[@folland1999] 以与本章相同的顺序证明了这三个定理。[@steinshakarchi2005] 第2章在$\mathbb{R}^d$上对勒贝格测度证明了它们。[@tao2011] 第1.4和1.5节对抽象测度空间证明了它们，并讨论了一致可积性。[@billingsley1995] 从概率的角度阐述了这些定理。

在 Mathlib 中，函数$f \ge 0$的积分是`MeasureTheory.lintegral`，单调收敛定理是`MeasureTheory.lintegral_iSup`。Fatou 引理是`MeasureTheory.lintegral_liminf_le`，控制收敛定理是`MeasureTheory.tendsto_integral_of_dominated_convergence`。逐项积分是`MeasureTheory.lintegral_tsum`。按@def:mct-uniformly-integrable意义下的一致可积性是`MeasureTheory.UniformIntegrable`，条件为$p = 1$。Vitali 定理是`MeasureTheory.tendsto_Lp_finite_of_tendsto_ae`，它假设极限可积；具有密度的测度是`MeasureTheory.Measure.withDensity`[@mathlib2026]。
