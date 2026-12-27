---
title: 练习
---

::: exercise exr:lhaa-real-complex {level=1}
求乘法群$\mathbb{R} \setminus \{0\}$和$\mathbb{C} \setminus \{0\}$的哈尔测度。
:::

::: exercise exr:lhaa-other-coordinates {level=1}
把映射$ax + b$写成$x \mapsto a(x + s)$，其中$a \ne 0$。在坐标$(a, s)$中求一个左不变和一个右不变的哈尔测度。
:::

::: exercise exr:lhaa-gl {level=1}
对$n = 2$，设$x \mapsto gx$和$x \mapsto xg$是$4 \times 4$矩阵，证明$|\det x|^{-2} \, dx$从左右两侧都不变。$GL(n, \mathbb{C})$的指数是多少？
:::

::: exercise exr:lhaa-traces {level=1}
由角度的密度，求$\operatorname{tr} g$和$(\operatorname{tr} g)^2$在$SO(3)$上的期望。
:::

::: exercise exr:lhaa-triangular {level=2}
设$G$是对角线元素为$t_1, \dots, t_n$的上三角$n \times n$矩阵组成的群。求$\Delta_G$，以及左不变和右不变的哈尔测度。
:::

::: exercise exr:lhaa-small-angle {level=2}
求一个随机旋转的角度不超过 $t$的概率。证明当 $t$较小时，该概率约为 $t^3/(6\pi)$，并用 @eq:lhaa-exp-density解释这个数值。求角度的中位数。
:::

::: exercise exr:lhaa-line-measure {level=2}
证明：$\mathbb{R}^2$中直线集合上的每个不变的拉东测度都是$dp \, d\varphi$的倍数。$|p| \, dp \, d\varphi$不变吗？
:::

::: exercise exr:lhaa-perfect {level=2}
设换位子生成李群$G$。证明$G$是幺模的。并证明具有$\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$的连通$G$也是幺模的。
:::

::: exercise exr:lhaa-unique-product {level=2}
设$\mathfrak{g} \ne 0$为一个紧致李代数，其唯一的理想为$0$和$\mathfrak{g}$。证明不变标量积在比例因子下是唯一的。求$-\kappa(X, Y)$与$-\operatorname{tr}(XY)$在$\mathfrak{su}(2)$上的比例因子。
:::

::: exercise exr:lhaa-su2-mass {level=2}
由@prop:lhaa-exp-density求$SU(2)$在$S^3$的度量下的总质量$2\pi^2$。它与@ex:lhaa-so3-exp中的数$8\pi^2$是否相符？
:::

::: exercise exr:lhaa-first-coordinate {level=2}
设$u$是$\mathbb{R}^n$中的随机单位向量。求$u_1$的密度，其中$n = 2, 3, 4$。其中哪些情形下$u_1$是均匀的？
:::

::: exercise exr:lhaa-fixed-point {level=3}
设紧李群$G$连续作用在非空紧凸集$C \subseteq \mathbb{R}^N$上，使得$g(sx + (1 - s)y) = s\,gx + (1 - s)\,gy$对$0 \le s \le 1$成立。证明$G$在$C$中有不动点。由此再次得出@thm:lhaa-averaging。
:::

::: exercise exr:lhaa-spheres {level=3}
证明$S^n$仅在$n = 0, 1, 3$时才具有李群的结构。设$n \ge 2$。

1. 证明$\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$。提示：左不变的$1$-形式若在所有括号上为$0$，则它是闭的。
2. 证明：带有不变内积的$\langle [X, Y], Z \rangle$给出一个从两侧都不变的$3$-形式$\varphi \ne 0$。
3. 证明从两侧都不变的形式是闭的。提示：利用$g \mapsto g^{-1}$。
4. 证明$\varphi$不是恰当的，并得出结论。
:::

::: exercise exr:lhaa-finite-quotient {level=3}
设$H$是$G$的一个闭单模子群，且$G/H$上有一个不变的拉东测度$\lambda$，满足$0 < \lambda(G/H) < \infty$。证明$G$是单模的。这说明映射$ax + b$所成群中的离散子群有什么性质？
:::

::: exercise exr:lhaa-crofton {level=4 source=crofton1868}
设$c \colon [0, L] \to \mathbb{R}^2$是连续可微曲线，满足$|c'| = 1$，设$n(p, \varphi)$是满足$c(s) \in \ell(p, \varphi)$的$s$的个数。

1. 证明 $\int_0^\pi\int_{\mathbb{R}} n(p, \varphi) \, dp \, d\varphi = 2L$。
2. 设$B$是内部含有内点的紧凸集，其边界是一条无自交点的闭曲线。证明与$B$相交的直线的测度是$L$。
3. 设$B_1 \subseteq B_2$为两个这样的集合。证明$L_1 \le L_2$。
:::

::: exercise exr:lhaa-unitary-moments {level=4 source=collinssniady2006}
设$u$在$U(n)$中随机取值，服从$\mu_{U(n)}$。求这些乘积的期望。

1. $u_{ij}$与$u_{ij}\overline{u_{kl}}$。
2. $|u_{11}|^4$，并求$n \ge 2$时的$|u_{11}|^2|u_{12}|^2$。提示：将前两列旋转$45^\circ$。
3. $|u_{11}|^2|u_{22}|^2$和$u_{11}u_{22}\overline{u_{12}u_{21}}$，其中$n \ge 2$。
:::

::: exercise exr:lhaa-two-laws {level=2 compute=true}
按第5.1节的两种法则各取100,000个随机旋转，求平均角度。再将每个旋转乘以绕竖直轴转动$h$的$90^\circ$，再次求平均角度。
:::

::: exercise exr:lhaa-lean {level=1 lean=true}
在 Lean 中证明：$dx/x$在正数上关于乘以$c > 0$不变。

```lean
import Mathlib.MeasureTheory.Integral.IntegralEqImproper

open MeasureTheory Set

example (f : ℝ → ℝ) {c : ℝ} (hc : 0 < c) :
    ∫ x in Ioi 0, f (c * x) * x⁻¹ = ∫ x in Ioi 0, f x * x⁻¹ := by
  sorry
```
:::

::: lean exr:lhaa-lean
:::
