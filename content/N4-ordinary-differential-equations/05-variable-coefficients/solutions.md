---
title: 答案与解法
---

## 自测

::: answer chk:lvar-global
1. 在形式$y'' + \frac1t y' + y = 0$下，系数$\frac1t$在$(-\infty, 0)$和$(0, \infty)$上连续。该定理在这两个区间上分别成立，并在其中任一个区间内的每个区间上成立。
2. 函数$x^2$不是$a(t) x + b(t)$的形式。证明中需要界$\lVert A(t)\mathbf{x} + \mathbf{b}(t) \rVert \le \lVert A(t) \rVert \lVert \mathbf{x} \rVert + \lVert \mathbf{b}(t) \rVert$：它关于$\mathbf{x}$至多线性增长，而$x^2$增长得更快。事实上，$x = 1/(1 - t)$在$t = 1$处发散。
3. 这里$\lVert A(t) \rVert = |\sin t| \le 1$且$\mathbf{b} = 0$，所以$|x(t)| \le \exp \big| \int_0^t |\sin s| \, ds \big| \le e^{|t|}$。精确解为$x = e^{1 - \cos t} \le e^2$，它是有界的。
:::

::: answer chk:lvar-solution-space
1. $A\mathbf{x}_1 = (e^t, 0) = \mathbf{x}_1'$和$A\mathbf{x}_2 = (t e^t + e^t, e^t) = \mathbf{x}_2'$。$X(t) = \begin{bmatrix} e^t & t e^t \\ 0 & e^t \end{bmatrix}$的行列式为$e^{2t} \ne 0$。由$X(0) = I$得$\Phi(t, 0) = X(t)$。
2. 第一对是：对的。因为$X(t) = \begin{bmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{bmatrix}$可逆，且满足$X' = AX$与$A = X' X^{-1} = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$。第二对：不对。在每一$t$处，函数值线性相关，但函数本身线性无关；而由@thm:lvar-dimension，同一个方程组的解不可能出现这种情况。
3. $\Phi(t, s) = \Phi(t, 0) \Phi(s, 0)^{-1}$，由@prop:lvar-principal的第一部分结合$X = \Phi(\cdot, 0)$得出。
:::

::: answer chk:lvar-wronskian
1. 矩阵$\begin{bmatrix} 1 & t & t^2 \\ 0 & 1 & 2t \\ 0 & 0 & 2 \end{bmatrix}$是三角矩阵，因此$W = 2$。
2. 由@eq:lvar-abel-two与$p = \frac1t$，得$W(t) = 2 \exp\big( -\int_1^t \frac{dr}{r} \big) = \frac2t$。
3. 第$W(\sin t, t \sin t) = \sin t (\sin t + t \cos t) - \cos t \cdot t \sin t = \sin^2 t$题。它在$0$处成立但在$t = 0$处不成立，这@prop:lvar-wronskian-zero排除了两个解。
:::

::: answer chk:lvar-variation
1. 取$y_1 = 1$、$y_2 = t$和$W = 1$，得$G(t, s) = t - s$和$y = \int_0^t (t - s) g(s) \, ds$。两次积分得到$\int_0^t \int_0^r g(s) \, ds \, dr$；交换积分次序后，结果化为同一个公式。
2. $W(y_1 + y_2, y_2) = W(y_1, y_2) + W(y_2, y_2) = W(y_1, y_2)$，而分子为$(y_1 + y_2)(s) y_2(t) - (y_1 + y_2)(t) y_2(s) = y_1(s) y_2(t) - y_1(t) y_2(s)$。
3. 取$y_1 = \cosh t$、$y_2 = \sinh t$和$W = 1$，得$G(t, s) = \cosh s \sinh t - \cosh t \sinh s = \sinh(t - s)$，所以$y(t) = \int_0^t \sinh(t - s) \, g(s) \, ds$。
:::

::: answer chk:lvar-second-order
1. @eq:lvar-indicial为$r^2 + 2r + 1 = 0$，有二重根$-1$。一个基本解系为$\frac1t$、$\frac{\ln t}{t}$。
2. 这里 $p = -2$、$w = e^{2t}$ 和 $y_1^2 = e^{2t}$，所以 $y_2 = e^t \int_0^t 1 \, ds = t e^t$。
3. 指示多项式必须是$(r - 2)(r - 3) = r^2 - 5r + 6 = r(r - 1) + ar + b$。所以$a = -4$和$b = 6$：只有$t^2 y'' - 4t y' + 6y = 0$。
:::

::: answer chk:lvar-floquet
1. 当$n = 1$时，$M = \Phi(2\pi) = \exp \int_0^{2\pi} (1 + \cos t) \, dt = e^{2\pi} \approx 535.5$。这是唯一的乘子，指数在相差$i$的整数倍的意义下为$1$。
2. 第一问：不是。乘子$3$给出的解满足$\lVert \mathbf{x}(kT) \rVert = 3^k \lVert \mathbf{x}(0) \rVert$。第二问：是。@prop:lvar-floquet-solution对应乘子$\frac12$的Floquet解为$e^{\mu t}\mathbf{p}(t)$，其中$\operatorname{Re} \mu = -\frac{\ln 2}{T} < 0$，因此它趋于$\mathbf{0}$。
3. 在起始时间$s$时，单值矩阵为$\Phi(s, 0) M \Phi(s, 0)^{-1}$，相似矩阵具有相同的迹。
:::

::: answer chk:lvar-hill
1. 对$\omega = 2$和$T = \pi$，有$\Delta = 2\cos 2\pi = 2$。这里$M = I$，所有解$c_1 \cos 2t + c_2 \sin 2t$的周期都是$\pi$。
2. $\rho^2 - 3\rho + 1 = 0$给出$\rho = \frac{3 \pm \sqrt5}{2}$，即$2.618$和$0.382$。指数的实部是$\pm \frac1T \ln 2.618 = \pm \frac{0.962}{T}$。
3. 它们的乘积为$\det M = 1$，这由@eq:lvar-det-m和$\operatorname{tr} A = 0$可得。
:::

## 练习题

::: solution exr:lvar-check-fundamental
有$X' = \begin{bmatrix} 1 & 2t \\ 0 & 2 \end{bmatrix}$，而$AX = \begin{bmatrix} 1 & 2t \\ -\frac2t + \frac2t & -2 + 4 \end{bmatrix}$。$\det X = 2t^2 - t^2 = t^2 \ne 0$，所以$X$是基本矩阵。由$X(1)^{-1} = \begin{bmatrix} 2 & -1 \\ -1 & 1 \end{bmatrix}$得
$$ \Phi(t, 1) = X(t) X(1)^{-1} = \begin{bmatrix} 2t - t^2 & t^2 - t \\ 2 - 2t & 2t - 1 \end{bmatrix} . $$
阿贝尔公式给出$\det X(t) = \det X(1) \exp \int_1^t \frac2r \, dr = t^2$，这与结果一致。
:::

::: solution exr:lvar-wronskian-exp
$W = e^t \cdot 2e^{2t} - e^t \cdot e^{2t} = e^{3t}$。特征根必须是$1$和$2$，所以方程为$y'' - 3y' + 2y = 0$，其中$p = -3$。再由@eq:lvar-abel-two得$W(t) = W(0) e^{3t} = e^{3t}$。
:::

::: solution exr:lvar-euler-cauchy-solve
@eq:lvar-indicial为$r^2 - 4r + 13 = 0$，其根为$2 \pm 3i$。由@prop:lvar-euler-cauchy，一个基本解系为$t^2 \cos(3 \ln t)$、$t^2 \sin(3 \ln t)$。条件$y(1) = 0$去掉第一个函数，而$t^2 \sin(3 \ln t)$在$t = 1$处的导数为$3$。所以$y = t^2 \sin(3 \ln t)$。它的零点是$t = e^{-k\pi/3}$，$k = 0, 1, 2, \dots$，在$(0, 1]$中有无穷多个，极限为$0$。
:::

::: solution exr:lvar-intervals
1. 标准形式包含$p = -\frac{2t}{1 - t^2}$和$q = \frac{6}{1 - t^2}$，在$(-\infty, -1)$、$(-1, 1)$和$(1, \infty)$上连续。对于$y = 3t^2 - 1$，我们得到$(1 - t^2) \cdot 6 - 2t \cdot 6t + 6(3t^2 - 1) = 0$。因此该解在$\pm 1$上成立，尽管定理并未说明这一点。
2. $\tan t$在区间$(-\frac\pi2 + k\pi, \frac\pi2 + k\pi)$上连续。由于$\int \tan t \, dt = -\ln |\cos t|$，解为$x = c / \cos t$。当$c \ne 0$时，有$|x(t)| \to \infty$（当$t \to \frac\pi2$）。
:::

::: solution exr:lvar-reduction
写成$y'' - \frac{2}{t^2} y = 0$时，$p = 0$和$w = 1$，所以取$t_0 = 1$，
$$ y_2 = t^2 \int_1^t s^{-4} \, ds = \frac13 \Big( t^2 - \frac1t \Big) . $$
因此$\frac1t$是第二个解。@eq:lvar-indicial为$r^2 - r - 2 = 0$，其根为$2$和$-1$，与前面一致。对于带非齐次项的方程，将$g = t$写成标准形式，得$W(t^2, \frac1t) = -3$和$G(t, s) = \frac13 \big( \frac{t^2}{s} - \frac{s^2}{t} \big)$。于是
$$ y = \frac13 \int_1^t \Big( t^2 - \frac{s^3}{t} \Big) ds = \frac{t^3}{4} - \frac{t^2}{3} + \frac{1}{12 t} . $$
它有$y(1) = 0$和$y'(1) = \frac34 - \frac23 - \frac1{12} = 0$。
:::

::: solution exr:lvar-sec
利用$y_1 = \cos t$、$y_2 = \sin t$和$W = 1$，由@eq:lvar-c-prime得$c_1' = -\tan t$和$c_2' = 1$，所以$c_1 = \ln \cos t$和$c_2 = t$，其中$c_1(0) = c_2(0) = 0$。于是
$$ y = \cos t \ln \cos t + t \sin t . $$
正如$t \to \frac\pi2$，$\cos t \ln \cos t \to 0$，所以$y \to \frac\pi2$。但$y' = -\sin t \ln \cos t + t \cos t \to +\infty$。解无法延伸至$\frac\pi2$，因为在该处$g$不连续。
:::

::: solution exr:lvar-constant-multipliers
1. $\Phi(t) = e^{tA}$，所以$M = e^{TA}$。由@prop:jor-power应用于若尔当标准形，若$A$的特征值为$\lambda$（重数相同），则相应的特征值为$e^{T\lambda}$。
2. $\Phi(t) = \exp \int_0^t a$，所以乘子为$M = e^{T\bar a}$。可取$B = \bar a$和$P(t) = \exp\big( \int_0^t a - t \bar a \big)$。它的周期为$T$，因为$\int_0^{t + T} a = \int_0^t a + T\bar a$。
:::

::: solution exr:lvar-step-hill
当$Q = \omega^2$时，在一段上，从该段起点取值为$(y, y')$的解，在该段终点取值为$R(y, y')$，其中
$$ R = \begin{bmatrix} \cos\theta & \frac1\omega \sin\theta \\ -\omega \sin\theta & \cos\theta \end{bmatrix} $$
而$\theta$等于$\omega$乘以该段的长度。所以$M = R_2 R_1$，并且
$$ \operatorname{tr} M = \cos\theta_2 \cos\theta_1 - \frac{\omega_1}{\omega_2} \sin\theta_2 \sin\theta_1 - \frac{\omega_2}{\omega_1} \sin\theta_2 \sin\theta_1 + \cos\theta_2 \cos\theta_1 , $$
这就是该公式。每个$R_j$的行列式都是$1$，所以$\det M = 1$，于是@thm:lvar-hill的证明适用。取$\omega_1 = 1$、$\omega_2 = 3$和$T = \pi$，得$\theta_1 = \frac\pi2$和$\theta_2 = \frac{3\pi}2$，所以$\Delta = -\frac{10}{3} \cdot 1 \cdot (-1) = \frac{10}3 > 2$。乘子为$3$和$\frac13$，所以存在一个解，其中$|y(k\pi)| + |y'(k\pi)|$按$3^k$的速度增长。
:::

::: solution exr:lvar-scalar-multiple
1. $B(t) A(t) = \int_s^t A(r) A(t) \, dr = \int_s^t A(t) A(r) \, dr = A(t) B(t)$。由乘积法则，$\frac{d}{dt} B^k = \sum_{j=0}^{k-1} B^j A B^{k-1-j} = k A B^{k-1}$。级数$\sum_k B^k/k!$和导数级数$\sum_k A B^{k-1}/(k-1)!$在紧区间上一致收敛，所以$\frac{d}{dt} e^{B} = A e^{B}$。由于$e^{B(s)} = I$，$e^{B(t)}$是主矩阵解。
2. $a(t) C$的值彼此可交换，所以$\Phi(t, s) = \exp\big( (\int_s^t a) \, C \big)$。
:::

::: solution exr:lvar-adjoint
由$X X^{-1} = I$得$X' X^{-1} + X (X^{-1})' = 0$，所以$(X^{-1})' = -X^{-1} X' X^{-1} = -X^{-1} A$。于是$\partial_s \Phi(t, s) = X(t) (X^{-1})'(s) = -\Phi(t, s) A(s)$。取$Z = X^{-1}$得$Z' = -ZA$，转置后得$(Z^{\mathsf T})' = -A^{\mathsf T} Z^{\mathsf T}$。矩阵$Z^{\mathsf T}$可逆，所以它是基本矩阵。最后$(\mathbf{y}^{\mathsf T}\mathbf{x})' = -\mathbf{y}^{\mathsf T} A \mathbf{x} + \mathbf{y}^{\mathsf T} A \mathbf{x} = 0$。
:::

::: solution exr:lvar-mathieu-compute
用龙格-库塔方法在一个周期上取$2000$步时，较大的乘子为$|\rho| = \frac12 \big( |\Delta| + \sqrt{\Delta^2 - 4} \big)$。

| $q$ | $\Delta$ | $\frac1\pi \ln \lvert\rho\rvert$ | $q/2$ |
|---|---|---|---|
| $0.05$ | $-2.00617$ | $0.02499$ | $0.025$ |
| $0.1$ | $-2.02467$ | $0.04994$ | $0.05$ |
| $0.2$ | $-2.09858$ | $0.09954$ | $0.1$ |
| $0.3$ | $-2.22149$ | $0.14846$ | $0.15$ |
| $0.5$ | $-2.61242$ | $0.24315$ | $0.25$ |

当$q$很小时，增长率接近$q/2$。乘子为负，所以增长解在每个周期内变号。对$q = 0.1$，在$\Delta(a) + 2$上二分，得$a = 0.89877$和$a = 1.09873$。位于$a = 1$处的共振舌宽度为$0.19997$，接近$2q$。
:::

::: solution exr:lvar-lean
引理`Matrix.det_fin_two_of`把行列式展开为$e^t \cdot 2e^{2t} - e^{2t} e^t$，`Real.exp_add`则把$e^{3t}$写成$e^t e^{2t}$。已对照 Mathlib 校验该文件。

```lean
open Real

theorem lvar_wronskian_exp (t : ℝ) :
    !![exp t, exp (2 * t); exp t, 2 * exp (2 * t)].det = exp (3 * t) := by
  rw [Matrix.det_fin_two_of]
  have h : exp (3 * t) = exp t * exp (2 * t) := by
    rw [← Real.exp_add]
    ring_nf
  rw [h]
  ring
```
:::

::: solution exr:lvar-normal-form
设 $w = \exp\big( -\frac12 \int p \big)$，所以 $w' = -\frac12 p w$ 和 $w'' = \big( \frac{p^2}{4} - \frac{p'}{2} \big) w$。对于 $y = uw$，
$$ y'' + p y' + q y = w \Big( u'' - p u' + \Big( \frac{p^2}{4} - \frac{p'}{2} \Big) u + p u' - \frac{p^2}{2} u + q u \Big) = w \Big( u'' + \Big( q - \frac{p'}{2} - \frac{p^2}{4} \Big) u \Big) . $$
由于$w \ne 0$，$y$满足第一个方程，当且仅当$u$满足第二个方程。对于贝塞尔方程，$p = \frac1t$和$q = 1 - \frac{\nu^2}{t^2}$，且$w = t^{-1/2}$。新方程为
$$ u'' + \Big( 1 + \frac{\frac14 - \nu^2}{t^2} \Big) u = 0 . $$
对于$\nu = \frac12$来说是$u'' + u = 0$，所以解是$y = t^{-1/2} (c_1 \cos t + c_2 \sin t)$。
:::

::: solution exr:lvar-abel-direct
1. $W' = y_1 y_2'' - y_1'' y_2 = y_1(-p y_2' - q y_2) - (-p y_1' - q y_1) y_2 = -p W$. 所以 $\big( W e^{\int_{t_0}^t p} \big)' = 0$，和 $W = C \exp\big( -\int_{t_0}^t p \big)$。
2. 设Wronskian矩阵的各行为$\mathbf{r}_i = (y_1^{(i)}, \dots, y_n^{(i)})$，$i = 0, \dots, n-1$。行列式对每一行都是线性的，因此$W'$是$n$个行列式之和，每个行列式由把某一行$\mathbf{r}_i$替换为$\mathbf{r}_i' = \mathbf{r}_{i+1}$而得到。当$i < n - 1$时，该行列式有两行相同，故为$0$。当$i = n - 1$时，方程给出$\mathbf{r}_n = -\sum_{k=0}^{n-1} p_k \mathbf{r}_k$。按最后一行的线性性质，每个含$k < n - 1$的项仍有两行相同，而含$k = n - 1$的项为$-p_{n-1} W$。
:::

::: solution exr:lvar-lyapunov-change
1. 一个解是$\mathbf{x} = \Phi(t)\mathbf{c} = P(t) e^{tB} \mathbf{c}$，所以$\mathbf{y} = P^{-1}\mathbf{x} = e^{tB}\mathbf{c}$，且$\mathbf{y}' = B\mathbf{y}$。由$P = \Phi e^{-tB}$得$P' = A\Phi e^{-tB} - \Phi e^{-tB} B = AP - PB$。
2. 这些解为$\mathbf{x} = Q(t) e^{tC} \mathbf{c}$，所以$Q(t) e^{tC}$是基本解矩阵，且由@prop:lvar-principal可得$\Phi(t) = Q(t) e^{tC} Q(0)^{-1}$。取$Q(T) = Q(0)$，得到$M = \Phi(T) = Q(0) e^{TC} Q(0)^{-1}$。
:::

::: solution exr:lvar-multiplier-product
1. 用$(y, y')$写出的系统，其矩阵为$\begin{bmatrix} 0 & 1 \\ -q & -p \end{bmatrix}$，迹为$-p$，因此由@eq:lvar-det-m得$\det M = \exp\big( -\int_0^T p \big)$。若$\int_0^T p < 0$，两个乘子之积大于$1$，所以有$|\rho| > 1$；由@prop:lvar-multiplier-stability的第3部分，存在无界解。
2. 由$y = e^{-\gamma t} u$得$y' = e^{-\gamma t}(u' - \gamma u)$和$y'' = e^{-\gamma t}(u'' - 2\gamma u' + \gamma^2 u)$，所以$y'' + 2\gamma y' = e^{-\gamma t}(u'' - \gamma^2 u)$。因此，当且仅当$u$满足Mathieu方程（其中$a - \gamma^2$）时，$y$是阻尼方程的解。Floquet解$u$满足$u(t + \pi) = \rho u(t)$，给出$y(t + \pi) = e^{-\gamma\pi} \rho \, y(t)$，所以乘子为$e^{-\gamma\pi}\rho$。当$|\rho| < e^{\gamma\pi}$同时成立时，所有解趋于$0$。对于$\gamma > 0$，由于实$\rho$满足$\rho_1 \rho_2 = 1$和$|\Delta| = |\rho| + 1/|\rho|$，这恰好当$|\Delta(a - \gamma^2, q)| < 2\cosh \gamma\pi$时成立。阻尼使不稳定带变窄，并使其离开轴线$q = 0$。
:::

::: solution exr:lvar-floquet-paper
1. 设$y_1, \dots, y_n$是基本解系，$Y(t)$是以这些解为列的伴随系统矩阵。则对可逆矩阵$M$，如@eq:lvar-shift所示，有$Y(t + T) = Y(t) M$。若$M\mathbf{v} = \rho\mathbf{v}$，则解$y = \sum_k v_k y_k$满足$y(t + T) = \rho\, y(t)$。若根互不相同，则特征向量构成$\mathbb{C}^n$的一组基，它们给出的$n$个解构成基本解系。
2. 取Jordan链$M\mathbf{v}_1 = \rho \mathbf{v}_1$，$M\mathbf{v}_2 = \rho\mathbf{v}_2 + \mathbf{v}_1$，并设它们给出的解为$y_1$，$y_2$。则$y_1(t + T) = \rho y_1(t)$和$y_2(t + T) = \rho y_2(t) + y_1(t)$。由@prop:lvar-floquet-solution，得$y_1 = e^{\mu t} p_1$，其中$p_1$的周期为$T$。令$p_2 = e^{-\mu t} y_2 - \frac{t}{\rho T} p_1$。则
$$ p_2(t + T) = \frac{1}{\rho} e^{-\mu t} \big( \rho y_2(t) + y_1(t) \big) - \frac{t + T}{\rho T} p_1(t) = e^{-\mu t} y_2(t) - \frac{t}{\rho T} p_1(t) = p_2(t) . $$
所以$y_2 = e^{\mu t}\big( p_2 + \frac{t}{\rho T} p_1 \big)$，即一个周期函数加上$t$乘以一个周期函数，再乘以$e^{\mu t}$。
:::

::: solution exr:lvar-hill-paper
1. 逐项计算，$y'' = -\sum_j (c + 2j)^2 b_j e^{i(c + 2j)t}$；在$Qy = \sum_{m, k} \theta_m b_k e^{i(c + 2m + 2k)t}$中，满足$m + k = j$的项给出$e^{i(c + 2j)t}$的系数$\sum_k \theta_{j-k} b_k$。比较$y'' + Qy = 0$中同类项的系数，得到方程组。
2. 由于$-2q\cos 2t = -q e^{2it} - q e^{-2it}$，各系数如上所述。对于$c = 1$，只保留$b_{-1}$和$b_0$时，$j = 0$和$j = -1$对应的方程为
$$ b_0 = a b_0 - q b_{-1} , \qquad b_{-1} = -q b_0 + a b_{-1} . $$
它们有非零解当且仅当$(a - 1)^2 - q^2 = 0$，即$a = 1 \pm q$。当$q = 0.1$时，这给出$0.9$和$1.1$，与计算得的$0.89877$和$1.09873$矛盾；误差接近$q^2/8$。当$c = 1$时，$e^{i(1 + 2j)t}$中每一项在$t \mapsto t + \pi$下变号，所以$y(t + \pi) = -y(t)$。于是$-1$是一个乘子，且$\Delta = -2$；由@thm:lvar-hill，这正是稳定性发生改变之处。
:::
