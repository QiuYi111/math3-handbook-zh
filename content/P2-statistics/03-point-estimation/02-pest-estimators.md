---
title: 估计量
---

工厂按制造顺序给机器编号$1, 2, \dots, N$。萨拉看到五台机器，编号为14、61、33、87和52。工厂一共制造了多少台机器？有两种答案。这些编号在$1, \dots, N$上分布均匀，它们的平均数应接近中间值$\frac{N+1}{2}$。平均数是49.4，由此得到$2 \cdot 49.4 - 1 = 97.8$。或者，可以从最大的编号87出发。这五个编号把$1, \dots, N$分成若干段，87以上的一段应大约等于相邻编号之间的平均间隔。由此得到$87 + \frac{87}{5} - 1 = 103.4$。萨拉该信哪条规则？为了回答，我们把每条规则看成一个随机变量，考察它在所有可能出现的样本中表现如何。

## 估计量与偏差

::: definition def:pest-estimator (估计量)
设$\{P_\theta : \theta \in \Theta\}$是数据$X$的模型，$g(\theta)$是我们想知道的数。$g(\theta)$的**估计量**是用来猜$g(\theta)$的统计量$T = t(X)$。这里$t$是样本空间上已知的函数，不依赖于$\theta$。在观测到的数据处，$t(x)$的值就是估计值。
:::

::: lean def:pest-estimator
:::

定义的要求很少：常数$T = 7$也是一个估计量。估计量好不好，不在于定义，而在于$T$在每个$P_\theta$下的分布，第二章称之为$T$的抽样分布（@def:sdist-sampling-distribution）。$\theta$的估计量常写作$\hat\theta$，要表示样本大小$n$时写作$\hat\theta_n$。

::: definition def:pest-bias (偏差与无偏估计量)
设$T$是$g(\theta)$的估计量，对每个$\theta$都有$E_\theta |T| < \infty$。$T$的**偏差**是函数
$$ b_T(\theta) = E_\theta T - g(\theta) , \qquad \theta \in \Theta . $$
当$b_T(\theta) = 0$对每一个$\theta \in \Theta$成立时，估计量是**无偏的**。
:::

::: lean def:pest-bias
:::

::: example ex:pest-mean-variance-bias
设$X_1, \dots, X_n$是来自任意分布的样本，其均值为$\mu$，方差为$\sigma^2$。由@thm:linearity-expectation，样本均值$\bar X_n$满足$E \bar X_n = \mu$，因此它是$\mu$的无偏估计量。由@thm:variance-of-sum，它的方差为$\frac{\sigma^2}{n}$。

对于方差，令$W = \sum_{i=1}^n (X_i - \bar X_n)^2 = \sum_{i=1}^n X_i^2 - n \bar X_n^2$。由$E X_i^2 = \sigma^2 + \mu^2$和$E \bar X_n^2 = \frac{\sigma^2}{n} + \mu^2$（@prop:variance-formula），
$$ E W = n(\sigma^2 + \mu^2) - n \Big( \frac{\sigma^2}{n} + \mu^2 \Big) = (n - 1) \sigma^2 . $$
所以样本方差$S_n^2 = \frac{W}{n-1}$第1章的（@def:desc-sample-variance）是$\sigma^2$的无偏估计。$n$, $\hat\sigma_n^2 = \frac{W}{n}$的方差，其均值为$\frac{n-1}{n} \sigma^2$，偏差为$-\frac{\sigma^2}{n}$。它平均偏小。原因是这些偏差是相对于$\bar X_n$来取的，而$\mu$比它更接近数据。
:::

::: example ex:pest-uniform-max-bias
在$(0, \theta)$上的均匀模型中，最大观测值$M_n = \max_i X_i$绝不会超过$\theta$。所以$M_n < \theta$以概率1成立，从而$E_\theta M_n < \theta$：估计量$M_n$有偏。它的分布函数为$P_\theta(M_n \le m) = P_\theta(X_1 \le m)^n = (m/\theta)^n$（当$0 \le m \le \theta$时），所以$M_n$的密度为$\frac{n m^{n-1}}{\theta^n}$，而且
$$ E_\theta M_n = \int_0^\theta m \, \frac{n m^{n-1}}{\theta^n} \, dm = \frac{n}{n+1} \theta . $$
因此$\frac{n+1}{n} M_n$无偏。
:::

::: pitfall pit:pest-bias-not-invariant (对$\sigma^2$无偏，并不意味着对$\sigma$无偏)
若$T$是$\theta$的无偏估计，则$h(T)$一般不是$h(\theta)$的无偏估计。样本标准差$S_n = \sqrt{S_n^2}$对$\sigma$有偏。平方根是凹函数，所以由詹森不等式（@thm:jensen）得$E S_n \le \sqrt{E S_n^2} = \sigma$，只有$S_n$为常数时才取等号。对于大小为2的正态样本，$S_2 = |X_1 - X_2| / \sqrt 2$，且$E S_2 = \frac{2\sigma}{\sqrt{2\pi}} \approx 0.80\,\sigma$。
:::

## 均方误差

偏差衡量的是平均误差，但平均误差小，可能掩盖两个方向上的大误差。我们需要一种能同时兼顾两者的度量。

::: definition def:pest-mse (均方误差)
$g(\theta)$的估计量$T$的**均方误差**是函数
$$ \operatorname{MSE}_T(\theta) = E_\theta \big( T - g(\theta) \big)^2 , \qquad \theta \in \Theta . $$
:::

::: lean def:pest-mse
:::

$T$的方差开平方，就是$T$的标准误差。下一个定理把均方误差分成两部分：来自偏差的部分和来自方差的部分。

::: theorem thm:pest-bias-variance (偏差与方差)
如果 $E_\theta T^2 < \infty$，那么
$$ \operatorname{MSE}_T(\theta) = \operatorname{Var}_\theta T + b_T(\theta)^2 . $$
:::

::: proof
固定$\theta$，令$m = E_\theta T$。则$T - g(\theta) = (T - m) + b_T(\theta)$，其中$b_T(\theta) = m - g(\theta)$是一个数。平方后取平均：
$$ E_\theta (T - g(\theta))^2 = E_\theta (T - m)^2 + 2 b_T(\theta) \, E_\theta (T - m) + b_T(\theta)^2 . $$
中间项为0，因为 $E_\theta(T - m) = 0$。第一项是 $\operatorname{Var}_\theta T$（@def:variance）。
:::

::: lean thm:pest-bias-variance
:::

一个估计量可能以两种方式失败。它的取值可能偏离目标值，或者围绕其中心值分布过广。@fig:pest-bias-variance展示了四种情况。对于无偏估计量，均方误差等于方差。

::: figure fig:pest-bias-variance {fig=p2-pest-bias-variance width=1}
估计量$\theta = 0$的四种抽样密度，都是正态的，偏差为$b$，标准差为$s$。均方误差$s^2 + b^2$在$b = 0$时（$s = 0.3$）为0.09；在$b = 0.8$时（$s = 0.3$）为0.73；在$b = 0$时（$s = 0.8$）为0.64；在$b = 0.8$时（$s = 0.8$）为1.28。
:::

## 偏差与方差之争：估计正态方差

对于正态样本，$W = \sum_i (X_i - \bar X_n)^2$的分布是已知的。第二章证明了$W / \sigma^2$服从自由度为$n - 1$的卡方分布（@thm:sdist-normal-sample）。这是形状参数为$\frac{n-1}{2}$、速率参数为$\frac12$的伽马分布，所以由@thm:gamma-mean-variance得$E W = (n - 1)\sigma^2$和$\operatorname{Var} W = 2(n - 1)\sigma^4$。

::: proposition prop:pest-s2-mse (正态方差的估计量)
设$X_1, \dots, X_n$是正态样本，$n \ge 2$。对$d > 0$，令$V_d = W / d$。则
$$ \operatorname{MSE}_{V_d}(\sigma^2) = \frac{2(n - 1) + (n - 1 - d)^2}{d^2} \, \sigma^4 . $$
特别地，$S_n^2 = V_{n-1}$的均方误差为$\frac{2\sigma^4}{n-1}$，而$\hat\sigma_n^2 = V_n$的为$\frac{2n - 1}{n^2} \sigma^4$，更小。在所有$V_d$中，均方误差最小的是$\frac{2\sigma^4}{n+1}$，在$d = n + 1$处取得。
:::

::: proof
$V_d$的方差为$\frac{2(n-1)\sigma^4}{d^2}$，偏差为$\frac{(n-1)\sigma^2}{d} - \sigma^2 = \frac{(n - 1 - d)\sigma^2}{d}$。把方差和偏差的平方相加（@thm:pest-bias-variance）。求最小值时，令$u = \frac1d$。均方误差除以$\sigma^4$得
$$ 2(n - 1)u^2 + \big( (n - 1)u - 1 \big)^2 = (n^2 - 1) u^2 - 2(n - 1) u + 1 , $$
一个关于$u$的二次函数，在$u = \frac{n-1}{n^2 - 1} = \frac{1}{n+1}$处取得最小值，该值为$1 - \frac{n-1}{n+1} = \frac{2}{n+1}$。最后$\frac{2n-1}{n^2} < \frac{2}{n-1}$，因为$(2n - 1)(n - 1) = 2n^2 - 3n + 1 < 2n^2$。
:::

::: lean prop:pest-s2-mse
:::

取$n = 5$和$\sigma^2 = 4$，样本方差的均方误差为$\frac{2 \cdot 16}{4} = 8$，$\hat\sigma_5^2$的均方误差为$\frac{9 \cdot 16}{25} = 5.76$。有偏估计量约好28%。它接受一点偏差，换来的方差缩小为原来的$\big(\frac{n-1}{n}\big)^2$倍。@fig:pest-s2-mse展示了$n$从2到20时的这三种误差。

::: figure fig:pest-s2-mse {fig=p2-pest-s2-mse width=0.75}
$W/(n-1)$、$W/n$与$W/(n+1)$作为$\sigma^2 = 1$的估计量，在正态样本容量为$n = 2, \dots, 20$时的均方误差。除数$n + 1$在每种$n$情况下均为三者中最佳，而无偏除数$n - 1$则为最差。
:::

## 编号问题

我们回到萨拉的机器。在编号模型中，$n$个数是从$1, \dots, N$中不放回地抽出的。设$M$是抽到的最大编号，$\bar X$是这些编号的平均数。

::: proposition prop:pest-uniform-max (由最大值构造的估计量) {lean="none: needs the law of the maximum of a sample and of a sample without replacement; the proof is long"}
1. 在$(0, \theta)$上的均匀模型中，估计量$\frac{n+1}{n} M_n$无偏，均方误差为$\frac{\theta^2}{n(n+2)}$；$2 \bar X_n$也无偏，均方误差为$\frac{\theta^2}{3n}$。
2. 在编号模型中，$(1 + \frac1n) M - 1$和$2 \bar X - 1$是$N$的无偏估计量，其方差为
$$ \frac{(N - n)(N + 1)}{n(n + 2)} \qquad \text{and} \qquad \frac{(N - n)(N + 1)}{3n} . $$
:::

::: proof
1. $M_n$在@ex:pest-uniform-max-bias中的密度给出$E_\theta M_n^2 = \frac{n}{n+2} \theta^2$，所以
$$ \operatorname{Var}_\theta \Big( \frac{n+1}{n} M_n \Big) = \frac{(n+1)^2}{n^2} \cdot \frac{n \theta^2}{n+2} - \theta^2 = \frac{(n+1)^2 - n(n+2)}{n(n+2)} \, \theta^2 = \frac{\theta^2}{n(n+2)} . $$
在$(0, \theta)$上的均匀分布具有均值$\frac\theta2$和方差$\frac{\theta^2}{12}$（@prop:cl-uniform-facts），因此$2\bar X_n$的均值为$\theta$，方差为$\frac{4}{n} \cdot \frac{\theta^2}{12} = \frac{\theta^2}{3n}$。

2. 事件$\{M = m\}$表示$m$被抽出，其余$n - 1$个数来自$1, \dots, m - 1$，因此$P_N(M = m) = \binom{m-1}{n-1} / \binom{N}{n}$对$n \le m \le N$成立。由于$m \binom{m-1}{n-1} = n \binom{m}{n}$，且由帕斯卡三角形的“斜线求和法则”，$\binom{m}{n}$在$m = n, \dots, N$上的和是$\binom{N+1}{n+1}$，
$$ E_N M = \frac{n}{\binom Nn} \sum_{m=n}^N \binom mn = \frac{n \binom{N+1}{n+1}}{\binom Nn} = \frac{n(N+1)}{n+1} . $$
所以$(1 + \frac1n) M - 1 = \frac{n+1}{n} M - 1$的均值是$N$。同理，$m(m+1)\binom{m-1}{n-1} = n(n+1)\binom{m+1}{n+1}$给出$E_N M(M+1) = \frac{n(N+1)(N+2)}{n+2}$，经过一些代数运算可求得方差（@exr:pest-uniform-multiple）。对于均值，每个数在$1, \dots, N$上均匀分布，均值为$\frac{N+1}{2}$，方差为$\frac{N^2 - 1}{12}$。各次抽取并不独立，但每对数的协方差都相同，为$c$。如果把所有$N$个数都抽出，它们的和是常数$\frac{N(N+1)}{2}$，因此$0 = N \frac{N^2 - 1}{12} + N(N - 1)c$和$c = -\frac{N+1}{12}$。对于$n$次抽取，由@thm:variance-of-sum可得$\operatorname{Var}(n \bar X) = n \frac{N^2 - 1}{12} + n(n - 1)c = \frac{n(N + 1)(N - n)}{12}$，如同超几何分布的结论（@prop:dl-hypergeometric-mean-variance）。所以$\operatorname{Var}(2\bar X) = \frac{4}{n^2} \cdot \frac{n(N + 1)(N - n)}{12} = \frac{(N - n)(N + 1)}{3n}$。
:::

两个估计量都是无偏的，但$n \ge 2$时，由最大值得到的估计量方差更小，因为$n(n + 2) > 3n$。当$N = 100$、n = 5$n = 5$时，方差分别为$274.1$和$639.7$：标准误差约为17台和25台。@fig:pest-serial-numbers展示了两种精确的抽样分布。萨拉由最大值得到的估计值103.4是更好的估计。

::: figure fig:pest-serial-numbers {fig=p2-pest-serial-numbers width=1}
从$n = 5$个序号中估计$N = 100$的两个无偏估计量的精确抽样分布，以组距为10的直方图表示。估计量$\frac65 M - 1$（彩色）在119处有陡峭的边缘，标准误差为16.6。估计量$2\bar X - 1$（灰色）分布更宽，标准误差为25.3。
:::

## 用模拟评估估计量

大多数估计量没有现成的抽样分布公式，这时我们用模拟。我们从$P_\theta$中抽取许多个固定$\theta$的样本，对每个样本计算估计值，再把这些估计值与$g(\theta)$比较。由大数定律（@thm:strong-law），这些估计值的平均值收敛到偏差和均方误差。

::: algorithm alg:pest-mse (蒙特卡洛偏差与均方误差)
输入：$P_\theta$的抽样器，估计量$t$，样本量$n$，重复次数$R$，以及真实值$g(\theta)$。输出：偏差的估计值及其标准误差，以及均方误差的估计值及其标准误差。

1. 对$k = 1, \dots, R$，从$P_\theta$中抽取大小为$n$的样本$x^{(k)}$，并令$e_k = t(x^{(k)})$，$q_k = (e_k - g(\theta))^2$。
2. 计算$e_1, \dots, e_R$的平均值$\bar e$和样本方差$v_e$，以及$q_1, \dots, q_R$的平均值$\bar q$和样本方差$v_q$。
3. 返回偏差$\bar e - g(\theta)$，标准差$\sqrt{v_e / R}$；以及均方误差$\bar q$，标准差$\sqrt{v_q / R}$。
:::

程序包`examples/P2/estimate`用 Go 实现了这一功能。抽样器和估计量都是函数，`MonteCarlo`返回汇总结果。

```go file=examples/P2/estimate/estimate.go region=mse
e := make([]float64, reps)  // the estimates
sq := make([]float64, reps) // the squared errors
for k := range reps {
    e[k] = est(sample(rng, n))
    sq[k] = (e[k] - theta) * (e[k] - theta)
}
m, v := MeanVar(e)
mse, vsq := MeanVar(sq)
r := float64(reps)
return Result{Mean: m, Bias: m - theta, BiasSE: math.Sqrt(v / r), Var: v,
    MSE: mse, MSESE: math.Sqrt(vsq / r)}
```

标准误差来自中心极限定理（@thm:clt）应用于$R$个独立估计值。当$R = 200000$个大小为5的正态样本满足$\sigma^2 = 4$时，程序给出的均方误差为$7.88 \pm 0.04$（对应$S_5^2$），$5.70 \pm 0.02$（对应$\hat\sigma_5^2$），其中$\pm$表示一个标准误差。精确值为8和5.76。

::: check chk:pest-estimators
1. 设$X_1, X_2$是一个样本，均值为$\mu$。$\frac{X_1 + 3X_2}{4}$是否是$\mu$的无偏估计？它与$\bar X_2$相比，哪一个方差更小？
2. 一个估计量的偏差为0.2，标准误差为0.3。求它的均方误差。
3. 兰兰看到序号23、9、41。计算$N$的两个无偏估计值。
:::
