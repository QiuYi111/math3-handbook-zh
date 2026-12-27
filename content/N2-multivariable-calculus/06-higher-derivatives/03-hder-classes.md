---
title: 函数类 $C^k$ 和 $C^\infty$
---

在 N1 中，一元函数有 $k$ 阶导数且最后一阶导数连续时，属于 $C^k$ 类（@def:class-ck）。在多元情形中，我们计算偏导数。$f$ 的$k$阶偏导数是一个函数 $\partial_{i_k} \cdots \partial_{i_2} \partial_{i_1} f$，其中先对$x_{i_1}$求导，再对$x_{i_2}$求导，依此类推，下标$i_1, \dots, i_k$从 $1$ 到 $n$。如果这些导数存在，$n$元函数有 $n^k$ 个这样的$k$阶偏导数。

::: definition def:class-ck-rn (开集上的 $C^k$ 类)
设 $U \subseteq \mathbb{R}^n$ 为开集，$k \ge 0$ 为整数。函数 $f \colon U \to \mathbb{R}$ 在 $U$ 上属于 $C^k$ 类，是指它的所有阶数不超过 $k$ 的偏导数都在 $U$ 上存在且连续。如果它对每个 $k$ 都属于 $C^k$ 类，就说它属于 $C^\infty$ 类，或称它是光滑函数。映射 $\mathbf{f} \colon U \to \mathbb{R}^m$ 属于 $C^k$ 类，是指它的每个分量都如此。这类函数的集合记为 $C^k(U)$。
:::

::: lean def:class-ck-rn
:::

当 $k = 0$ 时，该类由连续函数组成；当 $k = 1$ 时，它是@def:class-c1-rn类。每个 $C^1$ 类函数都是可微的（@thm:c1-implies-differentiable），而可微函数是连续的。将其用于 $k - 1$ 阶偏导数，可以看出这些类构成阶梯，与一元情形一样：
$$ C^\infty(U) \subseteq \dots \subseteq C^2(U) \subseteq C^1(U) \subseteq C^0(U) . $$

::: example ex:hder-classes-examples (各类的例子)
1. 关于 $x_1, \dots, x_n$ 的多项式在 $\mathbb{R}^n$ 上是光滑的：多项式的每个偏导数仍是多项式。
2. 函数$e^x \cos y$在$\mathbb{R}^2$上是光滑的，因为它的每一个偏导数都是$\pm e^x \cos y$或$\pm e^x \sin y$。
3. 函数 @ex:hder-peano-counterexample 在 $\mathbb{R}^2$ 上属于 $C^1$ 类，但不属于 $C^2$ 类，因为 $f_{xy}$ 在原点处不连续。
4. 范数 $\lVert \mathbf{x} \rVert$ 在 $\mathbb{R}^n \setminus \{\mathbf{0}\}$ 上是光滑的；在该集合上，它是一个正多项式的平方根。它在 $\mathbf{0}$ 处不可微。
:::

N1对和、积与复合的规则同样适用。

::: proposition prop:hder-ck-rules (和、积与复合)
设 $k \ge 0$ 或 $k = \infty$，且设 $U \subseteq \mathbb{R}^n$ 为开集。

1. 如果 $f, g \colon U \to \mathbb{R}$ 都属于 $C^k$ 类，那么 $f + g$ 和 $fg$ 也属于该类；在 $g \ne 0$ 的地方，$f/g$ 也属于该类。
2. 如果 $\mathbf{f} \colon U \to \mathbb{R}^m$ 属于 $C^k$ 类，开集 $V \subseteq \mathbb{R}^m$ 满足 $\mathbf{f}(U) \subseteq V$，且 $\mathbf{g} \colon V \to \mathbb{R}^p$ 属于 $C^k$ 类，那么 $\mathbf{g} \circ \mathbf{f}$ 属于 $C^k$ 类。
:::

::: proof
我们对 $k$ 作归纳；$k = \infty$ 的情形由有限情形得出。对于 $k = 0$，这些命题就是连续函数的运算规则（@prop:top-continuity-rules）。设 $k \ge 1$，并假设这些命题对 $k - 1$ 成立。

1. 由 N1 中关于变量 $x_i$ 的规则，偏导数为 $\partial_i(f + g) = \partial_i f + \partial_i g$ 和 $\partial_i(fg) = (\partial_i f) g + f (\partial_i g)$。右端的函数是$C^{k-1}$类函数的和与积，因此由归纳假设，它们属于$C^{k-1}$类。所以，$f + g$ 和 $fg$ 的每个 $\partial_i$ 都属于 $C^{k-1}$ 类，这意味着 $f + g$ 和 $fg$ 属于 $C^k$ 类。对商而言，$1/g$ 是 $g$ 与 $t \ne 0$ 上的光滑函数 $t \mapsto 1/t$ 的复合，因此适用第 2 部分。
2. 根据经典形式的链式法则（@eq:chain-classical），每个分量$g_l \circ \mathbf{f}$的偏导数为
$$ \partial_i (g_l \circ \mathbf{f}) = \sum_{q=1}^{m} \big( (\partial_q g_l) \circ \mathbf{f} \big) \, \partial_i f_q . $$
这里 $\partial_q g_l$ 在 $V$ 上属于 $C^{k-1}$ 类，$\mathbf{f}$ 属于 $C^{k-1}$ 类，因此由归纳假设，$(\partial_q g_l) \circ \mathbf{f}$ 属于 $C^{k-1}$ 类。函数 $\partial_i f_q$ 属于 $C^{k-1}$ 类。由关于 $k - 1$ 的第 1 部分，乘积之和属于 $C^{k-1}$ 类。所以 $g_l \circ \mathbf{f}$ 属于 $C^k$ 类。
:::

::: lean prop:hder-ck-rules
:::

对 $C^k$ 类函数，只要求导次数不超过 $k$，求导次序无关紧要。

::: proposition prop:hder-order-free (偏导数的顺序) {lean="none: Mathlib has the symmetry of second derivatives, but not the result for partial derivatives of higher order"}
设 $f$ 是开集 $U \subseteq \mathbb{R}^n$ 上的 $C^k$ 类函数，且 $k \ge 2$。那么，阶为 $m \le k$ 的偏导数 $\partial_{i_m} \cdots \partial_{i_1} f$ 只取决于每个下标 $1, \dots, n$ 在 $i_1, \dots, i_m$ 中出现的次数，而与它们的次序无关。
:::

::: proof
一种次序总能通过有限次交换相邻两项变成另一种次序。所以只需证明一次交换不改变导数。交换位置 $p$ 和 $p + 1$ 上的下标，会把 $\partial_{i_{p+1}} \partial_{i_p} g$ 变成 $\partial_{i_p} \partial_{i_{p+1}} g$，其中 $g = \partial_{i_{p-1}} \cdots \partial_{i_1} f$ 属于 $C^{k - p + 1}$ 类，且 $k - p + 1 \ge 2$。由 @thm:schwarz，二者相等，因为 $g$ 的二阶偏导数连续。其余的导数 $\partial_{i_m} \cdots \partial_{i_{p+2}}$ 作用在相等的函数上。
:::

所以，二元 $C^k$ 类函数的 $m \le k$ 阶偏导数至多有 $m + 1$ 个：每个对应一个数 $j$，即 $x$ 的求导次数，而 $y$ 的求导次数为 $m - j$。@sec:hder-multi-index 给出了 $n$ 元情形下的个数。

::: check chk:hder-classes
1. $f(x, y) = |x| y$在$\mathbb{R}^2$上属于$C^1$类吗？它在半平面$x > 0$上属于$C^1$类吗？
2. 设$f$在$\mathbb{R}^2$上属于$C^3$类。列出$f$的所有三阶偏导数。
:::
