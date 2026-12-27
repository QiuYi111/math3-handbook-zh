---
title: 最大值与反正弦定律
---

@cor:dnsk-functionals可以从两个方向解读。如果知道$h(B)$的分布，就得到所有随机游走的极限。如果能算出某一种随机游走的极限，就得到$h(B)$的分布，进而得到其他所有随机游走的极限。最大值是第一个方向的例子，超过$0$的时间是第二个方向的例子。

## 最大值

::: proposition prop:dnsk-maximum (随机游走的最大值) {lean="none: the proof rests on limits of functionals of the walk and on the law of the maximum of Brownian motion, which are not in Lean yet"}
设步长独立同分布，均值为$0$，方差为$\sigma^2 \in (0, \infty)$。则$\max_{0 \le k \le n} S_k / (\sigma \sqrt n)$依分布收敛于$\lvert B_1 \rvert$。因此对每个$a \ge 0$
$$ \mathbb{P}\big(\max_{0 \le k \le n} S_k \le a \sigma \sqrt n\big) \to 2 \Phi(a) - 1 , $$
其中$\Phi$是$N(0, 1)$的分布函数。
:::

::: proof
泛函$x \mapsto \max_t x(t)$在$C[0, 1]$上连续。在时间$\frac kn$之间为线性的路径，其最大值出现在其中某个时间点。因此，$\max_{k \le n} S_k / (\sigma \sqrt n) = \max_t \widetilde{W}_n(t) \Rightarrow \max_{t \le 1} B_t$。由@cor:ctm-maximum可知，该极限服从$\lvert B_1 \rvert$的分布。其分布函数$2 \Phi(a) - 1$（$a \ge 0$）是连续的，所以由@prop:wconv-cdf得出最后的结论。
:::

对于步长$\pm 1$，这是@eq:brown-walk-max-limit，它来自路径的精确反射。步长一般的路径会越过该水平线，无法进行精确反射。定理表明，在极限中跳跃并不重要（@fig:dnsk-maximum）。

均值也收敛。由 Doob 的$L^2$不等式（@thm:mart-doob-lp）得$\mathbb{E}[\max_k S_k^2] \le 4 n \sigma^2$，所以缩放后的最大值一致可积，且$\mathbb{E}[\max_{k \le n} S_k] / (\sigma \sqrt n) \to \sqrt{2/\pi} = 0.7979$（@prop:wconv-ui-means）。

::: example ex:dnsk-passage (随机游走要多久才能到达某个水平)
设步长的方差为$1$，设$T$为第一个满足$S_k \ge 10$的$k$。事件$\{T \le m\}$与$\{\max_{k \le m} S_k \ge 10\}$相同。取$a = 10 / \sqrt m$，命题表明
$$ \mathbb{P}(T \le m) \approx 2 \big(1 - \Phi(10 / \sqrt m)\big) . $$
对于$m = 100$，这是$0.317$。当$10 / \sqrt m = 0.6745$时，即$m \approx 220$时，这个值是$\frac12$。因此，大约一半的游走需要超过$220$步。定律的另一端很长：$\mathbb{P}(T > 10000) \approx 2 \Phi(0.1) - 1 = 0.080$。

对于步长$\pm 1$，精确值为$\mathbb{P}(T \le 100) = 0.320$、$\mathbb{P}(T \le 220) = 0.501$和$\mathbb{P}(T > 10000) = 0.080$。近似只用到步长的方差。当水平值远大于步长时，近似效果很好，因为游走最多越过多大水平约一个步长。
:::

::: example ex:dnsk-looks (多次检验)
检验假设“均值为$0$”时，取$n$个观测值，方差$\sigma^2$已知，若$\lvert S_n \rvert \ge 1.96 \, \sigma \sqrt n$则拒绝。当$n$很大时，错误拒绝的概率为$0.05$。现在假设观察者在每次观测后查看$S_k$，一旦对某个$k \le n$有$\lvert S_k \rvert \ge 1.96 \, \sigma \sqrt n$就拒绝。泛函$\max_t \lvert x(t) \rvert$是连续的，所以概率当$a = 1.96$时趋于$\mathbb{P}(\max_{t \le 1} \lvert B_t \rvert \ge a)$。

路径以概率$2 \, \mathbb{P}(B_1 \ge a)$到达$a$，并以相同概率到达$-a$。若路径到达这两个水平，则在首次通过其中之一处反射后，路径会到达$3a$或$-3a$。这的概率至多为$4 \, \mathbb{P}(B_1 \ge 3a) < 10^{-7}$。所以极限值为$4 \, \mathbb{P}(B_1 \ge 1.96) = 0.100$，精确到三位小数。无论观测的分布如何，多次查看都会使错误拒绝的概率加倍。
:::

::: figure fig:dnsk-maximum {fig=p4-dnsk-maximum width=1.0 panels=2}
$\widetilde{W}_n$在$20000$次模拟游走中的最大值（步长$E - 1$，numpy 种子$6$，$n = 10$和$n = 1000$），与$\lvert B_1 \rvert$的密度对比。在（a）中，第一根柱子的高度是曲线的两倍多，因为许多游走的取值不大于零。该柱子在上边缘被截断。
:::

## 在零以上停留的时间

游走在$0$以上停留多久？设$A(x) = \lambda\{t \in [0, 1] : x(t) > 0\}$如@ex:dnsk-functionals中那样。对于简单游走，我们可以计数。设$u_{2k} = \binom{2k}{k} 2^{-2k}$为简单游走在时刻$2k$位于$0$的概率。

::: lemma lem:dnsk-simple-walk (简单游走中在零以上停留的时间) {lean="none: the discrete arcsine law needs a long combinatorial proof that is not in Lean yet"}
设每步取$\pm 1$，取值概率各为$\frac12$。对$0 \le k \le n$，
$$ \mathbb{P}\big(A(\widetilde{W}_{2n}) = \tfrac kn\big) = u_{2k} \, u_{2n - 2k} . $$ {#eq:dnsk-discrete-arcsine}
:::

::: proof
$S$的图像每条边都在轴的上方或下方。因此$2n A(\widetilde{W}_{2n})$是位于轴上方的边数。设$b_{k,n}$为$2n$条边中有$2k$条位于轴上方的概率。

当$k = 0$时没有边在上方，所以$\max_{j \le 2n} S_j = 0$。由@thm:brown-walk-reflection得概率为$\mathbb{P}(S_{2n} = 0) + \mathbb{P}(S_{2n} = 1) = u_{2n}$。对于$k = n$，利用对称性。

设$1 \le k \le n - 1$，并假设对所有更小的$n$命题成立。两侧都有边，所以游走会回到$0$。设$f_{2r}$为首次返回发生在时刻$2r$的概率。在此之前，所有边都在同一侧，两侧的概率各为$\frac12$；之后游走重新开始。所以
$$ b_{k,n} = \frac12 \sum_{r=1}^k f_{2r} \, b_{k-r, n-r} + \frac12 \sum_{r=1}^{n-k} f_{2r} \, b_{k, n-r} = \frac12 u_{2n-2k} \sum_{r=1}^k f_{2r} u_{2k-2r} + \frac12 u_{2k} \sum_{r=1}^{n-k} f_{2r} u_{2n-2k-2r} . $$
在时刻$2k \ge 2$位于$0$的游走有首次返回，所以$\sum_{r=1}^k f_{2r} u_{2k-2r} = u_{2k}$。对$n - k$同理。因此两项都是$\frac12 u_{2k} u_{2n-2k}$。
:::

::: proposition prop:dnsk-arcsine (反正弦定律) {lean="none: the proof rests on limits of functionals of the walk, which are not in Lean yet"}
1. 布朗运动到时刻$1$为止在$0$以上停留的时间$A(B)$服从反正弦律。
2. 设步长独立同分布，均值为$0$，方差属于$(0, \infty)$。设$N_n$为$k \in \{1, \ldots, n\}$中满足$S_k > 0$的个数，设$L_n$为$k \in \{1, \ldots, n\}$中满足$S_{k-1} S_k \le 0$的最大者。则$A(\widetilde{W}_n)$、$N_n / n$和$L_n / n$依分布收敛于反正弦律。
:::

::: proof
*泛函$A$几乎必然在$B$处连续。* 设$x$是零点测度为$0$的路径，并设$\lVert x_n - x \rVert_\infty \to 0$。若$x(t) \ne 0$，则对所有大的$n$，$x_n(t)$与$x(t)$同号。由控制收敛定理，$A(x_n) \to A(x)$。几乎必然地，$B$的零点测度为$0$（@prop:bpth-zero-set）。此外，当$j \to \infty$时，$A(x)$是连续泛函$\int_0^1 \min(1, j \max(x(t), 0)) \, dt$的极限，所以$A$是 Borel 可测的。由@cor:dnsk-functionals可知，对第二部分中的所有步长有$A(\widetilde{W}_n) \Rightarrow A(B)$。

*$A(B)$的分布。* 取$2n$步的简单游走。设$0 < a < b < 1$。由 Stirling 公式（@thm:stirling），当$k \to \infty$时$u_{2k} \sqrt{\pi k} \to 1$。对$an < k \le bn$，$k$和$n - k$都至少为$\min(a, 1 - b) \, n$。所以，对这些$k$一致地，@eq:dnsk-discrete-arcsine中的乘积为$\frac{1 + o(1)}{\pi \sqrt{k (n - k)}}$，且
$$ \mathbb{P}\big(a < A(\widetilde{W}_{2n}) \le b\big) = (1 + o(1)) \sum_{an < k \le bn} \frac1n \cdot \frac{1}{\pi \sqrt{\frac kn (1 - \frac kn)}} \longrightarrow \int_a^b \frac{ds}{\pi \sqrt{s (1 - s)}} , $$
因为这些和是连续函数在$[a, b]$上的黎曼和。如果$a$和$b$都不是$A(B)$分布的原子，则左端趋于$\mathbb{P}(a < A(B) \le b)$。除可数多个$a, b$外，其余都是这种情形。所以在$(0, 1)$上，$A(B)$的分布有反正弦密度。该密度的积分为$1$，所以留给点$0$和$1$的没有剩余。

*数$N_n$。* 设$\eta_n = \max_{k \le n} \lvert \xi_k \rvert / (\sigma \sqrt n)$。$\widetilde{W}_n$中从$\frac{k-1}{n}$到$\frac kn$的边对$N_n / n$和$A(\widetilde{W}_n)$增加相同的量，除非$S_{k-1}, S_k$中一个为正、另一个不为正。在这种情况下，$\lvert \widetilde{W}_n \rvert \le \eta_n$在整个边上成立。所以
$$ \Big\lvert \frac{N_n}{n} - A(\widetilde{W}_n) \Big\rvert \le \lambda\{t \le 1 : \lvert \widetilde{W}_n(t) \rvert \le \eta_n\} , $$
并且对每个$\varepsilon > 0$，左端的期望至多为$\mathbb{P}(\eta_n > \varepsilon) + \int_0^1 \mathbb{P}(\lvert \widetilde{W}_n(t) \rvert \le \varepsilon) \, dt$。由@lem:dnsk-fdd得第一项趋于$0$。对固定的$t > 0$，$\mathbb{P}(\lvert \widetilde{W}_n(t) \rvert \le \varepsilon) \to \mathbb{P}(\lvert B_t \rvert \le \varepsilon) \le 2 \varepsilon / \sqrt{2 \pi t}$。由有界收敛，积分的上极限至多为$4 \varepsilon / \sqrt{2 \pi}$。令$\varepsilon \to 0$。所以差依概率趋于$0$，而由@lem:dnsk-close得$N_n / n$的极限。

*数$L_n$。* 设$g$为最后一个零点，如@ex:dnsk-functionals中那样。第$L_n$条边是最后一条含有$\widetilde{W}_n$的零点的边。所以$\lvert g(\widetilde{W}_n) - L_n / n \rvert \le \frac1n$。由@prop:ctm-arcsine-last-zero知$g(B)$服从反正弦律。因此只需证明$g$是 Borel 可测的，并且几乎必然在$B$处连续。对$c > 0$，在$[c, 1]$中有零点的路径集合$\{g \ge c\}$是闭集，所以$g$是 Borel 集。称$x$为好路径，若$x(0) = 0$，$x(1) \ne 0$，且对所有有理数$0 < p < q < 1$，$x$在$[p, q]$上的最小值和最大值都不为$0$。路径$B$几乎必然是好路径：$[p, q]$上的最小值等于$B_p$加上$B_{p+s} - B_p$在$s \le q - p$上的最小值；后者与$B_p$独立，而$B_p$有密度。

设$x$为好路径，且$\lVert x_n - x \rVert_\infty \to 0$，设$g = g(x) < 1$，并设$0 < \eta < 1 - g$。在$[g + \eta, 1]$上，函数$\lvert x \rvert$有正的最小值。所以对大的$n$，路径$x_n$在那里没有零点，且$g(x_n) \le g + \eta$。若$g > 0$，取有理数$p, q \in (0, 1)$使$g - \eta < p < g < q < g + \eta$。因为$x(g) = 0$且$x$是好路径，$x$在$[p, q]$中取到负值和正值。对大的$n$，$x_n$也如此。因此$x_n$在那里有零点，且$g(x_n) \ge p > g - \eta$。所以$g(x_n) \to g(x)$。
:::

第一部分用简单游走得到布朗运动的分布，第二部分再将其推广到所有其他步长。Paul Lévy 发现了$A(B)$的分布[@levy1948]。

反正弦密度在$\frac12$处最小，并在$0$和$1$处趋于无穷大（@fig:dnsk-arcsine）。因此在长期的公平游戏中，玩家很可能大部分时间领先，或大部分时间落后。时间被均匀分配的情况很少见。长时间领先并不能说明游戏不公平。

::: figure fig:dnsk-arcsine {fig=p4-dnsk-arcsine width=1.0 panels=2}
$N_n / n$在$20000$次模拟游走中的分布（$n = 500$，numpy 种子$9$，分为$20$类），与反正弦密度对比。（a）步长$\pm 1$。（b）步长$E - 1$。
:::

::: algorithm alg:dnsk-functionals (多边形的三个泛函)
```go file=examples/P4/donsker/donsker.go region=functionals
// Functionals returns the maximum, the time spent above 0 and the last zero
// of the path that joins the values w[k] at the times k/n by lines.
func Functionals(w []float64) (top, positive, last float64) {
    for k := 1; k < len(w); k++ {
        x, y := w[k-1], w[k]
        top = max(top, y)
        if x != y { // the share of the edge above 0
            positive += (max(y, 0) - max(x, 0)) / (y - x)
        } else if x > 0 {
            positive++
        }
        if y == 0 {
            last = float64(k)
        } else if x*y < 0 {
            last = float64(k-1) + x/(x-y)
        }
    }
    n := float64(len(w) - 1)
    return top, positive / n, last / n
}
```
:::

::: lean alg:dnsk-functionals
:::

对于步长为$E - 1$、$20000$的随机游走，对每个步长分别以种子$2$反复运行$n$次，得到以下比例和均值。

| | $\max_k S_k / \sqrt n$的平均值 | $N_n / n \le \frac1{10}$ | $g(\widetilde{W}_n) \le \frac1{10}$ |
| --- | --- | --- | --- |
| $n = 10$ | 0.6093 | 0.3432 | 0.3733 |
| $n = 100$ | 0.7347 | 0.2356 | 0.2615 |
| $n = 1000$ | 0.7838 | 0.2147 | 0.2250 |
| 极限 | 0.7979 | 0.2048 | 0.2048 |

在这个表格中，误差大致按$1 / \sqrt n$的规律衰减。该定理未给出收敛速度。

::: check chk:dnsk-uses
1. 求布朗运动中$\mathbb{P}(\max_{k \le n} \lvert S_k \rvert \ge \sigma \sqrt n)$这一概率的极限。这个泛函是否连续？
2. 计算$n = 2$时@eq:dnsk-discrete-arcsine中的各个概率，并验证其总和为$1$。
3. 在轮数很多的公平游戏中，玩家领先时间超过$90$%的概率是多少？
:::
