---
title: 计算一个平均值的两种方法
---

均值可以在样本空间上计算，这时随机变量是函数；也可以在实数轴上按其分布律计算。本节证明两种方法结果一致。

::: example ex:pexp-two-ways (指数变量的平方的期望值)
取样本空间$\Omega = (0, 1)$配勒贝格测度，并令$X(\omega) = -\log(1 - \omega)$。由第一章的分位数变换，$X$服从均值为$1$的指数分布。在样本空间上，$\mathbb{E}[X^2]$是$\omega \mapsto X(\omega)^2$下的面积。按分布律计算，它是$x \mapsto x^2 e^{-x}$在$[0, \infty)$上的面积。@fig:pexp-two-ways展示这两个面积。

用$n$个小区间时，中点法则给出以下值：

| $n$ | 在$\Omega$上 | 按分布律，在$[0, 40]$上 |
| --- | --- | --- |
| $100$ | $1.952938$ | $2.000184$ |
| $1000$ | $1.993698$ | $2.000000$ |
| $100\,000$ | $1.999905$ | $2.000000$ |

两者都趋于$2$，两次分部积分给出$\int_0^\infty x^2 e^{-x} \, dx = 2$。用种子$1$做$200\,000$次抽样的模拟，得到$X^2$的样本均值$2.0009$，标准误为$0.0100$。
:::

::: figure fig:pexp-two-ways {fig=p3-pexp-two-ways width=1.0 panels=2}
指数变量的均值$\mathbb{E}[X^2] = 2$的两种面积表示。(a) 在样本空间$(0, 1)$上，$X(\omega)^2$在$X(\omega) = -\log(1 - \omega)$下的面积；图形在高度$6$处截断，截断上方靠近$\omega = 1$的部分也计入。(b) 按分布律，$x^2 e^{-x}$下的面积。
:::

在$\Omega$上按此法则收敛较慢，因为$X(\omega)^2$在$\omega = 1$附近无界，最后几个小区间漏掉了一部分面积。下面是用 Go 语言写的两个求和。

```go file=examples/P3/integrability/integrability.go region=omega
s := 0.0
for i := range n {
    w := (float64(i) + 0.5) / float64(n) // the midpoint of the cell i
    s += g(q(w))
}
return s / float64(n)
```

```go file=examples/P3/integrability/integrability.go region=law
h := b / float64(n)
s := 0.0
for i := range n {
    x := (float64(i) + 0.5) * h
    s += g(x) * f(x) * h
}
return s
```

## 期望是一个积分

在 P1 中，期望分三步引入：离散变量、密度情形和一般情形（@def:expectation-general）；有了 N6，这三步合为一步。设$X$是$(\Omega, \mathcal{F}, \mathbb{P})$上的随机变量，它是可测函数，它的期望就是它关于概率的积分，
$$ \mathbb{E}[X] = \int_\Omega X \, d\mathbb{P} . $$ {#eq:pexp-expectation}
对$X \ge 0$，积分是$X$下方所有简单函数积分的上确界（N6，第五章），它的值可以是$+\infty$。随机变量$X$在$\mathbb{E}|X| < \infty$时可积，此时$\mathbb{E}[X] = \mathbb{E}[X^+] - \mathbb{E}[X^-]$。因此 N6 的定理可立即用于期望。P1，@thm:exp-general-agrees证明了一般定义与两种特殊情形一致。

下一个定理是 P1 中无意识统计学家法则的一般形式（@thm:lotus），它把均值从样本空间转移到分布律上。

::: theorem thm:pexp-change-variables (变量替换)
设$X$是可测空间$(E, \mathcal{E})$中的一个随机元，其分布为$\mu_X$，且$g \colon E \to \mathbb{R}$是可测的。

1. 若$g \ge 0$，则$\mathbb{E}[g(X)] = \int_E g \, d\mu_X$，两边均可$+\infty$。
2. 变量$g(X)$可积当且仅当$g$相对于$\mu_X$可积，此时$\mathbb{E}[g(X)] = \int_E g \, d\mu_X$。
:::

证明用的是标准机器，这一套路在本卷中会多次出现。先对指示函数证明，再对简单函数用线性性证明，再对非负函数用单调收敛定理证明，最后对可积函数分正部和负部证明。

::: proof
设$g = \mathbf{1}_B$，其中$B \in \mathcal{E}$。则$g(X) = \mathbf{1}\{X \in B\}$，所以$\mathbb{E}[g(X)] = \mathbb{P}(X \in B) = \mu_X(B) = \int_E \mathbf{1}_B \, d\mu_X$。两边关于$g$都是线性的，因此公式对每个满足$a_i \ge 0$的简单函数$g = \sum_i a_i \mathbf{1}_{B_i}$成立。

设$g \ge 0$可测。由 N6，@thm:mfn-simple-approx，存在简单函数$0 \le g_k \uparrow g$。那么在每个点$\Omega$处$g_k(X) \uparrow g(X)$。由单调收敛定理（N6，@thm:mct-monotone），分别用于$\Omega$和$E$的积分，
$$ \mathbb{E}[g(X)] = \lim_k \mathbb{E}[g_k(X)] = \lim_k \int_E g_k \, d\mu_X = \int_E g \, d\mu_X . $$
这证明了第 1 部分。对第 2 部分，把第 1 部分用于$|g|$：$\mathbb{E}|g(X)| = \int_E |g| \, d\mu_X$，所以一边有限当且仅当另一边有限。再把第 1 部分用于$g^+$和$g^-$，然后相减。
:::

由此得到两个事实。第一，均值只依赖分布律：如果$X$和$Y$有相同的分布律，则对每个$g \ge 0$都有$\mathbb{E}[g(X)] = \mathbb{E}[g(Y)]$，即使它们在不同空间上。第二，P1 的公式重新出现。如果$\mu_X$有密度$f$，那么把同一套方法用于测度$f \, dx$（@exr:pexp-density-machine），得到$\int g \, d\mu_X = \int g f \, dx$。如果$\mu_X$是离散的，积分就是对原子求和。

::: pitfall pit:pexp-symmetric-not-integrable (对称分布未必有均值。)
柯西分布律的密度为$\frac{1}{\pi (1 + x^2)}$，关于$0$对称，且对每个$n$有$\int_{-n}^{n} x \, \frac{dx}{\pi (1 + x^2)} = 0$。但$\mathbb{E}|X| = \int \frac{|x| \, dx}{\pi (1 + x^2)} = \infty$，所以$X$不可积，$\mathbb{E}[X]$也无定义：N6 的积分不取对称极限。柯西样本的逐步均值不收敛，正如 P1 第 10 章所示。
:::

::: check chk:pexp-two-ways
1. 设$U$在$(0, 1)$上均匀分布。把$\mathbb{E}[U^2]$分别作为$\Omega = (0, 1)$上取$X(\omega) = \omega$的积分，以及关于$V = U^2$的分布律的积分来计算，后者在$(0, 1)$上有密度$\frac{1}{2\sqrt{v}}$。
2. 证明@thm:pexp-change-variables时，哪一步需要单调收敛定理？为什么简单函数要取非负的？
3. 对柯西变量$X$，$X^2$可积吗？
:::
