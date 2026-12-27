---
title: 统计模型、充分性与指数族
---

探测器在十秒内计数一个弱放射源发出的粒子。我们是否必须保留这十个计数？如果这些计数服从未知速率的泊松分布，那么它们的总和就足够了。仅凭总和，而不依赖速率，计算机可以生成十个新的计数，这些新计数与原来的计数具有相同的分布规律。@fig:smod-ten-counts展示了三个这样的数据组。

::: figure fig:smod-ten-counts {fig=p7-smod-ten-counts width=1.0 panels=4}
(a) 检测器的十次计数，总和为 $36$。 (b) 至 (d) 三组新的计数。对于每组数据，程序发射了 $36$ 个粒子，每个粒子以相同概率落入十个时间区间中的一个。
:::

具备这一性质的总结已足够。本章探讨哪一个充分统计量最简，不包含多余部分，并且对于每一个样本容量，哪些概率分布族都拥有这样的简短充分统计量。

## 目标

学完本章后，你可以：

- 当一个定律族具有密度时，考虑依赖于参数的零测集；
- 用因式分解定理判断一个统计量是否是充分统计量，并据此从该统计量中生成一个新的样本；
- 从密度比中找出一个充分统计量；
- 写出一个家庭的自然形式，并从对数归一化因子中求出均值和协方差；
- 证明一个统计量是完备的，并利用这一点来说明它是最小的。
- 用 Basu 定理证明两个统计量相互独立，而无需联合密度；
- 通过条件化从模型中去除一个参数；
- 判断指数族中最大似然估计是否存在，并计算它。

## 先决条件

P2: @def:pest-sufficient, @def:pest-exponential-family, @def:pest-complete. P3: @def:cexp-regular, @thm:cexp-regular-exists, @thm:cexp-disintegration, @prop:chf-mgf-uniqueness, @prop:chf-vector-uniqueness. N2: @thm:inverse-function. N6: @thm:radn-radon-nikodym, @prop:radn-chain-rule, @thm:mct-parameter-derivative, @prop:omeas-quantile, @thm:fub-tonelli, @thm:lsp-holder, @thm:lsp-dense, @prop:lsp-riesz-subsequence. N7: @thm:hahn-separation-open.

在本卷中，$X$是全部数据，其取值为$x$，位于空间$\mathcal{X}$中。若无其他说明，$\mathcal{X}$是欧几里得空间中的博雷尔子集，配备其博雷尔集合。参数为$\theta$，且属于集合$\Theta$。我们用$P_\theta$表示$X$的分布律，用$E_\theta$和$\operatorname{Cov}_\theta$分别表示其均值和协方差矩阵。两个向量的标量积为$\langle \eta, t \rangle$。所有对数均为自然对数。

程序位于`examples/P7/expfamily/`。
