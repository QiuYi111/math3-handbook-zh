---
title: 双曲平衡点附近的流
---

兰兰与本提出的流的哈特曼-格罗布曼定理表述为@thm:lzn-hartman-grobman。对映射的定理通过时间一映射证明了它。思路是：时间一映射的共轭是唯一的，而流把共轭从一个时刻转移到另一个时刻，因此流必定保持这个共轭不变。

::: theorem thm:hgr-flows (流的哈特曼-格罗布曼定理)
设$\mathbf{p}$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的双曲平衡点，$\mathbf{f}$属于$C^1$类，设$B = D\mathbf{f}(\mathbf{p})$，并设流为$\varphi_t$。存在$\mathbf{p}$的开邻域$U$以及$\mathbf{0}$的开邻域$V$，并存在同胚$h \colon U \to V$，满足$h(\mathbf{p}) = \mathbf{0}$；并且，只要对位于$0$与$t$之间的一切$s$都有$\varphi_s(\mathbf{x}) \in U$，就有$h(\varphi_t(\mathbf{x})) = e^{tB} h(\mathbf{x})$。
:::

::: proof
将$\mathbf{p}$移至$\mathbf{0}$，并写出$\mathbf{f}(\mathbf{x}) = B\mathbf{x} + F(\mathbf{x})$。设$\tilde F$为@prop:hgr-cutoff的截断，其Lipschitz常数为$\delta$，我们将在下文固定该常数，现在设$\varphi_t$为$\mathbf{x}' = B\mathbf{x} + \tilde F(\mathbf{x})$的流。它对所有$t$均有定义，因为右边具有线性增长。

*时间一映射是$e^B$的小扰动。* 变易常数法将解写成
$$ \varphi_t(\mathbf{x}) = e^{tB} \mathbf{x} + \int_0^t e^{(t - \sigma) B} \tilde F(\varphi_\sigma(\mathbf{x})) \, d\sigma . $$ {#eq:hgr-voc}
所以$\varphi_1 = e^B + R$，其中$R$是$t = 1$时的积分。设$\beta = \lVert B \rVert$。由$\tilde F$的界得到$\lVert R \rVert_\infty \le e^{\beta} \lVert \tilde F \rVert_\infty$。格朗沃尔不等式（@thm:dep-gronwall）表明$\varphi_\sigma$的利普希茨常数为$e^{\sigma(\beta + \delta)}$，所以$R$的利普希茨常数为$\delta e^{2\beta + \delta}$。当$\delta$很小时，这个常数可以任意小。

*$e^B$是双曲的。* 由@prop:hgr-time-one，其特征值$e^{\mu}$满足$|e^\mu| = e^{\operatorname{Re} \mu} \ne 1$。

*共轭* 选择 $\delta$ 足够小，使得 @lem:hgr-unique 对 $e^B$ 和数对 $(R, 0)$ 成立。这给出了恰好一个 $h = I + u$，其 $u$ 有界且连续，且满足 $h \circ \varphi_1 = e^B \circ h$。@thm:hgr-hartman-grobman 的证明表明 $h$ 是一个同胚，且具有 $h(\mathbf{0}) = \mathbf{0}$。

*流保持共轭不变。* 对任意固定的实数$s$，令$h_s = e^{-sB} \circ h \circ \varphi_s$。同一个流中的映射彼此可交换，且$e^{-sB}$与$e^B$可交换，所以
$$ h_s \circ \varphi_1 = e^{-sB} \circ h \circ \varphi_1 \circ \varphi_s = e^{-sB} e^{B} \circ h \circ \varphi_s = e^B \circ h_s . $$
且$h_s - I$有界且连续，因为由@eq:hgr-voc
$$ h_s(\mathbf{x}) - \mathbf{x} = e^{-sB} \big( \varphi_s(\mathbf{x}) - e^{sB} \mathbf{x} \big) + e^{-sB} u(\varphi_s(\mathbf{x})) $$
是两个有界连续项之和。由唯一性，对每一个$s$都有$h_s = h$，即$h \circ \varphi_s = e^{sB} \circ h$。

*回到$\mathbf{f}$。* 设$U$是满足$\tilde F = F$的球，并令$V = h(U)$。若原系统的某个解在时刻$0$到$t$之间始终位于$U$内，它也是截断系统的解，因此对它有上述恒等式成立。
:::

证明的每一步都用到前面的结果。变易常数法与格朗沃尔不等式估计时间一映射，@lem:hgr-unique给出共轭，唯一性则把单个映射的共轭推广为整个流的共轭。另一种方法是取平均：对任一时间一映射的共轭$k$，$\int_0^1 e^{-sB} \circ k \circ \varphi_s \, ds$都是整个流的共轭。有了唯一性，就不需要这种做法了。

## 一个例题

对于系统$x' = -x$、$y' = y + x^2$（@fig:hgr-time-one），共轭可以直接写出。满足$\varphi_0 = (x_0, y_0)$的解是
$$ x(t) = x_0 e^{-t}, \qquad y(t) = \Big( y_0 + \frac{x_0^2}{3} \Big) e^{t} - \frac{x_0^2}{3} e^{-2t} . $$
$y + x^2/3$沿解的取值等于$(y_0 + x_0^2/3) e^t$。因此，映射$h(x, y) = (x, y + x^2/3)$在整个平面上满足$h(\varphi_t(x, y)) = e^{tB} h(x, y)$，且具有$B = \operatorname{diag}(-1, 1)$。它是一个微分同胚，比定理所保证的更光滑。它将曲线$y = -x^2/3$（解趋向原点的曲线）映射到$x$轴，该轴是$B$的稳定子空间。

这个系统的时间一映射是$\varphi_1(x, y) = (x/e, \, e y + \frac{e - e^{-2}}{3} x^2)$。同一个$h$把它共轭到$\operatorname{diag}(1/e, e)$，正如证明所说。

::: check chk:hgr-flows
1. $h_s(\mathbf{0}) = \mathbf{0}$为何与$h(\mathbf{0}) = \mathbf{0}$一致？
2. 找出流$x' = -x$、$y' = 2y + x^2$与其线性部分之间的共轭$h(x, y) = (x, y + c x^2)$。
3. @thm:hgr-flows 的证明是否在除交换步骤之外的其他地方使用了 $\varphi_1$ 是一个时间一映射？
:::
