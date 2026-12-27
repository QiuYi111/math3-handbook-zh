---
title: 吸引平衡点
---

对于线性系统$\mathbf{y}' = A\mathbf{y}$，当且仅当$A$的每个特征值实部都为负时，所有解都趋向于$\mathbf{0}$。@prop:stability对可对角化的矩阵证明了这一点，下面的证明则给出一般情形。本节证明，对$A = D\mathbf{f}(\mathbf{p})$的相同条件能使非线性系统的平衡点吸引所有从足够近处出发的解，并且以指数速率收敛。证明用一种特殊的范数来衡量到$\mathbf{p}$的距离，在这种范数下，线性流在每一时刻都缩短长度。

## 欧几里得范数可以增大

显然的方法是证明$|\mathbf{y}(t)|^2$递减。在$\mathbf{y}' = A\mathbf{y}$的一个解上，
$$ \frac{d}{dt} |\mathbf{y}|^2 = 2 \, \mathbf{y} \cdot A \mathbf{y} , $$
这不必为负，即使所有特征值均为负。对于
$$ A = \begin{pmatrix} -1 & 4 \\ 0 & -1 \end{pmatrix} $$
它的特征值是二重特征值$-1$，二次型$\mathbf{y} \cdot A\mathbf{y} = -y_1^2 + 4 y_1 y_2 - y_2^2$在对角线附近为正，例如在$(1, 1)$处其值为$2$。从$(0, 0.4)$出发的解是$\big( 1.6 \, t e^{-t}, 0.4 \, e^{-t} \big)$。它趋向于$\mathbf{0}$，但在$t = 1$时其长度为$0.607$，是初始长度的1.5倍。@fig:lzn-adapted-norm左图显示了它是如何向外穿过圆周的。解决办法是换用另一种内积，在这种内积下，向量场处处指向内部。

::: lemma lem:lzn-adapted (与之匹配的内积)
设$A$是实$n \times n$矩阵，设$\alpha$是$A$的特征值实部的最大值，并设$\varepsilon > 0$。那么$\mathbb{R}^n$上存在一个内积$(\cdot, \cdot)_*$，其范数记为$|\mathbf{y}|_* = (\mathbf{y}, \mathbf{y})_*^{1/2}$，使得
$$ (A\mathbf{y}, \mathbf{y})_* \le (\alpha + \varepsilon) \, |\mathbf{y}|_*^2 \quad \text{for all } \mathbf{y} \in \mathbb{R}^n . $$ {#eq:lzn-adapted}
:::

::: proof
论证与@lem:man-norm-near-rho中的相同。由@thm:spec-schur，$A = U T U^*$，其中$U$是酉复矩阵，$T$是上三角矩阵，其对角元$t_{ii}$是$A$的特征值。对$0 < s \le 1$，令$D = \operatorname{diag}(1, s, \dots, s^{n-1})$。那么$B = D^{-1} T D = \Lambda + N$，其中$\Lambda = \operatorname{diag}(t_{11}, \dots, t_{nn})$，且$N$的元素在$j > i$时为$s^{j-i} t_{ij}$，其余为$0$。因为$j > i$时$s^{j-i} \le s$，由柯西-施瓦茨不等式，对$\mathbf{u} \in \mathbb{C}^n$有$|N\mathbf{u}| \le s \, \|T\|_F \, |\mathbf{u}|$，其中$\|T\|_F$是$|t_{ij}|^2$之和的平方根。选取$s$，使得$s \|T\|_F \le \varepsilon$。

设 $S = U D$，因此 $A = S B S^{-1}$，并定义
$$ (\mathbf{y}, \mathbf{z})_* = \operatorname{Re} \big( (S^{-1}\mathbf{z})^* (S^{-1}\mathbf{y}) \big) \qquad (\mathbf{y}, \mathbf{z} \in \mathbb{R}^n) . $$
它对$\mathbb{R}$是双线性的且对称，并且对$\mathbf{y} \ne \mathbf{0}$有$(\mathbf{y}, \mathbf{y})_* = |S^{-1}\mathbf{y}|^2 > 0$，所以它是一个内积。对$\mathbf{y} \in \mathbb{R}^n$，令$\mathbf{u} = S^{-1}\mathbf{y}$。那么$S^{-1} A \mathbf{y} = B\mathbf{u}$，且
$$ (A\mathbf{y}, \mathbf{y})_* = \operatorname{Re} (\mathbf{u}^* \Lambda \mathbf{u}) + \operatorname{Re} (\mathbf{u}^* N \mathbf{u}) \le \sum_i \operatorname{Re}(t_{ii}) \, |u_i|^2 + |\mathbf{u}| \, |N\mathbf{u}| \le (\alpha + \varepsilon) |\mathbf{u}|^2 . $$
由于$|\mathbf{u}|^2 = |\mathbf{y}|_*^2$，这就是@eq:lzn-adapted。
:::

对于上面的矩阵，$A$已经是上三角矩阵，取$D = \operatorname{diag}(1, \frac14)$得$D^{-1} A D = \begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix}$。匹配的范数是$|\mathbf{y}|_*^2 = y_1^2 + 16 y_2^2$，且$(A\mathbf{y}, \mathbf{y})_* = -u_1^2 + u_1 u_2 - u_2^2 \le -\frac12 |\mathbf{u}|^2$，其中$\mathbf{u} = (y_1, 4y_2)$。它的水平集是@fig:lzn-adapted-norm右图中的扁椭圆，每个解都从外向内穿过它们。

::: figure fig:lzn-adapted-norm {fig=n4-lzn-adapted-norm width=1.0}
系统$\mathbf{y}' = A\mathbf{y}$，取$A = \begin{pmatrix} -1 & 4 \\ 0 & -1 \end{pmatrix}$，以及从$(0, \pm 0.4)$出发的解。左图：以$\mathbf{0}$为圆心的圆。在加粗的弧上，向量场指向外侧，解在回到圆周之前先跑到了半径$0.45$的圆外。右图：匹配范数的椭圆$y_1^2 + 16 y_2^2 = c^2$，解只能从外向内穿过它们。
:::

## 定理

::: theorem thm:lzn-attracting (吸引平衡点)
设$\mathbf{p}$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的平衡点，并假设$A = D\mathbf{f}(\mathbf{p})$的所有特征值实部都为负。设$\alpha < 0$是这些实部中最大的，且$0 < \mu < -\alpha$。那么存在$\delta > 0$和$C \ge 1$，使得对每个满足$|\boldsymbol{\xi} - \mathbf{p}| < \delta$的$\boldsymbol{\xi}$，解$\varphi_t(\boldsymbol{\xi})$对所有$t \ge 0$都存在，并且成立
$$ |\varphi_t(\boldsymbol{\xi}) - \mathbf{p}| \le C e^{-\mu t} |\boldsymbol{\xi} - \mathbf{p}| \qquad (t \ge 0) . $$ {#eq:lzn-exp-decay}
:::

::: proof
令$\varepsilon = \frac12(-\alpha - \mu) > 0$，对这个$\varepsilon$取@lem:lzn-adapted的内积，得$(A\mathbf{y}, \mathbf{y})_* \le (-\mu - \varepsilon) |\mathbf{y}|_*^2$。$\mathbb{R}^n$上的所有范数都等价，所以存在$c_1, c_2 > 0$，使得$c_1 |\mathbf{y}| \le |\mathbf{y}|_* \le c_2 |\mathbf{y}|$。由@eq:lzn-remainder，存在$\rho > 0$，使得集合$K = \{ \mathbf{p} + \mathbf{y} : |\mathbf{y}|_* \le \rho \}$包含在$W$中，并且对$|\mathbf{y}|_* \le \rho$有$|\mathbf{r}(\mathbf{y})|_* \le \varepsilon |\mathbf{y}|_*$。集合$K$是闭且有界的，所以它是紧集。

设$|\boldsymbol{\xi} - \mathbf{p}|_* < \rho$，并在其最大存在区间$[0, \omega_+)$上令$\mathbf{y}(t) = \varphi_t(\boldsymbol{\xi}) - \mathbf{p}$。在每个满足$|\mathbf{y}(t)|_* \le \rho$的时刻$t$，对$(\cdot, \cdot)_*$应用柯西-施瓦茨不等式，得
$$ \frac{d}{dt} |\mathbf{y}|_*^2 = 2 (A\mathbf{y}, \mathbf{y})_* + 2 (\mathbf{r}(\mathbf{y}), \mathbf{y})_* \le 2(-\mu - \varepsilon) |\mathbf{y}|_*^2 + 2 \varepsilon |\mathbf{y}|_*^2 = -2\mu |\mathbf{y}|_*^2 . $$
所以，在每个满足$|\mathbf{y}|_* \le \rho$的区间$[0, t_1]$上，$e^{2\mu t} |\mathbf{y}(t)|_*^2$都不增加，且在该区间上有$|\mathbf{y}(t)|_* \le e^{-\mu t} |\mathbf{y}(0)|_*$。

解永远不会到达$K$的边界。如果$t_1$是首次出现$|\mathbf{y}(t_1)|_* = \rho$的时刻，那么由对$[0, t_1]$的估计可得$|\mathbf{y}(t_1)|_* \le |\mathbf{y}(0)|_* < \rho$。所以对所有$t \in [0, \omega_+)$有$\varphi_t(\boldsymbol{\xi}) \in K$。如果$\omega_+$有限，点$(t, \varphi_t(\boldsymbol{\xi}))$会一直留在紧集$[0, \omega_+] \times K$中，这与@thm:exu-blowup矛盾。所以$\omega_+ = \infty$，并且对所有$t \ge 0$有$|\mathbf{y}(t)|_* \le e^{-\mu t} |\mathbf{y}(0)|_*$。由范数的等价性，$|\mathbf{y}(t)| \le c_1^{-1} |\mathbf{y}(t)|_* \le (c_2/c_1) e^{-\mu t} |\mathbf{y}(0)|$。所以取$C = c_2 / c_1$和$\delta = \rho / c_2$时定理成立，因为$|\boldsymbol{\xi} - \mathbf{p}| < \delta$蕴含$|\boldsymbol{\xi} - \mathbf{p}|_* < \rho$。
:::

速率是低于$-\alpha$（即线性流的速率）的任意$\mu$。一般而言它不能是$-\alpha$本身：对于如上$A$的$\mathbf{y}' = A\mathbf{y}$，解的行为像$t e^{-t}$，而不像$e^{-t}$。如果$A$在$\mathbb{C}$上可对角化，那么引理证明中的$N = 0$，且其中的$\varepsilon$可取为$0$。另一种证明用一个二次型$\mathbf{y}^\mathsf{T} P \mathbf{y}$代替$|\mathbf{y}|_*^2$，并配有求解$A^\mathsf{T} P + P A = -I$的矩阵$P$。@exr:lzn-quadratic-form实现了这一做法，第 10 章将其发展为 Lyapunov 函数方法。

在例子中，竞争物种的平衡点$(3, 0)$和$(0, 2)$以任何速率$\mu < 1$吸引附近的点，取$c = \frac12$时摆的底部平衡点$(0, 0)$以任何速率$\mu < \frac14$吸引附近的点。竞争物种的平衡点$(0, 0)$的特征值是$3$和$2$，时间反向得到相反的结论。

::: proposition prop:lzn-repelling (排斥平衡点)
设$\mathbf{p}$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的平衡点，且假设$A = D\mathbf{f}(\mathbf{p})$的所有特征值的实部均为正数。设$0 < \mu$小于所有这些实部。则存在$\delta > 0$和$C \ge 1$，使得对$|\boldsymbol{\xi} - \mathbf{p}| < \delta$，解$\varphi_t(\boldsymbol{\xi})$对所有$t \le 0$均存在，且满足$|\varphi_t(\boldsymbol{\xi}) - \mathbf{p}| \le C e^{\mu t} |\boldsymbol{\xi} - \mathbf{p}|$（当$t \le 0$时）。每一个初始值为$\boldsymbol{\xi} \ne \mathbf{p}$的解，都会在某个时刻$t > 0$离开以$\mathbf{p}$为中心、半径为$\delta$的球域。
:::

::: proof
如果$\mathbf{x}(t)$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的解，那么$\mathbf{x}(-t)$是$\mathbf{x}' = -\mathbf{f}(\mathbf{x})$的解。因此，$-\mathbf{f}$的流是$\psi_t = \varphi_{-t}$。点$\mathbf{p}$是$-\mathbf{f}$的平衡点，其雅可比矩阵为$-A$，特征值是$-\lambda$，实部小于$-\mu$。@thm:lzn-attracting对$-\mathbf{f}$给出第一个结论。对于第二个结论，假设$|\varphi_t(\boldsymbol{\xi}) - \mathbf{p}| < \delta$对所有$t \ge 0$在存在区间内成立。那么由@thm:exu-blowup可知，该区间包含$[0, \infty)$。对每个$t \ge 0$，点$\boldsymbol{\eta} = \varphi_t(\boldsymbol{\xi})$在该球内，且$\boldsymbol{\xi} = \varphi_{-t}(\boldsymbol{\eta})$。第一个结论给出$|\boldsymbol{\xi} - \mathbf{p}| \le C e^{-\mu t} |\boldsymbol{\eta} - \mathbf{p}| \le C \delta e^{-\mu t}$。当$t \to \infty$时，这迫使$\boldsymbol{\xi} = \mathbf{p}$。
:::

若一个特征值具有正实部、另一个具有负实部，如同在鞍点的情况，上述结论均不适用。靠近$\mathbf{p}$的一些解趋向于它，而另一些则远离。@sec:lzn-hartman-grobman和@sec:lzn-stable-manifold描述了这两种情形。@exr:lzn-unstable-not-stable表明，只要有一个特征值具有正实部，就有一些解会离开。

::: check chk:lzn-attracting
1. @thm:lzn-attracting是否适用于$x' = -x + y^2$、$y' = -2y + x^2$的原点？以什么速率适用？
2. 对于$A = \begin{pmatrix} -1 & 4 \\ 0 & -1 \end{pmatrix}$，求$|e^{tA} (0, 1)|$在$t \ge 0$条件下的最大值。
3. 为什么@thm:lzn-attracting没有说明@ex:lzn-predator-prey中捕食者-猎物系统的平衡点$(1, 1)$？
:::
