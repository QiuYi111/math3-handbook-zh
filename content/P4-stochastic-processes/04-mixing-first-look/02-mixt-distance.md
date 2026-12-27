---
title: 到平稳状态的距离
---

本章中，$P$是定义在有限状态集$S$上的不可约链的转移矩阵，该集合至少包含两个状态，$\pi$是其平稳分布。它存在、唯一，且满足$\pi(x) > 0$对每个$x$（@thm:stationary-exists-unique）。时间记为$t = 0, 1, 2, \ldots$，$\log$表示自然对数。当需要更多条件时（例如遍历性或可逆性），会引用定理说明。

回顾P1内容，对于在$S$上的法则$\mu$和$\nu$
$$ d_{TV}(\mu, \nu) = \max_{B \subseteq S} |\mu(B) - \nu(B)| = \frac12 \sum_{y \in S} |\mu(y) - \nu(y)| = \sum_{y} (\mu(y) - \nu(y))^+ . $$ {#eq:mixt-tv}
我们从起点$x$开始，用$P^t(x, \cdot)$表示$X_t$的定律，并设定
$$ d(t) = \max_{x \in S} d_{TV}(P^t(x, \cdot), \pi) , \qquad \bar d(t) = \max_{x, y \in S} d_{TV}(P^t(x, \cdot), P^t(y, \cdot)) . $$ {#eq:mixt-d}
第一个是我們想要的量。第二个比較兩個起點，未提及$\pi$，且代數更優。

::: proposition prop:mixt-submultiplicative (两个距离) {lean="none: this library has only that the distance does not increase in time"}
对所有 $s, t \ge 0$：

1. $d(t) \le \bar d(t) \le 2 d(t)$;
2. $\bar d(s + t) \le \bar d(s) \, \bar d(t)$;
3. $d(t + 1) \le d(t)$ 和 $d(s + t) \le d(s) \, \bar d(t)$。
:::

::: proof
计划：将两个法则的差表示为一个质量，并让这个质量移动$t$步。

1. 第二个不等式是通过$\pi$得到的三角不等式。对于第一个不等式，令$B \subseteq S$。由于$\pi$为极值点，故有$\pi(B) = \sum_y \pi(y) P^t(y, B)$。因此得$P^t(x, B) - \pi(B) = \sum_y \pi(y) (P^t(x, B) - P^t(y, B)) \le \bar d(t)$。

2. 设$\mu$和$\nu$是定义在$S$上的法则，满足$\delta = d_{TV}(\mu, \nu) > 0$。函数$\mu' = (\mu - \nu)^+/\delta$和$\nu' = (\nu - \mu)^+/\delta$由@eq:mixt-tv构成，且满足$\mu - \nu = \delta(\mu' - \nu')$。因此
$$ \mu P^t - \nu P^t = \delta \, (\mu' P^t - \nu' P^t) = \delta \sum_{x, y} \mu'(x) \nu'(y) \big( P^t(x, \cdot) - P^t(y, \cdot) \big) . $$
每组$B$的和的值至多为$\bar d(t)$，因为权重之和为1。所以
$$ d_{TV}(\mu P^t, \nu P^t) \le d_{TV}(\mu, \nu) \, \bar d(t) . $$ {#eq:mixt-contraction}
这同样适用于$\delta = 0$。结合$\mu = P^s(x, \cdot)$和$\nu = P^s(y, \cdot)$，可得第二项结论。

3. 取@eq:mixt-contraction中的$\mu = P^s(x, \cdot)$和$\nu = \pi$。由于$\pi P^t = \pi$，得$d(s + t) \le d(s) \, \bar d(t)$。一步情形带有$\bar d(1) \le 1$的情况是第一个结论。
:::

第二部分说明为何一个数可以描述链条的速度。如果$\bar d(s) \le e^{-1}$对某个$s$成立，那么$\bar d(ks) \le e^{-k}$对每个$k$成立。因此，在时间$s$之后，距离至少每$s$步减少$e$倍。

## 混合时间

::: definition def:mixt-mixing-time (混合时间)
设 $0 < \varepsilon < 1$。链在水平 $\varepsilon$ 处的**混合时间**为
$$ t_{\mathrm{mix}}(\varepsilon) = \min \{ t \ge 0 : d(t) \le \varepsilon \} . $$
:::

::: lean def:mixt-mixing-time
:::

对于非周期链，收敛定理给出$d(t) \to 0$，因此$t_{\mathrm{mix}}(\varepsilon)$是有限的。由于$d$不会增加，故$d(t) \le \varepsilon$对所有$t \ge t_{\mathrm{mix}}(\varepsilon)$成立。通常取的水平是$\varepsilon = \frac14$。选择并不重要，因为任何低于$\frac12$的水平都能控制其他所有水平：
$$ t_{\mathrm{mix}}(2^{-k}) \le k \, t_{\mathrm{mix}}(\tfrac14) \qquad (k \ge 1) . $$ {#eq:mixt-levels}
确实，对于$t = t_{\mathrm{mix}}(\frac14)$我们有$\bar d(t) \le 2 d(t) \le \frac12$。所以$d(kt) \le \bar d(kt) \le 2^{-k}$由@prop:mixt-submultiplicative得出。

::: example ex:mixt-cycle-distance (20个状态的循环)
在循环 $\mathbb{Z}_{20}$ 上的随机游走以概率 $\frac12$ 停留，以概率 $\frac14$ 走到两个邻居中的每一个。它的平稳分布是均匀分布。矩阵 $20 \times 20$ 的幂给出 $d(10) \approx 0.535$、$d(37) \approx 0.255$ 和 $d(38) \approx 0.248$。所以 $t_{\mathrm{mix}}(\frac14) = 38$（@fig:mixt-distance）。第二个距离满足 $\bar d(20) \approx 0.765$ 和 $\bar d(40) \approx 0.469$，而 $\bar d(20)^2 \approx 0.586$ 是 $\bar d(40)$ 的一个有效但不紧的界。由 @eq:mixt-levels，$t_{\mathrm{mix}}(\frac1{128}) \le 7 \cdot 38 = 266$。真值是 178。
:::

::: figure fig:mixt-distance {fig=p4-mixt-distance width=1.0 panels=2}
在20个状态的循环上进行懒散行走。在（a）中，规律$X_t$从峰值扩散至取值为$\frac1{20}$的均匀规律，垂直轴中点为$\frac1{10}$。在（b）中，距离初始为$\frac{19}{20}$，经过38步后降至$\frac14$。
:::

::: algorithm alg:mixt-tv (矩阵的幂次距离)
该函数在每一步将$P^t$乘以$P$，并选取距离$\pi$最远的那一行。对于具有$N$个状态的链，每步需要$N^3$次乘法，因此适用于大约一百个状态的情况。

```go file=examples/P4/mixing/mixing.go region=tv
// Mul returns the matrix product PQ.
func Mul(P, Q Matrix) Matrix {
    R := zero(len(P))
    for x := range P {
        for z, p := range P[x] {
            for y, q := range Q[z] {
                R[x][y] += p * q
            }
        }
    }
    return R
}

// TV returns the total variation distance of two laws on the same finite set.
func TV(mu, nu []float64) float64 {
    s := 0.0
    for i := range mu {
        s += math.Abs(mu[i] - nu[i])
    }
    return s / 2
}

// Distance returns d(0), ..., d(T): d(t) is the largest total variation distance between a row of P^t and the
// stationary law pi.
func Distance(P Matrix, pi []float64, T int) []float64 {
    d, Pt := make([]float64, T+1), zero(len(P))
    for x := range Pt {
        Pt[x][x] = 1
    }
    for t := range d {
        for x := range Pt {
            d[t] = max(d[t], TV(Pt[x], pi))
        }
        Pt = Mul(Pt, P)
    }
    return d
}

// MixingTime returns the first t with d[t] <= eps, or -1 if there is none.
func MixingTime(d []float64, eps float64) int {
    for t, v := range d {
        if v <= eps {
            return t
        }
    }
    return -1
}
```
:::

::: lean alg:mixt-tv
:::

## 懒链

在状态数$n$为偶数时，循环上的行走若始终移动，则永远不会接近均匀分布。在偶数时刻，它总处于起始状态的奇偶性相同的状态上，因此$d(t) \ge \frac12$对每个$t$成立。这是第二章中的周期性现象，且有简单的解决方法。

::: definition def:mixt-lazy (懒链)
一条链是**懒链**，如果对每个状态$P(x, x) \ge \frac12$成立$x$。转移矩阵$P$的懒版本是$\frac12 (P + I)$。
:::

::: lean def:mixt-lazy
:::

懒版本在每一步之前抛一枚公平硬币，若出现正面则保持不动。P1 和 @exr:cmc-lazy已证明，如果 $P$是不可约的，则该链是不可约且非周期的，并且具有相同的平稳分布。反之，每一个懒链都是链（其矩阵元素为非负数）的懒版本，即矩阵为 $2P - I$。时间上代价是因子2，因为懒版本在 $t$步中大约完成 $t/2$次移动。作为回报，它没有周期性，第4.6节还显示了第二个优势：它的特征值不会为负。

::: pitfall pit:mixt-level (二分之一的水平毫无意义。)
本章的层级低于$\frac12$。在$\varepsilon = \frac12$处，界$\bar d(t) \le 2 d(t)$只给出$\bar d(t) \le 1$，而@eq:mixt-levels没有对应情形。在偶数环上每一步都移动的随机游走，其$d(t) = \frac12$在极限中成立，并且它在任何更低层级都不会混合。
:::

::: check chk:mixt-distance
1. 一条链满足$d(100) \le 0.1$。界$d(300)$。
2. $P$的各行都相等。$\pi$、$d(1)$和$t_{\mathrm{mix}}(\varepsilon)$分别是多少？
3. 为什么在$d(t)$中对各起点取最大值，也能作为随机起点的界？
:::
