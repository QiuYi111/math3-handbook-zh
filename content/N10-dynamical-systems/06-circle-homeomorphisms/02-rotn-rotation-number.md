---
title: 旋转数
---

旋转$R_\alpha$使每个点都移动$\alpha$。圆同胚使不同点移动的距离不同，但庞加莱发现它仍然具有一个平均旋转，每个轨道的平均旋转相同。本节证明平均旋转存在，用误差上界计算它，并说明它在共轭下不变且随映射连续变化。

## 平均位移

设$F$是圆周同胚的提升。点$x$经过$n$步被移动到$F^n(x) - x$，所以$(F^n(x) - x)/n$是每步的平均位移。第一个观察是：两个点永远不会因彼此相隔一整圈而拉开距离。

::: lemma lem:rotn-displacement (位移保持接近)
对所有 $x, y \in \mathbb{R}$ 和 $n \ge 0$，
$$ \big| (F^n(x) - x) - (F^n(y) - y) \big| < 1 . $$
:::

::: proof
两个位移在其自变量中都有周期 $1$，因此我们可以假设 $y \le x < y + 1$。由于 $F^n$增大，故 $F^n(y) \le F^n(x) < F^n(y + 1) = F^n(y) + 1$。所以 $F^n(x) - F^n(y)$和 $x - y$都位于 $[0, 1)$内，它们的差位于 $(-1, 1)$内。
:::

::: theorem thm:rotn-rotation-number (旋转数存在)
设$F$是圆周同胚的提升。极限
$$ \rho(F) = \lim_{n \to \infty} \frac{F^n(x) - x}{n} $$ {#eq:rotn-rotation-number}
对每个$x \in \mathbb{R}$都存在，且与$x$无关。对所有$x$和所有$n \ge 1$，
$$ |F^n(x) - x - n \rho(F)| < 1 . $$ {#eq:rotn-error}
此外，$\rho(F + k) = \rho(F) + k$对每个整数$k$都成立。
:::

::: proof
设$M_n$和$m_n$分别是位移$F^n(x) - x$的最大值和最小值。它们存在，因为位移连续且以$1$为周期；由@lem:rotn-displacement可知$M_n - m_n < 1$。对$n, k \ge 1$，
$$ F^{n + k}(x) - x = \big( F^n(F^k(x)) - F^k(x) \big) + \big( F^k(x) - x \big) , $$
所以$M_{n + k} \le M_n + M_k$和$m_{n + k} \ge m_n + m_k$。序列$(M_n)$是次可加的，$(m_n)$是超可加的。

我们证明$M_n/n$趋于$\rho^+ = \inf_k M_k/k$。下确界有限，因为$M_k \ge m_k \ge k m_1$。固定$k$，写成$n = jk + r$，其中$0 \le r < k$。由次可加性得$M_n \le j M_k + M_r$，其中$M_0 = 0$。两边除以$n$，再令$n \to \infty$。于是$j/n \to 1/k$；而$M_r$只取有限多个值，所以$\limsup M_n/n \le M_k/k$。因为$k$任意，故$\limsup M_n/n \le \rho^+ \le \liminf M_n/n$。同理，$m_n/n$趋于$\rho^- = \sup_k m_k/k$。

由于$0 \le M_n - m_n < 1$，这两个极限相等；称它们为$\rho(F)$。对每个$n$，由下确界和上确界可得$m_n \le n\rho(F) \le M_n$。位移$F^n(x) - x$也位于$[m_n, M_n]$内，这是一个长度小于$1$的区间，这证明了@eq:rotn-error。将@eq:rotn-error除以$n$，得到对每个$x$的极限@eq:rotn-rotation-number。最后，将$(F + k)^n(x) = F^n(x) + nk$除以@lem:rotn-lift，得到$\rho(F + k) = \rho(F) + k$。
:::

$f$的提升相差整数，它们的极限也相差整数。因此，$\rho(F)$模$1$的类只取决于$f$。

::: definition def:rotn-rotation-number (旋转数)
**旋转数**是圆同胚$f$的点$\rho(f) = \pi(\rho(F)) \in \mathbb{S}$，其中$F$是$f$的任意提升。实数$\rho(F)$是该提升的*平移数*。
:::

我们常把$\rho(f)$写成$[0, 1)$中表示它的那个数。旋转$R_\alpha$的旋转数是$\rho(R_\alpha) = \alpha \bmod 1$，因为对于提升$F(x) = x + \alpha$，有$F^n(x) - x = n\alpha$成立。对于@fig:rotn-lift的提升$x + 0.2 + 0.1 \sin 2\pi x$，每一步的位移都落在$[0.1, 0.3]$内，因此$\rho$也落在$[0.1, 0.3]$内。有不动点$p$的圆同胚满足$\rho(f) = 0$：它的一个提升满足$F(p) = p + k$，于是$F^n(p) = p + nk$，所以$\rho(F) = k$。

@fig:rotn-subadditive展示了@eq:rotn-error的带状区域。三个点的位移按同一斜率增长，都落在直线$n\rho$附近宽度为$2$的条带内。

::: figure fig:rotn-subadditive {fig=n10-rotn-subadditive panels=2 width=1.0}
设@eq:rotn-arnold的提升$F_{\omega, K}$满足$\omega = 0.3$与$K = 0.8$，其旋转数为$\rho = 0.2813$。（a）$x = 0$、$\frac13$、$\frac23$的位移$F^n(x) - x$，$0 \le n \le 30$，都落在带状区域$|y - n\rho| < 1$（阴影部分）内。（b）对于$1 \le n \le 60$，最大位移与最小位移的比值$M_n/n$和$m_n/n$分别从上方和下方趋近于$\rho$，并且趋于$M_n - m_n < 1$。
:::

## 计算旋转数

界@eq:rotn-error使定义成为一个误差有保证的算法。只用一条轨道就够了，而且$F^n(0)$的整数部分可以与小数部分分开存放，因为$F(y + j) = F(y) + j$。

::: algorithm alg:rotn-number (由一条轨道求旋转数)
1. 输入：圆同胚的提升$F$，步数$n \ge 1$
2. $x \leftarrow 0$, $m \leftarrow 0$
3. 重复 $n$ 次：$y \leftarrow F(x)$, $j \leftarrow \lfloor y \rfloor$, $m \leftarrow m + j$, $x \leftarrow y - j$
4. 返回估计值$r = (m + x)/n$和界$1/n$，其中$|r - \rho(F)| < 1/n$
:::

第3步之后，有$m + x = F^n(0)$，所以误差界为@eq:rotn-error，其中$x = 0$。Go 包`rotation`中的函数`Number`实现了这个算法。

```go file=examples/N10/rotation/rotation.go region=number
x, m := 0.0, 0.0
for k := 0; k < n; k++ {
    y := f(x)
    j := math.Floor(y)
    m += j
    x = y - j
}
// Now F^n(0) = m + x, and |F^n(0) - n rho| < 1.
return (m + x) / float64(n), 1 / float64(n)
```

一般情况下，界限$1/n$无法改进，但轨道可以提供更多信息。如果算法遇到一个点$x$满足$F^q(x) = x + p$，则$\rho(F) = p/q$恰好成立，如同上方所述的不动点。在浮点运算中运行的程序只能近似找到这样的点；@sec:rotn-staircase则通过另一种方式求出具有周期轨道的参数。

## 共轭与连续性

旋转数在圆上的坐标变换下不变。

::: proposition prop:rotn-conjugacy (共轭映射具有相同的旋转数。)
设$f$和$h$为圆同胚。则$\rho(h \circ f \circ h^{-1}) = \rho(f)$。
:::

::: proof
设$F$和$H$分别是$f$和$h$的提升。则$G = H \circ F \circ H^{-1}$是$g = h \circ f \circ h^{-1}$的提升，且$G^n = H \circ F^n \circ H^{-1}$成立。函数$H(x) - x$和$H^{-1}(x) - x$以$1$为周期且连续，因此都由某个常数$C$所界。设$y = H^{-1}(x)$。则
$$ |G^n(x) - F^n(x)| \le |H(F^n(y)) - F^n(y)| + |F^n(y) - F^n(x)| \le C + |y - x| + 1 \le 2C + 1 , $$
其中中间一步用$|F^n(y) - F^n(x)| < |y - x| + 1$的形式使用了@lem:rotn-displacement。两边除以$n$，并令$n \to \infty$，则$(G^n(x) - x)/n$和$(F^n(x) - x)/n$的极限相等。
:::

因此，旋转数是共轭不变量。若两个旋转$R_\alpha$和$R_\beta$满足$\alpha \not\equiv \beta$，则不能通过任何圆同胚共轭。它们可以通过反射共轭，反射会把$\rho$变为$-\rho$（@exr:rotn-rotations-conjugate）。@sec:rotn-homeomorphisms的 Prüfer 映射的旋转数计算零点：周期方程的解平均每个周期有$\rho(F)$个零点。

旋转数在映射变化时也表现良好。我们用$\| F - G \| = \sup_x |F(x) - G(x)|$来衡量两个提升之间的距离，该距离是有限的，因为$F - G$具有周期$1$。

::: proposition prop:rotn-continuity (单调性与连续性)
设$F$和$G$是圆同胚的提升。

1. 若 $F(x) \le G(x)$ 对所有 $x$ 成立，则 $\rho(F) \le \rho(G)$。
2. 对于每一个$\varepsilon > 0$，都存在一个$\delta > 0$，使得$\| F - G \| < \delta$蕴含$|\rho(F) - \rho(G)| < \varepsilon$。
:::

::: proof
1. 若$F^k(x) \le G^k(x)$，则$F^{k + 1}(x) = F(F^k(x)) \le F(G^k(x)) \le G(G^k(x))$，因为$F$是递增的。所以对所有的$n$，有$F^n \le G^n$，并且$x = 0$处的极限@eq:rotn-rotation-number满足$\rho(F) \le \rho(G)$。
2. 取$n$，使得$3/n < \varepsilon$。映射$F$在$\mathbb{R}$上一致连续，因为$F(x) - x$是连续的，且以$1$为周期。据$j$归纳证明：对任意$\eta > 0$，存在$\delta > 0$，使得$\| F - G \| < \delta$蕴含$|G^j(0) - F^j(0)| < \eta$。$j = 0$时无须证明。归纳步中，写出
$$ |G^{j}(0) - F^{j}(0)| \le |G(G^{j-1}(0)) - F(G^{j-1}(0))| + |F(G^{j-1}(0)) - F(F^{j-1}(0))| . $$
第一项小于$\| F - G \|$。取$\eta' > 0$，使得当$|a - b| < \eta'$时，有$|F(a) - F(b)| < \eta/2$。若$\delta \le \eta/2$，且$\delta$对$j - 1$和$\eta'$也成立，则两项都小于$\eta/2$。令$\eta = 1$，$j = n$。由$G$和$F$的@eq:rotn-error，
$$ |n\rho(F) - n\rho(G)| \le |n\rho(F) - F^n(0)| + |F^n(0) - G^n(0)| + |G^n(0) - n\rho(G)| < 3 , $$
所以 $|\rho(F) - \rho(G)| < 3/n < \varepsilon$。
:::

对于 Arnold 族，$F_{\omega, K}$随$\omega$增加，且$\| F_{\omega, K} - F_{\omega', K'} \| \le |\omega - \omega'| + |K - K'|/2\pi$。因此函数$(\omega, K) \mapsto \rho(F_{\omega, K})$连续，并且关于$\omega$单调不减。Mathlib 把单调提升的平移数定义为`CircleDeg1Lift.translationNumber`，并证明了共轭不变性是`CircleDeg1Lift.translationNumber_conj_eq`。

::: check chk:rotn-rotation-number
1. 求提升$F(x) = x + 3.25$的$\rho(F)$，以及它所定义的圆映射的旋转数。
2. 一个提升满足$F^{100}(0) = 41.7$。$\rho(F)$落在哪个区间内？
3. 证明：对每个$k \ge 1$，都有$\rho(F^k) = k \rho(F)$。
:::
