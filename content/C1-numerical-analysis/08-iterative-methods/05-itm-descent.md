---
title: 最优化与最速下降法
---

对于对称正定矩阵，存在一个曲面，其最低点是$Ax = b$的解。我们可以通过沿坡度下降的方向行走来求解该方程组，仅需计算与$A$的乘积。这种观点引出了共轭梯度法；其最简单形式是梯度下降法。

## 二次函数

设$A$为对称正定矩阵，$x^{*} = A^{-1} b$，且
$$ f(x) = \frac{1}{2} x^{\mathsf T} A x - b^{\mathsf T} x . $$ {#eq:itm-quadratic}
[A-范数]{.idx}，或称能量范数，是 $\lVert v \rVert_A = (v^{\mathsf T} A v)^{1/2}$。它是一个范数，因为 $A$ 是正定的。

::: proposition prop:itm-quadratic (正定系统的二次型)
对于每一个 $y$，
$$ f(y) - f(x^{*}) = \frac{1}{2} \lVert y - x^{*} \rVert_A^{2} , \qquad \nabla f(y) = A y - b = -r(y) , $$
其中$r(y) = b - Ay$是残差。因此$x^{*}$是$f$的唯一最小值，使$f$变小，等价于使误差的A范数变小。
:::

::: proof
把$y = x^{*} + e$代入，并使用$A x^{*} = b$和$A^{\mathsf T} = A$：
$$ f(x^{*} + e) = \tfrac{1}{2} x^{*\mathsf T} A x^{*} + e^{\mathsf T} A x^{*} + \tfrac{1}{2} e^{\mathsf T} A e - b^{\mathsf T} x^{*} - b^{\mathsf T} e = f(x^{*}) + \tfrac{1}{2} e^{\mathsf T} A e . $$
$\frac{1}{2} x^{\mathsf T} A x$的梯度是$Ax$对于对称$A$，而$b^{\mathsf T} x$的梯度是$b$。
:::

::: lean prop:itm-quadratic
:::

$f$的等值线是围绕$x^{*}$的椭球，其轴线沿$A$的特征向量方向。对应特征值$\lambda$的轴长与$\lambda^{-1/2}$成正比。因此，最长轴与最短轴之比为$\sqrt{\kappa}$，其中$\kappa = \lambda_n/\lambda_1$是条件数。

假设我们位于$x$处，残差为$r$，沿方向$p$移动。函数$\alpha \mapsto f(x + \alpha p)$是一条抛物线，$f(x) - \alpha p^{\mathsf T} r + \frac{1}{2} \alpha^{2} p^{\mathsf T} A p$。其最小值，即[精确线搜索]{.idx}，位于
$$ \alpha = \frac{p^{\mathsf T} r}{p^{\mathsf T} A p} , $$ {#eq:itm-line-search}
新的残差$r - \alpha A p$与$p$正交。方向在$p^{\mathsf T} r \ne 0$成立时恰好降低$f$。

## 最速下降法

函数沿负梯度方向下降最快，而负梯度即为残差。这是多元微积分中的最速下降法，其步长可以精确计算。

::: definition def:itm-steepest-descent (线性系统的最速下降法)
设$A$为对称正定矩阵。求解$Ax = b$的最速下降法从$x_0$出发，并计算$k = 0, 1, 2, \dots$时的迭代过程。
$$ r_k = b - A x_k , \qquad \alpha_k = \frac{r_k^{\mathsf T} r_k}{r_k^{\mathsf T} A r_k} , \qquad x_{k + 1} = x_k + \alpha_k r_k . $$ {#eq:itm-steepest}
:::

::: lean def:itm-steepest-descent
:::

每步只需一个$A$，因为$r_{k + 1} = r_k - \alpha_k A r_k$会复用该产物：

```go file=examples/C1/iterative/iterative.go region=steepest
for k := 1; k <= maxSteps && res[k-1] > tol; k++ {
    A(r, ar)
    alpha := dot(r, r) / dot(r, ar) // the minimum of the quadratic along r
    for i := range x {
        x[i] += alpha * r[i]
        r[i] -= alpha * ar[i] // the new residual b - Ax
    }
    res = append(res, norm(r)/nb)
}
```

例：对于$A = \operatorname{diag}(1, 2)$、$b = (1, 2)$和$x_0 = 0$，残差是$r_0 = (1, 2)$，因此$r_0^{\mathsf T} r_0 = 5$、$r_0^{\mathsf T} A r_0 = 9$和$x_1 = \frac{5}{9}(1, 2)$。答案是$(1, 1)$，所以误差从$(1, 1)$降到了$(\frac{4}{9}, -\frac{1}{9})$。

反例：迭代 $x_{k + 1} = x_k + \tau r_k$ 伴随一个固定 $\tau$ 也沿残差方向进行，但它并非最陡下降法。它是里奇ardson 迭代，当 $\tau > 2/\lambda_n$ 时会发散，而最陡下降法永远不会使 $f$ 增大。

## 速率

::: theorem thm:itm-descent-rate (最陡下降率) {lean="none: the proof needs the Kantorovich inequality, which Mathlib does not have"}
设$A$为对称正定矩阵，其条件数为$\kappa$，且$e_k = x^{*} - x_k$。最速下降法满足
$$ \lVert e_{k + 1} \rVert_A \le \frac{\kappa - 1}{\kappa + 1} \lVert e_k \rVert_A . $$
:::

::: proof
我们有 $r_k = A e_k$ 和 $e_{k + 1} = e_k - \alpha_k r_k$。展开，利用 $r = r_k$：
$$ \lVert e_{k + 1} \rVert_A^{2} = e_k^{\mathsf T} A e_k - 2\alpha_k r^{\mathsf T} A e_k + \alpha_k^{2} r^{\mathsf T} A r = \lVert e_k \rVert_A^{2} - \frac{(r^{\mathsf T} r)^{2}}{r^{\mathsf T} A r} . $$
由于$\lVert e_k \rVert_A^{2} = e_k^{\mathsf T} A e_k = r^{\mathsf T} A^{-1} r$，这就是
$$ \lVert e_{k + 1} \rVert_A^{2} = \lVert e_k \rVert_A^{2} \left( 1 - \frac{(r^{\mathsf T} r)^{2}}{(r^{\mathsf T} A r)(r^{\mathsf T} A^{-1} r)} \right) . $$
分数在$r$缩放时不变，因此设$\lVert r \rVert_2 = 1$。我们需要[Kantorovich不等式]{.idx}@kantorovich1948
$$ (r^{\mathsf T} A r)(r^{\mathsf T} A^{-1} r) \le \frac{(\lambda_1 + \lambda_n)^{2}}{4 \lambda_1 \lambda_n} \qquad \text{for } \lVert r \rVert_2 = 1 . $$
对于$A$的每个特征值$\lambda$，有$(\lambda - \lambda_1)(\lambda - \lambda_n) \le 0$，除以$\lambda$得$\lambda + \lambda_1 \lambda_n / \lambda \le \lambda_1 + \lambda_n$。将$r = \sum_i c_i q_i$用正交归一的特征向量展开，其中$\sum_i c_i^{2} = 1$。于是
$$ r^{\mathsf T} A r + \lambda_1 \lambda_n \, r^{\mathsf T} A^{-1} r = \sum_i c_i^{2} \Bigl( \lambda_i + \frac{\lambda_1 \lambda_n}{\lambda_i} \Bigr) \le \lambda_1 + \lambda_n . $$
由算术平均-几何平均不等式，左边至少为$2 \bigl( \lambda_1 \lambda_n (r^{\mathsf T} A r)(r^{\mathsf T} A^{-1} r) \bigr)^{1/2}$。两边平方并除以，就得到 Kantorovich 不等式。于是
$$ 1 - \frac{4 \lambda_1 \lambda_n}{(\lambda_1 + \lambda_n)^{2}} = \frac{(\lambda_n - \lambda_1)^{2}}{(\lambda_n + \lambda_1)^{2}} = \Bigl( \frac{\kappa - 1}{\kappa + 1} \Bigr)^{2} . $$
:::

迭代速率与使用最优固定步长的 Richardson 迭代相同（@ex:itm-richardson）。最速下降法不需要$\lambda_1$和$\lambda_n$，但并不更快：差距$1 - \rho$仍约为$2/\kappa$。在$m = 16$的模型问题中，Go 代码需要 1,044 步最速下降，与 Jacobi 法的步数大致相同。

为什么这么慢？精确线搜索使新残差与旧残差正交，所以每一步路径都转一个直角。在狭长的山谷中，它反复横穿山谷，沿山谷方向却进展甚微。@fig:itm-zigzag展示了$\kappa = 8$时的情形：从起点开始，每一步都使@thm:itm-descent-rate中的界取等号。

::: figure fig:itm-zigzag {fig=c1-itm-zigzag width=0.8}
$f$的水平集，对应一个特征值为 1 和 8 的$2 \times 2$矩阵，旋转了$30^\circ$。最速下降法（黑色）从左下角出发，每一步转一个直角；误差的 A-范数每步恰好减少为原来的$7/9$。共轭梯度法（强调色）从同一点出发，两步就到达中心$x^{*}$。
:::

::: pitfall pit:itm-descent-residual
最速下降法使$f$减小，从而使误差的 A-范数每一步都减小。它不一定使残差减小。对于$A = \operatorname{diag}(1, 100)$和$e_0 = (1, 0.001)$，第一步将$\lVert e \rVert_A$乘以 0.70，但将$\lVert r \rVert_2$乘以约 4.9（@exr:itm-cg-monotone）。
:::

::: check chk:itm-descent
1. 求$A = \operatorname{diag}(2, 4)$和$b = (2, 4)$时的$f$、$x^{*}$ 和$f(x^{*})$。
2. 证明$r_{k + 1}^{\mathsf T} r_k = 0$在最速下降法中成立。
3. 一个矩阵有$\kappa = 10^{4}$。大约需要多少步最速下降，才能使 A-范数误差减少$10^{6}$？
:::
