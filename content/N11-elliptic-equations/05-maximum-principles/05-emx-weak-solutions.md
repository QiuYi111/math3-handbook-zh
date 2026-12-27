---
title: 弱解
---

## 一个替代最大值的测试函数

一个在$H^1(U)$中的函数在某点无定义，且无二阶导数。当前的最大值称为*本质上确界*：$\operatorname{ess\,sup}_U u$是满足$M \le \infty$且在几乎处处成立的最小$u \le M$。代替函数$u$在某点取大值的情形，我们使用函数$u > k$成立的集合，以及定义在其上的测试函数$(u - k)_+$（@fig:emx-truncation）。

设 $L$ 具有如 @def:ewk-elliptic 的散度形式，其双线性形式为 @eq:ewk-form 的 $a(u, v)$。若对所有满足 $v \ge 0$ 的 $v \in H_0^1(U)$ 都有 $a(u, v) \le \ell(v)$，则称 $u \in H^1(U)$ 满足 $Lu \le \ell$ 是*弱意义下的*。这样的 $u$ 称为*弱下解*。若把 $\ge$ 改为反向不等式，它就称为*弱上解*。

对于边界值，我们使用@sec:esb-energy-space的定义：$u \le k$在$\partial U$上表示$(u - k)_+ \in H_0^1(U)$。

::: figure fig:emx-truncation {fig=n11-emx-truncation width=0.95}
(a) 函数 $u$ 和一个水平 $k$。阴影部分的面积是 $v = (u - k)_+$ 的积分。(b) $\nabla v$ 的平方。在集合 $\{ u > k \}$ 之外，以及 $u$ 的平顶上，它都等于 $0$。当 $k$ 接近 $\sup u$ 时，集合 $\{ \nabla v \ne 0 \}$ 变小。
:::

当 $c \ge 0$ 且 $b = 0$ 时，用 $v = (u - k)_+$ 做检验只需一行就能证明：$a_0 \lVert \nabla v \rVert^2 \le a(u, v) \le 0$。漂移项会多出一个不能确定符号的积分。集合 $\{ \nabla v \ne 0 \}$ 起决定作用：它不能很小，但当 $k$ 趋于上确界时，它缩小到空集。

::: theorem thm:emx-weak-solutions (能量空间中的弱最大值原理)
设$U$有界，$L$以散度形式一致椭圆，系数有界可测，且 $c \ge 0$。设$u \in H^1(U)$在弱意义下满足$Lu \le 0$，并设$k_0 \ge 0$满足在$\partial U$上 $u \le k_0$。则$u \le k_0$在$U$中几乎处处成立。
:::

::: proof
*第一步：测试。* 设 $M = \operatorname{ess\,sup}_U u$，且假设 $k_0 < M \le \infty$。对于 $k_0 \le k < M$，函数 $v_k = \big( (u - k_0)_+ - (k - k_0) \big)_+$ 属于 $H_0^1(U)$，依据 @prop:esb-zero-rules，且 $v_k \ne 0$。由 @lem:esb-truncation 知 $\nabla v_k = \nabla u$ 几乎处处在 $\{ u > k \}$ 上成立，且 $\nabla v_k = 0$ 几乎处处在其余部分上成立。由于 $k \ge 0$，我们有 $c u v_k \ge 0$。因此 $a(u, v_k) \le 0$ 给出
$$ a_0 \lVert \nabla v_k \rVert^2 \le \int_U A \nabla v_k \cdot \nabla v_k \, dx \le -\int_U (b \cdot \nabla v_k) \, v_k \, dx \le \lVert b \rVert_\infty \, \lVert \nabla v_k \rVert \, \lVert v_k \rVert . $$ {#eq:emx-energy-step}
因为$v_k \ne 0$属于$H_0^1(U)$，所以$\nabla v_k \ne 0$。因此，当$\beta = \lVert b \rVert_\infty / a_0$时，$\lVert \nabla v_k \rVert \le \beta \lVert v_k \rVert$成立。

*第2步：一个不小的集合。* 设 $E_k = \{ \nabla v_k \ne 0 \}$。当 $n \ge 2$ 时，把 $E$ 换成集合 $E_k$ 后，不等式 @eq:emx-volume-step 对 $v_k$ 仍成立，因为用到的只是梯度在集合外为 $0$。当 $n = 1$ 时，有 $|v_k| \le \int_{E_k} |v_k'| \, dx \le |E_k|^{1/2} \lVert v_k' \rVert$。所以
$$ \lVert v_k \rVert \le C_n |E_k|^{1/n} \lVert \nabla v_k \rVert \ \ (n \ge 2) , \qquad \lVert v_k \rVert \le |U|^{1/2} |E_k|^{1/2} \lVert v_k' \rVert \ \ (n = 1) . $$ {#eq:emx-gradient-set}
结合第1步，这给出 $1 \le \beta C_n |E_k|^{1/n}$；当 $n = 1$ 时给出 $1 \le \beta |U|^{1/2} |E_k|^{1/2}$。每种情形下都有 $|E_k| \ge \delta$，其中数 $\delta > 0$ 与 $k$ 无关。当 $b = 0$ 时，这已经是矛盾。

*第 3 步：水平趋于上确界。*令 $k_j$ 增大到 $M$。除去零测集，有 $E_{k_j} \subset \{ k_j < u < M \}$：若 $M < \infty$，则根据 @lem:esb-truncation，$\nabla u = 0$ 在 $\{ u = M \}$ 上几乎处处成立；若 $M = \infty$，则 $u < M$ 几乎处处成立。集合 $\{ k_j < u < M \}$ 递减且交集为空，并且 $|U| < \infty$。于是它们的测度趋于 $0$。这与 $|E_{k_j}| \ge \delta$ 矛盾。因此 $M \le k_0$。
:::

若$c = 0$，数$k_0$可能为负：对$u - k_0$应用定理，它满足同一不等式。对$b$的条件可以放宽，但不能放宽到$b \in L^2$（见注释）。

## 唯一性与存在性

::: corollary cor:emx-solvability (对于 c ≥ 0 的狄利克雷问题)
设$U$和$L$如@thm:emx-weak-solutions所述。

1. 若$u, v \in H^1(U)$在弱意义下满足$Lu \le Lv$，即对所有 $w \ge 0$∈$H_0^1(U)$ 有 $a(u - v, w) \le 0$，且 $u \le v$ 在$\partial U$上成立，则$u \le v$在$U$中几乎处处成立。
2. 对于每一个$\ell \in H^{-1}(U)$，恰有一个弱解$u \in H_0^1(U)$满足$Lu = \ell$，且$\lVert u \rVert_{H^1(U)} \le C \lVert \ell \rVert_{H^{-1}(U)}$。其中$C$仅依赖于$U$以及$L$的系数。
:::

::: proof
*第1部分。* 对 $u - v$ 和 $k_0 = 0$ 应用定理。

*第2部分。* 设$u \in H_0^1(U)$是$Lu = 0$的弱解。对$u$和$0$按两种顺序应用第1部分，得$u = 0$。所以 @thm:ewk-fredholm 的空间$N$是$\{ 0 \}$。定理的第1部分和第4部分给出结论。
:::

第三章需要$b = 0$，或者一个大的额外项$\mu u$。现在允许每一个有界的漂移，且在@cor:edq-classical中的唯一性条件对每一个$c \ge 0$都成立。唯一性来自最大值原理，而*唯一性意味着存在性*。

::: example ex:emx-outward (挡住寒气的漂移项)
在$U = (-1, 1)$上，对$b(x) = \beta$定义为$x > 0$，对$b(x) = -\beta$定义为$x < 0$，且满足$\beta > 0$。该漂移项在$0$处发生跳跃。方程$-u'' + b u' = 1$在$H_0^1(U)$中恰好有一个弱解，依据@cor:emx-solvability。函数$u(-x)$也是一个解，因此$u$是偶函数且$u'(0) = 0$。对于$x > 0$，有$u'' = \beta u' - 1$，所以
$$ u'(x) = -\frac{e^{\beta x} - 1}{\beta} , \qquad u(0) = \int_0^1 \frac{e^{\beta x} - 1}{\beta} \, dx = \frac{e^\beta - 1 - \beta}{\beta^2} . $$
当 $\beta \to 0$ 时，它趋于 $\frac12$。当 $\beta = 10$ 时，它是 $220.2$。这里 $u'' = -e^{\beta |x|}$ 连续，所以 $u$ 属于 $C^2$ 类，且 @prop:emx-bound 适用。因此指数中的常数是必要的。
:::

::: check chk:emx-weak-solutions
1. 设$u \in H^1(U)$在$\bar U$上连续，且在$\partial U$上的每一点满足$u \le 0$。在我们的意义下，$u \le 0$是否在$\partial U$上？
2. @thm:emx-weak-solutions 的证明在哪里用到了 $k \ge 0$？
3. 伴随算子是 $L^* v = -\operatorname{div}(A^T \nabla v + b v) + cv$。令 $c = 0$。对于每个 $\ell$，$L^* v = \ell$ 在 $H_0^1(U)$ 中是否恰有一个弱解？
4. 在@ex:emx-outward中改变$\beta$的符号。当$|\beta|$很大时，$u(0)$是多少？
:::
