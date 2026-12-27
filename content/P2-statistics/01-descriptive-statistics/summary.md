---
title: 本章小结
---

- 数据$x_1, \ldots, x_n$是来自未知分布函数$F$（@def:desc-iid-sample）的独立同分布样本$X_1, \ldots, X_n$的取值。每个数据的概括都是一个随机变量。
- 平均数最小化平方偏差之和，中位数最小化绝对偏差之和（@prop:desc-mean-minimizes，@prop:desc-median-minimizes）。截尾平均数在每端去除$\lfloor \alpha n \rfloor$个值（@def:desc-trimmed-mean）。一个极端值可以使平均数移动任意远，但不会影响中位数或截尾平均数。
- 样本方差$S_n^2$将平方偏差之和除以$n - 1$（@def:desc-sample-variance，@prop:desc-variance-identity）。Welford的更新方法在单次遍历中计算它，且不会丢失教科书公式（@alg:desc-welford）中的有效数字。MAD是到中位数的距离的中位数，而$1.4826 \cdot \operatorname{MAD}$对正态数据估计$\sigma$（@def:desc-mad）。
- 顺序统计量是排好序的样本（@def:desc-order-statistics）。$X_{(k)}$的分布规律来自二项计数：当至少有$k$个值不超过$x$时，$X_{(k)} \le x$成立（@prop:desc-order-statistic-cdf）。对于均匀分布样本，$X_{(k)}$服从Beta分布，参数为$k$和$n + 1 - k$。
- $p$阶样本分位数是$X_{(\lceil np \rceil)}$（@def:desc-sample-quantile）。程序采用其他约定，这些约定最多相差约一个相邻值之间的间隔。箱线图用五数概括绘制，并在$1.5 (Q_3 - Q_1)$处设边界。
- 经验分布函数$F_n$将质量$\frac1n$赋予每个值（@def:desc-ecdf）。$n F_n(x)$是二项分布，因此$F_n(x)$的均值为$F(x)$，方差为$\frac{F(x)(1 - F(x))}{n}$，且几乎必然收敛于$F(x)$（@prop:desc-ecdf-moments，@thm:desc-ecdf-pointwise）。
- Glivenko-Cantelli定理：$D_n = \sup_x \lvert F_n(x) - F(x) \rvert \to 0$ 几乎必然成立，对每一个 $F$（@thm:desc-glivenko-cantelli）。DKW不等式 $\mathbb{P}(D_n > \varepsilon) \le 2e^{-2n\varepsilon^2}$ 给出一个半宽为 $\sqrt{\ln(2/\alpha)/(2n)}$ 的区间，该区间以至少 $1 - \alpha$（@thm:desc-dkw）的概率包含整个 $F$。
- 直方图对密度进行估计，其偏倚随箱宽增大而增大，而方差随箱宽缩小而增大。核密度估计$\hat{f}_h$是$n$个宽度为$h$的峰的平均值，且它本身是一个密度函数（@def:desc-kde，@prop:desc-kde-density）。最优带宽像$n^{-1/5}$那样缩小，Silverman规则$0.9 \min(s, \frac{Q_3 - Q_1}{1.34}) \, n^{-1/5}$是常用的首选（@alg:desc-kde）。
- 分位数-分位数图将排序后的数据与模型分布的分位数对照于$p_k = \frac{k - 1/2}{n}$。一条直线表示数据符合位置-尺度族，曲线则显示偏斜和厚尾。
- 对于一组数值对，样本协方差和相关系数$r$只能衡量线性趋势。安斯康姆的四个数据集和抛物线$y = x^2$表明，相关性必须伴随散点图。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $S_n^2$ | 前$n$个变量的样本方差，除数为$n - 1$ | @sec:desc-summaries |
| $\hat{\sigma}_n^2$ | 样本方差，除数为$n$ | @sec:desc-summaries |
| $\operatorname{MAD}$ | 数据的中位数绝对偏差 | @sec:desc-summaries |
| $X_{(k)}$ | 样本的第$k$个顺序统计量 | @sec:desc-order |
| $F_n$ | 样本前$n$个值的经验分布函数 | @sec:desc-ecdf |
| $D_n$ | 经验分布函数与真实分布函数之间的最大距离$\sup_x \lvert F_n(x) - F(x) \rvert$ | @sec:desc-glivenko |
| $\hat{f}_h$ | 带宽 $h$ 的核密度估计 | @sec:desc-density |
