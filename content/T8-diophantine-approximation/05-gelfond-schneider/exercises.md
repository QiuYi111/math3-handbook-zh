---
title: 练习
---

::: exercise exr:dgsc-i-to-i {level=1}
证明$i^i$的所有值都是实数，并且都是超越数。
:::

::: exercise exr:dgsc-house-sum {level=1}
求出$\sqrt2 + \sqrt3$和$(1 + \sqrt2) - \sqrt2$的“house”。然后证明数域中的元素满足$\operatorname{house}(x + y) \geq \operatorname{house}(x) - \operatorname{house}(y)$。
:::

::: exercise exr:dgsc-siegel-sharp {level=1}
设$A \geq 2$。证明$Ax_1 - (A-1)x_2 = 0$的每个非零整数解都满足$\lvert x\rvert_\infty \geq A$。将这一结果与@lem:dgsc-siegel比较。
:::

::: exercise exr:dgsc-tower {level=1}
计算 $\bigl(\sqrt2^{\sqrt2}\bigr)^{\sqrt2}$。这是否与 @thm:dgsc-main矛盾？
:::

::: exercise exr:dgsc-log-elementary {level=2}
不用本章的定理证明$\log3/\log2$是无理数。对于哪些整数$a, b \geq 2$，$\log a/\log b$是有理数？
:::

::: exercise exr:dgsc-two-logarithms {level=2}
设$e^{\lambda_1}$和$e^{\lambda_2}$是代数数，且$\lambda_1$和$\lambda_2$在$\mathbb{Q}$上线性无关。由@thm:dgsc-main推出它们在$\overline{\mathbb{Q}}$上也线性无关。证明这一命题能推出@thm:dgsc-main。
:::

::: exercise exr:dgsc-integer-triangle {level=2}
设一个边长均为整数的三角形有一个角$\theta$，且该角是$\pi$的有理倍。证明该角为$60$、$90$或$120$度。
:::

::: exercise exr:dgsc-three-terms {level=2}
求$3^x - 2 \cdot 2^x + 1$的所有实零点。然后证明$x + 1 - 2^x$恰好有两个实零点。
:::

::: exercise exr:dgsc-siegel-minkowski {level=2}
设矩阵$(a_{ij})$的秩为$M$，出自@lem:dgsc-siegel；设$D$是大小为$M \times M$、绝对值最大的子式。由@prop:geon-linear-forms推出存在解$x \neq 0$，满足$\lvert x\rvert_\infty \leq (N - M)\lvert D\rvert^{1/(N-M)}$。
:::

::: exercise exr:dgsc-gaussian {level=2}
设$M < N$，设$A \geq 1$为整数，且设$a_{ij} \in \mathbb{Z}[i]$满足$\lvert a_{ij}\rvert \leq A$。证明$M$个方程有解$x \in \mathbb{Z}[i]^N$、$x \neq 0$，且满足$\lvert x_j\rvert \leq \sqrt2(2NA)^{M/(N-M)}$。
:::

::: exercise exr:dgsc-ramanujan {level=2}
计算得$e^{\pi\sqrt{163}} = 262537412640768743.99999999999925\ldots$。证明这个数是超越数。为什么它与最近整数的距离不能证明这一点？
:::

::: exercise exr:dgsc-beta-rational {level=2}
设$\alpha = 2$和$\beta = \frac12$，因此$\gamma = \sqrt2$是代数数。找出@prop:dgsc-real-case的证明和@thm:dgsc-main的证明中第一个错误的步骤。
:::

::: exercise exr:dgsc-rational-power {level=2}
给出满足$u^v = 3$的无理实数$u > 0$和$v$。不用@thm:dgsc-main证明这个等式成立。两个数$u$和$v$可以都是代数数吗？
:::

::: exercise exr:dgsc-integer-power {level=2}
求所有实数$t$，使得$2^t$是整数。其中哪些是有理数，哪些是代数无理数，哪些是超越数？
:::

::: exercise exr:dgsc-derivatives {level=3}
设$L = nK$，$f_1, \dots, f_L$为整函数，且设$\xi_1, \dots, \xi_n \in \mathbb{C}$。考虑由数$f_\nu^{(k)}(\xi_\mu)$构成的行列式$\Delta$，行指标为$\nu \leq L$，列指标为$(\mu, k)$，其中$\mu \leq n$且$0 \leq k < K$。

1. 证明$\Psi(z) = \det\bigl(z^kf_\nu^{(k)}(z\xi_\mu)\bigr)$在$0$处至少有$L(L-1)/2$阶零点，或恒为零。
2. 证明对于函数@eq:dgsc-functions和不同的实数点$\xi_\mu$，有$\Delta \neq 0$。
3. 对于哪些$T_0$，可以把$\log\alpha$的幂从各列中提出，使剩下的部分在@sec:dgsc-real的点处取代数值？
:::

::: exercise exr:dgsc-six-proof {level=3}
证明@thm:dgsc-six。假设六个数都在一个数域$K$中。使用$F(z) = \sum_{0 \leq a, b < q}p_{ab}e^{(ax_1 + bx_2)z}$和点$k_1y_1 + k_2y_2 + k_3y_3$。
:::

::: exercise exr:dgsc-lower-bound {level=4 source=laurent1994}
设$\beta$是次数为$d$的实无理代数数。设它在$\mathbb{Z}$上的本原最小多项式的系数绝对值都不超过$H$，其中$H \geq 3$。证明
$$ \Bigl\lvert\beta - \frac{\log2}{\log3}\Bigr\rvert \geq \exp\bigl(-C(\log H)^4\bigr) $$
其中常数$C$只依赖于$d$。（已知界$H^{-C}$，且它更强[@baker1975b，第3章]。）
:::

::: exercise exr:dgsc-lean {level=2 lean=true}
在Lean中证明$n \geq 2$个未知数的单个方程的西格尔引理。可以使用Mathlib中关于矩阵的引理。范数等于各坐标绝对值中最大的一个。

```lean
import Mathlib.NumberTheory.SiegelsLemma

open Matrix

example {n : ℕ} (hn : 2 ≤ n) (a : Fin n → ℤ) :
    ∃ x : Fin n → ℤ, x ≠ 0 ∧ ∑ j, a j * x j = 0 ∧
      ‖x‖ ≤ (n * max 1 ‖a‖) ^ ((1 : ℝ) / (n - 1)) := by
  sorry
```
:::
