---
title: 鞍点法
---

## 以积分表示的系数 {#sec:acf-saddle-point-link link=N1}

本节把本章与N1的积分和幂级数联系起来。@sec:acf-saddle-bound的鞍点界偏大，它比准确值大的倍数按$n$的幂次增长。一个积分可以找出缺失的这个因子。设$A(z) = \sum a_k z^k$的半径为$R > 0$，并设$0 < r < R$。在圆周$z = r e^{i\theta}$上，
$$ a_n = \frac{1}{2\pi} \int_{-\pi}^{\pi} \frac{A(r e^{i\theta})}{r^n e^{i n \theta}} \, d\theta . $$ {#eq:acf-cauchy}
要看出这一点，展开$A(r e^{i\theta}) = \sum_k a_k r^k e^{i k \theta}$。级数在$\theta$上一致收敛：它的每一项都被$\lvert a_k \rvert r^k$控制，而$\sum \lvert a_k \rvert r^k$收敛，因此可以逐项积分。对于$k = n$，$e^{i(k - n)\theta}$在$[-\pi, \pi]$上的积分是$2\pi$，其他情形下为0，由此得到$a_n$。在复分析中，@eq:acf-cauchy就是系数的柯西公式：它等于$A(z)/z^{n+1}$沿圆周的积分除以$2\pi i$。

该公式对每一个$r$都成立，而$r$的选择决定了它是否实用。对于非负的$a_k$，被积函数的绝对值至多为$A(r)/r^n$，从而得到@thm:acf-saddle-bound。在鞍点$r = r_n$处，被积函数在$\theta = 0$处出现尖锐峰值，积分近似于高斯函数的积分。@fig:acf-saddle-surface展示了$\lvert e^z / z^{n+1} \rvert$在$n = 5$处的绝对值。沿实轴上，它在$z = n + 1 = 6$处取得最小值，而在经过该点的圆周上则取得最大值。因此，该点是该曲面的鞍点。沿圆周的积分在通过该鞍点处达到最低点，其大部分值来自靠近该鞍点的区域。通过经过鞍点的圆周上的积分来估计一个系数，就是**鞍点法**。

::: figure fig:acf-saddle-surface {fig=d2-acf-saddle-surface width=0.9}
这是$\lvert e^z / z^6 \rvert$的图像，画在实轴附近的右半平面上，并截去固定高度以上的部分。沿实轴，高度在$z = 6$处最小，即图中的彩色点；沿画在曲面上的圆周$\lvert z \rvert = 6$，高度在那里最大。这个圆周从两个高处的区域之间穿过。
:::

## 高斯近似

设 $a_k \ge 0$，并将 $f(s) = \log A(e^s)$ 作为实数 $s < \log R$。以 $r = e^s$ 为基准，函数 @sec:acf-saddle-bound 的导数为
$$ f'(s) = \frac{r A'(r)}{A(r)} = a(r), \qquad f''(s) = r \, a'(r) = b(r) . $$
@eq:acf-cauchy的被积函数是$\exp\bigl(f(s + i\theta) - n(s + i\theta)\bigr)$，$\theta$中的泰勒公式给出
$$ f(s + i\theta) - n (s + i \theta) = f(s) - n s + i \bigl( a(r) - n \bigr) \theta - \frac{b(r)}{2} \theta^2 + O(\theta^3) . $$
在拐点$a(r) = n$处，线性项为0，对于小的$\theta$，被积函数接近$\bigl(A(r)/r^n\bigr) e^{-b \theta^2/2}$。则N1的高斯积分$\int_{-\infty}^{\infty} e^{-b\theta^2/2} \, d\theta = \sqrt{2\pi / b}$预测
$$ a_n \approx \frac{A(r_n)}{r_n^n \sqrt{2\pi \, b(r_n)}} . $$ {#eq:acf-saddle-estimate}
与鞍点界相比，该估计除以了$\sqrt{2 \pi b(r_n)}$。根据@eq:acf-saddle-variance，$b(r)$是方差。权重$a_k r^k / A(r)$构成一个$k$分布，其均值为$n$，该估计表明，它将质量$1/\sqrt{2\pi b}$集中在均值上，如同一个方差为$b$的正态分布一样。这是P1中中心极限定理的局部形式。

当峰值较窄，而圆的其余部分贡献甚微时，该预测成立。W. K. 海曼于1956年找到了这些条件[@hayman1956]。

::: theorem thm:acf-saddle-point (海曼鞍点定理) {lean="none: Hayman's theorem, long"}
设$A(z) = \sum a_k z^k$的半径为$R$，其中$0 < R \le \infty$，并且对$R$附近的$r$，有$A(r) > 0$。假设存在函数$\delta(r)$，满足$0 < \delta(r) < \pi$，使得当$r \to R$时：

1. $b(r) \to \infty$;
2. $A(r e^{i\theta}) \sim A(r) \, e^{i \theta a(r) - \theta^2 b(r)/2}$对$\lvert \theta \rvert \le \delta(r)$一致成立；
3. $A(r e^{i\theta}) \sqrt{b(r)} / A(r) \to 0$对$\delta(r) \le \lvert \theta \rvert \le \pi$一致成立。

那么@eq:acf-saddle-estimate成立，其中用$\sim$代替$\approx$，这里$r_n$满足$a(r_n) = n$。
:::

具有这些性质的函数在Hayman意义下称为[可容许的]{.idx}。我们不加证明地叙述该定理；证明见[@flajolet2009，第VIII.5节]。Hayman还证明：$e^z$是可容许的；若$A$可容许，则$e^{A(z)}$可容许；若$e^{P(z)}$的系数最终为正，则$e^{P(z)}$对实多项式$P$可容许。这涵盖了下面的三个例子。对于$e^z$，这些条件很容易验证；一般情形的证明也走同样的思路。

::: corollary cor:acf-stirling (斯特林公式)
$n! \sim \sqrt{2\pi n} \, (n/e)^n$.
:::

::: proof
已知$A(z) = e^z$、$a(r) = b(r) = r$、$r_n = n$，@eq:acf-cauchy变成
$$ \frac{1}{n!} = \frac{e^n}{n^n} \cdot \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{n g(\theta)} \, d\theta , \qquad g(\theta) = e^{i\theta} - 1 - i\theta . $$
由泰勒公式，$g(\theta) = -\theta^2/2 + E(\theta)$，其中$\lvert E(\theta) \rvert \le \lvert \theta \rvert^3 / 6$。对$\lvert \theta \rvert \le \pi$，$g$的实部为$\cos\theta - 1 \le -2\theta^2/\pi^2$。在$\lvert \theta \rvert = \delta = n^{-2/5}$处把积分分开。当$\lvert \theta \rvert \le \delta$时，$n \lvert E(\theta) \rvert \le n^{-1/5}/6$，所以被积函数是$e^{-n\theta^2/2} \bigl(1 + O(n^{-1/5})\bigr)$。$e^{-n\theta^2/2}$在$\lvert \theta \rvert \le \delta$上的积分与$\sqrt{2\pi/n}$之差小于$2\sqrt{2\pi/n} \, e^{-n^{1/5}/2}$：用标准正态分布质量$e^{-x^2/2}$在$x$之外的上界，这里取$x = \delta \sqrt n = n^{1/10}$。当$\delta \le \lvert \theta \rvert \le \pi$时，被积函数不超过$e^{-2 n^{1/5}/\pi^2}$，即$o(1/\sqrt n)$。所以该积分为$\sqrt{2\pi/n} \, (1 + o(1))$，并且$1/n! \sim e^n / \bigl(n^n \sqrt{2\pi n}\bigr)$。
:::

::: lean cor:acf-stirling
:::

N1 使用沃利斯乘积证明了相同的公式（@thm:stirling）。这是通用方法的最简单情形。@fig:acf-gaussian展示了被积函数及其高斯函数。鞍点界限公式$n! \ge (n/e)^n$是去掉因子$\sqrt{2\pi n}$后的结果，比值$n!/\bigl(\sqrt{2\pi n}(n/e)^n\bigr)$在$n = 5$时为$1.0168$，在$n = 10$时为$1.0084$。

::: figure fig:acf-gaussian {fig=d2-acf-gaussian width=0.9}
在圆$\lvert z \rvert = n$上，被积函数$e^z$的绝对值$e^{n(\cos\theta - 1)}$，除以它在$\theta = 0$处的值（$n = 5$和$n = 30$）。图中的高斯曲线$e^{-n\theta^2/2}$用虚线表示。峰值像$1/\sqrt n$那样变窄。到$n = 30$时，两条曲线几乎无法区分。
:::

::: example ex:acf-bell (贝尔数)
对于$e^{e^z - 1}$、$a(r) = r e^r$和$b(r) = r (1 + r) e^r$。借助$r_n e^{r_n} = n$，
$$ B_n \sim n! \, \frac{e^{e^{r_n} - 1}}{r_n^n \sqrt{2\pi n (1 + r_n)}} . $$
这是L. Moser和M. Wyman的公式[@moserwyman1955]。它等于$1.0268$乘$B_{10}$，等于$1.0072$乘$B_{50}$，也等于$1.0041$乘$B_{100}$。鞍点$r_n$接近$\log n - \log\log n$，该公式表明$\log B_n = n \log n - n \log \log n - n + o(n)$。
:::

::: example ex:acf-involutions (对合)
$[n]$的对合有指数生成函数$e^{z + z^2/2}$（@eq:lbl-involutions）。这里$a(r) = r + r^2$和$b(r) = r + 2r^2$，鞍点满足$r + r^2 = n$。用估计式@eq:acf-saddle-estimate乘以$n!$，得到$1.0141$乘$t_{10} = 9496$，以及$1.0016$乘$t_{100}$。按$n$展开，得到闭式$t_n \sim (n/e)^{n/2} e^{\sqrt n} / (\sqrt 2 \, e^{1/4})$，其中用到@exr:acf-involutions。
:::

鞍点是一个单未知数方程的解，可以用牛顿法求出。函数$s \mapsto \log a(e^s)$递增，导数为$b(e^s)/a(e^s)$，而且增长缓慢，所以只要初值大致合适，在$s = \log r$中对等式$\log a(e^s) = \log n$用牛顿法就会收敛。方法如下。

::: algorithm alg:acf-saddle (用牛顿法求鞍点)
1. 输入：$n$，函数$\log A$、$a$和$b$，初值$s_0$
2. $s \gets s_0$
3. 重复直到 $\lvert \log a(e^s) - \log n \rvert < 10^{-14}$：
4. | $s \gets s - \bigl(\log a(e^s) - \log n\bigr) \, a(e^s) / b(e^s)$
5. $r \gets e^s$
6. 返回 $\log A(r) - n \log r - \tfrac12 \log\bigl(2\pi b(r)\bigr)$，@eq:acf-saddle-estimate的对数
:::

函数`SaddleLog`在`examples/D2/asymptotics`中运行它。它用对数计算，因为当贝尔数的下标超过$n = 464$时，$r^n$会使`float64`溢出：

```go file=examples/D2/asymptotics/saddle.go region=saddle
s, logn := s0, math.Log(float64(n))
for range 200 {
    r = math.Exp(s)
    g := math.Log(f.Mean(r)) - logn
    if math.Abs(g) < 1e-14 {
        break
    }
    s -= g * f.Mean(r) / f.Var(r) // the derivative of log a(e^s) is b/a
}
r = math.Exp(s)
est = f.LogA(r) - float64(n)*s - 0.5*math.Log(2*math.Pi*f.Var(r))
```

::: check chk:acf-saddle-point-link
1. 对于$A(z) = e^{2z}$，求$r_n$和$b(r_n)$，并验证@eq:acf-saddle-estimate给出的$2^n/n!$与斯特林公式一致。
2. 求$B_5 = 52$的鞍点估计，取$r_5 \approx 1.3267$。
3. 为什么@eq:acf-saddle-estimate对$A(z) = 1/(1 - z)$不成立？@thm:acf-saddle-point中的哪个条件不满足？
:::
