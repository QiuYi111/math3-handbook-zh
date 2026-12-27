---
title: 费根鲍姆缩放
---

级联中参数$\mu_n$之间的间隔每步缩小一个接近于$4.67$的倍数。1975年，费根鲍姆在其它只有单个极大值的映射族（如$\mu \sin(\pi x)$）中发现了同样的倍数，并对此作了解释[@feigenbaum1978]。本节把这个倍数计算到很多位，并说明已知的结果。

## 超稳定周期

参数$\mu_n$很难计算。在$\mu_n$处，一个周期的乘数是$-1$，轨道只是缓慢地趋近这个周期（@pit:logi-near-flip）。有更好的序列。设周期$\{ q_0, \ldots, q_{m-1} \}$属于$f_\mu$。若它的乘数$f_\mu'(q_0) \cdots f_\mu'(q_{m-1})$为$0$，就称它为**超稳定周期**。

::: proposition prop:logi-superstable (超稳定周期)
设 $1 < \mu \le 4$。

1. 一个$f_\mu$循环是超稳定的，当且仅当它包含$\frac12$。它具有吸引性，并且是$f_\mu$的唯一吸引循环。
2. 对于每一个$m \ge 1$，数$f_\mu^m(\frac12) - \frac12$是关于$\mu$的次数为$2^m - 1$的多项式。因此，在至多$2^m - 1$个参数$\mu$处，$\frac12$位于一个周期整除$m$的环上。
:::

::: proof
乘积$f_\mu'(q_0) \cdots f_\mu'(q_{m-1})$为零当且仅当某个$f_\mu'(q_j) = \mu (1 - 2 q_j)$为零，即$q_j = \frac12$。$0$的一个乘子属于$(-1, 1)$，因此该周期被@prop:orb-cycle-derivative吸引，而@cor:logi-one-cycle表明没有其他周期能吸引。

第二部分中，设$x_0 = \frac12$和$x_{k+1} = \mu x_k (1 - x_k)$。则$x_1 = \frac{\mu}{4}$在$\mu$中的次数为$1$。若$x_k$的次数为$d_k$，首项系数为$c_k$，则$\mu x_k - \mu x_k^2$的次数为$2 d_k + 1$，首项系数为$-c_k^2 \ne 0$。所以$d_{k+1} = 2 d_k + 1$和$d_m = 2^m - 1$。一个非零多项式，次数为$2^m - 1$，最多有$2^m - 1$个根。
:::

沿着级联，周期为$2^n$的周期轮在$\mu_n$处诞生，其乘数为$1$，是它来自的那个周期的乘数$-1$的平方。它在$\mu_{n+1}$处消失，乘数为$-1$。在这期间，乘数经过$0$。此时这个周期包含$\frac12$。用$s_n$表示这个参数。于是$s_0 = 2$，其中$p_2 = \frac12$，而@exr:logi-superstable-two表明$s_1 = 1 + \sqrt5$。当$n \ge 1$时，这些参数与级联参数交错排列：$\mu_n < s_n < \mu_{n+1}$。它们有相同的极限$\mu_\infty$。

## 计算超稳定参数

参数$s_n$是$G(\mu) = f_\mu^m(\frac12) - \frac12$的一个根，其中$m = 2^n$。牛顿法能很快找到它，只要起点足够接近。函数$G$的导数由沿着轨道使用链式法则得到：设$x_k = f_\mu^k(\frac12)$，并设$x_k'$是它在$\mu$上的导数，则
$$ x_{k+1} = \mu x_k (1 - x_k) , \qquad x_{k+1}' = x_k (1 - x_k) + \mu (1 - 2 x_k) \, x_k' , $$ {#eq:logi-parameter-derivative}
利用$x_0 = \frac12$和$x_0' = 0$。一开始我们使用间隙的缩小本身。如果下一个间隙比值接近上一个比值，即$\delta_{n-2}$，那么下一个间隙应约为$(s_{n-1} - s_{n-2})/\delta_{n-2}$。

::: algorithm alg:logi-superstable (超稳定参数)
1. 输入：一个数$k \ge 1$
2. $s_0 \leftarrow 2$; $s_1 \leftarrow 1 + \sqrt5$; $\delta \leftarrow 4$
3. 对于$n = 2, \ldots, k$：
4. $\quad m \leftarrow 2^n$; $\mu \leftarrow s_{n-1} + (s_{n-1} - s_{n-2})/\delta$
5. $\quad$重复做以下几步：用@eq:logi-parameter-derivative计算$x_m$和$x_m'$；$\mu \leftarrow \mu - (x_m - \frac12)/x_m'$；直到步长小于$10^{-15} \mu$
6. $\quad s_n \leftarrow \mu$; $\delta \leftarrow (s_{n-1} - s_{n-2})/(s_n - s_{n-1})$
7. 返回 $s_0, \ldots, s_k$
:::

起点很重要。多项式$G$的次数是$2^m - 1$。在$\mu_\infty$之后，它振荡得很快，它的根位于各个窗口的超稳定参数处。如果起点不好，牛顿法可能会落到这些根中的一个上。软件包`logistic`中的函数`Superstable`按这个算法计算。

```go file=examples/N10/logistic/logistic.go region=superstable
s := []float64{2, 1 + math.Sqrt(5)}
delta := 4.0
for n := 2; n <= k; n++ {
    gap := s[n-1] - s[n-2]
    mu, err := Newton(s[n-1]+gap/delta, 1<<n)
    if err != nil {
        return s, err
    }
    s = append(s, mu)
    delta = gap / (mu - s[n-1])
}
return s[:k+1], nil
```

这些测试将$s_0, \ldots, s_7$与已发表的数值进行比较，以$10^{-10}$为基准，并验证$\frac12$在$s_n$处具有周期$2^n$。它们给出以下数值。

| $n$ | $s_n$ | $\delta_n = \dfrac{s_n - s_{n-1}}{s_{n+1} - s_n}$ |
| --- | --- | --- |
| $0$ | $2$ | |
| $1$ | $3.2360679775$ | $4.708943$ |
| $2$ | $3.4985616993$ | $4.680771$ |
| $3$ | $3.5546408628$ | $4.662960$ |
| $4$ | $3.5666673799$ | $4.668404$ |
| $5$ | $3.5692435316$ | $4.668954$ |
| $6$ | $3.5697952937$ | $4.669157$ |
| $7$ | $3.5699134654$ | $4.669191$ |
| $8$ | $3.5699387742$ | $4.669199$ |
| $9$ | $3.5699441946$ | |

比例趋于$4.6692$，如@fig:logi-feigenbaum所示。若从某点开始，间隙缩小为$\delta$倍，则在$s_n$之后剩余的间隙之和为$(s_n - s_{n-1})/(\delta - 1)$。结合$n = 9$可得$\mu_\infty \approx 3.56994567$，与@eq:logi-mu-infinity一致。

::: figure fig:logi-feigenbaum {fig=n10-logi-feigenbaum panels=2 width=1.0}
超稳定参数。（a）对数坐标下$n = 1, \ldots, 9$对应的间隙$s_n - s_{n-1}$。这些点落在一条斜率为$-\log_{10} \delta$的直线上。（b）相邻间隙的比值$\delta_n$，它趋于$\delta = 4.6692$（虚线）。
:::

## 费根鲍姆定理

图中出现了第二个数。在$s_n$处，临界点$\frac12$位于周期为$2^n$的周期轮上。设$d_n = f_{s_n}^{2^{n-1}}(\frac12) - \frac12$为从$\frac12$到周期轮上转了半圈的那个点的距离。这些值是$0.30902$、$-0.11640$、$0.045975$、$-0.018326$、$0.0073184$，而比值$d_n/d_{n+1}$分别是$-2.6547$、$-2.5318$、$-2.5087$、$-2.5041$、$-2.5032$、$-2.5030$，此后从$-2.5029$开始为$n = 7$。每一步，$\frac12$附近的图都大约缩小为原来的$2.5$，并且翻转过来。

::: theorem thm:logi-feigenbaum (费根鲍姆标度)
存在常数
$$ \delta = 4.6692016091\ldots , \qquad \alpha = 2.5029078750\ldots $$ {#eq:logi-feigenbaum}
使得，对于逻辑族，
$$ \frac{s_n - s_{n-1}}{s_{n+1} - s_n} \to \delta , \qquad \frac{d_n}{d_{n+1}} \to -\alpha , $$
同样的情形也适用于$\mu_n$代替$s_n$。对于每一个经过相同倍周期分岔过程、且具有一个二次极大值的光滑映射的一参数族，其极限是相同的，例如$\mu \sin(\pi x)$。
:::

数 $\delta$是**费根鲍姆常数**。我们不证明该定理，但可以说明这些常数的来源。@fig:logi-self-similar展示了原因：在接近 $\mu_\infty$时，分岔图会在更小的尺度上重复自身。在围绕 $\frac12$的适当区间内，映射 $f_\mu^2$只有一个转折点，即在 $\frac12$处取得最小值。将其倒置并重新缩放至全尺寸后，它成为一个具有一个最大值的映射，类似于 $f_\mu$。当 $\mu$从 $s_n$变化到 $s_{n+1}$时，其行为大致与 $f_\mu$从 $s_{n-1}$变化到 $s_n$时的行为相同。这一步定义了一个作用于映射的算子，称为*重整化*。
$$ (\mathcal{R} g)(x) = -\alpha \, g\bigl( g(-x/\alpha) \bigr) , $$ {#eq:logi-renormalization}
定义在$[-1, 1]$上的偶映射$g$，满足最大值$g(0) = 1$，其中$\alpha = -1/g(1)$。费根鲍姆观察到$\mathcal{R}$有不动点，
$$ g^*(x) = 1 - 1.5276330 \, x^2 + 0.1048152 \, x^4 + \cdots , $$
且函数$\mathcal{R}$在$g^*$处的导数恰好有一个特征值位于单位圆外。该特征值为$\delta$，且为$\alpha = -1/g^*(1)$。这两个数值与参数族无关。一个经过级联的参数族穿越了$g^*$的稳定流形，参数$s_n$以由$\delta$决定的速率趋近于穿越点。

兰兰借助计算机证明了$g^*$存在，并且导数具有所述的特征值[@lanford1982]。在1990年代，苏利文、麦克米伦和柳比奇通过复分析的工作，给出了无需计算机且适用于定理每一族的证明。流体对流和电路中的级联测量得到的比值接近$\delta$。

::: figure fig:logi-self-similar {fig=n10-logi-self-similar panels=2 width=1.0}
$\mu_\infty$附近的缩放。（a）$3 \le \mu \le \mu_\infty$且$0.2 \le x \le 0.95$时的分岔图。（b）$\mu_\infty - (\mu_\infty - 3)/\delta \le \mu \le \mu_\infty$在$x = \frac12$附近的图，横向放大$\delta$倍，纵向放大$\alpha$倍，并倒置。这两张图几乎一致。
:::

::: check chk:logi-feigenbaum
1. 使用$\mu_3 = 3.544090$、$\mu_4 = 3.564407$和$\delta \approx 4.669$来预测$\mu_5$。
2. 由$s_2$、$s_3$和$\delta$估算$\mu_\infty$。
3. 在$\mu = s_2$处，长为$4$的周期的乘数是多少？$f_{s_2}$能有第二个吸引周期吗？
:::
