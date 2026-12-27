---
title: 高斯条件与卡尔曼滤波
---

对于高斯向量，每个条件期望都是仿射函数，每个条件分布都是高斯分布。因此几个均值和方差就能承载全部信息。先从一个样本开始。

## 分组样本

函数`BinnedRegression`以种子$2$生成$100\,000$对$(X, Y)$，它们是相关系数为$\rho = 0.8$的标准正态变量。它按$Y$把它们分入区间$[-2.5, -2), [-2, -1.5), \ldots, [2, 2.5)$，并对每个区间内的$X$求平均。以下是十个区间中的六个：

| $Y$ 的 bin | $[-2.5, -2)$ | $[-1.5, -1)$ | $[-0.5, 0)$ | $[0, 0.5)$ | $[1, 1.5)$ | $[2, 2.5)$ |
| --- | --- | --- | --- | --- | --- | --- |
| $Y$的平均值 | $-2.2145$ | $-1.2248$ | $-0.2456$ | $0.2470$ | $1.2226$ | $2.2049$ |
| $X$的平均值 | $-1.7659$ | $-0.9813$ | $-0.1968$ | $0.1943$ | $0.9680$ | $1.7775$ |
| $0.8 \times$ $Y$的平均值 | $-1.7716$ | $-0.9799$ | $-0.1965$ | $0.1976$ | $0.9781$ | $1.7639$ |

这些平均值沿着直线$x = 0.8 y$。P1 对二元正态密度求出了这条直线（@fig:ce-bvn-regression）。@fig:cexp-gaussian补充说，$X$在窄区间内的分布范围不随区间变化。

::: figure fig:cexp-gaussian {fig=p3-cexp-gaussian width=1.0 panels=2}
一个高斯对，带有 $\rho = 0.8$。 (a) $1000$ 指向 $(Y, X)$，即 $X$ 在 $Y$ 分箱中的平均值（大点），以及直线 $x = 0.8 y$。 (b) $100\,000$ 中满足 $0.95 \le Y < 1.05$ 的 $X$ 的直方图，以及具有均值 $0.8$ 和方差 $0.36$ 的正态密度曲线。
:::

## 定理

设$(X, Y)$是$\mathbb{R}^{1 + m}$（@def:lind-gaussian-vector）中的高斯向量，其中$X$为实数，且$Y = (Y_1, \ldots, Y_m)$。记$\mu_X$和$\mu_Y$为均值，$\Sigma_{YY}$为$Y$的协方差矩阵，$c \in \mathbb{R}^m$为分量为$c_j = \operatorname{Cov}(X, Y_j)$的向量。

::: proposition prop:cexp-gaussian (对高斯向量进行条件化)
设$\Sigma_{YY}$可逆，令$a = \Sigma_{YY}^{-1} c$，并令$v = \operatorname{Var} X - \langle a, c \rangle$。则

1. $\mathbb{E}[X \mid Y] = \mu_X + \langle a, Y - \mu_Y \rangle$;
2. 分布$N\big(\mu_X + \langle a, y - \mu_Y \rangle, v\big)$是$X$给定$Y = y$的正则条件分布。

此外，误差$W = X - \mathbb{E}[X \mid Y]$与$Y$独立，其分布为$N(0, v)$。
:::

::: proof
令$W = X - \mu_X - \langle a, Y - \mu_Y \rangle$。向量$(W, Y)$是$(X, Y)$的仿射像，所以由@prop:lind-gaussian-linear它是高斯的。它的均值为$(0, \mu_Y)$，且$\operatorname{Cov}(W, Y_j) = c_j - (\Sigma_{YY} a)_j = 0$。由@prop:lind-uncorrelated-independent，$W$与$Y$独立。它的方差为$\operatorname{Var} X - 2 \langle a, c \rangle + \langle a, \Sigma_{YY} a \rangle = \operatorname{Var} X - \langle a, c \rangle = v$。

1. 用$X = W + h(Y)$写出$h(y) = \mu_X + \langle a, y - \mu_Y \rangle$。由@prop:cexp-independent、$\mathbb{E}[W \mid Y] = 0$和$\mathbb{E}[h(Y) \mid Y] = h(Y)$得出。

2. 对于博雷尔集$A$和$B$，$(W, Y)$的乘积分布（@prop:indep-product-law）与托内利定理给出
$$ \mathbb{P}(X \in B, Y \in A) = \int_A \mathbb{P}\big(W + h(y) \in B\big) \, \mathbb{P}_Y(dy) . $$
$W + h(y)$的分布为$N(h(y), v)$，所以这就是@eq:cexp-regular。
:::

当$m = 1$且标准变量的相关系数为$\rho$时，我们得到$a = \rho$和$v = 1 - \rho^2$。当$\rho = 0.8$时，这就是表格中的直线和@fig:cexp-gaussian的方差$0.36$。条件方差$v$不依赖于$y$，除非$c = 0$，否则它小于$\operatorname{Var} X$。高斯测量总能有所帮助，而且无论测量值是多少，改善的幅度都一样。

第1部分说明的更多。由于$\mathbb{E}[X \mid Y]$关于$Y$是仿射的，@thm:cexp-l2-projection在$L^2(\sigma(Y))$上的投影与在由$1, Y_1, \ldots, Y_m$张成的$m + 1$维空间上的投影相同。对于高斯向量，最佳猜测就是最佳仿射猜测，而它可以由线性代数算出。

## 卡尔曼滤波

一个隐藏的量随机变化，我们在每一步带着噪声测量它：
$$ X_k = X_{k-1} + W_k , \qquad Y_k = X_k + V_k , \qquad k = 1, 2, \ldots $$
这里$X_0 \sim N(m_0, p_0)$、$W_k \sim N(0, q)$、$V_k \sim N(0, r)$，且$q, r > 0$，彼此独立。令$\mathcal{Y}_k = \sigma(Y_1, \ldots, Y_k)$，并令$\mathcal{Y}_0 = \{\emptyset, \Omega\}$。由$X_j$和$Y_j$组成的任意有限族都是独立正态变量的仿射像，因此是高斯向量。目标是求$X_k$给定$\mathcal{Y}_k$的条件分布。由@prop:cexp-gaussian可知它是$N(m_k, p_k)$，其中$m_k = \mathbb{E}[X_k \mid \mathcal{Y}_k]$，再加上一个数$p_k$。

::: proposition prop:cexp-kalman (卡尔曼递推)
令$p_k^- = p_{k-1} + q$，令$g_k = p_k^-/(p_k^- + r)$。则
$$ m_k = m_{k-1} + g_k (Y_k - m_{k-1}) , \qquad p_k = (1 - g_k) \, p_k^- . $$ {#eq:cexp-kalman}
:::

::: proof
假设$X_{k-1} - m_{k-1}$的均值为$0$，方差为$p_{k-1}$，且与$\mathcal{Y}_{k-1}$独立。这对$k = 1$成立。本证明的最后一步表明，$X_k - m_k$具有同样的三个性质，方差为$p_k$，因此归纳可以继续。

误差$e = X_k - m_{k-1} = (X_{k-1} - m_{k-1}) + W_k$的均值为$0$，方差为$p_k^-$。它与$Y_1, \ldots, Y_{k-1}$不相关，因为其中的两项都与它们独立。新息$I = Y_k - m_{k-1} = e + V_k$也与它们不相关，并且$\operatorname{Var} I = p_k^- + r$和$\operatorname{Cov}(e, I) = p_k^-$。

设$Z = m_{k-1} + g_k I$，它是$\mathcal{Y}_k$-可测的。则$X_k - Z = e - g_k I$的均值为$0$，它与$Y_1, \ldots, Y_{k-1}$不相关，且
$$ \operatorname{Cov}(e - g_k I, I) = p_k^- - g_k (p_k^- + r) = 0 . $$
由于$Y_k = I + m_{k-1}$，且$m_{k-1}$是$Y_1, \ldots, Y_{k-1}$的仿射函数，所以它也与$Y_k$不相关。向量$(X_k - Z, Y_1, \ldots, Y_k)$是高斯的，所以$X_k - Z$与$\mathcal{Y}_k$独立（@prop:lind-uncorrelated-independent）。由@prop:cexp-independent得$\mathbb{E}[X_k - Z \mid \mathcal{Y}_k] = 0$，因此$m_k = Z$。最后$p_k = \operatorname{Var}(e - g_k I) = p_k^- - 2 g_k p_k^- + g_k^2 (p_k^- + r) = (1 - g_k) p_k^-$。
:::

这一步分为两半。预测部分加上移动的方差$q$。更新部分把估计值朝测量值方向移动比例$g_k$，即增益；当预测不确定而测量精确时，增益很大。这就是把 P1 第8.5节中的传感器每步应用一次。@alg:cexp-kalman执行这一递推。

::: algorithm alg:cexp-kalman (一维卡尔曼滤波器)
```go file=examples/P3/condexp/condexp.go region=kalman
// Kalman runs the Kalman filter for the hidden walk X_k = X_{k-1} + W_k and
// the observations Y_k = X_k + V_k, with W_k ~ N(0, q), V_k ~ N(0, r) and
// X_0 ~ N(m0, p0), all independent. It returns the means m_k = E[X_k | Y_1,
// ..., Y_k] and the variances p_k of the conditional laws, for k = 1, ..., n.
func Kalman(y []float64, q, r, m0, p0 float64) (m, p []float64) {
    m = make([]float64, len(y))
    p = make([]float64, len(y))
    mean, v := m0, p0
    for k, obs := range y {
        v += q                   // predict: the law of X_k given Y_1, ..., Y_{k-1}
        g := v / (v + r)         // the gain
        mean += g * (obs - mean) // update with Y_k
        v *= 1 - g
        m[k], p[k] = mean, v
    }
    return m, p
}
```
:::

测试把递推与直接计算作比较。取$q = 1$、$r = 4$、$m_0 = 0$、$p_0 = 1$以及测量值$Y_1 = 1.3$、$Y_2 = -0.4$时，@eq:cexp-kalman给出$m_1 = 0.433333$、$p_1 = \frac43$和$m_2 = 0.126316$、$p_2 = \frac{28}{19} = 1.473684$。对向量$(X_2, Y_1, Y_2)$用@prop:cexp-gaussian直接计算，不用递推，也得到同样的数值。

方差$p_k$不依赖于测量值。它们收敛到$p \mapsto (p + q) r/(p + q + r)$的不动点，即$p^2 + qp - qr = 0$的正根。当$q = 1$且$r = 4$时，该不动点为$p_\infty = 1.5616$，增益为$0.3904$。@fig:cexp-kalman展示了一次运行。当种子为$3$、步数为$200$、初值为$X_0 = 0$即$m_0 = p_0 = 0$时，原始测量值的均方根误差为$1.9462$，接近$\sqrt{r} = 2$，而滤波器的是$1.3186$，接近$\sqrt{p_\infty} = 1.2496$。

::: figure fig:cexp-kalman {fig=p3-cexp-kalman width=1.0 panels=2}
卡尔曼滤波器用于 $q = 1$ 和 $r = 4$。（a）隐藏的行走路径 $X_k$（细线），测量值 $Y_k$（点），以及带有带宽 $m_k \pm 2\sqrt{p_k}$ 的估计值 $m_k$。（b）方差 $p_k$ 随 $k$ 变化的曲线，来自 $p_0 = 0$ 和来自 $p_0 = 10$ 的结果。两者均趋近于 $p_\infty = 1.5616$（虚线）。
:::

::: check chk:cexp-gaussian
1. 设$(X, Y)$服从高斯分布，均值为$\operatorname{Var} X = 4$、$\operatorname{Var} Y = 1$、$\operatorname{Cov}(X, Y) = 1$，均值为$0$。求$\mathbb{E}[X \mid Y]$及条件方差。
2. 在卡尔曼滤波中，当$r \to 0$趋近于什么时，$g_k$和$m_k$的极限是什么？
3. 证明对每个$k \ge 1$成立$p_k \le r$。
:::
