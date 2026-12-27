---
title: 答案与解法
---

## 自我检查

::: answer chk:cint-meaning
1. 这十个事件是相互独立的，因此概率是 $0.9^{10} \approx 0.349$。
2. $\alpha^{1/5} = 0.01^{0.2} = 0.398$，所以区间是$[4.7, \frac{4.7}{0.398}] = [4.7, 11.81]$。水平越高，区间越长。
3. 置信系数是 $\inf_\theta \gamma(\theta) = 0.93$。该区间不是95%的区间，因为其覆盖概率低于0.95，对应于 $\theta \ge 1$。
:::

::: answer chk:cint-pivots
1. $t_{15, 0.025} = 2.131$和$\frac{s}{\sqrt n} = 0.6$，所以区间是$20.3 \pm 1.279 = [19.02, 21.58]$。
2. $\frac{\bar X_n - \mu}{S_n} = \frac{1}{\sqrt n} \cdot \frac{\bar X_n - \mu}{S_n / \sqrt n}$服从$\frac{T}{\sqrt n}$的分布律，其中$T \sim t(n-1)$，它不依赖于$\mu$或$\sigma$。$\bar X_n - \mu$的分布律是$\mathcal N(0, \frac{\sigma^2}{n})$，它依赖于$\sigma$。
3. $s^2 = 1.513$，因此上界是 $\frac{9 \cdot 1.513}{4.168} = 3.267$。
:::

::: answer chk:cint-two-samples
1. $s_p^2 = \frac{4 \cdot 4 + 6 \cdot 6}{10} = 5.2$，自由度为$5 + 7 - 2 = 10$。
2. $w_1 = 0.8$ 和 $w_2 = 0.857$，所以 $\nu = \frac{1.657^2}{0.8^2/4 + 0.857^2/6} = 9.72$。
3. 配对区间使用差值的方差，$\sigma_1^2 + \sigma_2^2 - 2\sigma_{12}$。当一对数据的两个值具有正协方差时，该方差远小于$\sigma_1^2 + \sigma_2^2$，且收益大于自由度的损失。
:::

::: answer chk:cint-proportion
1. $\hat p = 0.3$和$\sqrt{\hat p(1 - \hat p)/50} = 0.0648$。Wald区间是$0.3 \pm 0.127 = [0.173, 0.427]$。对于 Wilson，$c = 0.314$和$h = 0.123$，所以区间是$[0.191, 0.438]$。
2. $c = \frac{n}{n + z^2} \hat p + \frac{z^2}{n + z^2} \cdot \frac12$是$\hat p$和$\frac12$的加权平均值，权重为正，因此它位于两者之间。
3. 上界通过解$P_p(X \le 0) = (1 - p)^n = \frac\alpha2$得到。取$n = 20$时，$p = 1 - 0.025^{1/20} = 0.1684$。
:::

::: answer chk:cint-wald
1. $\hat\lambda = \frac{1}{2.4} = 0.4167$，标准误是$\frac{\hat\lambda}{\sqrt{50}} = 0.0589$。区间为$0.4167 \pm 0.1155 = [0.301, 0.532]$。
2. $g'(\lambda) = \sqrt{I(\lambda)} = \frac1\lambda$给出$g(\lambda) = \ln\lambda$，并且$\sqrt n (\ln\hat\lambda - \ln\lambda) \to \mathcal N(0, 1)$依分布成立。
3. $\ln\hat\lambda \pm \frac{1.96}{\sqrt{50}} = -0.876 \pm 0.277$，指数映射给出$[0.316, 0.550]$。它关于$\hat\lambda$不对称。
:::

::: answer chk:cint-likelihood
1. 利用$\ell(p) = 7 \ln p + 13 \ln(1 - p)$和$\hat p = 0.35$，该区间是$p$中满足$2\bigl(\ell(0.35) - \ell(p)\bigr) \le 3.841$的集合。
2. 作为$\mu = \frac1\lambda$的函数，对数似然为$-n\ln\mu - \frac{s}{\mu}$，它在$\mu$处的值等于$\ell$在$\lambda = \frac1\mu$处的值。最大值相同，因此两组定义在$x \mapsto \frac1x$下相对应。
3. 如果总和$t$为正，则$\ell(\lambda) = t \ln\lambda - n\lambda \to -\infty$等于$\lambda \to 0$，因此不等式在接近0时失效。
:::

::: answer chk:cint-prediction
1. 置信区间是$50 \pm 2.064 \cdot 0.8 = [48.35, 51.65]$。预测区间是$50 \pm 2.064 \cdot 4\sqrt{1.04} = 50 \pm 8.42 = [41.58, 58.42]$，宽度大约是它的五倍。
2. $n \ge \frac{1.96^2}{4 \cdot 0.01^2} = 9604$.
3. $n$仅取决于$\frac{\sigma}{E}$，因此不会改变。
:::

::: answer chk:cint-simultaneous
1. $0.95^{12} \approx 0.540$.
2. 每个区间都需要水平$1 - \frac{0.05}{12} = 0.9958$。一个双侧正态区间则使用$z_{0.05/24} = 2.865$。
3. $\varepsilon = \sqrt{\frac{\ln(2/0.1)}{800}} = 0.0612$，所以 $2\varepsilon = 0.122$。
:::

## 练习题

::: solution exr:cint-t-data
对于品牌B，$\bar y = 17.58$，$s_2 = 1.324$，标准误为0.419。取$t_{9, 0.025} = 2.262$时，区间是$[16.63, 18.53]$。对于品牌A，$s_1 = 1.986$，标准误为0.702，且$t_{7, 0.025} = 2.365$，因此区间是$[18.16, 21.49]$。两个区间重叠，范围为18.16到18.53。但$\mu_1 - \mu_2$的合并区间@thm:cint-two-sample-t为$[0.59, 3.90]$，它不包含0。两个区间重叠并不能说明两个均值可能相等，因为差值的标准误小于两个标准误之和。
:::

::: solution exr:cint-variance
$7 s_1^2 = 27.615$，所以$\sigma^2$的区间是$[\frac{27.615}{14.067}, \frac{27.615}{2.167}] = [1.963, 12.74]$，而$\sigma$的区间是$[1.401, 3.570]$。
:::

::: solution exr:cint-wilson-eight
$\hat p = 0.4$，且标准误为0.1095，因此Wald区间为$0.4 \pm 0.215 = [0.185, 0.615]$。对于Wilson方法，$c = \frac{0.4 + 0.096}{1.192} = 0.416$和$h = 0.197$，因此区间为$[0.219, 0.613]$。Wilson区间的中心从0.4向$\frac12$移动，区间变短。
:::

::: solution exr:cint-sleep-99
标准误是$\frac{1.230}{\sqrt{10}} = 0.389$。99%的区间是$1.58 \pm 3.250 \cdot 0.389 = [0.316, 2.844]$。下限是$1.58 - 2.821 \cdot 0.389 = 0.483$。两者都不包含0，所以结论在99%水平上仍然成立。
:::

::: solution exr:cint-pooled
1. $s_p^2 = \frac{11 \cdot 0.64 + 14 \cdot 0.81}{25} = 0.735$，标准误是$\sqrt{0.735 (\frac1{12} + \frac1{15})} = 0.332$。利用$t_{25, 0.025} = 2.060$，置信区间为$0.6 \pm 0.684 = [-0.084, 1.284]$。
2. $w_1 = 0.0533$和$w_2 = 0.054$，因此标准误为0.328，且$\nu = 24.7$。取$t_{24.7, 0.025} \approx 2.061$时，区间为$[-0.075, 1.275]$。两个区间几乎一致，因为方差和样本量都接近。两者都包含0。
:::

::: solution exr:cint-welch-df
写出$a = w_1$和$b = w_2$，使得$\nu = \frac{(a + b)^2}{a^2/(m-1) + b^2/(n-1)}$成立。由柯西-施瓦茨不等式，
$$ (a + b)^2 \le \Bigl(\frac{a^2}{m-1} + \frac{b^2}{n-1}\Bigr)\bigl((m - 1) + (n - 1)\bigr), $$
所以 $\nu \le m + n - 2$，当且仅当 $\frac{a}{m-1} = \frac{b}{n-1}$时取等。由 $k = \min(m, n) - 1$可知，分母至多为 $\frac{a^2 + b^2}{k} \le \frac{(a+b)^2}{k}$，因此 $\nu \ge k$。
:::

::: solution exr:cint-plan
1. $n \ge \frac{1.96^2}{4 \cdot 0.02^2} = 2401$。对于99%水平，$n \ge \frac{2.576^2}{4 \cdot 0.02^2} = 4147.4$，所以取4148。
2. $n \ge \bigl(\frac{1.96 \cdot 15}{2}\bigr)^2 = 216.1$，所以是217袋。
:::

::: solution exr:cint-zero
$\hat p = 0$，因此 Wald 区间是单个点 $\{0\}$。Wilson 区间是 $[0, 0.278]$，而 Clopper-Pearson 区间是 $[0, 1 - 0.025^{1/10}] = [0, 0.3085]$。报告 Wilson 或 Clopper-Pearson 的结果。Wald 区间声称的确定性，十份数据无法提供。
:::

::: solution exr:cint-exponential-mean
速率区间是$[\frac{\chi^2_{10, 0.975}}{13}, \frac{\chi^2_{10, 0.025}}{13}]$，且$x \mapsto \frac1x$是递减的。所以$\frac1\lambda$的区间是$[\frac{13}{20.483}, \frac{13}{3.247}] = [0.635, 4.004]$分钟。下限是$\frac{13}{18.307} = 0.710$分钟。
:::

::: solution exr:cint-coverage-curves
1. 这些曲线是@fig:cint-coverage。在$p \in [0.01, 0.99]$上，Wald的平均覆盖率为0.889，Wilson的为0.953，Clopper-Pearson的为0.973。
2. 对于$n = 100$，网格上Wald覆盖率的最小值是0.633；对于$n = 1000$，最小值是0.914。两者都出现在接近两端的位置。Wald曲线对每个固定的$p$都趋近0.95，但对$p$并非一致趋近。
3. 兰兰为Agresti和Coull的方法编写了`Method`方法，其中计算$\tilde p = \frac{k+2}{n+4}$，并返回$\tilde p \pm z\sqrt{\tilde p(1 - \tilde p)/(n+4)}$。对于$n = 30$，它的平均覆盖率为0.959，最小值为0.934，而Wilson区间分别为0.953和0.899。它比Wilson区间略保守。
:::

::: solution exr:cint-one-sided-exact
1. 当$x < n$时，$F_p(x) = P_p(X \le x)$是关于$p$的递减函数。因此，$p > p_U^1(x)$成立当且仅当$F_p(x) < \alpha$成立。设$x^*$为满足$F_p(x) < \alpha$的最大的$x$。则$P_p(p > p_U^1(X)) = P_p(X \le x^*) = F_p(x^*) < \alpha$。如果不存在这样的$x$，则概率为0。
2. $P_p(X \le 0) = (1 - p)^n = \alpha$给出$p_U^1(0) = 1 - \alpha^{1/n}$。由于$\alpha^{1/n} = e^{(\ln\alpha)/n} \approx 1 + \frac{\ln\alpha}{n}$，故有$p_U^1(0) \approx \frac{-\ln 0.05}{n} = \frac{2.996}{n}$。对于$n = 10$，精确界为0.259，而对于$n = 100$，其值为0.0295。
:::

::: solution exr:cint-arcsine
1. 将delta方法（@prop:sdist-delta-method）应用于$\sqrt n(\hat p - p) \to \mathcal N(0, p(1-p))$，结合$g(p) = \arcsin\sqrt p$。则得$g'(p) = \frac{1}{2\sqrt{p(1-p)}}$，并有$g'(p)^2 p(1 - p) = \frac14$。
2. $\arcsin\sqrt{0.4} = 0.6847$，且半宽为$\frac{1.96}{2\sqrt{20}} = 0.219$。区间$[0.466, 0.904]$在$u \mapsto \sin^2 u$的作用下映射回$[0.202, 0.617]$。它接近于威尔逊区间$[0.219, 0.613]$。
:::

::: solution exr:cint-wald-low
若$X = 0$，则$\hat p = 0$成立，且瓦尔德区间为$\{0\}$，它遗漏了每一个$p > 0$。因此在$p$处的覆盖率至多为$1 - (1 - p)^n$。对于$0 < p < 1 - 0.05^{1/n}$、$(1 - p)^n > 0.05$，覆盖率低于0.95。
:::

::: solution exr:cint-predict-exponential
1. $2\lambda X_{n+1} \sim \chi^2(2)$和$2\lambda n\bar X_n \sim \chi^2(2n)$，且它们相互独立。因此$\frac{X_{n+1}}{\bar X_n} = \frac{2\lambda X_{n+1}/2}{2\lambda n\bar X_n/(2n)}$服从$F(2, 2n)$的分布，该分布与$\lambda$无关。
2. 由@thm:cint-pivot-interval可知，$[\bar X_n F_{2, 2n, 1-\alpha/2}, \bar X_n F_{2, 2n, \alpha/2}]$包含$X_{n+1}$的概率为$1 - \alpha$。
3. $[1.3 \cdot 0.0254, 1.3 \cdot 5.456] = [0.033, 7.09]$分钟。这个区间远离关于$\bar x$的对称性，正如指数分布那样。
:::

::: hint exr:cint-neyman
寻找样本的两个函数，一个下限和一个上限。寻找这样一个条件：事件“下限 $\le \theta \le$ 上限”的概率，对于$\theta$的每一个取值都等于同一个数值。然后问，在样本已知的情况下，这个概率指的是什么。
:::

::: hint exr:cint-brown
对于$p = 0.2$，$n = 10$与$n = 100$之间的最低覆盖率为0.815，出现在$n = 15$，在$n = 30$处覆盖率为0.946，但在$n = 40$处为0.905。随着$n$的增长，覆盖$p$的$k$集合的区间逐个变化，该集合端点处的二项分布质量上下波动。
:::

::: hint exr:cint-wilson-1927
威尔逊写出事件$|\hat p - p| \le z\sqrt{p(1-p)/n}$，将其平方，并解出$p$中的二次方程，如同@prop:cint-wilson-solves的证明所示。将中心$c$与拉普拉斯法则$\frac{x+1}{n+2}$相比较。
:::
