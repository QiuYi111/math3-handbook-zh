---
title: 练习
---

::: exercise exr:ldual-one-constraint {level=1}
求“最小化 $x$，在 $x^2 \le 1$ 的约束下”的对偶函数。求解对偶问题，并验证 $d^* = p^*$。
:::

::: exercise exr:ldual-weak-disc {level=1}
求“最小化 $x + y$，满足 $x^2 + y^2 \le 2$”的对偶函数，并求对偶最优解 $\lambda^*$。利用点 $(-1, -1)$证明无间隙。
:::

::: exercise exr:ldual-lp-inequality {level=1}
证明“在 $Ax \le b$ 的约束下最小化 $\langle c, x \rangle$”的对偶问题是“在 $A^{\mathsf T} \lambda + c = 0$ 和 $\lambda \ge 0$ 的约束下最大化 $-\langle b, \lambda \rangle$”。将该对偶问题写成最小化形式，并证明其对偶问题就是原始问题。
:::

::: exercise exr:ldual-least-norm {level=2}
设$A$的各行线性无关。最大化“最小化$\lVert x \rVert^2$，约束条件为$Ax = b$”的对偶函数@eq:ldual-least-norm。证明$\nu^* = -2 (A A^{\mathsf T})^{-1} b$，恢复出$x^* = A^{\mathsf T} (A A^{\mathsf T})^{-1} b$，并验证$d^* = \lVert x^* \rVert^2$。
:::

::: exercise exr:ldual-partition-ones {level=2}
设 $W = J - I$，其中 $J$是全1矩阵。证明 $\langle x, Wx \rangle = (\sum_i x_i)^2 - n$对 $x \in \{ -1, 1 \}^n$成立。求 $p^*$，即 @prop:ldual-partition-bound和 $d^*$的特征值界，分别对应于 $n = 3$和 $n = 4$。对于哪些 $n$存在间隙？
:::

::: exercise exr:ldual-game {level=2}
博弈的支付矩阵的两行为$(3, -1)$和$(-2, 1)$。证明该矩阵不存在纯策略鞍点。求出双方玩家的最优混合策略以及游戏的值。
:::

::: exercise exr:ldual-five-points {level=2}
点$(0, 0)$、$(1, 0)$、$(0, 1)$的标签是$-1$，点$(2, 2)$、$(3, 3)$的标签是$+1$。猜测支持向量，将其他乘子设为$0$求解对偶问题@eq:ldual-svm-dual，求出$w^*$、$\beta^*$以及条带的宽度。验证全部五个约束条件都成立。
:::

::: exercise exr:ldual-die {level=2}
1. 将@eq:ldual-max-entropy的拉格朗日函数写成关于$-H$的最小化问题，其中$-\theta$为均值的乘子，$\nu$为$\sum_k p_k = 1$的乘子。证明它在$p > 0$上的下确界为$\langle \theta, m \rangle - e^{-1-\nu} Z(\theta) - \nu$，并证明它在$\nu$上的最大值为$\langle \theta, m \rangle - \log Z(\theta)$。
2. 证明具有均值$3.5$且熵最大的骰子是均匀骰子。
3. 证明对于均值$4.5$，答案是$p_k = r^k / \sum_l r^l$，其中$r > 1$满足$\sum_{k=1}^6 (k - 4.5) r^k = 0$。通过二分法求出$r$。
:::

::: exercise exr:ldual-diet-range {level=2}
在@sec:ldual-sensitivity的饮食问题中，设对$N_1$的需求为$4 + \varepsilon$，其中$\varepsilon \ge 0$。证明最小成本对应$\varepsilon \le \frac12$为$7 + \varepsilon$，对应$\frac12 \le \varepsilon \le 8$为$(34 + 7\varepsilon)/5$。求每个区间内的对偶解，以及$\varepsilon \ge 8$时的成本。成本是否是$\varepsilon$的凸函数？
:::

::: exercise exr:ldual-lasso-scalar {level=2}
对$b$和$\tau > 0$求解“最小化$\frac12 (x - b)^2 + \tau \lvert x \rvert$”，并求其对偶问题@eq:ldual-lasso-dual在$A = 1$下的解。验证$y^* = b - x^*$，并验证当且仅当$\lvert b \rvert \le \tau$时$x^* = 0$。
:::

::: exercise exr:ldual-svm-compute {level=2 compute=true}
在@fig:ldual-svm的$18$个点上运行`SVM`，取$C = +\infty$。检查$w^* = (120, 50)/91$和$\beta^* = -449/91$，并确认三个支持向量满足各自的约束且取等号。然后去掉一个不是支持向量的点，检查答案是否不变。
:::

::: exercise exr:ldual-partition-compute {level=2 compute=true}
对于$n = 12$和$W_{ij} = (ij \bmod 7) - 3$（其中$i \ne j$、$W_{ii} = 0$），通过尝试全部$2^{12}$个点求$p^* = -142$。计算特征值界，约为$-155.07$。然后证明$d^* = \max_\mu \big( n \lambda_{\min}(W + \operatorname{diag} \mu) - \sum_i \mu_i \big)$，并用超梯度步爬上这个凹函数，其中超梯度取$n (v_i^2)_i - \mathbf 1$，对应于$\lambda_{\min}$的单位特征向量$v$。将结果与$-143.17$比较。
:::

::: exercise exr:ldual-lean-weak {level=2 lean=true}
用Lean证明一个约束下的弱对偶性。`⨅ y, F y`是`F`的取值的下确界，`ciInf_le`说明当取值有下界时，它不超过每个取值。证明该命题。

```lean
import Mathlib

theorem weak_duality (f g : ℝ → ℝ) (lam x : ℝ) (hlam : 0 ≤ lam) (hx : g x ≤ 0)
    (hb : BddBelow (Set.range fun y => f y + lam * g y)) :
    ⨅ y, (f y + lam * g y) ≤ f x := by
  sorry
```
:::

::: lean exr:ldual-lean-weak
:::

::: exercise exr:ldual-saddle-proof {level=3}
证明@thm:ldual-saddle中的逆命题。设$x^*$为原始最优解，$(\lambda^*, \nu^*)$为对偶最优解，且$p^* = d^*$。首先证明对所有$i$有$\lambda^*_i g_i(x^*) = 0$，然后证明@eq:ldual-saddle中的两个不等式。
:::

::: exercise exr:ldual-sensitivity-proof {level=3}
证明@thm:ldual-sensitivity中关于导数的命题。证明函数$p^*(u, v) - p^* + \langle \lambda^*, u \rangle + \langle \nu^*, v \rangle$在$(0, 0)$处取得最小值，并应用费马定理。不需要凸性。
:::

::: exercise exr:ldual-subgradient-dual {level=3}
设$p^*$为有限值。证明$(\lambda, \nu)$在$q(\lambda, \nu) = p^*$时是对偶最优的，当且仅当$-(\lambda, \nu)$是最优值函数在$(0, 0)$处的次梯度，即对所有$(u, v)$有$p^*(u, v) \ge p^* - \langle \lambda, u \rangle - \langle \nu, v \rangle$。对于逆向结论，先证明$\lambda \ge 0$，然后利用$u = g(x)$、$v = h(x)$($x \in D$)。
:::

::: exercise exr:ldual-von-neumann {level=4 source=vonneumann1928a}
冯·诺依曼于1928年证明了@thm:ldual-von-neumann。以下是一个由J. 维利提出的分离法证明。

1. 设$A$为$m \times n$矩阵。证明：要么存在$x \in \Delta_n$使$Ax \le 0$，要么存在$y \in \Delta_m$使对所有$j$有$\langle y, A e_j \rangle > 0$。将原点与闭凸集$\{ Ax + u : x \in \Delta_n , \ u \ge 0 \}$分离。
2. 设$v$为@thm:ldual-von-neumann和$t < v$的右边。将第1部分应用于$A - tJ$，其中$J$是全1矩阵，并得出左边至少为$t$。
:::

::: exercise exr:ldual-cortes-vapnik {level=4 source=cortes1995}
C. 科尔特斯和V. 瓦普尼克使用了如$K(a, b) = (1 + \langle a, b \rangle)^2$这样的多项式核。取四个点$(\pm 1, \pm 1)$，其标签为$y = a_1 a_2$，即异或模式，没有直线能将其分开。

1. 证明由$K(a_k, a_l)$组成的矩阵在对角线上为$9$，其他位置为$1$。
2. 求解核对偶问题，并证明对所有$k$有$\lambda_k = \frac18$。
3. 证明分类器为$\sum_k \lambda_k y_k K(a_k, a) + \beta = a_1 a_2$，具有$\beta = 0$。
:::
