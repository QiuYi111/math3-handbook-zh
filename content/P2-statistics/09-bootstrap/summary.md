---
title: 本章小结
---

- 统计泛函把分布律 $F$ 映射到一个数（@def:boot-functional）。插入法用 $T(F)$ 的估计值 $T(F_n)$（即经验分布函数的同一泛函，@def:boot-plug-in）。插入方差具有偏差 $-\frac{\sigma^2}{n}$（@prop:boot-plug-in-variance）。
- 自助法将$F$替换为$F_n$，在统计量的抽样分布中。一个自助样本是$n$次有放回地从数据中抽取，自助分布是给定数据（@def:boot-bootstrap-law）下$\hat\theta^*$的分布。它有$\binom{2n-1}{n}$个不同的重采样（@thm:boot-distinct-resamples）。
- $B$重采样近似于自助法的分布规律。答案包含来自$F_n \ne F$的统计误差，以及随$\frac{1}{\sqrt B}$（@prop:boot-mc-error）下降的蒙特卡洛误差。
- 自助标准误是重复抽样的标准差（@def:boot-standard-error）。它适用于中位数和相关系数（@ex:boot-sleep-median、@ex:boot-correlation）。约200次重采样已足够，若要构造区间，则需1000到2000次。
- 百分位区间读取重复样本的分位数（@def:boot-percentile，@alg:boot-percentile）。基本区间将其关于$\hat\theta$对称，bootstrap-t区间则对标准化误差进行自助抽样（@def:boot-bootstrap-t，@alg:boot-t）。百分位区间尊重单调映射（@prop:boot-percentile-invariance）。它们在小样本情况下都可能失效（@pit:boot-small-n）。
- 平均数的自助法是一致的：其分布规律一致地趋近于真实的抽样分布（@thm:boot-mean-consistent）。对于均匀分布样本的最大值，它在每一个$n$处都失效，因为重采样的最大值保持的概率接近0.632（@thm:boot-max-fails）。
- 参数Bootstrap从拟合模型中抽样（@def:boot-parametric）。它继承了模型中的所有假设（@pit:boot-parametric-model）。
- 杰克卡夫方法使用$n$个留一估计（@def:boot-jackknife，@alg:boot-jackknife）。它消除了阶数为$\frac1n$（@thm:boot-jackknife-bias）的偏差，对均值给出$\frac{s^2}{n}$（@prop:boot-jackknife-mean），但对中位数失效（@prop:boot-jackknife-median）。
- 自助检验从满足假设的分布中进行重抽样（@pit:boot-null-resampling）。对于可交换的重复抽样，蒙特卡洛p值$\frac{1 + \#\{b : T_b^* \ge t\}}{B + 1}$构成一个精确水平的检验（@prop:boot-test-level）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $P^{*}$ | 在数据上进行重采样的条件下，给定数据的概率；$E^{*}$和$\operatorname{Var}^{*}$分别是其均值和方差 | @sec:boot-idea |
| $\hat{\theta}^{*}$ | 从自助样本中计算的统计量；$\hat\theta_b^*$是重采样的复制样本 $b$ | @sec:boot-idea |
| $\operatorname{se}_{\mathrm{boot}}$ | 渐进自助标准误，自助分布的标准差 | @sec:boot-standard-error |
| $\hat{\theta}_{(i)}$ | 不包含$x_i$值所计算的估计值；$\hat\theta_{(\cdot)}$是$n$个留一法估计的平均值 | @sec:boot-jackknife |
