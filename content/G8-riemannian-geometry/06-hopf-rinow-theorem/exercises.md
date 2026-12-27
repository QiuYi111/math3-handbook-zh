---
title: 练习
---

::: exercise exr:hori-ball {level=1}
设$B$为$\mathbb{R}^n$中的开单位球，度量取$\mathbb{R}^n$的度量。$B$完备吗？各举一例，说明@thm:hori-hopf-rinow中的条件(b)、(c)、(d)如何不成立。
:::

::: exercise exr:hori-closed-subset {level=1}
设$N \subset \mathbb{R}^2$为$y = \sin(1/x)$（$x > 0$）的图像，配有诱导度量。证明$N$完备，但它在$\mathbb{R}^2$中不闭。
:::

::: exercise exr:hori-lattice {level=1}
设$\Lambda \subset \mathbb{R}^2$为由向量$(1, 0)$和$(\frac12, 1)$生成的格。求$\mathbb{R}^2/\Lambda$中分别属于这两个向量以及它们之和所在同伦类的闭路上最短者的长度。不属于平凡类的闭路，其最小长度是多少？
:::

::: exercise exr:hori-two-planes {level=1}
找出$\mathbb{R}^2$上无穷多个完备度量，使其中任意两个都不等距。
:::

::: exercise exr:hori-bounded-distance {level=2}
证明：一个完备连通流形是紧致的，当且仅当它的有界。
:::

::: exercise exr:hori-divergent {level=2}
证明@prop:hori-divergent。
:::

::: exercise exr:hori-product {level=2}
证明：两个非空黎曼流形的乘积是完备的，当且仅当两个因子都完备。
:::

::: exercise exr:hori-larger {level=2}
设$g$和$g'$是$M$上的度量，对所有$v \in TM$都有$g(v, v) \ge g'(v, v)$。证明：若$g'$完备，则$g$完备。
:::

::: exercise exr:hori-killing {level=2}
设$X$是完备流形$M$上的基灵场。证明$|X|$沿每条积分曲线为常值，且$X$的流对所有时间都有定义。
:::

::: exercise exr:hori-isotropic {level=3}
设$M$是连通各向同性黎曼流形（@def:rmet-homogeneous）。证明$M$完备，进而证明它是齐性的。（等距可以在测地线的某一点处把测地线反向。）
:::

::: exercise exr:hori-no-conjugate {level=3}
设$M$是完备且单连通的。设$p \in M$是任意从$p$出发的测地线中无共轭点的点（在@def:jac-conjugate处）。证明$\exp_p \colon T_pM \to M$是微分同胚，且从$p$出发的单位速度测地线均为射线。（使用@thm:jac-conjugate-critical及在$T_pM$上的度量$\exp_p^* g$。）
:::

::: exercise exr:hori-line {level=3}
设$M$完备且连通，$K \subset M$紧致。假设$M \setminus K$有两个不同的分支$U$和$V$，且都无界。证明$M$含有一条直线。
:::

::: exercise exr:hori-deck {level=3}
设$M$是紧致连通的黎曼流形，$\pi \colon \tilde{M} \to M$是它的通用覆叠，配有使$\pi$成为局部等距映射的度量，$\tau \ne 1$是一个甲板变换。

1. 证明$\tilde{M}$上的函数$z \mapsto d(z, \tau(z))$有最小值$\ell$，且$\ell > 0$。
2. 设$z$是函数取值为$\ell$的点，$\gamma$是一条单位速度的最短测地线，满足$\gamma(0) = z$和$\gamma(\ell) = \tau(z)$。证明对所有$t$都有$\tau(\gamma(t)) = \gamma(t + \ell)$。
:::

::: exercise exr:hori-unit-balls {level=3}
是否存在不完备的连通黎曼流形，其中每个半径为$1$的闭球都是紧致的？
:::

::: exercise exr:hori-every-metric {level=4 source=nomizuozeki1961}
(Nomizu 和 Ozeki [@nomizuozeki1961]。) 设$M$是连通流形。证明以下等价：(i) $M$紧致；(ii) $M$上的每个黎曼度量都完备；(iii) $M$上的每个黎曼度量都有有界距离。
:::

::: exercise exr:hori-ambrose {level=4 source=ambrose1956}
1. 设$D \subset \mathbb{R}^2$为以$0$为中心、半径为$1$的开圆盘，$F \colon D \to \mathbb{R}^2/\mathbb{Z}^2$为投影。证明$F$是局部等距映射，且是满射。有多少个点位于$(0, 0)$和$(\frac12, \frac12)$的像上方？$F$是覆叠映射吗？
2. 设$M$完备且非空，$N$连通，且$\dim M = \dim N$。设$F \colon M \to N$是光滑映射，对所有$v \in TM$都有$|dF v| \ge |v|$。证明$N$完备，且$F$是到$N$上的覆叠映射。
:::

::: exercise exr:hori-bump {level=2 compute=true}
取@ex:hori-bump中带凸起的环面。该程序包用`Bump(0.5)`作为它的度量。

1. 用`Shortest`、起点数$m = 6$= 6、点数$n = 12$计算类$(1, 0)$、$(0, 1)$和$(1, 1)$的最短环。
2. 由$g$的对称性，哪些其他类的最短长度与$(1, 1)$相同？
3. 不用程序证明：对任意高度$H$的凸起，类$(1, 1)$的最短长度至多为$2$。
:::

::: exercise exr:hori-lean {level=2 lean=true}
设$X$是每个闭球都紧致的度量空间。在 Lean 中证明每个闭且有界的集合都紧致，且$X$完备。

```lean
example {X : Type*} [MetricSpace X]
    (h : ∀ (x : X) (r : ℝ), IsCompact (Metric.closedBall x r)) :
    (∀ s : Set X, IsClosed s → Bornology.IsBounded s → IsCompact s) ∧ CompleteSpace X := by
  sorry
```
:::
