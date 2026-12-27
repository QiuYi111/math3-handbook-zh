---
title: 练习
---

::: exercise exr:fgrp-star-shaped {level=1}
一个集合$A \subseteq \mathbb{R}^n$关于$a \in A$是星形的，当且仅当从$a$到$A$中任意一点的线段都包含在$A$内。证明$A$是单连通的。写出从点$a$处的闭合路径到常数路径的路径同伦。然后通过@thm:fgrp-basepoint处理另一点$x_0$处的闭合路径。
:::

::: exercise exr:fgrp-power-degree {level=1}
设$n \ge 1$。证明$\omega_n \simeq_p \omega_1 \cdot \omega_1 \cdots \omega_1$，其中有$n$个因子，从而$[\omega_1]^n = [\omega_n]$。在复数记号下，设$g \colon S^1 \to S^1$为$g(z) = z^n$，其中$n \in \mathbb{Z}$。证明$g \circ \omega_1 = \omega_n$，并且$g_*$是将$n$乘以$\pi_1(S^1, (1, 0)) \cong \mathbb{Z}$的映射。对哪些$n$，$g_*$是同构？
:::

::: exercise exr:fgrp-torus-meridian {level=1}
设$a$为@ex:fgrp-torus-loops的经线。对哪些整数$m$和$n$，回路$(\omega_m, \omega_n)$与$a$路径同伦？证明回路$s \mapsto (\omega_1(s), \omega_1(2s(1 - s)))$与$a$路径同伦，先走$a \cdot b$再走$\bar{b}$的回路也同伦。
:::

::: exercise exr:fgrp-punctured-plane {level=1}
计算椭圆$\gamma(s) = (3 \cos 2\pi s, \sin 2\pi s)$绕$0$的度，以及回路$\gamma - (5, 0)$绕$0$的度。证明：以$(1, 0)$为基点的两条回路在$\mathbb{R}^2 \setminus \{ 0 \}$中路径同伦，当且仅当它们绕$0$的度相同。
:::

::: exercise exr:fgrp-lean-circle {level=1 lean=true}
在Lean中证明圆的【基本群】是$\mathbb{Z}$。在Mathlib中，圆是`AddCircle (1 : ℝ)`，即直线模$1$，以`x`为基点的基本群是`FundamentalGroup (AddCircle (1 : ℝ)) x`。这是一个乘法群，所以$\mathbb{Z}$写成`Multiplicative ℤ`。

```lean
import Mathlib.Topology.Covering.FundamentalGroupCircle

example (x : AddCircle (1 : ℝ)) :
    Nonempty (FundamentalGroup (AddCircle (1 : ℝ)) x ≃* Multiplicative ℤ) := by
  sorry
```
:::

::: exercise exr:fgrp-basepoint-iso {level=2}
设$h$是从$x_0$到$x_1$的一条路径，设$k$是从$x_1$到$x_2$的一条路径。证明$\beta_{h \cdot k} = \beta_k \circ \beta_h$，且当$h$是具有$[h] = 1$的环路时，$\beta_h$是恒等变换。由此再次推得$\beta_h$是同构，其逆为$\beta_{\bar{h}}$。写出每一步所使用的路径同伦。
:::

::: exercise exr:fgrp-product-group {level=2}
写出@prop:fgrp-product的证明及所有道路同伦。然后计算$n$维环面$(S^1)^n$、$S^1 \times S^2$、$S^1 \times D^2$和圆柱面$S^1 \times I$的$\pi_1$。这些空间中哪些是单连通的？
:::

::: exercise exr:fgrp-abelian-basepoint {level=2}
设$X$是路径连通的。证明$\pi_1(X, x_0)$是阿贝尔群，当且仅当对任意两条从$x_0$到$x_1$的路径$h$和$h'$，对每个点$x_1$，都有$\beta_h = \beta_{h'}$。
:::

::: exercise exr:fgrp-topological-group {level=2}
设$G$是一个拓扑群（@def:spq-topological-group），单位元为$e$。对以$e$为基点的回路$f$和$g$，令$(f \ast g)(s) = f(s) g(s)$，这是$G$中的乘积。证明$f \cdot g \simeq_p f \ast g \simeq_p g \cdot f$。把$f \cdot g$写成$(f \cdot c_e) \ast (c_e \cdot g)$。由此得出$\pi_1(G, e)$是交换群，并在$S^1 \subseteq \mathbb{C}$和环面的情形下验证。
:::

::: exercise exr:fgrp-simply-connected-paths {level=2}
证明：路径连通空间$X$是单连通的，当且仅当$X$中端点相同的任意两条路径都路径同伦。
:::

::: exercise exr:fgrp-mobius-boundary {level=2}
设$M$为@ex:htpy-mobius中的莫比乌斯带。它的核心圆是$C$，边界$E$是两条边$y = \pm 1$的像。证明$E$是一个圆，并且沿$E$走一圈的回路在$M$中同伦于沿$C$走两圈的回路。由此推出：包含映射$E \to M$在$\mathbb{Z}$上诱导乘以$2$，并且$M$不能收缩到$E$上。
:::

::: exercise exr:fgrp-compute-polygons {level=2 compute=true}
用Go包`winding`中的函数`Steps`、`Crossings`和`Signs`处理这些多边形回路。第一个是依次以$(-0.8, -1.1)$、$(-0.8, 0.9)$、$(1.2, 0.9)$、$(1.2, -1.1)$为顶点的正方形。接着取@ex:fgrp-pentagram中的五角星，以及旋转到使一个顶点位于$(1, 0)$的同一个五角星。然后取$\omega_3$中$12$个顶点的多边形和$\omega_{-2}$中$9$个顶点的多边形。最后一个是依次以$(2, -1)$、$(2, 1)$、$(3, 1)$、$(3, -1)$为顶点的正方形。给出它们的度、角度和以及向上、向下的交叉次数。然后解释为什么$\omega_n$中$m$个顶点的多边形只在$m > 2|n|$时度数为$n$。
:::

::: exercise exr:fgrp-homotopy-lifting {level=3}
用不需要网格的公式，给出@prop:fgrp-homotopy-lifting存在性的第二种证明。选取$\delta > 0$，使得当$|z - z'| < \delta$时$|F(z) - F(z')| < 2$，并选取整数$N > \sqrt{2} / \delta$。对$z \in I \times I$，令$z_k = (k/N) z$。设
$$ \tilde{F}(z) = \tilde{x}_0 + \frac{1}{2\pi} \sum_{k=0}^{N-1} \sigma(F(z_k), F(z_{k+1})) , $$
带有@eq:fgrp-step的有向角$\sigma$。证明$\tilde{F}$是连续的，并且$p \circ \tilde{F} = F$。
:::

::: exercise exr:fgrp-borsuk-ulam {level=3}
1. 一个映射$h \colon S^1 \to S^1$是偶映射，当$h(-z) = h(z)$对所有$z$成立时。仿照@lem:fgrp-odd-degree的证明，说明偶映射具有偶数的度。给出一个度为$2$的偶映射。
2. 检查@thm:fgrp-borsuk-ulam-two证明中的一步。证明投影$(x_1, x_2, x_3) \mapsto (x_1, x_2)$将闭上半球面同胚地映射到$D^2$，并由此推得证明中的限制$h$的度为$0$。
3. 由此推得：若$S^2$是三个闭集$F_1$、$F_2$、$F_3$的并集，则其中必有一个集合包含一对对径点。使用映射$x \mapsto (d(x, F_1), d(x, F_2))$。
:::

::: exercise exr:fgrp-sphere {level=3}
证明@prop:fgrp-sphere。首先证明：当$n \ge 1$时，$S^n$是路径连通的。然后执行命题陈述之后的方案。证明中心投影$x \mapsto x / (x \cdot v)$将开半球面$\{ x : x \cdot v > 0 \}$同胚地映射到平面$\{ y : y \cdot v = 1 \}$，并把大圆的弧映射为线段。证明：当$n \ge 2$时，有限个大圆的并集不能覆盖$S^n$。
:::

::: exercise exr:fgrp-no-fixed-point {level=3}
设$g \colon S^1 \to S^1$是一个没有不动点的映射。证明$g$同伦于对径映射$z \mapsto -z$，且该同伦将$g(z)$沿从$g(z)$到$-z$且避开$z$的弧移动。由此推得$\deg g = 1$。再证明：度数不等于$1$的映射$S^1 \to S^1$必有不动点。
:::

::: exercise exr:fgrp-poincare {level=4 source=poincare1895}
在《Analysis situs》第12节中，庞加莱考察了一个流形上各点的若干多值函数的取值。当点绕一条闭曲线一周回到原处时，这些值会被置换或改变，而这些变化构成一个群。用本章的语言描述$X = \mathbb{C} \setminus \{ 0 \}$的情形。从值$0$出发，沿$1$处的环路$\gamma$延拓$\log z$，并证明它回到时取值为$2\pi i \deg \gamma$。用同样的方法延拓$\sqrt{z}$，并证明它回到时乘以$(-1)^{\deg \gamma}$。由此从$\pi_1(X, 1)$得到两个满同态，分别映到$\mathbb{Z}$和$\{ \pm 1 \}$，并解释为什么这样的变化群总是$\pi_1$的商群。
:::

::: exercise exr:fgrp-borsuk-antipodes {level=4 source=borsuk1933}
博苏克于1933年证明：若$S^n$是$n + 1$个闭集的并集，则其中一个集合包含一对对径点。@exr:fgrp-borsuk-ulam的第3部分证明的是$n = 2$的情形。证明$n + 1$是$n = 2$的最佳可能值：将中心在$0$的正四面体的四个面从中心投影到$S^2$上。证明这四个闭集都不包含一对对径点。然后证明：每个满足$f(-x) = -f(x)$的映射$S^2 \to \mathbb{R}^2$都有一个零点。
:::
