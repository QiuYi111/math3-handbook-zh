---
title: 凸共轭
---

凸函数是位于其下方的所有仿射函数的上确界。共轭函数记录了这些仿射函数：对于每一个斜率$y$，它给出斜率为$y$且位于图形下方的最高直线。第4章的拉格朗日对偶与第10章的近端方法均基于此。

## 定义与初等例子

::: definition def:cvxf-conjugate (凸共轭)
设$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$是恰当函数。它的**凸共轭**是
$$ f^*(y) = \sup_{x \in \operatorname{dom} f} \big( \langle y, x \rangle - f(x) \big) , \qquad y \in \mathbb{R}^n . $$ {#eq:cvxf-conjugate}
:::

::: lean def:cvxf-conjugate
:::

仿射函数$x \mapsto \langle y, x \rangle - c$位于$f$下方，当且仅当$c \ge \langle y, x \rangle - f(x)$对所有$x$成立，即当$c \ge f^*(y)$成立。因此$-f^*(y)$是斜率为$y$、位于$f$图像下方的直线中最大的截距，如@fig:cvxf-conjugate(a)所示：对每个$x$，函数$y \mapsto \langle y, x \rangle - f(x)$是仿射的，所以$f^*$是仿射函数的上确界；由@prop:cvxf-supremum可知它是凸的，即使$f$不是凸函数。它的上图是若干闭半空间的交集，因此是闭集。

::: figure fig:cvxf-conjugate {fig=c4-cvxf-conjugate width=0.95}
(a)函数$e^x$以及在$x = \log 2$处与之相切的斜率为$2$的直线。该直线与纵轴交于$2 - 2 \log 2 \approx 0.614$，所以$f^*(2) = 2 \log 2 - 2 \approx -0.614$。(b)双井函数$(x^2 - 1)^2$及其双共轭，即位于其下方的最大凸函数：在$[-1, 1]$上等于$0$，在井外等于原函数。
:::

对于在$\mathbb{R}^n$上可微的凸函数$f$，其共轭是微积分中的一个计算：@eq:cvxf-conjugate中的上确界在$\nabla f(x) = y$处取得，若存在这样的$x$，则由@prop:cvxf-minimizers得出。

1. $f(x) = \frac12 \lVert x \rVert^2$。上确界在$x = y$处取得，且$f^*(y) = \frac12 \lVert y \rVert^2$。这是唯一等于自身共轭的函数（@exr:cvxf-self-conjugate）。
2. 设$f(x) = \frac12 x^{\mathsf T} A x$，其中$A$是对称正定矩阵。上确界在$x = A^{-1} y$处取得，且为$f^*(y) = \frac12 y^{\mathsf T} A^{-1} y$。
3. 设$f(x) = e^x$在$\mathbb{R}$上。对$y > 0$，上确界在$x = \log y$处取得，且$f^*(y) = y \log y - y$。对$y = 0$，它是$\sup_x (-e^x) = 0$；对$y < 0$，它是$+\infty$，因为$yx - e^x \to \infty$当$x \to -\infty$时成立。
4. 非空集合$C$的指示函数$\iota_C$的共轭是$\iota_C^*(y) = \sup_{x \in C} \langle y, x \rangle$，即@sec:cvxf-operations中$C$的支撑函数。
5. 范数$\lVert \cdot \rVert$的共轭是$\iota_B$，即对偶范数$\lVert y \rVert_* = \sup_{\lVert x \rVert \le 1} \langle y, x \rangle$的单位球$B = \{ y : \lVert y \rVert_* \le 1 \}$的指示函数。对欧几里得范数，对偶范数是同一个范数；1-范数的对偶是最大范数（@exr:cvxf-norm-conjugate）。
6. @def:cvxf-log-sum-exp的函数$\operatorname{lse}$在单纯形$\Delta_n$上的共轭为$\sum_i y_i \log y_i$，其中$0 \log 0 = 0$；在单纯形外为$+\infty$。这是概率向量$y$的熵的负值。

定义直接给出了**Fenchel–Young 不等式**：对所有$x$和$y$，
$$ f(x) + f^*(y) \ge \langle x, y \rangle . $$ {#eq:cvxf-fenchel-young}
对$f(x) = \frac12 x^2$它就是$\frac12 x^2 + \frac12 y^2 \ge xy$。对$f(x) = \lvert x \rvert^p / p$（其中$p > 1$），其共轭是$\lvert y \rvert^q / q$（其中$\frac1p + \frac1q = 1$），而@eq:cvxf-fenchel-young就是杨不等式：$xy \le \frac{x^p}{p} + \frac{y^q}{q}$对所有$x, y \ge 0$成立，这是赫尔德不等式证明中的一步。

::: proposition prop:cvxf-fenchel-young-equality (Fenchel-Young 不等式中的等号成立条件)
设$f$为凸且恰当，且设$x \in \operatorname{dom} f$。则$f(x) + f^*(y) = \langle x, y \rangle$当且仅当$y \in \partial f(x)$。
:::

::: proof
这个等式表示：对所有$z$，$\langle y, x \rangle - f(x) \ge \langle y, z \rangle - f(z)$都成立。也就是说，对所有$z$，$f(z) \ge f(x) + \langle y, z - x \rangle$都成立。这就是@eq:cvxf-subgradient。
:::

::: lean prop:cvxf-fenchel-young-equality
:::

## 双共轭

$f^*$ 的共轭是 *双共轭* $f^{**}$。由 @eq:cvxf-fenchel-young、$\langle x, y \rangle - f^*(y) \le f(x)$ 可知，对所有 $y$ 都成立，因此有 $f^{**} \le f$。当某个仿射函数位于 $f$ 之下时，函数 $f^{**}$ 是所有此类函数的上确界。对于 @fig:cvxf-conjugate（b）的双阱情形，它是位于 $f$ 之下的凸包络，即最大的凸函数。在 $[-1, 1]$ 处，阱位于 $0$ 之上，水平线 $0$ 是该处的最佳仿射下界。当一个函数的上图是闭集时，称该函数为 *闭函数*。Fenchel 和 Moreau 定理指出，凸性与闭性正是 $f^{**} = f$ 所需的条件。

::: theorem thm:cvxf-biconjugate (Fenchel–Moreau 定理) {lean="none: Mathlib writes a closed convex function as a supremum of affine maps only when its domain is closed, so the general form needs more work"}
设$f$为恰当的、凸的、闭的函数。则$f^{**} = f$。
:::

::: proof
我们知道$f^{**} \le f$。假设对某个$x_0$有$f^{**}(x_0) < f(x_0)$，并取一个数$r$满足$f^{**}(x_0) < r < f(x_0)$。点$(x_0, r)$不在闭凸集$\operatorname{epi} f$中。由$\mathbb{R}^{n+1}$中的@thm:cvxs-separation可知，存在$(a, \alpha)$和一个数$\beta$，使得
$$ \langle a, x \rangle + \alpha s \le \beta < \langle a, x_0 \rangle + \alpha r \qquad \text{for all } (x, s) \in \operatorname{epi} f . $$
当$s$增大时，左边始终不超过$\beta$，所以$\alpha \le 0$。

若$\alpha < 0$，则除以$-\alpha$，并令$y = -a / \alpha$。于是对所有$(x, s) \in \operatorname{epi} f$有$\langle y, x \rangle - s \le \beta / (-\alpha) < \langle y, x_0 \rangle - r$。取$s = f(x)$可得$f^*(y) < \langle y, x_0 \rangle - r$，所以$f^{**}(x_0) \ge \langle y, x_0 \rangle - f^*(y) > r$。这与$r$的选择矛盾。

若$\alpha = 0$，则对所有$x \in \operatorname{dom} f$有$\langle a, x \rangle \le \beta < \langle a, x_0 \rangle$，所以$x_0 \notin \operatorname{dom} f$。由于$f^*$是恰当的，取$y_0$使得$f^*(y_0) < \infty$。对$t > 0$，斜率$y_0 + t a$给出
$$ f^*(y_0 + ta) = \sup_{x} \big( \langle y_0, x \rangle - f(x) + t \langle a, x \rangle \big) \le f^*(y_0) + t \sup_{x \in \operatorname{dom} f} \langle a, x \rangle . $$
所以$f^{**}(x_0) \ge \langle y_0 + ta, x_0 \rangle - f^*(y_0) - t \sup_{x \in \operatorname{dom} f} \langle a, x \rangle$。$t$的系数至少为$\langle a, x_0 \rangle - \beta > 0$，因此$f^{**}(x_0) = +\infty$。又与$f^{**}(x_0) \ge r$矛盾。

我们用到了$f^*$是恰当的。由于$f$是恰当的，所以$f^* > -\infty$。为找$y_0$满足$f^*(y_0) < \infty$，对点$x_1 \in \operatorname{dom} f$和$r < f(x_1)$，将$(x_1, r)$与$\operatorname{epi} f$分离。这里$\alpha = 0$不可能，因为$x_1 \in \operatorname{dom} f$；而在第一种情形下，存在$y$满足$f^*(y) < \infty$。
:::

由@prop:cvxf-fenchel-young-equality及定理，对恰当的、凸的、闭的$f$，
$$ y \in \partial f(x) \iff x \in \partial f^*(y) . $$ {#eq:cvxf-inverse-subgradient}
$f^*$的次微分是$f$的次微分的逆。对$f = \frac12 x^{\mathsf T} A x$，当$A$正定时，有$\nabla f(x) = Ax$和$\nabla f^*(y) = A^{-1} y$。这种交换也把@sec:cvxf-strong-smooth的两个常数对调。闭的、恰当的凸函数$f$是$\mu$-强凸的（即$f - \frac{\mu}{2} \lVert x \rVert^2$是凸函数），当且仅当$f^*$可微且$\frac{1}{\mu}$-光滑[@rockafellar1998，命题 12.60]。第四章利用这种交换，使强凸问题的对偶问题变光滑。

## 离散勒让德变换

在计算机上，已知$f$在点$x_1 < \dots < x_n$处的值，需要求它在斜率$s_1 < \dots < s_m$处的共轭。对每个$j$直接计算$\max_i (s_j x_i - f(x_i))$需要$nm$次运算。Lucet 方法[@lucet1997]需要$O(n + m)$次。对$i$的最大值在点$(x_i, f(x_i))$的下凸包的一个顶点处取得，该凸包可用 A. Andrew 的方法一次遍历求出（@sec:cvxs-hulls）。当斜率$s_j$增大时，斜率为$s_j$的直线与凸包相切的顶点向右移动。因此，当$j$遍历各斜率时，一个指针沿凸包移动。

```go file=examples/C4/convfn/convfn.go region=legendre
// move right while the next edge of the hull is not steeper than s_j
for k+1 < len(h) && f[h[k+1]]-f[h[k]] <= sj*(x[h[k+1]]-x[h[k]]) {
    k++
}
g[j] = sj*x[h[k]] - f[h[k]] // the line of slope s_j through the vertex h_k lies below all the points
```

包`convfn`中的函数`Conjugate`实现这一方法。它的测试检查$\frac12 x^2$在$[-5, 5]$上的样本的共轭与$\frac12 s^2$的误差在$10^{-12}$以内，并检查@fig:cvxf-conjugate(b)的双阱的二共轭与其包络的误差在$10^{-13}$以内。

::: check chk:cvxf-conjugate
计算$f(x) = \lvert x \rvert$关于$\mathbb{R}$的共轭，以及$f(x) = -\log x$关于$x > 0$的共轭。验证第二项在$x = 2$、$y = -1$处的芬歇-杨不等式。
:::
