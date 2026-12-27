---
title: 蒙特卡洛估计及其误差
---

模拟通常以一个数值结束：一个均值、一个概率或一个积分。第10章通过样本均值来估算这些数值，并利用有界变量的霍夫丁不等式给出误差范围（@alg:monte-carlo）。第11章则给出了更精确的误差范围，基于中心极限定理（@ex:clt-monte-carlo）。

## 估计量及其误差

::: definition def:monte-carlo-estimator (蒙特卡洛估计量)
设$X_1, X_2, \dots$独立，且各自服从$X$的分布；设$h$是一个函数，满足$\mathbb{E}[h(X)^2] < \infty$。由$n$个样本得到的$\theta = \mathbb{E}[h(X)]$的**蒙特卡洛估计量**为
$$ \hat\theta_n = \frac1n \sum_{k=1}^{n} h(X_k) . $$
以样本方差$s_n^2 = \frac{1}{n - 1} \sum_{k=1}^{n} \big( h(X_k) - \hat\theta_n \big)^2$计，数$s_n / \sqrt n$是该估计量的[标准误]{.idx}。
:::

::: lean def:monte-carlo-estimator
:::

这个估计量适用于很多情形。概率$\mathbb{P}(X \in A)$是$h = \mathbf{1}_A$的均值。积分$\int_0^1 h(u) \, du$是$\mathbb{E}[h(U)]$，其中$U$服从均匀分布。

::: theorem thm:monte-carlo-error (蒙特卡洛估计的误差)
设$\hat\theta_n$为$\theta = \mathbb{E}[h(X)]$的蒙特卡洛估计量，且设$\sigma^2 = \operatorname{Var}(h(X))$。则：

1. $\mathbb{E}[\hat\theta_n] = \theta$ 和 $\operatorname{Var}(\hat\theta_n) = \sigma^2 / n$。
2. 当$n \to \infty$时，$\hat\theta_n \to \theta$几乎必然成立。
3. 若$\sigma > 0$，则对每个$z > 0$，
$$ \mathbb{P}\Big( |\hat\theta_n - \theta| \le z \frac{\sigma}{\sqrt n} \Big) \to 2\Phi(z) - 1 \quad \text{as } n \to \infty . $$
:::

::: proof
变量$Y_k = h(X_k)$相互独立，且各自服从$h(X)$的分布（@prop:jd-functions-independent），均值为$\theta$，方差为$\sigma^2$。第 1 部分用期望的线性性和@thm:variance-of-sum：对独立变量有$\operatorname{Var}(\hat\theta_n) = \frac{1}{n^2} \cdot n \sigma^2$。第 2 部分对$Y_k$使用强大数定律（@thm:strong-law）。第 3 部分中，标准化和$Z_n = \sqrt n (\hat\theta_n - \theta) / \sigma$依分布收敛到$\mathcal N(0, 1)$，依据是@thm:clt。由于$\Phi$连续，$\mathbb{P}(-z \le Z_n \le z) \to \Phi(z) - \Phi(-z) = 2\Phi(z) - 1$。
:::

::: lean thm:monte-carlo-error
:::

实际上$\sigma$是未知的，程序用$s_n$代替它。这时区间$\hat\theta_n \pm 1.96 \, s_n / \sqrt n$具有渐近置信水平$0.95$，正如@def:confidence-interval及其后的注记所述。

该定理推出三个事实，它们决定了模拟的实践方式。

- 误差以$1/\sqrt n$的速度下降。多得到一位正确数字，需要 100 倍的样本量。
- 这个常数是单个样本的标准差$\sigma$。若要使误差减半，可以取四倍的样本，或找一个均值相同、标准差减半的变量。
- 这个速率与维数无关。在$d$维网格上有$n$个点，对光滑函数作黎曼和，误差量级为$n^{-1/d}$，而蒙特卡洛方法的误差量级始终是$n^{-1/2}$。

`examples/P1/sampling`中的函数`MonteCarlo`和`estimate`计算估计值及其标准误。

::: example ex:sim-mc-exp (一个实例：e^U 的均值)
估计 $\theta = \mathbb{E}[e^U] = \int_0^1 e^u \, du = e - 1 \approx 1.718282$。一个样本的方差是
$$ \sigma^2 = \mathbb{E}[e^{2U}] - (e - 1)^2 = \frac{e^2 - 1}{2} - (e - 1)^2 \approx 0.242036 , $$
所以$\sigma \approx 0.49197$。该程序包的测试给出：

| $n$ | 估计值 | 标准误差 $s_n / \sqrt n$ | $\sigma / \sqrt n$ | 误差 |
|---:|---:|---:|---:|---:|
| $10^2$ | $1.69760$ | $0.05101$ | $0.04920$ | $-0.02068$ |
| $10^3$ | $1.74727$ | $0.01541$ | $0.01556$ | $0.02899$ |
| $10^4$ | $1.70776$ | $0.00487$ | $0.00492$ | $-0.01053$ |
| $10^5$ | $1.71917$ | $0.00156$ | $0.00156$ | $0.00088$ |
| $10^6$ | $1.71887$ | $0.00049$ | $0.00049$ | $0.00058$ |

标准误差与$\sigma / \sqrt n$很接近，即使在$n = 100$时也是如此。误差与标准误差大小相当，有时达到它的两倍，如$n = 10^3$和$n = 10^4$的情况：正态变量超出$2$个标准差的概率为$0.046$。
:::

## 多少个样本

在进行长时间计算之前，先做一次短时间运行，以估计$\sigma$。要达到 95% 置信区间的半宽$\varepsilon$，解方程$1.96 \, \sigma / \sqrt n = \varepsilon$：
$$ n = \Big( \frac{1.96 \, \sigma}{\varepsilon} \Big)^2 . $$
对于一个概率 $p = 10^{-6}$，$\sigma \approx 10^{-3}$，相对误差为10%（$\varepsilon = 10^{-7}$）需要 $3.84 \cdot 10^8$个样本。稀有事件需采用下一部分或 @exr:sim-importance中的方法。

## 对偶变量法

常数$\sigma$是各种方差缩减方法的目标。第一种方法把均匀数用两次。若$U$服从均匀分布，则$1 - U$也服从均匀分布（@prop:cl-uniform-facts）。所以$h(U)$和$h(1 - U)$的均值都是$\theta$，它们的平均值也是
$$ A = \frac{h(U) + h(1 - U)}{2} . $$
这两项相关。当$h$递增时，较大的$h(U)$伴随较小的$h(1 - U)$，误差部分抵消。

::: proposition prop:sim-antithetic (对偶变量对)
设$U$在$(0, 1)$上服从均匀分布，设$h$为满足$\mathbb{E}[h(U)^2] < \infty$、$\sigma^2 = \operatorname{Var}(h(U))$的函数，设$\rho$为$h(U)$与$h(1 - U)$的相关系数。则
$$ \operatorname{Var}(A) = \frac{\sigma^2}{2} (1 + \rho) . $$
如果$h$是单调的，则$\rho \le 0$，因此$\operatorname{Var}(A) \le \frac{\sigma^2}{2}$。
:::

::: proof
变量$h(U)$和$h(1 - U)$具有相同的分布，因此具有相同的方差$\sigma^2$。由@thm:variance-of-sum可知，
$$ \operatorname{Var}(A) = \frac14 \big( \sigma^2 + \sigma^2 + 2 \rho \sigma^2 \big) = \frac{\sigma^2}{2} (1 + \rho) . $$
我们留待单调$h$到@exr:sim-antithetic-monotone的证明给$\rho \le 0$。
:::

::: lean prop:sim-antithetic
:::

一对点需要计算两次$h$。公平的比较对象是两个独立样本的均值，其方差为$\frac{\sigma^2}{2}$。所以对偶变量对把方差乘以因子$1 + \rho$；它恰在$\rho < 0$时有用。对于远离单调的函数$h$，这种方法可能变差：例如$h(u) = (u - \frac12)^2$时$h(1 - u) = h(u)$，$\rho = 1$。

对于$h(u) = e^u$，积为$h(U) h(1 - U) = e$，是一个常数。所以
$$ \operatorname{Cov}\big(e^U, e^{1-U}\big) = e - (e - 1)^2 \approx -0.234211 , \qquad \rho \approx \frac{-0.234211}{0.242036} \approx -0.968 . $$
一对的方差是$\frac{0.242036}{2} \cdot 0.0323 \approx 0.00391$，而两个独立样本的方差是$0.121018$：约为 31 倍。

## 控制变量法

第二种方法使用一个已知均值的变量。设$c(X)$为这样的变量，其已知均值为$\mu_c = \mathbb{E}[c(X)]$。对于每个数$b$，
$$ h(X) - b \big( c(X) - \mu_c \big) $$
具有均值 $\theta$。由 @prop:jd-covariance-rules可知其方差为
$$ v(b) = \sigma^2 - 2b \operatorname{Cov}(h, c) + b^2 \operatorname{Var}(c) , $$
其中$h$和$c$代表$h(X)$和$c(X)$。关于$b$的二次函数在
$$ b^* = \frac{\operatorname{Cov}(h, c)}{\operatorname{Var}(c)} , \qquad v(b^*) = \sigma^2 \big( 1 - \rho_{hc}^2 \big) , $$ {#eq:sim-control}
其中$\rho_{hc}$是$h(X)$和$c(X)$的相关系数（@exr:sim-control-optimal）。与$h$强相关的控制变量（不论正相关还是负相关）能消去大部分方差。程序不知道$b^*$，而是用样本协方差和样本方差来估计它。程序包中的函数`Control`就是这样做的。

对$h(u) = e^u$取$c(u) = u$，此时$\mu_c = \frac12$、$\operatorname{Var}(c) = \frac1{12}$。于是$\operatorname{Cov}(e^U, U) = \mathbb{E}[U e^U] - \frac{e - 1}{2} = 1 - \frac{e-1}{2} \approx 0.140859$，所以$b^* \approx 1.690$、$\rho_{hc}^2 \approx 0.9837$。方差因子缩小到$1 / (1 - 0.9837) \approx 61$。

::: pitfall pit:sim-dependent-error (相关样本的标准误)
标准误差$s_n / \sqrt n$假设样本相互独立。反向配对的两个数值是相关的，因此程序必须从$n/2$对均值计算标准误差，而不是从$n$个数值计算，正如函数`Antithetic`所做。在@sec:sim-metropolis中，马尔可夫链的状态也是如此，其误差可能比$s_n / \sqrt n$大很多倍。
:::

::: check chk:sim-monte-carlo
1. 一组$10^4$个样本得到$\hat\theta = 3.2$和$s = 2$。求95%的置信区间。需要多少个样本，半宽才能达到$0.01$？
2. 用反向配对法估计$\int_0^1 \sqrt{u} \, du$。它的方差比独立抽样小吗？为什么？
3. 对于$h(u) = e^u$，控制变量$c(u) = u$去掉了98%的方差。控制变量$c(u) = 1 - u$去掉了多大比例的方差？
:::
