---
title: 常数变易法
---

第二章用常数变易法公式求解了常系数矩阵方程$\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$（@thm:lsys-variation-constants）。那里的证明用到了$e^{tA}$，但只用到它是基本矩阵这一点。用主矩阵解代替指数矩阵，同样的想法就适用于变系数矩阵。

## 一般公式

::: theorem thm:lvar-variation (常数变易法)
设$\Phi$是@eq:lvar-homogeneous的主矩阵解。方程@eq:lvar-system满足初始条件$\mathbf{x}(t_0) = \boldsymbol{\xi}$的解是
$$ \mathbf{x}(t) = \Phi(t, t_0) \boldsymbol{\xi} + \int_{t_0}^t \Phi(t, s) \mathbf{b}(s) \, ds , \qquad t \in J . $$ {#eq:lvar-variation}
:::

::: proof
设$X$为基本矩阵，寻找形式为$\mathbf{x}(t) = X(t) \mathbf{c}(t)$的解，其中$\mathbf{c}$可微。用乘积法则得
$$ \mathbf{x}' = X' \mathbf{c} + X \mathbf{c}' = A(t) \mathbf{x} + X(t) \mathbf{c}'(t) , $$
所以$\mathbf{x}$是@eq:lvar-system的解，当且仅当$X(t) \mathbf{c}'(t) = \mathbf{b}(t)$，即$\mathbf{c}' = X^{-1} \mathbf{b}$。条件$\mathbf{x}(t_0) = \boldsymbol{\xi}$也就是$\mathbf{c}(t_0) = X(t_0)^{-1} \boldsymbol{\xi}$。函数$X^{-1}\mathbf{b}$连续，因为$X^{-1}$的每个元素都是$X$的元素的有理函数，分母为$\det X \ne 0$。因此
$$ \mathbf{c}(t) = X(t_0)^{-1} \boldsymbol{\xi} + \int_{t_0}^t X(s)^{-1} \mathbf{b}(s) \, ds , $$
且$\mathbf{x}(t) = X(t) X(t_0)^{-1} \boldsymbol{\xi} + \int_{t_0}^t X(t) X(s)^{-1} \mathbf{b}(s) \, ds$是具有$\mathbf{x}(t_0) = \boldsymbol{\xi}$的解。由@prop:lvar-principal、$X(t) X(s)^{-1} = \Phi(t, s)$，得@eq:lvar-variation。由@thm:lvar-global知，它是唯一解。
:::

这个公式有两部分。第一部分$\Phi(t, t_0) \boldsymbol{\xi}$是齐次系统满足同一初值的解。第二部分是初值为$\mathbf{0}$的解，并且关于$\mathbf{b}$是线性的。因此，@eq:lvar-system的解就是齐次系统的解加上一个特解，这和各类线性方程的情形相同。

这个积分有物理意义。在短时间$[s, s + \Delta s]$内，外力$\mathbf{b}$使状态增加约$\mathbf{b}(s) \Delta s$，像一个冲量。之后，齐次系统在时刻$t$把这个增量传到$\Phi(t, s) \mathbf{b}(s) \Delta s$。解就是所有这些冲量响应的总和。@fig:lvar-variation画出了$y'' + y = 1$的这个总和。

::: figure fig:lvar-variation {fig=n4-lvar-variation width=0.75}
方程$y'' + y = g$在$[0, 3]$上的外力$g = 1$，被切成六个冲量，大小均为$0.5$，施加时刻为$s = 0.25, 0.75, \dots, 2.75$。每条细曲线是对$t \ge s$的响应$0.5 \sin(t - s)$，等于$G(t, s)$乘以该冲量。它们的总和（虚线）接近满足$y(0) = y'(0) = 0$的解$1 - \cos t$（实线）。在$t = 3$处，总和为$2.011$，精确解为$1.990$。
:::

## 二阶方程

对于方程
$$ y'' + p(t) y' + q(t) y = g(t) $$ {#eq:lvar-second-forced}
设$p$、$q$、$g$在$J$上连续，$y_1$、$y_2$是齐次方程的基本解系，韦朗斯基行列式为$W = y_1 y_2' - y_1' y_2$。伴随系统的基本矩阵及其逆矩阵为
$$ X = \begin{bmatrix} y_1 & y_2 \\ y_1' & y_2' \end{bmatrix} , \qquad X^{-1} = \frac{1}{W} \begin{bmatrix} y_2' & -y_2 \\ -y_1' & y_1 \end{bmatrix} , $$
并以$\mathbf{b} = (0, g)$代入，方程$\mathbf{c}' = X^{-1}\mathbf{b}$变为
$$ c_1' = -\frac{y_2 \, g}{W} , \qquad c_2' = \frac{y_1 \, g}{W} . $$ {#eq:lvar-c-prime}
$\mathbf{x} = X\mathbf{c}$的第一个坐标是$y = c_1 y_1 + c_2 y_2$：把通解$c_1 y_1 + c_2 y_2$中的常数换成函数，这就是这个方法名称的由来。取$\mathbf{c}(t_0) = \mathbf{0}$，得到满足$y(t_0) = y'(t_0) = 0$的解：
$$ y_p(t) = \int_{t_0}^t G(t, s) \, g(s) \, ds , \qquad G(t, s) = \frac{y_1(s) y_2(t) - y_1(t) y_2(s)}{W(s)} . $$ {#eq:lvar-green}
固定$s$时，函数$t \mapsto G(t, s)$满足齐次方程，且$G(s, s) = 0$，$\partial_t G(s, s) = 1$。它是时刻$s$处的单位冲量的响应。它不依赖于$y_1$、$y_2$的选取，因为它是$\Phi(t, s)\mathbf{e}_2$的第一个分量。对于方程$y'' + y = g$，当$y_1 = \cos$、$y_2 = \sin$、$W = 1$时，它就是$G(t, s) = \sin(t - s)$，即@fig:lvar-variation的核函数。

::: example ex:lvar-variation-euler (含变系数的非齐次方程)
在$J = (0, \infty)$上考虑
$$ y'' - \frac{2}{t} y' + \frac{2}{t^2} y = t . $$
函数$y_1 = t$和$y_2 = t^2$解了齐次方程：对于$t^2$我们得到$2 - 4 + 2 = 0$。它们的韦朗斯克行列式是$t \cdot 2t - 1 \cdot t^2 = t^2$，符合阿贝尔公式，因为$\exp(-\int -2/t) = t^2$。所以
$$ G(t, s) = \frac{s t^2 - t s^2}{s^2} = \frac{t^2}{s} - t , $$
以及带有$y(1) = y'(1) = 0$的解是
$$ y(t) = \int_1^t \Big( \frac{t^2}{s} - t \Big) s \, ds = t^2 (t - 1) - \frac{t (t^2 - 1)}{2} = \frac{t^3}{2} - t^2 + \frac{t}{2} . $$
查验：$y'' - \frac2t y' + \frac{2}{t^2} y = (3t - 2) - (3t - 4 + \frac1t) + (t - 2 + \frac1t) = t$
:::

对于阶数为$n$的方程，相同的计算过程可使用矩阵在@eq:lvar-wronskian-scalar中的逆矩阵的最后一列。根据克莱姆法则，其各项是函数的$n - 1$的韦朗斯基行列式与$W$的比值。

::: check chk:lvar-variation
1. 使用@eq:lvar-green来求解$y'' = g(t)$，结合$y(0) = y'(0) = 0$，并与两次积分进行比较。
2. 证明$G(t, s)$在@eq:lvar-green中若将$y_1$、$y_2$替换为$y_1 + y_2$、$y_2$，其值不变。
3. 求解$y'' - y = g$，其中$y(0) = y'(0) = 0$为积分。
:::
