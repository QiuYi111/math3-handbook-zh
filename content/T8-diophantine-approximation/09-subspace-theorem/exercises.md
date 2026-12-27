---
title: 练习
---

::: exercise exr:dsub-one {level=1}
设$\alpha \neq 0$为实数，$\delta > 0$。证明只有有限多个整数$x \neq 0$满足$\lvert\alpha x\rvert < \lvert x\rvert^{-\delta}$。证明当$\alpha = \frac1{10}$时，它们不在$\mathbb{Q}$的真子空间$0$中。
:::

::: exercise exr:dsub-plane-y {level=1}
证明$u = (7, 0, 4)$满足$\lvert u\rvert\,\lvert L_1L_2L_3(u)\rvert < 1$对于形式@ex:dsub-three-forms成立。
:::

::: exercise exr:dsub-height-x2y {level=1}
求平面$x = 2y$在$\mathbb{Q}^3$中的高度，并求其整数点的一组基。
:::

::: exercise exr:dsub-subfield {level=1}
对于$L = x + y\sqrt2 + z\sqrt3$，写出平面$y = 0$上的范数形式，并求出@cor:dsub-norm-form的证明中针对它的$\gamma$、$e$和$f$。
:::

::: exercise exr:dsub-roth-back {level=2}
由@thm:dsub-subspace对$n = 2$推出 Roth 定理。
:::

::: exercise exr:dsub-independent {level=2}
取$n = 2$，$L_1 = L_2 = \sqrt2\,x_1 - x_2$。证明满足@eq:dsub-subspace且$\delta = 1$的解不在任何有限条直线上。
:::

::: exercise exr:dsub-algebraic {level=2}
设 $\xi = \sum_{k\geq1}10^{-k!}$。证明对于形式 $x_1$ 和 $\xi x_1 - x_2$，方程 @eq:dsub-subspace 在条件 $\delta = 1$ 下的解不包含于任何有限条直线之中。
:::

::: exercise exr:dsub-exceptional {level=2}
求@eq:dsub-subspace在形式$x$、$y$、$x - \sqrt2\,y + z$、$\delta = \frac12$下的解：证明除有限多个点外，这些解都位于平面$x = 0$和$y = 0$上。
:::

::: exercise exr:dsub-two-roots {level=2}
验证$q = 41$和$q = 10864$对$\alpha = (\sqrt2, \sqrt3)$和$\delta = \frac12$满足@eq:dsub-simultaneous。为什么推论不需要知道是否存在更多的$q$？
:::

::: exercise exr:dsub-product-two {level=2}
设 $n = 2$。由达到最小值的两个向量直接推导出 $\lambda_1(Q)\lambda_2(Q) \geq \lvert D\rvert/2$。求出 $\lambda_1(3)$ 和 $\lambda_2(3)$，用于 @fig:dsub-body 的主体部分。
:::

::: exercise exr:dsub-dual-body {level=2}
对于形式$x_1$、$\sqrt2\,x_1 - x_2$和$c = (1, -1)$，求它们的对偶形式以及@sec:dsub-parametric在$\Pi^\dagger$处的体。求$\mu_1(3)$和$\mu_2(3)$，并在$Q = 3$处检验@eq:dsub-dual-minima。
:::

::: exercise exr:dsub-cross-four {level=2}
设$S \subset \mathbb{Q}^4$由$(1, 0, 0, 1)$、$(0, 1, 0, 1)$和$(0, 0, 1, 1)$张成。计算它们的叉积和$H(S)$，并证明这三个向量是$S \cap \mathbb{Z}^4$的一组基。
:::

::: exercise exr:dsub-dichotomy-lines {level=2}
设$n = 2$，形式为$x_1$、$\sqrt2\,x_1 - x_2$、$c = (1, -1)$、$\delta = \frac12$。证明$S(Q)$是由$v_1$与$H(S(Q)) = \lvert v_1\rvert_2$确定的直线。求@prop:dsub-dichotomy中的$\eta$、$I$、$V(I)$和$\gamma$，并直接证明没有$Q > 4$满足$\lambda_1(Q) \leq Q^{-1/2}$。
:::

::: exercise exr:dsub-quadratic {level=2}
设$\alpha$为实代数数，次数至少为$3$，且$\delta > 0$。对于实二次数$\beta$，令$H(\beta)$为其原始最小多项式中最大的系数。证明：对所有但有限多个$\beta$，有$\lvert\alpha - \beta\rvert > H(\beta)^{-3-\delta}$。
:::

::: exercise exr:dsub-two-forms {level=3}
设$n = 2$。证明@cor:dsub-linear-form证明中使用的形式（除符号外）是$x_0$、$\alpha_1x_0 - x_1$、$\alpha_2x_0 - x_2$的对偶形式。利用@eq:dsub-dual-minima说明：一个系统的$\lambda_1(Q)$很小时，会使另一个系统的$\mu_1(Q)\mu_2(Q)$很小。
:::

::: exercise exr:dsub-lacunary {level=3}
使用@prop:dsub-repetitions证明$\xi = \sum_{k\geq0}2^{-2^k}$是超越数。
:::

::: exercise exr:dsub-two-places {level=4}
写出$K = \mathbb{Q}$、$S = \{\infty, \ell\}$（其中$\ell$为素数）情形下@thm:dsub-p-adic的证明提纲，并可取$n = 3$。指出第9.3节至第9.7节中哪些步骤会改变，以及如何改变。
:::

::: exercise exr:dsub-one-lean {level=2 lean=true}
证明 Lean 中 @exr:dsub-one 的 $n = 1$ 情况。

```lean
import Mathlib.Analysis.SpecialFunctions.Pow.Real

example (α δ : ℝ) (hα : α ≠ 0) (hδ : 0 < δ) :
    Set.Finite {x : ℤ | x ≠ 0 ∧ |α * x| < |(x : ℝ)| ^ (-δ)} := by
  sorry
```
:::
