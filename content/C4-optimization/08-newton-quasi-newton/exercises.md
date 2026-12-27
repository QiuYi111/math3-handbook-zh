---
title: 练习
---

::: exercise exr:qnwt-one-step {level=1}
设$f(x) = x^4 - 3x$。从$x_0 = 1$出发做一步牛顿迭代，比较$x_1$与极小值点$x^* = (3/4)^{1/3}$。是否有$f(x_1) < f(x_0)$？从$x_0 = 0$出发为什么会出问题？追踪从$x_0 = -1$出发的前几个迭代点。
:::

::: exercise exr:qnwt-quadratic-one-step {level=1}
设$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$，其中$A$是对称正定矩阵。证明：从任意$x_0$出发，经过一步牛顿迭代都会到达$x^* = A^{-1} b$。为什么这不与第7章的下界矛盾？
:::

::: exercise exr:qnwt-decrement-quadratic {level=1}
对于@exr:qnwt-quadratic-one-step中的$f$，证明牛顿减量为$\lambda(x) = \lVert Ax - b \rVert_{A^{-1}}$，其中$\lVert v \rVert_{A^{-1}}^2 = v^{\mathsf T} A^{-1} v$，并且$\lambda(x)^2/2 = f(x) - f^*$。
:::

::: exercise exr:qnwt-sqrt-diverge {level=2}
设$f(x) = \sqrt{1 + x^2}$。证明牛顿法迭代为$x_{k+1} = -x_k^3$。对哪些$x_0$，它会收敛、发散或形成循环？收敛阶是多少？@alg:qnwt-damped-newton在$\alpha = 1/4$和$\beta = 1/2$下的阻尼牛顿法，从$x_0 = 2$出发会怎样？
:::

::: exercise exr:qnwt-bfgs-positive-b {level=2}
设$B_k$为对称正定矩阵，且$s_k^{\mathsf T} y_k > 0$。由@eq:qnwt-bfgs-b出发，不借助逆的形式，证明$B_{k+1}$是正定的。利用内积$u^{\mathsf T} B_k v$的柯西-施瓦茨不等式。同时证明：对任意满足$B_{k+1} s_k = y_k$的正定矩阵$B_{k+1}$，$s_k^{\mathsf T} y_k > 0$是必要条件。
:::

::: exercise exr:qnwt-secant-one-dim {level=2}
在一元情形下，证明：步长为1且满足割线方程@eq:qnwt-secant的拟牛顿法，就是应用于$f'$的割线法（@def:nle-secant）。在什么条件下，$f$能使@thm:nle-secant-order达到阶数$(1 + \sqrt5)/2$？
:::

::: exercise exr:qnwt-sr1 {level=2}
对称秩一更新为$B_{k+1} = B_k + \dfrac{v v^{\mathsf T}}{v^{\mathsf T} s_k}$，其中$v = y_k - B_k s_k$且$v^{\mathsf T} s_k \ne 0$。

1. 证明它满足割线方程 @eq:qnwt-secant。
2. 证明它就是唯一的更新方式 $B_k + c\, u u^{\mathsf T}$。
3. 找一个一元例子，其中$b_k > 0$且$s_k y_k > 0$，结果为$b_{k+1} = y_k/s_k$；再找一个二元例子，其中$B_k = I$且$s_k^{\mathsf T} y_k > 0$，但$B_{k+1}$不是正定的。
:::

::: exercise exr:qnwt-gn-exp {level=2}
对于@sec:qnwt-gauss-newton中的模型$x_1 e^{x_2 t}$，写出$J(x)$。证明：从$(1, 0)$出发的高斯-牛顿步拟合的是$y_i$对$t_i$的回归直线。用`TestExpFit`中的数据，求出$J^{\mathsf T} J$、$J^{\mathsf T} r$和$x_1$。从$(1, -1)$出发，为什么线性模型对数据的预测如此差？
:::

::: exercise exr:qnwt-affine-decrement {level=2}
设 $g(y) = f(Ay + b)$，其中 $A$可逆，如 @prop:qnwt-affine-invariance所示，且设 $x = Ay + b$。

1. 证明牛顿减量是不变的：$\lambda_g(y) = \lambda_f(x)$。
2. 证明：@alg:qnwt-damped-newton的线搜索对$g$在$y$处选出的步长$t$，与对$f$在$x$处选出的相同，因此阻尼牛顿法也是仿射不变的。
3. 终止检验 $\lVert \nabla f(x) \rVert \le \varepsilon$ 是否不变？对哪些 $A$，$\lVert \nabla g(y) \rVert = \lVert \nabla f(x) \rVert$ 对每一个 $f$ 成立？
:::

::: exercise exr:qnwt-local-quadratic-proof {level=3}
证明 @thm:qnwt-local-quadratic。
:::

::: exercise exr:qnwt-damped-proof {level=3}
证明 @thm:qnwt-damped。
:::

::: exercise exr:qnwt-wolfe-exists-proof {level=3}
证明 @thm:qnwt-wolfe-exists。
:::

::: exercise exr:qnwt-two-loop-proof {level=3}
证明 @prop:qnwt-two-loop。
:::

::: exercise exr:qnwt-four-papers {level=4 source=broyden1970}
1970年，C. 布罗伊登、R. 弗莱彻、D. 戈德法布和D. 香诺各自发表了更新公式@eq:qnwt-bfgs-h[@broyden1970；@fletcher1970；@goldfarb1970；@shanno1970]。

1. 戈德法布用变分论证推导出它。给出以$H_{k+1}$为解的最小变化问题，并验证@eq:qnwt-bfgs-h满足$H_{k+1} y_k = s_k$。
2. 布罗伊登和弗莱彻研究了秩二更新族。证明：对每个$\phi$，$\phi B^{\mathrm{DFP}} + (1 - \phi) B^{\mathrm{BFGS}}$都满足割线方程，其中
$$ B^{\mathrm{DFP}} = (I - \sigma_k y_k s_k^{\mathsf T}) B_k (I - \sigma_k s_k y_k^{\mathsf T}) + \sigma_k y_k y_k^{\mathsf T} , \qquad \sigma_k = \frac{1}{y_k^{\mathsf T} s_k} , $$
是Davidon–Fletcher–Powell更新。哪个$\phi$值分别对应这两种更新？
3. 香诺根据矩阵的条件数来选择更新。为什么条件数良好的$H_k$是可取的？
:::

::: exercise exr:qnwt-levenberg {level=4 source=levenberg1944}
K. 莱文伯格[@levenberg1944]对高斯-牛顿步进行阻尼，D. 马夸特[@marquardt1963]给出了改变阻尼的规则。

1. 证明对步@eq:qnwt-lm，$\lVert J d(\lambda) + r \rVert$随$\lambda$增大而增大。
2. 证明：随着$\lambda$增大，$d(\lambda)$与$-\nabla f$的夹角从高斯-牛顿步对应的夹角减小到$0$。
3. 马夸特把$I$换成$D = \operatorname{diag}(J^{\mathsf T} J)$。证明当变量经过缩放$x = S z$（其中$S$是对角可逆矩阵）时，用$D$的步保持不变。
:::

::: exercise exr:qnwt-rosenbrock-counts {level=2 compute=true}
在Rosenbrock函数@eq:kkt-rosenbrock上，从$(-1.2, 1)$出发，统计用下列方法达到$\lVert \nabla f \rVert < 10^{-8}$所需的步数：

1. 带回溯的出搜索梯度下降（@alg:gdes-backtracking），取$t_0 = 1$、$\beta = 1/2$和$c = 10^{-4}$；
2. BFGS（@alg:qnwt-bfgs）搭配沃尔夫常数 $c_1 = 10^{-4}$ 和 $c_2 = 0.9$；
3. 阻尼牛顿法（@alg:qnwt-damped-newton）结合$\alpha = 10^{-4}$与$\beta = 1/2$；
4. 信赖域法（@alg:qnwt-trust-region），取$\Delta_0 = 1$、$\Delta_{\max} = 10$和$\eta = 0.1$。

也计算 BFGS 和阻尼牛顿法的$f$值。在你的机器上，哪种方法最快，为什么答案可能与步数顺序不同？
:::

::: exercise exr:qnwt-lbfgs-memory {level=2 compute=true}
在@sec:qnwt-lbfgs的逻辑回归问题上运行L-BFGS（@alg:qnwt-lbfgs），记忆长度分别为$m = 3$、$10$和$30$，从$w = 0$迭代到$\lVert \nabla f \rVert < 10^{-6}$。该问题有$N = 2000$个样本，$10\,000$个特征，每个样本有$20$个非零元素，且$\lambda = 10^{-3}$。记录步数、$f$的值和运行时间。与带回溯的梯度下降比较，并解释为什么记忆长度更大时步数更少，但时间不一定更短。
:::

::: exercise exr:qnwt-lean-newton-linear {level=2 lean=true}
对于$f(x) = ax - b$与$a \ne 0$，对方程$f(x) = 0$进行一步牛顿迭代，从每一个$x$到达根$b/a$。用Lean中的`field_simp`和`ring`证明之。
```lean
import Mathlib
theorem qnwt_newton_linear (a b x : ℝ) (ha : a ≠ 0) :
    x - (a * x - b) / a = b / a := by
  sorry
```
:::

::: lean exr:qnwt-lean-newton-linear
:::
