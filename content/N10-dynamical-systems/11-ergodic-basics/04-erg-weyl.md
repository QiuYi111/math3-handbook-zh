---
title: 等分布
---

取@thm:erg-rotation中的$x = 0$。点$n\alpha \bmod 1$均匀地填满圆周，如@fig:erg-rotation对黄金$\alpha$所示。十个点把圆分成三段弧，长度分别为$0.0557$、$0.0902$和$0.1459$，最长的一段等于另两段之和。二百个点留下的弧长为$0.0031$、$0.0050$和$0.0081$。没有哪段弧明显比其他弧长，圆上的每一段弧都得到自己应得的点。

::: figure fig:erg-rotation {fig=n10-erg-rotation panels=2 width=1.0}
点$k\alpha \bmod 1$、$\alpha = \frac{\sqrt5 - 1}{2}$在圆上。（a）$k = 0, \ldots, 9$，标记为$k$；相邻点之间的弧长分别为$0.0557$、$0.0902$和$0.1459$。（b）$k = 0, \ldots, 199$；弧长分别为$0.0031$、$0.0050$和$0.0081$。
:::

::: definition def:erg-equidistributed (等分布序列)
序列$x_1, x_2, \ldots$在$[0, 1)$中**等分布**，当且仅当对所有$0 \le a < b \le 1$
$$ \frac{\#\{ n \le N : a \le x_n < b \}}{N} \to b - a \qquad (N \to \infty) . $$
一个实数序列若其小数部分是等分布的，则称该序列对$1$等分布。
:::

::: theorem thm:erg-weyl (韦伊准则)
对于一个序列 $x_1, x_2, \ldots$ 在 $[0, 1)$ 中，下列条件等价。
1. 这个数列是等分布的。
2. 对每个$\varphi \in C(\mathbb{S})$，$\frac1N \sum_{n=1}^N \varphi(x_n) \to \int_0^1 \varphi \, dx$。
3. $\frac1N \sum_{n=1}^N e^{2\pi i k x_n} \to 0$ 对每个整数 $k \ne 0$ 成立。
:::

::: proof
(1) 推出 (2)。由@thm:heine-cantor，$\varphi$在$[0, 1]$上一致连续。给定$\varepsilon > 0$，选取$m$，使得当$|x - y| \le 1/m$时$|\varphi(x) - \varphi(y)| < \varepsilon$。阶梯函数$g$在$[j/m, (j+1)/m)$上等于$\varphi(j/m)$，且满足$|\varphi - g| < \varepsilon$。由 (1) 和线性性，$g$沿序列的平均值趋于$\int_0^1 g \, dx$，它与$\int_0^1 \varphi \, dx$相差在$\varepsilon$以内。因此$\varphi$的平均值最终与$\int_0^1 \varphi \, dx$相差在$2\varepsilon$以内。

(2) 推出 (3)。将 (2) 应用于 $\cos 2\pi k x$ 和 $\sin 2\pi k x$，其积分分别为 $0$。

由(3)可推出(1)。根据(3)和线性性，(2)对每个三角多项式都成立。@thm:erg-rotation的稠密性论证将其推广到每个$\varphi \in C(\mathbb{S})$。现在固定$0 \le a < b \le 1$和$\delta > 0$。在圆周上存在如下连续函数$g^- \le \mathbf{1}_{[a, b)} \le g^+$，它在短弧上为线性函数。令$g^+ = 1$在$[a, b]$上取值，令$0$在与它相距$\ge \delta$处取值。令$g^- = 1$在$[a + \delta, b - \delta]$上取值，令$0$在$(a, b)$之外取值。当$b - a \le 2\delta$时取$g^- = 0$。于是有$\int g^+ \le b - a + \delta$和$\int g^- \ge b - a - 2\delta$。(1)的计数比介于$g^-$与$g^+$的平均值之间，因此对每个$\delta$，其极限都落在$[b - a - 2\delta, b - a + \delta]$中。
:::

由@eq:erg-rotation-sum可知，(3)式中关于$x_n = n\alpha$的和在绝对值上至多为$1/(N |\sin \pi k \alpha|)$。因此，对于每一个无理数$\alpha$，$n\alpha$在模$1$下是等分布的，这是博尔、西尔皮恩斯基和韦伊的定理。对于有理数$\alpha = p/q$则不然：所有点都位于$\{0, \frac1q, \ldots, \frac{q-1}q\}$中。

有限序列如何均匀地填充$[0, 1)$？$x_1, \ldots, x_N$的星差是
$$ D_N^* = \sup_{0 < t \le 1} \Bigl| \frac{\#\{ n \le N : x_n < t \}}{N} - t \Bigr| . $$ {#eq:erg-discrepancy}
一个序列恰好是等分布当且仅当 $D_N^* \to 0$。计数函数在 $t$上单调，因此只需固定 $m$来控制 $t = j/m$，代价为 $1/m$。排序计算出 $D_N^*$。设 $x_{(1)} \le \cdots \le x_{(N)}$为排序后的点。在两点之间计数保持不变，而 $t$增长，因此上确界在这些点本身处被逼近：
$$ D_N^* = \max_{1 \le i \le N} \max\Bigl( \frac iN - x_{(i)} , \ x_{(i)} - \frac{i - 1}N \Bigr) . $$ {#eq:erg-sorted}
每个内最大值至少为$\frac1{2N}$，因此$D_N^* \ge \frac1{2N}$恒成立，且在中点$x_{(i)} = \frac{2i - 1}{2N}$处取等。

::: algorithm alg:erg-discrepancy (通过排序计算星差)
1. 输入：点$x_1, \ldots, x_N$属于$[0, 1)$
2. 将它们排序为$x_{(1)} \le \cdots \le x_{(N)}$
3. $D \leftarrow 0$；对于$i = 1, \ldots, N$：$D \leftarrow \max\bigl(D, \frac iN - x_{(i)}, x_{(i)} - \frac{i-1}N\bigr)$
4. 返回 $D$
:::

`Discrepancy`函数属于`ergodic`包，遵循该算法，共分$O(N \log N)$步。

```go file=examples/N10/ergodic/ergodic.go region=discrepancy
s := append([]float64(nil), xs...)
sort.Float64s(s)
n := float64(len(s))
d := 0.0
for i, x := range s { // x is x_(i+1)
    d = math.Max(d, math.Max(float64(i+1)/n-x, x-float64(i)/n))
}
return d
```

一个长间隙会迫使偏差变大。如果在$x_{(i)}$与$x_{(i+1)}$之间的长度为$g$的弧内没有点，则@eq:erg-discrepancy的差值在该弧上变化了$g$，所以它在一端至少为$g/2$。经过$0$的弧给出同样的界，因为$D_N^* \ge \max(x_{(1)}, 1 - x_{(N)})$。因此$D_N^* \ge g_{\max}/2$。由三距离定理（@prop:rotn-three-distance），点$k\alpha$（$k = 0, \ldots, N - 1$）把圆分成至多三种长度的弧。对于黄金$\alpha$和每个$N \le 3000$，测试验证了这一定理以及$D_N^* \ge g_{\max}/2$。它们还按定义验证了@eq:erg-sorted，对$\alpha = \sqrt2$进行了检验。

对于黄金$\alpha$和$k = 0, \ldots, N - 1$，代码在$N = 10, 10^2, \ldots, 10^5$处给出$D_N^* = 0.10983$、$0.020776$、$0.0013475$、$0.00029076$和$0.000026133$。比值$N D_N^* / \log N$保持在$0.19$与$0.48$之间。对于$\alpha = \sqrt2$和$N = 10^5$，该比值为$0.000028207$。@fig:erg-weyl从$n = 1$而非$0$开始，这使得黄金$\alpha$在$N = 10^5$处的值为$3.01 \times 10^{-5}$。对每个偏商有界的$\alpha$，其连分数满足界$D_N^* \le C \log N / N$[@kuipers1974, 第 2 章]。

::: figure fig:erg-weyl {fig=n10-erg-weyl panels=1 width=1.0}
$x_1, \ldots, x_N$相对于$N$的星号偏差$D_N^*$，画在对数坐标上。这些序列是模$1$的$n\alpha$和$n^2\alpha$，其中$\alpha = \frac{\sqrt5 - 1}2$，以及$\sqrt n$的小数部分。虚线是$1/N$和$1/\sqrt N$。在$N = 10^5$处，三个值分别是$3.01 \times 10^{-5}$、$0.0016006$和$0.00316$。
:::

@fig:erg-weyl 比较了三个序列。序列 $n^2 \alpha$ 对于无理数 $\alpha$ 在模 $1$ 下是均匀分布的，我们简要说明原因。范德科普不等式将 $|\frac1N \sum_{n \le N} u_n|^2$ 对于 $|u_n| \le 1$ 的界限表示为 $h \le H$ 上 $\frac1N \sum_n u_{n+h} \overline{u_n}$ 的平均值，再加上一个阶为 $1/H$ 的项。当 $u_n = e^{2\pi i k n^2 \alpha}$ 时，这些乘积变为 $e^{2\pi i k (2hn\alpha + h^2 \alpha)}$，即 $n$ 的线性序列。它们的平均值趋近于 $0$，根据 $n\alpha$ 的情形，以及 @thm:erg-weyl 的（3）式得证。详细内容见 [@kuipers1974, 第1章]。

$\sqrt n$的小数部分也是均匀分布的，这一点可通过相邻平方数之间的计数看出（@exr:erg-sqrt-n）。在@fig:erg-weyl中，其偏差按$1/\sqrt N$的速度下降，其中$\sqrt N D_N^*$介于$0.8$与$1.1$之间，这比$n\alpha$的情况慢得多。$\sqrt n - m$在$m^2 \le n < (m + 1)^2$上的值扫过$[0, 1)$一次，但每次扫描都从$0$开始。$\lfloor \sqrt N \rfloor$个完全平方数给出的点位于$0$，因此$D_N^* \ge \lfloor \sqrt N \rfloor / N$，而计算出的$D_N^*$在$N = 10, 10^2, \ldots, 10^5$处恰好等于这个下界。均匀分布本身并不说明速度。

::: check chk:erg-weyl
1. 按照@eq:erg-sorted，计算点$0$、$\frac13$、$\frac23$的$D_3^*$。
2. 序列$x_n = \frac1n$是均匀分布的吗？检查@thm:erg-weyl中的条件3。
3. 为什么@eq:erg-sorted不需要点互不相同？
:::
