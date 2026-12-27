---
title: 练习
---

::: exercise exr:fuch-types-examples {level=1}
求$H \cup \mathbb{R} \cup \{ \infty \}$中$z \mapsto 2z$、$z \mapsto z + 1$、$z \mapsto - \frac{1}{z}$和$z \mapsto \frac{z}{3z + 1}$的类型及其不动点。
:::

::: exercise exr:fuch-area-examples {level=1}
求一个三角形的面积，其内角分别为$\frac{\pi}{2}$、$\frac{\pi}{3}$、$\frac{\pi}{7}$；求一个六个内角均为直角的六边形的面积；求一个所有顶点在无穷远的四边形的面积。
:::

::: exercise exr:fuch-gamma-zero-two {level=1}
求 $\Gamma_0(2)$ 在 $\operatorname{PSL}(2, \mathbb{Z})$ 中的指数，其陪集的代表元，数值 $\nu_2, \nu_3, \nu_\infty$，以及 $X_0(2)$ 的亏格。
:::

::: exercise exr:fuch-signature-examples {level=1}
1. 曲面$y^2 = x^5 - 1$有阶为$10$的自同构$(x, y) \mapsto (\zeta x, - y)$，其中$\zeta = e^{2 \pi i/5}$。它只固定无穷远点。证明商面的特征为$(0; 2, 5, 10)$，并比较面积。
2. 次数为$d \geq 4$的费马曲线有一个由$6d^2$个自同构组成的群，其特征为$(0; 2, 3, 2d)$。请检查面积。
:::

::: exercise exr:fuch-abelian {level=2}
证明每个阿贝尔富克斯群都是循环群。由此再推出环面不是双曲的。
:::

::: exercise exr:fuch-reduce-hand {level=2}
1. 将$z = 0.3 + 0.1i$利用$S$和$T$化为$F$，并求出一个满足$Mz = i$的矩阵$M$。
2. 在$\operatorname{PSL}(2, \mathbb{Z})$中找出阶为$2$且固定$z$的元素。
:::

::: exercise exr:fuch-regular-polygon {level=2}
1. 证明在$\mathbb{D}$中存在内角为$\alpha$的正$n$边形，当且仅当$0 < \alpha < \frac{(n - 2) \pi}{n}$。
2. 对于$n = 4g$和$\alpha = \frac{2 \pi}{n}$，如同@ex:fuch-octagon一样找出圆心，并求出面积。
:::

::: exercise exr:fuch-prime-level {level=2}
设$p \geq 5$为素数，$p = 12k + r$满足$r \in \{ 1, 5, 7, 11 \}$。求$X_0(p)$的亏格，并找出所有使得它为$0$的素数$p$。计算$p = 11$的情形。
:::

::: exercise exr:fuch-level-two {level=2}
证明$X(2)$的亏格为$0$，且有三个尖点；而$\Gamma(2)$不含椭圆元素。由此推出$H$是$\mathbb{C} \setminus \{ 0, 1 \}$的万有覆盖空间，正如皮卡定理的证明中那样。
:::

::: exercise exr:fuch-compact-quotient {level=2}
让$H/\Gamma$是紧致的。

1. 证明$\Gamma$没有抛物元素。
2. 设$\Gamma$不含椭圆元素。证明存在$\delta > 0$，使得对任意$z \in H$和任何$g \neq 1$∈$\Gamma$，都有$d(z, gz) \geq \delta$。
:::

::: exercise exr:fuch-prove-dirichlet {level=3}
证明有关中心$p$的@thm:fuch-dirichlet这一形式成立，其中该中心的稳定子的阶为$m > 1$。集合$D_p$是闭且凸的，它的像覆盖$H$；$D_p$的一个内点属于$gD_p$当且仅当$g \in \Gamma_p$。如何由$D_p$得到基本域？
:::

::: exercise exr:fuch-finite-index {level=3}
设$H/\Gamma$是紧的，其符号为$(h; m_1, \dots, m_r)$。设$\Gamma'$是$\Gamma$中指数为$n$的子群，且不含椭圆元素。

1. 由面积求$H/\Gamma'$的亏格。
2. 证明每个$m_i$都整除$n$。再从映射$H/\Gamma' \to H/\Gamma$求一次亏格。这是第2章中关于正规子群$\Gamma'$的哪个公式？
:::

::: exercise exr:fuch-prime-principal {level=3}
设$p \geq 5$为素数。证明$\Gamma(p)$不含椭圆元素，且$X(p)$的亏格是$1 + \frac{(p^2 - 1)(p - 6)}{24}$。对$p = 5, 7, 11$计算这个亏格。
:::

::: exercise exr:fuch-second-area {level=3}
1. 证明$\frac{\pi}{21}$和$\frac{\pi}{12}$是商空间紧的富克斯群中面积最小的两个值。它们分别对应哪些符号？
2. 亏格为$g \geq 2$的紧黎曼面有超过$48(g - 1)$个自同构。证明它有$84(g - 1)$个自同构。
:::

::: exercise exr:fuch-klein-modular {level=4 source=elkies1999}
证明$X(7)$是克莱因四次曲线。你可以使用$G = \operatorname{PSL}(2, \mathbb{F}_7)$是单群这一事实。你还需要第8章的内容。

1. 证明$G$作用在$X(7)$上，且$X(7)$不是超椭圆曲线。因此由@prop:acrv-genus-three，它是光滑的平面四次曲线$F = 0$，而且$G$通过三个坐标的线性变换来作用。
2. 设$A$和$B$分别表示元素$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$和$\begin{pmatrix} 3 & 0 \\ 0 & 5 \end{pmatrix}$的映射。证明$BAB^{-1} = A^2$。求坐标$x, y, z$，使得$B \colon x \mapsto y \mapsto z \mapsto x$，并使$A$对角化。
3. 求$F$的所有可能取值。
:::

::: exercise exr:fuch-pants {level=4 source=teichmuller1940}
我们来构造@fig:fuch-pants中的曲面。

1. 设$a, b, c > 0$。在一条测地线上取长度为$t$的线段。在它的两个端点作垂线，在同侧分别沿垂线截取长度$a$和$b$，再从这两个端点作垂线$L$和$M$。证明：当$t$足够大时，测地线$L$与$M$有公共垂线，并且对某个$t$，这条公共垂线的长度是$c$。于是存在一个六边形，它的六个角都是直角，三组交替的边分别为$a, b, c$。
2. 把两个这样的六边形粘成一条裤子，再把两条裤子粘成亏格为$2$的曲面。为什么它是有双曲度量的黎曼面？
3. 证明存在不可数多个亏格为$2$的曲面，且它们两两之间不共轭。
:::

::: exercise exr:fuch-compute {level=2 compute=true}
使用 Go 包`fuchsian`中的函数`Genus`。

1. 列出$N \leq 50$在$X_0(N)$的亏格为$0$、$1$、$2$、$3$、$4$和$5$时的情形。
2. 编写一个函数，根据$N$的质因数，通过$\mu = N \prod (1 + \frac{1}{p})$，即$x^2 + 1 = 0$和$x^2 - x + 1 = 0$在$\mathbb{Z}/N$中的解的个数，以及$\nu_\infty = \sum_{d \mid N} \varphi(\gcd(d, N/d))$，计算出$\mu$、$\nu_2$、$\nu_3$和$\nu_\infty$。将该函数与`Genus`进行比较。
:::

::: exercise exr:fuch-lean {level=2 lean=true}
在 Lean 中证明：每个属于$H$的点在模域中都有相应的像，且该模域中所有点的虚部都至少是$\frac{\sqrt{3}}{2}$。第一个命题已在 Mathlib 中给出。

```lean
import Mathlib.NumberTheory.Modular

open scoped MatrixGroups
open UpperHalfPlane

example (z : ℍ) : ∃ g : SL(2, ℤ), g • z ∈ ModularGroup.fd := by
  sorry

example (z : ℍ) (hz : z ∈ ModularGroup.fd) : 3 / 4 ≤ z.im ^ 2 := by
  sorry
```
:::
