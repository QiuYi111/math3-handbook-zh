---
title: 泊松
---

一页书大约有2000个字符。假设排版员每个字符出错的概率为0.001，且各字符之间相互独立。那么该页上的错误数量服从分布$\operatorname{Bin}(2000, 0.001)$。手动计算$\binom{2000}{k} 0.001^k \, 0.999^{2000-k}$十分费力。但答案几乎仅取决于均值$2000 \cdot 0.001 = 2$，而一个更简单的公式可以给出这个结果。本节将推导出这个公式。

## 泊松分布

::: definition def:poisson (泊松分布)
设$\lambda > 0$。取值于$\{0, 1, 2, \ldots\}$的随机变量$X$具有参数$\lambda$的**泊松分布**，若
$$ \mathbb{P}(X = k) = e^{-\lambda} \frac{\lambda^k}{k!} , \qquad k = 0, 1, 2, \ldots $$
我们写$X \sim \operatorname{Poisson}(\lambda)$。
:::

::: lean def:poisson
:::

这些数都为正，并且由指数级数可知它们相加等于$e^{-\lambda} e^{\lambda} = 1$，所以这个定义给出了一个概率质量函数。西蒙·丹尼斯·泊松于1837年发现了这一分布，它是二项分布的极限 [@poisson1837]。

::: theorem thm:poisson-mean-variance (泊松分布的均值与方差)
设 $X \sim \operatorname{Poisson}(\lambda)$。则 $\mathbb{E}[X] = \lambda$ 和 $\operatorname{Var}(X) = \lambda$。
:::

::: proof
和的第$k = 0$项为0。对于$k \ge 1$，$k / k! = 1 / (k-1)!$。所以
$$ \mathbb{E}[X] = \sum_{k=1}^{\infty} k \, e^{-\lambda} \frac{\lambda^k}{k!} = \lambda \sum_{k=1}^{\infty} e^{-\lambda} \frac{\lambda^{k-1}}{(k-1)!} = \lambda \sum_{j=0}^{\infty} e^{-\lambda} \frac{\lambda^{j}}{j!} = \lambda . $$
同样地，$\mathbb{E}[X(X-1)]$中的$k = 0$和$k = 1$项为0，且$k(k-1)/k! = 1/(k-2)!$对于$k \ge 2$成立。所以$\mathbb{E}[X(X-1)] = \lambda^2$由@thm:lotus得出。然后$\mathbb{E}[X^2] = \lambda^2 + \lambda$，且@prop:variance-formula得到$\operatorname{Var}(X) = \lambda^2 + \lambda - \lambda^2 = \lambda$。
:::

::: lean thm:poisson-mean-variance
:::

均值与方差相等。这是用于计数数据的检验方法：如果样本均值与样本方差相差较大，则泊松分布不适用。下一节将该检验应用于马踢数据。

分布的形状可由相邻两个概率的比值看出。记$p(k) = \mathbb{P}(X = k)$，则
$$ \frac{p(k)}{p(k - 1)} = \frac{\lambda}{k} , \qquad k \ge 1 . $$
所以$p$增加，而$k < \lambda$减少当$k > \lambda$。模式是$\lambda$的整数部分。如果$\lambda$是整数，$p(\lambda - 1) = p(\lambda)$，则有两个模式。@fig:dl-poisson-shapes展示了三种情况。

::: figure fig:dl-poisson-shapes {fig=p1-poisson-shapes width=1}
泊松分布的三种情形（均值）。(a) $\lambda = 1$：众数为0和1。(b) $\lambda = 4$：众数为3和4。(c) $\lambda = 10$：众数为9和10，且分布形状近似对称。虚线表示均值。
:::

## 稀有事件定律

下一个定理说明了泊松分布为何如此普遍。许多次独立试验中，每次成功的概率都很小，则成功总次数近似服从泊松分布。

::: theorem thm:poisson-limit (泊松极限定理)
设$\lambda > 0$，设$p_n \in [0, 1]$为数，其中$n p_n \to \lambda$是$n \to \infty$。设$X_n \sim \operatorname{Bin}(n, p_n)$。那么对每个$k = 0, 1, 2, \ldots$
$$ \lim_{n \to \infty} \mathbb{P}(X_n = k) = e^{-\lambda} \frac{\lambda^k}{k!} . $$
:::

::: proof
固定 $k$，并设 $n > k$。由于 $p_n \to 0$，我们也可以取 $n$ 足够大，使得 $p_n \le \frac12$。将二项概率写成四个因子的乘积：
$$ \binom{n}{k} p_n^k (1 - p_n)^{n-k} = \frac{n (n-1) \cdots (n - k + 1)}{n^k} \cdot \frac{(n p_n)^k}{k!} \cdot (1 - p_n)^{n} \cdot (1 - p_n)^{-k} . $$
第一个因子是$k$比值$(n - i)/n$的乘积，且每个比值趋近于1。第二个因子趋近于$\lambda^k / k!$。最后一个因子趋近于1，因为$p_n \to 0$且$k$是固定的。还需证明$(1 - p_n)^n \to e^{-\lambda}$。

对数是凹函数，因此$\log y \le y - 1$对于$y > 0$成立。结合$y = 1 - x$和$y = 1/(1 - x)$，可得对于$0 \le x \le \frac12$，
$$ -x - 2x^2 \le -\frac{x}{1 - x} \le \log(1 - x) \le -x . $$
左边不等式成立是因为$\frac{x}{1-x} = x + \frac{x^2}{1 - x}$和$\frac{1}{1-x} \le 2$。代入$x = p_n$并乘以$n$：
$$ -n p_n - 2 (n p_n) p_n \le n \log(1 - p_n) \le -n p_n . $$
两个界限都趋近于$-\lambda$，因为$n p_n \to \lambda$且$p_n \to 0$。所以$n \log(1 - p_n) \to -\lambda$。指数函数连续，因此$(1 - p_n)^n = e^{n \log(1 - p_n)} \to e^{-\lambda}$。
:::

::: lean thm:poisson-limit
:::

用$p_n = \lambda / n$，极限$(1 - \lambda/n)^n \to e^{-\lambda}$就是微积分课程中的极限$(1 + x/n)^n \to e^x$（@prop:elem-exp-limit）。上述证明对具有$n p_n \to \lambda$的每一序列都成立。@fig:dl-poisson-limit显示了二项式定律如何快速趋近于该极限。

::: figure fig:dl-poisson-limit {fig=p1-poisson-limit width=1}
二项分布规律 $\operatorname{Bin}(n, 2/n)$ 趋近于 $\operatorname{Poisson}(2)$。（a）$k = 0, \ldots, 7$ 的概率：$\operatorname{Poisson}(2)$（条形）和 $\operatorname{Bin}(n, 2/n)$ 对应 $n = 10$ 与 $n = 50$（点形）。（b）$\frac12 \sum_k |\mathbb{P}(X_n = k) - \mathbb{P}(X = k)|$ 对 $n$ 的距离，采用对数坐标表示，其衰减形式为 $1/n$。
:::

(b) 图中的距离：当$n = 10$时为 0.052，当$n = 50$时为 0.0093，当$n = 500$时为 0.0009。1960年，卢西恩·勒卡姆证明了一个对每个$n$都成立的界限：距离至多为$n p_n^2$[@lecam1960]。此处不加证明。

::: example ex:dl-typos (例：一页中的错误)
在2000个字符的一页中，错误个数$X$为$\operatorname{Bin}(2000, 0.001)$，而$\operatorname{Poisson}(2)$是一个很好的近似。$k = 0, 1, 2, 3, 4, 5$的泊松概率为
$$ 0.1353, \quad 0.2707, \quad 0.2707, \quad 0.1804, \quad 0.0902, \quad 0.0361 . $$
因此，一页没有错误的概率约为$e^{-2} \approx 0.135$，精确的二项分布值是$0.999^{2000} \approx 0.1352$。一页至多有2个错误的概率为$e^{-2}(1 + 2 + 2) \approx 0.677$，至少有一个错误的概率为$1 - e^{-2} \approx 0.865$。
:::

在这个例子中，我们并不需要字符的确切数量或错误的确切概率。只要一页有大量字符，且错误的平均值为2，就会得到几乎相同的分布规律。这就是为什么当只知道平均值时，泊松分布能够很好地拟合数据。

::: pitfall pit:dl-poisson-clusters (成群出现的罕见事件)
极限需要独立试验，每次试验的概率要很小。道路交通事故中的伤害并不满足这一条件：一次事故可能同时伤害多人。某条道路一个月内的交通事故次数可能接近泊松分布，但受伤人数的分布则更为分散。样本方差远大于样本均值，是这种群体现象的标志。
:::

::: check chk:dl-poisson
1. 一个帮助台平均每分钟收到 3 个电话，一分钟内的电话数量是 $\operatorname{Poisson}(3)$。求一分钟内没有电话的概率，以及至少有 2 个电话的概率。
2. 设 $X \sim \operatorname{Poisson}(\lambda)$ 与 $\mathbb{P}(X = 1) = \mathbb{P}(X = 2)$。求 $\lambda$ 和 $\operatorname{Var}(X)$。
3. 用泊松分布来近似计算$\mathbb{P}(X \le 1)$，其中$X \sim \operatorname{Bin}(1000, 0.003)$。
:::
