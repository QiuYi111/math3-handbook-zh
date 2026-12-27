---
title: 练习
---

除非另有说明，$U$是$\mathbb{R}^n$的非空开子集，且$1 \le p < \infty$。

::: exercise exr:esb-positive-part {level=1}
根据定义，求$\max(x, 0)$在$\mathbb{R}$上的弱导数。证明阶梯函数$\mathbf{1}_{(0, \infty)}$没有弱导数。
:::

::: exercise exr:esb-power-line {level=1}
对于哪些实数$a$，$|x|^a$在$H^1(-1, 1)$中？
:::

::: exercise exr:esb-hat {level=1}
设$u(x) = \max(1 - \frac{|x|}{h}, 0)$在$\mathbb{R}$上，其中$h > 0$。计算$\int u^2 \, dx$和$\int u'^2 \, dx$。当$h \to 0$时，$H^1$范数的两部分有什么变化？
:::

::: exercise exr:esb-direction {level=1}
设$n \ge 2$，且$v(x) = \frac{x}{|x|}$在$B_1$上。证明当$x \ne 0$时$|\nabla v|^2 = \frac{n - 1}{|x|^2}$成立，其中$|\nabla v|^2$是全部$(\partial_i v_j)^2$之和。证明：恰好在$p < n$时，$v$的各分量属于$W^{1,p}(B_1)$。
:::

::: exercise exr:esb-constant {level=2}
补全@prop:esb-constant的证明。证明：若$U$连通，则在每个$B \Subset U$上几乎处处为常数的函数，在$U$上几乎处处为常数。
:::

::: exercise exr:esb-product {level=2}
1. 证明$\lVert u \rVert_{L^\infty(\mathbb{R})} \le \lVert u \rVert_{H^1(\mathbb{R})}$对$u \in H^1(\mathbb{R})$成立。得出两个$H^1(\mathbb{R})$函数的乘积属于$H^1(\mathbb{R})$。
2. 在平面上，设$u = \eta \, \big( \log \frac{e}{|x|} \big)^{1/3}$，其中截断函数$\eta$在$B_1$中有支集，且满足$\bar B_{1/2}$。证明$u \in H^1(\mathbb{R}^2)$和$u^2 \notin H^1(\mathbb{R}^2)$。
:::

::: exercise exr:esb-interval {level=2}
设$u \in W^{1,p}(a, b)$在有界区间上定义。证明$u$几乎处处与在$[a, b]$上的连续函数$\tilde u$一致，$\tilde u$是绝对连续的，且$|\tilde u(x) - \tilde u(y)| \le |x - y|^{1 - 1/p} \, \lVert u' \rVert_{L^p(a, b)}$。反之，设$w$在$[a, b]$上绝对连续，且$w' \in L^p(a, b)$。证明$w \in W^{1,p}(a, b)$。
:::

::: exercise exr:esb-indicator {level=2}
证明$\mathbf{1}_{B_1}$不属于$W^{1,1}(B_2)$。当$U = B_2 \setminus \partial B_1$时，它属于$W^{1,p}(U)$吗？
:::

::: exercise exr:esb-one {level=2}
设$U$有界。证明常数函数$1$不属于$W_0^{1,p}(U)$。用$0$延拓它。
:::

::: exercise exr:esb-lines {level=3}
设$u \in L^p(U)$。证明$u \in W^{1,p}(U)$当且仅当$u$几乎处处等于一个满足以下两条性质的函数$\tilde u$：在几乎所有平行于各坐标轴的直线上，$\tilde u$在$U$中的每个紧区间上绝对连续，且其经典偏导数属于$L^p(U)$。利用$\lVert u_{j+1} - u_j \rVert_{W^{1,p}(U)} \le 2^{-j}$的光滑$u_j$。
:::

::: exercise exr:esb-max {level=3}
1. 设 $u, v \in W^{1,p}(U)$。证明 $\max(u, v)$ 和 $\min(u, v)$ 在 $W^{1,p}(U)$ 中，并求它们的梯度。
2. 设$U$为 Lipschitz 域。证明$T(u_+) = (Tu)_+$。由此得出：$(u - v)_+ \in W_0^{1,p}(U)$当且仅当$Tu \le Tv$在$\partial U$上几乎处处成立。
:::

::: exercise exr:esb-second-reflection {level=3}
设$\mathbb{R}^n_+ = \{ x_n > 0 \}$。对$\mathbb{R}^n_+$上的函数$u$，在$\mathbb{R}^n_+$上定义$Eu = u$，并且
$$ Eu(x', x_n) = 3 \, u(x', -x_n) - 2 \, u(x', -2x_n) \qquad \text{for } x_n < 0 . $$
证明$E$是从$W^{2,p}(\mathbb{R}^n_+)$到$W^{2,p}(\mathbb{R}^n)$的有界映射。为什么$Eu(x', x_n) = u(x', -x_n)$不行？
:::

::: exercise exr:esb-point-capacity {level=3}
设$n \ge 2$和$0 \in U$。证明：在$U$上、$0$附近满足$0$的测试函数在$H_0^1(U)$中稠密，因此$H_0^1(U \setminus \{0\}) = H_0^1(U)$。利用函数$\min \big( (f - k)_+, 1 \big)$，其中$f(x) = \log \log \frac{e}{|x|}$。当$n = 1$时，情况如何？
:::

::: exercise exr:esb-half-cutoff {level=3}
设$\chi$是在$[0, \infty)$上属于$C^1$类的实值函数，且满足$\chi(0) = 1$，使得$A = \int_0^\infty \chi^2 \, ds$与$B = \int_0^\infty \chi'^2 \, ds$为有限值。在@prop:esb-half-trace的第二部分中取$\hat u(\xi, t) = \hat g(\xi) \, \chi(t \, m(\xi))$。

1. 证明 $\lVert u \rVert_{H^1(\mathbb{R}^n_+)}^2 \le (4\pi^2 A + B) \, \lVert g \rVert_{H^{1/2}(\mathbb{R}^{n-1})}^2$。假设 $\hat g$有界且具有紧支集。
2. 证明对每个$\chi$，都有$4\pi^2 A + B \ge 2\pi$，并找出一个$\chi$使得等式成立。
:::

::: exercise exr:esb-gagliardo {level=4 source=gagliardo1957}
这里$\mathbb{R}^2_+$是半平面$\{ (x, t) : t > 0 \}$。

1. 设$1 < p < \infty$，并设$u \in C_c^\infty(\mathbb{R}^2)$和$g(x) = u(x, 0)$。证明存在只依赖于$p$的常数$C$，使得
$$ \int_{\mathbb{R}} \int_{\mathbb{R}} \frac{|g(x) - g(y)|^p}{|x - y|^p} \, dx \, dy \le C \int_{\mathbb{R}^2_+} |\nabla u|^p \, dx \, dt . $$
从$(x, 0)$走到$(x, h)$，再走到$(x + h, h)$，最后到$(x + h, 0)$。
2. 证明每个$g \in L^1(\mathbb{R})$都是$W^{1,1}(\mathbb{R}^2_+)$中某函数的迹。把$g = \sum_j g_j$写成$g_j \in C_c^\infty(\mathbb{R})$，并利用$h_j$很小的函数$g_j(x) \, (1 - t/h_j)_+$。

Gagliardo 在所有维数下证明了这两个结论。他还证明了第1部分的逆命题：在$L^p$中且二重积分有限的函数是迹。
:::

::: exercise exr:esb-h-equals-w {level=4 source=meyersserrin1964}
设 $u \in W^{k,p}(U)$，且设 $v$为@thm:esb-meyers-serrin证明中的光滑函数。

1. 证明 $v - u \in W_0^{k,p}(U)$。
2. 设$u$也在$U$中连续。证明可以选取$v$，使得当$x \to \partial U$时$|v(x) - u(x)| \to 0$；并且当$|x| \to \infty$时，若$U$无界，则同样成立。
3. 对有界$U$可得如下结论：若$u \in W^{1,p}(U)$在$\bar U$上连续，则存在$v \in W^{1,p}(U)$，它在$U$中光滑，在$\bar U$上连续，且在$\partial U$上等于$u$。
:::

::: exercise exr:esb-compute-powers {level=2 compute=true}
对$a = 0.4$、$0.5$、$0.6$，以及$\varepsilon = 10^{-2}$、$10^{-4}$、$10^{-6}$，分别计算$|x|^{-a}$在$\mathbb{R}^3$的单位球内、在$B_\varepsilon$外部的能量。每种情况下，它是如何增长的？若允许缺少百分之$1$的能量，$\varepsilon$必须小到什么程度，才能满足$a = 0.4$？
:::

::: exercise exr:esb-lean-abs {level=2 lean=true}
在Lean中使用Mathlib，设`φ : ℝ → ℝ`具有连续导数，且满足`φ (-1) = 0`和`φ 1 = 0`。证明`|x| * deriv φ x`在`(-1, 1)`上的积分等于`SignType.sign x * φ x`的积分的相反数。将区间在`0`处分割，并使用`intervalIntegral.integral_mul_deriv_eq_deriv_mul`。
:::

## 谈谈它

- 向朋友解释：为什么一个几乎处处可导的函数仍可能隐藏一个跳跃。
- 迹需要$L^p$中的梯度。如果有人想为$L^2$中的每个函数都设定边界值，你会怎么说？
- 本章的每个定理需要边界具有什么性质？哪些定理对边界没有任何要求？
- 项目：从一张橡胶片上剪下一个圆盘，把它的边缘拉成一个角，再拉成一个陡峭的台阶。橡胶片会从哪里撕裂？能量对此说明了什么？
