---
title: 练习
---

::: exercise exr:kkt-disc-linear {level=1}
求“最小化$x + y$，满足$x^2 + y^2 \le 1$”的所有 KKT 点。哪一个是极小值点？为什么$(1, 1)/\sqrt2$不是 KKT 点？
:::

::: exercise exr:kkt-half-disc-active {level=1}
设$S$为半圆盘$x^2 + y^2 \le 1$，$y \ge 0$。求点$(1, 0)$、$(0, 1)$和$(0, 0)$处的起作用的约束，并在每个点处检验线性无关约束条件（LICQ）。
:::

::: exercise exr:kkt-saddle-line {level=1}
在约束$y = 0$下，$(0, 0)$是否是$x^2 - y^2$的极小值点？将$f$的Hessian与@thm:kkt-second-order的检验方法进行比较。
:::

::: exercise exr:kkt-triangle {level=2}
求三角形$x \ge 0$、$y \ge 0$、$x + y \le 1$上距$(2, 1)$最近的点，使用KKT条件。哪个起作用的约束对应的乘子为零？
:::

::: exercise exr:kkt-water-three {level=2}
对于楼层$1, 2, 4$和总功率$3$，检查$\nu = 3$和$p = (2, 1, 0)$是否满足KKT条件，并列出所有乘子。总功率必须达到多大才能使第三信道获得功率？
:::

::: exercise exr:kkt-price {level=2}
在开头问题中，将切口替换为$y \le 1 + \varepsilon$。找出新的顶点和新的最小值（精确值），并验证它在$\varepsilon = 0$处的导数为$-\frac32 = -\lambda_2$。
:::

::: exercise exr:kkt-no-multiplier {level=2}
在满足$(x - 1)^2 + y^2 \le 1$和$(x + 1)^2 + y^2 \le 1$的条件下，最小化$x + y$。证明该凸规划的最小值点是$(0, 0)$，说明Slater条件不成立，且不存在乘子。
:::

::: exercise exr:kkt-mfcq-not-licq {level=2}
取约束条件$-x \le 0$、$-y \le 0$和$-x - y \le 0$及点$(0, 0)$。证明LICQ不成立，而MFCQ成立。对于$f(x, y) = x + 2y$，求点$(0, 0)$处的所有乘子。
:::

::: exercise exr:kkt-entropy {level=2}
设$a_1, \dots, a_n$为不全相等的数，记$\min a_i < m < \max a_i$。在开集$p > 0$上，在约束$\sum_i p_i = 1$和$\sum_i a_i p_i = m$下最小化$\sum_i p_i \log p_i$。证明最小值点是Gibbs分布$p_i = e^{-\beta a_i} / Z(\beta)$，其中$Z(\beta) = \sum_k e^{-\beta a_k}$，且恰好存在一个$\beta$。
:::

::: exercise exr:kkt-portfolio-compute {level=2 compute=true}
对于@sec:kkt-worked中的三个资产，在约束$w \ge 0$和$r = 0.13$下，对符号起作用的约束集的8种猜测分别写出KKT方程组。解每个方程组，保留可行且乘子非负的那个解。与`Portfolio`比较。
:::

::: exercise exr:kkt-frontier-compute {level=2 compute=true}
使用`Portfolio`追踪@fig:kkt-markowitz中两个边界在$[0.06, 0.14]$中50个回报率下的取值。找出两个边界在哪里分开，并与$0.0661$和$0.1223$比较。
:::

::: exercise exr:kkt-lean-fermat {level=2 lean=true}
Mathlib 用 `IsLocalMin f a`表示函数 `f`在 `a`处的局部极小值，用 `deriv f a`表示导数，当 `f`在 `a`处不可导时，导数为 $0$。用 `IsLocalMin.deriv_eq_zero`证明一元情形下的费马法则。

```lean
import Mathlib

theorem deriv_zero_of_isLocalMin (f : ℝ → ℝ) (a : ℝ) (h : IsLocalMin f a) :
    deriv f a = 0 := by
  sorry
```
:::

::: lean exr:kkt-lean-fermat
:::

::: exercise exr:kkt-variational-proof {level=3}
证明@thm:kkt-variational的第1部分。取满足$x_k = x^* + t_k d_k \in S$的$d \in T_S(x^*)$，将$f(x_k) - f(x^*) \ge 0$展开到一阶。
:::

::: exercise exr:kkt-licq-proof {level=3}
证明@prop:kkt-tangent-linearized的第二个断言。设$d \in \mathcal{F}(x)$。选取$u$，使其满足$\langle \nabla g_i(x), u \rangle = -1$（对$i \in \mathcal{A}(x)$）和$\langle \nabla h_j(x), u \rangle = 0$。利用@lem:lag-tangent-curves解方程$h_j = 0$，其中速度为$d + \varepsilon u$，$\varepsilon > 0$。然后令$\varepsilon \to 0$，因为$T_S(x)$是闭集。
:::

::: exercise exr:kkt-second-order-proof {level=3}
证明@thm:kkt-second-order的第1部分。对于$d \in \mathcal{C}(x^*, \lambda^*)$，借助@lem:lag-tangent-curves构造曲线$\gamma$，满足$\gamma(0) = x^*$和$\gamma'(0) = d$，曲线上所有$h_j$以及满足$\langle \nabla g_i(x^*), d \rangle = 0$的起作用约束$g_i$均为零。证明当$t \ge 0$和$f(\gamma(t)) = \mathcal{L}(\gamma(t), \lambda^*, \nu^*)$足够小时，有$\gamma(t) \in S$。然后在$x^*$处将$\mathcal{L}$展开到二阶。
:::

::: exercise exr:kkt-slater-equality {level=3}
将@thm:kkt-convex-slater扩展至约束条件$g_i(x) \le 0$和$Ax = b$，其中$p^*$为有限值，$A$的行向量线性无关，且某些$x$与$Ax = b$的所有$g_i(x) < 0$成立。将三元组集合$(u, v, t)$按满足$g(x) \le u$、$Ax - b = v$和$f(x) \le t$的某些$x$与满足$(0, 0, t)$且具有$t < p^*$的点分开。
:::

::: exercise exr:kkt-karush {level=4 source=karush1939}
W. Karush在其1939年的论文中假设，每个$d \in \mathcal{F}(x^*)$是某条曲线在$t = 0$处的速度，该曲线在$t \ge 0$较小时保持在$S$内。

1. 证明他的假设推出$\mathcal{F}(x^*) = T_S(x^*)$，因此@thm:kkt-licq的证明成立。
2. 证明尖点$0 \le y \le x^3$在原点处不满足他的假设。
:::

::: exercise exr:kkt-kuhn-tucker {level=4 source=kuhn1951}
H. Kuhn和A. Tucker研究了“最大化$g(x)$，约束为$F_k(x) \ge 0$（对所有$k$）和$x \ge 0$”，并引入$\varphi(x, u) = g(x) + \sum_k u_k F_k(x)$。从@eq:kkt-conditions中消去$x \ge 0$的乘子，推导出他们的条件：
$$ \nabla_x \varphi \le 0 , \quad \langle x, \nabla_x \varphi \rangle = 0 , \quad x \ge 0 , \qquad \nabla_u \varphi \ge 0 , \quad \langle u, \nabla_u \varphi \rangle = 0 , \quad u \ge 0 . $$
:::
