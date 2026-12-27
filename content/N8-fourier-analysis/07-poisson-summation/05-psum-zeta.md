---
title: zeta 函数与高斯和
---

由 theta 函数的定律可得到两个结果。一个是在正轴上使用它，另一个是在靠近虚轴上的点时使用它。

## 函数方程，再读一遍

N5 证明了 zeta 函数的函数方程 $\Lambda(s) = \Lambda(1 - s)$（@thm:gz-functional-equation），其中 $\Lambda(s) = \pi^{-s/2} \Gamma(\frac s2) \zeta(s)$。我们不重复证明，只看泊松求和在什么地方起作用。当 $\operatorname{Re} s > 1$ 时，@eq:gz-riemann-integral 给出 $\Lambda(s) = \int_0^\infty \frac{\vartheta(t) - 1}{2} \, t^{s/2 - 1} \, dt$。当 $t \to \infty$ 时，被积函数对每个 $s$ 都指数衰减。当 $t \to 0$ 时，它的量级为 $t^{-1/2 + \operatorname{Re} s/2 - 1}$，只有 $\operatorname{Re} s > 1$ 时它才可积。定律 $\vartheta(t) = t^{-1/2} \vartheta(\frac1t)$ 把 $(0, 1)$ 上的部分移到 $(1, \infty)$ 上。结果是 @eq:gz-lambda，它在 $s \mapsto 1 - s$ 下对称。

$\Lambda$ 的两个极点来自泊松公式中指标 $0$ 的项。项 $n = 0$ 是从 $\vartheta$ 中减去的 $1$，它给出 $-\frac1s$。项 $k = 0$ 是 $t^{-1/2} = \hat f(0)$，它给出 $\frac{1}{s - 1}$。所以 $\zeta$ 在 $1$ 处的极点来自高斯函数的积分。@exr:psum-zeta-general 从任意偶施瓦茨函数出发证明了函数方程。

## 高斯和

设 $N \ge 1$ 为整数。二次高斯和是
$$ G(N) = \sum_{n=0}^{N-1} e^{2\pi i n^2/N} . $$ {#eq:psum-gauss-def}
它的$N$项位于单位圆上。对于$N = 5$，模$5$的平方是$0, 1, 4, 4, 1$，所以$G(5) = 1 + 2 e^{2\pi i/5} + 2 e^{-2\pi i/5} = 1 + 4 \cos 72^\circ = \sqrt5 = 2.2360680$。

数论教材T1中，对奇素数$p$定义了勒让德符号的高斯和，即$\sum_a \big( \frac ap \big) e^{2\pi i a/p}$。这个数值相同：$1 + \big( \frac ap \big)$是模$p$下满足$n^2 \equiv a$和$\sum_a e^{2\pi i a/p} = 0$的$n$的个数。T1通过代数证明其平方为$p$或$-p$。因此，$G(p)$是两个数中的一个，即$\pm\sqrt p$或$\pm i\sqrt p$。符号的确定较为困难，高斯花了四年时间才找到它。泊松求和证明该符号恒为正，如@fig:psum-gauss-sum所示。

::: figure fig:psum-gauss-sum {fig=n8-psum-gauss-sum width=0.95}
$G(p)$ 的部分和，由从 $0$ 出发的单位步长连接而成。(a) $p = 5$：路径终点在实轴上的 $\sqrt5 = 2.2361$。(b) $p = 13$：路径终点在 $\sqrt{13} = 3.6056$。$n$ 与 $p - n$ 的步长相等，所以路径的后半段是前半段的逆序重复。
:::

::: proposition prop:psum-gauss-sum (高斯和的值) {lean="none: Mathlib has the square of a Gauss sum but not the sign of the quadratic Gauss sum"}
对每一个整数 $N \ge 1$，
$$ G(N) = \frac{(1 + i)(1 + i^{-N})}{2} \, \sqrt N . $$ {#eq:psum-gauss-sum}
特别地，对奇素数$p$，若$p \equiv 1 \pmod 4$，则$G(p) = \sqrt p$；若$p \equiv 3 \pmod 4$，则$G(p) = i\sqrt p$。
:::

::: proof
计划是把$z = \varepsilon - \frac{2i}{N}$代入$\vartheta(z) = z^{-1/2} \vartheta(\frac1z)$，并令$\varepsilon \to 0$从上方趋近，比较两边。下面的估计对两种情况都适用。设$q \ge 1$和$b$为整数，且$\operatorname{Re} w > 0$。在@eq:psum-theta-shift中取$x = \frac bq$和$z = q^2 w$：
$$ \sum_{n \equiv b \; (q)} e^{-\pi w n^2} = \frac{1}{q\sqrt w} \, (1 + E), \qquad |E| \le 2 \sum_{k=1}^{\infty} e^{-\pi k^2 \rho/q^2}, \quad \rho = \operatorname{Re} \frac1w . $$ {#eq:psum-gauss-class}
求和遍历模$q$的同一个剩余类中的所有$n \in \mathbb{Z}$。若固定$q$，且$\rho \to \infty$，则$E \to 0$。

左边。由于$n^2$模$N$的值只取决于$n$模$N$，我们按$n$所属的模$b$的剩余类给$\vartheta(\varepsilon - \frac{2i}{N}) = \sum_n e^{-\pi\varepsilon n^2} e^{2\pi i n^2/N}$的项分组，并使用@eq:psum-gauss-class，其中取$q = N$和$w = \varepsilon$：
$$ \sqrt\varepsilon \; \vartheta\Big( \varepsilon - \frac{2i}{N} \Big) = \sum_{b=0}^{N-1} e^{2\pi i b^2/N} \, \sqrt\varepsilon \sum_{n \equiv b \; (N)} e^{-\pi\varepsilon n^2} \to \frac{G(N)}{N} . $$

右边。由于$z = -\frac{2i}{N} \big( 1 + \frac{iN\varepsilon}{2} \big)$，我们有
$$ \frac1z = \frac{iN}{2} \cdot \frac{1}{1 + iN\varepsilon/2} = \frac{iN}{2} + w, \qquad w = \frac{N^2\varepsilon/4}{1 + iN\varepsilon/2} . $$
这里 $\frac1w = \frac{4}{N^2\varepsilon} + \frac{2i}{N}$，所以 $\operatorname{Re} w > 0$ 且 $\rho = \frac{4}{N^2\varepsilon} \to \infty$。在 $\vartheta(\frac1z) = \sum_n e^{-\pi i N n^2/2} e^{-\pi w n^2}$ 中，第一个因子只取决于 $n$ 的奇偶性。当 $n$ 为偶数时，它是 $1$。当 $n$ 为奇数时，我们有 $n^2 \equiv 1 \pmod 8$，且它等于 $e^{-\pi i N/2} = i^{-N}$。因此，在 @eq:psum-gauss-class 中取 $q = 2$ 和 $b = 0, 1$，得到
$$ \vartheta\Big( \frac1z \Big) = \frac{1}{2\sqrt w} \big( (1 + E_0) + i^{-N} (1 + E_1) \big), \qquad E_0, E_1 \to 0 . $$
由于$w/\varepsilon \to \frac{N^2}{4}$，有$\sqrt\varepsilon \; \vartheta(\frac1z) \to \frac{1 + i^{-N}}{N}$。最后$\frac1z \to \frac{iN}{2}$，而这个极限的实部为正的平方根是$\sqrt{N/2} \; e^{\pi i/4} = \frac{1 + i}{2} \sqrt N$。所以
$$ \sqrt\varepsilon \; z^{-1/2} \, \vartheta\Big( \frac1z \Big) \to \frac{(1 + i)\sqrt N}{2} \cdot \frac{1 + i^{-N}}{N} . $$
两个极限相等，乘以$N$得@eq:psum-gauss-sum。对于$p \equiv 1 \pmod 4$，因子是$\frac{(1 + i)(1 - i)}{2} = 1$，对于$p \equiv 3 \pmod 4$，因子是$\frac{(1 + i)^2}{2} = i$。
:::

该公式也适用于偶数$N$。对于$N = 4m$，其因子是$1 + i$，对于$N = 4m + 2$，其因子是$0$。

::: algorithm alg:psum-gauss-sum (高斯和的部分和)
1. 输入：整数$N \ge 1$。
2. 置 $s = 0$。对 $n = 0, 1, \dots, N - 1$，用整数运算计算 $r = n^2 \bmod N$，把 $\cos\frac{2\pi r}{N} + i \sin\frac{2\pi r}{N}$ 加到 $s$ 上，并存储 $s$。
3. 输出：部分和的列表。最后一项为$G(N)$。
:::

```go file=examples/N8/poisson/poisson.go region=gauss
path := make([]complex128, N)
var s complex128
for n := range N {
    r := n * n % N
    sin, cos := math.Sincos(2 * math.Pi * float64(r) / float64(N))
    s += complex(cos, sin)
    path[n] = s
}
return path
```

按$N$取模可把角度保持在$[0, 2\pi)$内。该程序给出$G(5) = 2.2360680$、$G(7) = 2.6457513 \, i$和$G(13) = 3.6055513$，且对每个$N \le 200$，其结果与@eq:psum-gauss-sum的值相差不超过$10^{-11}$。

::: check chk:psum-zeta
1. 由@eq:psum-gauss-sum求出$G(8)$，并用定义检验。
2. 在$\Lambda(s)$的积分中，若求和改为遍历$\mathbb{Z}^2$，并用$\vartheta(t)^2$代替$\vartheta(t)$，那么在$0$附近，应用$t$的多少次幂来代替$t^{-1/2}$？
3. 证明：当$N$模$4$分别等于$1$、$0$、$3$或$2$时，$|G(N)|^2$分别等于$N$、$2N$、$N$或$0$。
:::
