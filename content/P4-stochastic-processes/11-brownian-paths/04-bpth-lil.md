---
title: 重对数律
---

现在固定起点，让时间增大。令
$$ \psi(t) = \sqrt{2 t \log \log t} , \qquad t > e . $$ {#eq:bpth-psi}
对某个固定时间$t$，$B_t$超过$\psi(t)$的概率很小，但路径有很多机会。P3给出了独立同分布随机变量之和的结果，未作证明（@prop:slaw-lil）。我们证明布朗运动的情形。首先需要时间区间上的最大值。

::: lemma lem:bpth-maximal (Lévy路径不等式) {lean="none: the proof needs the reflection principle or Doob's inequality in continuous time, which are not in Lean yet"}
对于$T > 0$和$\lambda > 0$，
$$ \mathbb{P}\Big( \sup_{0 \le s \le T} B_s \ge \lambda \Big) \le 2 \, \mathbb{P}(B_T \ge \lambda) . $$
:::

::: proof
令$0 < \mu < \lambda$。网格值$B(kT 2^{-j})$（$1 \le k \le 2^j$）是独立对称随机变量之和。由@prop:slaw-levy-inequality，它们的最大值至少为$\mu$的概率至多为$2 \, \mathbb{P}(B_T \ge \mu)$。由路径的连续性，网格上的最大值$j$大于$\mu$的事件随$j \to \infty$增大而趋于事件$\{\sup_{s \le T} B_s > \mu\}$。所以
$$ \mathbb{P}\Big( \sup_{s \le T} B_s \ge \lambda \Big) \le \mathbb{P}\Big( \sup_{s \le T} B_s > \mu \Big) \le 2 \, \mathbb{P}(B_T \ge \mu) , $$
右边在$\mu \uparrow \lambda$时趋于$2 \, \mathbb{P}(B_T \ge \lambda)$。
:::

::: theorem thm:bpth-lil (布朗运动的重对数律) {lean="none: the law of the iterated logarithm for Brownian motion has a long proof that is not in Lean yet"}
几乎必然地
$$ \limsup_{t \to \infty} \frac{B_t}{\sqrt{2 t \log \log t}} = 1 \qquad \text{and} \qquad \liminf_{t \to \infty} \frac{B_t}{\sqrt{2 t \log \log t}} = -1 . $$
:::

::: proof
*上界。* 设 $\varepsilon > 0$，并选取 $q > 1$ 满足 $(1 + \varepsilon)^2 > q$。由 @lem:bpth-maximal 和 @lem:bpth-tails，对所有充分大的 $n$，
$$ \mathbb{P}\Big( \sup_{s \le q^n} B_s \ge (1 + \varepsilon) \psi(q^{n-1}) \Big) \le 2 \, \mathbb{P}\Big( Z \ge (1 + \varepsilon) \sqrt{\tfrac{2}{q} \log \log q^{n-1}} \Big) \le \big((n - 1) \log q\big)^{-(1 + \varepsilon)^2 / q} . $$
指数小于$-1$，所以这些数之和有限。由第一Borel-Cantelli引理，几乎必然地，对所有足够大的$n$和所有$t \in [q^{n-1}, q^n]$，有$B_t \le (1 + \varepsilon) \psi(q^{n-1}) \le (1 + \varepsilon) \psi(t)$，因为$\psi$是递增的。所以上极限几乎必然至多为$1 + \varepsilon$。取$\varepsilon = \frac1k$（$k = 1, 2, \ldots$）。

*下界。* 设$q \ge 2$为整数，令$D_n = B_{q^n} - B_{q^{n-1}}$。这些增量相互独立，且$D_n \sim N(0, \theta^2 q^n)$，其中$\theta = \sqrt{1 - 1/q}$。令$x_n = \sqrt{2 \log(n \log q)}$。对所有足够大的$n$，@lem:bpth-tails给出
$$ \mathbb{P}\big( D_n \ge \theta \, \psi(q^n) \big) = \mathbb{P}(Z \ge x_n) \ge \frac{\varphi(x_n)}{2 x_n} = \frac{1}{2 \sqrt{2\pi} \, x_n \, n \log q} . $$
$1 / (n \sqrt{\log n})$的和为无穷大，所以由第二Borel-Cantelli引理（@thm:borel-cantelli-second），几乎必然地，$D_n \ge \theta \psi(q^n)$对无穷多个$n$成立。布朗运动$-B$的上界几乎必然地给出：$B_{q^{n-1}} \ge -2 \psi(q^{n-1}) \ge -2 \psi(q^n) / \sqrt q$对所有足够大的$n$成立。因此对无穷多个$n$，
$$ B_{q^n} = D_n + B_{q^{n-1}} \ge \Big( \sqrt{1 - \tfrac1q} - \tfrac{2}{\sqrt q} \Big) \psi(q^n) . $$
几乎必然地，这对每个整数$q \ge 2$都成立，且括号内的式子随$q \to \infty$趋于$1$。所以上极限至少为$1$。下极限的结论是上极限结论应用于$-B$的情形。
:::

时间$q^n$相距很远。这使得增量$D_n$几乎与值$B_{q^n}$一样大，所以这些值的行为如同独立试验。到时间$q^n$时已有$n$次试验，而$\log n$约为$\log \log q^n$。双重对数正是由此而来。

::: corollary cor:bpth-local-lil (时间0处的规律) {lean="none: the proof rests on the law of the iterated logarithm for Brownian motion, which is not in Lean yet"}
设 $s \ge 0$。几乎必然地
$$ \limsup_{h \downarrow 0} \frac{B_{s+h} - B_s}{\sqrt{2 h \log \log(1/h)}} = 1 \qquad \text{and} \qquad \liminf_{h \downarrow 0} \frac{B_{s+h} - B_s}{\sqrt{2 h \log \log(1/h)}} = -1 . $$
:::

::: proof
由@thm:brown-invariance的平移不变性，可取$s = 0$。由时间反演$X_0 = 0$，$X_t = t B_{1/t}$是布朗运动。取$t = 1/h$，有$X_{1/h} = B_h / h$，且
$$ \frac{X_{1/h}}{\psi(1/h)} = \frac{B_h}{h \sqrt{(2/h) \log \log(1/h)}} = \frac{B_h}{\sqrt{2 h \log \log(1/h)}} . $$
当$h \downarrow 0$时，对$X$应用@thm:bpth-lil可得两个极限。
:::

@fig:bpth-inversion展示了$B \mapsto X$对一条路径的映射。

::: figure fig:bpth-inversion {fig=p4-bpth-inversion width=1.0 panels=2}
一条模拟路径的时间反演，取自numpy种子$6$。(a)路径$B$在$[0, 4]$上。(b)路径$X_t = t B_{1/t}$在$[0, 4]$上，由相同的值得到。$B$在$[1, 4]$上的片段给出$X$在$[\frac14, 1]$上的片段（同色），反之亦然。时间$1$处的值相同。
:::

推论中的零概率事件依赖于$s$。时间$h$上增量的三种大小现在清楚了。在固定时间$s$、固定$h$下，它是$\sqrt h$。固定$s$时，沿$h \downarrow 0$的最大增量要乘以因子$\sqrt{2 \log \log(1/h)}$。对最差的$s$，因子是$\sqrt{2 \log(1/h)}$。对$h = 2^{-20}$，两个因子分别为$2.29$和$5.27$。

## 模拟无法展示的极限 {#sec:bpth-lil-slow}

双对数增长很慢，普通模拟只能覆盖它极小的一部分。在$t = 10^6$处，界为$\psi(t) = 2.29 \sqrt t$，而$B_t$超过它的概率为$0.011$。在$t = 10^{100}$处有$\psi(t) = 3.30 \sqrt t$。要进一步推进，@alg:bpth-lil在时刻$t = e^{kd}$模拟$B_t / \sqrt t$。各步服从精确的高斯分布。

::: algorithm alg:bpth-lil (对数时钟上该律的商) {lean="none: this library has only one identity, not the law of the path and the program"}
```go file=examples/P4/bmpaths/bmpaths.go region=lil
// LogPath returns B(t)/sqrt(t) at the times t = e^(kd) for k = 0, ..., n.
// From t to t' the value is multiplied by sqrt(t/t'), and the increment
// B(t') - B(t) adds a normal variable with the variance 1 - t/t'.
func LogPath(rng *rand.Rand, n int, d float64) []float64 {
    keep, sd := math.Exp(-d/2), math.Sqrt(-math.Expm1(-d))
    x := make([]float64, n+1)
    x[0] = rng.NormFloat64()
    for k := 1; k <= n; k++ {
        x[k] = keep*x[k-1] + sd*rng.NormFloat64()
    }
    return x
}

// Peaks returns, for each j = 1, 2, ..., the largest B(t)/sqrt(2 t log log t)
// over the times of the path with 2^j <= log t < 2^(j+1).
func Peaks(x []float64, d float64) []float64 {
    var out []float64
    end := float64(len(x)-1) * d
    for lo := 2.0; 2*lo <= end; lo *= 2 {
        top := math.Inf(-1)
        for k := int(math.Ceil(lo / d)); float64(k)*d < 2*lo; k++ {
            top = max(top, x[k]/math.Sqrt(2*math.Log(float64(k)*d)))
        }
        out = append(out, top)
    }
    return out
}
```
:::

取$d = \frac1{16}$和$2^{21}$步后，时钟达到$\log t = 2^{17}$。取自Go种子$1$的路径，在各块$2^j \le \log t < 2^{j+1}$上的最大商$B_t / \psi(t)$，对$j = 4, 8, 12$和$16$分别为：
$$ 0.833 , \quad 0.964 , \quad 0.855 , \quad 0.981 . $$
同一路径的块$j = 7$给出$1.183$。其他种子在某些块中也给出大于$1$的值，@fig:bpth-lil展示了其中之一。最后一块结束于$t = e^{131072}$，在那里$\log \log t$只有$11.8$。这些数值大小合适。它们不能证明极限为$1$，定理也不需要它们。

::: figure fig:bpth-lil {fig=p4-bpth-lil width=1.0 panels=2}
两条模拟路径及曲线$\pm \psi(t)$（虚线）。(a)一条路径，共$2^{20}$步，每步长为$1$，取自numpy种子$5$。(b)对数时钟上从$\log t = 8$到$2^{17}$的商$B_t / \psi(t)$，取自numpy种子$4$。该路径在某些块中越过水平$1$，在其他块中保持在它下方，图中无法显示上极限。
:::

第13章把独立同分布变量之和嵌入布朗运动，并把@thm:bpth-lil推广到这些和上，正如P3所承诺的。

::: check chk:bpth-lil
1. 计算$\psi(10^6)$，并与$B_{10^6}$的标准差进行比较。
2. 下界的证明在哪里用到了上界？
3. 求$\limsup_{t \to \infty} B_t / \sqrt{t \log t}$和$\limsup_{t \to \infty} B_t / \sqrt t$（几乎必然）。
:::
