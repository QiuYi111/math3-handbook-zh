---
title: Slutsky 引理与概率测度之间的距离
---

在统计中，我们常把已标准化的和除以对其尺度的估计。该和依分布趋于一个正态变量，而估计值依概率趋于一个常数。**斯卢茨基引理**指出，此时商依分布趋于就像该估计值就是那个常数时一样。本节的后半部分衡量两个分布相差多远，用的是一种距离；在弱收敛下，该距离恰好趋于$0$。

## t 统计量

::: example ex:wconv-t-statistic (除以样本标准差)
设$X_1, \ldots, X_n$为独立同分布的标准正态变量，样本均值为$\bar X_n$，样本方差为$s_n^2 = \frac{1}{n-1} \sum_{i=1}^n (X_i - \bar X_n)^2$。t 统计量是
$$ T_n = \frac{\sqrt{n} \, \bar X_n}{s_n} . $$ {#eq:wconv-t}
分子恰好服从标准正态分布，且$s_n \to 1$。该 Go 程序用种子$10^5$抽取$T_n$个$7$的值，并统计满足$|T_n| > 1.96$的比例：

| $n$ | $5$ | $30$ | $200$ | 极限 |
| --- | --- | --- | --- | --- |
| $\mathbb{P}(\lvert T_n \rvert > 1.96)$ | $0.1220$ | $0.0598$ | $0.0522$ | $0.0500$ |

对于小的 $n$，估计值 $s_n$有时远小于 $1$，且 $T_n$的尾部比 $Z$更重。当 $n$增大时，该比例下降至 $\mathbb{P}(|Z| > 1.96) = 0.05$。@fig:wconv-slutsky展示了直方图。
:::

::: figure fig:wconv-slutsky {fig=p3-wconv-slutsky width=1.0 panels=3}
对$n$个标准正态值（种子$3$）的t统计量@eq:wconv-t的$20000$个值作直方图，并与标准正态密度（虚线）比较。(a) $n = 5$。(b) $n = 30$。(c) $n = 200$。图注给出满足$\lvert T_n \rvert > 1.96$的比例。
:::

## 斯拉特斯基引理

::: theorem thm:wconv-slutsky (斯拉特斯基引理)
设对每个$n$，$X_n$和$Y_n$是同一概率空间上的随机变量。设$X_n \Rightarrow X$，且对某个常数$c$，$Y_n \to c$依概率成立。则$(X_n, Y_n) \Rightarrow (X, c)$在$\mathbb{R}^2$中成立。特别地
$$ X_n + Y_n \Rightarrow X + c, \qquad X_n Y_n \Rightarrow c X, \qquad X_n / Y_n \Rightarrow X / c \ \text{ if } c \ne 0 . $$ {#eq:wconv-slutsky}
:::

::: proof
我们对$\mathbb{R}^2$使用@thm:wconv-portmanteau的形式（2），并采用欧几里得度量。设$f$以$M$为界，且是利普希茨函数，利普希茨常数为$C$。则
$$ \big| \mathbb{E}[f(X_n, Y_n)] - \mathbb{E}[f(X_n, c)] \big| \le \mathbb{E}\big[\min(2M, C |Y_n - c|)\big] \le C \varepsilon + 2M \, \mathbb{P}(|Y_n - c| > \varepsilon) $$
对每个$\varepsilon > 0$。最后一项趋于$0$。函数$x \mapsto f(x, c)$在$\mathbb{R}$上有界且连续，所以$\mathbb{E}[f(X_n, c)] \to \mathbb{E}[f(X, c)]$。综上，对每个$\varepsilon > 0$都有$\limsup_n |\mathbb{E}[f(X_n, Y_n)] - \mathbb{E}[f(X, c)]| \le C \varepsilon$，因此极限为$0$。

@eq:wconv-slutsky中的三个极限由@thm:wconv-mapping得出，如@ex:wconv-quotient所示。对于商，在$c \ne 0$时，直线$\{y = 0\}$在$(X, c)$的分布下的质量为$0$。
:::

这个引理需要一个常数极限。@pit:wconv-marginals表明，如果$Y_n \Rightarrow Y$对一个随机变量$Y$成立，则该对随机变量未必收敛。

::: example ex:wconv-t-general (对任何有方差的分布，其 t 统计量)
设$X_1, X_2, \ldots$独立同分布，均值为$\mu$，方差为$\sigma^2 \in (0, \infty)$，对分布无其他条件。则由@thm:clt，$\sqrt{n}(\bar X_n - \mu)/\sigma \Rightarrow Z$。样本方差是
$$ s_n^2 = \frac{n}{n-1} \Big( \frac{1}{n} \sum_{i=1}^n X_i^2 - \bar X_n^2 \Big) , $$
由强大数定律（@prop:slaw-iid-truncation），两个平均值几乎必然趋于$\sigma^2 + \mu^2$和$\mu$。所以$s_n \to \sigma$几乎必然成立，也依概率成立。由$Y_n = s_n / \sigma$的@thm:wconv-slutsky，
$$ \frac{\sqrt{n} \, (\bar X_n - \mu)}{s_n} \Rightarrow Z . $$
这就是为什么，对每个方差有限的分布，区间$\bar X_n \pm 1.96 \, s_n / \sqrt{n}$覆盖$\mu$的概率趋于$0.95$。
:::

## 莱维距离

两个分布函数的柯尔莫哥洛夫距离$\sup_x |F_n(x) - F(x)|$是自然的第一选择，且在中心极限定理中@prop:berry-esseen给出了它的上界。但它不符合弱收敛。设$F_n$是$\delta_{1/n}$的分布函数，$F$是$\delta_0$的分布函数。则$\delta_{1/n} \Rightarrow \delta_0$，但$F_n(0) = 0$且$F(0) = 1$，所以对每个$n$，柯尔莫哥洛夫距离都是$1$。原子的小位移是分布的小变化，距离必须把它视为小变化。

::: definition def:wconv-levy-distance (莱维距离)
$\mathbb{R}$上两个分布函数$F$和$G$的*莱维距离*是
$$ L(F, G) = \inf \big\{ \varepsilon > 0 : F(x - \varepsilon) - \varepsilon \le G(x) \le F(x + \varepsilon) + \varepsilon \text{ for all } x \in \mathbb{R} \big\} . $$ {#eq:wconv-levy}
:::

这个条件说的是：把垂直跳跃补上之后，$G$的图像位于$F$图像周围的一条带内。这条带沿$x$方向宽为$\varepsilon$，沿$y$方向高为$\varepsilon$。所以$L(F, G)$是沿斜率为$-1$的对角线方向夹在两图像之间的最大正方形的边长，如@fig:wconv-levy-distance所示。该条件随$\varepsilon$增大而变弱，并且在$\varepsilon = 1$时成立，所以$0 \le L(F, G) \le 1$。它对$F$和$G$对称：对所有$x$，右不等式就是左不等式在把$F$和$G$互换后于$x + \varepsilon$处得到的。

对$\delta_0$和$\delta_a$（$0 < a \le 1$），莱维距离是$a$，所以也就得到了上面的$L(F_n, F) = 1/n$。

::: figure fig:wconv-levy-distance {fig=p3-wconv-levy-distance width=1.0 panels=2}
莱维距离即两图像之间的正方形。（a）正态分布函数及其平移$1$，两者之间有一个边长为$L = 0.2808$的正方形。（b）参数为$n = 10$和$p = 0.3$的标准化二项随机变量计数，其分布函数在带$\Phi(x - L) - L$与$\Phi(x + L) + L$（虚线）之间，其中$L = 0.1070$。
:::

当$G$是格点分布而$F$连续时，两种距离都容易计算。在两个原子之间，$G$是常数，所以只需检查每个原子及其左侧紧邻的点。

::: algorithm alg:wconv-kolmogorov-distance (格点分布的柯尔莫哥洛夫距离)
按顺序依次考察各个原子。在每个原子处，把$F$与跳跃前紧邻处的$G$以及跳跃点处分别比较。

```go file=examples/P3/weakconv/weakconv.go region=kolmogorov
d, cum := 0.0, 0.0
for i, x := range l.X {
    f := F(x)
    d = max(d, math.Abs(f-cum)) // just before the jump: G(x-) = cum
    cum += l.P[i]
    d = max(d, math.Abs(f-cum)) // at the jump: G(x) = cum
}
return d
```
:::

::: algorithm alg:wconv-levy-distance (用二分法求莱维距离)
@eq:wconv-levy的条件对不同的分布来说，在$\varepsilon = 0$时不成立，在$\varepsilon = 1$时成立，且随$\varepsilon$增大而变弱。所以在$\varepsilon$上做二分法可找出$L$，$60$轮即可达到浮点数的精度。检查遍历$G$的各个原子及其左侧紧邻的点。

```go file=examples/P3/weakconv/weakconv.go region=levy
lo, hi := 0.0, 1.0 // the condition fails at lo and holds at hi
for range 60 {
    mid := (lo + hi) / 2
    if LevyHolds(F, G, xs, mid) {
        hi = mid
    } else {
        lo = mid
    }
}
return hi
```
:::

::: example ex:wconv-distances (二项随机变量计数的两种距离)
对参数为$p$的标准化二项随机变量计数，与正态分布相比，Go 程序给出的柯尔莫哥洛夫距离为$K_n$，莱维距离为$L_n$：

| $n$ | $10$ | $100$ | $1000$ | $10^4$ |
| --- | --- | --- | --- | --- |
| $K_n$, $p = 0.5$ | $0.12305$ | $0.03979$ | $0.01261$ | $0.00399$ |
| $L_n$, $p = 0.5$ | $0.08799$ | $0.02845$ | $0.00902$ | $0.00285$ |
| $K_n$, $p = 0.3$ | $0.14961$ | $0.04912$ | $0.01559$ | $0.00493$ |
| $L_n$, $p = 0.3$ | $0.10700$ | $0.03512$ | $0.01115$ | $0.00353$ |

两者都按$1/\sqrt{n}$的量级下降。对$p = 0.5$，$\sqrt{n} \, K_n \to 0.3989 = 1/\sqrt{2\pi}$：最大误差是中央跳跃的一半，该跳跃高度约为$0.7979/\sqrt{n}$。在$p = 0.5$时，@prop:berry-esseen给出的 Berry–Esseen 界为$0.4748/\sqrt{n}$，因为那时$\rho = \sigma^3$；在$p = 0.3$时为$0.601/\sqrt{n}$。真值$0.3989/\sqrt{n}$和$0.4933/\sqrt{n}$并不比这低多少。莱维距离约小一个$0.71$的因子，因为它的带还允许$x$方向的平移，而陡峭的跳跃$G$可以放进一条窄带里。

对两个正态分布$N(0, 1)$和$N(a, 1)$，当$a = 0.5$时莱维距离是$0.1420$，当$a = 1$时是$0.2808$。柯尔莫哥洛夫距离为$0.1974$和$0.3829$。
:::

## 弱收敛的度量

::: definition def:wconv-levy-prokhorov (莱维–普罗霍罗夫距离)
设$(S, d)$为度量空间。对集合$A \subseteq S$和$\varepsilon > 0$，令$A^\varepsilon = \{x : d(x, A) < \varepsilon\}$。$S$上两个分布$\mu$和$\nu$的**莱维–普罗霍罗夫度量**（又称莱维–普罗霍罗夫距离）是
$$ \pi(\mu, \nu) = \inf \big\{ \varepsilon > 0 : \mu(A) \le \nu(A^\varepsilon) + \varepsilon \text{ and } \nu(A) \le \mu(A^\varepsilon) + \varepsilon \text{ for all Borel } A \big\} . $$ {#eq:wconv-prokhorov-metric}
:::

在$\mathbb{R}$上，把$A$取为半直线$(-\infty, x]$。这时该条件就成为@eq:wconv-levy的条件，只差闭端或开端的区别。所以对$F$和$G$的分布$\mu$和$\nu$，有$L(F, G) \le \pi(\mu, \nu)$。

::: proposition prop:wconv-metric (弱收敛的度量)
1. 莱维距离是$\mathbb{R}$上分布函数的度量，并且$\mu_n \Rightarrow \mu$当且仅当$L(F_n, F) \to 0$。
2. 在可分度量空间$S$上，莱维–普罗霍罗夫距离是分布上的度量，并且$\mu_n \Rightarrow \mu$当且仅当$\pi(\mu_n, \mu) \to 0$。
3. 若$S$是波兰空间，则$S$上以$\pi$为度量的分布空间也是波兰空间。
:::

::: proof
我们证明$L(F_n, F) \to 0$蕴含$\mu_n \Rightarrow \mu$。设$x$是$F$的连续点，并设$\varepsilon > 0$。对充分大的$n$，$L(F_n, F) < \varepsilon$，因此$F(x - \varepsilon) - \varepsilon \le F_n(x) \le F(x + \varepsilon) + \varepsilon$。于是
$$ F(x - \varepsilon) - \varepsilon \le \liminf_n F_n(x) \le \limsup_n F_n(x) \le F(x + \varepsilon) + \varepsilon . $$
设$\varepsilon \to 0$。由于$F$在$x$处连续，$F_n(x) \to F(x)$，且由@prop:wconv-cdf，$\mu_n \Rightarrow \mu$。$L$的反方向与度量公理见@exr:wconv-levy-metric。第 2、3 部分见 Billingsley 书第二版第 6 节 [@billingsley1999]。
:::

度量$\pi$把弱收敛变成度量空间中的收敛。于是由@thm:wconv-prokhorov，分布的紧集就是闭的紧集，度量空间的工具都可以用上。Mathlib 在分布空间的一个副本上定义了这个度量，并证明了在可分空间上它的拓扑就是弱收敛的拓扑。

## 统计学中的 t 统计量与 delta 方法 {#sec:wconv-link-p2 link=P2}

在P2中，@thm:wconv-slutsky的结果是斯拉茨基定理，它被用来证明大多数大样本检验和置信区间。对于正态样本，统计量@eq:wconv-t服从自由度为$n - 1$的t分布。其精确尾部概率$\mathbb{P}(|T_n| > 1.96)$为$0.1216$、$0.0597$和$0.0514$，分别对应$n = 5$、$30$和$200$，接近模拟值@ex:wconv-t-statistic。由于$X_i$是标准正态分布，分母的缩放平方$(n-1) s_n^2$服从自由度为$n - 1$的卡方分布。

delta 方法结合了斯卢茨基引理与泰勒展开。若 $\sqrt{n}(\hat\theta_n - \theta) \Rightarrow N(0, \sigma^2)$ 且 $g$ 在 $\theta$ 处可微，则 $\sqrt{n}(g(\hat\theta_n) - g(\theta)) \Rightarrow N(0, g'(\theta)^2 \sigma^2)$。这里，估计量 $\hat\theta_n$ 是 $\theta$ 的一致估计量，展开的余项依概率趋于 $0$。@exr:wconv-delta-method 要求给出证明。

::: check chk:wconv-slutsky
1. 设 $X_n \Rightarrow Z$ 服从标准正态分布，且 $Y_n = 1 + 1/n$。$X_n Y_n + Y_n$ 的依分布极限是什么？
2. 计算$\delta_0$与$\delta_{0.3}$的柯尔莫哥洛夫距离和李维距离。
3. 为什么$Y_n \to c$在法律上已蕴含$Y_n \to c$在概率中，使得斯卢茨基引理也可用$Y_n \Rightarrow c$来表述？
:::
