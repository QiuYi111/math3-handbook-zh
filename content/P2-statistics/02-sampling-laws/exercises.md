---
title: 练习
---

::: exercise exr:sdist-die-sample {level=1}
安娜掷一枚均匀的骰子$n = 4$次。设$\overline{X}$为这四个结果的均值，$S^2$为样本方差。

1. 给出$\mathbb{E}[\overline{X}]$、$\operatorname{Var}(\overline{X})$和$\mathbb{E}[S^2]$。
2. $S^2$的最大可能值是多少，以及在什么情况下取得？
3. $\overline{X}$服从正态分布吗？$\frac{3S^2}{\sigma^2}$是$\chi^2(3)$变量吗？请解释。
:::

::: exercise exr:sdist-t-table {level=1}
设 $T \sim t(10)$。下表给出 $t_{10,0.05} = 1.812$、$t_{10,0.025} = 2.228$ 和 $t_{10,0.01} = 2.764$。求

1. $\mathbb{P}(T > 2.228)$和$\mathbb{P}(|T| \le 1.812)$；
2. $\mathbb{P}(T < -2.764)$和$\mathbb{P}(-1.812 < T < 2.764)$；
3. 求满足$\mathbb{P}(|T| > c) = 0.05$的数$c$。
:::

::: exercise exr:sdist-chi-squared-mgf {level=2}
设$Z$为标准正态随机变量。

1. 直接由正态密度计算$\mathbb{E}[e^{tZ^2}]$，其中$t < \frac12$。
2. 推导$Z_1^2 + \cdots + Z_k^2$的矩生成函数，并验证其与@prop:sdist-chi-squared-mgf一致。
3. 由矩生成函数求 $\mathbb{E}[V^3]$ 对于 $V \sim \chi^2(k)$。
:::

::: exercise exr:sdist-pairs-variance {level=2}
设$X_1, \ldots, X_n$独立同分布，方差为$\sigma^2$。

1. 证明 $\sum_{i<j} (X_i - X_j)^2 = n \sum_i (X_i - \overline{X})^2$，因此 $S^2 = \frac{1}{n(n - 1)} \sum_{i<j} (X_i - X_j)^2$。
2. 利用第1部分，给出$\mathbb{E}[S^2] = \sigma^2$的第二种证明，不使用$\mu$。
:::

::: exercise exr:sdist-t1-cauchy {level=2}
设$Z$和$Z'$相互独立且服从标准正态分布。

1. 证明$T = \frac{Z}{|Z'|}$具有分布律$t(1)$。
2. 把$(Z', Z) = (R\cos\Theta, R\sin\Theta)$写成极坐标。利用P1的结果——$\Theta$服从均匀分布，且与$R$独立——证明$\frac{Z}{Z'} = \tan\Theta$服从柯西分布（@prop:cl-cauchy-tangent）。
3. 解释为什么$\frac{Z}{|Z'|}$和$\frac{Z}{Z'}$具有相同的分布。
:::

::: exercise exr:sdist-helmert-three {level=2}
1. 写出阶数为 3 的赫尔默特矩阵 $H$，并验证 $HH^{\mathsf T} = I$。
2. 兰兰的数据是 $\mathbf{x} = (4, 7, 10)^{\mathsf T}$。计算 $\mathbf{y} = H\mathbf{x}$，并验证 $y_2^2 + y_3^2 = \sum_i (x_i - \overline{x})^2$。
3. 设$\mathbf{X} \sim \mathcal{N}_3(\mu\mathbf{1}, \sigma^2 I)$，给出$(Y_1, Y_2, Y_3)$的联合分布。
:::

::: exercise exr:sdist-delta-log {level=2}
1. 设$X_1, X_2, \ldots$是独立同分布的指数随机变量，其均值为$\mu$。证明$\sqrt n(\ln\overline{X} - \ln\mu) \xrightarrow{d} \mathcal{N}(0, 1)$，这是一个与$\mu$无关的极限。
2. 对均值为$\mu$的独立同分布泊松随机变量做同样的处理。哪个函数$g$会使极限方差与$\mu$无关？
:::

::: exercise exr:sdist-normal-sample-helmert {level=3}
用@def:sdist-helmert-matrix的赫尔默特矩阵$H$而非投影$P$来证明@thm:sdist-normal-sample。使用$\mathbf{Y} = H\mathbf{X}$@prop:sdist-orthogonal-invariance和@eq:sdist-helmert-split。$\mathbf{Y}$的哪个坐标承载$\overline{X}$？
:::

::: exercise exr:sdist-slutsky-quotient {level=3}
1. 设 $Y_n \xrightarrow{\mathbb{P}} c$，设 $h$是在 $c$处连续的函数。证明 $h(Y_n) \xrightarrow{\mathbb{P}} h(c)$。
2. 由第2部分推导出@thm:sdist-slutsky的第3部分。
3. 设$X_n \xrightarrow{d} X$，且设对常数$c$有$Y_n \xrightarrow{d} c$。证明$Y_n \xrightarrow{\mathbb{P}} c$，这样斯卢茨基定理在此条件下成立。
:::

::: exercise exr:sdist-t-density-conditional {level=3}
用另一种方法推导$t(k)$的密度。已知$V = v$，变量$T = \frac{Z}{\sqrt{V/k}}$服从$\mathcal{N}(0, \frac kv)$。因此$f_k(t) = \int_0^\infty \sqrt{\frac{v}{2\pi k}} e^{-t^2v/(2k)} g_k(v) \, dv$，其中$g_k$是$\chi^2(k)$的密度。计算该积分，并说明为什么这与@prop:sdist-t-density证明中的计算相同。
:::

::: exercise exr:sdist-var-s2 {level=3}
设$X_1, \ldots, X_n$独立同分布，均值为$\mu$，方差为$\sigma^2$，中心矩为$\mu_3 = \mathbb{E}[(X - \mu)^3]$和$\mu_4 = \mathbb{E}[(X - \mu)^4]$，且这些量都是有限的。

1. 对于正态样本，由@thm:sdist-normal-sample证明$\operatorname{Var}(S^2) = \frac{2\sigma^4}{n - 1}$。
2. 一般情况下，证明$\operatorname{Cov}(\overline{X}, S^2) = \frac{\mu_3}{n}$。
3. 一般情况下，证明$\operatorname{Var}(S^2) = \frac{\mu_4}{n} - \frac{(n - 3)\sigma^4}{n(n - 1)}$，并将其改写为以超额峰度的形式表示，如@pit:sdist-variance-not-robust。
:::

::: exercise exr:sdist-median {level=3}
用@prop:sdist-quantile-asymptotic比较样本均值和样本中位数，看它们作为对称分布中心$m$的估计量时表现如何。对每种分布，给出$\sqrt n(\overline{X} - m)$和$\sqrt n(\hat\xi_{1/2} - m)$的渐近方差；如果其中一项不存在，就说明它不存在。

1. 正态分布$\mathcal{N}(m, \sigma^2)$。
2. 密度为$\frac12 e^{-|x - m|}$的拉普拉斯分布。
3. 密度为$\frac{1}{\pi(1 + (x - m)^2)}$的柯西分布。
4. 平移了$m$的$t(3)$分布，其密度为$f_3(x - m)$。
:::

::: exercise exr:sdist-student-z {level=4 source=student1908}
Gosset用的是$z = \frac{\overline{x} - \mu}{s}$，其中$s^2 = \frac1n\sum_i (x_i - \overline{x})^2$的除数是$n$[@student1908; @hanley2008]。

1. 证明：$z = \frac{t}{\sqrt{n - 1}}$，其中$t$是@eq:sdist-studentized的学生化均值；并证明$z$的密度与$(1 + z^2)^{-n/2}$成正比，这正是Gosset发现的结果。
2. Gosset计算了正态样本中$s^2$的前四个矩，并把它们与一条皮尔逊III型曲线作比较。由$\chi^2(n - 1)$分布计算$j = 1, 2, 3, 4$的$\mathbb{E}[(\frac{ns^2}{\sigma^2})^j]$，并检验这些矩就是伽马分布的矩，从而说明这个匹配是精确的。
3. Gosset模拟了750组大小为4的样本，并把$z$的直方图与他的曲线作比较。用Go重复这个实验，把满足$|z| > 1$的样本所占的比例与`TSF`给出的精确值作比较。
:::

::: exercise exr:sdist-fisher-geometry {level=4 source=fisher1915}
Fisher证明$t$分布时用到了样本空间的几何结构[@fisher1915]。设$\mathbf{X} \sim \mathcal{N}_n(\mu\mathbf{1}, \sigma^2 I)$，$\mathbf{D} = \mathbf{X} - \mu\mathbf{1}$。

1. 设$\theta$是$\mathbf{D}$与$\mathbf{1}$之间的夹角。证明学生化均值等于$\sqrt{n - 1}\cot\theta$。
2. $\frac{\mathbf{D}}{\lVert \mathbf{D} \rVert}$的分布是在$\mathbb{R}^n$的单位球面上均匀分布，因为$\mathbf{D}$的分布只依赖于$\lVert \mathbf{D} \rVert$。已知球面上与$\mathbf{1}$的夹角落在$[\theta, \theta + d\theta]$内的部分，其面积与$\sin^{n-2}\theta \, d\theta$成正比。求$\theta$在$(0, \pi)$上的密度。
3. 作变量替换$t = \sqrt{n - 1}\cot\theta$，求出$t(n - 1)$的密度，可以相差一个常数。
:::

::: exercise exr:sdist-tables-compute {level=2 compute=true}
在 Go 中使用包 `examples/P2/dist`。

1. 打印$t_{k,\alpha}$在$k = 1, \ldots, 10, 20, 30, 60, 120$和$\alpha = 0.05, 0.025, 0.005$上的表格，保留三位小数。检验$t_{10,0.025} = 2.228$。
2. 对$k = 1, \ldots, 10$，打印$\chi^2_{k,0.05}$和$\chi^2_{k,0.95}$。检查$\chi^2_{1,0.05} = 3.841$，并把$\chi^2_{2,\alpha}$与$-2\ln\alpha$作比较。
3. 对$m = 1, 2, 3, 5, 10$和$n = 5, 10, 20$，打印$F_{m,n,0.05}$。检查$F_{3,20,0.05} = 3.098$和$F_{1,n,0.05} = t_{n,0.025}^2$。
4. $k$必须多大，才能使$t_{k,0.025}$四舍五入为$1.96$？
:::

## 谈谈它

- 借助@fig:sdist-helmert的图，不用公式，向一位朋友解释为什么正态样本的均值和离散程度是相互独立的。为什么换成指数分布数据后，这个图就不再成立？
- 一位同事说：“两个方差的$F$检验和两个均值的$t$检验需要相同的假设，所以它们同样可靠。”请用@pit:sdist-variance-not-robust和@fig:sdist-slutsky来回答他。
