---
title: 计算估计量
---

到目前为止的模型中，似然方程都有闭式解。大多数模型并非如此。伽马分布的形状、柯西分布的位置以及混合模型的权重都需要数值方法。本节把N1（@def:newton-iteration）中的牛顿法用于得分函数，并使用一种统计变体。

## 牛顿法和Fisher评分法

为解$S_n(\theta) = 0$，牛顿法在当前点$\theta_k$附近用切线代替$S_n$，再移到该切线的根：
$$ \theta_{k+1} = \theta_k - \frac{S_n(\theta_k)}{S_n'(\theta_k)} = \theta_k + \frac{S_n(\theta_k)}{-\ell_n''(\theta_k)} . $$
在满足$\ell_n'' < 0$的根附近，收敛是二次的（@thm:newton-quadratic）。远离根时，步长可能走错方向或太大。两个改动让方法更安全。一是只有步长不降低$\ell_n$时才采用，否则就不断减半。二是把随机曲率$-\ell_n''(\theta_k)$换成它的期望$I_n(\theta_k)$，后者为正。

::: algorithm alg:mle-newton (牛顿法与费舍尔打分法用于最大似然估计（MLE）)
输入：对数似然$\ell_n$及其一阶、二阶导数，起点$\theta_0$，容差$\tau$，以及可选的信息$I_n$。输出：得分接近0的点。

1. 令$k = 0$。
2. 计算 $\ell_n(\theta_k)$、$S_n(\theta_k)$ 和 $\ell_n''(\theta_k)$。
3. 若给定$I_n$，则设定$d = \frac{S_n(\theta_k)}{I_n(\theta_k)}$（评分）。否则，若$\ell_n''(\theta_k) < 0$，则设定$d = -\frac{S_n(\theta_k)}{\ell_n''(\theta_k)}$（牛顿法）。否则设定$d = S_n(\theta_k)$，即一个上升步长。
4. 当$\ell_n(\theta_k + d) < \ell_n(\theta_k)$时，减半$d$，最多40次。
5. 设定$\theta_{k+1} = \theta_k + d$。若$|d| < \tau$，则停止并返回$\theta_{k+1}$。否则将$k$加 1，并回到第 2 步。
:::

步骤$\theta_{k+1} = \theta_k + \frac{S_n(\theta_k)}{I_n(\theta_k)}$是 **Fisher 评分**。由于$I_n > 0$，该步骤总是沿着评分函数上升到更大的似然值。包`examples/P2/mle`在一个循环中实现了这两种方法：

```go file=examples/P2/mle/mle.go region=newton
p := Path{Theta: []float64{theta0}}
theta := theta0
for range maxIter {
    l, s, h := f(theta)
    var d float64
    switch {
    case info != nil:
        d = s / info(theta) // Fisher scoring
    case h < 0:
        d = -s / h // Newton
    default:
        d = s // no curvature to use: go uphill
    }
    for k := 0; k < 40; k++ { // halve the step until l does not fall
        if l2, _, _ := f(theta + d); l2 >= l {
            break
        }
        d /= 2
    }
    theta += d
    p.Theta = append(p.Theta, theta)
    if math.Abs(d) < tol {
        p.Converged = true
        break
    }
}
return p
```

函数`f`在一点上返回$\ell_n$、$S_n$和$\ell_n''$，而`info`是信息函数或`nil`。在指数族中，两种方法相同。

::: proposition prop:mle-fisher-scoring (评分在指数族中是牛顿法。)
在自然形式的一参数指数族中，对每一个样本和每一个$-\ell_n''(\eta) = I_n(\eta)$都有$\eta$。因此费舍尔打分法和牛顿法的步骤相同。
:::

::: proof
相差一个常数，$\ell_n(\eta) = \eta \sum_i T(x_i) - nA(\eta)$，因此$-\ell_n''(\eta) = nA''(\eta)$，它与数据无关。其均值就是它本身，并且由@thm:mle-information-identity可得$I_n(\eta) = -E_\eta \ell_n''(\eta) = nA''(\eta)$。
:::

::: lean prop:mle-fisher-scoring
:::

## 伽马律的形状

::: example ex:mle-gamma-shape
设$x_1, \dots, x_n$是来自伽马分布的一个样本，其形状参数为$a$，速率参数为$b$（@def:gamma-law），密度为$\frac{b^a}{\Gamma(a)} x^{a-1} e^{-bx}$。令$m = \bar x$和$\bar g = \frac1n \sum_i \ln x_i$。则
$$ \frac1n \ell_n(a, b) = a \ln b - \ln\Gamma(a) + (a - 1)\bar g - b m . $$
对于固定的$a$，它在$b = \frac am$处取得最大值。将此结果代回，并除以$n$，得到关于形状$a$的函数：
$$ p(a) = a \ln\frac am - \ln\Gamma(a) + (a - 1)\bar g - a , \qquad p'(a) = \ln a - \psi(a) - c , $$
其中用到$c = \ln m - \bar g$和 digamma 函数$\psi = \frac{\Gamma'}{\Gamma}$。由于$p''(a) = \frac1a - \psi'(a) < 0$，方程$p'(a) = 0$至多有一个根，并且没有公式能给出它。常数$c$由 Jensen 不等式可知为正，除非所有$x_i$都相等。
:::

@fig:mle-newton在$p'$上对$c = 0.2$运行牛顿法。迭代值从根的一侧向其上升，在接近终点时每一步的误差大致被平方：2.507 之后依次是 2.6461、2.65482 和 2.654851。好的起点能省去几步。矩估计法给出$\frac{m^2}{v}$，其中$v$是以$n$为除数的方差，这个值通常很接近。

::: figure fig:mle-newton {fig=p2-mle-newton width=1}
伽马形状的牛顿法：$g(a) = \ln a - \psi(a) - 0.2$。每一步都沿切线方向走向横轴。从$a_0 = 0.5$出发，迭代值为 0.865、1.406、2.042、2.507，它们上升趋向根$\hat a = 2.655$而不越过它，因为$g$是凸且递减的。
:::

该包用递推式$\psi(x) = \psi(x+1) - \frac1x$和$\psi'(x) = \psi'(x+1) + \frac{1}{x^2}$计算$\psi$和$\psi'$，直到$x \ge 10$，然后用它们的渐近级数计算。`GammaFit`从矩估计开始。在 500 个按形状 2.5、速率 1.5 模拟出的数据上，它需要 4 步牛顿迭代，返回$\hat a = 2.623$和$\hat b = \frac{\hat a}{m} = 1.605$。这里$p''$在数据上只依赖于$a$，正如@prop:mle-fisher-scoring中那样，测试检验了评分法与牛顿法走到相同的路径。

## 多个局部最大值

::: example ex:mle-cauchy
兰兰有六个来自柯西分布（@def:cauchy-law）的测量值，该分布的未知中心为$\theta$，尺度参数为1：$-5.1$，$-4.3$，$0.2$，$0.9$，$6.4$和$7.0$。对数似然函数（忽略一个常数）是
$$ \ell(\theta) = -\sum_{i=1}^6 \ln\big(1 + (x_i - \theta)^2\big) . $$
@fig:mle-cauchy显示了三个局部极大值，分别在$-4.21$、$0.509$和$6.343$附近，每一对数据点附近各有一个。中间那个是全局极大值，其值为$\ell = -14.24$。从$\theta_0 = 9$开始的牛顿法停在$6.343$，此时$\ell = -17.06$。从$I_6 = 6 \cdot \frac12 = 3$开始做 Fisher 评分也是如此。从样本中位数$0.55$出发，两种方法都到达$0.509$。
:::

::: figure fig:mle-cauchy {fig=p2-mle-cauchy width=1}
六个观测值分成三对时，柯西分布中心的对数似然函数。它有三个局部极大值，分别在$-4.21$、$0.51$和$6.34$处；只有中间那个是最大似然估计。
:::

两种方法都能找到一个点，使得评分函数为 0 且$\ell$在该点仍是局部最大。两者都无法判断该点是否为全局最大值。对柯西位置模型，即使数据更多，这个问题也不会消失。James Reeds 在 1985 年证明，非全局的局部极大值个数在$n \to \infty$时近似服从均值为$\frac1\pi$的泊松分布[@reeds1985]。所以在大约$1 - e^{-1/\pi} \approx 27\%$的大样本中，总会有某处出现一个假峰值。

::: pitfall pit:mle-local-maximum (评分函数的根不一定是最大似然估计值。)
求解$S_n(\theta) = 0$的程序返回一个临界点，它可能是局部最大值、局部最小值，也可能是全局最大值。从一个相合估计量出发，例如位置模型的中位数或矩估计量，@sec:mle-asymptotic中的理论适用于它附近的根。起点不确定时，可多试几个起点，并比较各根处$\ell_n$的值。
:::

## 初识EM算法

有些似然函数之所以难算，是因为一部分数据缺失。在混合模型中，每个观测值来自若干组中的某一组，而组别没有被记录。考虑两个正态分布，其中心$\mu_1$和$\mu_2$已知，方差为 1，第一组的权重$w$未知，于是$f(x; w) = w \, \varphi(x - \mu_1) + (1 - w) \, \varphi(x - \mu_2)$，其中$\varphi$是标准正态密度。如果组别已知，$w$的最大似然估计就是第一组观测值所占的比例。EM 算法把每个未知的组标签替换为在当前猜测$w_k$下它的条件概率：
$$ r_i = \frac{w_k \, \varphi(x_i - \mu_1)}{w_k \, \varphi(x_i - \mu_1) + (1 - w_k) \, \varphi(x_i - \mu_2)} , \qquad w_{k+1} = \frac1n \sum_{i=1}^n r_i . $$
第一步计算缺失标签的期望（E），第二步最大化补全后数据的似然（M）。Arthur Dempster、Nan Laird 和 Donald Rubin 在 1977 年给出了该方法的一般形式，并证明了每一步都不会使似然减小[@dempster1977]。EM 在最大值附近比牛顿法慢，但每一步都很简单，并且不需要额外规则就能使$w$保持在$[0, 1]$内。

::: check chk:mle-computing
1. 对于总和为$T$的泊松计数，从$\lambda_0$出发分别写出一步牛顿法和一步评分法。它们各自落在哪里？
2. 在柯西模型中，为什么牛顿法可能远离一个极大值，而 Fisher 评分法总是沿上坡方向上升？
3. 在 EM 步骤中估计权重时，如果每个$x_i$都离$\mu_1$比离$\mu_2$近得多，$w_{k+1}$是多少？
:::
