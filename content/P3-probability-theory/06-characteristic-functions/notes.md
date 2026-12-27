---
title: 补充阅读
---

## 历史

皮埃尔-西蒙·拉普拉斯在其1812年的概率分析理论中，用$e^{itX}$的均值把许多误差之和的分布近似为正态分布[@laplace1812]。亚历山大·李雅普诺夫于1901年用特征函数证明了独立项的中心极限定理，其中各项具有$2 + \delta$阶矩[@lyapunov1901]。他的证明是针对一般分布的第一个完整证明。

保罗·莱维在其1925年的著作中把特征函数变成了一种通用工具[@levy1925]。该书包含@thm:chf-inversion中的反演公式和连续性定理的一种早期形式。萨洛蒙·博赫纳于1932年把特征函数描述为连续的正定函数[@bochner1932]。哈拉尔德·克拉默和赫尔曼·沃尔德于1936年把$\mathbb{R}^d$上的分布归结为直线上的分布[@cramerwold1936]。乔治·波利亚于1949年给出了他的简单充分条件@exr:chf-polya-general[@polya1949]。

## 后续内容

第7章证明不同分布的独立项的林德伯格中心极限定理，给出@cor:chf-second-order中的界，并借助特征函数$e^{i \langle t, m \rangle - \langle t, C t \rangle / 2}$研究高斯向量。这一章还证明 Berry-Esseen 界，它需要特征函数的一个平滑不等式。N8 中的傅里叶变换就是密度的特征函数，只差$t$的符号和一个因子$2\pi$，而@prop:chf-density是它的反演定理。N5 卷讨论复变量的指数函数，本章只需要它在虚轴上的取值。

## 进一步阅读

Rick Durrett（2019）给出了反演公式、连续性定理和Pólya准则，并附有许多习题[@durrett2019，第3.3节]。Patrick Billingsley（1995）以相同的尾部界限证明了相同的结果[@billingsley1995，第26节]。William Feller的第二卷证明了Bochner定理，并讨论了稳定分布和无穷可分分布[@feller1971]。

## 兰兰

在 Mathlib 中，`MeasureTheory.charFun μ t`是$\int e^{i \langle x, t \rangle} \, d\mu(x)$，其中$\mu$是实内积空间上的测度，而`charFun_apply_real`把它写成$\mathbb{R}$。基本事实有`charFun_zero`、`charFun_neg`和`norm_charFun_le_one`，@exr:chf-lean用到了它们。唯一性定理@thm:chf-uniqueness即`Measure.ext_of_charFun`。和的结论有`IndepFun.charFun_map_add_eq_mul`和`charFun_conv`，正态分布的结论有`charFun_gaussianReal`。

莱维连续性定理是文件`LevyConvergence.lean`中的`MeasureTheory.ProbabilityMeasure.tendsto_iff_tendsto_charFun`，其紧性步骤是`isTightMeasureSet_of_tendsto_charFun`。中心极限定理是`ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum_sub`，Cramér-Wold 方法是`CramerWold.lean`中的`tendstoInDistribution_iff_tendstoInDistribution_inner`。Mathlib 中没有找到 Bochner 定理和 Pólya 准则。
