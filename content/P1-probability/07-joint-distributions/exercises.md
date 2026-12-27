---
title: 练习
---

::: exercise exr:jd-table-marginals {level=1}
一对$(X, Y)$的联合概率质量函数见下表。

| | $X = 0$ | $X = 1$ | $X = 2$ |
| --- | --- | --- | --- |
| $Y = 0$ | 0.1 | 0.2 | 0.1 |
| $Y = 1$ | 0.2 | 0.3 | 0.1 |

1. 求$X$和$Y$的边际概率质量函数。
2. $X$和$Y$是否独立？
3. 求 $\mathbb{P}(X > Y)$ 和 $\operatorname{Cov}(X, Y)$。
:::

::: exercise exr:jd-cdf-rectangle {level=1}
一对取值于$[0, 1]^2$的$(X, Y)$具有联合分布函数$F(x, y) = \frac12 xy(x + y)$，适用于$0 \le x, y \le 1$。

1. 求边缘分布函数 $F_X$。
2. 用矩形公式@thm:jd-joint-cdf-properties求$\mathbb{P}(\frac12 < X \le 1, \ \frac12 < Y \le 1)$。
3. 计算 $\frac{\partial^2 F}{\partial x \, \partial y}$，并与 @ex:jd-x-plus-y 比较。
:::

::: exercise exr:jd-factor-check {level=1}
对于每一个联合密度，求出边缘密度，并判断$X$和$Y$是否独立。

1. $f(x, y) = e^{-x-y}$对于$x, y > 0$。
2. $f(x, y) = 8xy$对于$0 < x < y < 1$。
3. $f(x, y) = \frac14 (1 + xy)$对于$-1 \le x, y \le 1$。
:::

::: exercise exr:jd-exponential-sum {level=2}
设$X$和$Y$相互独立，服从分布$\operatorname{Exp}(\lambda)$，在$x > 0$上的密度为$\lambda e^{-\lambda x}$。

1. 用@thm:convolution-density证明$X + Y$在$s > 0$上的密度为$\lambda^2 s e^{-\lambda s}$。
2. 用归纳法证明：$n$个相互独立的$\operatorname{Exp}(\lambda)$随机变量之和服从密度为$\lambda^n s^{n-1} e^{-\lambda s} / (n-1)!$的分布，其中$s > 0$。这就是@def:gamma-law中的伽马密度。
3. 一盏灯的寿命为$\operatorname{Exp}(1)$年，且有一盏备用灯。求两盏灯合计使用寿命超过3年的概率。
:::

::: exercise exr:jd-indicator-covariance {level=2}
一个罐子里有$N$个球，其中$K$个是红球。不放回地抽取$n \le N$个球，设$I_i$为第$i$次抽取是红球的指示变量，且$p = K/N$。

1. 证明 $\mathbb{P}(I_i = 1) = p$ 和 $\mathbb{P}(I_i = 1, I_j = 1) = \frac{K(K-1)}{N(N-1)}$ 对于 $i \ne j$ 成立。
2. 求 $\operatorname{Cov}(I_i, I_j)$ 对于 $i \ne j$。为何为负数？
3. 由@thm:variance-of-sum推导超几何分布的方差$np(1-p) \frac{N-n}{N-1}$。
:::

::: exercise exr:jd-min-max {level=2}
设$U$和$V$相互独立且在$[0, 1]$上均匀分布，设$m = \min(U, V)$和$M = \max(U, V)$。

1. 求 $\mathbb{E}[m]$ 和 $\mathbb{E}[M]$，已知密度为 @ex:jd-min-max-density。
2. 证明 $mM = UV$，并求 $\operatorname{Cov}(m, M)$。
3. 求 $\operatorname{Var}(m)$ 和 $\rho(m, M)$。
:::

::: exercise exr:jd-binomial-sum {level=2}
设$X \sim \operatorname{Bin}(m, p)$和$Y \sim \operatorname{Bin}(n, p)$相互独立。

1. 证明$X + Y \sim \operatorname{Bin}(m + n, p)$，其中用到@prop:jd-convolution-pmf和恒等式$\sum_k \binom{m}{k} \binom{n}{j-k} = \binom{m+n}{j}$。
2. 通过计算从 $m$ 名女性和 $n$ 名男性中选出 $j$ 人的方法数来证明该恒等式。
3. 用$m + n$个独立试验来解释这个结果。
:::

::: exercise exr:jd-lean-covariance {level=2 lean=true}
在 Mathlib 中，`cov[X, Y; μ]`表示协方差，`ProbabilityTheory.IndepFun.covariance_eq_zero`是@prop:jd-covariance-rules的第4部分。请完成证明。然后用本章的语言解释假设`MemLp X 2 μ`和`MemLp Y 2 μ`。

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} {X Y : Ω → ℝ}
    (h : IndepFun X Y μ) (hX : MemLp X 2 μ) (hY : MemLp Y 2 μ) :
    cov[X, Y; μ] = 0 := by
  sorry
```
:::

::: lean exr:jd-lean-covariance
:::

::: exercise exr:jd-bertrand-sim {level=2 compute=true}
本题使用代码包`examples/P1/bertrand`。

1. 用$10^6$条弦对三个模型运行`Simulate`，并把结果与@sec:jd-change-of-variables的表格进行比较。
2. 增加第四个模型：在圆盘内均匀取一点，在$[0, \pi)$中均匀取一个方向，两者相互独立，然后取经过该点且方向为所选方向的弦。估计这样得到长弦的概率。
3. 证明在第四个模型中，弦到圆心的距离为$R \lvert \sin \Phi \rvert$。这里$R$是点到圆心的距离，$\Phi$是方向与半径的夹角。精确计算长弦的概率，并与第2部分比较。
:::

::: exercise exr:jd-convolution-general {level=3}
设$(X, Y)$具有联合密度$f$，不必是乘积形式。

1. 证明$S = X + Y$的密度为$f_S(s) = \int_{-\infty}^{\infty} f(x, s - x) \, dx$。参照@thm:convolution-density的证明。
2. 对于$[0, 1]^2$上的$f(x, y) = x + y$，证明当$0 \le s \le 1$时$f_S(s) = s^2$，当$1 \le s \le 2$时$f_S(s) = s(2 - s)$。
3. 验证$f_S$积分等于1，并以两种方法求$\mathbb{E}[S]$。
:::

::: exercise exr:jd-uncorrelated-dependent {level=3}
1. 设$\Theta$在$[0, 2\pi)$上均匀分布，令$X = \cos \Theta$和$Y = \sin \Theta$。证明$X$和$Y$不相关，但不独立。
2. 设$X$和$Y$各自仅有两个取值。证明若$X$和$Y$不相关，则它们相互独立。
3. 找出两个各有三个取值的变量，它们不相关但相互依赖。
:::

::: exercise exr:jd-ratio-cauchy {level=3}
（选做，链接到N2。）设$X$和$Y$相互独立，且都服从标准正态分布。

1. 将$(X, Y)$用极坐标表示，如@sec:jd-change-of-variables所示。证明$Y / X = \tan \Theta$，其中$\Theta$在$[0, 2\pi)$上均匀分布。
2. 由此推出：$Y / X$服从@def:cauchy-law中的柯西分布，其密度为$\frac{1}{\pi (1 + t^2)}$。
3. 柯西分布没有均值。两个都有均值的随机变量，它们的比值为什么可能没有均值？请解释。
:::

::: exercise exr:jd-ellipse-probability {level=3}
（选做，链接到N2。）设$(X, Y)$服从相关系数为$\rho$的标准双变量正态分布，并设$c > 0$。

1. 设$W = (Y - \rho X) / \sqrt{1 - \rho^2}$。利用@prop:jd-bivariate-normal的第3部分，证明$X$和$W$相互独立，且都服从标准正态分布。
2. 证明 $x^2 - 2\rho xy + y^2 = (1 - \rho^2)(x^2 + w^2)$ 对于 $w = (y - \rho x)/\sqrt{1 - \rho^2}$。
3. 用极坐标证明，椭圆$x^2 - 2\rho xy + y^2 \le (1 - \rho^2) c$对应的概率为$1 - e^{-c/2}$。
4. 求 @fig:jd-bivariate-normal-contours 的概率 $0.25$、$0.5$、$0.75$ 和 $0.95$ 对应的 $c$ 值。
:::

::: exercise exr:jd-bertrand {level=4 source=bertrand1889}
1889年，约瑟夫·贝特朗提出一个问题：圆的一条随机弦的长度大于内接等边三角形边长的概率是多少？他给出了三个答案[@bertrand1889]。

1. 对于单位圆，求在 @sec:jd-change-of-variables 的三种模型中弦长 $L$ 的分布函数。检验平均长度 $4/\pi$、$\pi/2$ 和 $4/3$。
2. 1973年，埃德温·杰恩斯认为，如果这个问题描述的是从远处把吸管投掷到圆上，那么它只有一个答案[@jaynes1973]。阅读他的论证，说明他得到的是哪个模型，以及他要求的是哪种不变性。
3. 在一张画有圆的纸上抛掷一根小棍50次，记录哪些弦较长。你的数据支持哪种模型？
:::

## 讨论一下

- 与同伴讨论：一份报纸报道了学生睡眠时间与成绩之间的相关系数为 0.3。这个数字说明了什么，又没有说明什么？
- 向一个不懂概率的人解释贝特朗悖论。是这个问题本身表述不清，还是三个答案其实是在回答三个不同的问题？
- 小项目：把已发表的儿童身高数据与父母平均身高数据画成散点图。你是否看到@sec:jd-bivariate-normal所说的回归均值现象？
