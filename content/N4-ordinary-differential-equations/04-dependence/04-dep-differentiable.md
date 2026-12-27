---
title: 对初值的可微依赖
---

本节证明：当$D_{\mathbf{x}} \mathbf{f}$连续时，上一节求得的导数存在。这个证明第二次使用@lem:dep-near的方法：比较两个解，但这次用线性近似，并用格朗沃尔不等式估计余项。

## 定理

设$U \subseteq \mathbb{R} \times \mathbb{R}^n$为开集，且$\mathbf{f}$与$D_{\mathbf{x}} \mathbf{f}$在$U$上连续。则$\mathbf{f}$关于$\mathbf{x}$局部利普希茨（@prop:exu-c1-lipschitz）。固定$t_0$。对满足$(t_0, \boldsymbol{\xi}) \in U$的$\boldsymbol{\xi}$，设$\mathbf{x}(t; \boldsymbol{\xi})$为满足$\mathbf{x}(t_0; \boldsymbol{\xi}) = \boldsymbol{\xi}$的最大解，并设$X(t; \boldsymbol{\xi})$为沿它的变分方程@eq:dep-variational的解。如@prop:dep-flow-continuous中所做，使$\mathbf{x}(t; \boldsymbol{\xi})$有定义的数对$(t, \boldsymbol{\xi})$组成的集合$\Omega_{t_0}$是开集。在$\mathbb{R}^{n \times n}$上我们使用算子范数。

::: theorem thm:dep-differentiable (对初值的可微依赖性)
映射$(t, \boldsymbol{\xi}) \mapsto \mathbf{x}(t; \boldsymbol{\xi})$在$\Omega_{t_0}$上属于类$C^1$，且
$$ D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi}) = X(t; \boldsymbol{\xi}) . $$ {#eq:dep-derivative}
特别地，场属于类$C^1$的自治系统，其流在$\Omega$上属于类$C^1$，并且$D\varphi_t(\boldsymbol{\xi})$是沿$t \mapsto \varphi_t(\boldsymbol{\xi})$的变分方程的解。
:::

::: proof
固定$\boldsymbol{\xi}$，记$\mathbf{x}(t) = \mathbf{x}(t; \boldsymbol{\xi})$，$A(t) = D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}(t))$，$X(t) = X(t; \boldsymbol{\xi})$。设$t_1 > t_0$位于最大区间内。$t_1 < t_0$的情形可通过如前所述的时间反演得到。

*第1步：求导数。* 按@lem:dep-near的证明中那样，取$r$、$K_r$、$L$和$\delta$，并令$C = e^{L(t_1 - t_0)}$。当$\lVert \mathbf{h} \rVert < \delta$时，解$\mathbf{y}(t) = \mathbf{x}(t; \boldsymbol{\xi} + \mathbf{h})$在$[t_0, t_1]$上存在，且$\lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert \le C \lVert \mathbf{h} \rVert$。映射$D_{\mathbf{x}} \mathbf{f}$在紧集$K_r$上连续，因此在该紧集上有界：范数不超过某个$M > 0$；并且它在该紧集上一致连续（@thm:uniform-continuity-rn）。令$\eta > 0$，取$\rho \in (0, r]$，使得当$\lVert \mathbf{u} - \mathbf{x}(t) \rVert < \rho$时$\lVert D_{\mathbf{x}} \mathbf{f}(t, \mathbf{u}) - D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}(t)) \rVert \le \eta$。

设$\lVert \mathbf{h} \rVert < \min(\delta, \rho / C)$，并令
$$ \mathbf{r}(t) = \mathbf{y}(t) - \mathbf{x}(t) - X(t) \mathbf{h} . $$
则$\mathbf{r}(t_0) = \boldsymbol{\xi} + \mathbf{h} - \boldsymbol{\xi} - \mathbf{h} = \mathbf{0}$，并且
$$ \mathbf{r}' = \mathbf{f}(t, \mathbf{y}) - \mathbf{f}(t, \mathbf{x}) - A(t) X(t) \mathbf{h} = \big[ \mathbf{f}(t, \mathbf{y}) - \mathbf{f}(t, \mathbf{x}) - A(t)(\mathbf{y} - \mathbf{x}) \big] + A(t) \mathbf{r} . $$
对固定的$t$，映射$\mathbf{g}(\mathbf{u}) = \mathbf{f}(t, \mathbf{u}) - A(t) \mathbf{u}$在球$B(\mathbf{x}(t), \rho)$上的导数为$D_{\mathbf{x}} \mathbf{f}(t, \mathbf{u}) - D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}(t))$，其范数至多为$\eta$。该球是凸的，且包含$\mathbf{x}(t)$和$\mathbf{y}(t)$。因此由@cor:chain-convex-lipschitz知，方括号内式子的范数至多为$\eta \lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert \le \eta C \lVert \mathbf{h} \rVert$。从$t_0$积分：
$$ \lVert \mathbf{r}(t) \rVert \le \int_{t_0}^t \big( M \lVert \mathbf{r}(s) \rVert + \eta C \lVert \mathbf{h} \rVert \big) \, ds . $$
用常数$0$、$M$和$\eta C \lVert \mathbf{h} \rVert$代入@cor:dep-gronwall-affine得
$$ \lVert \mathbf{r}(t) \rVert \le \frac{\eta C}{M} \big( e^{M(t_1 - t_0)} - 1 \big) \lVert \mathbf{h} \rVert \qquad (t_0 \le t \le t_1) . $$
$\lVert \mathbf{h} \rVert$前面的因子可由$\eta$的选取取得任意小。所以当$\mathbf{h} \to \mathbf{0}$时$\mathbf{r}(t) / \lVert \mathbf{h} \rVert \to \mathbf{0}$，且对$t \in [t_0, t_1]$一致。这就是@eq:dep-derivative。

*第2步：导数的连续性。* 设$\boldsymbol{\eta}_k \to \boldsymbol{\xi}$，并设$\mathbf{x}_k$、$A_k$和$X_k$属于$\boldsymbol{\eta}_k$。由@lem:dep-near，$\mathbf{x}_k \to \mathbf{x}$在$[t_0, t_1]$上一致成立；并且当$k$充分大时，$\mathbf{x}_k$的图像位于$K_r$内。由$D_{\mathbf{x}} \mathbf{f}$在$K_r$上的一致连续性，$\varepsilon_k = \max_{[t_0, t_1]} \lVert A_k(t) - A(t) \rVert \to 0$。由@ex:dep-gronwall-norm，$\lVert X_k(t) \rVert \le e^{M(t_1 - t_0)} = B$。差值$Z_k = X_k - X$满足
$$ Z_k' = A(t) Z_k + \big( A_k(t) - A(t) \big) X_k , \qquad Z_k(t_0) = 0 , $$
所以$\lVert Z_k(t) \rVert \le \int_{t_0}^t \big( M \lVert Z_k(s) \rVert + \varepsilon_k B \big) \, ds$，而由@cor:dep-gronwall-affine得$\lVert Z_k(t) \rVert \le (\varepsilon_k B / M)(e^{M(t_1 - t_0)} - 1) \to 0$，对$t$一致成立。结合每个$X$作为$t$的函数的连续性，这就证明了$(t, \boldsymbol{\eta}) \mapsto X(t; \boldsymbol{\eta})$是连续的。

*第3步：$C^1$类。*$\mathbf{x}(t; \boldsymbol{\xi})$关于$\boldsymbol{\xi}$的偏导数是$X(t; \boldsymbol{\xi})$的各列，关于$t$的偏导数是$\mathbf{f}(t, \mathbf{x}(t; \boldsymbol{\xi}))$。由第2步和@prop:dep-parameters知，两者在$\Omega_{t_0}$上都连续。由@thm:c1-implies-differentiable，该映射属于$C^1$类。
:::

对类$C^1$的自治场，每个时间$t$映射$\varphi_t$都在开集$W_t$上属于类$C^1$，其逆映射$\varphi_{-t}$也是如此。因此$\varphi_t$是$W_t$到$W_{-t}$的微分同胚。它的导数$X(t)$可逆，下一节将给出其行列式的公式。

这个假设是必要的。该场$f(x) = |x|$在$0$处是利普希茨连续但不可导的，其流在$\xi \ge 0$处是$\varphi_t(\xi) = \xi e^t$，在$\xi < 0$处是$\varphi_t(\xi) = \xi e^{-t}$。对于$t \ne 0$，时间-$t$映射在$\xi = 0$处有一个拐角，其单侧导数为$e^t$和$e^{-t}$。

## 高阶导数

若$\mathbf{f}$有更多阶导数，则其解也有。该证明将定理应用于$\mathbf{x}$与$X$组成的更大系统。

::: corollary cor:dep-ck ($C^k$类的场)
设$\mathbf{f}$在$U$上属于类$C^k$，且满足$k \ge 1$。则$(t, \boldsymbol{\xi}) \mapsto \mathbf{x}(t; \boldsymbol{\xi})$在$\Omega_{t_0}$上属于类$C^k$。
:::

::: proof
由$k$进行归纳。$k = 1$的情况是@thm:dep-differentiable。设$k \ge 2$，考虑该方程组
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}) , \qquad Y' = D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}) Y $$
对于$(\mathbf{x}, Y) \in \mathbb{R}^n \times \mathbb{R}^{n \times n}$。其右端是$C^{k - 1}$类的。由归纳假设，其在$t_0$处初值为$(\boldsymbol{\xi}, \Xi)$的解在$(t, \boldsymbol{\xi}, \Xi)$中属于$C^{k - 1}$类。结合$\Xi = I$，其分量为$\mathbf{x}(t; \boldsymbol{\xi})$和$X(t; \boldsymbol{\xi})$。因此，$\mathbf{x}(t; \boldsymbol{\xi})$的所有一阶偏导数，即$\mathbf{f}(t, \mathbf{x}(t; \boldsymbol{\xi}))$以及$X(t; \boldsymbol{\xi})$的列，均为$C^{k - 1}$类，且$\mathbf{x}$属于$C^k$类。
:::

对于一个类$C^\infty$的域，例如多项式域或单摆域，其流动属于类$C^\infty$。

## 参数与初始时间

@prop:dep-parameters的技巧可求得关于参数的导数。设$\mathbf{f}(t, \mathbf{x}, \boldsymbol{\mu})$属于类$C^1$，并记具有固定初值$\mathbf{x}(t_0) = \boldsymbol{\xi}$的解为$\mathbf{x}(t; \boldsymbol{\mu})$。

::: corollary cor:dep-parameter-derivative (参数下的导数)
解$\mathbf{x}(t; \boldsymbol{\mu})$关于$(t, \boldsymbol{\mu})$属于$C^1$类，且$Z(t) = D_{\boldsymbol{\mu}} \mathbf{x}(t; \boldsymbol{\mu})$是一个$n \times m$矩阵，满足方程
$$ Z' = D_{\mathbf{x}} \mathbf{f}\big(t, \mathbf{x}(t), \boldsymbol{\mu}\big) Z + D_{\boldsymbol{\mu}} \mathbf{f}\big(t, \mathbf{x}(t), \boldsymbol{\mu}\big) , \qquad Z(t_0) = 0 . $$ {#eq:dep-parameter-variational}
:::

::: proof
系统 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x}, \mathbf{m})$、$\mathbf{m}' = \mathbf{0}$ 在 $(\mathbf{x}, \mathbf{m})$ 中具有属于 $C^1$ 类的右端项，其雅可比矩阵为 $\begin{bmatrix} A(t) & B(t) \\ 0 & 0 \end{bmatrix}$，其中 $A = D_{\mathbf{x}} \mathbf{f}$ 和 $B = D_{\boldsymbol{\mu}} \mathbf{f}$ 沿解变化。由 @thm:dep-differentiable 可知，其解在初始值 $(\boldsymbol{\xi}, \boldsymbol{\mu})$ 处属于 $C^1$ 类。关于初始值 $\mathbf{m}$ 的导数是变分方程解的右块列 $\begin{bmatrix} Z \\ W \end{bmatrix}$，其初始值为 $\begin{bmatrix} 0 \\ I \end{bmatrix}$。变分方程给出 $W' = 0$，因此得到 $W = I$，进而得到 $Z' = AZ + B$。
:::

方程@eq:dep-parameter-variational是带有源项的变分方程。

::: example ex:dep-secular (一个错误的频率)
振子 $x'' = -\omega^2 x$ 与 $x(0) = 1$、$x'(0) = 0$ 的解为 $x(t; \omega) = \cos \omega t$。其在 $\omega$ 处的导数为
$$ z(t) = \frac{\partial x}{\partial \omega} = -t \sin \omega t . $$
我们也可以从@eq:dep-parameter-variational中找出$z$，而无需使用$x$的公式。对$\omega$中的$x'' = -\omega^2 x$求导：$z'' = -\omega^2 z - 2\omega x$，其中包含$z(0) = z'(0) = 0$。对于$\omega = 1$，这是$z'' + z = -2\cos t$，一个处于共振状态的受迫振子，其解的增长形式为$t$（@prop:lsys-resonance）。$z$的振幅无界增长，尽管所有解$\cos \omega t$都保持有界。频率上的误差$\Delta\omega$会导致相位上约产生$t\, \Delta\omega$的误差，经过时间$\pi/\Delta\omega$后，两个振荡将符号相反。
:::

诸如$t \sin \omega t$这样的项，虽然运动有界，却随时间增长，称为长期项。它们表明，参数的一阶变化可长期有效，且对所有时间仍无上界。

对初始时间求导的方法类似。如果$\mathbf{x}(t; t_0, \boldsymbol{\xi})$是具有$\mathbf{x}(t_0) = \boldsymbol{\xi}$的解，则
$$ \frac{\partial \mathbf{x}}{\partial t_0}(t; t_0, \boldsymbol{\xi}) = -X(t) \, \mathbf{f}(t_0, \boldsymbol{\xi}) , $$
其中$X$解了变分方程，带有$X(t_0) = I$。注意到$\mathbf{x}(t; t_0 + s, \mathbf{x}(t_0 + s; t_0, \boldsymbol{\xi})) = \mathbf{x}(t; t_0, \boldsymbol{\xi})$，因为两边都是同一解。在$s$中对$s = 0$应用链式法则求导；结果为@exr:dep-initial-time。

::: check chk:dep-differentiable
1. $x' = \mu x$与$x(0) = 1$的解是$e^{\mu t}$。验证$z = \partial x / \partial \mu$满足@eq:dep-parameter-variational。
2. $x' = x^{1/3}$在$0$附近的流是否由@thm:dep-differentiable覆盖？
3. 为何@thm:dep-differentiable的证明需要$D_{\mathbf{x}} \mathbf{f}$在紧集上的均匀连续性，而不仅仅要求其在解的点处连续？
:::
