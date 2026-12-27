---
title: 凸规划与Slater条件
---

对于凸规划，情形比@sec:kkt-theorem更清晰。KKT 条件是全局极小点的充分条件，既不需要约束规范，也不需要二阶条件。还有一种新的约束规范，它考察整个可行集而非单个点，使 KKT 条件成为必要条件。本节中问题@eq:kkt-problem是凸的：$f$和$g_i$是凸的，$h_j$是仿射的。

## 条件是充分的

::: theorem thm:kkt-sufficient (凸规划的 KKT 点是极小点)
设@eq:kkt-problem为一个凸规划问题，其目标函数$f$和约束函数$g_i$均可微。若$x^*$是KKT点，则$x^*$是全局最小值点。
:::

::: proof
设$(\lambda, \nu)$为乘子。由于$\lambda \ge 0$和$h_j$是仿射的，函数$\mathcal{L}(x) = \mathcal{L}(x, \lambda, \nu)$关于$x$是凸的，且$\nabla \mathcal{L}(x^*) = 0$。由@thm:cvxf-first-order可知，对所有$x$有$\mathcal{L}(x) \ge \mathcal{L}(x^*)$。对可行的$x$，
$$ f(x) \ge f(x) + \sum_i \lambda_i g_i(x) + \sum_j \nu_j h_j(x) = \mathcal{L}(x) \ge \mathcal{L}(x^*) = f(x^*) , $$
其中第一步用了$\lambda_i g_i(x) \le 0$和$h_j(x) = 0$，最后一步用了互补松弛性。
:::

::: lean thm:kkt-sufficient
:::

证明还说明了更多：$x^*$在$\mathbb{R}^n$上使$\mathcal{L}(\cdot, \lambda, \nu)$取到最小值，而不仅仅在$S$上。约束已按合适的价格并入目标函数。第四章据此构建对偶问题。

## Slater 条件

逆命题需要附加条件。在$g(x) = x^2 \le 0$的约束下最小化$f(x) = x$。这是一个凸规划，其可行集为$\{ 0 \}$，所以$x^* = 0$。但$\nabla g(0) = 0$，而$1 + \lambda \cdot 0 = 0$无解。可行集太单薄：没有点严格满足约束。

::: definition def:kkt-slater (Slater 条件)
若凸规划存在一个**Slater 点**，即存在一点$\bar x$，使得对所有$i$有$g_i(\bar x) < 0$，对所有$j$有$h_j(\bar x) = 0$，则称它满足**Slater 条件**。
:::

::: lean def:kkt-slater
:::

Slater 条件是整个问题的性质，也很容易检查：一个点就够了。对开篇的例题，$(0, 0)$是 Slater 点。对投资组合问题@eq:kkt-markowitz，不等式为$-w_i \le 0$，Slater 点是所有$w_i > 0$且平均收益为$r$的投资组合。当$r$严格介于$\mu_i$的最小值和最大值之间时，这样的点存在。

::: theorem thm:kkt-convex-slater (凸规划的KKT定理) {lean="none: Mathlib has no strong duality theorem for convex programs"}
设$f, g_1, \dots, g_m \colon \mathbb{R}^n \to \mathbb{R}$为凸函数，没有等式约束，满足 Slater 条件，且$p^*$有限。则存在$\lambda^* \ge 0$，使得
$$ \inf_{x \in \mathbb{R}^n} \Big( f(x) + \sum_{i=1}^m \lambda^*_i g_i(x) \Big) = p^* . $$ {#eq:kkt-slater-value}
若$x^*$是极小点，则对所有$i$有$\lambda^*_i g_i(x^*) = 0$，且$x^*$使$\mathcal{L}(\cdot, \lambda^*)$取到最小值。若此外$f$和$g_i$可微，则$x^*$是以$\lambda^*$为乘子的 KKT 点。
:::

::: proof
证明分四步。记$g(x) = (g_1(x), \dots, g_m(x))$，对向量逐分量记$u \le v$。

1. *凸集。* 令$\mathcal{G} = \{ (u, t) \in \mathbb{R}^m \times \mathbb{R} : g(x) \le u \text{ and } f(x) \le t \text{ for some } x \}$。该集合是凸的：若$x$对应$(u, t)$，$x'$对应$(u', t')$，则由$f$和$g_i$的凸性可知，$(1 - s) x + s x'$对应$(1 - s)(u, t) + s (u', t')$。集合$B = \{ (0, t) : t < p^* \}$也是凸的，且与$\mathcal{G}$不相交。$\mathcal{G}$中的点$(0, t)$若满足$t < p^*$，必来自某个可行点$x$，且$f(x) < p^*$。
2. *分离超平面。* 由@prop:cvxs-disjoint-separation，存在$(\lambda, \lambda_0) \ne 0$，使得对所有$s < p^*$和$(u, t) \in \mathcal{G}$有$\lambda_0 s \le \langle \lambda, u \rangle + \lambda_0 t$。集合$\mathcal{G}$中每个点的任意$u$更大、且$t$也更大的点，都在该集合中。因此$\lambda \ge 0$且$\lambda_0 \ge 0$，否则右边无下界。令$s \to p^*$，即得在$\mathcal{G}$上的$\langle \lambda, u \rangle + \lambda_0 t \ge \lambda_0 p^*$。
3. *超平面不竖直。* 若$\lambda_0 = 0$，则$\lambda \ne 0$，且在$\mathcal{G}$上有$\langle \lambda, u \rangle \ge 0$。Slater 点$\bar x$给出$(g(\bar x), f(\bar x)) \in \mathcal{G}$，又因$\lambda \ge 0$、$\lambda \ne 0$和$g(\bar x) < 0$，有$\langle \lambda, g(\bar x) \rangle < 0$。矛盾，故$\lambda_0 > 0$。
4. *乘数。* 代入 $\lambda^* = \lambda / \lambda_0 \ge 0$。对每个 $x$，点 $(g(x), f(x))$位于 $\mathcal{G}$内，因此 $f(x) + \langle \lambda^*, g(x) \rangle \ge p^*$。对于可行的 $x$，左边至多为 $f(x)$，且在 $S$上的 $f$的下确界是 $p^*$。这证明了 @eq:kkt-slater-value。对于一个极小化点 $x^*$，有 $p^* \le f(x^*) + \langle \lambda^*, g(x^*) \rangle \le f(x^*) = p^*$。所以 $\langle \lambda^*, g(x^*) \rangle = 0$，逐项得到 $\lambda^*_i g_i(x^*) = 0$，且 $x^*$达到下确界 @eq:kkt-slater-value。若函数可微，则在此无约束极小化点处应用费马法则于 $\mathcal{L}(\cdot, \lambda^*)$，可得 @eq:kkt-conditions的第一行。
:::

@fig:kkt-slater-separation画出了单变量时的证明。分离直线的斜率是$-\lambda^*$，Slater 条件保证这条线不竖直。还可以加入仿射等式约束$Ax = b$，此时$\mathcal{G}$在$\mathbb{R}^m \times \mathbb{R}^p \times \mathbb{R}$中，且 Slater 点要满足这些等式。第 3 步还需要$A$的各行线性无关。细节见 S. Boyd 和 L. Vandenberghe 的[@boyd2004第 5.3.2 节]。

::: figure fig:kkt-slater-separation {fig=c4-kkt-slater-separation width=0.75}
问题“最小化$x^2 + 1$，约束为$(x - 2)(x - 4) \le 0$”，在$x^* = 2$处有$p^* = 5$。曲线是满足$0 \le x \le 3$的点对$(g(x), f(x))$的集合，阴影集合$\mathcal{G}$在它的右上方。过$(0, 5)$的直线$t = 5 - 2u$支撑$\mathcal{G}$，其斜率给出$\lambda^* = 2$。
:::

与@thm:kkt-licq比较。那里乘子来自在$x^*$处的局部线性化；这里乘子来自全局分离，即使函数不可微也存在。该定理是本书里程碑的前一半。第四章把@eq:kkt-slater-value解释为强对偶性：关于所有$\lambda \ge 0$的最佳下界$\inf_x \mathcal{L}(x, \lambda)$等于$p^*$。

还有一个推论：乘子属于问题本身，而不属于某一个极小点。

::: proposition prop:kkt-multipliers-independent (乘子与极小点的选择无关)
设@eq:kkt-problem为函数可微的凸规划。若$(\lambda^*, \nu^*)$是某个 KKT 点$x^*$的乘子，则它们也是每个极小点的乘子。
:::

::: proof
由@thm:kkt-sufficient的证明，$x^*$在$\mathbb{R}^n$上使$\mathcal{L}(\cdot) = \mathcal{L}(\cdot, \lambda^*, \nu^*)$最小，最小值为$\mathcal{L}(x^*) = f(x^*) = p^*$。设$x^{**}$是另一个极小点。则$p^* \le \mathcal{L}(x^{**}) = p^* + \sum_i \lambda^*_i g_i(x^{**}) \le p^*$，所以每个$\lambda^*_i g_i(x^{**}) = 0$都为零，且$x^{**}$也使$\mathcal{L}$最小。由 Fermat 法则得$\nabla \mathcal{L}(x^{**}) = 0$。
:::

::: lean prop:kkt-multipliers-independent
:::

::: check chk:kkt-convex
对“最小化$x^2 + 1$，约束为$(x - 2)(x - 4) \le 0$”，求一个 Slater 点，并求$x^* = 2$处的乘子。验证$x^2 + 1 + 2 (x - 2)(x - 4)$在$\mathbb{R}$上的最小值为$5$。
:::
