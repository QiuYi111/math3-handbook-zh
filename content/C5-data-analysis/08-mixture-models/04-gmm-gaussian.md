---
title: 高斯混合模型的EM算法
---

对于高斯混合模型，E步是贝叶斯公式@eq:gmm-responsibility，M步也有闭式解。

## M 步

对于给定的责任值$\gamma_{ij}$，M步最大化@eq:gmm-q-mixture，其中满足$\gamma_{ij} \ge 0$和$\sum_j \gamma_{ij} = 1$；再令$N_j = \sum_i \gamma_{ij}$，因此$N_1 + \dots + N_k = n$。

::: theorem thm:gmm-m-step (高斯混合模型的M步) {lean="none: this library has only the formula for the weights, not for the means and the covariances"}
设 $N_j > 0$ 对所有 $j$ 成立，并定义
$$ \hat\pi_j = \frac{N_j}{n} , \qquad \hat\mu_j = \frac{1}{N_j} \sum_{i=1}^{n} \gamma_{ij} x_i , \qquad \hat\Sigma_j = \frac{1}{N_j} \sum_{i=1}^{n} \gamma_{ij} (x_i - \hat\mu_j)(x_i - \hat\mu_j)^{\mathsf T} . $$ {#eq:gmm-m-step}
如果每一个$\hat\Sigma_j$都是正定的，则$\hat\theta$是@eq:gmm-q-mixture的唯一最大值点。
:::

::: proof
函数 @eq:gmm-q-mixture 由 $\sum_j N_j \log \pi_j$ 这一只依赖于权重的项和各成分各自的一项 $Q_j(\mu_j, \Sigma_j) = \sum_i \gamma_{ij} \log f(x_i; \mu_j, \Sigma_j)$ 组成。三部分都用不等式 $\log u \le u - 1$（对 $u > 0$ 成立，且仅当 $u = 1$ 时取等号）。

权重。设$\pi_1, \dots, \pi_k > 0$加起来等于1。则
$$ \sum_j N_j \log \pi_j - \sum_j N_j \log \hat\pi_j = \sum_j N_j \log \frac{\pi_j}{\hat\pi_j} \le \sum_j N_j \Big( \frac{\pi_j}{\hat\pi_j} - 1 \Big) = n \sum_j \pi_j - n = 0 , $$
这是因为 $N_j / \hat\pi_j = n$。取等号需要$\pi_j = \hat\pi_j$对所有$j$成立。

均值。固定 $j$ 和一个正定矩阵 $\Sigma$，并定义 $A = \Sigma^{-1}$。由于 $\sum_i \gamma_{ij} (x_i - \hat\mu_j) = 0$，展开 $x_i - \mu = (x_i - \hat\mu_j) + (\hat\mu_j - \mu)$ 得到
$$ \sum_i \gamma_{ij} (x_i - \mu)^{\mathsf T} A (x_i - \mu) = \sum_i \gamma_{ij} (x_i - \hat\mu_j)^{\mathsf T} A (x_i - \hat\mu_j) + N_j (\hat\mu_j - \mu)^{\mathsf T} A (\hat\mu_j - \mu) . $$
最后一项为正，除非 $\mu = \hat\mu_j$。因此，对于每一个 $\Sigma$，$Q_j(\mu, \Sigma)$在 $\mu = \hat\mu_j$处取得最大值。

协方差。在$\mu = \hat\mu_j$处写出$S = \hat\Sigma_j$。二次型是迹，$\sum_i \gamma_{ij} (x_i - \hat\mu_j)^{\mathsf T} \Sigma^{-1} (x_i - \hat\mu_j) = N_j \operatorname{tr}(\Sigma^{-1} S)$，所以
$$ Q_j(\hat\mu_j, \Sigma) = -\frac{N_j}{2} \big( g(\Sigma) + p \log(2\pi) \big) , \qquad g(\Sigma) = \log\det\Sigma + \operatorname{tr}(\Sigma^{-1} S) . $$
我们来证明 $g(\Sigma) > g(S)$ 对任意 $\Sigma \ne S$ 成立。设 $B = S^{1/2} \Sigma^{-1} S^{1/2}$，它是一个对称正定矩阵，特征值为 $\lambda_1, \dots, \lambda_p > 0$。则 $\operatorname{tr} B = \operatorname{tr}(\Sigma^{-1} S)$ 且 $\det B = \det S / \det \Sigma$，所以
$$ g(\Sigma) - g(S) = \operatorname{tr} B - \log\det B - p = \sum_{l=1}^{p} (\lambda_l - \log \lambda_l - 1) \ge 0 . $$
取等号需要$\lambda_l = 1$对所有$l$成立，即$B = I$，也就是$\Sigma = S$。
:::

当每个$\gamma_{ij}$为0或1时，M步给出每个聚类的样本均值和样本协方差，除数为$N_j$。

如果一个成分包含的不同点少于$p + 1$个，它的$\hat\Sigma_j$就是奇异的。下界处理了这种情况：M步之后，我们写$\hat\Sigma_j = U \Lambda U^{\mathsf T}$，并把每个小于$\varepsilon$的特征值提高到$\varepsilon$。@exr:gmm-m-step-calculus还表明，这个矩阵在所有特征值都不小于$\varepsilon$的协方差矩阵中最大化了$Q_j$，因此@thm:gmm-em-ascent仍然成立。

## 算法

密度值可能下溢，因此E步使用$a_{ij} = \log \pi_j + \log f(x_i; \mu_j, \Sigma_j)$来自$\Sigma_j$的Cholesky因子，采用log sum exp$\ell_i = \log \sum_j e^{a_{ij}}$，并先取出最大值$a_{ij}$，再进行$\gamma_{ij} = e^{a_{ij} - \ell_i}$。

::: algorithm alg:gmm-em (高斯混合模型的EM算法)
1. 点$x_1, \dots, x_n$，起点$\theta_0$，地板$\varepsilon$，容差$\tau$以及步长上限$T$
2. E 步：由 $\theta_0$通过对数-和-指数法计算 $\gamma_{ij}$ 和 $\ell_0 = \ell(\theta_0)$。
3. 对于$t = 1, \dots, T$：
4. | M步：由@eq:gmm-m-step计算$\hat\pi_j$、$\hat\mu_j$和$\hat\Sigma_j$，并将每个$\hat\Sigma_j$中低于$\varepsilon$的特征值提升到$\varepsilon$
5. | E 步：由新的参数 $\hat\theta$通过对数-和-指数法计算 $\gamma_{ij}$ 和 $\ell_t = \ell(\hat\theta)$
6. | 若 $\ell_t - \ell_{t-1} < \tau$: 返回 $\hat\theta$ 和 $\gamma$
7. 返回 $\hat\theta$ 和 $\gamma$
:::

Go程序的循环：

```go file=examples/C5/mixture/mixture.go region=gmm-em
m := m0
gamma, ll := EStep(X, m)
trace := []float64{ll}
for t := 1; t <= iters; t++ {
    m = MStep(X, gamma, floor) // the M step
    gamma, ll = EStep(X, m)    // the E step, which also gives the log-likelihood
    trace = append(trace, ll)
    if ll-trace[t-1] < tol {
        return m, trace, t
    }
}
```

每步耗费$O(nkp^2 + kp^3)$次运算。该包初始时采用k-means++初始化的均值（@alg:kmc-plusplus），每个协方差等于所有数据的协方差，且权重相等。

## 老忠实喷泉在二维空间中

有221次测得持续时间的喷发，对应点$x_i \in \mathbb{R}^2$：喷发前的等待时间及其持续时间，单位为分钟。

@fig:gmm-steps依据均值$(50, 5.45)$和$(70, 3.70)$，推导出$k = 2$的一次运行结果。

::: figure fig:gmm-steps {fig=c5-gmm-steps width=0.95}
使用 $k = 2$ 对老忠实间歇泉 221 次观测喷发的数据进行 EM 分析，以等待时间（分钟）为变量。四个子图展示了在第 3、10 和 21 步迭代后的起始状态和拟合结果，分别对应 $\ell = -1262.39$、$-1108.49$、$-1054.88$ 和 $-1046.39$。每个椭圆表示某一成分均值的马氏距离为 2 的点集，基于该成分的协方差矩阵。两种颜色显示了每个子图中拟合得到的硬聚类。起始状态的椭圆超出图框范围。
:::

拟合的组成部分是
$$ \pi_1 = 0.3706 , \quad \mu_1 = (83.98, 1.97) , \qquad \pi_2 = 0.6294 , \quad \mu_2 = (65.20, 4.38) . $$
第一个分量保存了短暂喷发，发生在长时间等待之后。第二个分量保存了持续喷发，发生在任意长度的等待之后。

在@fig:gmm-responsibilities中，没有点在0.1到0.9之间承担责任，硬聚类分别包含82次和139次喷发。关于线上的等待情况，299个点中有19个存在不确定性：持续时间区分了不同种类。

::: figure fig:gmm-responsibilities {fig=c5-gmm-responsibilities width=0.95}
对221次观测喷发进行两次$k = 2$成分拟合，马哈拉诺比斯距离椭圆为2。每个点根据其对第一成分的责任度着色，责任度对应较长平均等待时间的成分。左图：20次运行中的最佳结果，包含$\ell = -1046.39$。右图：一个局部最大值，包含$\ell = -1094.62$，其中7次运行达到该结果。它按等待时间将喷发分为两组，其均值分别为$(82.01, 2.85)$和$(55.63, 4.55)$。
:::

::: check chk:gmm-gaussian
1. 直线上有三个点，它们在第一组件上的责任分别为 1、0.5 和 0，对应的值为 0、2 和 4。$N_1$和$\hat\mu_1$分别是多少？
2. 为什么E步以先取出最大的$a_{ij}$来计算$\log \sum_j e^{a_{ij}}$？
3. 在证明@thm:gmm-m-step时，哪个矩阵在最大情况下所有特征值都等于1？
:::
