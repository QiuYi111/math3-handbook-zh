---
title: 具有密度的随机变量的期望
---

一辆公交车每10分钟来一趟，你在随机时刻到达。你的等待时间$W$在$[0, 10]$上服从均匀分布，密度为在$[0, 10]$上的$f_W = \frac{1}{10}$，其他地方为0。“平均等5分钟”这个答案很自然，但@sec:exp-discrete的方法不适用：每个具体值的概率都是0。把$[0, 10]$分成$n$段，每段长$h = 10/n$，并把$W$向下取整到它所在段的左端点。取整后的时间$W_n$是离散的，取值为$kh$，概率为$h/10$，所以
$$ \mathbb{E}[W_n] = \sum_{k=0}^{n-1} k h \cdot \frac{h}{10} \approx \int_0^{10} x \cdot \frac{1}{10} \, dx = 5 . $$
这个和是黎曼和（N1，第10章），当$n \to \infty$时它趋于积分。权重$p(x)$变成$f(x) \, dx$，和就变成积分。

## 定义

::: definition def:expectation-density (具有密度的随机变量的期望)
设随机变量$X$的概率密度函数为$f_X$（@def:density）。若
$$ \int_{-\infty}^{\infty} |x| \, f_X(x) \, dx < \infty , $$
则$X$具有期望，且该数值为
$$ \mathbb{E}[X] = \int_{-\infty}^{\infty} x \, f_X(x) \, dx . $$
若$|x| \, f_X(x)$的积分无穷大，则$X$没有期望。
:::

::: lean def:expectation-density
:::

这些积分是广义黎曼积分（N1，第12章）。条件$|x| \, f_X(x)$起着绝对收敛的作用。它说明$\int_0^\infty x f_X(x) \, dx$和$\int_{-\infty}^0 |x| f_X(x) \, dx$都是有限的。然后$\int_{-a}^{b} x f_X(x) \, dx$在$a$和$b$以任何方式趋于$\infty$时，有一个极限，且该极限为$\mathbb{E}[X]$。对于$X \ge 0$，当积分发散时，我们再次写出$\mathbb{E}[X] = \infty$。

@fig:exp-density展示了密度的平均值作为一个平衡点，就像@fig:exp-balance中的条形图一样。将密度想象成一块金属板，其厚度为$f_X(x)$，位于$x$处。这块金属板在$\mathbb{E}[X]$处能保持平衡。

::: figure fig:exp-density {fig=p1-expectation-density width=1}
密度的均值是一个平衡点。（a）密度$2x$在$[0, 1]$上平衡于$\frac23$，而不是在中点$\frac12$。（b）指数密度$e^{-x}$在1处平衡，而它的中位数是$\ln 2 \approx 0.69$。
:::

## 例子

::: example ex:exp-density-examples (从密度函数出发的期望值)
1. 在$[a, b]$上均匀分布：$\mathbb{E}[X] = \int_a^b \frac{x}{b - a} \, dx = \frac{b^2 - a^2}{2(b - a)} = \frac{a + b}{2}$，中点。
2. 密度 $2x$ 在 $[0, 1]$：$\mathbb{E}[X] = \int_0^1 2x^2 \, dx = \frac23$。数值较大时出现的概率更高，因此均值位于中点右侧。
3. 以速率$\lambda > 0$的指数分布，密度为$\lambda e^{-\lambda x}$，适用于$x \ge 0$。分部积分得
$$ \int_0^b x \lambda e^{-\lambda x} \, dx = \Big[ -x e^{-\lambda x} \Big]_0^b + \int_0^b e^{-\lambda x} \, dx = -b e^{-\lambda b} + \frac{1 - e^{-\lambda b}}{\lambda} . $$
如$b \to \infty$，$b e^{-\lambda b} \to 0$，则$\mathbb{E}[X] = \frac{1}{\lambda}$。一只每1000小时故障1次的灯泡，平均寿命为1000小时。
:::

## 柯西定律没有平均值

标准柯西定律具有密度
$$ f(x) = \frac{1}{\pi (1 + x^2)} , \qquad x \in \mathbb{R} . $$
它是一个密度，因为$\int_{-\infty}^{\infty} f = \frac{1}{\pi} \big[ \arctan x \big]_{-\infty}^{\infty} = 1$。它关于0对称，所以0看起来像是它的均值。但它不是。

::: example ex:exp-cauchy (对柯西定律没有期望)
对于$b > 0$，
$$ \int_0^b \frac{x}{\pi (1 + x^2)} \, dx = \frac{1}{2\pi} \ln(1 + b^2) \to \infty \quad (b \to \infty) . $$
所以 $\int |x| f(x) \, dx = \infty$，具有柯西分布的随机变量没有期望。密度衰减如 $\frac{1}{\pi x^2}$，因此 $x f(x)$ 衰减如 $\frac{1}{\pi x}$，而 $\frac1x$ 的积分发散。
:::

对称积分$\int_{-b}^{b} x f(x) \, dx$对于每个$b$都等于0，但积分$\int_{-b}^{2b} x f(x) \, dx$趋向于$\frac{\ln 2}{\pi}$（@exr:exp-cauchy-no-mean）。答案取决于两个端点如何趋于无穷大，因此没有一个数值得称为“均值”。@fig:exp-cauchy展示了这对数据的意义。柯西密度具有重尾：远离0的值很罕见，但又不足够罕见。正态样本的运行均值会接近均值0。而柯西样本的运行均值则不断跳跃，因为单个巨大的样本值会反复将其移动。

::: figure fig:exp-cauchy {fig=p1-cauchy-no-mean width=1}
(a) 标准柯西密度（彩色）和标准正态密度（灰色）。在远处的尾部，柯西密度大得多。(b) 对两种分布各取 10000 个样本的运行均值$\frac1n (X_1 + \cdots + X_n)$，横轴为$n$，采用对数刻度。正态分布的运行均值稳定在 0。柯西分布的运行均值在每次出现巨大样本值时都会跳跃。
:::

下面的 Go 函数用于计算运行均值。一个柯西样本是 $\tan(\pi(U - \frac12))$ 对于 $U$ 在 $[0, 1)$ 上的均匀分布；@exr:exp-running-means 要求你验证这一点。

```go file=examples/P1/runningmean/runningmean.go region=means
s := 0.0
for k := 1; k <= n; k++ {
    s += draw(rng)          // the sum of the first k samples
    m[k-1] = s / float64(k) // their mean
}
```

固定种子时，每条法则的一次运行会得到这些移动平均值。

| 样本 $n$ | 坎梯 | 正态 |
| --- | --- | --- |
| 10 | $-8.1954$ | $-0.3826$ |
| 100 | $-0.4181$ | $0.0645$ |
| 1000 | $0.3583$ | $-0.0264$ |
| 10000 | $-0.2762$ | $0.0232$ |
| 100000 | $0.4378$ | $0.0043$ |
| 1000000 | $2.6564$ | $0.0001$ |

正态列趋向于缩小至0。柯西列则不然：经过一百万次抽样后，均值距离0比经过一千次时更远。事实上，如后文所示，$n$个独立的标准柯西变量的均值仍服从标准柯西分布，因此它在每个$n$中偏离$[-1, 1]$的概率为$\frac12$。在400次每组1000次抽样的实验中，程序发现有197次符合柯西分布的情况，而正常分布则完全没有出现。

::: example ex:exp-density-worked (一个已演算的例题：由分布函数求均值)
一个随机变量$X$在$x \ge 1$时具有分布函数$F_X(x) = 1 - x^{-3}$，在$x < 1$时为0。求$\mathbb{E}[X]$。

分布函数的导数是 $3x^{-4}$ 在 $(1, \infty)$ 上，因此 $f_X(x) = 3 x^{-4}$ 在 $x > 1$ 上是 $X$ 的密度（第三章）。然后
$$ \mathbb{E}[X] = \int_1^\infty x \cdot 3 x^{-4} \, dx = \int_1^\infty 3 x^{-3} \, dx = \Big[ -\tfrac32 x^{-2} \Big]_1^\infty = \frac32 . $$
改用$F_X(x) = 1 - x^{-1}$后，密度为$x^{-2}$和$\int_1^\infty x \cdot x^{-2} \, dx = \infty$：即$X$没有均值。
:::

::: pitfall pit:exp-symmetric-mean (对称并不意味着居中。)
若密度关于$c$对称且$X$具有期望，则$\mathbb{E}[X] = c$。条件“具有期望”很重要。柯西分布关于0对称但没有均值，其样本不会趋近于0而收敛。务必首先检查$\int |x| f_X(x) \, dx < \infty$。
:::

::: check chk:exp-densities
1. 求密度$f(x) = \frac32 x^2$在$[-1, 1]$上的$\mathbb{E}[X]$。
2. 对于哪些$a > 1$，在$[1, \infty)$上的密度$(a - 1) x^{-a}$存在期望？求出该期望。
3. 柯西分布虽然关于0对称，但由于其尾部衰减过慢，导致期望值（均值）不存在。
:::
