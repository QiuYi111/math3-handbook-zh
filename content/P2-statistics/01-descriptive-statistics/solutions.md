---
title: 答案与解法
---

## 自我检查

::: answer chk:desc-samples
1. 大致如此。这些学生不是随机抽取的：他们年龄相同，在同一所学校上学。如果我们把 $F$ 当作该地区这个年龄学生身高的分布，这个模型是一个合理的初步猜测。如果这个班与该地区的情况不同，它的误差范围就会偏窄。
2. 不对。不放回抽取时，同一张牌不会出现两次，所以各次抽取不独立。但每一次抽取仍然具有相同的分布，即在 52 张牌上均匀分布。有放回时，这 5 个值才是从这一分布中得到的独立同分布样本。
3. 它是指示函数 $\mathbf{1}\{X_i = 0\}$ 的平均值，也就是 $F_{200}(0)$。它的值是 $\frac{109}{200} = 0.545$。
:::

::: answer chk:desc-summaries
1. 总和是53，所以平均数是$\frac{53}{7} \approx 7.571$。中位数是第四个数值，为4。对于$\alpha = 0.2$，$g = \lfloor 1.4 \rfloor = 1$，所以我们去掉2和30，得到$\frac{3 + 3 + 4 + 5 + 6}{5} = 4.2$。
2. 与 7.571 的平方偏差之和为 597.71，所以 $s^2 = \frac{597.71}{6} \approx 99.62$。到中位数 4 的距离分别为 2、1、1、0、1、2、26，其中位数为 1。因此，MAD 为 1。
3. 每个值 $x_i + b$ 都移动了 $b$，且顺序不变。因此，排序后的值、中位数以及每个修剪部分都移动了 $b$，它们的均值也相应移动。偏差 $x_i - \bar{x}$ 和 $x_i - m$ 保持不变，所以 $s^2$ 以及 MAD 也保持不变。
:::

::: answer chk:desc-order
1. $\mathbb{P}(X_{(3)} \le \frac12) = (\frac12)^3 = \frac18$事件$X_{(2)} \le \frac12$表示三个数值中至少有两个不超过$\frac12$，因此其概率为$\frac38 + \frac18 = \frac12$。
2. 排序后的数据是 1、2、3、4、5。按定义，$\lceil 5 \cdot 0.2 \rceil = 1$ 给出 1，$\lceil 4.5 \rceil = 5$ 给出 5。按线性规则，$h = 4 \cdot 0.2 = 0.8$ 给出 1.8，$h = 3.6$ 给出 4.6。
3. 五个数是 2、3、4、6、30。四分位距是 3，所以界限是 $3 - 4.5 = -1.5$ 和 $6 + 4.5 = 10.5$。只有 30 在界限之外。
:::

::: answer chk:desc-ecdf
1. $F_5(0) = 0$、$F_5(1) = \frac25$、$F_5(3.5) = \frac35$ 和 $F_5(5) = 1$。
2. $400 F_{400}(2)$ 服从参数为 400 和 0.3 的二项分布。所以 $F_{400}(2)$ 的平均数是 0.3，标准差是 $\sqrt{0.3 \cdot 0.7 / 400} \approx 0.0229$。
3. 指示函数 $\mathbf{1}\{X_i > x\}$ 是独立同分布的，平均数是 $1 - F(x)$，所以强大数定律适用于它们。或者：由 @thm:desc-ecdf-pointwise 可得 $1 - F_n(x) \to 1 - F(x)$。
:::

::: answer chk:desc-glivenko
1. $\ln \frac{2}{0.1} = \ln 20 \approx 2.996$. 对于 $n = 50$，半宽度是 $\sqrt{2.996 / 100} \approx 0.173$，对于 $n = 5000$，半宽度是 $0.0173$。
2. 我们需要$\frac{\ln 200}{2n} \le 0.0025$，也就是$n \ge 1060$。
3. $F$ 可能在 $t_j$ 处跳跃。当 $x$ 在 $t_{j-1}$ 与 $t_j$ 之间时，证明把 $F_n(x)$ 限制在不超过 $F_n(t_j^-)$ 的范围内，而 $F_n(t_j)$ 可能多出整整一个跳跃量。只看网格点上的值看不出这一点。
:::

::: answer chk:desc-density
1. 高度是$\frac{40}{500 \cdot 0.2} = 0.4$。
2. $\min(2, \frac{2.7}{1.34}) = 2$，所以 $h = 0.9 \cdot 2 \cdot 1000^{-1/5} \approx 0.452$。
3. 每个凸起都是一个正态密度，面积为 1，再乘以 $\frac{1}{10}$。十个面积为 $\frac{1}{10}$ 的凸起加起来总面积为 1。
:::

::: answer chk:desc-qq
1. 截距估计均值，斜率估计标准差。所以均值约为3，标准差约为2。
2. 平方值至少为0，且有很长的右尾。数据点在左侧平坦，在右侧向上弯曲，形成一条凸曲线。
3. 位置是 0.125、0.375、0.625、0.875。标准正态分位数是 $-1.150$、$-0.319$、$0.319$、$1.150$。
:::

::: answer chk:desc-bivariate
1. $\bar{x} = \bar{y} = 2.5$. 各个偏差的乘积是 $0.75$，因此 $s_{xy} = \frac{3}{3} = 1$。两个方差都是 $\frac53$，所以 $r = \frac{1}{5/3} = 0.6$。
2. $s_{xy}$乘以$b$，且$s_y$乘以$\lvert b \rvert$。所以$r$改变符号但保持大小。
3. 展开平方：$\bigl( (x_i - \bar{x}) - (y_i - \bar{y}) \bigr)^2 = (x_i - \bar{x})^2 + (y_i - \bar{y})^2 - 2 (x_i - \bar{x})(y_i - \bar{y})$。对 $i$ 求和，再除以 $n - 1$。
:::

## 练习题

::: solution exr:desc-apples
排序后的重量为 148、149、152、155、158、160、163、171。总和为 1256，因此平均值为 157 克。中位数是 $\frac{155 + 158}{2} = 156.5$ 克。

与157的偏差是$-9, -8, -5, -2, 1, 3, 6, 14$，它们的平方和为416。所以方差是$s^2 = \frac{416}{7} \approx 59.43$g²，标准差是$s \approx 7.71$g。

下半部分 148, 149, 152, 155 的中位数是 $Q_1 = 150.5$ g。上半部分 158, 160, 163, 171 的中位数是 $Q_3 = 161.5$ g。四分位距是 11 g。
:::

::: solution exr:desc-sleep-box
睡眠差异的数据为 0.0、1.0、1.3、1.8、4.6。四分位距是 0.8，因此边界为 $1.0 - 1.2 = -0.2$ 和 $1.8 + 1.2 = 3.0$。下须端点为 0.0，上须端点为 2.4。数值 4.6 以单点形式表示。

第一列排序后为 $-1.6, -1.2, -0.2, -0.1, 0.0, 0.7, 0.8, 2.0, 3.4, 3.7$。它的五个数是 $-1.6$、$-0.2$、0.35、2.0、3.7。四分位距为 2.2，因此边界为 $-3.5$ 和 5.3，没有数值超出范围。两端须尾分别延伸至 $-1.6$ 和 3.7。

这一列的箱体宽度几乎是差值箱体宽度的三倍。患者之间差异很大，而差值消除了这种分散。
:::

::: solution exr:desc-horse-ecdf
有109个零，不超过1的值有174个，不超过2的值有196个，不超过3的值有199个。所以$F_{200}(0) = 0.545$、$F_{200}(1.5) = 0.87$和$F_{200}(3) = 0.995$。

次序为$p$的分位数是$x_{(\lceil 200p \rceil)}$。当$p = 0.5$时，它是$x_{(100)} = 0$，因为有109个零。当$p = 0.9$时，它是$x_{(180)} = 2$，因为$174 < 180 \le 196$。当$p = 0.99$时，它是$x_{(198)} = 3$，因为$196 < 198 \le 199$。
:::

::: solution exr:desc-median-pairs
1. 由三角不等式可知，$\lvert a - c \rvert + \lvert c - b \rvert \ge \lvert a - b \rvert = b - a$。若$a \le c \le b$，左边为$(c - a) + (b - c) = b - a$。若$c < a$，则为$(a - c) + (b - c) = b - a + 2(a - c) > b - a$，情形$c > b$相同。
2. 设 $m = \lfloor \frac{n}{2} \rfloor$。对每个 $k \le m$，第1部分给出 $\lvert x_{(k)} - c \rvert + \lvert x_{(n+1-k)} - c \rvert \ge x_{(n+1-k)} - x_{(k)}$。若 $n$为奇数，则中间项 $\lvert x_{(m+1)} - c \rvert$至少为0。把这些项相加：
$$ \sum_i \lvert x_i - c \rvert \ge \sum_{k=1}^{m} \bigl( x_{(n+1-k)} - x_{(k)} \bigr) . $$
右边与$c$无关。等式成立当且仅当$c$位于每个区间$[x_{(k)}, x_{(n+1-k)}]$内，且当$n$为奇数时，满足$c = x_{(m+1)}$。这些区间是嵌套的，因此要使等式成立，$c$必须位于最小的区间内。当$n$为奇数时，最小值仅在中位数$x_{(m+1)}$处达到。当$n$为偶数时，最小值在区间$[x_{(m)}, x_{(m+1)}]$内的每一点都达到。
:::

::: solution exr:desc-maximum
1. 由@prop:desc-order-statistic-cdf与$k = n$，得$\mathbb{P}(X_{(n)} \le x) = F(x)^n = (1 - e^{-x})^n$对$x \ge 0$。对于$n = 5$，中位数满足$(1 - e^{-x})^5 = \frac12$，因此$x = -\ln(1 - 2^{-1/5}) \approx 2.04$。
2. 当$x \ge 0$时，$\mathbb{P}(X_{(1)} > x) = \mathbb{P}(\text{all } X_i > x) = (e^{-x})^n = e^{-nx}$。这是速率为$n$的等待时间的尾部。
3. 固定 $x$。当 $n > e^{-x}$ 时，点 $x + \ln n$ 为正，并且
$$ \mathbb{P}(X_{(n)} - \ln n \le x) = \bigl( 1 - e^{-x - \ln n} \bigr)^n = \Bigl( 1 - \frac{e^{-x}}{n} \Bigr)^n \to \exp(-e^{-x}) . $$
最大值增长类似于 $\ln n$，其围绕 $\ln n$的波动并不缩小。
:::

::: solution exr:desc-ecdf-covariance
1. 写出$A_i = \mathbf{1}\{X_i \le x\}$和$B_i = \mathbf{1}\{X_i \le y\}$。对于$i \ne j$，这些数对是独立的，所以$\operatorname{Cov}(A_i, B_j) = 0$。由于$x \le y$，$A_i B_i = A_i$，因此$\operatorname{Cov}(A_i, B_i) = F(x) - F(x) F(y)$。然后
$$ \operatorname{Cov}(F_n(x), F_n(y)) = \frac{1}{n^2} \sum_{i, j} \operatorname{Cov}(A_i, B_j) = \frac{F(x) (1 - F(y))}{n} . $$
2. 方差分别为$\frac{F(x)(1 - F(x))}{n}$和$\frac{F(y)(1 - F(y))}{n}$，两者均为$\frac{0.16}{n}$。协方差为$\frac{0.04}{n}$，因此相关系数为$\frac{0.04}{0.16} = 0.25$。
3. 当$y$接近$x$时，$F_n(x)$和$F_n(y)$所计的值几乎相同。如果样本中低于$x$的值太多，那么低于$y$的值也太多。$F_n$的误差成波动出现，而不是在每个点上独立的噪声。
:::

::: solution exr:desc-variance-of-s2
1. 设 $A = \sum_i X_i^2$。则 $A^2 = \sum_i X_i^4 + \sum_{i \ne j} X_i^2 X_j^2$。第一个和的均值为 $n \mu_4$。第二个和有 $n(n-1)$ 项，每项的均值为 $\sigma^4$，由独立性可知。
2. 展开 $(\sum_i X_i)^4$。某个下标只出现一次的项，其均值为 0。剩下的是 $n$项 $X_i^4$和 $3n(n-1)$项 $X_i^2 X_j^2$，其中 $i \ne j$。所以
$$ \mathbb{E}[\overline{X}_n^4] = \frac{n \mu_4 + 3n(n-1)\sigma^4}{n^4} . $$
同样地，$\mathbb{E}[(\sum_i X_i)^2 \sum_j X_j^2] = n \mu_4 + n(n-1) \sigma^4$，所以 $\mathbb{E}[\overline{X}_n^2 A] = \frac{\mu_4 + (n-1) \sigma^4}{n}$。
3. 设 $Q = (n-1) S_n^2 = A - n \overline{X}_n^2$。则
$$ \mathbb{E}[Q^2] = \mathbb{E}[A^2] - 2n \, \mathbb{E}[\overline{X}_n^2 A] + n^2 \, \mathbb{E}[\overline{X}_n^4] = \frac{(n-1)^2}{n} \mu_4 + \frac{(n-1)(n^2 - 2n + 3)}{n} \sigma^4 . $$
减去$(\mathbb{E}Q)^2 = (n-1)^2 \sigma^4$，再除以$(n-1)^2$：
$$ \operatorname{Var}(S_n^2) = \frac{\mu_4}{n} + \frac{(n^2 - 2n + 3) - n(n-1)}{n(n-1)} \sigma^4 = \frac1n \Bigl( \mu_4 - \frac{n-3}{n-1} \sigma^4 \Bigr) . $$
对于正态样本$\mu_4 = 3\sigma^4$，且括号为$\frac{3(n-1) - (n-3)}{n-1} \sigma^4 = \frac{2n}{n-1} \sigma^4$。因此$\operatorname{Var}(S_n^2) = \frac{2\sigma^4}{n-1}$。
:::

::: solution exr:desc-reaction-times
1. 总和是3960，所以平均值是396毫秒。排序后的数值为198、205、208、212、219、222、225、231、240、2000，因此中位数是220.5毫秒。对于$\alpha = 0.1$，我们去掉198和2000，得到220.25毫秒。对于$\alpha = 0.2$，我们再去掉205和240，得到219.5毫秒。
2. $s \approx 563.7$毫秒。与220.5的距离的中位数是11.5，所以$1.4826 \cdot \operatorname{MAD} \approx 17.0$毫秒。
3. 去掉2000后，平均值是217.8毫秒，中位数是219毫秒，剔除比例$\alpha = 0.1$时的修剪平均值是217.8毫秒（$g = 0$），剔除比例$\alpha = 0.2$时是217.4毫秒。还有$s \approx 13.3$毫秒和$1.4826 \cdot \operatorname{MAD} \approx 16.3$毫秒，因为MAD是11。中位数、修剪平均值和MAD的变动都不超过3毫秒。平均值变动了178毫秒，$s$降到约四十分之一。
:::

::: solution exr:desc-kde-moments
1. 给定$X^* = x_i$，变量$x_i + hZ$的密度为$\frac1h K(\frac{x - x_i}{h})$。每个$i$的概率为$\frac1n$，因此$X^* + hZ$的密度是这些值的平均，即$\hat{f}_h$。
2. $\mathbb{E}[X^* + hZ] = \bar{x} + 0$。由独立性，$\operatorname{Var}(X^* + hZ) = \operatorname{Var}(X^*) + h^2$。从数据中随机选一个值，其方差为 $\frac1n \sum_i (x_i - \bar{x})^2 = \hat{\sigma}_n^2$。
:::

::: solution exr:desc-welford-run
1. 以`TestLargeMeanRandom`为种子，`TwoPass`和`Welford`的结果与参考值在接近0.996处约有八位数字相同。`OnePass`给出一个几万的数值，没有正确的数字。
2. 平方和大约是$10^5 \cdot 10^{18} = 10^{23}$。每次相加都会舍入到$2^{24} \approx 1.7 \cdot 10^7$的倍数，因此可能产生约$8 \cdot 10^6$的误差。经过$10^5$次相加后，误差累积到约$10^9$或更多。差值$\sum_i x_i^2 - n \bar{x}^2$的真实值只有约$10^5$，所以结果是大小约$\frac{10^9}{10^5} = 10^4$的噪声。
3. 方差只取决于偏差$x_i - \bar{x}$，而把所有值都加上$-x_1$时，这些偏差不变。平移后的值只有几个单位大小，所以它们的平方和其总和精确到约15位数字。误差消失。
:::

::: hint exr:desc-gc-continuous
1. 当$F$连续时，$F(F^{-1}(u)) = u$。所以$F(t_j^-) = F(t_j)$，而$F_n(t_j^-) - F(t_j^-)$的界可由$t_j$处的界推出，因为$F_n(t_j^-) \le F_n(t_j)$且$F_n(t_j^-) \ge F_n(t_{j-1})$。
2. 固定 $\delta > 0$，令 $\eta$ 是 $p - F(q - \delta)$ 和 $F(q + \delta) - p$ 中的较小者。一旦 $D_n < \eta$，就有 $F_n(q - \delta) < p$ 和 $F_n(q + \delta) > p$。那么样本分位数位于 $(q - \delta, q + \delta]$ 内。
:::

::: hint exr:desc-breakdown
对于位置：平均数 $\frac1n$，中位数 $\frac{\lceil n/2 \rceil}{n}$，修剪平均值 $\frac{g + 1}{n}$。对于离散程度，数一数需要移动多少个值，才能使 $s$、$Q_3$或距离的中位数任意大。标准差只要一个值就能破坏。四分位距在约 $\frac14$ 处被破坏，MAD 在约 $\frac12$ 处被破坏。要使离散程度为0，把超过一半的值设为同一个数。
:::

::: hint exr:desc-glivenko-free
1. 对于$u$在$[u_{j-1}, u_j]$中，$G_n(u_{j-1}) - u_j \le G_n(u) - u \le G_n(u_j) - u_{j-1}$。
2. 在$k + 1$网格点处使用@thm:desc-ecdf-pointwise，然后让$k \to \infty$沿整数方向进行。
3. $F(X_i)$由@thm:inverse-transform的第二部分可知是均匀的。$X_i \le x$蕴含$F(X_i) \le F(x)$。逆命题仅在$X_i$位于$F$平坦的区间时可能不成立，而这样的区间概率为0。
:::

::: hint exr:desc-cantelli-any
1. 这是@thm:inverse-transform：$F^{-1}(u) \le x$当且仅当$u \le F(x)$。
2. 数出满足$U_i \le F(x)$的下标。值$F(x)$位于$[0, 1]$中，因此对$x$取上确界至多等于对所有$u$取上确界。
3. 对来自$F$的每个独立同分布序列，序列$(F_n)$的分布都相同。事件$D_n \to 0$只依赖于序列$(X_i)$，所以它的概率只取决于该序列的联合分布。
:::

::: hint exr:desc-dkw-consequences
1. $\sum_n 2 e^{-2n\varepsilon^2}$是一个几何级数。第一个引理说明，$D_n > \varepsilon$几乎必然只发生有限次。对$m = 1, 2, \ldots$，取$\varepsilon = \frac1m$。
2. $\mathbb{E}[D_n] = \int_0^\infty \mathbb{P}(D_n > t) \, dt \le \int_0^\infty 2 e^{-2nt^2} \, dt$且$\int_0^\infty e^{-at^2} \, dt = \frac12 \sqrt{\frac{\pi}{a}}$。
3. 将$\varepsilon = \frac{t}{\sqrt n}$代入界限中。
:::
