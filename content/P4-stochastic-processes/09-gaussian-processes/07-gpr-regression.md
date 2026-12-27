---
title: 条件化与回归
---

设$X = (X_t)_{t \in T}$为一个高斯过程，其均值为$m$，协方差函数为$K$。我们在时间点$t_1, \ldots, t_n \in T$处观测该过程，并带有噪声：
$$ Y_i = X_{t_i} + \varepsilon_i , \qquad i = 1, \ldots, n , $$ {#eq:gpr-observations}
其中$\varepsilon_i$相互独立，服从均值为$0$、方差为$\sigma^2 \ge 0$的正态分布，且与$X$相互独立。写出$Y = (Y_1, \ldots, Y_n)$、$m_n = (m(t_i))_i$、$k(s) = (K(s, t_i))_i$和
$$ A = \big( K(t_i, t_j) \big)_{i, j} + \sigma^2 I . $$

::: theorem thm:gpr-posterior (给定带噪声观测值的高斯过程) {lean="none: the conditional law and the formula for the Gaussian density are long and are not in Lean yet"}
设$A$可逆。当$\sigma^2 > 0$时，这成立。对于$y \in \mathbb{R}^n$和$s, t \in T$，设
$$ \hat m_y(s) = m(s) + \langle k(s), A^{-1} (y - m_n) \rangle , \qquad \hat K(s, t) = K(s, t) - \langle k(s), A^{-1} k(t) \rangle . $$ {#eq:gpr-posterior}

1. $X_s = \hat m_Y(s) + R_s$对所有$s$成立，其中$R$是协方差为$\hat K$的中心化高斯过程，且与$Y$独立。
2. 路径规律$\hat m_y + R$是$X$在给定$Y = y$下的正则条件分布。因此，在给定$Y = y$时，该过程是高斯过程，其均值为$\hat m_y$，协方差为$\hat K$。
3. $Y$在$\mathbb{R}^n$上具有密度，其在$y$处的对数为
$$ -\tfrac12 \langle y - m_n, A^{-1} (y - m_n) \rangle - \tfrac12 \ln \det A - \tfrac{n}{2} \ln(2\pi) . $$ {#eq:gpr-marginal}
:::

::: proof
若$\sigma^2 > 0$，则$\langle a, Aa \rangle \ge \sigma^2 |a|^2 > 0$对$a \ne 0$成立，由@eq:gpr-psd可知。所以$A$是可逆的。

1. 设$R_s = X_s - \hat m_Y(s)$。有限个$R_s$连同$Y$是一个仿射变换后的向量，其坐标为$X_{s_i}$、$X_{t_j}$、$\varepsilon_j$。该向量服从高斯分布，因为$X$与噪声相互独立。所以$R_s$与$Y$联合服从高斯分布，且$\mathbb{E}[R_s] = 0$。$Y$的协方差矩阵为$A$，且$\operatorname{Cov}(X_s, Y_j) = K(s, t_j)$。因此，$R_s$与$Y$的协方差构成的行向量是$k(s)^{\mathsf T} - k(s)^{\mathsf T} A^{-1} A = 0$。由@prop:lind-uncorrelated-independent和@thm:indep-pi-system可知，$R$与$Y$相互独立。由于$\hat m_Y(t)$是$Y$的仿射函数，
$$ \operatorname{Cov}(R_s, R_t) = \operatorname{Cov}(R_s, X_t) = K(s, t) - \langle k(s), A^{-1} k(t) \rangle . $$

2. 映射$(x, y) \mapsto \hat m_y + x$是从$\mathbb{R}^T \times \mathbb{R}^n$到$\mathbb{R}^T$的可测映射。该结论由第1部分及富比尼定理得出，如同@prop:gpr-bridge的证明所示。

3. $A$是对称正定的，因此$A = LL^{\mathsf T}$，其中$L$可逆（@thm:cholesky）。于是$Y$服从$m_n + LZ$的分布，其中$Z$是标准正态向量。作变量替换$y = m_n + Lz$，其行列式为$\det L = \sqrt{\det A}$，即得密度函数。
:::

对于单个时间$s$，这就是@prop:cexp-gaussian。用$\hat m_y$和$\hat K$进行的预测称为**高斯过程回归**。三点说明：

- $\hat K$不依赖于$y$的值。如果$K$和$\sigma^2$已知，那么带宽在数据到来之前就已确定。
- 当$\sigma^2 = 0$时，我们有$\hat m_y(t_i) = y_i$和$\hat K(t_i, t_i) = 0$：预测经过数据点。
- 一个新的带噪声观测值$X_s + \varepsilon$，其噪声$\varepsilon$独立，方差为$\sigma^2$，在给定数据时其方差为$\hat K(s, s) + \sigma^2$。未来测量值的区间带必须用这个数。

::: algorithm alg:gpr-posterior (已知噪声值下的均值与方差)
对$A$做一次 Cholesky 分解约需$n^3/6$次乘法。之后每个均值需$n$次乘法，每个方差约需$n^2/2$次。代码取$m = 0$。

```go file=examples/P4/gaussproc/gaussproc.go region=posterior
// At returns the mean and the variance of X_s given the values y at the times
// p.t. Here p.L is the Cholesky factor of A, and p.alpha solves A alpha = y.
func (p *Posterior) At(s float64) (mean, variance float64) {
    c := make([]float64, len(p.t))
    for i, u := range p.t {
        c[i] = p.k(s, u)
        mean += c[i] * p.alpha[i]
    }
    variance = p.k(s, s)
    for _, w := range forward(p.L, c) {
        variance -= w * w
    }
    return mean, variance
}
```
:::

::: lean alg:gpr-posterior
:::

::: example ex:gpr-toy (五个观测)
取$m = 0$、$K(s, t) = e^{-(s - t)^2/2}$和$\sigma = 0.1$。构造的数据是时间$0.5$、$1.2$、$2.5$、$3.2$、$4$（@fig:gpr-posterior）处的值$0.6$、$1.1$、$0.2$、$-0.7$、$-0.5$。在数据点$1.2$处，均值为$1.09$，标准差为$0.10$。在两点之间，即$1.85$处，二者分别为$1.00$和$0.17$。在远离数据的时间$6$处，二者分别为$0.08$和$0.98$，几乎等于无数据时过程的值$0$和$1$。
:::

::: figure fig:gpr-posterior {fig=p4-gpr-posterior width=1.0}
@ex:gpr-toy的均值$\hat m_y$（实线），带宽为$1.96$个标准差的区间带$\sqrt{\hat K(s, s)}$，五个数据点，以及条件分布的三条模拟路径（细线），numpy种子$3$。区间带在数据附近较窄，在没有数据处张开。
:::

## 选择协方差

协方差有参数$\theta$，例如方差和长度。通常的选择是使密度对数在数据$y$处最大，即@eq:gpr-marginal，其中$A = A_\theta$。我们称它为$\theta$的对数似然。第一项奖励能解释数据的协方差。项$-\frac12 \ln \det A$惩罚能解释任何情况的协方差。在@ex:gpr-toy中，对数似然在长度$1$时为$-4.23$，在$0.1$时为$-5.78$，在$10$时为$-34.54$。

::: algorithm alg:gpr-fit (用似然拟合参数)
对数似然函数可能有多个局部最大值，因此该函数会从多个初始点开始搜索。`Minimize`是$-l$的一个拟牛顿下降法，其中$l$是对数似然函数。找到的最佳最大值未必是全局最大值。

```go file=examples/P4/gaussproc/gaussproc.go region=fit
    for r := 0; r < restarts; r++ { // the first start is the given one
        u := make([]float64, len(start))
        for i := range u {
            u[i] = math.Log(start[i])
            if r > 0 {
                u[i] += 2*rng.Float64() - 1
            }
        }
        if u, v := Minimize(f, u); v < best { // f(u) = -l(exp u)
            best, bestU = v, u
        }
    }
```
:::

::: lean alg:gpr-fit
:::

## 冒纳罗亚的记录

我们使用截至2015年12月的$694$个月数据，减去其均值$351.23$ ppm，并把2016年至2025年的$120$个月留作测试。协方差取自 Carl Rasmussen 和 Christopher Williams [@rasmussenwilliams2006, 第5.4.3节]。对于两个以年为单位的时间之差$d$，协方差为
$$ \theta_1^2 e^{-\frac{d^2}{2 \theta_2^2}} + \theta_3^2 \exp\Big( -\frac{d^2}{2 \theta_4^2} - \frac{2 \sin^2(\pi d)}{\theta_5^2} \Big) + \theta_6^2 \Big( 1 + \frac{d^2}{2 \theta_8 \theta_7^2} \Big)^{-\theta_8} + \theta_9^2 e^{-\frac{d^2}{2 \theta_{10}^2}} , $$ {#eq:gpr-mauna-loa}
带有方差为$\theta_{11}^2$的独立噪声。各项分别表示缓慢趋势、季节、几年内的不规则波动，以及持续数周的误差。前两项和最后一项分别是@prop:gpr-closure和@ex:gpr-four-covariances中的协方差函数。我们固定$\theta_8 = 1$。于是第三项是$\theta_6^2$乘以拉普拉斯分布的特征函数（@ex:chf-laplace-cauchy），所以@thm:gpr-spectral适用。当$\theta_8$自由时，对数似然上升缓慢，约增加$2$，而$\theta_8$趋于$0$。

`Fit`取$30$，从种子$1$开始，最终到达三个不同的局部最大值。对数似然在最佳者处为$-162.09$，由$5$个起点到达；在次优者处为$-162.27$，由$23$个起点到达；在第三处为$-180.17$。前两个主要差别在趋势。

| | 最佳最大值 | 次佳最大值 |
| --- | --- | --- |
| 趋势，大小$\theta_1$和长度$\theta_2$ | $195$ ppm，$127$ 年 | $60$ ppm，$36$ 年 |
| 季节、尺寸 $\theta_3$ 和长度 $\theta_4$ | $2.8$ ppm，$146$ 年 | $2.8$ ppm，$144$ 年 |
| 噪声 $\theta_{11}$ | $0.20$ ppm | $0.20$ ppm |
| 2016至2025年相对2015年的平均误差 | $2.30$ ppm | $0.98$ ppm |
| 落在$95$%区间带内的月数 | $120$个月中的$50$个 | $120$个月中的$117$个 |
| 2025年12月：误差，区间带的半宽 | $3.98$，$3.01$ ppm | $1.86$，$5.72$ ppm |
| 提前一个月的平均绝对误差 | $0.29$ ppm | $0.28$ ppm |

误差是测量值减去预测值，区间带针对带噪声的观测值。规则是取似然最高者。因此，我们在2015年末作出的预测是第一列，但它失败了（@fig:gpr-mauna-loa）。其平均误差高于第9.1节公式中的$2.03$ ppm。

::: figure fig:gpr-mauna-loa {fig=p4-gpr-mauna-loa width=1.0 panels=2}
用截至2015年12月的数据对2016年至2025年作预测，给出$95$%区间带和留出的月份（点）。(a) 在最佳最大值处，测量值从上方超出区间带。(b) 在次佳最大值处，区间带更宽，覆盖了$120$个月中的$117$个。
:::

为什么两个对过去解释得同样好的参数集对未来却给出不同预测？在第一个参数集中，趋势的长度为$127$年。它在十年内几乎不变，因此区间带保持较窄。在第二个参数集中，它可以在几十年内弯曲。$58$年的数据包含不到两个这样的长度，而对数似然相差$0.18$，不足以支持任何一方。

区间带把参数和减去的均值当作已知，因此它对如实反映疑虑而言太窄了。$120$个月也不能提供$120$个独立检验。各次预测的误差共享同一个趋势误差，所以在$120$次预测中有$117$次正确，接近一次幸运的试验。

预测下一个月是更好的检验。用2015年的参数，对每个留出的月份，我们以它之前的所有月份为条件。区间带的半宽为$0.58$ ppm，两列结果几乎相同：在$120$个月中分别有$107$个和$109$个落在区间带内，而预期约为$114$个。对于十年预测，答案取决于人们如何看待趋势。

::: check chk:gpr-regression
1. 同一时间做两次观测：即$t_1 = t_2$和$\sigma^2 = 0$。会出什么问题？这意味着什么？
2. 在@ex:gpr-toy中，预测在时间$100$时做了什么？
3. 为何预测值的方差无法表明一个值$y_i$是离群点？
:::
