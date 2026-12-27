---
title: 练习
---

::: exercise exr:rtop-right-angle {level=1}
对$k = 1, 0, -1$，分别计算两边为$1$、$1$、夹角为$90°$的铰链的末端距离。
:::

::: exercise exr:rtop-conjugate-bounds {level=1}
设$M$完备，$n \ge 2$，且$1 \le K \le 4$。沿单位速度测地线，到第一个共轭点的距离介于哪两个界之间？用两个球面说明两个界都能取到。
:::

::: exercise exr:rtop-pinching {level=1}
求半轴为$1, 1, 1.2$和$1, 1, 0.8$的椭球的夹捏常数。@thm:rtop-sphere是否适用？
:::

::: exercise exr:rtop-hexagonal {level=1}
求由$(1, 0)$和$(\frac12, \frac{\sqrt3}{2})$生成的格的最短基。它们之间的夹角可能有哪些？
:::

::: exercise exr:rtop-circle {level=2}
设$M$是完备连通曲面，满足$K \ge k$，$p \in M$，且$0 < r < D_k$。证明：对单位向量$\xi$，满足$c(\xi) > r$的点$\exp_p(r\xi)$构成曲线，其总长度不超过$2\pi \, \mathrm{sn}_k(r)$。当$r < \operatorname{inj}(p)$时，这些曲线正好是整个圆。
:::

::: exercise exr:rtop-revolution {level=2}
设$g = dr^2 + f(r)^2 d\theta^2$在$0 < r < b$上成立，其中$f > 0$，$f(0) = 0$，$f'(0) = 1$，并且设$K = -\frac{f''}{f} \ge k$。

1. 通过对$f' \, \mathrm{sn}_k - f \, \mathrm{cs}_k$求导，证明$\operatorname{Hess} r \le \frac{\mathrm{cs}_k(r)}{\mathrm{sn}_k(r)}(g - dr^2)$。
2. 在一处有等式$r_0$。证明$K = k$对于$r \le r_0$。
:::

::: exercise exr:rtop-equivalent {level=2}
证明@lem:rtop-equivalent。
:::

::: exercise exr:rtop-long-sides {level=2}
在半径为$\frac23$的球面上取一个铰链，两边长都是$\pi$，夹角为$\frac{\pi}{2}$。计算它的末端距离，并与$\operatorname{side}_1(\pi, \pi, \frac{\pi}{2})$比较。@thm:rtop-toponogov的哪个假设不成立？
:::

::: exercise exr:rtop-angle-sum {level=2}
设$M$完备且连通，且$K \ge 0$。证明三条边都是最短线的三角形，其内角之和至少为$\pi$。现再设$K \ge 1$，且每条边长都是$1$。求一个更好的下界。
:::

::: exercise exr:rtop-diameter-pi {level=3}
设$M$完备且连通，$n \ge 2$，$K \ge 1$，且$d(p, q) = \pi$。证明：对每条从$p$出发的单位速度测地线$c$，当$0 \le t \le \pi$时有$d(q, c(t)) = \pi - t$。因此每条这样的测地线在时刻$\pi$位于$q$。
:::

::: exercise exr:rtop-horoball {level=3}
设$M$完备且连通，$K \ge 0$，且$\gamma$是一条射线。设$B$是所有以$\gamma(T)$为球心、半径为$T > 0$的开球的并集，称为*无穷球*。证明$M \setminus B$是完全凸的：端点在$M \setminus B$中的测地线$c \colon [0, L] \to M$完全位于$M \setminus B$中。研究$T \to \infty$时$h_T(t) = d(\gamma(T), c(t)) - T$的性质。
:::

::: exercise exr:rtop-closed-length {level=3}
设$M$是紧致连通定向曲面，且$0 < K \le 1$。证明每条非常数的闭测地线的长度至少为$2\pi$，即使它自交。对测地回路也一样，它在$c(0)$处可能有角。
:::

::: exercise exr:rtop-two-balls {level=3}
设$h \colon S^{n-1} \to S^{n-1}$是同胚。把$\mathbb{R}^n$中的两个闭单位球按$x \sim h(x)$粘合，其中$x$在第一个球的边界上，$h(x)$在第二个球的边界上。证明所得空间与$S^n$同胚。若$h$是微分同胚，你的证明是否也给出了微分同胚？
:::

::: exercise exr:rtop-count {level=3}
设$\mathbb{R}^n$中有$m$个单位向量，两两夹角至少为$60°$。

1. 把@thm:rtop-gromov-generators证明中的计数改进为$m \le 3^n - 1$。
2. 证明当$n = 2$时$m \le 6$成立，且$6$是可以达到的。
:::

::: exercise exr:rtop-perimeter {level=3}
设$M$完备且连通，$n \ge 2$，$K \ge 1$。三点之间由三条最短测地线相连，长度分别为$a$、$b$、$d$。不要用@thm:rtop-toponogov的第2部分。

1. 证明$a + b + d \le 2\pi$。比较$\cos d(p, c(t))$与$-\cos(t - \pi + a)$，其中$c$是$p$的对边。
2. 证明：若$a + b + d = 2\pi$，则$\operatorname{diam} M = \pi$。
:::

::: exercise exr:rtop-diameter-limit {level=4 source=groveshiohama1977}
1. 证明：当$n \ge 2$时，$\mathbb{R}P^n$和$\mathbb{C}P^n$在满足$K = 1$和$1 \le K \le 4$的度量下直径均为$\frac{\pi}{2}$，且都不与球面同胚。
2. 设$\Gamma \ne \{1\}$是$S^n$（$n \ge 2$）的有限等距变换群，其中只有$1$有不动点。证明$\operatorname{diam}(S^n/\Gamma) \le \frac{\pi}{2}$。
3. 设$M$完备且连通，$n \ge 2$，$K \ge 1$，且$\operatorname{diam} M = d(p, q) = \frac{\pi}{2}$。证明：若点$x \ne p, q$是到$p$的距离函数的临界点，则$d(p, x) = \frac{\pi}{2}$或$d(q, x) = \frac{\pi}{2}$。
4. $\mathbb{R}P^n$和$\mathbb{C}P^n$中哪些点是到$p$的距离函数的临界点？
:::

::: exercise exr:rtop-thousand {level=2 compute=true}
在@sec:rtop-computing的椭球面上随机取$1000$个铰链，边长在$0.25$到$1.25$之间。检查每个末端距离是否介于最小曲率和最大曲率的模型之间。它在两者之间更靠近哪一边？
:::

::: exercise exr:rtop-lean {level=2 lean=true}
用 Lean 证明@lem:rtop-sturm的最后一步，并把$f$和$g$的角色互换。

```lean
example (f g : ℝ → ℝ) (b : ℝ) (hf : Differentiable ℝ f) (hg : Differentiable ℝ g)
    (hpos : ∀ t ∈ Set.Ioo 0 b, 0 < g t)
    (hW : ∀ t ∈ Set.Ioo 0 b, 0 ≤ deriv f t * g t - f t * deriv g t) :
    MonotoneOn (fun t => f t / g t) (Set.Ioo 0 b) := by
  sorry
```
:::
