---
title: 快速迭代收缩阈值算法
---

A. Beck和M. Teboulle把Nesterov方法的动量（@def:nest-accelerated）加到近端梯度步上[@beck2009]，速率$O(1/k^2)$也随之成立。

## 方法

::: definition def:prox-fista (快速迭代软阈值算法（FISTA）)
设$F = f + g$如@eq:prox-composite所述，并设$x_0 \in \operatorname{dom} g$。**FISTA**从$y_0 = x_0$和$t_0 = 1$开始，对$k = 0, 1, 2, \dots$，令
$$ x_{k+1} = \operatorname{prox}_{g/L} \Big( y_k - \frac1L \nabla f(y_k) \Big) , \qquad t_{k+1} = \frac{1 + \sqrt{1 + 4 t_k^2}}{2} , \qquad y_{k+1} = x_{k+1} + \frac{t_k - 1}{t_{k+1}} \big( x_{k+1} - x_k \big) . $$ {#eq:prox-fista}
:::

::: lean def:prox-fista
:::

这个名字代表快速迭代收缩阈值算法。当$g = 0$时，它就是@eq:nest-agd。对lasso，第一行是@eq:prox-ista在$y_k$处的一步。因此，FISTA一步与ISTA一步需要同样次数的与$A$和$A^{\mathsf T}$的乘积，另外还要$O(n)$次运算用于动量。

::: theorem thm:prox-fista-rate (FISTA 的收敛速度) {lean="none: Mathlib has no convergence rates for accelerated methods"}
设$f$为凸且L-光滑，设$g$为恰当、凸且闭合，且$x^*$最小化$F = f + g$。则@eq:prox-fista的迭代点满足，对$k \ge 1$，
$$ F(x_k) - F^* \le \frac{2L \lVert x_0 - x^* \rVert^2}{(k + 1)^2} . $$ {#eq:prox-fista-rate}
:::

::: proof
@prop:nest-lyapunov的证明只通过不等式@eq:nest-basic用到$f$，其中步为$y^+ = y - \nabla f(y)/L$，对所有的$x$。对于步$y^+ = \operatorname{prox}_{g/L}(y - \nabla f(y)/L)$，不等式@eq:prox-basic就是把$f$换成$F$后的同一个不等式。该证明的其余部分只用到$t_k$和$y_k$的更新，而@eq:prox-fista与@eq:nest-agd共享这些更新。因此，取$v_k = F(x_k) - F^*$时，@eq:nest-energy的能量$E_k$不会增加，且$E_1 \le \lVert x_0 - x^* \rVert^2$成立。再由@thm:nest-convex-rate的证明得到@eq:prox-fista-rate。
:::

由@thm:nest-lower-convex的下界可知，由于$g = 0$属于该类，第七章模型中的任何方法在此类上的性能都无法优于阶数$1/k^2$。

与Nesterov方法一样，FISTA不是下降法：值$F(x_k)$可能上升。自适应重启（@alg:nest-restart）在值上升的每一步都去掉动量。

::: algorithm alg:prox-fista (带自适应重启的FISTA) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
$f$及其梯度，算子$\operatorname{prox}_{\lambda g}$，常数$L$，起始值$x_0$以及步数$n$。
1. 设定$x = y = x_0$和$t = 1$
2. 对于$k = 0, 1, \dots, n - 1$：
3. | 设$x^+ = \operatorname{prox}_{g/L}(y - \nabla f(y)/L)$
4. | 若$F(x^+) > F(x)$，则设$t = 1$和$y = x^+$
5. | 否则：设$t^+ = (1 + \sqrt{1 + 4t^2})/2$、$y = x^+ + \frac{t - 1}{t^+} (x^+ - x)$和$t = t^+$
6. | 设$x = x^+$
7. 返回 $x$
:::

如果没有第4行，这就是FISTA。在函数`FISTA`中，这个分支写成

```go file=examples/C4/proximal/proximal.go region=fista
if restart && fn > tr.F[len(tr.F)-1] { // F went up: forget the momentum
    tr.Restarts = append(tr.Restarts, k)
    t = 1
    copy(y, next)
} else {
    tn := (1 + math.Sqrt(1+4*t*t)) / 2
    m := (t - 1) / tn // the momentum of Nesterov's method
    for i := range y {
        y[i] = next[i] + m*(next[i]-x[i])
    }
    t = tn
}
```

速率@eq:prox-fista-rate还没有对重启方法得到证明，但重启使该方法适应解附近的强凸性。

## 一个有200个变量的lasso

设$A$为元素随机的$50 \times 200$矩阵，$x^\circ$为向量，其中$10$个元素等于$\pm 1$，其余为$0$，且$b = A x^\circ + 0.01 e$，其中$e$是小随机向量。取$\lambda = 0.1 \lambda_{\max} = 0.0600695$的lasso@eq:prox-lasso有$L = \lVert A \rVert^2 = 2.84047$，最小值为$F^* = 0.5290037$。其解$x^*$有$25$个非零分量，且$\lVert x^* \rVert = 2.24875$。方程组$Ax = b$的解集维数为$150$，1-范数项在该集合附近选出一个稀疏点。

@fig:prox-ista-fista比较了从$x_0 = 0$出发的三种方法。三种方法都远低于各自的界。ISTA最终以线性速度收敛。在解附近，它的迭代点保持同样的$25$个非零分量，它们对应的$A$的$25$列线性无关，因此$f$在这些坐标上是强凸的。FISTA更快，但没有利用这种强凸性，其间隙会振荡。重启消除了振荡，并保持了这个速度（`TestLassoCounts`）。

::: figure fig:prox-ista-fista {fig=c4-prox-ista-fista width=1}
在$200$个变量、共$50$个方程的问题中，沿$x_0 = 0$出发、步长为$1/L$的迭代序列运行，其间隙$F(x_k) - F^*$随迭代步数$k$的变化示意于图中。图中采用对数刻度。虚线分别是$L \lVert x^* \rVert^2/(2k)$给出的界@thm:prox-gradient-rate和$2L \lVert x^* \rVert^2/(k + 1)^2$给出的界@thm:prox-fista-rate。圆点标出间隙首次降到$10^{-6}$（点线）以下的步数$k$：ISTA 为$k = 602$，FISTA 为$139$，带重启的 FISTA 为$80$。FISTA 的间隙呈波浪式起伏。第一次重启发生在从$x_{51}$到$x_{52}$的那一步，重启后的方法在$k = 151$时达到$10^{-12}$。
:::

权重很重要。当$\lambda = 0.05 \lambda_{\max}$时，三种方法分别需要$880$、$155$和$97$步；当$\lambda = 0.2 \lambda_{\max}$时，它们分别需要$193$、$80$和$58$步。这里，权重越小，三种方法都越慢；@exr:prox-lasso-counts探讨其中的原因。

当$L$未知时，FISTA在点$y_k$处采用@alg:prox-ista的回退法。常数从一步到下一步不得减小，因为@prop:nest-lyapunov的证明使用了一个适用于所有步骤的$L$。于是@eq:prox-fista-rate成立，其中$\max(L_0, \eta L)$代替了$L$[@beck2009，第4节]。

::: check chk:prox-fista
计算$t_1$、$t_2$中的@eq:prox-fista，以及动量系数$(t_0 - 1)/t_1$和$(t_1 - 1)/t_2$。对于$A = I$的 lasso 问题，证明从任意$x_0$出发的 FISTA 在第$k = 1$步到达解，此后保持不变。
:::
