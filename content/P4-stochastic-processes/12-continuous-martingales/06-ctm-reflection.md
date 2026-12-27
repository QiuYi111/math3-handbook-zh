---
title: 反射原理
---

本节$d = 1$。设$\tau$是停时。沿路径走到$\tau$，并把剩下的部分在水平$B_\tau$处反射（@fig:ctm-reflection）。$\tau$之后的运动是对称的且与过去无关，所以新路径具有相同的分布。D1 对随机游走的路径做了这一点（@thm:reflection-principle），P3 对随机游走做了这一点（@thm:brown-walk-reflection）。

::: theorem thm:ctm-reflection (布朗运动的反射原理) {lean="none: the proof rests on the strong Markov property of Brownian motion, which is not in Lean yet"}
设$\tau$是$(\mathcal{F}_{t+})$的停时。则反射过程
$$ \widetilde{B}_t = \begin{cases} B_t & \text{if } t \le \tau , \\ 2 B_\tau - B_t & \text{if } t > \tau \end{cases} $$ {#eq:ctm-reflected}
是一个布朗运动。这就是**布朗运动的反射原理**。
:::

::: proof
先设几乎必然有$\tau < \infty$。令$Y_t = B_{\tau \wedge t}$，$W_t = B_{\tau + t} - B_\tau$。则
$$ B_t = Y_t + W_{\max(t - \tau, 0)} , \qquad \widetilde{B}_t = Y_t - W_{\max(t - \tau, 0)} . $$
时间$\tau$和所有$Y_t$都是$\mathcal{F}_{\tau+}$可测的。由@thm:ctm-strong-markov，$W$是与$(\tau, Y)$独立的布朗运动，$-W$也是（@thm:brown-invariance）。因此$(\tau, Y, W)$与$(\tau, Y, -W)$同分布。值$W_{\max(t - \tau, 0)}$是$W_{\lceil n \max(t - \tau, 0) \rceil / n}$的极限，所以它是$\tau$和可数多个$W_r$的可测函数。因此$B$和$\widetilde{B}$是这两个三元组在同一个可测映射下的像，且具有相同的有限维分布。$\widetilde{B}$的路径连续。

对一般的$\tau$，令$T > 0$，并对$\tau \wedge T$用这一结果。在$\tau \wedge T$处反射的路径与$\widetilde{B}$在$[0, T]$上相同。因此$\widetilde{B}$在每个$[0, T]$上具有$B$的有限维分布。
:::

::: figure fig:ctm-reflection {fig=p4-ctm-reflection width=1.0}
从 numpy 随机种子$32$模拟的一条路径，以及它在首次到达水平$a = 1$之后、时刻$T_a$的反射路径。原路径终点为$x = B_t$，低于$a$；反射路径的终点为$2a - x$，高于$a$。
:::

## 最大值

设$M_t = \max_{s \le t} B_s$，并设$T_a = \inf\{t \ge 0 : B_t = a\}$。对$a \ge 0$，事件$\{M_t \ge a\}$与$\{T_a \le t\}$相同。

::: corollary cor:ctm-maximum (最大值与终值) {lean="none: the proof rests on the reflection principle for Brownian motion, which is not in Lean yet"}
设 $t > 0$。

1. 对于$a \ge 0$和$x \le a$我们有$\mathbb{P}(M_t \ge a, \, B_t \le x) = \mathbb{P}(B_t \ge 2a - x)$。
2. 对于$a \ge 0$我们有$\mathbb{P}(M_t \ge a) = 2 \, \mathbb{P}(B_t \ge a) = \mathbb{P}(\lvert B_t \rvert \ge a)$。
3. 对$(M_t, B_t)$有密度。在$m \ge 0$和$x \le m$成立的集合之外，密度为$0$，而在这个集合上它是
$$ h(m, x) = \frac{2 (2m - x)}{\sqrt{2 \pi t^3}} \, e^{-(2m - x)^2 / (2t)} . $$ {#eq:ctm-joint-density}
:::

::: proof
1. 设$\widetilde{B}$在$\tau = T_a$处反射。若$T_a \le t$，则$\widetilde{B}_t = 2a - B_t$。若$T_a > t$，则$\widetilde{B}_t = B_t < a \le 2a - x$。所以左边的事件是$\{\widetilde{B}_t \ge 2a - x\}$，而@thm:ctm-reflection给出了它的概率。
2. 若$B_t > a$，则$M_t \ge a$。所以$\mathbb{P}(M_t \ge a) = \mathbb{P}(M_t \ge a, B_t \le a) + \mathbb{P}(B_t > a)$，且第1部分结合$x = a$得$2 \, \mathbb{P}(B_t \ge a)$。
3. 设$\phi_t$是$B_t$的密度。则$h(m, x) = -2 \phi_t'(2m - x)$。先对$m \ge a$积分，再对$x' \le x$积分：对$x \le a$，结果为$\int_{-\infty}^x \phi_t(2a - x') \, dx' = \mathbb{P}(B_t \ge 2a - x)$。所以$(M_t, B_t)$的分布与密度为$h$的测度，在满足$0 \le a$和$x \le a$的集合$[a, \infty) \times (-\infty, x]$上相同。这些集合构成一个 π-系统，它生成$\{m > 0, \, x < m\}$的博雷尔集，而且可数多个这样的集合覆盖这一集合。在其上对$h$的积分是$\int_0^\infty 2 \phi_t(m) \, dm = 1$，所以平面的其余部分没有留下任何内容。
:::

第 2 部分是@prop:brown-maximum，P3 中陈述了它但没有给出证明。特别地，$\mathbb{P}(M_1 > 1) = 2 (1 - \Phi(1)) = 0.3173$，其中$\Phi$是$N(0, 1)$的分布函数。@fig:ctm-maximum把第 2 部分与模拟结果作了比较。

::: figure fig:ctm-maximum {fig=p4-ctm-maximum width=1.0 panels=2}
由$100$步模拟的$20000$条路径，取自 numpy 随机种子$5$，其最大值$M_1$与$\lvert B_1 \rvert$的密度对比。(a) 网格时刻上的最大值。小值太多。(b) 每一步中，两个网格时刻之间的最大值由@ex:ctm-bridge按其精确分布抽取。
:::

::: example ex:ctm-bridge (两个网格时间之间的最大值)
将$h(m, x)$除以$B_t$在$x$处的密度，并在$m \ge a$上积分。对于$a \ge \max(0, x)$，
$$ \mathbb{P}(M_t \ge a \mid B_t = x) = e^{-((2a - x)^2 - x^2)/(2t)} = e^{-2a(a - x)/t} . $$ {#eq:ctm-bridge}
对于$t = 1$，路径的条件分布是$(X_s + sx)_{0 \le s \le 1}$加上布朗桥$X$（@prop:gpr-bridge）的分布。这条路径到达$a$的概率随$x$增大而增加，因此公式对每个$x < a$都成立。对于$x = 0$，布朗桥的最大值至少为$a$的概率是$e^{-2a^2}$。

一条路径在时间$h$内从$x$走到$y$，两点都低于$a$，因此它到达$a$的概率是$e^{-2(a - x)(a - y)/h}$。漂移不产生影响：对$s \le h$有$X_s - \frac sh X_h = B_s - \frac sh B_h$成立的是$X_s = B_s + \mu s$，且这个过程与$B_h$独立。因此在已知终点值$X_h = y$时，路径的分布不含$\mu$。在已知网格时刻取值的条件下，各步之间网格时刻之间的取值相互独立。因此，逐步实现这一更新的程序能精确求出事件$\{T_a \le kh\}$的概率，对每个$h$都成立。
:::

::: algorithm alg:ctm-passage (网格上的首次通过)
```go file=examples/P4/ctmart/ctmart.go region=passage
// Passage returns the first k <= n for which a Brownian path reaches the
// level a > 0 in the step from (k-1)h to kh, and 0 if there is none. With
// bridge = false it looks only at the times of the grid.
func Passage(rng *rand.Rand, a, h float64, n int, bridge bool) int {
    x := 0.0
    for k := 1; k <= n; k++ {
        y := x + math.Sqrt(h)*rng.NormFloat64()
        if y >= a || bridge && Crosses(rng, x, y, a, h) {
            return k
        }
        x = y
    }
    return 0
}
```
:::

::: lean alg:ctm-passage
:::

取$10^5$条路径和种子$3$，满足$M_1 \ge 1$的路径所占比例为$0.3163$，共$50$步。没有桥步时该比例为$0.2821$。单步时，有桥步为$0.3157$，无桥步为$0.1598$。

## 经过时间

::: proposition prop:ctm-first-passage (经过时间) {lean="none: the proof rests on the joint law of the maximum and the final value, which is not in Lean yet"}
1. 对于$a > 0$，时间$T_a$几乎必然为有限值，其分布为$a^2 / B_1^2$。其密度在$t > 0$上为$\frac{a}{\sqrt{2 \pi t^3}} \, e^{-a^2/(2t)}$，且$\mathbb{E}[T_a] = \infty$。
2. 对于$a \ge 0$和$\lambda \ge 0$我们有$\mathbb{E}[e^{-\lambda T_a}] = e^{-a \sqrt{2 \lambda}}$。
3. 过程$(T_a)_{a \ge 0}$具有独立增量，对$a < b$，$T_b - T_a$服从$T_{b-a}$的分布，且其路径单调递增、左连续。过程$T_{a+} = \inf\{t : B_t > a\}$是它的一个修正，并且是莱维过程。
:::

::: proof
1. 由@cor:ctm-maximum及尺度变换，得$\mathbb{P}(T_a \le t) = \mathbb{P}(\lvert B_t \rvert \ge a) = \mathbb{P}(a^2 / B_1^2 \le t)$。当$t \to \infty$时，它趋于$1$。函数$2 \big(1 - \Phi(a/\sqrt t)\big)$的导数是密度。当$t$很大时，密度乘以$t$接近$a / \sqrt{2 \pi t}$，因此均值无穷大。
2. 对于$\theta = \sqrt{2 \lambda}$，鞅$e^{\theta B_t - \lambda t}$在对$t \le T_a$时有上界$e^{\theta a}$。由@cor:ctm-unbounded，得$1 = \mathbb{E}[e^{\theta a - \lambda T_a}]$。
3. 对于$a < b$，差值$T_b - T_a$是$W_t = B_{T_a + t} - a$首次等于$b - a$的时刻。由@thm:ctm-strong-markov，它服从$T_{b-a}$的分布，且与$\mathcal{F}_{T_a+}$独立。所有满足$c \le a$的$T_c$都是$\mathcal{F}_{T_a+}$-可测的。因此，相邻区间上的增量相互独立。若$a_n \uparrow a$，则$T_{a_n}$递增趋于时刻$S \le T_a$，且$B_S = \lim_n a_n = a$，故$S = T_a$。对于最后一项结论，几乎必然所有$T_b$都有限。若$B_t > a$，则对所有接近$a$的$b > a$，有$T_b \le t$，而对所有$b > a$，有$T_b \ge T_{a+}$。因此$T_{a+} = \lim_{b \downarrow a} T_b$。这个极限关于$a$递增、右连续，且有左极限。增量$T_{a+} - T_a$服从$\lim_n T_{1/n}$的分布，它为$0$，因为$T_{1/n}$服从$n^{-2} T_1$的分布。所以对每个$a$，几乎必然$T_{a+} = T_a$，且增量的分布得以保持。
:::

通过时间具有重尾。 $T_1$ 的中位数是 $2.198$，而$\mathbb{P}(T_1 > 100) = 0.0797$（@fig:ctm-passage）。路径$a \mapsto T_a$在每个水平$a$处跳跃；在这些水平，路径$B$在一段时间内不高于其最大值$a$。

::: figure fig:ctm-passage {fig=p4-ctm-passage width=1.0 panels=2}
(a) $T_1$ 的密度及其均值。 (b) 在对数尺度上的概率 $\mathbb{P}(T_1 > t)$，以及它渐近逼近的直线 $\sqrt{2/(\pi t)}$。这些点来自 $20000$ 条模拟路径，用了 @alg:ctm-passage 的桥步，模拟至时间 $40$，numpy 随机种子为 $4$。
:::

::: example ex:ctm-round-trips (两层之间的往返行程)
设$R_1$为离开$0$后首次到达$T_1$的时刻，设$R_2$为下一次访问$1$后首次到达$0$的时刻，如此类推。由强马尔可夫性，一次往返由两段相互独立的、跨过距离$1$的首次通过组成，且各次往返相互独立。所以$R_n$服从$T_{2n}$的分布。设$K_t$为到时刻$t$为止已完成的往返次数。那么对$n \ge 1$
$$ \mathbb{P}(K_t \ge n) = \mathbb{P}(R_n \le t) = \mathbb{P}(T_{2n} \le t) = \mathbb{P}(\lvert B_t \rvert \ge 2n) . $$
所以$K_t$服从$\big\lfloor \tfrac12 \lvert B_t \rvert \big\rfloor$的分布。往返次数随$\sqrt t$增长，而不是随$t$增长，因为一次往返的平均时间不是有限的。对$t = 100$，$K_t$的均值为$3.5027$，且有概率$0.1585$根本没有一次完整往返。
:::

## 最后一个零点

::: proposition prop:ctm-arcsine-last-zero (最后一个零点的反正弦律) {lean="none: the proof rests on the joint law of the maximum and the final value, which is not in Lean yet"}
设 $g = \sup\{t \le 1 : B_t = 0\}$。对于 $0 \le s \le 1$，
$$ \mathbb{P}(g \le s) = \frac2\pi \arcsin \sqrt s . $$ {#eq:ctm-arcsine}
具有这个分布函数的分布律称为**反正弦律**。它的密度在$(0, 1)$上是$\frac{1}{\pi \sqrt{s (1 - s)}}$，其均值为$\frac12$，方差为$\frac18$。
:::

::: proof
设$0 < s < 1$，且设$W_u = B_{s + u} - B_s$，它与$B_s$无关。则$g < s$当且仅当$W$在时间$1 - s$前未达到$-B_s$。由对称性及@cor:ctm-maximum可知，$W$在该时间内达到水平$-x$的概率为$\mathbb{P}(\lvert W_{1 - s} \rvert \ge \lvert x \rvert)$。由福比尼定理，对于独立的$Z, Z' \sim N(0, 1)$，
$$ \mathbb{P}(g < s) = \mathbb{P}\big(\sqrt{1 - s} \, \lvert Z' \rvert < \sqrt s \, \lvert Z \rvert\big) = \frac2\pi \arctan \sqrt{\frac{s}{1 - s}} = \frac2\pi \arcsin \sqrt s , $$
由于$(Z, Z')$的方向是均匀分布的。这个量在$s$上连续，因此$\mathbb{P}(g \le s)$取相同的值。密度关于$\frac12$对称，由此得到均值。作代换$s = \sin^2 \alpha$得$\mathbb{E}[g^2] = \frac2\pi \int_0^{\pi/2} \sin^4 \alpha \, d\alpha = \frac38$，所以方差为$\frac38 - \frac14$。
:::

密度在两端最大（@fig:ctm-arcsine）。在抛公平硬币的游戏中，最后一次平手很可能出现在靠近开始或靠近结束的时候。

::: figure fig:ctm-arcsine {fig=p4-ctm-arcsine width=1.0 panels=2}
(a) 从 numpy 种子 $27$ 生成的五条模拟路径，每条路径显示其在 $1$ 之前的最后一个零点。 (b) 在 $20000$ 模拟路径中，包含 $100$ 步长和桥梁步长的最后零点，按 $20$ 类别划分，与 arcsine 密度对比。
:::

::: algorithm alg:ctm-last-zero (最后一个零)
在同号的两个值之间，路径出现零点的概率为@ex:ctm-bridge。因此含最后一个零点的那一步有精确的分布。

```go file=examples/P4/ctmart/ctmart.go region=last
// LastZero cuts [0, 1] into n steps and returns the number k of the last step,
// from (k-1)/n to k/n, in which a Brownian path has a zero.
func LastZero(rng *rand.Rand, n int) (last int) {
    h := 1 / float64(n)
    x := 0.0
    for k := 1; k <= n; k++ {
        y := x + math.Sqrt(h)*rng.NormFloat64()
        if x*y <= 0 || Crosses(rng, -math.Abs(x), -math.Abs(y), 0, h) {
            last = k
        }
        x = y
    }
    return last
}
```
:::

::: lean alg:ctm-last-zero
:::

::: check chk:ctm-reflection
1. 计算 $\mathbb{P}(M_1 \ge 1, B_1 \le 0)$。
2. 对固定的$t$，$M_t$和$\lvert B_t \rvert$同分布。过程$(M_t)$和$(\lvert B_t \rvert)$同分布吗？
3. 计算 $\mathbb{P}(g \le \frac14)$ 和 $\mathbb{P}(\frac14 < g \le \frac34)$。
:::
