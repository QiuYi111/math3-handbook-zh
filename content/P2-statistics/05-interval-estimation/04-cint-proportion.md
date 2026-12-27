---
title: 比例
---

设$X$服从二项分布，试验次数为$n$，成功概率为$p$（@def:binomial），并设$\hat p = \frac Xn$。数据是离散的，所以不存在对$p$的区间，能在每个$p$下都具有恰好为$1 - \alpha$的水平。本节给出三个区间，并比较它们的覆盖概率。

## Wald区间

估计值$\hat p$的方差为$\frac{p(1-p)}{n}$。在标准误中，用$\hat p$代替$p$，并用@thm:clt的正态近似：
$$ \hat p \pm z_{\alpha/2} \sqrt{\frac{\hat p (1 - \hat p)}{n}} . $$
这就是$p$的**Wald区间**。它就是P1和S22中的区间，@sec:cint-wald对任何模型都给出同样的形式。

::: example ex:cint-seeds (明的种子)
明看到20粒种子中有7粒发芽（@ex:mle-seeds），所以$\hat p = 0.35$。标准误是$\sqrt{0.35 \cdot 0.65 / 20} = 0.107$，95% Wald区间是$0.35 \pm 0.209 = [0.141, 0.559]$。
:::

Wald区间有两个缺点。如果$X = 0$或$X = n$，标准误为0，区间就退化为单点$\hat p$。而且它的覆盖概率往往远低于$1 - \alpha$。@fig:cint-coverage对$n = 30$的情形精确计算了它。当$p = 0.1$时，95%置信区间的覆盖概率为0.809；当$p = 0.01$时，覆盖概率为0.260。Brown、Cai和DasGupta证明，即使$n$很大，覆盖概率仍然很差，而且呈不规则的模式[@brown2001]。

## 威尔逊区间

问题出在估计的标准误上。保留真实的标准误，收集数据不拒绝的$p$值。

::: definition def:cint-wilson (威尔逊得分区间)
水平为$1 - \alpha$的**Wilson得分区间**是下面这个集合：
$$ \Bigl\{ p \in [0, 1] : \lvert \hat p - p \rvert \le z_{\alpha/2} \sqrt{\frac{p(1-p)}{n}} \Bigr\} . $$
:::

::: lean def:cint-wilson
:::

这个集合近似是一个$1 - \alpha$区间：对每个固定的$p$，$\frac{\hat p - p}{\sqrt{p(1-p)/n}}$依分布趋于$\mathcal N(0, 1)$。与Wald枢轴量不同，这个量不需要估计。

::: proposition prop:cint-wilson-solves (Wilson区间的端点)
记$z = z_{\alpha/2}$。Wilson区间是中心为 \(c\)、半宽为 \(h\) 的区间：
$$ c = \frac{\hat p + \frac{z^2}{2n}}{1 + \frac{z^2}{n}}, \qquad h = \frac{z}{1 + \frac{z^2}{n}} \sqrt{\frac{\hat p (1 - \hat p)}{n} + \frac{z^2}{4n^2}} . $$
它位于$[0, 1]$内，而且永远不会是单点。
:::

::: proof
不等式两边均为非负数，因此等价于其平方，$(\hat p - p)^2 \le \frac{z^2}{n} p (1 - p)$。展开后为
$$ q(p) = \Bigl(1 + \frac{z^2}{n}\Bigr) p^2 - \Bigl(2\hat p + \frac{z^2}{n}\Bigr) p + \hat p^2 \le 0 . $$
二次函数$q$开口向上，所以解集是两根之间的区间；由求根公式，这两根为$c \pm h$。简单计算可得判别式$\frac{4z^2}{n}\bigl(\hat p(1 - \hat p) + \frac{z^2}{4n}\bigr) > 0$，所以两根不同。最后，$q(0) = \hat p^2 \ge 0$，$q(1) = (1 - \hat p)^2 \ge 0$，且顶点位于$c \in (0, 1)$，所以两根都在$[0, 1]$内。
:::

::: lean prop:cint-wilson-solves
:::

中心$c$是$\hat p$向$\frac12$方向拉近后的结果。对于明的种子，$z^2 = 3.841$，所以$c = \frac{0.35 + 0.096}{1.192} = 0.374$，区间为$[0.181, 0.567]$（@fig:cint-wilson）。对于试验次数为$n = 10$、成功次数为$X = 0$的情形，区间为$[0, 0.278]$，而Wald区间为$\{0\}$。

::: figure fig:cint-wilson {fig=p2-cint-wilson width=1}
明的情形下，二次函数$q(p) = (\hat p - p)^2 - \frac{z^2}{n} p (1 - p)$中的$\hat p = 0.35$，$n = 20$，$z = 1.96$。它在两根0.181与0.567之间为负，这就是Wilson区间。下方标出Wald区间$[0.141, 0.559]$，以供对比。
:::

Agresti和Coull发现，一个简单的规则使用起来很接近Wilson 95%区间：加两个成功和两个失败，再用Wald公式[@agresti1998]。对于明的种子，这得到$\tilde p = \frac{9}{24} = 0.375$和$[0.181, 0.569]$。

## Clopper-Pearson 区间

第三个区间是精确的，意味着对于每一个$p$，其覆盖概率至少为$1 - \alpha$。它直接使用二项分布本身，而不是正态近似。

::: definition def:cint-clopper-pearson (Clopper-Pearson 区间)
设$x$为观测频数。下限$p_L(x)$在$x = 0$成立时为0，否则为$P_p(X \ge x) = \frac\alpha2$的解$p$。上限$p_U(x)$在$x = n$成立时为1，否则为$P_p(X \le x) = \frac\alpha2$的解。**Clopper-Pearson区间**为$[p_L(x), p_U(x)]$。
:::

::: lean def:cint-clopper-pearson
:::

所以，$p_L$是使计数达到$x$仍不算太罕见的$p$的最小值；$p_U$在另一侧也是同样的情形（@fig:cint-clopper）。由下面证明的第1部分可知，解存在且唯一。计算时，用均匀变量由@prop:desc-order-statistic-cdf可得$P_p(X \ge k) = P(U_{(k)} \le p)$，其中$U_{(k)}$服从参数为$k$和$n - k + 1$的beta分布。因此$p_L(x)$是该beta分布的$\frac\alpha2$分位数，可用第二章的不完全beta函数计算。

::: theorem thm:cint-clopper-pearson-coverage (Clopper-Pearson区间的覆盖)
对每一个$p \in [0, 1]$，都有$P_p\bigl(p_L(X) \le p \le p_U(X)\bigr) \ge 1 - \alpha$。
:::

::: proof
1. 设$1 \le k \le n$，且$g_k(p) = P_p(X \ge k)$。取$(0, 1)$上的独立均匀变量$U_1, \ldots, U_n$。则$X_p = \#\{i : U_i \le p\}$服从参数为$n$和$p$的二项分布，且对$p < p'$有$X_p \le X_{p'}$。因此$g_k(p) \le g_k(p')$；不等式是严格的，因为当$X_p < k \le X_{p'}$成立时，说明有$U_1, \ldots, U_k$个落在$(p, p']$内，其余的都大于$p'$。又$g_k$是多项式，$g_k(0) = 0$，$g_k(1) = 1$。所以$g_k(p) = \frac\alpha2$有一个解。
2. 极限$p_L(k)$关于$k$不递减。事实上，$g_{k+1} \le g_k$，所以$g_{k+1}(p_L(k)) \le \frac\alpha2$；又因$g_{k+1}$递增，故$p_L(k+1) \ge p_L(k)$。
3. 固定$p$。由第2部分，满足$p_L(k) > p$的$k$构成的集合，要么为空，要么为某个$k^* \ge 1$下的$\{k^*, \ldots, n\}$。在第二种情形中，$g_{k^*}(p) < g_{k^*}(p_L(k^*)) = \frac\alpha2$，所以
$$ P_p\bigl(p_L(X) > p\bigr) = P_p(X \ge k^*) = g_{k^*}(p) < \frac\alpha2 . $$
第一种情况下，这个概率为 0。对随$p$递减的$P_p(X \le k)$作同样的论证，可得$P_p(p_U(X) < p) \le \frac\alpha2$。由并集界（@thm:union-bound），区间不包含$p$的概率至多为$\alpha$。
:::

::: lean thm:cint-clopper-pearson-coverage
:::

对于明的种子，区间是$[0.154, 0.592]$，比其他两个更宽。对于10次中0次的情况，区间是$[0, 0.3085]$，因为在$p = 0.3085$时$(1 - p)^{10} = 0.025$。

::: figure fig:cint-clopper {fig=p2-cint-clopper width=1}
这两个二项分布决定了20次试验中7次成功的Clopper-Pearson置信限。左图：在$p = 0.154$下，出现7次或更多的概率为0.025（阴影部分）。右图：在$p = 0.592$下，出现7次或更少的概率为0.025。
:::

## 精确覆盖

对于固定的$p$，这些区间的覆盖率是一个有限和：区间只通过$X$依赖于数据。

::: algorithm alg:cint-coverage (一个比例的区间精确覆盖)
输入：将计数$k$映射到区间$C(k)$的方法、试验次数$n$，以及$p \in (0, 1)$。输出：$\gamma(p) = P_p(p \in C(X))$。

1. 集合$\gamma = 0$与$\pi = (1 - p)^n$的概率为$X = 0$。
2. 对于$k = 0, 1, \ldots, n$：若$p \in C(k)$，将$\pi$加到$\gamma$上。然后将$\pi$乘以$\frac{n - k}{k + 1} \cdot \frac{p}{1 - p}$，得到$X = k + 1$的概率。
3. 返回 $\gamma$。
:::

`Coverage`函数在`examples/P2/interval`中执行这些步骤。

```go file=examples/P2/interval/interval.go region=coverage
c := 0.0
pk := math.Pow(1-p, float64(n)) // P(X = 0)
for k := 0; k <= n; k++ {
    if m(k, n, alpha).Contains(p) {
        c += pk
    }
    pk *= float64(n-k) / float64(k+1) * p / (1 - p)
}
```

::: figure fig:cint-coverage {fig=p2-cint-coverage width=1}
三个95%置信区间的精确覆盖率，针对$p$和$n = 30$，由@alg:cint-coverage在$p$的981个取值点处计算得出。Wald区间（强调色）在两端附近远低于0.95，在0.7处低于坐标轴底部。Wilson区间（深色）始终接近0.95。Clopper-Pearson区间（浅色）始终高于0.95，最小值为0.954。
:::

覆盖率曲线会跳跃，因为当$p$越过某个界限时，$p \in C(k)$对某些$k$会发生变化。在$p \in [0.01, 0.99]$上，平均覆盖率对Wald区间为0.889，对Wilson区间为0.953，对Clopper-Pearson区间为0.973。精确区间以保证覆盖率为代价换来了更大的宽度。

::: pitfall pit:cint-wald-proportion (比例的瓦尔德区间)
当$n$较小，或$p$接近 0 或 1 时，不要使用$\hat p \pm z_{\alpha/2} \sqrt{\hat p (1 - \hat p)/n}$。成功次数为 0 时，它只给出单点 0。一个常见的法则是要求$n\hat p \ge 5$且$n(1 - \hat p) \ge 5$，但即便如此覆盖率也可能很差：当$n = 30$且$p = 0.35$时，这个覆盖率是 0.911。Wilson 区间只多花一行。
:::

::: check chk:cint-proportion
1. 求 50 次试验中 15 次成功的 Wald 区间和 Wilson 95 百分区间。
2. 证明威尔逊中心$c$位于$\hat p$与$\frac12$之间。
3. 写出当$x = 0$时上侧Clopper-Pearson界限的方程，并解出$n = 20$和$\alpha = 0.05$。
:::
