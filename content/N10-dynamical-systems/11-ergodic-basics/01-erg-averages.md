---
title: 时间平均
---

在@fig:erg-opening中，每条曲线是某个函数沿一条轨道的累积平均。全章中，$X$是紧致度量空间，$f \colon X \to X$连续，$C(X)$是$X$上连续实值函数的空间，其范数为$\|\varphi\| = \max_X |\varphi|$。

::: definition def:erg-birkhoff-average (伯克霍夫平均)
设 $\varphi \in C(X)$、$x \in X$ 和 $n \ge 1$。沿 $x$ 的轨道的 $\varphi$ 的**比尔霍夫平均值**是
$$ A_n \varphi(x) = \frac1n \sum_{k=0}^{n-1} \varphi\bigl(f^k(x)\bigr) . $$ {#eq:erg-average}
当极限$\varphi^*(x) = \lim_{n \to \infty} A_n \varphi(x)$存在时，它是$\varphi$在$x$处的时间平均值。
:::

每个$A_n$都关于$\varphi$线性，且满足$|A_n \varphi(x)| \le \|\varphi\|$和$A_n 1 = 1$。由这两个和式立即得到两个事实：
$$ A_n(\varphi \circ f)(x) - A_n \varphi(x) = \frac{\varphi(f^n x) - \varphi(x)}{n} , \qquad \bigl| A_n(\varphi \circ f) - A_n \varphi \bigr| \le \frac{2 \|\varphi\|}{n} . $$ {#eq:erg-shift}
所以轨道上的时间平均值不会发生变化：$\varphi^*(f x) = \varphi^*(x)$只要一侧存在。

在圆$\mathbb{S} = \mathbb{R}/\mathbb{Z}$上，函数$e_k(x) = e^{2\pi i k x}$（$k \in \mathbb{Z}$）使旋转$R_\alpha(x) = x + \alpha$的平均值可以显式计算。这里允许$\varphi$为复值，定义相同。对$k \ne 0$且$\alpha$为无理数，有$e_k(x + j\alpha) = e_k(x) \, \omega^j$，其中$\omega = e^{2\pi i k \alpha} \ne 1$，由此几何和给出
$$ A_n e_k(x) = \frac{e_k(x)}{n} \, \frac{\omega^n - 1}{\omega - 1} , \qquad \bigl| A_n e_k(x) \bigr| \le \frac{2}{n \, |\omega - 1|} = \frac{1}{n \, |\sin \pi k \alpha|} . $$ {#eq:erg-rotation-sum}
对$\varphi(x) = \cos 2\pi x$，即$e_1$的实部，以及黄金数$\alpha = \frac{\sqrt5 - 1}{2}$，上界为$1.0729/n$。由$x = 0$算出的平均值：在$n = 10$时为$0.0112$，在$n = 10^3$时为$-2.98 \times 10^{-5}$，在$n = 10^6$时为$1.50 \times 10^{-8}$。每个起点都给出极限$0 = \int_0^1 \cos 2\pi x \, dx$，即空间平均值。

倍增映射$D(x) = 2x \bmod 1$的表现不同。在不动点$0$处，$\cos 2\pi x$的每个平均值都是$1$。在 $2$-周期$\{\frac13, \frac23\}$上，对每个$n$其平均值均为$-\frac12$。若一个点的二进制展开由长的零块与更长的$01$块交替组成，其平均值将永远在接近$1$与接近$-\frac12$之间摆动（@exr:erg-doubling-many）。精确计算$\sqrt2 - 1$的轨道，在$n = 10^4$时给出$0.0103$，其平均值似乎漂向$0$。

带有吸引不动点的映射给出第三种情形。设$S(x) = x^2(3 - 2x)$在$[0, 1]$上。它的不动点为$0$、$\frac12$和$1$，其中$S'(0) = S'(1) = 0$，且$S'(\frac12) = \frac32$。从$[0, \frac12)$出发的轨道趋于$0$，从$(\frac12, 1]$出发的轨道趋于$1$（@fig:erg-two-integrals）。对$\varphi(x) = x$，从$0.45$出发的平均值在$n = 10$时为$0.21283$，在$n = 100$时为$0.021283$。轨道级数收敛，所以平均值像$2.128/n$那样衰减。从$0.55$出发，平均值在$n = 100$时为$0.97872$，并趋于$1$。时间平均值处处存在，并取决于$\frac12$的哪一侧。

::: figure fig:erg-two-integrals {fig=n10-erg-two-integrals panels=2 width=1.0}
(a) $S(x) = x^2(3 - 2x)$ 的蛛网图，蛛网来自 $0.45$ 和 $0.55$。(b) $\varphi(x) = x$ 沿两条轨道的平均值，对于 $n \le 100$；当 $n = 100$ 时，它们分别为 $0.021283$ 和 $0.97872$。
:::

逻辑斯蒂映射 $L(x) = 4x(1 - x)$ 是混沌的，但它的平均值会趋于稳定。从 $x = 0.3$ 出发，$\cos 2\pi x$ 的平均值在 $n = 10$、$10^3$、$10^4$ 和 $10^6$ 时分别为 $0.2408$、$0.2868$、$0.3010$ 和 $0.30413$，而 $x$ 的平均值在 $n = 10^6$ 时达到 $0.50008$。@fig:erg-histogram 解释了这两个数值。前 $10^6$ 个点落在 $40$ 个桶中的每一个里的比例，遵循密度
$$ \rho(x) = \frac{1}{\pi \sqrt{x(1 - x)}} , \qquad 0 < x < 1 , $$ {#eq:erg-logistic-density}
在每个桶内误差不超过 $1.4$%。所以 $\varphi$ 的平均值应为 $\int_0^1 \varphi \rho \, dx$。对于 $\varphi(x) = x$，由对称性可知它是 $\frac12$。对于 $\cos 2\pi x$，作代换 $x = \sin^2(\pi y/2)$ 可得 $\int_0^1 \cos(\pi(1 - \cos \pi y)) \, dy = -J_0(\pi) = 0.30424$，其中 $J_0$ 是贝塞尔函数。@sec:erg-invariant-integrals 证明了 $\rho$ 的作用。

::: figure fig:erg-histogram {fig=n10-erg-histogram panels=1 width=1.0}
轨道在 $L$ 下从 $0.3$ 出发的前 $10^6$ 个点的直方图，分为 $40$ 个桶，按面积 $1$ 缩放，与密度 $1/(\pi \sqrt{x(1-x)})$ 对照。每根柱与密度在该桶上的平均值之差不超过 $1.4$%。
:::

::: pitfall pit:erg-float-orbit
$L$ 的浮点轨道不是 $0.3$ 的轨道。误差每一步都会翻倍，所以大约 $50$ 步之后，算出的点就与真实轨道毫无关系了。直方图描述的是算出的伪轨道，它与 $\rho$ 相符；如最后一节所述，几乎所有初始点的真实轨道也与它相符。用精确算术计算，如 @fig:erg-opening 中的倍增映射，每步需要一个比特。
:::

在浮点运算中，长求和需要小心。把一个小项加到一个大和上，会丢失小项的低位；经过 $10^6$ 步，这些损失会累积起来。补偿求和把这些丢失的量保存在第二个变量里。

::: algorithm alg:erg-average (带有补偿求和的伯克霍夫平均值)
1. 输入：映射 $f$，函数 $\varphi$，起点 $x$，以及递增的检查点 $n_1 < n_2 < \cdots$
2. $s \leftarrow 0$, $c \leftarrow 0$, $k \leftarrow 0$
3. 对每个检查点 $n_j$，当 $k < n_j$ 时：令 $v \leftarrow \varphi(x)$，$t \leftarrow s + v$；把 $t$ 中丢失的比特加到 $c$ 上，若 $|s| \ge |v|$ 则这些比特为 $(s - t) + v$，否则为 $(v - t) + s$
4. 然后 $s \leftarrow t$，$x \leftarrow f(x)$，$k \leftarrow k + 1$，并且在 $k = n_j$ 时输出 $(s + c)/n_j$
:::

`ergodic`包中的函数`Average`遵循该算法。

```go file=examples/N10/ergodic/ergodic.go region=average
out := make([]float64, 0, len(checkpoints))
sum, comp := 0.0, 0.0
k := 0
for _, n := range checkpoints {
    for ; k < n; k++ {
        v := g(x)
        t := sum + v
        if math.Abs(sum) >= math.Abs(v) {
            comp += (sum - t) + v // the bits of v lost in t
        } else {
            comp += (v - t) + sum // the bits of sum lost in t
        }
        sum = t
        x = f(x)
    }
    out = append(out, (sum+comp)/float64(n))
}
return out
```

检验值取常数 $0.1$，它没有精确的二进制表示。直接相加 $10^7$ 次，比起 $10^6$ 少了 $1.61 \times 10^{-4}$，而补偿求和给出 $10^6$，精确到最后一位。

::: check chk:erg-averages
1. 对每个 $n$，求旋转 $R_{1/4}$ 和 $\varphi(x) = \cos 2\pi x$ 的 $A_n \varphi(0)$。
2. 为什么在 $S$ 作用下，$0.45$ 的轨道上的 $A_n \varphi(x)$ 会按 $c/n$ 的速度减小，而不是趋于一个正数？
3. 由 $|\omega - 1| = 2 |\sin \pi k \alpha|$ 推出 @eq:erg-rotation-sum 中的界。
:::
