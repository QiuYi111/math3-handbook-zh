---
title: 函数的格
---

函数代数在求和与乘积下是封闭的。它在两个函数的最大值和最小值下也是封闭的。原因在于$|t|$是多项式的均匀极限，而N1正是通过不借助魏尔斯特拉斯定理构造了这些多项式。

## 函数的绝对值

N1 通过@eq:fs-sqrt-iteration定义多项式$p_n$：$p_0 = 0$和$p_{n+1}(t) = p_n(t) + \frac12\big(t - p_n(t)^2\big)$。在$[0, 1]$上，它们随$n$增大而递增，并趋于$\sqrt t$。由 Dini 定理（@prop:fs-dini），收敛是一致的。@exr:fs-sqrt-bound给出这一界
$$ 0 \le \sqrt t - p_n(t) \le \frac{2}{n + 1} \qquad (0 \le t \le 1) . $$ {#eq:sw-sqrt-bound}
每一项$p_n$都没有常数项。这适用于$p_0 = 0$，若$p_n(0) = 0$则$p_{n+1}(0) = 0 + \frac12 (0 - 0) = 0$。@fig:sw-square-root显示了错误。

::: figure fig:sw-square-root {fig=n3-sw-square-root width=0.85}
$\sqrt t - p_n(t)$的误差在$[0, 1]$上针对$n = 1$，$2$，$4$，$8$和$16$，以$\sqrt t$为横坐标绘制，使靠近$t = 0$的点分散开来。最大的误差是$0.5$，$0.2590$，$0.1336$，$0.0681$和$0.0344$。对于$n \ge 2$，这些误差出现在向$0$移动的点上，随着$n$的增大而出现。虚线是$2/(n + 1)$的界限，即@eq:sw-sqrt-bound的边界。
:::

::: proposition prop:sw-square-root (一个代数的闭包包含绝对值)
设$A$是$C(K)$的一个子代数。若$f \in \overline A$，则$|f| \in \overline A$。
:::

::: proof
首先用 $f \in A$ 与 $M = \lVert f \rVert_\infty > 0$。写出 $p_n(t) = \sum_{k=1}^{m} a_k t^k$，不含常数项。然后
$$ g_n = M p_n\Big( \frac{f^2}{M^2} \Big) = \sum_{k=1}^{m} \frac{a_k}{M^{2k - 1}} f^{2k} $$
在于 $A$。在每一个 $x \in K$中，数 $t = f(x)^2 / M^2$位于 $[0, 1]$，且 $|f(x)| = M \sqrt t$。由 @eq:sw-sqrt-bound可知，
$$ 0 \le |f(x)| - g_n(x) = M \big( \sqrt t - p_n(t) \big) \le \frac{2M}{n + 1} . $$
所以$g_n \to |f|$一致地成立，且$|f| \in \overline A$。对于$f = 0$，该结论成立因为$0 \in A$。

现在令 $f \in \overline A$。由 @prop:sw-closure-algebra可知，$\overline A$是一个代数，将第一部分应用于 $\overline A$得 $|f| \in \overline{\overline A} = \overline A$。
:::

::: lean prop:sw-square-root
:::

证明给出了一个算法。

::: algorithm alg:sw-square-root (平方根的迭代方法)
步骤数 $n$ 和点数 $t_1, \dots, t_m$ 在 $[0, 1]$ 中。输出：值 $p_n(t_i)$ 和最大误差 $\max_i \big(\sqrt{t_i} - p_n(t_i)\big)$。

1. 为每个$i$设定$p(t_i) = 0$。
2. 重复 $n$ 次：将每个 $p(t_i)$ 替换为 $p(t_i) + \frac12\big(t_i - p(t_i)^2\big)$。
3. 返回值以及最大的误差 $\sqrt{t_i} - p(t_i)$。
:::

```go file=examples/N3/approx/approx.go region=sqrt
for k := 0; k < n; k++ {
    for i, t := range ts {
        p[i] += (t - p[i]*p[i]) / 2 // p(k+1) = p(k) + (t - p(k)^2)/2
    }
}
worst := 0.0
for i, t := range ts {
    worst = math.Max(worst, math.Sqrt(t)-p[i]) // the error is >= 0
}
```

在网格$t_i = i/100000$上，$n = 1$、$2$、$4$、$8$、$16$、$32$和$64$的最大误差分别为$0.5$、$0.25903$、$0.13357$、$0.06808$、$0.03441$、$0.01730$和$0.00868$。每当$n$加倍，误差就减半，因此误差接近$0.55/n$，约为界限$2/(n + 1)$的四分之一。收敛速度较慢，但证明只需保证其一致成立。

## 最大值与最小值

对于实数 $a$ 和 $b$，
$$ \max(a, b) = \frac{a + b + |a - b|}{2} , \qquad \min(a, b) = \frac{a + b - |a - b|}{2} . $$ {#eq:sw-max-min}
在每一点上对两个函数 $f$ 和 $g$ 应用此方法。函数 $\max(f, g)$ 和 $\min(f, g)$ 是 $f$、$g$ 和 $|f - g|$ 的线性组合，如 @fig:sw-lattice-max 所示。

::: figure fig:sw-lattice-max {fig=n3-sw-lattice-max width=0.85}
两个函数$f$和$g$在$[0, 1]$上的图像（细线）及其最大值$\max(f, g) = \frac12 (f + g + |f - g|)$（粗线）。当$f \ge g$时，最大值等于$f$；其余地方等于$g$。图像相交处有拐角，所以即使$f$和$g$是多项式，这个最大值也不是多项式。
:::

::: definition def:sw-lattice (函数格)
一个集合$L \subseteq C(K)$是**函数格**，当且仅当$\max(f, g) \in L$和$\min(f, g) \in L$对所有$f, g \in L$成立。
:::

::: lean def:sw-lattice
:::

由归纳法可知，一个格包含其任意有限元素族的最大元和最小元。由@prop:sw-square-root和@eq:sw-max-min可知，$C(K)$的子代数的闭包是一个格。$[0, 1]$上的多项式不构成一个格，但它们的闭包构成一个格。

## 定理的格形式

::: theorem thm:sw-lattice (Stone-Weierstrass 定理的格形式)
设$K$是至少含两个点的紧度量空间，$L \subseteq C(K)$是一个函数格。假设对$K$中的任意$x \ne y$和任意$a, b \in \mathbb{R}$，都存在某个$h \in L$满足$h(x) = a$和$h(y) = b$。则$L$在$C(K)$中稠密。
:::

::: proof
设$f \in C(K)$，$\varepsilon > 0$。我们分两步构造$g \in L$，使得$\lVert f - g \rVert_\infty < \varepsilon$。第一步构造位于$f - \varepsilon$上方的函数，第二步把它们压到$f + \varepsilon$下方。

固定$x \in K$。对每个$y \in K$，选取$h_y \in L$，使$h_y(x) = f(x)$和$h_y(y) = f(y)$成立。当$y = x$时，取$K$中的另一个点$z$，并要求$h_x(x) = f(x)$和$h_x(z) = f(z)$。该集合
$$ U_y = \{ t \in K : h_y(t) > f(t) - \varepsilon \} $$
是开集，因为$h_y - f$连续，且包含$y$。集合$U_y$覆盖紧空间$K$，所以其中有限多个$U_{y_1}, \dots, U_{y_m}$就能覆盖它（@fig:sw-proof-cover）。令$g_x = \max(h_{y_1}, \dots, h_{y_m})$。则$g_x \in L$，$g_x(x) = f(x)$，且对所有$t \in K$有$g_x(t) > f(t) - \varepsilon$，因为$t$落在某个$U_{y_j}$中。

集合
$$ V_x = \{ t \in K : g_x(t) < f(t) + \varepsilon \} $$
是开集，且包含$x$。这样的集合中有限多个$V_{x_1}, \dots, V_{x_k}$覆盖$K$。令$g = \min(g_{x_1}, \dots, g_{x_k})$。则$g \in L$。每个$g_{x_i}$都大于$f - \varepsilon$，所以$g > f - \varepsilon$。每个$t$都落在某个$V_{x_i}$中，所以$g(t) \le g_{x_i}(t) < f(t) + \varepsilon$。因此对所有$t$有$|f(t) - g(t)| < \varepsilon$。连续函数$|f - g|$在$K$上取得最大值（@thm:mcont-extreme-value），所以$\lVert f - g \rVert_\infty < \varepsilon$。
:::

::: lean thm:sw-lattice
:::

::: figure fig:sw-proof-cover {fig=n3-sw-proof-cover width=0.85}
在$K = [0, 1]$上证明@thm:sw-lattice的第一步，固定一个点$x$。每个$h_{y_j}$都在$x$和$y_j$处与$f$取值相同。横轴下方用与各条线同色的横条标出开集$U_{y_j}$，即$h_{y_j} > f - \varepsilon$成立的地方；$f - \varepsilon$和$f + \varepsilon$之间的带状区域涂了阴影。这三个集合覆盖$[0, 1]$，三个函数的最大值位于$f - \varepsilon$上方。
:::

::: check chk:sw-lattices
1. 计算$t = \frac14$处的$p_3$和误差$\sqrt t - p_3(t)$。
2. 把$\max(f, g, h)$写成两个函数的最大值两次。证明$\min(f, g) = -\max(-f, -g)$。
3. $C[0, 1]$中递增函数的集合是否构成格？它是否满足@thm:sw-lattice的条件？
:::
