---
title: 计算常数
---

对给定的点和$N$，可以计算出@eq:anls-ls中的最佳常数$\Delta$。该定理离这个最佳常数还有多远？

## 一个矩阵

由@lem:anls-duality，$\Delta$是$\sum_n \big|\sum_r b_r e(n\alpha_r)\big|^2$在球面$\sum |b_r|^2 = 1$上的最大值。对$n$的求和是一个几何级数，其中心频率为$c = M + \frac{N + 1}2$：
$$ \sum_{n = M + 1}^{M + N} e(n\theta) = e(c\theta) \, \frac{\sin \pi N\theta}{\sin \pi\theta} . $$
取$b'_r = b_r e(c\alpha_r)$代替$b_r$时，由$|b'_r| = |b_r|$可知因子$e(c(\alpha_r - \alpha_s))$消失。因此$\Delta$与$M$无关，它是该实对称矩阵的最大特征值。
$$ K = (k_{rs}) , \qquad k_{rr} = N , \quad k_{rs} = \frac{\sin \pi N(\alpha_r - \alpha_s)}{\sin \pi(\alpha_r - \alpha_s)} \quad (r \ne s) . $$ {#eq:anls-kernel}
它的形式是平方和，所以特征值都不为负。

::: algorithm alg:anls-best-constant (给定点时的最佳常数)
**输入：** 点 $\alpha_1, \dots, \alpha_R$、长度$N$和步数。

1. 计算由@eq:anls-kernel给出的矩阵$K$。
2. 取$\mathbb R^R$中的向量$x$，使$Kx \ne 0$。
3. 在每一步中，计算$y = Kx$和商$\rho = \frac{x \cdot y}{x \cdot x}$。用$\frac y{\lVert y \rVert_2}$替换$x$，其中$\lVert y \rVert_2 = \sqrt{y \cdot y}$。

**输出：** 最后一个商 $\rho$。
:::

```go file=examples/T3/largesieve/constant.go region=power
// Power returns the quotient x·Kx / x·x after the given number of steps x -> Kx, for a symmetric matrix K.
func Power(K [][]float64, steps int) float64 {
    x := make([]float64, len(K))
    for r := range x {
        x[r] = 1 + 1/float64(r+2)
    }
    quotient := 0.0
    for range steps {
        y := make([]float64, len(K))
        xy := 0.0
        for r, row := range K {
            for s, k := range row {
                y[r] += k * x[s]
            }
            xy += x[r] * y[r]
        }
        quotient = xy / Energy(x)
        size := math.Sqrt(Energy(y))
        for r := range y {
            x[r] = y[r] / size
        }
    }
    return quotient
}
```

每个商$\rho$都是那种形式在某个向量上的取值，因此每一步之后都有$\rho \le \Delta$（@prop:rayleigh-quotient-extremum）。如果初始向量在最大特征值对应的空间中具有非零分量，那么它就趋向于$\Delta$。为了得到上界，我们使用迹。$K^j$的特征值是$K$的特征值的幂，而且都不为负，所以
$$ \Delta \le \big(\operatorname{tr} K^j\big)^{1/j} \le R^{1/j} \Delta . $$ {#eq:anls-trace}
对于$j = 2^{16}$，我们需要对矩阵连续平方16次；对于$R^{1/j} < 1.0001$，则需要用于$R \le 128$。表中的所有数字上，这两个界都一致。这些数字是用浮点数计算出来的，并没有经过证明。最后两列中的界是经过证明的。

| $Q$ | $N$ | 点 | 最佳常数 | $N + \frac1\delta - 1$ | $N + Q^2$ |
| --- | --- | --- | --- | --- | --- |
| 10 | 50 | 32 | 81.39 | 139 | 150 |
| 10 | 100 | 32 | 137.05 | 189 | 200 |
| 10 | 200 | 32 | 228.54 | 289 | 300 |
| 20 | 200 | 128 | 352.58 | 579 | 600 |

此处该定理与最佳常数相差不超过2倍。它只用了最小间距，而@fig:anls-farey中大多数相邻点的间距更大。@fig:anls-constant展示了$N$不超过200时的全部情况。对于$N = 1$，最佳常数是点数，即32。

::: figure fig:anls-constant {fig=t3-anls-constant width=0.85}
分母不超过10的分数。实线：$N \le 200$时的最佳常数。虚线：$N + \frac1\delta - 1 = N + 89$。点线：$N + Q^2 = N + 100$。点划线：由@prop:anls-weak得到的$\pi N + 90$。
:::

## 筛法的界限

第二个程序在@thm:anls-sieve中寻找最佳$Q$。它一次性计算所有$Q$的$L$。

::: algorithm alg:anls-sieve-bound (筛法的界限)
**输入：**长度$N$、界限$Q$，以及对素数$p \le Q$给出的数$\nu(p)$。

1. 把$h(q) = 1$填入$1 \le q \le Q$。
2. 对于每个素数$p \le Q$和每个$p$的倍数$q \le Q$，将$h(q)$乘以$\frac{\nu(p)}{p - \nu(p)}$，若$p^2 \mid q$则乘以0。
3. 计算每个$q$的$L(q) = h(1) + \dots + h(q)$。

**输出：**$\frac{N + q^2}{L(q)}$在$1 \le q \le Q$中的最小值，以及这个$q$。
:::

计算量为$O(Q \log\log Q)$，与埃拉托斯特尼筛法相同。该程序见`examples/T3/largesieve/sieve.go`，@sec:anls-sieve中表格的第二列就是由它得到的。我们测试了100组随机类的集合，把界限与真实数值作比较。数值从未超过界限。

::: check chk:anls-computing
1. 对$N = 4$和点$0, \frac12$计算$K$。你得到哪个$\Delta$？
2. 为什么$K$的迹等于$RN$？@eq:anls-trace对$j = 1$给出了怎样的界？
:::
