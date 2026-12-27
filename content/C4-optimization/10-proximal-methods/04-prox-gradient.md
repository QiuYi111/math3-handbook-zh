---
title: 近端梯度法
---

许多问题是光滑函数与一个函数之和，后者有角点，但它的邻近算子容易计算。设
$$ F(x) = f(x) + g(x) , $$ {#eq:prox-composite}
其中$f \colon \mathbb{R}^n \to \mathbb{R}$是L-光滑凸函数（@def:cvxf-l-smooth），而$g$是恰当、凸且闭的。我们假设$F$有最小值点$x^*$，并记$F^* = F(x^*)$。

## 方法

在点$y$处，把$f$换成它在@thm:cvxf-descent-lemma中的模型，并保持$g$不变：
$$ f(y) + \langle \nabla f(y), x - y \rangle + \frac{L}{2} \lVert x - y \rVert^2 + g(x) . $$
这个函数位于$F$之上，且在$x = y$处等于$F$。配方法表明其最小值点为$\operatorname{prox}_{g/L} \big( y - \nabla f(y)/L \big)$。

::: definition def:prox-gradient-method (近端梯度法)
**近端梯度法**求解@eq:prox-composite，它从$x_0$出发，并按以下方式更新
$$ x_{k+1} = \operatorname{prox}_{g/L} \Big( x_k - \frac{1}{L} \nabla f(x_k) \Big) , \qquad k = 0, 1, 2, \dots $$ {#eq:prox-gradient}
:::

::: lean def:prox-gradient-method
:::

每一步都是在$f$上的梯度步（前向步），然后是在$g$上的近端步（后向步）。该方法也称为前向-后向分裂法[@lions1979]。有三种常见情形。若$g = 0$，则变为步长为$1/L$的梯度下降法。若$g = \iota_C$，@prop:prox-indicator-projection使其成为第6章中的投影梯度法（@def:gdes-projected-gradient）。若$f = 0$，则为近端点法。

向量$G_{1/L}(x) = L \big( x - \operatorname{prox}_{g/L}(x - \nabla f(x)/L) \big)$是@def:gdes-gradient-mapping中把$\iota_C$换成$g$后得到的梯度映射。如下所示，它恰好在$F$的最小值点处为零，$\lVert G_{1/L}(x) \rVert$是一个自然的停止判断。

## 收敛速度

分析基于一个不等式，它是@eq:nest-basic在近端步下的类似物。

设$y \in \mathbb{R}^n$，$y^+ = \operatorname{prox}_{g/L}(y - \nabla f(y)/L)$，$d = y^+ - y$。由下降引理@eq:cvxf-descent和$f$在$y$处的凸性（@eq:cvxf-first-order），对每个$x$有$f(y^+) \le f(x) + \langle \nabla f(y), y^+ - x \rangle + \frac{L}{2} \lVert d \rVert^2$。由@prop:prox-characterization得$-\nabla f(y) - L d \in \partial g(y^+)$，所以$g(y^+) \le g(x) + \langle \nabla f(y) + L d, x - y^+ \rangle$。把两个界限相加。含$\nabla f(y)$的项相互抵消，得$\langle d, x - y^+ \rangle = \langle d, x - y \rangle - \lVert d \rVert^2$。因此对所有$x$成立
$$ F(x) - F(y^+) \ge \frac{L}{2} \lVert y^+ - y \rVert^2 + L \langle y^+ - y, y - x \rangle . $$ {#eq:prox-basic}
@eq:prox-gradient的不动点是$F$的最小值点。若$y^+ = y$，则由@eq:prox-basic知对所有$x$有$F(x) \ge F(y)$。若$y$使$F$最小，则取$x = y$的@eq:prox-basic给出$0 \ge F(y) - F(y^+) \ge \frac{L}{2} \lVert y^+ - y \rVert^2$，所以$y^+ = y$。

如果$f$也是$\mu$-强凸（@def:cvxf-strongly-convex），则凸性界限获得项$\frac{\mu}{2} \lVert x - y \rVert^2$，@eq:prox-basic的右边也同样获得该项。

::: theorem thm:prox-gradient-rate (近端梯度法的收敛速度) {lean="none: Mathlib has no convergence rates for the proximal gradient method"}
设$f$为凸且L-光滑，设$g$为恰当、凸且闭合，且$x^*$最小化$F = f + g$。从$x_0 \in \operatorname{dom} g$出发运行@eq:prox-gradient。

1. $F(x_k)$的值不会增加，且对于$k \ge 1$
$$ F(x_k) - F^* \le \frac{L \lVert x_0 - x^* \rVert^2}{2k} . $$ {#eq:prox-gradient-rate}
2. 如果$f$也是$\mu$-强凸的，则$\lVert x_k - x^* \rVert^2 \le (1 - \mu/L)^k \lVert x_0 - x^* \rVert^2$。
:::

证明思路与@thm:gdes-projected-rate相同，只是把投影换成邻近算子；@exr:prox-gradient-rate-proof要求写出详细过程。

1. 令$y = x_j$应用@eq:prox-basic，得到$y^+ = x_{j+1}$。再令$x = x_j$，得到$F(x_j) - F(x_{j+1}) \ge \frac{L}{2} \lVert x_{j+1} - x_j \rVert^2$，所以函数值不增加。
2. 令$x = x^*$，配方得$\frac{L}{2} \lVert d \rVert^2 + L \langle d, x_j - x^* \rangle = \frac{L}{2} \big( \lVert x_{j+1} - x^* \rVert^2 - \lVert x_j - x^* \rVert^2 \big)$。对$j < k$求和。距离项望远镜相消，再由函数值单调不增，得到$k (F(x_k) - F^*) \le \sum_{j=1}^k (F(x_j) - F^*)$。
3. 在强凸条件下，同样一步再结合额外项$\frac{\mu}{2} \lVert x_j - x^* \rVert^2$和$F^* \le F(x_{j+1})$，得到$\lVert x_{j+1} - x^* \rVert^2 \le (1 - \mu/L) \lVert x_j - x^* \rVert^2$。

这些速率是梯度下降法在光滑函数上的速率（@thm:gdes-convex-rate，@thm:gdes-strong-rate）。$g$的角点没有代价，因为该方法从未对$g$求梯度。

## Lasso问题

以罚函数形式给出的开篇例子，正是让近端方法流行起来的问题。

::: definition def:prox-lasso (拉索)
设$A$为一个$m \times n$矩阵，$b \in \mathbb{R}^m$和$\lambda > 0$。**Lasso**问题是
$$ \text{minimize} \quad F(x) = \frac12 \lVert Ax - b \rVert^2 + \lambda \lVert x \rVert_1 . $$ {#eq:prox-lasso}
:::

::: lean def:prox-lasso
:::

R. Tibshirani于1996年提出它[@tibshirani1996]。第四章将其权重记作$\tau$，并导出其对偶形式@eq:ldual-lasso-dual。这里$f(x) = \frac12 \lVert Ax - b \rVert^2$的梯度为$A^{\mathsf T}(Ax - b)$，常数$L = \lVert A \rVert^2$是$A^{\mathsf T} A$的最大特征值。由@prop:prox-soft-thresholding可知，步长为@eq:prox-gradient。
$$ x_{k+1} = S_{\lambda/L} \Big( x_k - \frac{1}{L} A^{\mathsf T} (A x_k - b) \Big) . $$ {#eq:prox-ista}
这是ISTA，即迭代收缩阈值算法。I. Daubechies及其合作者于2004年证明了它的收敛性[@daubechies2004]。一步需要与$A$相乘一次、与$A^{\mathsf T}$相乘一次，约需$4mn$次运算。

对于$A = I$我们有$L = 1$，从任何$x_0$再走一步可得$x_1 = S_\lambda(x_0 - (x_0 - b)) = S_\lambda(b)$，即精确解。例如，$\frac12 (x - 3)^2 + \lvert x \rvert$的最小化点为$S_1(3) = 2$。

::: proposition prop:prox-lasso-zero (当lasso返回零时)
点$x = 0$是@eq:prox-lasso的解，当且仅当$\lambda \ge \lambda_{\max} = \lVert A^{\mathsf T} b \rVert_\infty$。
:::

::: proof
$F$的最小值点是@eq:prox-gradient的不动点，正如我们在@eq:prox-basic之后所示。因此，$0$是解，当且仅当步@eq:prox-ista把$0$映到$0$，即$S_{\lambda/L}(A^{\mathsf T} b / L) = 0$。由@eq:prox-soft可知，这等价于对每个$i$都有$\lvert (A^{\mathsf T} b)_i \rvert / L \le \lambda / L$。
:::

::: lean prop:prox-lasso-zero
:::

第四章从对偶得到了同一个数。寻找$\lambda$就从那里开始。

## 回溯法

常数$L$可能未知，也可能在解附近大于曲率。回溯用@alg:gdes-backtracking中的检验作用于模型，找到一个可行的步长。

::: algorithm alg:prox-ista (带回溯的近端梯度法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
$f$及其梯度，算子$\operatorname{prox}_{\lambda g}$，起始$x_0$，初始猜测$L_0 > 0$，步长因子$\eta > 1$以及步骤计数$n$。
1. 设定$x = x_0$和$L = L_0$
2. 对$k = 0, 1, \dots, n - 1$：
3. | 设$z = \operatorname{prox}_{g/L}(x - \nabla f(x)/L)$
4. | 当$f(z) > f(x) + \langle \nabla f(x), z - x \rangle + \frac{L}{2} \lVert z - x \rVert^2$时：
5. | | 设$L = \eta L$和$z = \operatorname{prox}_{g/L}(x - \nabla f(x)/L)$
6. | 设$x = z$
7. 返回 $x$
:::

第4行的检验是新点处的下降引理，这是关于$L$的一个事实，@eq:prox-basic的证明只用到了它。因此，把$L$换成$\max(L_0, \eta L)$后，@thm:prox-gradient-rate仍成立。一旦$L$达到真实常数，检验就通过，所以$L$最多增长为原来的$\lceil \log_\eta (L / L_0) \rceil$倍。对lasso，检验为$\lVert A d \rVert^2 \le L \lVert d \rVert^2$，其中$d = z - x$；函数`ISTABacktrack`计算该检验时，不会因$f$的两个接近值相减而损失精度：

```go file=examples/C4/proximal/proximal.go region=backtrack
z := p.proxStep(x, L)
d := make([]float64, len(x))
for i := range d {
    d[i] = z[i] - x[i]
}
tr.Evals++
// f(z) ≤ f(x) + ⟨∇f(x), d⟩ + (L/2)‖d‖² is ‖Ad‖² ≤ L‖d‖² for f = ½‖Ax − b‖², with no cancellation
if Ad := MulVec(p.A, d); Dot(Ad, Ad) <= L*Dot(d, d) {
    x = z
    break
}
L *= eta
```

在@sec:prox-fista的lasso上，取$L = \lVert A \rVert^2 = 2.84047$，固定步长$1/L$的ISTA需要$602$步使$F(x_k) - F^*$低于$10^{-6}$。从$L_0 = 1$开始回溯，取$\eta = 2$，停在$L = 2$，需要$423$步（`TestLassoCounts`）。较长的步长$1/2$能通过检验，因为$f$沿步$d$的曲率小于$\lVert A \rVert^2$。

## lasso路径

实践中，我们为多个 $\lambda$ 值求解 lasso，并根据其对新数据的拟合情况选择一个（@sec:prox-link-p2）。每次求解都从上一个解开始，即采用热启动。

::: algorithm alg:prox-lasso-path (Lasso路径) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
输入：$A$，$b$，权重个数$N$，比例$\theta \in (0, 1)$，容差$\varepsilon$。
1. 设定$\lambda_{\max} = \lVert A^{\mathsf T} b \rVert_\infty$、$L = \lVert A \rVert^2$和$x = 0$
2. 对$j = 0, 1, \dots, N$：
3. | 设$\lambda = \lambda_{\max} \theta^j$
4. | 从$x$出发，取此$\lambda$，对@eq:prox-lasso运行带重启的FISTA（@alg:prox-fista），直到$x$的变化小于$\varepsilon$
5. | 记录 $x_j = x$
6. 返回 $x_0, x_1, \dots, x_N$
:::

函数`LassoPath`按每块$50$步运行求解器：

```go file=examples/C4/proximal/proximal.go region=path
tr := FISTA(p, x, L, 50, true) // 50 steps from the warm start
done := Dist(tr.X, x) <= tol
x = tr.X
```

@fig:prox-lasso-path给出一个有$30$个方程和$8$个变量的问题的路径，$b = A x^\circ + 0.01 e$，其中$x^\circ = (1, 0, -1, 0, 1, 0, -1, 0)$。这里$\lambda_{\max} = 0.3463747$，在$A^{\mathsf T} b$的第$6$个位置达到（从$0$开始计数）。因此，$x_6$是第一个离开$0$的分量，与@prop:prox-lasso-zero的预测一致。

::: figure fig:prox-lasso-path {fig=c4-prox-lasso-path width=0.8}
lasso路径问题的$30$方程和$8$变量：解的各个分量相对于$\lambda$从$\lambda_{\max}$到$\lambda_{\max}/100$的值，在对数尺度上表示。在$\lambda = \lambda_{\max} 10^{-j/40}$处，分量$x_6$离开$0$至$j = 1$，然后$x_0$和$x_2$分别离开$j = 2$和$x_4$至$j = 9$。$x^\circ$的两个分量$x_1$和$x_5$在$0$条件下仅在$j = 58$和$j = 65$处进入（较弱）。分量$x_3$和$x_7$保持在$0$状态。在$\lambda_{\max}/100$处，解与$x^\circ$的距离为$0.0533$。
:::

在$x^\circ$中非零的四个分量最先出现，远早于其他分量。lasso已从$30$个含噪声的方程中找出了$x^\circ$的支撑集。

第四章的对偶给出了一个停止检验。对任意$x$，点$y = r \min(1, \lambda / \lVert A^{\mathsf T} r \rVert_\infty)$与$r = b - Ax$对@eq:ldual-lasso-dual可行，且取$\tau = \lambda$。由@thm:ldual-fenchel可知，间隙$F(x) - \langle b, y \rangle + \frac12 \lVert y \rVert^2$给出$F(x) - F^*$的上界，并趋于$0$。

::: check chk:prox-gradient
设$A$为$2 \times 2$对角矩阵，其元素为$1$和$2$，且$b = (3, 2)$和$\lambda = 1$。求$L$和$\lambda_{\max}$。从$x_0 = 0$开始运行两步@eq:prox-ista。证明第二个分量的值在一步后就是精确的，且第一个分量的误差每步缩小为原来的$\frac34$倍。
:::
