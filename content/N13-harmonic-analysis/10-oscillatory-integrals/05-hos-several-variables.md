---
title: 多个变量
---

## 带平方的相位

在$\mathbb{R}^n$中，模型相位是带符号的平方和。对$0 \le p \le n$，令
$$ Q(y) = y_1^2 + \dots + y_p^2 - y_{p+1}^2 - \dots - y_n^2 . $$ {#eq:hos-model}
数$s = p - (n - p)$是$Q$的*符号差*：正号的个数减去负号的个数。

::: lemma lem:hos-quadratic (相位$Q$) {lean="none: new; Mathlib has the Gaussian integrals but not this expansion"}
设$b$是定义在$\mathbb{R}^n$上的施瓦茨函数，则存在常数$C$使得
$$ \Big| \int e^{i\lambda Q(y)} \, b(y) \, dy - \Big( \frac\pi\lambda \Big)^{n/2} e^{i\pi s/4} \, b(0) \Big| \le C \lambda^{-n/2 - 1} \qquad (\lambda \ge 1) . $$ {#eq:hos-quadratic}
如果$b$遍历$C_c^\infty(\mathbb{R}^n)$中的一个函数族，这些函数的支撑都在同一个球内，且各阶导数有统一的上界，那么同一个常数$C$对这些函数都成立。
:::

::: proof
证明的步骤与@lem:hos-quadratic-line相同。$e^{i\lambda Q(y) - |y|^2}$的积分是$n$个积分@eq:hos-gauss及其共轭的乘积，因此它等于$(\frac\pi\lambda)^{n/2} \, e^{i\pi s/4} \, (1 + O(\frac1\lambda))$。

*分解。* 设$f$是施瓦茨函数，且$f(0) = 0$。我们断言$f = \sum_j y_j g_j$，其中$g_j$是施瓦茨函数。我们有
$$ f(y) = \int_0^1 \frac{d}{dt} f(ty) \, dt = \sum_{j=1}^n y_j \int_0^1 \partial_j f(ty) \, dt , \qquad f(y) = \sum_{j=1}^n y_j \, \frac{y_j \, f(y)}{|y|^2} \quad (y \ne 0) . $$
第一个公式中的因子光滑，但衰减缓慢。第二个公式在远离$0$的地方效果很好。因此我们取$\eta \in C_c^\infty(\mathbb{R}^n)$，使$\eta = 1$在$0$附近成立，然后把第一个公式乘以$\eta$，第二个公式乘以$1 - \eta$，再相加。

*一步。* 将这个分解用于$f(y) = b(y) - b(0) e^{-|y|^2}$。由于$\partial_j Q = \pm 2 y_j$，对变量$y_j$分部积分可得$\int e^{i\lambda Q} \, y_j \, g_j \, dy = \mp \frac{1}{2i\lambda} \int e^{i\lambda Q} \, \partial_j g_j \, dy$。因此$e^{i\lambda Q} b$的积分等于主项加误差$O(\lambda^{-n/2-1})$，再加$\frac1\lambda$倍的同类型积分，其中的函数为施瓦茨函数$\partial_j g_j$。还需证明这些积分是$O(\lambda^{-n/2})$。我们用$\partial_j g_j$代替$b$，重复这一步，共$N \ge \frac n2$次。高斯项的阶为$\lambda^{-n/2}, \lambda^{-n/2 - 1}, \dots$，最后的积分带有因子$\lambda^{-N}$，其大小不超过其振幅的$L^1$范数。这就证明了@eq:hos-quadratic。

*统一常数。* 函数$g_j$关于$b$呈线性关系。其导数乘以$1 + |y|$的幂次，被$b$的有限阶导数及球的半径所限制。每一步之后均成立。因此，该常数仅依赖于若干阶导数的共同上界以及球的半径。
:::

## 莫尔斯引理

$x_0$ 是 $\varphi$ 的一个临界点，当 Hessian $D^2 \varphi(x_0)$ 可逆时称为非退化的。可逆对称矩阵 $H$ 的符号 $\operatorname{sgn} H$ 是其正特征值个数减去负特征值个数。在这样的点附近，通过变量替换可将 $\varphi$ 化为模型形式。在下一节中，相位依赖于方向，因此我们需要参数。

::: lemma lem:hos-morse (带参数的莫尔斯引理) {lean="none: new; Mathlib has no lemma of Morse"}
设$\varphi(x, z)$在$(x_0, z_0) \in \mathbb{R}^n \times \mathbb{R}^m$附近为实值光滑函数，满足$\nabla_x \varphi(x_0, z_0) = 0$，且海森矩阵$H = D_x^2 \varphi(x_0, z_0)$可逆。那么存在开球$V \ni x_0$和$Z \ni z_0$，以及光滑映射$x_c \colon Z \to V$和$y \colon V \times Z \to \mathbb{R}^n$，使得对每个$z \in Z$，下列性质成立。

1. 点$x_c(z)$是$\varphi(\cdot, z)$在$V$内的唯一临界点，并且$x_c(z_0) = x_0$。
2. 映射$y(\cdot, z)$在$V$上是一对一的，其反函数在开集$\{(y(x, z), z) : x \in V, z \in Z\}$上关于两个变量都是光滑的。
3. 在@eq:hos-model中用$H$作为符号矩阵，则对$x \in V$有$\varphi(x, z) = \varphi(x_c(z), z) + Q(y(x, z))$。特别地，$y(x_c(z), z) = 0$。
4. 在$x = x_c(z)$中我们有$|{\det D_x y}| = 2^{-n/2} \, |{\det D_x^2 \varphi}|^{1/2}$。
:::

@exr:hos-morse是证明，其解是完整的。主要步骤是矩阵的一个根。泰勒公式给出$\varphi = \varphi(x_c) + (x - x_c) \cdot B (x - x_c)$，其中$B(x, z)$是一个对称矩阵且光滑。令$B_0 = B(x_0, z_0) = \frac12 H$。对于$B$在$B_0$附近，根的幂级数给出一个光滑矩阵。
$$ R = (B_0^{-1} B)^{1/2} = \sum_{k \ge 0} \binom{1/2}{k} (B_0^{-1} B - 1)^k , \qquad R^{\mathsf T} B_0 R = B . $$ {#eq:hos-root}
所以$R (x - x_c)$是其中$\varphi - \varphi(x_c)$为$B_0$的固定二次型的坐标。一个线性映射将此型变为$Q$。

## 主要项

::: theorem thm:hos-stationary-phase (多元平稳相位法) {lean="none: new; Mathlib has no method of stationary phase"}
1. 设$\varphi$在开集$U \subseteq \mathbb{R}^n$上为实值且光滑，且设$a \in C_c^\infty(U)$。设$x_0$为$\varphi$在$\operatorname{supp} a$内的唯一临界点，其海森矩阵$H = D^2 \varphi(x_0)$可逆。则存在常数$C$使得
$$ \Big| I(\lambda) - e^{i\lambda\varphi(x_0)} \, e^{i\pi \operatorname{sgn}(H)/4} \Big( \frac{2\pi}{\lambda} \Big)^{n/2} \frac{a(x_0)}{|{\det H}|^{1/2}} \Big| \le C \lambda^{-n/2 - 1} \qquad (\lambda \ge 1) . $$ {#eq:hos-stationary-phase}
2. 设$\varphi(x, z)$如@lem:hos-morse所述。那么存在开球$V \ni x_0$和$Z \ni z_0$，使得对每个$a \in C_c^\infty(V)$，@eq:hos-stationary-phase中都有一个常数$C$，对所有满足$z \in Z$的相位$\varphi(\cdot, z)$及其临界点$x_c(z)$都成立。特别地，对所有$z \in Z$和$\lambda \ge 1$，
$$ \Big| \int e^{i\lambda\varphi(x, z)} \, a(x) \, dx \Big| \le C \lambda^{-n/2} . $$ {#eq:hos-uniform}
:::

相位因子中的符号取决于$e^{+i\lambda\varphi}$。对于$e^{-i\lambda\varphi}$，因子为$e^{-i\pi \operatorname{sgn}(H)/4}$。当$n = 1$时，符号差是@thm:hos-one-variable的数$s$。

::: proof
*第二部分.* 设$V'$和$Z'$为@lem:hos-morse的球，设$V$和$Z$为具有相同中心且半径减半的球。对$a \in C_c^\infty(V)$和$z \in Z$，我们设定$y = y(x, z)$。利用逆映射$x(y, z)$
$$ \int e^{i\lambda\varphi(x, z)} \, a(x) \, dx = e^{i\lambda\varphi(x_c(z), z)} \int e^{i\lambda Q(y)} \, b_z(y) \, dy , \qquad b_z(y) = a(x(y, z)) \, |{\det D_y x(y, z)}| . $$
函数$b_z$补充定义为$0$后，属于$C_c^\infty(\mathbb{R}^n)$。满足$x \in \operatorname{supp} a$和$z \in \bar Z$的点集$(y(x, z), z)$是紧集。因此$b_z$的支撑都在同一个球内，并且对$z \in Z$，$y$中每阶导数的绝对值有统一的上界。由@lem:hos-quadratic可知，同一个常数对所有$z$都成立。主项中含有
$$ \Big( \frac\pi\lambda \Big)^{n/2} b_z(0) = \Big( \frac\pi\lambda \Big)^{n/2} \frac{a(x_c(z))}{|{\det D_x y(x_c(z), z)}|} = \Big( \frac{2\pi}{\lambda} \Big)^{n/2} \frac{a(x_c(z))}{|{\det D_x^2 \varphi(x_c(z), z)}|^{1/2}} $$
由@lem:hos-morse的第4部分可得这一结果。由于主项不超过$C\lambda^{-n/2}$，第2部分得证。

*第一部分。* 我们对没有参数的情形使用第2部分。设$\eta \in C_c^\infty(V)$在$x_0$附近等于$1$。由第2部分，振幅$\eta a$给出主项。$(1 - \eta) a$的支撑中没有临界点，由@thm:hos-nonstationary，取$N \ge \frac n2 + 1$，可将其积分控制在$C\lambda^{-n/2-1}$以内。
:::

::: remark rem:hos-series (完整的级数)
在定理的第一部分中，存在一些数 $c_0, c_1, \dots$，使得对每个 $N$
$$ I(\lambda) = e^{i\lambda\varphi(x_0)} \, \lambda^{-n/2} \Big( \sum_{j=0}^{N-1} c_j \lambda^{-j} + O(\lambda^{-N}) \Big) \qquad (\lambda \ge 1) . $$
数$c_j$线性地依赖于$a$在$x_0$处直到$2j$阶的导数，其中出现的因子来自$\varphi$的导数[@hormander1983，定理7.7.5]。我们不使用这个级数。
:::

如果海森矩阵不可逆，阶数可能更大。对于$\varphi(x) = x_1^2 + x_2^4$和$a(x) = a_1(x_1) \, a_2(x_2)$以及$a(0) \ne 0$，积分是乘积形式，其阶数为$\lambda^{-1/2 - 1/4}$，而非$\lambda^{-1}$。

::: check chk:hos-several-variables
1. 计算$\varphi(x) = |x|^2$在$\mathbb{R}^n$中的主项，以及$\varphi(x) = -|x|^2$的主项。
2. 在@eq:hos-root中验证$R^{\mathsf T} B_0 = B_0 R$。$R^{\mathsf T} B_0 R = B$是如何推出的？
3. 在定理的第二部分中，为何常数不依赖于$z$，尽管$x_c(z)$在移动？
:::
