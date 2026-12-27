---
title: 随时间变化的速率
---

英国煤矿事故数据记录了$1851$年至$1962$年间造成十人或以上死亡的$191$起爆炸事故[@jarrett1979; @canty2025]。其中，$125$起发生在前$40$年，$66$起发生在后$72$年。恒定速率无法描述这一现象。我们需要一个依赖时间的速率$\lambda(t)$。

设$\lambda \colon [0, \infty) \to [0, \infty)$可测，且对每个$t$都有$m(t) = \int_0^t \lambda(s) \, ds < \infty$。在$[0, \infty)$上以强度$\lambda(t) \, dt$得到的泊松点过程称为**非齐次泊松过程**，其速率函数为$\lambda$。$(s, t]$内的点数服从分布$\operatorname{Poisson}(m(t) - m(s))$。由于强度函数没有原子，各点的时间互不相同。

## 时间变换

::: proposition prop:ppp-time-change (时间变换) {lean="none: the proof needs the part of the mapping theorem that says the image points are distinct, which is not in Lean yet"}
设$m(\infty) = \lim_{t \to \infty} m(t) \in [0, \infty]$。

1. 设$(M_t)_{t \ge 0}$为速率$1$的泊松过程。则对每个$t$，在$t$之前，$N_t = M_{m(t)}$几乎必然计数的正是非齐次泊松过程（速率函数为$\lambda$）的点。
2. 设$T_1 < T_2 < \cdots$为速率函数是$\lambda$的非齐次泊松过程的点。则$m(T_1), m(T_2), \ldots$是定义在$[0, m(\infty))$上、速率为$1$的齐次泊松过程的点。
:::

::: proof
@exr:ppp-time-change证明了第1部分。对于第2部分，注意$m$连续且递增，且$m(0) = 0$。对于$0 \le y < m(\infty)$，令$t$为满足$m(t) = y$的最大数。则$\{s : m(s) \le y\} = [0, t]$，其质量为$m(t) = y$。集合$[0, y]$构成π-系，因此由@prop:salg-sigma-finite-uniqueness，$\lambda(s) \, ds$在$m$下的像在$[0, m(\infty))$上是勒贝格测度。若$m(\infty) < \infty$，则满足$m(s) = m(\infty)$的集合质量为$0$，因此它几乎必然不含点，我们将其略去。现在由@thm:ppp-mapping即得结论。函数$m$保持点的顺序，且其像几乎必然互不相同。
:::

第1部分除了@alg:ppp-thin之外还给出了第二种抽样方法。第2部分给出了一种模型检验：当$m(\infty) = \infty$时，若$m$正确，则值$m(T_i)$之间的间隔独立，且服从分布$\operatorname{Exp}(1)$。

## 似然

在窗口$[a, b)$上观测该过程，观测到的点为$x_1 < \cdots < x_n$，并设$m = \int_a^b \lambda(s) \, ds$。由@prop:ppp-conditional，在给定点数$n$的条件下，这些点是按从小到大顺序排列的、来自密度$\lambda / m$的$n$个独立抽样。因此有序点的密度为
$$ e^{-m} \frac{m^n}{n!} \cdot n! \prod_{i=1}^{n} \frac{\lambda(x_i)}{m} = e^{-m} \prod_{i=1}^{n} \lambda(x_i) , $$ {#eq:ppp-likelihood}
其中包含因子$\mathbb{P}(N = n)$。拟合时在一族速率函数中选取一个，使@eq:ppp-likelihood对观测点取最大值。这就是最大似然法。

对于常数速率$r$，对数为$n \ln r - r (b - a)$，在$r = n/(b - a)$处取最大值。对于在时刻$c$之前取值为$r_1$、从$c$起取值为$r_2$的速率，设$n_1$和$n_2$分别为$c$之前和之后的点数。对于固定的$c$，最优的速率是$r_1 = n_1/(c - a)$和$r_2 = n_2/(b - c)$，此时对数为
$$ \ell(c) = n_1 \ln \frac{n_1}{c - a} + n_2 \ln \frac{n_2}{b - c} - n . $$ {#eq:ppp-profile}
在相邻两点$n_1$和$n_2$之间，$\ell$不发生变化，且由于$-\ln$是凸函数，$c$是凸函数。所以它的最大值出现在区间端点，我们只需尝试点$x_i$，分别在变化前和变化后各计一次该点作为$x_i$。

::: algorithm alg:ppp-changepoint (用一个变化点拟合速率) {lean="none: this library has not stated the loop over the change times yet"}
```go file=examples/P4/pointproc/pointproc.go region=changepoint
// TwoLevel is a fitted rate with the value R1 on [a, C) and R2 on [C, b].
type TwoLevel struct {
    C, R1, R2 float64
    N1, N2    int     // the numbers of points before C and from C on
    Gain      float64 // log-likelihood minus that of a constant rate
}

// level returns n ln(n/s), the largest value of n ln(r) - r s + n over r.
func level(n int, s float64) float64 {
    if n == 0 {
        return 0
    }
    return float64(n) * math.Log(float64(n)/s)
}

// FitTwoLevel maximizes the likelihood of a two-level rate on [a, b] for
// sorted points x inside (a, b). It tries each x[i] as the change time, with
// x[i] counted after the change or before it.
func FitTwoLevel(x []float64, a, b float64) TwoLevel {
    n := len(x)
    best := TwoLevel{Gain: math.Inf(-1)}
    for i, c := range x {
        for k := i; k <= i+1; k++ {
            gain := level(k, c-a) + level(n-k, b-c) - level(n, b-a)
            if gain > best.Gain {
                best = TwoLevel{c, float64(k) / (c - a), float64(n-k) / (b - c), k, n - k, gain}
            }
        }
    }
    return best
}
```
:::

::: example ex:ppp-coal (煤矿何时变得安全了？)
取从$1851$年初到$1962$年末的窗口，共$112$年。最合适的恒定速率是每年$191/112 = 1.705$次事故。两级拟合的变化点紧接在$10$年3月$1890$日的事故之后。其速率在变化前为每年$125/39.19 = 3.190$次，变化后为每年$66/72.81 = 0.906$次。因此速率大约降到原来的$3.5$（@fig:ppp-coal）分之一。

两级拟合的模型族包含常数速率，所以其最佳似然值绝不会更小。对数似然的增益是$36.56$。这比偶然情况下得到的更大吗？Go 检验在相同窗口上，以恒定速率$1.705$、随机种子$6$模拟$10^4$个过程，并对每个过程拟合一个变化点。这些运行中最大的增益是$13.69$。所以恒定速率无法解释数据。在以拟合出的两级速率模拟的$2000$个过程中，拟合的变化时间的标准差是$2.0$年。
:::

::: figure fig:ppp-coal {fig=p4-ppp-coal width=1.0}
从$1851$到$1962$期间各时点的煤矿事故累计数，以及拟合两级速率的均值$m(t)$；变化前后的斜率分别为每年$3.190$和$0.906$。虚线是恒定速率$1.705$。
:::

真实速率可能经过数年才发生变化，而且数据既未给出矿工人数，也未给出矿井数量。

::: check chk:ppp-nonhomogeneous
1. 第一小时内，顾客以速率$\lambda(t) = 6t$到达。求前半小时无人到达的概率，以及在已知一小时内恰好有一人到达的条件下，该名顾客到达时间的分布。
2. 如何用指数间隔抽取出问题1中到达时间？
3. 在@eq:ppp-profile中，为什么对这套事故数据做拟合时，速率$n_1/(c - a)$趋于无穷大却不能使$c \to a$取到最大值？
:::
