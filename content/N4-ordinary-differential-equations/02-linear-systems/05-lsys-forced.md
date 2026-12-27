---
title: 受迫系统
---

从外部作用的力会在系统中增加一项$\mathbf{b}(t)$。由@sec:lsys-systems，我们只需找到$\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$的一个特解，第一章中求解一个线性方程的方法可以给出它。在那章中，$x' = ax + b(t)$的解来自积分因子$e^{-at}$。对于系统，该因子是矩阵$e^{-tA}$。

## 常数变易法

::: theorem thm:lsys-variation-constants (常数变易法)
设$A$为实$n \times n$矩阵，设$\mathbf{b}$在区间$J$上连续，且设$t_0 \in J$和$\mathbf{x}_0 \in \mathbb{R}^n$。方程$\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$在$J$上的唯一解满足$\mathbf{x}(t_0) = \mathbf{x}_0$是
$$ \mathbf{x}(t) = e^{(t - t_0)A}\mathbf{x}_0 + \int_{t_0}^{t} e^{(t - s)A}\mathbf{b}(s) \, ds . $$ {#eq:lsys-variation}
:::

::: proof
向量函数的积分逐项进行。设$\mathbf{x}$为任一解，并令$\mathbf{z}(t) = e^{-tA}\mathbf{x}(t)$。由乘积法则及@prop:lsys-exp-derivative，
$$ \mathbf{z}'(t) = -Ae^{-tA}\mathbf{x}(t) + e^{-tA}\big(A\mathbf{x}(t) + \mathbf{b}(t)\big) = e^{-tA}\mathbf{b}(t) . $$
右边是连续的，因此根据微积分基本定理，逐项有 $\mathbf{z}(t) = \mathbf{z}(t_0) + \int_{t_0}^{t} e^{-sA}\mathbf{b}(s) \, ds$。乘以 $e^{tA}$，使用 $\mathbf{z}(t_0) = e^{-t_0 A}\mathbf{x}_0$ 和 @eq:lsys-group，并将常数矩阵 $e^{tA}$ 移入积分号内：得到 @eq:lsys-variation。所以每个解都具有这种形式。反过来，函数 @eq:lsys-variation 满足 $e^{-tA}\mathbf{x}(t) = e^{-t_0 A}\mathbf{x}_0 + \int_{t_0}^{t} e^{-sA}\mathbf{b}(s) \, ds$，其导数为 $e^{-tA}\mathbf{b}(t)$；将上面的计算倒过来读，可知 $\mathbf{x}$ 是一个解。
:::

这个名字来源于另一种推导公式的方法。齐次系统的解是 $e^{tA}\mathbf{c}$，其中 $\mathbf{c}$ 是常向量。试取 $\mathbf{x}(t) = e^{tA}\mathbf{c}(t)$，其中向量 $\mathbf{c}$ 是变化的。则 $\mathbf{x}' = A\mathbf{x} + e^{tA}\mathbf{c}'$，而 $\mathbf{x}$ 是解当且仅当 $\mathbf{c}' = e^{-tA}\mathbf{b}$。这种方法称为**常数变易法**，@eq:lsys-variation 是其结果。第五章将用同样的思想处理变系数的情况。

这个公式可理解为响应的总和。在短时间内$[s, s + ds]$，力会将小向量$\mathbf{b}(s) \, ds$加到系统状态中。之后系统自由运行，到时间$t$时，这个微小的推动已变为$e^{(t - s)A}\mathbf{b}(s) \, ds$。解将从$\mathbf{x}_0$开始的自由运动与所有推动的影响相加。

## 对阶跃输入的响应

设力从时间$0$起为常向量$\mathbf{b}$，且$A$可逆。则当$t_0 = 0$时，@eq:lsys-variation中的积分是
$$ \int_0^t e^{(t - s)A}\mathbf{b} \, ds = \int_0^t e^{uA} \, du \ \mathbf{b} = A^{-1}(e^{tA} - I)\mathbf{b} , $$
因为$A^{-1}e^{uA}$的导数是$e^{uA}$。所以
$$ \mathbf{x}(t) = e^{tA}(\mathbf{x}_0 + A^{-1}\mathbf{b}) - A^{-1}\mathbf{b} . $$ {#eq:lsys-step}
常数$\mathbf{x}_\ast = -A^{-1}\mathbf{b}$是受迫系统的平衡点，其中$A\mathbf{x}_\ast + \mathbf{b} = \mathbf{0}$，而@eq:lsys-step说明$\mathbf{x} - \mathbf{x}_\ast$是自由系统的解。若$A$的所有特征值的实部均为负，则$e^{tA} \to 0$，且每个解都趋近于新的平衡点。对于受恒力$f$拉伸的弹簧，平衡位置是拉长后的位置$y = f/k$，质量最终会停在那里；若摩擦较小，会经过几次摆动。@sec:lsys-laplace再次计算了电路的这种响应。

## 周期性力

现在让力是周期性的，$\mathbf{b}(t) = \cos(\omega t)\mathbf{c}$，其中为实向量$\mathbf{c}$和$\omega > 0$。更便于处理$e^{i\omega t}\mathbf{c}$，其实部为$\mathbf{b}$，并寻找形式相同的解$\mathbf{x}(t) = e^{i\omega t}\mathbf{p}$，其中为复向量$\mathbf{p}$。由于$\mathbf{x}' = i\omega e^{i\omega t}\mathbf{p}$，该解恰好满足$\mathbf{x}' = A\mathbf{x} + e^{i\omega t}\mathbf{c}$当且仅当。
$$ (i\omega I - A)\mathbf{p} = \mathbf{c} . $$
若$i\omega$不是$A$的特征值，则矩阵$i\omega I - A$可逆，且$\mathbf{p} = (i\omega I - A)^{-1}\mathbf{c}$。实系统的复解的实部是实解，对应力的实部。因此：

::: proposition prop:lsys-periodic (周期响应)
若$A$没有形如$ik\omega$的特征值（其中$k$为整数），则$\mathbf{x}' = A\mathbf{x} + \cos(\omega t)\mathbf{c}$恰有一个周期为$2\pi/\omega$的解，即
$$ \mathbf{x}_p(t) = \operatorname{Re}\big( e^{i\omega t}(i\omega I - A)^{-1}\mathbf{c} \big) . $$ {#eq:lsys-periodic}
如果$A$的所有特征值的实部均为负，那么每一个解在$t \to \infty$时趋近于$\mathbf{x}_p$。
:::

::: proof
我们已证明$\mathbf{x}_p$是一个解，且它周期为$2\pi/\omega$。任何其他解都是$\mathbf{x}_p + e^{tA}\mathbf{y}_0$。若它以同一周期为周期，则差$e^{tA}\mathbf{y}_0$也是，且 $e^{(2\pi/\omega)A}\mathbf{y}_0 = \mathbf{y}_0$。于是$\mathbf{y}_0$是零向量，或是$e^{(2\pi/\omega)A}$对应于特征值$1$的特征向量。$e^{TA}$的特征值是$e^{T\lambda}$，其中$\lambda$是$A$的特征值，因为对$A$的若尔当型$J$，$e^{TJ}$是以这些数为对角元的上三角矩阵。取$T = 2\pi/\omega$，$e^{T\lambda} = 1$意味着对某个整数$k$有$\lambda = ik\omega$，这种情况已被排除。所以$\mathbf{y}_0 = \mathbf{0}$。最后一步：由@eq:lsys-jordan-exp，当所有特征值的实部均为负时，$e^{tA}\mathbf{y}_0 \to \mathbf{0}$。
:::

公式@eq:lsys-periodic仅需$i\omega$不是特征值即可。更强的条件用于保证唯一性：如果$A$有特征值$0$，例如，可以将自由系统的常数解加到$\mathbf{x}_p$上。

当系统稳定时，解便分解为一个[暂态]{.idx}，即$e^{tA}\mathbf{y}_0$部分，它会逐渐消失，以及一个[稳态]{.idx} $\mathbf{x}_p$，该部分由力维持存在。稳态与初始值无关。经过很长时间后，系统会忘记自己从何处开始，而跟随力的变化，以力的频率振动，而非自身固有频率。@fig:lsys-forced以阻尼弹簧展示了这一点。

::: figure fig:lsys-forced {fig=n4-lsys-forced width=0.9}
阻尼弹簧 $y'' + 0.4y' + y = \cos 1.5t$，含 $y(0) = 2$ 和 $y'(0) = 0$（实线，固体），其稳态（虚线，带撇）。差值，即暂态，衰减如 $e^{-0.2t}$，在 $t \approx 25$ 之后，解遵循稳态，其周期为 $2\pi/1.5$，与外力周期相同。
:::

::: example ex:lsys-forced-spring (弹簧的稳态)
对于$y'' + cy' + \omega_0^2 y = \cos \omega t$我们可以省略系统，寻找复数$Y$对应的$y = \operatorname{Re}(Ye^{i\omega t})$。代入得$(-\omega^2 + ic\omega + \omega_0^2)Y = 1$，所以
$$ Y = \frac{1}{\omega_0^2 - \omega^2 + ic\omega}, \qquad |Y| = \frac{1}{\sqrt{(\omega_0^2 - \omega^2)^2 + c^2\omega^2}} . $$ {#eq:lsys-amplitude}
稳态为 $|Y|\cos(\omega t - \varphi)$，相位滞后为 $\varphi$，$\omega_0^2 - \omega^2 + ic\omega$ 的幅角。对于 @fig:lsys-forced、$\omega_0 = 1$、$c = 0.4$ 和 $\omega = 1.5$，其结果为 $|Y| = 1/\sqrt{1.5625 + 0.36} = 0.721$。幅值 @eq:lsys-amplitude 是 @sec:lsys-order-n 的研究对象。
:::

::: check chk:lsys-forced
1. 利用@eq:lsys-variation解$x' = -x + 1$这一带初始条件$x(0) = 0$的方程，并与第一章比较。
2. 对于具有常数$\mathbf{b}$和$A$稳定的$\mathbf{x}' = A\mathbf{x} + \mathbf{b}$，$\mathbf{x}(t)$的极限是什么？
3. 为何@prop:lsys-periodic排除了$i\omega$是特征值的情况？给出一个$n = 2$中不存在周期解的例子。
:::
