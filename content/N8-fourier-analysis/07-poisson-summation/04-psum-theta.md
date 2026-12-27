---
title: θ函数
---

N5 用 theta 函数 $\theta(t) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 t}$（@def:gz-theta）延拓 zeta 函数，并从一道习题中取用其变换律 @prop:gz-theta。本卷中，$\theta$ 是一个角，所以我们用这个字母的另一种形式来写同一个函数：
$$ \vartheta(t) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 t} = 1 + 2 \sum_{n=1}^{\infty} e^{-\pi n^2 t} \qquad (t > 0) . $$ {#eq:psum-theta-def}

::: theorem thm:psum-theta (theta 函数的变换律)
对每一个 $t > 0$ 都成立
$$ \vartheta\Big( \frac1t \Big) = \sqrt t \; \vartheta(t) . $$ {#eq:psum-theta}
:::

::: proof
设$f(x) = e^{-\pi x^2/t}$为一个施瓦茨函数。由@thm:ftr-gaussian与$\delta = \frac1t$可知，$\hat f(\xi) = \sqrt t \, e^{-\pi t \xi^2}$。公式@eq:psum-poisson-zero说明$\sum_n e^{-\pi n^2/t} = \sqrt t \, \sum_k e^{-\pi t k^2}$。
:::

::: lean thm:psum-theta
:::

这证明了@prop:gz-theta。@exr:gz-theta-proof中的证明是针对一个函数的论证。

对 $t \to \infty$，$\vartheta(t) \to 1$ 呈指数级快。当 $t$ 很小时，该定律给出 $\vartheta(t) = t^{-1/2} \vartheta(\frac1t)$，因此 $\vartheta(t) - t^{-1/2}$ 约为 $2 t^{-1/2} e^{-\pi/t}$。在 $t = 0.1$ 处，这个差为 $1.4 \cdot 10^{-13}$。@fig:psum-theta 展示了这种情形。

::: figure fig:psum-theta {fig=n8-psum-theta width=0.85}
$0 < t \le 4$ 时的 theta 函数 $\vartheta(t)$（实线）与 $\vartheta(\frac1t) = \sqrt t \, \vartheta(t)$（虚线）。它们在固定点 $t = 1$ 相交，高度为 $\vartheta(1) = 1.0864$。当 $t < \frac12$ 时，实线接近 $t^{-1/2}$；当 $t > 2$ 时，实线接近 $1$。
:::

在固定点$t = 1$，该法则对值本身没有说明，但确定了斜率：$\vartheta'(1) = -\frac14 \vartheta(1)$（@exr:psum-theta-hermite）。该值本身以闭合形式已知：
$$ \vartheta(1) = \frac{\pi^{1/4}}{\Gamma(3/4)} = 1.0864348\ldots $$ {#eq:psum-theta-one}
我们不加证明地陈述这一点。它源于雅可比公式$\vartheta(1)^2 = \frac{2K}{\pi}$，其中$K = \int_0^{\pi/2} (1 - \frac12 \sin^2 \varphi)^{-1/2} d\varphi$是一个椭圆积分，其值可通过伽马函数求得[@jacobi1829；@olver2026第19和20章]。

## 计算 theta

该定律把每个 $t > 0$ 化成一个至少为 $1$ 的数。在那里，含 $|n| \ge 4$ 的项之和小于 $3 \cdot 10^{-22}$。

::: algorithm alg:psum-theta (用更快的求和计算 theta 函数)
1. 输入：一个数 $t > 0$。
2. 若$t < 1$，按以下步骤计算$\vartheta(\frac1t)$，并返回$t^{-1/2} \vartheta(\frac1t)$。
3. 令 $s = 0$，对 $n = 1, 2, \dots$ 计算 $a = e^{-\pi n^2 t}$。当 $a < 10^{-17}$ 时停止；否则把 $a$ 加到 $s$。
4. 输出：$1 + 2s$。
:::

```go file=examples/N8/poisson/poisson.go region=theta
if t < 1 {
    return Theta(1/t) / math.Sqrt(t)
}
s := 0.0
for n := 1.0; ; n++ {
    a := math.Exp(-math.Pi * n * n * t)
    if a < 1e-17 {
        return 1 + 2*s
    }
    s += a
}
```

在 $t = 0.01$ 处，程序计算 $10 \, \vartheta(100)$。这里 $e^{-100\pi}$ 小于 $10^{-136}$，所以答案来自 $n = 0$ 项，为 $10.0000000$。定义级数需要 $|n| \le 26$，即 $53$ 项，才能得到十位数字（@exr:psum-theta-compute）。

## 两个变量的雅可比theta函数

把公式 @eq:psum-poisson 用在一般的 $x$ 上会得到更多信息，且高斯函数允许复参数。对 $x \in \mathbb{C}$ 和 $\operatorname{Re} z > 0$，令
$$ \vartheta(x, z) = \sum_{n \in \mathbb{Z}} e^{-\pi n^2 z} e^{2\pi i n x} . $$ {#eq:psum-theta-two}
所以 $\vartheta(0, t) = \vartheta(t)$，对复的 $z$ 我们也写作 $\vartheta(z) = \vartheta(0, z)$。热核为 $H_t(\theta) = \vartheta(\frac{\theta}{2\pi}, \frac t\pi)$。当 $|x| \le R$ 和 $\operatorname{Re} z \ge \sigma > 0$ 时，各项至多为 $e^{-\pi\sigma n^2 + 2\pi R|n|}$，它们的和有限。所以 $\vartheta(x, z)$ 连续，且对每个变量全纯。平方根 $\sqrt z$ 取实部为正的那个分支，它在 $\operatorname{Re} z > 0$ 上全纯。

::: proposition prop:psum-theta-two (二变量的变换)
设 $x \in \mathbb{C}$ 和 $\operatorname{Re} z > 0$。则
$$ \sum_{n \in \mathbb{Z}} e^{-\pi z (x + n)^2} = \frac{1}{\sqrt z} \sum_{k \in \mathbb{Z}} e^{-\pi k^2/z} e^{2\pi i k x} , $$ {#eq:psum-theta-shift}
也就是说，$\vartheta(x, \frac1z) = \sqrt z \; e^{-\pi z x^2} \, \vartheta(izx, z)$。特别地，$\vartheta(\frac1z) = \sqrt z \, \vartheta(z)$。
:::

::: proof
对于$z > 0$和实数$x$，这是函数$e^{-\pi z x^2}$的@eq:psum-poisson，其变换为$z^{-1/2} e^{-\pi\xi^2/z}$。

固定一个实数$x$。两边在半平面$\operatorname{Re} z > 0$上关于$z$都是全纯的：存在$\operatorname{Re} \frac1z = \frac{\operatorname{Re} z}{|z|^2} > 0$，且两个级数在紧集上一致收敛。它们在正实轴上相等，因此由恒等定理（@thm:cif-identity），它们在整个半平面上相等。

现在固定 $z$。两边都是 $x$ 的整函数，并且在实数 $x$ 上相等。由恒等定理可知，它们在所有 $x \in \mathbb{C}$ 上都相等。

@eq:psum-theta-shift的右边是$z^{-1/2} \vartheta(x, \frac1z)$。左边是$(x + n)^2 = x^2 + 2nx + n^2$和$-2\pi z n x = 2\pi i n (izx)$。所以左边是$e^{-\pi z x^2} \vartheta(izx, z)$。
:::

::: lean prop:psum-theta-two
:::

当 $x$ 为实数且 $z = \frac{\pi}{t}$ 时，@eq:psum-theta-shift 又是 @eq:psum-heat。该函数在 $x$ 中的周期是 $1$。平移 $iz$ 得到 $\vartheta(x + iz, z) = e^{\pi z - 2\pi i x} \vartheta(x, z)$，因为 $-\pi n^2 z - 2\pi n z = -\pi (n + 1)^2 z + \pi z$。N5 第13章的椭圆函数就是雅可比用这类函数构造的。

::: check chk:psum-theta
1. 计算 $\vartheta(4)$ 至小数点后六位，并推导 $\vartheta(\frac14)$。
2. 在 @eq:psum-poisson 中取哪个 $f$ 和哪个 $x$，能得到 $\sum_n (-1)^n e^{-\pi n^2 t} = t^{-1/2} \sum_k e^{-\pi (k + 1/2)^2/t}$？
3. 证明 $\vartheta(z + 2i) = \vartheta(z)$ 对于 $\operatorname{Re} z > 0$。
:::
