---
title: 练习
---

::: exercise exr:lyap-scalar {level=1}
对每个方程计算$V = x^2$的$\dot V$。找出关于$0$的一个区间，在该区间上$V$是严格李雅普诺夫函数，并说明@thm:lyap-asymptotic和@prop:lyap-sublevel给出什么结论。

1. $x' = -x^3$.
2. $x' = -x + x^3$.
3. $x' = -\sin x$.
:::

::: exercise exr:lyap-vdot {level=1}
沿每个向量场计算$V = x_1^2 + x_2^2$的$\dot V$，并判断第 10.2 节和第 10.3 节的定理对原点有何结论。

1. $x_1' = -x_1 + x_2$, $x_2' = -x_1 - x_2$.
2. $x_1' = x_2$, $x_2' = -x_1$.
3. $x_1' = -x_1^3 + x_2$, $x_2' = -x_1 - x_2^3$.
:::

::: exercise exr:lyap-equation-practice {level=1}
设 $A = \begin{pmatrix} -1 & 1 \\ 0 & -2 \end{pmatrix}$。

1. 通过比较各元素，求解关于对称矩阵$P$的方程$A^{\mathsf T} P + PA = -I$。
2. 验证$P$是正定的。
3. 沿$\mathbf{x}' = A\mathbf{x}$计算$V = \mathbf{x}^{\mathsf T} P \mathbf{x}$的$\dot V$，并验证它等于$-\lVert \mathbf{x} \rVert^2$。
:::

::: exercise exr:lyap-gradient-check {level=1}
一个$C^1$场$(f_1, f_2)$在$\mathbb{R}^2$上是梯度场当且仅当$\partial f_1 / \partial x_2 = \partial f_2 / \partial x_1$。

1. 证明$x_1' = -2 x_1 - x_2$、$x_2' = -x_1 - 2 x_2$构成梯度系统，并求$V$。
2. 证明$x_1' = -x_1 + x_2$、$x_2' = -x_1 - x_2$不是梯度系统。
3. 找出鞍点的哈密顿量$H$，$x_1' = x_1$，$x_2' = -x_2$。为何@prop:lyap-hamiltonian不能使原点稳定？
:::

::: exercise exr:lyap-cubic-friction {level=2}
考虑 $x_1' = x_2$，由 @ex:lyap-center-cubic得 $x_2' = -x_1 - x_2^3$，并有 $V = x_1^2 + x_2^2$与 $\dot V = -2 x_2^4$。

1. 使用@cor:lyap-lasalle-asymptotic证明$\mathbf{0}$是渐近稳定的。
2. 使用@thm:lyap-lasalle与盘子$V \le c$，说明每一个解都趋向于$\mathbf{0}$。
3. 对$x_1' = x_2$、$x_2' = -x_1^3 - x_2$做同样的事，用$V = \frac12 x_1^4 + x_2^2$。
:::

::: exercise exr:lyap-basin-open {level=2}
设$\mathbf{p}$是渐近稳定的，且从$B_\eta$出发的每个解都趋向于$\mathbf{p}$。

1. 设 $\boldsymbol{\xi} \in \mathcal{A}(\mathbf{p})$。证明存在 $T \ge 0$，使得 $\varphi_T(\boldsymbol{\xi}) \in B_\eta$成立，并利用 @prop:dep-flow-continuous说明以 $\boldsymbol{\xi}$为中心的球包含于 $\mathcal{A}(\mathbf{p})$。
2. 证明$\mathcal{A}(\mathbf{p})$是路径连通的。
3. 证明$\mathcal{A}(\mathbf{p})$并非$\mathbb{R}$对$x' = x - x^3$和$\mathbf{p} = 1$的全部内容，并求出其具体形式。
:::

::: exercise exr:lyap-exponential {level=2}
在@cor:lyap-linearization的条件下，设$0 < \mu \le \nu$是$P$的最小和最大特征值，从而$\mu \lVert \mathbf{y} \rVert^2 \le V \le \nu \lVert \mathbf{y} \rVert^2$。

1. 选择 $c > 0$与$\{ V \le c \} \subseteq B_\rho$。证明一个从 $\{ V \le c \}$开始的解将始终停留在那里。
2. 使用$\dot V \le -\frac12 \lVert \mathbf{y} \rVert^2$来证明$V(\mathbf{x}(t)) \le V(\boldsymbol{\xi}) e^{-t / (2\nu)}$。
3. 推出$\lVert \mathbf{x}(t) - \mathbf{p} \rVert \le \sqrt{\nu / \mu} \, \lVert \boldsymbol{\xi} - \mathbf{p} \rVert \, e^{-t / (4\nu)}$。
4. 计算@ex:lyap-pendulum-quadratic中单摆的速率$1/(4\nu)$，并与特征值的实部进行比较。
:::

::: exercise exr:lyap-pendulum-level {level=2}
证明@ex:lyap-pendulum-quadratic的一部分计算。将$\mathbf{f}(\mathbf{x}) = A\mathbf{x} + \mathbf{g}(\mathbf{x})$用$\mathbf{g}(\mathbf{x}) = (0, x_1 - \sin x_1)$表示。

1. 展示 $\dot V = -\lVert \mathbf{x} \rVert^2 + (x_1 + 4 x_2)(x_1 - \sin x_1)$。
2. 使用$|x_1 - \sin x_1| \le |x_1|^3 / 6$来证明$\dot V \le -\lVert \mathbf{x} \rVert^2 \big( 1 - \frac56 \lVert \mathbf{x} \rVert^2 \big)$。
3. $P$的较小特征值约为$1.6096$。证明每个满足$c < 1.93$的椭圆$V \le c$位于$\mathbf{0}$的吸引域内。
:::

::: exercise exr:lyap-circle-outside {level=2}
完成@ex:lyap-lasalle-circle，用于点$\boldsymbol{\xi}$具有$r^2 = \xi_1^2 + \xi_2^2 \ge 2$。

1. 证明$r^2$在解的过程中不增加，并且始终至少为$1$。
2. 设 $c = V(\boldsymbol{\xi})$。证明 $\Omega = \{ V \le c \}$ 是一个闭圆盘，并求出它的 $E$ 和 $M$。
3. 可得解趋近于单位圆。
:::

::: exercise exr:lyap-source {level=2}
设$\mathbf{p}$是平衡点，并假设$A = D\mathbf{f}(\mathbf{p})$的每个特征值都有正实部。

1. 将@thm:lyap-equation应用于$-A$，可得一个正定的$P$，其满足$A^{\mathsf T} P + PA = I$。
2. 如同证明@cor:lyap-linearization一样，证明$V = (\mathbf{x} - \mathbf{p})^{\mathsf T} P (\mathbf{x} - \mathbf{p})$在关于$\mathbf{p}$的球内有$\dot V \ge \frac12 \lVert \mathbf{x} - \mathbf{p} \rVert^2$。
3. 由@thm:lyap-chetaev得出结论：$\mathbf{p}$是不稳定的。
4. 将此应用于范德波尔方程$x_1' = x_2$、$x_2' = -x_1 + (1 - x_1^2) x_2$的原点。
:::

::: exercise exr:lyap-compute {level=2 compute=true}
反向范德波尔系统为 $x_1' = -x_2$，$x_2' = x_1 + (x_1^2 - 1) x_2$。使用 Go 包 `lyapunov` 或自行编写程序。

1. 以$Q = I$求解在$\mathbf{0}$处线性化后的李雅普诺夫方程。
2. 求最大的等值集水平$c$，使得在所有满足$0 < c' < c$的椭圆$V = c'$上有$\dot V < 0$，并计算椭圆$V \le c$的面积。
3. 在$[-3, 3]^2$中$121 \times 121$个点的网格上，用@alg:lyap-basin估计$\mathbf{0}$的吸引域，并估计其面积。
4. 绘制被吸引的网格点。盆地的边界看起来是什么样子？
:::

::: exercise exr:lyap-lean {level=2 lean=true}
设$x, y \colon \mathbb{R} \to \mathbb{R}$满足$x' = -x$、$y' = -y$，其中对所有`t`均有`HasDerivAt x (-x t) t`和`HasDerivAt y (-y t) t`。在 Lean 中证明$V(t) = x(t)^2 + y(t)^2$的导数为$-2 V(t)$，并且$V$是反单调的。
:::

::: lean exr:lyap-lean
:::

::: exercise exr:lyap-basin-exact {level=3}
考虑系统 @eq:lyap-basin-system、$x_1' = -x_1 + x_1^2 x_2$、$x_2' = -x_2$，来自 @ex:lyap-basin。

1. 设$\xi_1 \ne 0$。证明当$x_1 \ne 0$时，$u = 1/x_1$满足$u' = u - \xi_2 e^{-t}$，并且$u(t) = C e^t + \frac12 \xi_2 e^{-t}$，其中$C = 1/\xi_1 - \frac12 \xi_2$。
2. 证明当$\xi_1 \xi_2 < 2$时，$x_1(t) \to 0$成立。
3. 设 $\xi_1 \xi_2 > 2$。证明 $x_1$在时间 $\frac12 \ln \frac{\xi_1 \xi_2}{\xi_1 \xi_2 - 2}$处发散。
4. 设$\xi_1 \xi_2 = 2$。求出该解，并证明双曲线$x_1 x_2 = 2$由两条轨道组成。
5. 得出$\mathcal{A}(\mathbf{0}) = \{ x_1 x_2 < 2 \}$，并验证区域$\Omega_{c^*}$位于@ex:lyap-basin之内。
:::

::: exercise exr:lyap-sylvester {level=3}
设$L(P) = A^{\mathsf T} P + PA$作用在$n \times n$矩阵上。

1. 对于$A = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$，针对对称的$P$计算$L(P)$。证明$L(P) = 0$恰好对$I$的倍数成立，并证明$L(P) = -I$无解。
2. 设$A^{\mathsf T} \mathbf{u} = \lambda \mathbf{u}$和$A^{\mathsf T} \mathbf{w} = \mu \mathbf{w}$，复向量$\mathbf{u}, \mathbf{w} \ne \mathbf{0}$。证明$L(\mathbf{u} \mathbf{w}^{\mathsf T}) = (\lambda + \mu) \mathbf{u} \mathbf{w}^{\mathsf T}$。
3. 推得当$A$有两个特征值，其和为$0$，例如$\pm i\omega$或$\pm 1$时，$L$不可逆。
4. 设$A$可对角化。证明$L$的特征值是$A$的特征值之和$\lambda_i + \lambda_j$，且当没有任何这样的和为$0$时，$L$可逆。
:::

::: exercise exr:lyap-cubic-blowup {level=3}
考虑 $x_1' = -x_2 + x_1^3$，由 @ex:lyap-cubic-unstable得 $x_2' = x_1 + x_2^3$，并有 $V = x_1^2 + x_2^2$与 $V(\boldsymbol{\xi}) = v_0 > 0$。

1. 证明 $V^2 \le 2(x_1^4 + x_2^4) \le 2V^2$，从而沿解有 $V^2 \le \dot V \le 2 V^2$成立。
2. 证明 $\frac{d}{dt} \frac{1}{V} \le -1$，并推知解不可能在 $t \ge 1/v_0$ 之后存在。
3. 用同样方法证明，它在$0 \le t < 1/(2 v_0)$上存在。
4. 结合@thm:exu-blowup得出结论：在$1/(2 v_0)$与$1/v_0$之间的某个时刻，有$\lVert \mathbf{x}(t) \rVert \to \infty$。
:::

::: exercise exr:lyap-krasovskii {level=3}
设$\mathbf{f}$在$\mathbb{R}^n$上属于$C^1$类，满足$\mathbf{f}(\mathbf{0}) = \mathbf{0}$，并假设对每个$\mathbf{x}$，$D\mathbf{f}(\mathbf{x}) + D\mathbf{f}(\mathbf{x})^{\mathsf T} + I$都是负半定的。

1. 证明$\mathbf{x}^{\mathsf T} \mathbf{f}(\mathbf{x}) = \int_0^1 \mathbf{x}^{\mathsf T} D\mathbf{f}(s\mathbf{x}) \mathbf{x} \, ds \le -\frac12 \lVert \mathbf{x} \rVert^2$，并推出$\lVert \mathbf{f}(\mathbf{x}) \rVert \ge \frac12 \lVert \mathbf{x} \rVert$。
2. 设 $V = \lVert \mathbf{f} \rVert^2$。证明 $\dot V = \mathbf{f}^{\mathsf T} \big( D\mathbf{f} + D\mathbf{f}^{\mathsf T} \big) \mathbf{f} \le -V$。
3. 使用@prop:lyap-sublevel证明$\mathbf{0}$是全局渐近稳定的。
4. 检查$x_1' = -2 x_1 + x_2 - x_1^3$、$x_2' = x_1 - 2 x_2 - x_2^3$的条件。
:::

::: exercise exr:lyap-lyapunov-paper {level=4 source=lyapunov1992}
Lyapunov的论文[@lyapunov1992]提出了两种方法。第二种方法使用偏差$x_1, \dots, x_n$相对于一个运动的函数$V$。

1. 找出他对稳定运动的定义，并与@def:lyap-stable进行比较。什么起着$\mathbf{p}$的作用？他的“扰动运动”是什么？
2. 找出他关于稳定性的定理：该定理使用函数$V$，其沿解的导数符号相反或为零。再找出他关于渐近稳定的定理。将这两个定理的假设分别与@thm:lyap-stability和@thm:lyap-asymptotic比较。
3. 找出他关于不稳定性的第一个定理，并与@thm:lyap-chetaev的最简单情况相比较。
4. 找出他关于常系数线性系统和二次型$V$的结果，并与@thm:lyap-equation比较。
:::

::: exercise exr:lyap-lasalle-paper {level=4 source=lasalle1960}
拉萨尔 [@lasalle1960] 证明：一个有界解若沿其有$V$不增加，则它趋于集合$\dot V = 0$中的最大不变集。

1. 找出这个定理，并用@thm:lyap-lasalle的符号写出它的前提条件。
2. 设过$\boldsymbol{\xi}$的解在$t \ge 0$内始终留在紧集$K \subseteq U$中，且在该集合上$\dot V \le 0$。证明$\{ \varphi_t(\boldsymbol{\xi}) : t \ge 0 \}$的闭包$\Omega$是紧的，并且是正不变的，再由@thm:lyap-lasalle推出拉萨尔的结论。
3. 说明他如何用这一定理估计吸引域，并与@prop:lyap-sublevel比较。
4. 取$x_1' = x_2$、$x_2' = -x_1 + x_1^3 - x_2$，其中$E = \frac12 x_2^2 + \frac12 x_1^2 - \frac14 x_1^4$。证明满足$|x_1| < 1$和$E < \frac14$的每个解都趋于$\mathbf{0}$。
:::
