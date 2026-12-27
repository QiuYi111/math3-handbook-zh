---
title: 无限方差与稳定分布
---

目前的所有定理都要求方差有限。没有这个条件，经过尺度变换后，和仍依分布收敛，但尺度是$n^{1/\alpha}$，不再是$\sqrt{n}$，极限也换成新的分布。

## 帕累托变量的和

::: example ex:lind-symmetric-pareto (对称帕累托和)
设$0 < \alpha < 2$，并设$X$在$\lvert x \rvert \ge 1$上的密度为$\alpha / (2 \lvert x \rvert^{\alpha + 1})$，于是$\mathbb{P}(\lvert X \rvert > x) = x^{-\alpha}$对$x \ge 1$成立。那么$\mathbb{E} X^2 = \int_1^\infty \alpha x^{1 - \alpha} \, dx = \infty$。表格的三行用种子$40$、$41$和$42$，Go程序对$n = 1000$把$S_n / n^{1/\alpha}$重复$20\,000$次，并估计其特征函数$\mathbb{E} \cos(t S_n / n^{1/\alpha})$。极限一列是$e^{-c_\alpha \lvert t \rvert^\alpha}$，其中常数$c_\alpha$来自@thm:lind-stable。

| $\alpha$ | $c_\alpha$ | $t = 0.5$（模拟） | 极限 | $t = 1$（模拟） | 极限 |
|:---|---:|---:|---:|---:|---:|
| $0.5$ | $1.25331$ | $0.4164$ | $0.4122$ | $0.2841$ | $0.2856$ |
| $1$ | $1.57080$ | $0.4500$ | $0.4559$ | $0.2058$ | $0.2079$ |
| $1.5$ | $2.50663$ | $0.4280$ | $0.4122$ | $0.0911$ | $0.0815$ |

前两行的数值在模拟误差范围内一致，该误差约为$0.005$。对于$\alpha = 1.5$，一致性较差，下面的证明说明了原因。
:::

::: theorem thm:lind-stable (帕累托和与稳定极限)
设$X_1, X_2, \ldots$相互独立，每个都服从@ex:lind-symmetric-pareto的分布，其中$0 < \alpha < 2$，并设$S_n = X_1 + \cdots + X_n$。则$S_n / n^{1/\alpha}$依分布收敛于特征函数为$e^{-c_\alpha \lvert t \rvert^\alpha}$的分布，其中
$$ c_\alpha = \alpha \int_0^\infty \frac{1 - \cos u}{u^{\alpha + 1}} \, du . $$ {#eq:lind-stable-constant}
特别地，$e^{-c \lvert t \rvert^\alpha}$是每个$c > 0$和$0 < \alpha < 2$的特征函数。
:::

::: proof
@eq:lind-stable-constant中的积分有限：在$0$附近，$1 - \cos u \le u^2/2$且$u^{1 - \alpha}$可积，因为$\alpha < 2$；在$\infty$附近，$1 - \cos u \le 2$且$u^{-\alpha - 1}$可积，因为$\alpha > 0$。$X$的分布是对称的，所以它的特征函数取实值。对$s \ne 0$，作代换$u = \lvert s \rvert x$可得
$$ 1 - \varphi(s) = \int_1^\infty (1 - \cos sx) \frac{\alpha}{x^{\alpha + 1}} \, dx = \alpha \lvert s \rvert^\alpha \int_{\lvert s \rvert}^\infty \frac{1 - \cos u}{u^{\alpha + 1}} \, du . $$ {#eq:lind-pareto-chf}
固定$t \ne 0$，令$s = t/n^{1/\alpha}$。则$n \lvert s \rvert^\alpha = \lvert t \rvert^\alpha$，并且
$$ n (1 - \varphi(t / n^{1/\alpha})) = c_\alpha \lvert t \rvert^\alpha - \alpha \lvert t \rvert^\alpha \int_0^{\lvert s \rvert} \frac{1 - \cos u}{u^{\alpha + 1}} \, du \to c_\alpha \lvert t \rvert^\alpha , $$
这是因为在$[0, \lvert s \rvert]$上的积分趋于$0$。由@prop:chf-sum和@prop:chf-basic的第4部分，$S_n / n^{1/\alpha}$的特征函数是$\varphi(t/n^{1/\alpha})^n = (1 - c_n/n)^n$，其中$c_n \to c_\alpha \lvert t \rvert^\alpha$。由@lem:clt-exp-limit，它趋于$e^{-c_\alpha \lvert t \rvert^\alpha}$。极限在$0$处连续，所以由@thm:chf-levy-continuity得到依分布收敛。关于最后的结论，若$W$是极限，则$e^{-c \lvert t \rvert^\alpha}$是$(c/c_\alpha)^{1/\alpha} W$的特征函数。
:::

这个常数在$\alpha \ne 1$时有闭式$c_\alpha = \Gamma(1 - \alpha) \cos(\pi \alpha / 2)$，而$c_1 = \pi/2$[@feller1971]。所以$c_{1/2} = \sqrt{\pi/2}$，$c_{3/2} = \sqrt{2\pi}$。Go程序用级数和辛普森法则计算@eq:lind-stable-constant，并核对这些值。

这个证明也解释了$\alpha = 1.5$时收敛慢的原因。在$[0, \lvert s \rvert]$上，$1 - \cos u \approx u^2/2$，所以那里的积分约为$\lvert s \rvert^{2 - \alpha}/(2(2 - \alpha))$，并且
$$ n (1 - \varphi(t / n^{1/\alpha})) \approx c_\alpha \lvert t \rvert^\alpha - \frac{\alpha t^2}{2(2 - \alpha)} \, n^{1 - 2/\alpha} . $$
修正项呈$n^{1 - 2/\alpha}$形式，对$n^{-1/3}$而言是$\alpha = 1.5$，对$n^{-3}$而言是$\alpha = 0.5$。对于$\alpha = 1.5$、$n = 1000$和$t = 0.5$，它预测了$e^{-0.8862 + 0.0375} = 0.428$，与模拟结果$0.4280$相符。

## 稳定分布

::: definition def:lind-stable (稳定分布律)
设$\mu$是$\mathbb{R}$上的一个不是单点分布的分布律。如果对独立同分布的$X, X_1, X_2, \ldots$（分布为$\mu$）以及对每个$n \ge 1$，都存在$a_n > 0$和$b_n \in \mathbb{R}$，使$X_1 + \cdots + X_n$与$a_n X + b_n$同分布，那么$\mu$是一个**稳定分布律**。
:::

正态分布是稳定的，取$a_n = \sqrt{n}$。特征函数为$e^{-c \lvert t \rvert^\alpha}$（$0 < \alpha \le 2$）的分布是稳定的，取$a_n = n^{1/\alpha}$和$b_n = 0$，因为$(e^{-c \lvert t \rvert^\alpha})^n = e^{-c \lvert n^{1/\alpha} t \rvert^\alpha}$。它称为指数为$\alpha$的对称稳定分布律。当$\alpha = 2$时它是正态分布律，当$\alpha = 1$时它是柯西分布律（@prop:chf-table）。可以证明，对每个稳定分布律，都存在某个$\alpha \in (0, 2]$，使$a_n = n^{1/\alpha}$成立[@feller1971]。图@fig:lind-stable画出了密度，我们由@prop:chf-density算出它们。

::: figure fig:lind-stable {fig=p3-lind-stable width=1.0 panels=2}
特征函数为$e^{-\lvert t \rvert^\alpha}$的对称稳定分布律。（a）用@prop:chf-density的反演公式算出的密度，对应$\alpha = 0.5$、$1$、$1.5$和$2$。$\alpha$越小，峰越高，尾部越重。（b）$\alpha = 1$和$1.5$时尾部$\log_{10} \mathbb{P}(X > x)$随$\log_{10} x$的变化，并画出斜率为$-\alpha$的直线（虚线）。正态分布的尾部超出了图框。
:::

::: proposition prop:lind-stable-moments (稳定分布没有方差)
设$X$的特征函数为$e^{-c \lvert t \rvert^\alpha}$，且满足$c > 0$和$0 < \alpha < 2$。则$\mathbb{E} X^2 = \infty$。若$\alpha < 1$，则也满足$\mathbb{E} \lvert X \rvert = \infty$。
:::

::: proof
若$\mathbb{E} X^2 < \infty$，则由对称性有$\mathbb{E} X = 0$，而@cor:chf-second-order在$t \to 0$时给出$(1 - \varphi(t))/t^2 \to \mathbb{E} X^2 / 2 < \infty$。可是当$t$很小时，有$1 - e^{-c \lvert t \rvert^\alpha} \ge c \lvert t \rvert^\alpha / 2$，且$\lvert t \rvert^{\alpha - 2} \to \infty$。若$\mathbb{E} \lvert X \rvert < \infty$，则$\lvert 1 - \varphi(t) \rvert \le \lvert t \rvert \, \mathbb{E} \lvert X \rvert$，因为$\lvert e^{iu} - 1 \rvert \le \lvert u \rvert$。当$\alpha < 1$时，这与同一个下界矛盾，因为$\lvert t \rvert^{\alpha - 1} \to \infty$。
:::

更精确地说，$\mathbb{P}(X > x)$像$x^{-\alpha}$那样下降，如(b)图所示，因此$\mathbb{E} \lvert X \rvert^p < \infty$当且仅当$p < \alpha$。

## 单侧帕累托分布律

::: example ex:lind-one-sided-pareto (中心帕累托和)
设$X \ge 1$，且对$x \ge 1$有$\mathbb{P}(X > x) = x^{-3/2}$。则$\mathbb{E} X = 3$，$\mathbb{E} X^2 = \infty$。强大数律给出$S_n / n \to 3$，但样本方差不稳定。用种子$30$，Go程序对$10^3$、$10^5$和$10^7$个取值分别得到样本均值$2.5544$、$2.9850$和$2.9903$，以及样本方差$14.23$、$477.32$和$811.45$。$S_n - 3n$的正确尺度是$n^{2/3}$。用种子$20$、$21$和$22$，程序对每个$n$把$(S_n - 3n)/n^{2/3}$重复$20\,000$次。所得结果的分位数如下。

| | $1\%$ | $25\%$ | $50\%$ | $75\%$ | $99\%$ |
|:---|---:|---:|---:|---:|---:|
| $n = 10$ | $-3.5358$ | $-2.4264$ | $-1.4990$ | $0.0658$ | $22.0582$ |
| $n = 100$ | $-4.7912$ | $-2.7366$ | $-1.4438$ | $0.4360$ | $19.9822$ |
| $n = 1000$ | $-5.4414$ | $-2.9184$ | $-1.4082$ | $0.6672$ | $19.7718$ |
| 极限 | $-6.2206$ | $-3.0130$ | $-1.3225$ | $0.8885$ | $21.5053$ |

这个分布很不对称：中位数为负，右尾很长。最后一行由@exr:lind-one-sided-pareto的极限分布律经数值反演得到。四分位数以$n^{-1/3}$的速率（即上述修正项的速率）缓慢移向它。图@fig:lind-pareto画出了$n = 1000$时的分布律，以及样本方差的增长。
:::

::: figure fig:lind-pareto {fig=p3-lind-pareto width=1.0 panels=2}
满足$\mathbb{P}(X > x) = x^{-3/2}$的帕累托分布律。（a）$n = 1000$、$20\,000$个样本时$(S_n - 3n)/n^{2/3}$的直方图，并画出稳定极限的密度（线条）。（b）前$m$个值的样本均值（点）和样本方差的$\log_{10}$（圆圈），横轴为$\log_{10} m$。均值稳定在$3$，而方差不断增长。
:::

## 吸引域与无穷可分分布律

若对独立同分布的$X_1, X_2, \ldots$（分布为$\mu$），存在$a_n > 0$和$b_n$使$(X_1 + \cdots + X_n - b_n)/a_n \Rightarrow G$成立，则称分布律$\mu$属于分布律$G$的**吸引域**。由@thm:chf-clt，每个有限正方差的情形都属于$N(0, 1)$的吸引域。由@thm:lind-stable，指数为$\alpha$的对称帕累托分布属于指数为$\alpha$的对称稳定分布的吸引域。只有稳定分布律和单点分布才有吸引域，因为$(S_{kn} - b_{kn})/a_{kn}$的极限也是$k$个独立块之和的极限。若一个分布律的尾部是$x^{-\alpha}$的量级，在允许慢变因子的精确意义下[@feller1971]，则它属于指数为$\alpha < 2$的稳定分布律的吸引域。

如果一个概率律$\mu$对每个$n$都是$n$个具有相同分布的独立变量之和的分布，那么称它为**无限可分律**。正态律、泊松律和稳定律都是无限可分的：$e^{\lambda(e^{it} - 1)} = (e^{(\lambda/n)(e^{it} - 1)})^n$就是一个例子。而$[-1, 1]$上的均匀律不是无限可分的，因为它的特征函数$\sin t / t$有零点，而无限可分律的特征函数没有零点。无限可分律恰好是行和$X_{n,1} + \cdots + X_{n,k_n} - b_n$的极限，其中每一行的项相互独立，并且依概率一致地小，而$b_n$是常数。这里各项不必中心化，其方差之和也不必等于$1$。P1 关于$n$个参数为$\lambda/n$的伯努利变量之和的泊松极限就是一个例子。Lévy 和 Khinchin 描述了所有这样的律[@gnedenkokolmogorov1954]：其特征函数为$e^{\psi(t)}$，其中
$$ \psi(t) = i b t - \frac{\sigma^2 t^2}{2} + \int_{\mathbb{R} \setminus \{0\}} \big( e^{itx} - 1 - itx \mathbf{1}\{\lvert x \rvert \le 1\} \big) \, \nu(dx) , $$ {#eq:lind-levy-khinchin}
其中$b \in \mathbb{R}$、$\sigma^2 \ge 0$，且$\nu$是一个满足$\int \min(1, x^2) \, \nu(dx) < \infty$的测度。正态部分为$\sigma^2$，而$\nu$描述跳跃部分。对于指数为$\alpha < 2$、且$\sigma^2 = 0$、$\nu(dx) = c \lvert x \rvert^{-\alpha - 1} dx$的对称稳定律，如@eq:lind-pareto-chf所示。

::: check chk:lind-stable
1. 在@ex:lind-symmetric-pareto中结合$\alpha = 1$，$S_n / n$的极限定律是什么？$S_n / n$几乎必然收敛吗？
2. 证明两个相互独立的对称稳定变量，具有相同的指数$\alpha$，以及常数$c_1$和$c_2$，其和仍为对称稳定变量，其常数为$c_1 + c_2$。
3. 指数律是否可无限分割？使用其特征函数$1/(1 - it)$。
:::

## P2 中的皮尔逊检验与高斯模型 {#sec:lind-link-p2 link=P2}

在P2中，向量$N(\mu, \Sigma)$属于@def:lind-gaussian-vector，是多元正态分布，而$\Sigma$是其协方差矩阵。@prop:lind-pearson是卡方拟合优度检验的基础：当$X^2$超过$95\%$点的$\chi^2(k - 1)$时，在显著性水平$0.05$下拒绝模型$p$，对于骰子而言，该临界值为$11.07$。$\mathbb{R}^d$中的delta方法将@thm:lind-multivariate与泰勒展开结合，线性回归模型使用高斯向量以及@prop:lind-pearson的投影。
