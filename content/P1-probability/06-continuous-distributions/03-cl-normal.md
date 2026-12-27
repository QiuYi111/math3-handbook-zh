---
title: 正态分布
---

测量员对一个角度测量了十次，得到十个略有不同的数。这些误差来自许多微小因素。大多数误差很小，较大的误差很少见，正负误差同样可能出现。1809年，卡尔·弗里德里希·高斯提出：哪种误差分布使得测量值的平均数成为最好的估计？@gauss1809他的答案是密度与$e^{-x^2 / (2\sigma^2)}$成正比的分布，即钟形曲线。第11章将解释这种分布为何如此常见。

## 定义

::: definition def:normal-law (正态分布)
设$\mu \in \mathbb{R}$和$\sigma > 0$。随机变量$X$具有参数为$\mu$和$\sigma^2$的**正态分布**，如果它的密度为
$$ f(x) = \frac{1}{\sigma \sqrt{2\pi}} \exp\Big( -\frac{(x - \mu)^2}{2 \sigma^2} \Big) , \qquad x \in \mathbb{R} . $$ {#eq:cl-normal-density}
记作$X \sim \mathcal{N}(\mu, \sigma^2)$。分布$\mathcal{N}(0, 1)$是**标准正态分布**，其密度为
$$ \varphi(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2} . $$
:::

::: lean def:normal-law
:::

正态分布也称为高斯分布。字母$Z$常表示标准正态变量。微积分课程中曾以$\varphi$为例讨论广义积分（@ex:tech-normal-density）。

::: theorem thm:normal-density-integrates (正态密度的积分等于1)
对于所有$\mu \in \mathbb{R}$和$\sigma > 0$，由@eq:cl-normal-density定义的函数$f$满足$\int_{-\infty}^{\infty} f(x) \, dx = 1$。
:::

::: proof
函数$f$为正且连续。在有界区间内作代换$x = \mu + \sigma \sqrt 2 \, u$（@cor:ftc-linear-substitution）。则$(x - \mu)^2 / (2\sigma^2) = u^2$且$dx = \sigma \sqrt 2 \, du$，所以对$a < b$
$$ \int_a^b f(x) \, dx = \frac{\sigma \sqrt 2}{\sigma \sqrt{2\pi}} \int_{a'}^{b'} e^{-u^2} \, du = \frac{1}{\sqrt \pi} \int_{a'}^{b'} e^{-u^2} \, du , $$
其中$a' = (a - \mu)/(\sigma\sqrt2)$，$b' = (b - \mu)/(\sigma\sqrt2)$。当$a \to -\infty$且$b \to \infty$时，也有$a' \to -\infty$且$b' \to \infty$。由高斯积分@eq:tech-gaussian（@thm:gaussian-integral），右边趋于$\frac{1}{\sqrt\pi} \cdot \sqrt\pi = 1$。
:::

::: lean thm:normal-density-integrates
:::

所以$f$是一个密度函数，由@thm:quantile-transform可知存在具有该密度的随机变量。该密度关于$\mu$对称，在$\mu$处取最大值$1/(\sigma\sqrt{2\pi})$，并在两侧迅速下降。它的二阶导数为$f''(x) = \sigma^{-4} \big( (x - \mu)^2 - \sigma^2 \big) f(x)$，因此曲线在两点$\mu \pm \sigma$处由凹变凸。在@fig:cl-normal-family中，$\mu$使钟形曲线平移，$\sigma$使它更宽、更矮。

::: figure fig:cl-normal-family {fig=p1-normal-family width=1}
正态密度。（a）对$\mu = -2$取值为$\mathcal{N}(\mu, 1)$，即0和2：同一个钟形曲线沿直线平移。（b）对$\sigma = \frac12$取值为$\mathcal{N}(0, \sigma^2)$，即1和2。中心处的高度为$1/(\sigma\sqrt{2\pi})$，所以$\sigma$小，钟形曲线就窄而高；$\sigma$大，钟形曲线就宽而平。
:::

接近正态分布的变量示例：

- 一次仔细测量的误差；
- 随机选取一个来自大型国家的成年女性的高度；
- 100个骰子点数之和（第11章解释原因）；
- 一段时间后，一个小粒子在液体中沿某一轴的位置。

反例：随机选取一个人的收入。其密度在右侧有长尾，而且不对称。对数正态分布更符合收入数据（@sec:cl-normal-functions）。

## 均值、方差与仿射变换

::: proposition prop:cl-standard-normal-moments (标准正态分布的均值与方差)
如果$Z \sim \mathcal{N}(0, 1)$，那么$\mathbb{E}[Z] = 0$和$\operatorname{Var}(Z) = 1$。
:::

::: proof
首先，$\int_0^b z \varphi(z) \, dz = \frac{1}{\sqrt{2\pi}} \big( 1 - e^{-b^2/2} \big) \to \frac{1}{\sqrt{2\pi}}$，因为$-\varphi$的导数是$z \varphi(z)$。由对称性，$\int_{-\infty}^\infty |z| \varphi(z) \, dz = \frac{2}{\sqrt{2\pi}}$有限，所以$Z$有均值。函数$z \varphi(z)$是奇函数，因此它在$[-b, b]$上的积分均为0，故$\mathbb{E}[Z] = 0$。

对于二阶矩，对$[-b, b]$使用分部积分，因子为$z$和$z \varphi(z) = (-\varphi)'(z)$：
$$ \int_{-b}^{b} z^2 \varphi(z) \, dz = \big[ -z \varphi(z) \big]_{-b}^{b} + \int_{-b}^{b} \varphi(z) \, dz = -2b \varphi(b) + \int_{-b}^{b} \varphi(z) \, dz . $$
当$b \to \infty$时，$b \varphi(b) \to 0$，因为对$b \ge 2$有$b e^{-b^2/2} \le b e^{-b} \to 0$（@prop:exp-dominates-polynomials）。由@thm:normal-density-integrates，最后一个积分趋于1。所以由@thm:lotus得$\mathbb{E}[Z^2] = 1$，且$\operatorname{Var}(Z) = 1 - 0^2 = 1$。
:::

::: lean prop:cl-standard-normal-moments
:::

每个正态分布都是标准正态分布经过平移和拉伸得到的。

::: theorem thm:normal-affine (正态变量的仿射变换)
设$X \sim \mathcal{N}(\mu, \sigma^2)$，并设$a \neq 0$和$b$为实数。则
$$ aX + b \sim \mathcal{N}(a\mu + b, \, a^2 \sigma^2) . $$
特别是，$Z = (X - \mu)/\sigma \sim \mathcal{N}(0, 1)$，如果 $Z \sim \mathcal{N}(0, 1)$，那么 $\mu + \sigma Z \sim \mathcal{N}(\mu, \sigma^2)$。
:::

::: proof
对@thm:density-transform取$I = \mathbb{R}$，其中$X$的密度$f$连续，且$g(x) = ax + b$，$g'(x) = a \neq 0$。则$J = \mathbb{R}$，$h(y) = (y - b)/a$，$\lvert h'(y) \rvert = 1/\lvert a \rvert$。所以$Y = aX + b$的密度为
$$ f_Y(y) = \frac{1}{\lvert a \rvert \sigma \sqrt{2\pi}} \exp\Big( -\frac{\big( (y - b)/a - \mu \big)^2}{2\sigma^2} \Big) = \frac{1}{\lvert a \rvert \sigma \sqrt{2\pi}} \exp\Big( -\frac{(y - a\mu - b)^2}{2 a^2 \sigma^2} \Big) , $$
因为$\big( (y - b)/a - \mu \big)^2 = (y - b - a\mu)^2 / a^2$。这是均值为$a\mu + b$、标准差为$\lvert a \rvert \sigma$的@eq:cl-normal-density。两个特殊情形是$a = 1/\sigma$、$b = -\mu/\sigma$和$a = \sigma$、$b = \mu$。
:::

::: lean thm:normal-affine
:::

由$X = \mu + \sigma Z$、线性性质及@prop:variance-formula可得$\mathbb{E}[X] = \mu$与$\operatorname{Var}(X) = \sigma^2$。因此，$\mathcal{N}(\mu, \sigma^2)$的参数为其均值和方差，而$\sigma$为其标准差。

## 分布函数

::: definition def:standard-normal-cdf (标准正态分布函数)
$\mathcal{N}(0, 1)$的分布函数是
$$ \Phi(x) = \int_{-\infty}^{x} \varphi(t) \, dt = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{x} e^{-t^2/2} \, dt , \qquad x \in \mathbb{R} . $$
:::

::: lean def:standard-normal-cdf
:::

由$\varphi$的对称性，$\Phi(0) = \frac12$，$\Phi(-x) = 1 - \Phi(x)$。由@thm:normal-affine，每个正态概率都是$\Phi$的取值：若$X \sim \mathcal{N}(\mu, \sigma^2)$，则
$$ \mathbb{P}(a < X \le b) = \mathbb{P}\Big( \frac{a - \mu}{\sigma} < Z \le \frac{b - \mu}{\sigma} \Big) = \Phi\Big( \frac{b - \mu}{\sigma} \Big) - \Phi\Big( \frac{a - \mu}{\sigma} \Big) . $$ {#eq:cl-normal-standardize}
函数$\Phi$无法用初等函数表示。这是微分代数的一个定理，我们不予以证明。因此$\Phi$来自表格或程序。软件常给出误差函数$\operatorname{erf}(x) = \frac{2}{\sqrt\pi} \int_0^x e^{-t^2} \, dt$。代换$t = u/\sqrt2$给出了关联。
$$ \Phi(x) = \frac12 \Big( 1 + \operatorname{erf}\Big( \frac{x}{\sqrt 2} \Big) \Big) . $$ {#eq:cl-phi-erf}
这里有一个简表。对于负的$x$，使用$\Phi(-x) = 1 - \Phi(x)$。

| $x$ | 0 | 0.25 | 0.5 | 0.75 | 1 | 1.25 |
|---|---|---|---|---|---|---|
| $\Phi(x)$ | 0.5000 | 0.5987 | 0.6915 | 0.7734 | 0.8413 | 0.8944 |

| $x$ | 1.5 | 1.645 | 1.96 | 2 | 2.5 | 3 |
|---|---|---|---|---|---|---|
| $\Phi(x)$ | 0.9332 | 0.9500 | 0.9750 | 0.9772 | 0.9938 | 0.9987 |

表格给出了68、95和99.7的法则。对于$X \sim \mathcal{N}(\mu, \sigma^2)$和$k > 0$，@eq:cl-normal-standardize给出$\mathbb{P}(\lvert X - \mu \rvert \le k\sigma) = \Phi(k) - \Phi(-k) = 2\Phi(k) - 1$。对于$k = 1$，2和3，约为0.683、0.954和0.997（@fig:cl-normal-68-95）。切比雪夫不等式（@thm:chebyshev-inequality）仅给出$k = 3$的上界$1 - \frac19 \approx 0.89$，因为它对所有具有方差的分布都成立。

::: figure fig:cl-normal-68-95 {fig=p1-normal-68-95 width=1}
正态密度曲线中，均值±一个、两个和三个标准差范围内的区域被阴影标出。（a）$\mathbb{P}(\lvert X - \mu \rvert \le \sigma) \approx 0.683$。（b）$\mathbb{P}(\lvert X - \mu \rvert \le 2\sigma) \approx 0.954$。（c）$\mathbb{P}(\lvert X - \mu \rvert \le 3\sigma) \approx 0.997$。
:::

## 计算分布函数

程序如何求出$\Phi(x)$？当$x \ge 0$时，$\Phi(x) = \frac12 + \int_0^x \varphi(t) \, dt$，积分区间有界且被积函数光滑。辛普森法则（@def:simpson-rule）计算它。包`examples/P1/normalcdf`做这件事。其函数`Simpson`使用权重$1, 4, 2, 4, \ldots, 2, 4, 1$。

```go file=examples/P1/normalcdf/normalcdf.go region=simpson
h := (b - a) / float64(n)
s := f(a) + f(b)
for k := 1; k < n; k++ {
    if k%2 == 1 {
        s += 4 * f(a+float64(k)*h) // the odd nodes
    } else {
        s += 2 * f(a+float64(k)*h) // the even nodes inside
    }
}
```

函数`Phi`从0到$x$对密度积分，并在$x$为负时利用对称性。

```go file=examples/P1/normalcdf/normalcdf.go region=phi
if x < 0 {
    return 1 - Phi(-x, n) // the symmetry Phi(-x) = 1 - Phi(x)
}
return 0.5 + Simpson(Density, 0, x, n)
```

Go 库有误差函数，@eq:cl-phi-erf把它变成参考值。下表给出`Phi(x, n)`与参考值$\Phi(x)$之间的距离，用$n$个子区间计算，积分区间为$[0, x]$。

| $n$ | $x = 1$ | $x = 2$ | $x = 3$ |
|---|---|---|---|
| 2 | $1.8 \cdot 10^{-4}$ | $3.6 \cdot 10^{-3}$ | $3.8 \cdot 10^{-2}$ |
| 4 | $1.1 \cdot 10^{-5}$ | $4.9 \cdot 10^{-5}$ | $1.7 \cdot 10^{-4}$ |
| 8 | $6.6 \cdot 10^{-7}$ | $2.5 \cdot 10^{-6}$ | $8.6 \cdot 10^{-6}$ |
| 16 | $4.1 \cdot 10^{-8}$ | $1.5 \cdot 10^{-7}$ | $5.5 \cdot 10^{-7}$ |
| 32 | $2.6 \cdot 10^{-9}$ | $9.2 \cdot 10^{-9}$ | $3.4 \cdot 10^{-8}$ |
| 64 | $1.6 \cdot 10^{-10}$ | $5.7 \cdot 10^{-10}$ | $2.1 \cdot 10^{-9}$ |

从$n = 8$开始，$n$每加倍一次，误差约除以16。这是辛普森法则误差界预测的因子$2^4$（@thm:simpson-error）。这里$\varphi''''(t) = (t^4 - 6t^2 + 3) \varphi(t)$，其最大绝对值为$3\varphi(0) \approx 1.20$。对于$x = 3$和$n = 64$，误差界为$9.6 \cdot 10^{-8}$，而真实误差为$2.1 \cdot 10^{-9}$。@exr:cl-normalcdf-compute要求更多。

::: example ex:cl-heights (例题：身高)
成年女性的身高接近$\mathcal{N}(165, 7^2)$厘米。求身高超过180厘米的女性所占比例，以及90%的女性不超过的身高。

由@eq:cl-normal-standardize，$\mathbb{P}(X > 180) = 1 - \Phi\big( \frac{180 - 165}{7} \big) = 1 - \Phi(2.14) \approx 1 - 0.984 = 0.016$。所以约1.6%的女性高于180厘米。第二问需要$x$，其中$\Phi\big( \frac{x - 165}{7} \big) = 0.9$。程序的表给出$\Phi(1.2816) \approx 0.9000$，所以$x = 165 + 7 \cdot 1.2816 \approx 174.0$厘米。真实人群并不完全服从正态分布，模型的远尾部要小心：模型给身高$-10$厘米的概率很小，但为正。
:::

::: pitfall pit:cl-variance-or-sd (方差或标准差)
在$\mathcal{N}(\mu, \sigma^2)$中，第二个参数是方差。所以$\mathcal{N}(0, 4)$的标准差是2，不是4，对它$\mathbb{P}(X > 2) = 1 - \Phi(1) \approx 0.16$。有些书和程序改用$\sigma$作第二个参数。Mathlib 写成`gaussianReal μ v`，其中`v`是方差，必须为非负实数。
:::

::: check chk:cl-normal
1. 设 $X \sim \mathcal{N}(10, 4)$。求 $\mathbb{P}(X \le 13)$、$\mathbb{P}(8 < X \le 12)$ 和 $\mathbb{P}(X > 6)$。
2. 设 $Z \sim \mathcal{N}(0, 1)$。求 $3 - 2Z$的规律，并用 $\mathbb{P}(\lvert Z \rvert \le c) = 0.95$求 $c$。
3. 用$n = 16$个子区间的辛普森法则，在$x = 3$处的误差为$5.5 \cdot 10^{-7}$。预测$n = 128$时的误差，并说明理由。
:::
