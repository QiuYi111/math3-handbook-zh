---
title: 收敛有多快
---

中心极限定理是一个极限陈述：它没有说明$n$必须多大。对于关于固定$n$的陈述，我们需要对误差给出一个界限。
$$ D_n = \sup_{x \in \mathbb{R}} \big| \mathbb{P}(Z_n \le x) - \Phi(x) \big| . $$
本章的例子表明，$D_n$随$\frac{1}{\sqrt n}$递减，且该常数取决于分布的偏斜度。1941年和1942年，安德鲁·贝里与卡尔-古斯塔夫·埃森分别独立地证明了这一点[@berry1941][@esseen1942]。

## Berry–Esseen 界

::: proposition prop:berry-esseen (Berry–Esseen 界) {lean="none: this library has only the uniform convergence to the normal law, not the bound on its rate"}
设$X_1, X_2, \ldots$独立同分布，均值为$\mu$，方差为$\sigma^2 > 0$，且三阶绝对中心矩有限，等于$\rho = \mathbb{E}\big[|X_1 - \mu|^3\big]$。设$Z_n = \frac{S_n - n\mu}{\sigma\sqrt n}$。则对每个$n \ge 1$，
$$ \sup_{x \in \mathbb{R}} \big| \mathbb{P}(Z_n \le x) - \Phi(x) \big| \le \frac{C \rho}{\sigma^3 \sqrt n} \qquad \text{with } C = 0.4748 . $$ {#eq:clt-berry-esseen}
:::

证明比较了$Z_n$和$Z$的特征函数，并利用 Esseen 的一个不等式，把二者的距离化为分布函数的一个界。该内容见 P3 卷。这个常数的取值经历了一个漫长的过程。Esseen 用$C = 7.59$证明了该界，许多作者又把常数进一步缩小。值$0.4748$出自 Irina Shevtsova 2011 年的结果 [@shevtsova2011]。Esseen 还证明了，小于$0.4097$的常数不可能对所有分布律都成立。比值$\frac{\rho}{\sigma^3}$与单位无关，且由 Jensen 不等式（@thm:jensen）应用于$|X_1 - \mu|^2$和凸函数$y \mapsto y^{3/2}$可知，它至少为 1。

该界对每个$n$都成立，无需附加条件。$\frac{\rho}{\sigma^3}$的一些取值如下：

| 分布 | $\frac{\rho}{\sigma^3}$ | 在$n = 100$处的界$\frac{0.4748 \rho}{\sigma^3 \sqrt n}$ |
|:---|---:|---:|
| 公平硬币，伯努利$\frac12$ | 1 | 0.047 |
| 公平骰子 | 1.280 | 0.061 |
| 指数 | 2.415 | 0.115 |
| 伯努利$0.1$ | 2.733 | 0.130 |

对于参数为$p$的伯努利分布律，$\frac{\rho}{\sigma^3} = \frac{p^2 + q^2}{\sqrt{pq}}$，当$p \to 0$时它无界增长。这与@pit:clt-small-p一致：小的$p$需要大的$n$。

## 这个上界是否是紧的？

@fig:clt-berry-esseen把三个分布律的真实距离$D_n$与界作比较。三个距离都像$\frac{1}{\sqrt n}$那样减小，因此@eq:clt-berry-esseen中的幂次$\frac12$是正确的。

::: figure fig:clt-berry-esseen {fig=p1-berry-esseen width=1}
对数尺度上距离$D_n = \sup_x |\mathbb{P}(Z_n \le x) - \Phi(x)|$随$n$的变化，分别对应参数$p = 0.1$的伯努利分布律、公平硬币和指数分布律。虚线是 Berry-Esseen 界$\frac{0.4748 \rho}{\sigma^3\sqrt n}$。所有直线的斜率都是$-\frac12$。在$n = 1000$处，$\sqrt n \, D_n$分别是$0.841$、$0.399$和$0.133$；而这些界分别给出$1.298$、$0.475$和$1.146$。
:::

对于公平硬币，这个界限几乎可以达到。最大的误差出现在均值处的跳跃点：当$n$为偶数时，$D_n$大约是$\mathbb{P}(S_n = \frac n2)$的一半，这由@thm:de-moivre-laplace的局部形式得到，即$\frac12\sqrt{\frac{2}{\pi n}} = \frac{0.399}{\sqrt n}$。该界限为$\frac{0.4748}{\sqrt n}$。因此，对于定义在格点上的分布，跳跃本身导致误差量级为$\frac{1}{\sqrt n}$，无法有更好的界限。

对于指数分布律，真实误差远小于这个界。这个分布律有密度，因此没有跳跃，误差来自偏斜。更精细的分析，即 Edgeworth 展开，给出
$$ \mathbb{P}(Z_n \le x) = \Phi(x) - \frac{\gamma}{6\sqrt n}(x^2 - 1)\varphi(x) + o\Big(\frac{1}{\sqrt n}\Big) $$
对于有密度且$\gamma = \mathbb{E}[Y^3]$的分布律，其中@sec:clt-statement是偏度。$|x^2 - 1|\varphi(x)$的最大值是$\varphi(0) = 0.399$，在$x = 0$处取得。对指数分布律，$\gamma = 2$，所以$\sqrt n \, D_n \to \frac{2 \cdot 0.399}{6} = 0.133$，即图中的值。

## 通过模拟测量距离

当$S_n$的分布律没有公式时，我们可以通过模拟来估计$D_n$。抽取$m$个相互独立的$Z_n$，并把它们的经验分布函数与$\Phi$作比较。Go 函数`StandardizedSums`用于生成`examples/P1/galton`的这些样本：

```go file=examples/P1/galton/galton.go region=standardize
z := make([]float64, reps)
scale := sigma * math.Sqrt(float64(n))
for j := range z {
    s := 0.0
    for i := 0; i < n; i++ {
        s += draw(rng)
    }
    z[j] = (s - float64(n)*mu) / scale
}
return z
```

函数`SupDistance`计算样本的经验分布函数与给定$F$之间的最大距离。经验分布函数在每个排序后的值$x_{(i)}$处从$\frac{i - 1}{m}$跳到$\frac im$，而$F$连续且递增。因此最大距离出现在这些跳跃中的某一处，取在跳跃的一侧或另一侧：

```go file=examples/P1/galton/galton.go region=sup
xs := slices.Clone(samples)
slices.Sort(xs)
m := float64(len(xs))
d := 0.0
for i, x := range xs {
    // The empirical function jumps at x from i/m (or less, at ties) to (i+1)/m.
    d = max(d, float64(i+1)/m-F(x), F(x)-float64(i)/m)
}
return d
```

用$m = 100000$个样本时，程序包的测试得到以下距离。模拟带来的噪声为$\frac{1}{\sqrt m} \approx 0.003$的量级，因此对较小的值，只有前两位数字有意义。

| $n$ | 骰子：距离 | 骰子：界 | 指数分布：距离 | 指数分布：界 |
|---:|---:|---:|---:|---:|
| 1 | 0.1450 | 0.6077 | 0.1587 | 1.1464 |
| 5 | 0.0526 | 0.2718 | 0.0586 | 0.5127 |
| 20 | 0.0277 | 0.1359 | 0.0307 | 0.2563 |
| 100 | 0.0129 | 0.0608 | 0.0144 | 0.1146 |

每个距离都小于它的界，相差 4 到 9 倍。从$n = 5$到$n = 100$，$n$增大了 20 倍，而距离缩小了$4.1$倍，接近$\sqrt{20} = 4.5$。

::: pitfall pit:clt-rule-of-thirty (三十法则)
一个常见的经验规则说，正态近似在$n \ge 30$时是好的。在分布律的中心区域，这通常成立。但在偏斜分布律的尾部，这不成立。对 30 个指数变量取均值，正态近似给出$\mathbb{P}(Z_{30} > 2.326) \approx 0.0100$。真实值是$0.0170$，而下尾概率$\mathbb{P}(Z_{30} < -2.326)$为$0.0034$。这么大的误差在显著性水平为 1% 的检验中会有影响。在$n = 30$时，Berry-Esseen 界为$0.21$，这个界对$0.01$量级的概率什么也说明不了。该界控制的是绝对误差，而小概率可以有大的相对误差。
:::

::: check chk:clt-berry-esseen
1. 对$[0, 1]$上的均匀分布，计算$\frac{\rho}{\sigma^3}$。
2. 要使公平硬币的 Berry-Esseen 界小于$0.01$，$n$至少要多大？
3. 为什么整数上的分布律的距离$D_n$不能小于$Z_n$的分布函数最大跳跃的大约一半？
:::
