---
title: 答案与解法
---

## 自我检测

::: answer chk:sosc-opening
1. 这里 $U = \frac14(q^2 - 1)^2$，且 $U' = q(q^2 - 1)$，所以平衡点是 $0$、$1$ 和 $-1$。我们有 $U'' = 3q^2 - 1$。在 $\pm1$ 处，它的值是 $2$，所以这些点是严格极小值点，并且是稳定的。在 $0$ 处，它的值是 $-1$，所以由 @prop:sosc-maximum-unstable 可知 $0$ 不稳定。
2. 不对。在桌面上，势能是常数，所以最小值不是严格的。一个微小的推力就会导致$q = a + bt$，小球会离开每一个有界邻域。有摩擦的话它会停下，但自然系统没有摩擦。
3. 这里 $p = v$，所以 $V = qv$。方程是 $q'' = \sin q$，所以 $\dot{V} = v^2 + q\sin q$。当 $\lvert q\rvert < \pi$ 且 $(q, v) \ne (0, 0)$ 时，它是正的。
:::

::: answer chk:sosc-linearization
1. $T = \frac12m(1 + 4k^2x^2)x'^2$，$U = mgkx^2$。所以 $T_0 = m$，$U_0 = 2mgk$，频率是 $\sqrt{U_0/T_0} = \sqrt{2gk}$。
2. 由@eq:sosc-congruence可知，当坐标发生变化时，两个数都乘以相同的因数$J^2$，因此商$U_0/T_0$保持不变。
3. 没有。这里 $U_0 = 0$，而由 @pit:sosc-flat 可知，对于这个 $L_2$，既有稳定系统，也有不稳定系统。
:::

::: answer chk:sosc-normal-modes
1. $(2 - \lambda)^2 - 1 = 0$给出$\lambda_1 = 1$，其形状为$(1, -1)$，以及$\lambda_2 = 3$，其形状为$(1, 1)$。
2. $q(t) = (a + bt)s_1 + A\cos(2t - \delta)\,s_2$，其中数字为 $a$、$b$、$A$、$\delta$。当且仅当 $b = 0$ 时，运动是周期性的。
3. 矩阵是对称的，所以 $s_j \cdot U_0s_k = s_k \cdot U_0s_j$。左边是 $\lambda_k\,s_j \cdot T_0s_k$，右边是 $\lambda_j\,s_k \cdot T_0s_j = \lambda_j\,s_j \cdot T_0s_k$。因此 $(\lambda_k - \lambda_j)\,s_j \cdot T_0s_k = 0$，且第一个因子不是 $0$。
:::

::: answer chk:sosc-examples
1. 以秒为单位时，频率是$0.765367\sqrt{g/\ell}$。所以周期是$2\pi/(0.765367\sqrt{9.81}) \approx 2.62$秒。
2. 不对。初始状态 $(A, A)$ 是第一个形状的倍数，所以只有第一种模式在动。两个单摆以恒定的振幅 $A$ 摆动，弹簧始终不被拉伸。
3. $U_2 = \frac12k\sum(q_{j+1} - q_j)^2$为 $0$ 当且仅当所有差值都是 $0$。这时所有 $q_j$ 都等于 $q_0 = 0$。所以 $U_0$ 是正定的，所有根都是正数。
:::

::: answer chk:sosc-rayleigh
1. $R(1, 1) = (2 + 1)/(2 + 1 + 1 + 1) = \frac35$，所以 $\nu_1 \le \sqrt{3/5} = 0.774597$。真值是 $0.765367$。
2. 质量块 $i$ 和 $j$ 之间新加的弹簧给 $q \cdot U_0q$ 增加了 $k'(q_i - q_j)^2$。这种形式是半正定的，所以由 @prop:sosc-stiffer 可知，没有频率会下降。若某个模态满足 $q_i = q_j$，它的频率保持不变。
3. 没有。取 $q_1 = 0$ 时，方程是 $(2 - r\lambda)(1 - \lambda) - 1 = r\lambda^2 - (2 + r)\lambda + 1 = 0$。左边在 $\lambda = 0$ 处是 $1$，在 $\lambda = 1$ 处是 $-1$，在 $\lambda = 1 + \frac2r = \frac{11}{3}$ 处是 $1$。
:::

::: answer chk:sosc-forced
1. $f_1 = \sqrt2$，$f_2 = 0$。所以唯一的共振发生在 $\Omega = 1$。第二个模式感受不到这个力。
2. 第一个形状是$s_1 = (1, 1, 1)/\sqrt{2 + r}$，所以$f_1 = 1/\sqrt{2 + r}$。方程$y_1'' = f_1\cos\Omega t$给出$y_1 = -f_1\cos(\Omega t)/\Omega^2 + a + bt$。对于每个 $\Omega > 0$，力引起的是整个分子的有界运动。其中 $a + bt$ 这一部分来自初始条件。
3. 由@eq:sosc-amplitude可知振幅为$1/\sqrt{(1 - \Omega^2)^2 + 0.01\,\Omega^2}$。在$\Omega = 1$处振幅为$10$。当 $\Omega = 0$ 接近时，振幅接近$1$。
:::

::: answer chk:sosc-parametric
1. 初始状态为$(1, 0)$和$(0, 1)$的解分别是$\cos\nu t$和$\sin(\nu t)/\nu$。所以
$$ M = \begin{pmatrix} \cos\nu\tau & \sin(\nu\tau)/\nu \\ -\nu\sin\nu\tau & \cos\nu\tau \end{pmatrix} , \qquad \det M = \cos^2\nu\tau + \sin^2\nu\tau = 1 . $$
2. 在半周期时，$1.5$秒。系数必须以摆动频率的两倍变化。
3. 这个估计值是 $\Omega = \sqrt{2g\ell}/d = \sqrt{2 \cdot 9.81 \cdot 0.2}/0.003 \approx 660$ 弧度每秒。相当于 $660 \cdot 60/(2\pi) \approx 6300$ 转每分钟。这里 $d/\ell = 0.015$ 很小，因此极限条件对线性方程是一个良好的近似。
:::

## 习题

::: solution exr:sosc-two-masses
势能是 $\frac12k\bigl( q_1^2 + (q_2 - q_1)^2 + q_2^2 \bigr)$。因此 $T_0 = mI$ 和 $U_0 = k\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$。当 $\mu = m\lambda/k$ 时，方程变为 $(2 - \mu)^2 - 1 = 0$，所以 $\mu = 1$ 或 $\mu = 3$。

固有频率是 $\sqrt{k/m}$，对应形状为 $(1, 1)$；以及 $\sqrt{3k/m}$，对应形状为 $(1, -1)$。在第一种模式中，中间的弹簧长度不变。在第二种模式中，两个质量块彼此反向运动。
:::

::: solution exr:sosc-free-chain
这是@ex:sosc-co2，其中$r = 1$。以$k/m$为单位时，根为$0$、$1$和$1 + 2 = 3$。形状为$(1, 1, 1)$、$(1, 0, -1)$和$(1, -2, 1)$。

验证最后一个：$U_0(1, -2, 1) = (3, -6, 3) = 3\,(1, -2, 1)$。零模是$(1, 1, 1)$，表示整条链沿直线运动。
:::

::: solution exr:sosc-peak
由@eq:sosc-amplitude可知，振幅为$1/\sqrt{(1 - \Omega^2)^2 + 0.01\,\Omega^2}$。它给出

| $\Omega$ | $0.9$ | $1$ | $1.1$ | $2$ |
| --- | --- | --- | --- | --- |
| 振幅 | $4.76$ | $10$ | $4.22$ | $0.333$ |

最大振幅出现在$\Omega = \sqrt{1 - 0.005} = 0.997497$。此时 $(1 - \Omega^2)^2 = 0.000025$，$0.01\,\Omega^2 = 0.00995$，所以振幅为$1/\sqrt{0.009975} = 10.0125$。峰值在$1$左侧一点，也略高于$10$。
:::

::: solution exr:sosc-well
$U = \frac12q^2 + \frac1q$，$U' = q - \frac{1}{q^2}$，它在 $q > 0$ 上仅在 $q = 1$ 处为 $0$。在该点 $U'' = 1 + \frac{2}{q^3} = 3 > 0$。所以 $1$ 是严格极小值，由 @thm:sosc-lagrange-dirichlet 可知它是稳定的。取 $T_0 = 1$ 和 $U_0 = 3$ 时，频率是 $\sqrt3$。
:::

::: solution exr:sosc-equilibria
常值曲线 $q(t) = p$ 满足 $q' = 0$ 和 $q'' = 0$。那么 @eq:lagm-natural-equations 的左边是 $0$。所以该曲线是运动，当且仅当对所有 $i$ 都有 $\partial U/\partial q^i(p) = 0$，也就是当 $dU(p) = 0$ 时。

在坐标卡中，场为$Z(q, v) = (v, a(q, v))$，其中$a(q, v)$是加速度的方程@eq:lagm-natural-equations的解。若$Z(q, v) = 0$，则$v = 0$，且$a(q, 0) = 0$。对 $v = 0$，方程为$\sum_jg_{ij}(q)\,a^j(q, 0) = -\partial U/\partial q^i(q)$。矩阵$(g_{ij})$可逆，所以$a(q, 0) = 0$当且仅当$dU(q) = 0$。
:::

::: solution exr:sosc-double
在$(0, 0)$附近，令$\cos\Delta = 1$，$\sin\theta_i = \theta_i$，并略去含$\sin\Delta\,\theta_i'^2$的项，这些项是三阶的。方程变为$2\theta_1'' + \theta_2'' = -2\theta_1$和$\theta_1'' + \theta_2'' = -\theta_2$。这些方程对应矩阵@eq:sosc-double-matrices，而由$\lambda^2 - 4\lambda + 2 = 0$得到$\nu^2 = 2 \mp \sqrt2$。

在$(0, \pi)$处令$\theta_2 = \pi + \phi$。现在，一阶近似下$\cos\Delta = -1$，$\sin\theta_2 = -\phi$。方程变为$2\theta_1'' - \phi'' = -2\theta_1$和$-\theta_1'' + \phi'' = \phi$，所以
$$ T_0 = \begin{pmatrix} 2 & -1 \\ -1 & 1 \end{pmatrix} , \qquad U_0 = \begin{pmatrix} 2 & 0 \\ 0 & -1 \end{pmatrix} , \qquad \det(U_0 - \lambda T_0) = (2 - 2\lambda)(-1 - \lambda) - \lambda^2 = \lambda^2 - 2 . $$
根是 $\lambda = \pm\sqrt2$。对 $s = (u, w)$，第二行给出 $-w = \lambda(w - u)$，所以 $w/u = \lambda/(1 + \lambda)$。当 $\sqrt2$ 时这是 $2 - \sqrt2$，当 $-\sqrt2$ 时这是 $2 + \sqrt2$。

令 $\kappa = 2^{1/4}$。线性化系统的每个运动都是 $A\cos(\kappa t - \delta)\,(1, 2 - \sqrt2) + (ae^{\kappa t} + be^{-\kappa t})\,(1, 2 + \sqrt2)$。一个模式是振荡。对每个满足 $a \ne 0$ 的初始状态，另一部分都会增长。
:::

::: solution exr:sosc-beat-period
在时刻$t$，第一个单摆的振幅为$A\lvert\cos\frac12(\nu_2 - \nu_1)t\rvert$。慢因子变号不会改变单摆摆动的幅度。函数$\lvert\cos x\rvert$的周期为$\pi$，所以振幅的周期为$T$，满足$\frac12(\nu_2 - \nu_1)T = \pi$，即$T = 2\pi/(\nu_2 - \nu_1)$。对$\lvert\sin x\rvert$和第二个单摆也是如此。

由于$\nu_2^2 - \nu_1^2 = 2\eta$，我们有$\nu_2 - \nu_1 = 2\eta/(\nu_1 + \nu_2)$。所以$T = \pi(\nu_1 + \nu_2)/\eta$。当$\eta \to 0$时，$\nu_2$趋近于$\nu_1 = \sqrt{g/\ell}$，而$T$与$2\pi\sqrt{g/\ell}/\eta$的商趋近于$1$。当$g/\ell = 1$且$\eta = 0.1$时，这两个值分别是$65.83$和$62.83$。
:::

::: solution exr:sosc-co2-modes
对于$s = (u_1, u_2, u_3)$，方程$U_0s = \lambda T_0s$是
$$ (1 - \lambda)u_1 = u_2 , \qquad (2 - r\lambda)u_2 = u_1 + u_3 , \qquad (1 - \lambda)u_3 = u_2 . $$
第一个和第三个得到$(1 - \lambda)(u_1 - u_3) = 0$。

若$\lambda = 1$，则$u_2 = 0$，$u_3 = -u_1$。这是形状$(1, 0, -1)$。

若$\lambda \ne 1$，则$u_1 = u_3$，且非$0$，否则$s = 0$。取$u_1 = 1$。则$u_2 = 1 - \lambda$且$(2 - r\lambda)(1 - \lambda) = 2$，即$\lambda(r\lambda - r - 2) = 0$。根$\lambda = 0$的形状为$(1, 1, 1)$，而$\lambda = 1 + \frac2r$的形状为$(1, -\frac2r, 1)$。

当$r \to \infty$时，前两个模式保持不变。第三个根趋于$1$，其形状趋于$(1, 0, 1)$。因此重的中原子静止下来，每个外原子都像固定在墙上一样，靠自己的弹簧摆动，频率为$1$。
:::

::: solution exr:sosc-stiffer
1. 设$R'$为$(T_0, U_0')$的商。对每个$x \ne 0$，有$x \cdot U_0'x \ge x \cdot U_0x$，所以$R'(x) \ge R(x)$。于是对每个子空间$S$，$R'$在$S$上的最大值至少是$R$在$S$上的最大值。对所有维数为$k$的$S$取最小值。由@eq:sosc-minmax得$\lambda_k' \ge \lambda_k$。

2. 矩阵$T_0'$是正定的，因为它是正定矩阵与正半定矩阵的和。对于$x \ne 0$，我们有$x \cdot T_0'x \ge x \cdot T_0x > 0$和$x \cdot U_0x \ge 0$，所以$R'(x) \le R(x)$。再次由@eq:sosc-minmax得到$\lambda_k' \le \lambda_k$。

在例子中取$U_0 = -1$、$T_0 = 1$和$T_0' = 2$。于是$\lambda_1 = -1$，$\lambda_1' = -\frac12 > \lambda_1$。
:::

::: solution exr:sosc-two-forms
设$e = (e_1, e_2)$和$f = (f_1, f_2)$是使两个二次型都对角化的基。两个二次型的矩阵分别为$\frac12\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$和$\frac12\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$。对角化意味着，在两种形式下，$e$与$f$的乘积均为$0$：
$$ e_1f_1 - e_2f_2 = 0 , \qquad e_2f_1 + e_1f_2 = 0 . $$
这是关于$(f_1, f_2)$的两个线性方程，其行列式为$e_1^2 + e_2^2 > 0$。于是$f = 0$，这对基向量是不可能的。两个二次型都不是正定的，所以@thm:sosc-normal-modes不适用。
:::

::: solution exr:sosc-normal-modes
矩阵$T_0$是正定的，所以$T_0 = CC^{\mathsf T}$，其中矩阵$C$可逆。矩阵$A = C^{-1}U_0C^{-\mathsf T}$是对称的，因为$U_0$是对称的。由@thm:spectral-real可知，存在实特征值$\lambda_1 \le \dots \le \lambda_n$和标准正交基$x_1, \dots, x_n$，满足$Ax_k = \lambda_kx_k$。令$s_k = C^{-\mathsf T}x_k$。这些列向量构成一个基，因为$C^{-\mathsf T}$可逆。

我们来验证@eq:sosc-orthogonal。首先，$s_j \cdot T_0s_k = (C^{\mathsf T}s_j) \cdot (C^{\mathsf T}s_k) = x_j \cdot x_k$，当$j = k$时取值为$1$，否则为$0$。另外，$U_0 = CAC^{\mathsf T}$，所以$U_0s_k = CAx_k = \lambda_kCx_k = \lambda_kCC^{\mathsf T}s_k = \lambda_kT_0s_k$。

根：$U_0 - \lambda T_0 = C(A - \lambda I)C^{\mathsf T}$，所以$\det(U_0 - \lambda T_0) = (\det C)^2\det(A - \lambda I)$。左边的根就是$A$的特征值，计入重数。

设 $q = \sum_ky_ks_k$。则 $q' \cdot T_0q' = \sum_{j,k}y_j'y_k'\,s_j \cdot T_0s_k = \sum_k(y_k')^2$，且 $q \cdot U_0q = \sum_{j,k}y_jy_k\lambda_k\,s_j \cdot T_0s_k = \sum_k\lambda_ky_k^2$。这是 @eq:sosc-diagonal。方程 $T_0q'' + U_0q = 0$变为 $\sum_k(y_k'' + \lambda_ky_k)\,T_0s_k = 0$。列向量 $T_0s_k$线性无关，因此每个括号内是 $0$。

如果$U_0$是正定的，则$\lambda_k = s_k \cdot U_0s_k > 0$。
:::

::: solution exr:sosc-lagrange-dirichlet
取一个关于$p$的图表，以及其中点$p$的一个开邻域$W$，使得对所有$q \in W$有$U(q) > U(p)$，$q \ne p$。由于$p$是严格局部极小值，这样的邻域存在。由@prop:sosc-equilibria可知，点$(p, 0)$是$Z$的平衡点，因为局部极小值是一个临界点。在开集$W \times \mathbb{R}^n$上定义$V = E - U(p)$，如@eq:sosc-lyapunov所述。我们验证@def:lyap-function的两个条件。

1. $V(p, 0) = 0$. 设 $(q, v) \ne (p, 0)$. 若 $q \ne p$, 则 $U(q) - U(p) > 0$ 和 $T \ge 0$。若 $q = p$, 则 $v \ne 0$ 和 $T(p, v) > 0$, 因为动能是正定的。所以 $V(q, v) > 0$。
2. 能量在每一条运动路径上保持不变（@thm:lagm-energy），所以$\dot{V} = 0 \le 0$。

所以$V$是$(p, 0)$处的李雅普诺夫函数，且由@thm:lyap-stability可知该平衡点是稳定的。

条件1用到了严格极小值。如果任意接近$p$的点$q \ne p$都满足$U(q) = U(p)$，那么这些点处$V(q, 0) = 0$，条件不成立。一个邻域就够了，因为李雅普诺夫函数的定义只要求在平衡点附近有一个开集，不要求整个空间。这样定理就能保证：从$(p, 0)$附近出发的运动，对所有$t \ge 0$都留在某个小球内。
:::

::: solution exr:sosc-chain
设$\theta = j\pi/(n + 1)$，并对$i = 0, \dots, n + 1$取$u_i = \sin i\theta$。则$u_0 = 0$，$u_{n+1} = \sin j\pi = 0$，正合固定端的要求。当$1 \le i \le n$时，由公式$\sin(i - 1)\theta + \sin(i + 1)\theta = 2\cos\theta\sin i\theta$得到
$$ k(-u_{i-1} + 2u_i - u_{i+1}) = 2k(1 - \cos\theta)\,u_i = 4k\sin^2\tfrac{\theta}{2}\;u_i . $$
所以列向量$s = (u_1, \dots, u_n)$满足$U_0s = \lambda\,ms$，其中$\lambda = 4\frac km\sin^2\frac{\theta}{2}$。它不是$0$，因为当$0 < \theta < \pi$时$u_1 = \sin\theta > 0$。式子$\lambda$的平方根是@eq:sosc-chain-frequencies。

对于$j = 1, \dots, n$，角度$\theta/2$不同且位于$(0, \frac{\pi}{2})$，其中正弦函数递增。因此有$n$个不同的根。多项式@eq:sosc-secular的次数为$n$，所以这些就是全部的根。

两种形状对应不同的根，所以由@chk:sosc-normal-modes的第三问，当$j \ne k$时$s_j \cdot T_0s_k = 0$。这里$T_0 = mI$，所以$s_j \cdot s_k = 0$。
:::

::: solution exr:sosc-interlace
取$H$的一个基。在此基下，$T_2$和$U_2$的限制的矩阵都是$n - 1$阶对称矩阵，且第一个是正定的。所以@thm:sosc-normal-modes和@prop:sosc-minmax在$H$上成立，并且商就是$R$的限制。设$s_1', \dots, s_{n-1}' \in H$是$H$上的形状。

$H$上的第一个公式说明：$\lambda_k'$是$\max_SR$在$S \subseteq H$上的最小值，其中S的维数为$k$。这些是$\mathbb{R}^n$中维数为$k$的部分子空间，因此有$\lambda_k' \ge \lambda_k$。$H$上的第二个公式考虑维数为$(n - 1) - k + 1 = n - k$的子空间。所以$\lambda_k'$是$\min_SR$在$S \subseteq H$上的最大值，其中S的维数为$n - k$。在所有$S \subseteq \mathbb{R}^n$上，这个最大值为$\lambda_{k+1}$，其中S的维数为$n - k = n - (k + 1) + 1$。所以$\lambda_k' \le \lambda_{k+1}$。

设$s_k \in H$。由$U_0s_k = \lambda_kT_0s_k$，对所有$h \in H$有$h \cdot U_0s_k = \lambda_k\,h \cdot T_0s_k$。这是限制形式下模态的方程，形状为$s_k$，$\lambda_k$不变。

现在设各$\lambda_i$互不相同，并假设$\lambda_k' = \lambda_k$。$s_1', \dots, s_k'$的张成空间维数为$k$，$s_k, \dots, s_n$的张成空间维数为$n - k + 1$。两维数之和为$n + 1$，所以它们有公共向量$x \ne 0$。于是$R(x) \le \lambda_k' = \lambda_k$。写$x = \sum_{i \ge k}y_is_i$。那么$R(x)$是以$y_i^2$为权重、由数$\lambda_i$和$i \ge k$构成的加权平均。它至多等于其中最小者，只有当对$i > k$有$y_i = 0$时才行。所以是$x$和$s_k$的倍数，并且$s_k \in H$。

假设$\lambda_k' = \lambda_{k+1}$。$s_k', \dots, s_{n-1}'$的张成空间维数为$n - k$，$s_1, \dots, s_{k+1}$的张成空间维数为$k + 1$。公共向量$x \ne 0$满足$R(x) \ge \lambda_{k+1}$，且是$\lambda_1, \dots, \lambda_{k+1}$的加权平均。所以$x$是$s_{k+1}$的倍数，并且$s_{k+1} \in H$。如果没有形状属于$H$，这两个等式都不可能成立。
:::

::: solution exr:sosc-rayleigh1877
1. 代入$u = 2\lvert x\rvert/l$后，两个积分为
$$ \int y^2\,dx = l\int_0^1(1 - u^n)^2\,du = l\Bigl( 1 - \frac{2}{n + 1} + \frac{1}{2n + 1} \Bigr) = \frac{2n^2\,l}{(n + 1)(2n + 1)} , $$
$$ \int y_x^2\,dx = l \cdot \frac{4n^2}{l^2}\int_0^1u^{2n-2}\,du = \frac{4n^2}{(2n - 1)\,l} . $$
频率的平方等于$F\int y_x^2\,dx$除以$\rho\int y^2\,dx$，这就是公式。

2. 设$h(n) = 2(2n^2 + 3n + 1)/(2n - 1)$。$h'$的分子是$2$乘$(4n + 3)(2n - 1) - 2(2n^2 + 3n + 1) = 4n^2 - 4n - 5$。当$n \ge 1$时，它的符号在$n = \frac12(1 + \sqrt6) = 1.72474$处由负变正，所以最小值在那里取得。在这个$n$处，导数之商给出$h = 2(4n + 3)/2 = 4n + 3 = 5 + 2\sqrt6 = 9.8990$。对$n = 1$和$n = 2$，系数分别为$12$和$10$，而$\pi^2 = 9.8696$。所有的猜测都偏大，其中最好的一个偏高$0.3$%。

3. 设$y$连续，导数分段连续，且$y(\pm l/2) = 0$。在$(-l/2, l/2)$上令$c(x) = \cos(\pi x/l)$，$y = cw$。则$y' = cw' + c'w$，又因为$c'' = -(\pi/l)^2c$，
$$ (y')^2 = c^2(w')^2 + \bigl( cc'w^2 \bigr)' - cc''w^2 = c^2(w')^2 + \bigl( cc'w^2 \bigr)' + \Bigl( \frac{\pi}{l} \Bigr)^2y^2 . $$
我们有$cc'w^2 = -\frac{\pi}{l}\tan\frac{\pi x}{l}\;y^2$。在端点附近，$\lvert y\rvert$至多是到端点距离的常数倍，而正切至多是该距离倒数的常数倍。所以在两端都有$cc'w^2 \to 0$。在$[-l/2 + \delta, l/2 - \delta]$上积分，再令$\delta \to 0$。结果是$\int(y')^2\,dx \ge (\pi/l)^2\int y^2\,dx$。所以该常数因子至少为$\pi^2$，当$y = \cos(\pi x/l)$时等于$\pi^2$。
:::

::: solution exr:sosc-kapitza1951
1. 固定$\bar{q}$，把$\xi'' = \frac{d\,\Omega^2}{\ell}\cos\Omega t\,\sin\bar{q}$积分两次。平均值为$0$的周期解是$\xi = -\frac d\ell\cos\Omega t\,\sin\bar{q}$。当$d/\ell$小时，它也小。

2. 把$\sin q \approx \sin\bar{q} + \xi\cos\bar{q}$代入方程。$\cos\Omega t$和$\xi$的平均值都是$0$，$\cos^2\Omega t$的平均值是$\frac12$。因此，$-\frac g\ell(\sin\bar{q} + \xi\cos\bar{q})$的平均值是$-\frac g\ell\sin\bar{q}$，$\frac{d\,\Omega^2}{\ell}\cos\Omega t\,(\sin\bar{q} + \xi\cos\bar{q})$的平均值是$-\frac{d^2\Omega^2}{2\ell^2}\sin\bar{q}\cos\bar{q}$。两者相加，就是关于$\bar{q}$的方程。

3. 势能是
$$ V(\bar{q}) = -\frac g\ell\cos\bar{q} + \frac{d^2\Omega^2}{4\ell^2}\sin^2\bar{q} , \qquad V'(\bar{q}) = \sin\bar{q}\,\Bigl( \frac g\ell + \frac{d^2\Omega^2}{2\ell^2}\cos\bar{q} \Bigr) . $$
平衡点为$0$和$\pi$，以及当$d^2\Omega^2 > 2g\ell$时满足$\cos\bar{q} = -2g\ell/(d^2\Omega^2)$的角。二阶导数是$V'' = \frac g\ell\cos\bar{q} + \frac{d^2\Omega^2}{2\ell^2}\cos2\bar{q}$。在$0$处为正，所以最低位置是稳定的。

在$\pi$处，它是$\frac{d^2\Omega^2}{2\ell^2} - \frac g\ell$。所以竖直位置在$d^2\Omega^2 > 2g\ell$时稳定，在$d^2\Omega^2 < 2g\ell$时不稳定。当$d^2\Omega^2 = 2g\ell$时，我们有$V' = \frac g\ell\sin\bar{q}\,(1 + \cos\bar{q})$。它在$\pi$之前为正，之后为负，所以$\pi$是严格极大值，因而不稳定。这正是@prop:sosc-kapitza的条件。在中间那些角处，令$B = \frac{d^2\Omega^2}{2\ell^2}$。则$\frac g\ell = -B\cos\bar{q}$和$V'' = B(-\cos^2\bar{q} + 2\cos^2\bar{q} - 1) = -B\sin^2\bar{q} < 0$，所以这些平衡点不稳定。

它们是$\pi$附近势阱的阱壁顶端。设$\psi$是满足$\cos\psi = 2g\ell/(d^2\Omega^2)$的角，$0 < \psi < \frac\pi2$。在慢速运动中，从静止出发且偏离竖直位置不到$\psi$的杆，会绕这个位置摆动。偏离更大时，杆会倒下。

4. 有两个步骤没有证明。我们在关于$\xi$的方程中略去了较小的项，并用一个周期内的平均值代替了快速变化的项。要严格说明这一点，就必须估计$q$与$\bar{q}$在长时间内的差。第11章讨论这个问题。
:::

::: solution exr:sosc-compute
对$21$的速率调用`Inverted(0.1, w, 2000)`。表中列出直到$14$的所有偶数速率，然后是阈值附近的速率和最后一个速率。

| $\Omega$ | $10$ | $11$ | $12$ | $13$ | $14$ | $14.5$ | $15$ | $20$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\operatorname{tr}M$ | $2.206$ | $2.134$ | $2.080$ | $2.038$ | $2.005$ | $1.991$ | $1.979$ | $1.901$ |

第一个速率对应$\lvert\operatorname{tr}M\rvert < 2$为$14.5$。该公式源自@eq:sosc-kapitza-trace，因为$\kappa\alpha^2 = g/(\ell\Omega^2) = 1/\Omega^2$。它在$\Omega = 10$处给出$2.197$，在$14$处给出$2.004$，在$14.5$处给出$1.990$，在$20$处给出$1.901$。因此，在$\Omega = 10$处比实际值低约$0.008$，而在阈值附近则接近得多。
:::

::: solution exr:sosc-lean
第一个命题是 Mathlib 的一个引理。对于第二个命题，将$U_0x = \lambda T_0x$与$x$取点积。于是可得$\lambda\,(x \cdot T_0x) = x \cdot U_0x > 0$和$x \cdot T_0x > 0$，所以$\lambda > 0$。

```lean
import Mathlib.Analysis.Matrix.PosDef

open Matrix

example {n : Type*} [Fintype n] [DecidableEq n] (A : Matrix n n ℝ) (hA : A.PosDef) (i : n) :
    0 < hA.isHermitian.eigenvalues i :=
  hA.eigenvalues_pos i

example {n : Type*} [Fintype n] (T U : Matrix n n ℝ) (hT : T.PosDef) (hU : U.PosDef)
    (x : n → ℝ) (hx : x ≠ 0) (c : ℝ) (h : U *ᵥ x = c • (T *ᵥ x)) : 0 < c := by
  have h1 := hU.dotProduct_mulVec_pos hx
  have h2 := hT.dotProduct_mulVec_pos hx
  rw [h, dotProduct_smul, smul_eq_mul] at h1
  exact pos_of_mul_pos_left h1 h2.le
```
:::
