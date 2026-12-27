---
title: 用伊藤公式求均值
---

伊藤公式将关于$f(B_t)$的期望问题转化为关于$t$的方程。将$f(B_t)$按@eq:itof-brownian写成$f(B_0)$加上一个随机积分再加上一个时间积分。当随机积分的期望为$0$时，取期望后得到
$$ \mathbb{E} f(B_t) = \mathbb{E} f(B_0) + \frac12 \int_0^t \mathbb{E} f''(B_s) \, ds , $$
这个方程把$f$的均值与$f''$的均值联系起来。对幂函数，它是递推；对指数函数，它是微分方程。两者都不需要高斯密度，只需均值有限。同样的方法也适用于分布没有闭式表示的过程，例如第五章随机微分方程的解。

当被积函数属于$L^2$时，随机积分的均值为$0$：由@cor:itoi-isometry，若$\mathbb{E} \int_0^t H_s^2 \, ds < \infty$，则$\int_0^t H \, dB$是$\mathbb{H}^2$中一个从$0$出发的鞅在时刻$t$的取值。这里$B$是$\mathbb{R}$上从$0$出发的布朗运动（@def:brown-brownian）。任何幂$\lvert B_s \rvert^p$和任何指数$e^{c B_s}$的均值都是有限的，且对$[0, t]$中的$s$一致有界，因为$B_s$具有标准正态随机变量$Z$的倍数的分布$\sqrt{s} \, Z$。

::: proposition prop:itof-moments (用伊藤公式求布朗运动的均值)
设$B$是$\mathbb{R}$中以$0$为起点的布朗运动，$t \ge 0$。

1. 对于$k \ge 0$、$\mathbb{E} B_t^{2k} = (2k - 1)!! \, t^k$，其中$(2k - 1)!! = 1 \cdot 3 \cdots (2k - 1)$和$(-1)!! = 1$，以及$\mathbb{E} B_t^{2k + 1} = 0$。特别地，$\mathbb{E} B_t^4 = 3t^2$和$\mathbb{E} B_t^6 = 15 t^3$。
2. 对于实数 $\theta$, $\mathbb{E} e^{\theta B_t} = e^{\theta^2 t / 2}$。
3. $\mathbb{E} \bigl( \int_0^t B_s \, dB_s \bigr)^2 = t^2 / 2$；对于$t = 1$的值是$1/2$。
:::

::: proof
1. 设 $m_n(t) = \mathbb{E} B_t^n$。对于 $n \ge 2$，@eq:itof-powers 与 $B_0 = 0$ 相乘得
$$ B_t^n = n \int_0^t B_s^{n - 1} \, dB_s + \frac{n(n - 1)}{2} \int_0^t B_s^{n - 2} \, ds . $$
由富比尼定理（@thm:fub-fubini），第一个积分的被积函数满足$\mathbb{E} \int_0^t B_s^{2n - 2} \, ds = \int_0^t m_{2n - 2}(s) \, ds < \infty$，所以第一个积分的均值为$0$。再用一次富比尼定理，把均值移入第二个积分，得到
$$ m_n(t) = \frac{n(n - 1)}{2} \int_0^t m_{n - 2}(s) \, ds \qquad (n \ge 2), $$ {#eq:itof-moment-recursion}
其中$m_0 = 1$且$m_1 = 0$。由$m_1 = 0$归纳可得奇数阶均值为$0$。对于偶数阶，若$m_{2k - 2}(s) = (2k - 3)!! \, s^{k - 1}$，则
$$ m_{2k}(t) = \frac{2k (2k - 1)}{2} (2k - 3)!! \int_0^t s^{k - 1} \, ds = k (2k - 1) (2k - 3)!! \, \frac{t^k}{k} = (2k - 1)!! \, t^k . $$
2. 设 $u(t) = \mathbb{E} e^{\theta B_t}$。伊藤公式对 $f(x) = e^{\theta x}$ 给出
$$ e^{\theta B_t} = 1 + \theta \int_0^t e^{\theta B_s} \, dB_s + \frac{\theta^2}{2} \int_0^t e^{\theta B_s} \, ds . $$
$e^{2 \theta B_s}$的均值在$[0, t]$上是有限且有界的，因此随机积分的均值为$0$，且$u(t) = 1 + \frac{\theta^2}{2} \int_0^t u(s) \, ds$。函数$u$是有限且可测的，所以右边关于$t$是连续的；则$u$是连续的，右边为$C^1$，且$u' = \theta^2 u / 2$满足$u(0) = 1$。一个解是$u(t) = e^{\theta^2 t / 2}$。
3. 由@eq:itoi-bdb，$\int_0^t B \, dB = (B_t^2 - t)/2$。第一部分给出
$$ \mathbb{E} \Bigl( \frac{B_t^2 - t}{2} \Bigr)^2 = \frac{\mathbb{E} B_t^4 - 2t \, \mathbb{E} B_t^2 + t^2}{4} = \frac{3t^2 - 2t^2 + t^2}{4} = \frac{t^2}{2} . $$
:::

第三部分与伊藤等式一致，它直接给出$\int_0^t \mathbb{E} B_s^2 \, ds = t^2/2$（@eq:itoi-bdb-square对应于$t = 1$）。两条路径相互独立：一条使用积分的等式，另一条则使用闭式表达式$(B_t^2 - t)/2$和四阶矩。第二部分在$\theta = 1$处再次说明$\mathcal{E}(B)_t = e^{B_t - t/2}$的期望为$1$，这正是@prop:itof-exp-bm的起点。

递推式@eq:itof-moment-recursion是这一方法的要点，也值得看看它没有用到什么。它从未提到高斯密度，只用到$\mathbb{E} B_s^{2n - 2}$有限。每把$n$降低一步，就要对时间积分一次，而$m_0 = 1$结束了这一递推。对于满足$dX = \sigma(X) \, dB + b(X) \, dt$的过程$X$，同样的步骤给出关于$\mathbb{E} X_t^n$的方程，其中涉及$X^{n - 1} b(X)$和$X^{n - 2} \sigma(X)^2$的均值。若$b$和$\sigma^2$是次数不超过$1$和$2$的多项式，这些方程就按次数逐级封闭。

::: example ex:itof-sample-moments (通过模拟得到第四阶和第六阶矩)
函数`Moments`从本章的生成器以种子$7$抽取$200000$个标准正态随机数$Z$，它们的分布与$B_1$相同，然后对$Z^4$、$Z^6$和$e^Z$求平均。各均值的标准误差为：

| 量 | 精确值 | 样本均值 | 标准误差 |
|---|---|---|---|
| $\mathbb{E} B_1^4$ | $3$ | $3.0153$ | $0.0221$ |
| $\mathbb{E} B_1^6$ | $15$ | $15.1841$ | $0.2254$ |
| $\mathbb{E} e^{B_1}$ | $e^{1/2} = 1.6487$ | $1.6456$ | $0.0049$ |

三个样本均值都落在@prop:itof-moments值的一个标准误差之内。标准误差不相等，因为方差不相等：$Z^6$的方差是$\mathbb{E} Z^{12} - 15^2 = 10395 - 225 = 10170$，由第1部分结合$k = 6$得出，且为$\sqrt{10170 / 200000} = 0.2255$。对于$Z^4$，相同的样本量得到$\sqrt{(105 - 9)/200000} = 0.0219$；而对于$e^Z$，第2部分给出$\sqrt{(e^2 - e)/200000} = 0.0048$。高阶矩的估计代价高昂，而第1部分提前说明了其昂贵性。
:::

@fig:itof-moments展示了沿时间路径的相同比较：在多个路径上，$B_t^4$的样本均值趋近于$3t^2$，而$e^{B_t}$的样本均值趋近于$e^{t/2}$。

::: figure fig:itof-moments {fig=p6-itof-moments width=0.95}
(a) 在$[0, 2]$上，$B_t^4$对$4000$条路径的样本均值（实线）与$3t^2$（虚线）的比较。(b) 在同样的路径上，$e^{B_t}$的样本均值（实线）与$e^{t/2}$（虚线）的比较。
:::

::: algorithm alg:itof-moments (标准正态分布的样本矩)
函数`Moments`对三个量分别保存抽取值的总和与平方和；最后由此得到均值及其标准误差。

```go file=examples/P6/itoformula/itoformula.go region=moments
for i := 0; i < draws; i += 2 {
    z, w := s.Normals()
    for _, x := range []float64{z, w} {
        x2 := x * x
        v := [3]float64{x2 * x2, x2 * x2 * x2, math.Exp(x)}
        for j := range v {
            sum[j] += v[j]
            sum2[j] += v[j] * v[j]
        }
    }
}
```
:::

::: check chk:itof-moments
1. 为何随机积分$\int_0^t B_s^{n - 1} \, dB_s$的期望值为$0$？
2. @eq:itof-moment-recursion对$\mathbb{E} B_t^8$给出什么结果？
:::
