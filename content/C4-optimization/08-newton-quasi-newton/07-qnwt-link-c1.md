---
title: 链接：方程组的牛顿法与牛顿步的求解代价
---

本章的方法求解方程$\nabla f(x) = 0$，C1 求解非线性方程，C3 求解每一步中的线性方程组。本节把三者联系起来。后面的章节不依赖本节。

## 将最小化看作方程组 {#sec:qnwt-link-systems link=C1,C3}

解方程组的牛顿法（@def:nle-newton-system）按步骤$J_F(x_k) p_k = -F(x_k)$求解$F(x) = 0$。取$F = \nabla f$时，$F$的雅可比矩阵就是 Hessian 矩阵$\nabla^2 f$，该步就是牛顿步@eq:qnwt-newton-system。所以最小化问题的牛顿法，就是解方程组$\nabla f = 0$的牛顿法。设$\nabla^2 f(x^*) \succeq \mu I$且$\nabla^2 f$满足$L$-Lipschitz 条件。则@thm:nle-newton-system成立，其中$\lVert \nabla^2 f(x^*)^{-1} \rVert \le 1/\mu$，并在半径小于$\mu/(2L)$的球内给出误差界$(2L/\mu) \lVert e_k \rVert^2$。在同一个球内，@thm:qnwt-local-quadratic给出因子$L/\mu$。

最小化引入了结构，而这些方法则利用了这一结构。

| | C1: $F(x) = 0$ | 本章：最小化 $f$ |
| --- | --- | --- |
| 矩阵 | $J_F(x)$，任意方阵 | $\nabla^2 f(x)$，对称阵 |
| 求解 | 带主元的 LU 分解，约$2n^3/3$次浮点运算 | Cholesky 分解，约$n^3/3$次浮点运算 |
| 进步的程度 | $\lVert F(x) \rVert$ | 值 $f(x)$ |
| 其他解 | 无 | 最大值和鞍点 |
| 准牛顿更新 | 布罗伊登、秩一 | BFGS、秩二、对称 |

极大值点或鞍点也满足$\nabla f = 0$。方程看不出区别，但值$f$可以。所以线搜索和信赖域检验用$f$，而正定矩阵使该步成为下降方向。

### 割线法

在一元情形，割线方程@eq:qnwt-secant就是$b_{k+1} (x_{k+1} - x_k) = f'(x_{k+1}) - f'(x_k)$。它确定了数$b_{k+1}$：即$f'$的割线斜率。步$x_{k+2} = x_{k+1} - f'(x_{k+1})/b_{k+1}$于是就是用割线法（@def:nle-secant）解$f'$。由@thm:nle-secant-order知，在$f''(x^*) > 0$的极小点附近，若$f'''$有界，其收敛阶为$(1 + \sqrt5)/2 \approx 1.618$。这是@def:nle-superlinear意义下的超线性收敛。

在有$n$个变量时，割线方程给出关于对称矩阵$n(n+1)/2$个元素的$n$个方程，所以方法必须在众多更新中做出选择。Broyden 法用于$F(x) = 0$[@broyden1965]，取 Frobenius 范数下最小的改变：
$$ B_{k+1} = B_k + \frac{(y_k - B_k s_k) s_k^{\mathsf T}}{s_k^{\mathsf T} s_k} , $$
一个不对称的秩一矩阵 [@nocedal2006，第11章]。BFGS 保持矩阵对称且正定，并且@thm:qnwt-bfgs-superlinear保持了超线性收敛。

### 牛顿步的求解代价

一个牛顿步需要 Hessian 矩阵和一次 Cholesky 分解（A1 的@alg:cholesky，C3 第3章会再讲），约需$n^3/3$次浮点运算。一个 BFGS 步需要$O(n^2)$次运算，存储$n^2$个数。一个 L-BFGS 步需要$O(mn)$次运算（@prop:qnwt-two-loop），存储$2mn$个数。取$n = 10^4$、内存$m = 10$时：

| 方法 | 每步浮点运算次数 | 存储的数值个数 |
| --- | --- | --- |
| 用 Cholesky 的牛顿法 | $3.3 \cdot 10^{11}$ | $10^8$ |
| BFGS | 约$10^9$ | $10^8$ |
| L-BFGS | 约$8 \cdot 10^5$ | $2 \cdot 10^5$ |

大的海森矩阵通常是稀疏的，例如当$f$是若干项之和，且每一项只依赖于少数几个变量时。此时，对C3作稀疏Cholesky分解所需的运算量要少得多。填充量取决于变量的排列顺序（@thm:spm-fill-path）。对于$k \times k$网格的矩阵，嵌套剖分需要$O(k^3)$次浮点运算（@thm:spm-nested-dissection-grid），即对于$n = k^2$，需要$O(n^{3/2})$次。

### 不精确牛顿法

当连稀疏分解都太昂贵时，不精确牛顿法只近似求解牛顿方程组。共轭梯度法（C3中的@alg:cgm-cg）在$\nabla^2 f(x_k) p = -\nabla f(x_k)$上迭代，并在满足以下条件时停止
$$ \lVert \nabla^2 f(x_k) p + \nabla f(x_k) \rVert \le \eta_k \lVert \nabla f(x_k) \rVert . $$ {#eq:qnwt-inexact}
若$\eta_k \to 0$，则在$x^*$附近是超线性收敛；若$\eta_k = O(\lVert \nabla f(x_k) \rVert)$，则是二次收敛[@nocedal2006，定理7.2]。共轭梯度法只需计算$\nabla^2 f(x) v$。一次矩阵向量乘积的代价大致相当于多计算一次梯度（用差分$(\nabla f(x + hv) - \nabla f(x))/h$近似，或用自动微分精确计算）。因此，海森矩阵从不显式地构造出来。内层步数取决于海森矩阵的条件数（@cor:cgm-kappa-bound）。若海森矩阵不是正定的，该方法会在出现负曲率的方向上让共轭梯度法停止[@nocedal2006，第7.1节]。

::: check chk:qnwt-link-systems
设$f(x) = x^4/4 - x$。在$f'$上，从$x_0 = 2$和$x_1 = 1.5$出发做一步割线法，再从$x_1 = 1.5$出发做一步牛顿法。然后，对$n = 10^5$和$m = 10$，比较稠密BFGS矩阵的内存占用与L-BFGS的内存占用，以双精度浮点数所占的字节数计。
:::
