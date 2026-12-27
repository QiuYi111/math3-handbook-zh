---
title: 变分方程
---

连续性说明初始值的微小变化会使解发生微小变化。下一个问题是这种变化在一阶近似下有多大。如果解$\mathbf{x}(t; \boldsymbol{\xi})$在$\boldsymbol{\xi}$处可微，那么$\mathbf{x}(t; \boldsymbol{\xi} + \mathbf{h}) \approx \mathbf{x}(t; \boldsymbol{\xi}) + X(t) \mathbf{h}$，其中雅可比矩阵为$X(t) = D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi})$。本节求$X(t)$满足的方程。下一节证明该导数存在。

## 形式计算

设$\mathbf{f}$在$U$上连续，且其关于变量$\mathbf{x}$的雅可比矩阵$D_{\mathbf{x}} \mathbf{f}$在$U$上存在且连续。假设暂时解$\mathbf{x}(t; \boldsymbol{\xi})$满足$\mathbf{x}(t_0; \boldsymbol{\xi}) = \boldsymbol{\xi}$在$(t, \boldsymbol{\xi})$内属于类$C^2$。对方程求导
$$ \frac{\partial}{\partial t} \mathbf{x}(t; \boldsymbol{\xi}) = \mathbf{f}\big(t, \mathbf{x}(t; \boldsymbol{\xi})\big) $$
关于$\boldsymbol{\xi}$求导。由链式法则（@thm:chain-rule-rn），右端给出$D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}(t; \boldsymbol{\xi})) \, D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi})$。左端的两个导数可交换，因为这对每个属于类$C^2$的函数都成立。初始条件$\mathbf{x}(t_0; \boldsymbol{\xi}) = \boldsymbol{\xi}$给出$D_{\boldsymbol{\xi}} \mathbf{x}(t_0; \boldsymbol{\xi}) = I$。因此$X(t) = D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi})$满足一个矩阵已给定、初值已给定的线性方程组。

::: definition def:dep-variational (变分方程)
设$D_{\mathbf{x}} \mathbf{f}$在$U$上连续，且$\mathbf{x}$是$\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$在开区间$J$上的一个解，满足$t_0 \in J$。线性方程组
$$ X' = A(t) X , \qquad A(t) = D_{\mathbf{x}} \mathbf{f}\big(t, \mathbf{x}(t)\big) , \qquad X(t_0) = I , $$ {#eq:dep-variational}
对于$n \times n$矩阵$X(t)$，这是沿$\mathbf{x}$的**变分方程**。
:::

::: lean def:dep-variational
:::

矩阵$A(t)$在$J$上连续，因为$D_{\mathbf{x}} \mathbf{f}$和$\mathbf{x}$连续。方程组@eq:dep-variational是关于$X$的$n^2$个分量的线性方程组，并且满足增长条件@eq:exu-linear-growth，其中$a = 0$和$b = \lVert A(t) \rVert$。所以由@prop:exu-linear-growth，它在整个$J$上恰好有一个解。其第$j$列$\mathbf{v}(t) = X(t) \mathbf{e}_j$是方程组$\mathbf{v}' = A(t) \mathbf{v}$满足$\mathbf{v}(t_0) = \mathbf{e}_j$的解，而$X(t) \mathbf{h}$是方程组满足初值$\mathbf{h}$的解。

系统$\mathbf{v}' = A(t) \mathbf{v}$是沿解的方程的线性部分。若$\mathbf{y} = \mathbf{x} + \mathbf{v}$是第二个解，则
$$ \mathbf{v}' = \mathbf{f}(t, \mathbf{x} + \mathbf{v}) - \mathbf{f}(t, \mathbf{x}) = A(t) \mathbf{v} + \mathbf{r}(t) , $$
其中$\mathbf{r}$根据导数的定义远小于$\mathbf{v}$。忽略$\mathbf{r}$可得变分方程。

在自治系统的平衡点$\mathbf{f}(\mathbf{x}^*) = \mathbf{0}$处，解是常数，因此$A = D\mathbf{f}(\mathbf{x}^*)$也是常数。变分方程则是第二章中的线性系统$X' = AX$，其解为$X(t) = e^{(t - t_0) A}$。第九章将比较接近$\mathbf{x}^*$的解与该线性系统的解。沿一个移动的解，$A(t)$依赖于$t$，一般情况下我们需要第五章的理论来进一步说明。在下面的例子中，我们可以直接求解它。

## 例子

::: example ex:dep-variational-linear (一个线性系统)
对于$\mathbf{x}' = B \mathbf{x}$，其中矩阵$B$为常数，沿每个解都有$A(t) = B$，且$X(t) = e^{(t - t_0) B}$。此时解为$\mathbf{x}(t; \boldsymbol{\xi}) = e^{(t - t_0) B} \boldsymbol{\xi}$，它是关于$\boldsymbol{\xi}$的线性映射，其导数就是同一个矩阵。近似式$\mathbf{x}(t; \boldsymbol{\xi} + \mathbf{h}) \approx \mathbf{x}(t; \boldsymbol{\xi}) + X(t) \mathbf{h}$对线性系统是精确的。
:::

::: example ex:dep-variational-logistic (Logistic 方程)
方程$x' = x(1 - x)$的流为
$$ \varphi_t(\xi) = \frac{\xi e^t}{1 - \xi + \xi e^t} , $$
其导数为
$$ \frac{\partial \varphi_t}{\partial \xi}(\xi) = \frac{e^t (1 - \xi + \xi e^t) - \xi e^t (e^t - 1)}{(1 - \xi + \xi e^t)^2} = \frac{e^t}{(1 - \xi + \xi e^t)^2} . $$
变分方程为 $X' = (1 - 2x(t)) X$，$X(0) = 1$，解为 $X(t) = \exp \int_0^t (1 - 2x(s)) \, ds$。对于 $\xi = \tfrac12$，解为 $x(t) = e^t/(1 + e^t)$，且 $\int_0^t (1 - 2x) = t - 2 \log(1 + e^t) + 2 \log 2$。因此 $X(t) = 4 e^t / (1 + e^t)^2$，这即是上面公式在 $\xi = \tfrac12$处的结果。

当$t$很大时，$X(t) \approx 4 e^{-t}$。两个起始于$\tfrac12$附近的解以速率$e^{-t}$趋近于一起，因为它们都趋向于平衡点$1$，其中$f'(1) = -1$。在平衡点$0$处，变分方程为$X' = X$，且$X(t) = e^t$：附近的解会远离。
:::

::: example ex:dep-variational-velocity (速度满足变分方程)
设$\mathbf{f}$在$W$上属于类$C^1$，且为自治的，设$\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$。由链式法则
$$ \frac{d}{dt} \mathbf{f}(\mathbf{x}(t)) = D\mathbf{f}(\mathbf{x}(t)) \, \mathbf{x}'(t) = A(t) \, \mathbf{f}(\mathbf{x}(t)) . $$
所以$\mathbf{v}(t) = \mathbf{f}(\mathbf{x}(t))$解了具有初始值$\mathbf{f}(\boldsymbol{\xi})$和$X(t) \mathbf{f}(\boldsymbol{\xi}) = \mathbf{f}(\varphi_t(\boldsymbol{\xi}))$的线性方程组。这其中是有原因的。将起点沿轨道从$\boldsymbol{\xi}$移动到$\varphi_s(\boldsymbol{\xi})$，会使解沿轨道以相同时间$\varphi_t(\varphi_s(\boldsymbol{\xi})) = \varphi_{t + s}(\boldsymbol{\xi})$移动。在$s$中$s = 0$处的导数，是两边的速率。

如果轨道具有周期$T$，则$\varphi_T(\boldsymbol{\xi}) = \boldsymbol{\xi}$，且$X(T) \mathbf{f}(\boldsymbol{\xi}) = \mathbf{f}(\boldsymbol{\xi})$。因此，当$\mathbf{f}(\boldsymbol{\xi}) \ne \mathbf{0}$时，$X(T)$具有特征值$1$。$X(T)$的其他特征值决定附近轨道是否趋近于该周期轨道，第11章会使用这些特征值。
:::

::: example ex:dep-variational-pendulum (单摆)
对于单摆 @eq:exu-pendulum 的变分方程是
$$ X' = \begin{bmatrix} 0 & 1 \\ -\cos x_1(t) & 0 \end{bmatrix} X . $$
在平衡点$(0, 0)$处，它是$X' = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix} X$，具有旋转$X(t) = \begin{bmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{bmatrix}$。在平衡点$(\pi, 0)$处，它是$X' = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} X$，具有$X(t) = \begin{bmatrix} \cosh t & \sinh t \\ \sinh t & \cosh t \end{bmatrix}$，其增长形式为$e^t$。在较低平衡点附近，小误差保持不变；在较高平衡点附近，它们会增大。

沿$\mathbf{x}(0) = (1, 0)$的解没有公式，但可以用计算机把变分方程与单摆方程一起求解，作为一个含$2 + 4 = 6$个方程的方程组。用$3000$步的经典龙格—库塔法，在$t = 1.5$时得到
$$ \varphi_{1.5}(1, 0) \approx (0.167, -0.944) , \qquad X(1.5) \approx \begin{bmatrix} 0.362 & 1.122 \\ -0.828 & 0.197 \end{bmatrix} . $$
$X(1.5)$的行列式在所示各位数字上都是$1$。@sec:dep-liouville解释了原因。
:::

@fig:dep-variational显示了矩阵$X(1.5)$的含义。一个以$(1, 0)$为中心的正方形初值区域被流带成一片弯曲的区域。映射$\mathbf{p} \mapsto \varphi_{1.5}(1, 0) + X(1.5)(\mathbf{p} - (1, 0))$把它带到一个平行四边形，这个平行四边形几乎覆盖那片弯曲区域。对边长为$0.6$的正方形，两幅图像在边缘上最多相差约$0.11$。若正方形的边长减半，差异约缩小到原来的$4$分之一，因为线性近似的误差是二阶的。

::: figure fig:dep-variational {fig=n4-dep-variational width=0.6}
在时刻$1.5$的单摆流。以$(1, 0)$为中心、边长为$0.6$的灰色正方形$Q$，被带到蓝色区域$\varphi_{1.5}(Q)$，沿中心的轨道（细曲线）移动。虚线平行四边形是在变分方程的线性近似下$Q$的像。两幅图像的差异最多约为$0.11$，并且两者都等于原正方形的面积$0.36$。
:::

## 如何计算它

变分方程要用到解$\mathbf{x}(t)$来构成矩阵$A(t)$。因此，程序把两者一起求解，作为一个关于$(\mathbf{x}, X)$、含$n + n^2$个未知数的方程组：
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}) , \qquad X' = D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}) X , \qquad \mathbf{x}(t_0) = \boldsymbol{\xi} , \quad X(t_0) = I . $$
@fig:dep-variational中的程序就是这样做的，并用$\varepsilon = 10^{-6}$的差商$\big( \varphi_t(\boldsymbol{\xi} + \varepsilon \mathbf{e}_j) - \varphi_t(\boldsymbol{\xi} - \varepsilon \mathbf{e}_j) \big) / (2\varepsilon)$检验结果。两者在$10^{-5}$的精度内一致。变分方程只需运行一次就能得到整个矩阵，没有差商的误差。

对于单一方向$\mathbf{h}$，只需连同$\mathbf{v}(t_0) = \mathbf{h}$一起求解$\mathbf{v}' = A(t) \mathbf{v}$，总共是一个含$2n$个未知数的方程组。这就给出了解在方向$\mathbf{h}$上的导数。

::: check chk:dep-variational
1. 写出$x' = x^2$沿解$x(t) = 1/(1 - t)$的变分方程，并求解。
2. 设$\mathbf{f}(\mathbf{x}^*) = \mathbf{0}$。沿常数解$\mathbf{x}^*$的变分方程的解是什么？
3. 为什么变分方程是线性的，即使原系统不是线性的？
:::
