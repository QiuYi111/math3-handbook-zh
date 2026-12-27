---
title: 练习
---

::: exercise exr:lzn-jacobians {level=1}
找出每个系统的所有平衡点，求出每个平衡点处的雅可比矩阵，以及线性化在该点的类型（@thm:lsys-classification）。

1. $x' = y$, $y' = x - x^3$.
2. $x' = x(2 - x - y)$, $y' = y(x - 1)$.
3. $x' = y - x^2$, $y' = x - y$.
:::

::: exercise exr:lzn-damped-pendulum {level=1}
对于单摆 @eq:lzn-pendulum（$c \ge 0$），求出每个平衡点 $(k\pi, 0)$、$k \in \mathbb{Z}$ 处的线性化，以及它在 $c = 0$、$0 < c < 2$、$c = 2$、$c > 2$ 时的类型。哪些平衡点是双曲的？
:::

::: exercise exr:lzn-hyperbolic {level=1}
原点是一个双曲平衡点吗？如果是，@thm:lzn-hartman-grobman对此有何说明？

1. $x' = -x + y^2$, $y' = -2y + x^2$.
2. $x' = y$, $y' = -x^3 - y$.
3. 将$x' = x(1 - y)$、$y' = y(x - 1)$ 中的原点换成平衡点$(1, 1)$。
4. $x' = \sin(x + y)$, $y' = e^x - 1$.
:::

::: exercise exr:lzn-lotka-volterra {level=1}
洛特卡-沃尔泰拉捕食者-猎物系统，正常数为$a$、$b$、$c$、$d$，方程为$x' = x(a - b y)$、$y' = y(-c + d x)$。

1. 在闭合象限内找出两个平衡点及其线性化。
2. 证明该象限内的平衡点不是双曲的。
3. 证明$H(x, y) = d x - c \ln x + b y - a \ln y$在开象限内的解上是常数。第11章用$H$证明那里的轨道是闭曲线。
:::

::: exercise exr:lzn-competition-rates {level=2}
两个物种根据$x' = x(1 - x - a y)$、$y' = y(1 - b x - y)$竞争，具有$a, b > 0$和$ab \ne 1$。

1. 找出轴上的平衡点及其类型。
2. 证明：当且仅当$1 - a$和$1 - b$都与$1 - ab$同号时，象限内部存在平衡点$(x^*, y^*)$，并求出它。
3. 证明其雅可比矩阵的迹为$-(x^* + y^*)$，行列式为$x^* y^* (1 - ab)$。
4. 在$a = b = \frac12$时和在$a = b = 2$时分别对它分类。哪种情况下两个物种可以共存？
:::

::: exercise exr:lzn-sir-threshold {level=2}
考虑 SIR 模型@eq:lzn-sir，其中$\rho = \gamma / \beta$，初始值为$(S_0, I_0)$，且$S_0, I_0 > 0$。

1. 若$S_0 > \rho$，则$I$的最大值为$I_{\max} = I_0 + S_0 - \rho \ln S_0 - \rho + \rho \ln \rho$。
2. 证明$I(t) \to 0$，并证明$S(t)$趋向于一个极限$S_\infty > 0$，该极限满足$S_\infty - \rho \ln S_\infty = I_0 + S_0 - \rho \ln S_0$。
3. 对于$\beta = 0.5$、$\gamma = 0.2$、$S_0 = 0.99$和$I_0 = 0.01$，计算$I_{\max}$和$S_\infty$，后者采用牛顿法。
:::

::: exercise exr:lzn-stable-manifold {level=2}
考虑 $x' = x$, $y' = -y + x^2$。

1. 在$(x(0), y(0)) = (x_0, y_0)$条件下求解该方程组。
2. 求原点的稳定集和不稳定集，并验证它们与特征向量线相切。
3. 找出形式为$\mathbf{h}(x, y) = (x, y + c x^2)$的共轭，将系统与其线性化之间联系起来。
:::

::: exercise exr:lzn-hopf-polar {level=2}
1. 用$r(0) = r_0 > 0$解$r' = \mu r - r^3$，求$\mu > 0$。提示：$w = r^{-2}$满足一个线性方程。证明$r(t) \to \sqrt\mu$。
2. 对于亚临界系统 $r' = \mu r + r^3$，$\theta' = 1$，在 $\mu < 0$条件下，求出周期轨道，并证明该轨道内部的解趋于 $\mathbf{0}$，轨道外部的解无界。
3. 在$\mu > 0$所示的亚临界系统中会发生什么？
:::

::: exercise exr:lzn-saddle-node {level=2}
考虑 @eq:lzn-saddle-node 在 $r = 0$，即 $x' = -x^2$，$y' = -y$。

1. 解这个方程组。
2. 求$\mathbf{0}$的稳定集，并证明某些从$\mathbf{0}$附近任意接近出发的解是无界的。
3. 绘制相图，并与$r < 0$和$r > 0$的相图进行比较。
:::

::: exercise exr:lzn-flow-derivative {level=2}
对于@eq:lzn-quadratic-saddle，对每一个$\boldsymbol{\xi} = (x_0, y_0)$利用解公式计算$D\varphi_t(\boldsymbol{\xi})$。验证它在$\boldsymbol{\xi} = \mathbf{0}$处为$e^{tA}$，并在$\boldsymbol{\xi} = (1, 0)$处满足变分方程$X' = D\mathbf{f}(\varphi_t(\boldsymbol{\xi})) X$，且满足$X(0) = I$。
:::

::: exercise exr:lzn-compute {level=2 compute=true}
编程实现@alg:lzn-unstable-manifold，或使用 Go 包`manifold`，用来求解阻尼杜芬方程$x' = y$、$y' = x - x^3 - \delta y$，其中$\delta = 0.1$。

1. 求鞍点$\mathbf{0}$处的特征值和单位特征向量。
2. 计算向右延伸的不稳定流形分支。求该分支在$x$中的前两个转折点、它在第一个转折点处$H = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$的值，以及该分支的终点。
3. 计算从左侧进入的稳定流形分支，从$-\varepsilon \mathbf{v}_s$出发并反向积分。求它与轴$y = 0$的前三次交点。
4. 用$\delta = 0$检验你的程序；此时向右的不稳定分支到达$x = \sqrt 2$。
:::

::: exercise exr:lzn-lean {level=2 lean=true}
无阻尼摆的向量场为$\mathbf{f}(x_1, x_2) = (x_2, -\sin x_1)$。在 Lean 中用`HasFDerivAt`和`fderiv`证明：它在$(0, 0)$处的导数是线性映射$(y_1, y_2) \mapsto (y_2, -y_1)$，该映射的矩阵为$\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$。
:::

::: lean exr:lzn-lean
:::

::: exercise exr:lzn-quadratic-form {level=3}
设实矩阵$A$的所有特征值的实部均为负。

1. 证明$P = \int_0^\infty e^{t A^\mathsf{T}} e^{tA} \, dt$收敛且对称正定，以及$A^\mathsf{T} P + P A = -I$。
2. 设$\mathbf{f}(\mathbf{p} + \mathbf{y}) = A\mathbf{y} + \mathbf{r}(\mathbf{y})$如@eq:lzn-remainder所示，且$V(\mathbf{y}) = \mathbf{y}^\mathsf{T} P \mathbf{y}$。证明在具有小$|\mathbf{y}|$的解上，有$\frac{d}{dt} V(\mathbf{y}(t)) \le -\frac12 |\mathbf{y}(t)|^2$，并推导出@thm:lzn-attracting，其收敛速度为$\mu > 0$。
3. 通过求解$A^\mathsf{T} P + P A = -I$求$A = \begin{pmatrix} -1 & 4 \\ 0 & -1 \end{pmatrix}$的$P$。
:::

::: exercise exr:lzn-unstable-not-stable {level=3}
设$\mathbf{p}$是一个平衡点，且$A = D\mathbf{f}(\mathbf{p})$有一个实部为正的特征值。证明存在$\delta > 0$，使得$\mathbf{p}$的每个邻域内都有一个点，其解会离开以$\mathbf{p}$为中心、半径为$\delta$的球。提示：写成$\mathbb{R}^n = E_+ \oplus E_-$，其中$E_+$对应于实部为正的特征值（@thm:jor-decomposition）；在两部分上分别使用适配的内积，并研究$V = |\mathbf{u}|_*^2 - |\mathbf{v}|_*^2$在$\mathbf{y} = \mathbf{u} + \mathbf{v}$处的变化。
:::

::: exercise exr:lzn-sinks-conjugate {level=3}
设 $B = \begin{pmatrix} -1 & -4 \\ 4 & -1 \end{pmatrix}$，设 $R(\theta)$为角度 $\theta$的旋转。

1. 证明 $e^{tB} = e^{-t} R(4t)$。
2. 证明 $\mathbf{h}(\mathbf{y}) = R(-4 \ln |\mathbf{y}|) \mathbf{y}$ 对于 $\mathbf{y} \ne \mathbf{0}$、$\mathbf{h}(\mathbf{0}) = \mathbf{0}$ 是 $\mathbb{R}^2$ 与 $\mathbf{h}(e^{-t}\mathbf{y}) = e^{tB} \mathbf{h}(\mathbf{y})$ 之间的同胚。因此，稳定节点 $\mathbf{y}' = -\mathbf{y}$ 与稳定焦点 $\mathbf{y}' = B\mathbf{y}$ 在拓扑上是共轭的。
3. 证明$\mathbf{h}$在$\mathbf{0}$处不可导。
:::

::: exercise exr:lzn-unstable-manifold {level=3}
考虑 $x' = -x + y^2$, $y' = y$。

1. 求原点的不稳定集和稳定集。
2. 把时间反向，并交换$x$与$y$的名称。证明新系统具有形式@eq:lzn-planar-saddle，且其稳定集是旧系统的不稳定集交换坐标后的结果。为什么@prop:lzn-planar-saddle不能直接适用？加什么样的截断能使其适用？
3. 求一个与线性化之间的光滑共轭。
:::

::: exercise exr:lzn-hartman-paper {level=4 source=hartman1960}
兰兰的文章@hartman1960证明了如今以他和格罗布曼命名的定理。它首先证明了一个关于映射$\mathbf{x} \mapsto A\mathbf{x} + \mathbf{F}(\mathbf{x})$的引理，该映射在$\mathbb{R}^n$上具有一个没有模为$1$的特征值的矩阵$A$，并且其扰动$\mathbf{F}$具有很小的利普希茨常数，然后过渡到微分方程。

1. 阅读引理，列出其关于 $A$ 和 $\mathbf{F}$ 的假设。证明如果 $\mathbf{y}' = A\mathbf{y}$ 是双曲的，则 $e^{A}$ 没有模为 $1$ 的特征值。
2. 说明@sec:lzn-stable-manifold中那样的截断如何把$\mathbf{x}' = A\mathbf{x} + \mathbf{r}(\mathbf{x})$的时间$1$映射变成一个可应用该引理的映射。
3. 设$\varphi_t$是$\mathbb{R}^n$上的流，$\mathbf{h}$是一个同胚，满足$\mathbf{h} \circ \varphi_1 = e^{A} \circ \mathbf{h}$。证明$\mathbf{H}(\mathbf{x}) = \int_0^1 e^{-sA} \mathbf{h}(\varphi_s(\mathbf{x})) \, ds$对所有$t$都满足$\mathbf{H} \circ \varphi_t = e^{tA} \circ \mathbf{H}$。若形如$I + \mathbf{u}$、其中$\mathbf{u}$有界连续的共轭唯一，则证明$\mathbf{H} = \mathbf{h}$。
4. @eq:lzn-quadratic-saddle与其线性化之间的共轭是光滑的，而@exr:lzn-sinks-conjugate的共轭不是。后者的共轭能否换成一个光滑的？
:::

::: exercise exr:lzn-kermack-paper {level=4 source=kermack1927}
Kermack 和 McKendrick [@kermack1927] 用$x$、$y$和$z$表示易感人数、感染人数和移除人数，感染率记为$\kappa$，移除率记为$l$。

1. 求出在恒定速率情况下的$\frac{dx}{dt}$、$\frac{dy}{dt}$和$\frac{dz}{dt}$的方程，并将其与@eq:lzn-sir联系起来。它们的阈值密度在@ex:lzn-sir中$\rho$的记号下是什么？
2. 他们证明，如果初始密度超过阈值一个很小的量$n$，那么疫情会将其降低到阈值下方约相同的量。从@exr:lzn-sir-threshold中的$S_\infty$方程出发，对$I_0 \to 0$并取小的$n = S_0 - \rho$进行推导。
3. 他们用$\frac{dz}{dt} = 890 \operatorname{sech}^2(0.2 t - 3.4)$拟合了 1905-06 年孟买鼠疫的每周死亡人数。从$t = 0$起计算预测的死亡总数。
:::
