---
title: 决策理论：风险、可接受性、贝叶斯规则与最小最大规则
---

一枚正面概率$p$未知的硬币掷十次，出现$X$次正面。$p$的通常估计是$X/10$。另一种估计是$(X + 1.58)/13.16$，它把正面的比例向$\frac12$拉近。@fig:dcsn-two-risks画出了两种估计的均方误差。没有一条曲线在所有$p$下都低于另一条。那么，哪种估计更好？

::: figure fig:dcsn-two-risks {fig=p7-dcsn-two-risks width=0.8}
掷十次后，硬币正面概率$p$的两种估计的均方误差。曲线属于$X/10$。它的最大值是$0.025$。高度为$0.01443$的水平线属于$(X + \frac12 \sqrt{10})/(10 + \sqrt{10})$。两者在$p = 0.1749$和$p = 0.8251$处相等（圆点）。
:::

本章给“最好”一词三种含义。没有哪个容许规则在处处都胜过另一个规则。贝叶斯规则对给定的参数先验分布有最小的平均误差。极小极大规则有最小的最大误差。

本章还有一个意外。对于三个或更多正态变量的均值而言，若以总平方误差为标准，观测值本身不是可接受的估计量。

## 目标

学完本章后，你可以：

- 计算一个估计量或检验的风险，并利用充分统计量对其进行改进；
- 由后验分布找出贝叶斯规则，并说明它何时是容许的。
- 用先验分布证明一个规则是最小最大或可接受的；
- 利用Stein恒等式计算收缩规则的风险，并在数据上应用该规则。
- 绘制两个分布之间的检验的风险集，并从中读出最小最大规则；
- 求一个位置参数的最佳不变估计量；
- 通过反复对弈求出最不利先验，并给出误差的上界。

## 先决条件

第 1 章：@def:smod-sufficient、@prop:smod-simulate、@lem:smod-regular-vector。P2：@def:conj-bayes-estimator、@thm:conj-beta-binomial、@thm:conj-normal-normal、@prop:conj-posterior-median、@prop:nlm-noncentral-mean。P1：@lem:lln-hoeffding-lemma。P3：@thm:cexp-disintegration、@prop:cexp-best-predictor。N6：@thm:fub-tonelli、@thm:fub-fubini、@thm:mct-dominated、@thm:ldiff-ftc。N7：@thm:hahn-separation-open。N2：@thm:bolzano-weierstrass-rn。

本章中，$\pi$ 是先验分布，公式中无参数的 $\pi$ 是数值 $3.14159\ldots$。正态分布的均值的维度是 $d$。矩阵 $\mathbf{1}_d$ 是单位矩阵，$\varphi_0$ 是 $N(0, 1)$ 的密度。向量的长度是 $\lvert x \rvert$。

程序位于`examples/P7/risk/`。
