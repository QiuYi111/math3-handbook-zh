---
title: 练习
---

::: exercise exr:dgeo-sqrt2-sqrt5 {level=1}
找出数对 $(\sqrt2, \sqrt5)$ 的所有最佳分母 $q \leq 50$，并给出最后一个分母对应的两个分数。
:::

::: exercise exr:dgeo-ellipse {level=1}
设$K$为椭圆$\frac{x^2}9 + 4y^2 \leq 1$。求$\mathbb{Z}^2$的$\lambda_1$和$\lambda_2$，并检验@thm:dgeo-second-theorem的两个界。
:::

::: exercise exr:dgeo-square-polar {level=1}
求正方形$|x|_\infty \leq 1$在$\mathbb{R}^2$中的极体，然后求所得图形的极体。
:::

::: exercise exr:dgeo-independent {level=1}
证明 $1, \sqrt2, \sqrt3$ 在 $\mathbb{Q}$ 上线性无关。
:::

::: exercise exr:dgeo-pigeonhole {level=2}
设$A$为一个实$n \times m$矩阵，设$M, k \geq 1$为整数，且满足$(M + 1)^m > k^n$。利用抽屉原理可证存在$q \in \mathbb{Z}^m$、$q \neq 0$和$p \in \mathbb{Z}^n$，使得$|q|_\infty \leq M$且$|Aq - p|_\infty < \frac1k$。
:::

::: exercise exr:dgeo-plane-basis {level=2}
设$K$为椭圆，$\Lambda$为平面上的格。证明满足$|v_i|_K = \lambda_i$的线性无关向量$v_1, v_2 \in \Lambda$是$\Lambda$的基。证明这对正方形$|x| + |y| \leq 1$和$\Lambda = \mathbb{Z}^2 + \mathbb{Z}(\frac12, \frac12)$不成立。
:::

::: exercise exr:dgeo-four {level=2}
设$\Lambda = \mathbb{Z}^4 + \mathbb{Z}(\frac12, \frac12, \frac12, \frac12)$，并设$K$为单位球。求各极小值。找出四个达到这些极小值但不是基的向量，以及四个构成基的向量。
:::

::: exercise exr:dgeo-double-dual {level=2}
证明对每个格$\Lambda$都有$(\Lambda^*)^* = \Lambda$。设$\Lambda' \subseteq \Lambda$是指数为$k$的子格。证明$\Lambda^* \subseteq \Lambda'^*$，且指数相同。
:::

::: exercise exr:dgeo-box {level=2}
设$K$为盒子$|x_i| \leq c_i$，其中$c_1 \geq \dots \geq c_n > 0$。求$\mathbb{Z}^n$的各极小值，以及乘积$\lambda_1 \cdots \lambda_n\operatorname{vol} K$。
:::

::: exercise exr:dgeo-digits {level=2}
证明存在无穷多个$k$，使得$2^k$以$31$开头，且$3^k$以$27$开头。找出最小的一个。
:::

::: exercise exr:dgeo-line {level=2}
设$\alpha = (\sqrt2, 1 - \sqrt2)$。求所有满足$a \cdot \alpha \in \mathbb{Z}$的$a \in \mathbb{Z}^2$，以及$\alpha$的倍数模$1$所趋近的所有点$\beta$。
:::

::: exercise exr:dgeo-equality {level=2}
在$\mathbb{R}^n$中寻找一个凸体$K$，使其满足$\lambda_1 \cdots \lambda_n\operatorname{vol} K = \frac{2^n}{n!}$，对应于格点$\mathbb{Z}^n$。
:::

::: exercise exr:dgeo-lambda-one {level=3}
设$\beta$为一个刘维尔数（A5，@def:aclo-liouville），并令$\alpha = (\sqrt2, \beta)$。证明$1, \sqrt2, \beta$在$\mathbb{Q}$上线性无关，且$\omega(\alpha) = \infty$与$\lambda(\alpha) = 1$。
:::

::: exercise exr:dgeo-plane-second {level=3}
证明$\lambda_1\lambda_2\operatorname{vol} K \leq 4\operatorname{covol}(\Lambda)$对平面内每个凸体$K$成立。归约到$\lambda_1 = 1$的情形。将$K$中每条平行于$v_1$的线段，平移到其高度的$\lambda_2$倍处，使其长度不变地落在$\lambda_2K$内。然后用 Blichfeldt 引理（T2，@lem:geon-blichfeldt）。
:::

::: exercise exr:dgeo-quantitative {level=3}
设$\alpha \in \mathbb{R}^n$为坏逼近向量。求一个数$C$，使得对所有$\beta \in \mathbb{R}^n$和$0 < \varepsilon < 1$，存在整数$q$，满足$1 \leq q \leq C\varepsilon^{-n}$，且对每个$i$都有$\lVert q\alpha_i - \beta_i \rVert \leq \varepsilon$。
:::

::: exercise exr:dgeo-khinchin-ends {level=4 source=jarnik1936}
设$n = 2$，则$\frac{\omega}{\omega + 2} \leq \lambda \leq \frac{\omega - 1}2$。

1. 找出满足$\omega = 2$和$\lambda = \frac12$的点。再找出满足$\omega = \infty$的点，分别对应不等式的两端。
2. 设$2 < w < \infty$。证明存在一点满足$\omega = w$和$\lambda = \frac{w}{w + 2}$。取$\alpha_1$，令其部分商$a_{k+1}$的大小为$q_k^{w-1}$，并证明几乎每个$\alpha_2$都是好的。
:::

::: exercise exr:dgeo-cube-roots {level=2 compute=true}
找出配对$(\sqrt[3]2, \sqrt[3]4)$的前十个最佳分母。哪一个使得$\sqrt q$与较大误差的乘积最小？
:::

::: exercise exr:dgeo-lean {level=2 lean=true}
证明关于两个实数的狄利克雷定理（在Lean中）。将点$k(x, y)$模$1$按$0 \leq k \leq N^2$排序，分成$N^2$个平方。

```lean
import Mathlib.Combinatorics.Pigeonhole
import Mathlib.Algebra.Order.Archimedean.Real.Basic
import Mathlib.Data.Finset.Prod
import Mathlib.Tactic

theorem dirichlet_two (x y : ℝ) (N : ℕ) (hN : 0 < N) :
    ∃ q : ℕ, ∃ a b : ℤ, 0 < q ∧ q ≤ N ^ 2 ∧
      |q * x - a| < 1 / N ∧ |q * y - b| < 1 / N := by
  sorry
```
:::
