---
title: 交替方向乘子法（ADMM）
---

近端梯度法需要一个光滑部分和一个具有简单近端算子的部分。许多问题包含两个非光滑部分，或者某个部分仅在其他变量上易于处理。设
$$ \text{minimize} \quad f(x) + g(z) \quad \text{subject to} \quad Ax + Bz = c , $$ {#eq:prox-admm-problem}
其中$x \in \mathbb{R}^n$，$z \in \mathbb{R}^m$，矩阵$A$和$B$都有$p$行，$c \in \mathbb{R}^p$，且$f$和$g$都是正常、凸且闭的函数。lasso 就是一个例子：$f(x) = \frac12 \lVert Dx - b \rVert^2$，把数据矩阵改称为$D$，$g(z) = \lambda \lVert z \rVert_1$，约束为$x - z = 0$。

## 方法

第9章在@eq:prox-admm-problem的拉格朗日函数中加上一个惩罚项，对$\rho > 0$，得到增广拉格朗日函数
$$ \mathcal{L}_\rho(x, z, y) = f(x) + g(z) + \langle y, Ax + Bz - c \rangle + \frac{\rho}{2} \lVert Ax + Bz - c \rVert^2 . $$ {#eq:prox-augmented}
第9章的乘子法对$x$和$z$联合最小化$\mathcal{L}_\rho$，然后按残差的$\rho$倍更新乘子$y$。联合最小化与原来的问题一样难。ADMM 改为对两个块各扫描一次，以此替代联合最小化。

::: definition def:prox-admm (交替方向乘子法（ADMM）)
**交替方向乘子法**从$z_0$和$y_0$出发，对$k = 0, 1, 2, \dots$，令
$$ \begin{aligned} x_{k+1} &= \operatorname*{argmin}_x \mathcal{L}_\rho(x, z_k, y_k) , \\ z_{k+1} &= \operatorname*{argmin}_z \mathcal{L}_\rho(x_{k+1}, z, y_k) , \\ y_{k+1} &= y_k + \rho (A x_{k+1} + B z_{k+1} - c) . \end{aligned} $$ {#eq:prox-admm}
:::

::: lean def:prox-admm
:::

ADMM 源于20世纪70年代中期 [@glowinski1975; @gabay1976]。其中$y$的更新就是乘子法中的更新。@eq:prox-augmented的线性项和二次项合并成一个平方项。

::: proposition prop:prox-scaled-admm (标度形式)
令$u_k = y_k / \rho$。则@eq:prox-admm变为
$$ \begin{aligned} x_{k+1} &= \operatorname*{argmin}_x \Big( f(x) + \frac{\rho}{2} \lVert Ax + Bz_k - c + u_k \rVert^2 \Big) , \\ z_{k+1} &= \operatorname*{argmin}_z \Big( g(z) + \frac{\rho}{2} \lVert Ax_{k+1} + Bz - c + u_k \rVert^2 \Big) , \\ u_{k+1} &= u_k + A x_{k+1} + B z_{k+1} - c . \end{aligned} $$ {#eq:prox-admm-scaled}
:::

::: proof
对任意向量$r$，$\langle y, r \rangle + \frac{\rho}{2} \lVert r \rVert^2 = \frac{\rho}{2} \lVert r + u \rVert^2 - \frac{\rho}{2} \lVert u \rVert^2$，其中$u = y/\rho$。取$r = Ax + Bz - c$。最后一项与$x$和$z$都无关，所以两次最小化不变。把$y$的更新式两边除以$\rho$。
:::

::: lean prop:prox-scaled-admm
:::

向量$u_k$是残差的累加和：$u_k = u_0 + \sum_{j=1}^k r_j$，其中$r_j = Ax_j + Bz_j - c$。当$A = I$、$B = -I$、$c = 0$时，两次最小化都是近端步骤：$x_{k+1} = \operatorname{prox}_{f/\rho}(z_k - u_k)$和$z_{k+1} = \operatorname{prox}_{g/\rho}(x_{k+1} + u_k)$。所以，ADMM 只需要$f$和$g$的近端算子，不需要梯度。

## 收敛性

该方法需要两个量作为停止判据。原始残差$r_k = Ax_k + Bz_k - c$衡量约束违反的程度。对偶残差$s_k = \rho A^{\mathsf T} B (z_k - z_{k-1})$衡量关于$x$的最优性条件：由$x_{k+1}$的最小性可知，向量$-A^{\mathsf T} y_{k+1} + s_{k+1}$是$f$在$x_{k+1}$处的次梯度，而在解处它应为$-A^{\mathsf T} y_{k+1}$。关于$z$的条件在每一步后都成立：$-B^{\mathsf T} y_{k+1} \in \partial g(z_{k+1})$。

::: theorem thm:prox-admm-convergence (ADMM 的收敛性) {lean="none: Mathlib has no convergence results for the ADMM method"}
设$f$和$g$是正常、凸且闭的函数，@eq:prox-admm中的两个最小化问题都有解，@eq:prox-admm-problem的拉格朗日函数$\mathcal{L}_0$有鞍点$(x^*, z^*, y^*)$。那么对任意$\rho > 0$，当$k \to \infty$时：

1. 残差趋向于 $0$：$r_k \to 0$ 和 $s_k \to 0$；
2. 函数值趋于最优值：$f(x_k) + g(z_k) \to p^* = f(x^*) + g(z^*)$；
3. 乘数$y_k$趋近于对偶问题的一个解。
:::

证明分两步，细节取自 S. Boyd 等人 [@boyd2011，附录A]。

1. 写出第$k$步中两个最小化问题的最优性条件以及鞍点条件，再结合次微分的单调性（@sec:prox-moreau）。由此得到能量$V_k = \frac{1}{\rho} \lVert y_k - y^* \rVert^2 + \rho \lVert B(z_k - z^*) \rVert^2$满足$V_{k+1} \le V_k - \rho \lVert r_{k+1} \rVert^2 - \rho \lVert B(z_{k+1} - z_k) \rVert^2$。
2. 对$k$求和。$\lVert r_k \rVert^2$与$\lVert B(z_{k+1} - z_k) \rVert^2$的和有限，所以这些项趋于$0$，$s_k$也一样。用$r_k$、$s_k$和$y_k$表示$f(x_k) + g(z_k) - p^*$的两个上界给出这些值。由于$V_k$有界，序列$y_k$有界，且它的每个极限点都是对偶最优的。再用同样的能量函数论证，可得整个序列收敛。

能量$V_k$所起的作用，相当于$E_k$中的@prop:nest-lyapunov。定理对每个$\rho$都成立，但收敛速度随$\rho$而变。实际中，ADMM 在几十步内就能达到中等精度，此后便慢下来。

::: algorithm alg:prox-admm (ADMM 的缩放形式) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
输入：问题@eq:prox-admm-problem，求解@eq:prox-admm-scaled中两个最小化问题的求解器，参数$\rho > 0$，容差$\varepsilon$，步数$n$。
1. 令$z = z_0$，$u = 0$
2. 对于$k = 0, 1, \dots, n - 1$：
3. | 令$x = \operatorname{argmin}_x \big( f(x) + \frac{\rho}{2} \lVert Ax + Bz - c + u \rVert^2 \big)$
4. | 令$z^- = z$，$z = \operatorname{argmin}_z \big( g(z) + \frac{\rho}{2} \lVert Ax + Bz - c + u \rVert^2 \big)$
5. | 令$r = Ax + Bz - c$，$s = \rho A^{\mathsf T} B (z - z^-)$，$u = u + r$
6. | 若 $\lVert r \rVert \le \varepsilon$ 且 $\lVert s \rVert \le \varepsilon$：返回 $x$、$z$ 和 $y = \rho u$
7. 返回 $x$、$z$ 和 $y = \rho u$
:::

## lasso 与一致性问题

*lasso。* 取$f(x) = \frac12 \lVert Dx - b \rVert^2$，$g(z) = \lambda \lVert z \rVert_1$，约束为$x - z = 0$，则@eq:prox-admm-scaled的步骤为
$$ x_{k+1} = (D^{\mathsf T} D + \rho I)^{-1} \big( D^{\mathsf T} b + \rho (z_k - u_k) \big) , \qquad z_{k+1} = S_{\lambda/\rho}(x_{k+1} + u_k) , \qquad u_{k+1} = u_k + x_{k+1} - z_{k+1} . $$
第一个是@eq:prox-quadratic。矩阵$D^{\mathsf T} D + \rho I$是正定的，只需做一次 Cholesky 分解，就能用于所有步骤。函数`ADMMLasso`的循环体为

```go file=examples/C4/proximal/proximal.go region=admm
r := make([]float64, nv)
for i := range r {
    r[i] = atb[i] + rho*(z[i]-u[i])
}
x = cholSolve(C, r) // minimize f(x) + (ρ/2)‖x − z + u‖²
zold := z
v := make([]float64, nv)
for i := range v {
    v[i] = x[i] + u[i]
}
z = SoftVec(v, p.Lam/rho) // minimize g(z) + (ρ/2)‖x − z + u‖²
for i := range u {
    u[i] += x[i] - z[i] // the scaled multiplier collects the residual
}
```

对@sec:prox-fista中取$\rho = 1$的 lasso，ADMM 经过$403$步后，两个残差都降到$10^{-6}$以下，得到的解与 FISTA 找到的解相同（`TestLassoCounts`）。ADMM 每一步用一个$200 \times 200$的 Cholesky 因子求解，约需$2 \cdot 200^2$次运算；FISTA 一步需要$4 \cdot 50 \cdot 200$次运算。这里 FISTA 是更好的选择。

*一致性。* 设$N$个代理各持有一部分数据$f_i(x) = \frac12 \lVert A_i x - b_i \rVert^2$，要求在不搬移数据的情况下最小化$\sum_i f_i(x)$。给每个代理一份自己的副本$x_i$，并加上约束$x_i = z$。在标度形式下，每个代理在自己的数据上最小化$f_i(x_i) + \frac{\rho}{2} \lVert x_i - z_k + u_{i,k} \rVert^2$，中心把$z_{k+1}$设为各$x_{i,k+1} + u_{i,k}$的均值，每个代理再把$x_{i,k+1} - z_{k+1}$加到$u_{i,k}$上。代理之间只交换长度为$n$的向量。原始残差汇集了所有的$x_i - z$，对偶残差为$\rho \sqrt{N} \lVert z_{k+1} - z_k \rVert$。

@fig:prox-admm显示了$\rho$的影响有多大。极限$z$求解的是包含全部$50$行的堆叠最小二乘问题，精度达到测试的水平（`TestConsensus`）。当$r_k$远大于$s_k$时增大$\rho$、反之减小的调整规则，可以使两个残差保持平衡[@boyd2011，第3.4节]。

::: figure fig:prox-admm {fig=c4-prox-admm width=1}
在一致最小二乘问题上运行 ADMM：共有$N = 10$块，每块是$5 \times 3$矩阵$A_i$和向量$b_i$，从$z = u_i = 0$出发。(a) 当$\rho = 1$时，原始残差$r_k$和对偶残差$s_k$随迭代步数的变化（对数刻度）。两者都在$k = 46$时降到$10^{-6}$以下。(b) 当$\rho = 0.1$、$1$和$10$时两个残差中较大者。它们分别在$k = 413$、$46$和$109$时降到$10^{-6}$以下。$\rho$较小时，各副本会长时间不一致；$\rho$较大时，则在它们拟合数据之前就迫使它们一致。
:::

*其他名称。* ADMM 是 Lions 和 Mercier [@lions1979] 提出的 Douglas–Rachford 分裂法应用于对偶问题的结果，Gabay 几年后说明了这一点。若在两次最小化中取$\rho = 0$，并对$y$的更新单独进行一步，则@eq:prox-admm的更新就是对偶上升法，即第4章中的对偶函数上的梯度法。对偶上升法要求最小化问题有唯一解，而增广项去掉了这一条件。

::: check chk:prox-admm
从$z_0 = u_0 = 0$出发，用$\rho = 1$对“在$x - z = 0$约束下，最小化$\frac12 (x - 3)^2 + \lvert z \rvert$”运行@eq:prox-admm-scaled的三步。$x_k$、$z_k$和$y_k = \rho u_k$的极限各是多少？验证$y_k$的极限是$\lvert z \rvert$在$z_k$的极限处的次梯度。
:::
