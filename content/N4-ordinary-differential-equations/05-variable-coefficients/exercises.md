---
title: 练习
---

::: exercise exr:lvar-check-fundamental {level=1}
证明$X(t) = \begin{bmatrix} t & t^2 \\ 1 & 2t \end{bmatrix}$是$\mathbf{x}' = \begin{bmatrix} 0 & 1 \\ -2/t^2 & 2/t \end{bmatrix} \mathbf{x}$在$(0, \infty)$上的一个基本矩阵。求出$\Phi(t, 1)$，并验证$\det X$的阿贝尔公式。
:::

::: exercise exr:lvar-wronskian-exp {level=1}
计算朗斯基行列式$W(e^t, e^{2t})$。找出一个具有常系数的方程$y'' + p y' + q y = 0$，使这两个函数是它的解，并对其验证@eq:lvar-abel-two。
:::

::: exercise exr:lvar-euler-cauchy-solve {level=1}
求$t^2 y'' - 3t y' + 13 y = 0$在$(0, \infty)$上的一个基本解系，并求满足$y(1) = 0$和$y'(1) = 3$的解。该解在$(0, 1]$中有多少个零点？
:::

::: exercise exr:lvar-intervals {level=1}
在哪些区间上，@thm:lvar-global在整个区间上给出解？

1. $(1 - t^2) y'' - 2t y' + 6 y = 0$. 证明 $y = 3t^2 - 1$ 在整个 $\mathbb{R}$ 上都是解。
2. $x' = (\tan t) \, x$。求所有解，并证明除$0$外，没有解能越过$t = \pi/2$。
:::

::: exercise exr:lvar-reduction {level=2}
函数$y_1 = t^2$在$(0, \infty)$上满足$t^2 y'' - 2y = 0$。用@prop:lvar-reduction求第二个解，并与@prop:lvar-euler-cauchy比较。然后用@eq:lvar-green求解$t^2 y'' - 2y = t^3$，满足$y(1) = y'(1) = 0$。
:::

::: exercise exr:lvar-sec {level=2}
用常数变易法求解$y'' + y = \sec t$在$(-\pi/2, \pi/2)$上的问题，满足$y(0) = y'(0) = 0$。当$t \to \pi/2$时，$y$和$y'$会怎样？
:::

::: exercise exr:lvar-constant-multipliers {level=2}
1. 常数矩阵$A$对每个周期$T > 0$都成立。求其在周期$T$下的单值矩阵和乘子。
2. 设$a \colon \mathbb{R} \to \mathbb{R}$是周期为$T$的连续函数，且$\bar a = \frac1T \int_0^T a$。求$x' = a(t) x$的乘数，以及@thm:lvar-floquet的因子$P(t)$和$B$。
:::

::: exercise exr:lvar-step-hill {level=2}
设$Q(t) = \omega_1^2$在$0 \le t < T/2$上，$Q(t) = \omega_2^2$在$T/2 \le t < T$上，并按周期$T$延拓，其中$\omega_1, \omega_2 > 0$。这个$Q$不连续，但分段满足$y'' + Q y = 0$的$C^1$类函数$y$具有如@sec:lvar-hill所述的性质。证明
$$ \Delta = 2 \cos\theta_1 \cos\theta_2 - \Big( \frac{\omega_1}{\omega_2} + \frac{\omega_2}{\omega_1} \Big) \sin\theta_1 \sin\theta_2 , \qquad \theta_j = \frac{\omega_j T}{2} . $$
取 $\omega_1 = 1$、$\omega_2 = 3$ 和 $T = \pi$。证明存在无界解，尽管 $Q \ge 1$ 处处成立。
:::

::: exercise exr:lvar-scalar-multiple {level=2}
设 $A(t) A(s) = A(s) A(t)$ 对所有 $s, t \in J$ 成立，且设 $B(t) = \int_s^t A(r) \, dr$ 对固定的 $s$ 成立。

1. 证明$B(t)$与$A(t)$可交换，且$\frac{d}{dt} e^{B(t)} = A(t) e^{B(t)}$。推得$\Phi(t, s) = e^{B(t)}$。
2. 将其应用于 $A(t) = a(t) C$，其中 $a$ 是一个连续函数，$C$ 是一个常数矩阵。
:::

::: exercise exr:lvar-adjoint {level=2}
证明 $\partial_s \Phi(t, s) = -\Phi(t, s) A(s)$。若 $X$ 是 @eq:lvar-homogeneous 的基本矩阵，则 $(X^{-1})^{\mathsf T}$ 是伴随系统 $\mathbf{y}' = -A(t)^{\mathsf T} \mathbf{y}$ 的基本矩阵，且对两个系统的解 $\mathbf{x}$ 和 $\mathbf{y}$，$\mathbf{y}(t) \cdot \mathbf{x}(t)$ 为常数。
:::

::: exercise exr:lvar-mathieu-compute {level=2 compute=true}
计算马丢方程在$a = 1$、$q = 0.05, 0.1, 0.2, 0.3, 0.5$下的$\Delta$，可使用`HillTrace`或任意龙格-库塔求解器。求较大的乘子$\rho$及其指数实部$\frac1\pi \ln |\rho|$，并与$q/2$比较。然后用二分法在$1$附近求$a$的两个值，使$q = 0.1$时满足$\Delta = -2$。
:::

::: exercise exr:lvar-lean {level=2 lean=true}
在 Lean 中证明：对所有实数$t$，@exr:lvar-wronskian-exp的朗斯基行列式满足$\det \begin{bmatrix} e^t & e^{2t} \\ e^t & 2e^{2t} \end{bmatrix} = e^{3t}$。
:::

::: lean exr:lvar-lean
:::

::: exercise exr:lvar-normal-form {level=3}
设$p$属于$C^1$。证明代换$y = u \exp\big(-\frac12 \int p\big)$把$y'' + p y' + q y = 0$化为
$$ u'' + \Big( q - \frac{p'}{2} - \frac{p^2}{4} \Big) u = 0 . $$
把它用于$(0, \infty)$上的贝塞尔方程$t^2 y'' + t y' + (t^2 - \nu^2) y = 0$，并求$\nu = \frac12$时的所有解。
:::

::: exercise exr:lvar-abel-direct {level=3}
1. 设$y_1$、$y_2$满足$y'' + p y' + q y = 0$。通过求导证明$W = y_1 y_2' - y_1' y_2$满足$W' = -pW$，并无需使用矩阵推导@eq:lvar-abel-two。
2. 设$y_1, \dots, y_n$满足@eq:lvar-order-n，且$g = 0$。对朗斯基行列式逐行求导，并证明$W' = -p_{n-1} W$。
:::

::: exercise exr:lvar-lyapunov-change {level=3}
设$\Phi(t) = P(t) e^{tB}$如@thm:lvar-floquet所示。

1. 证明$\mathbf{y} = P(t)^{-1}\mathbf{x}$可将@eq:lvar-homogeneous转化为$\mathbf{y}' = B\mathbf{y}$，且$P' = AP - PB$。
2. 反过来，设$Q$是$C^1$类函数，周期为$T$，且在每个$t$处可逆，设$\mathbf{x} = Q(t)\mathbf{y}$把@eq:lvar-homogeneous变为$\mathbf{y}' = C\mathbf{y}$，其中$C$是常数矩阵。证明$e^{TC}$与$M$相似。
:::

::: exercise exr:lvar-multiplier-product {level=3}
设$p$和$q$是周期为$T$的连续函数。

1. 证明$y'' + p y' + q y = 0$的乘子之积为$\exp\big(-\int_0^T p\big)$。由此可知，若$\int_0^T p < 0$成立，则该方程有无界解。
2. 证明$y = e^{-\gamma t} u$将阻尼麦克斯韦方程$y'' + 2\gamma y' + (a - 2q \cos 2t) y = 0$转化为$u$的麦克斯韦方程，其中$a - \gamma^2$替代$a$。用麦克斯韦方程的乘子表示阻尼方程的乘子，并找出所有解趋于$0$的条件。
:::

::: exercise exr:lvar-floquet-paper {level=4 source=floquet1883}
Floquet研究了阶数为$n$的单个方程，其系数具有周期$T$，以及把一个周期施加到基本解系上的线性代换。

1. 证明：对$\det(M - \rho I) = 0$的每个根$\rho$，都存在满足$y(t + T) = \rho \, y(t)$的解；并且，若这$n$个根互不相同，则每个解都是$n$个此类解之和。
2. 设$\rho = e^{\mu T}$为一个仅有单个特征向量的二重根。证明存在解$y_1$、$y_2$，满足$y_1(t + T) = \rho y_1(t)$和$y_2(t + T) = \rho y_2(t) + y_1(t)$，且存在解$y_1 = e^{\mu t} p_1(t)$、$y_2 = e^{\mu t} \big( p_2(t) + \frac{t}{\rho T} p_1(t) \big)$，其函数$p_1$、$p_2$具有周期$T$。
:::

::: exercise exr:lvar-hill-paper {level=4 source=hill1886}
希尔把$y'' + Q y = 0$的系数写成傅里叶级数$Q(t) = \sum_k \theta_k e^{2kit}$，其中$\theta_{-k} = \theta_k$，并寻找形如$y = \sum_j b_j e^{i(c + 2j)t}$的解。

1. 证明：形式解必须对所有整数$j$满足$(c + 2j)^2 b_j = \sum_k \theta_{j-k} b_k$。这个无穷线性方程组只有当一个无穷行列式为零时才有非零解。
2. 对马蒂厄方程，$\theta_0 = a$，$\theta_{\pm 1} = -q$，其余$\theta_k = 0$。取$c = 1$，只保留未知量$b_{-1}$和$b_0$，证明截断后的方程组有非零解当且仅当$a = 1 \pm q$。与@exr:lvar-mathieu-compute的值比较，并解释为什么$c = 1$位于不稳定舌的边界上。
:::
