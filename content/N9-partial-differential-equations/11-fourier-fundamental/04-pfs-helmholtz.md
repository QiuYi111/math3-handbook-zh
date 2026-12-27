---
title: 拉普拉斯方程与亥姆霍兹方程
---

## 源源不断流动的热

若热量能散出，一个每单位时间供给一单位热量的热源会形成稳定温度。我们把过去所有瞬时热源的影响$K_{t-s}$累加起来。

::: proposition prop:pfs-laplace (三维或更高维中的拉普拉斯算子) {lean="none: Mathlib has no fundamental solution of the Laplacian as a distribution and no time integral of the heat kernel"}
设 $n \ge 3$。

1. 当$x \ne 0$时，热核对时间的积分就是关于@def:pgn-phi的函数$\Phi$：
$$ \int_0^\infty K_t(x) \, dt = \frac{\Gamma(\frac n2 - 1)}{4\pi^{n/2}} \, |x|^{2-n} = \frac{1}{n(n - 2)\omega_n} \, |x|^{2-n} = \Phi(x) . $$ {#eq:pfs-laplace}
2. 在$\mathbb{R}^n$上，按分布意义有$-\Delta\Phi = \delta$。
:::

第一部分：令$s = \frac{|x|^2}{4t}$。则$dt = -\frac{|x|^2}{4s^2} \, ds$，于是$\int_0^\infty K_t(x) \, dt = \frac{|x|^{2-n}}{4\pi^{n/2}} \int_0^\infty s^{n/2 - 2} e^{-s} \, ds$。最后一个积分是$\Gamma(\frac n2 - 1)$，它恰在$n > 2$时于$s = 0$处收敛。该常数的第二种形式由$n\omega_n = 2\pi^{n/2}/\Gamma(\frac n2)$和$\Gamma(\frac n2) = (\frac n2 - 1)\Gamma(\frac n2 - 1)$推出。第二部分：注意$-\Delta K_t = -\partial_t K_t$。所以$t$上的积分等于在$t = 0$处的值$\delta$减去在$\infty$处的值$0$。@exr:pfs-laplace-proof使这一步严格成立。N8 的第一部分对应$n = 3$（@eq:fpde-heat-newton），第二部分见@thm:pgn-newtonian。@fig:pfs-laplace展示了势是如何累积起来的。

::: figure fig:pfs-laplace {fig=n9-pfs-laplace width=0.8}
图中给出$\int_0^T K_t(x) \, dt$在$\mathbb{R}^3$上对$r = |x|$积分到$T = \frac1{16}, \frac14, 1, 4$的结果，以及其极限$\Phi = \frac{1}{4\pi r}$（粗线）。每个$T$的值标在对应曲线的下方。在$r = 1$处，极限为$\frac{1}{4\pi} = 0.0796$。积分到$T = 4$时，那里达到$0.0576$，因为热量离开得很慢。
:::

在$\mathbb{R}^2$中，核只按$\frac{1}{4\pi t}$衰减，积分发散。但差值收敛：对于$x \ne 0$和的单位向量$e$，我们得到$\int_0^\infty \big( K_t(x) - K_t(e) \big) \, dt = -\frac{1}{2\pi} \log|x| = \Phi(x)$。

## 一个频率的振动

扬声器播放一个音调。在$\mathbb{R}^3$中寻找满足$k > 0$的波方程解$U(x, t) = u(x) e^{-ikt}$。由此$U_{tt} = -k^2 U$，因此在无源处有$-\Delta u - k^2 u = 0$。

::: definition def:pfs-helmholtz (亥姆霍兹方程与辐射条件)
设$k > 0$。
$$ -\Delta u - k^2 u = f $$ {#eq:pfs-helmholtz}
在$\mathbb{R}^3$的开集上，称为波数为$k$的**亥姆霍兹方程**。设$u$在球外属于$C^1$类，且满足$r = |x|$。**索默费尔德辐射条件**是
$$ r \Big( \frac{\partial u}{\partial r}(x) - ik \, u(x) \Big) \to 0 \qquad \text{as } r \to \infty , \text{ uniformly in the direction } \frac{x}{r} . $$ {#eq:pfs-sommerfeld}
:::

::: lean def:pfs-helmholtz
:::

符号$4\pi^2|\xi|^2 - k^2$在球面上为零。相反符号的$-\Delta u + a^2 u = \delta$（其中$a > 0$）没有零点，N8 求得了唯一的缓增解$\frac{e^{-a|x|}}{4\pi|x|}$（@prop:tdis-helmholtz）。令$a = \mp ik$，得到两个候选：
$$ E_k(x) = \frac{e^{ik|x|}}{4\pi|x|} , \qquad \overline{E_k}(x) = \frac{e^{-ik|x|}}{4\pi|x|} . $$ {#eq:pfs-outgoing}
乘以因子$e^{-ikt}$后，第一项为$\frac{e^{ik(|x| - t)}}{4\pi|x|}$。它的波峰以速度$1$远离$0$（@fig:pfs-helmholtz）。第二项给出$e^{-ik(|x| + t)}$，其波峰向中心移动。扬声器向外发出波。对$E_k$，有$\partial_r E_k - ikE_k = -\frac1r E_k$，大小为$\frac{1}{r^2}$。对$\overline{E_k}$，同一表达式约为$-2ik\overline{E_k}$，大小为$\frac1r$。条件@eq:pfs-sommerfeld保留第一项，排除第二项。

::: figure fig:pfs-helmholtz {fig=n9-pfs-helmholtz width=0.95}
$k = 2\pi$的出射波，波长为$1$。(a) 在时刻$0$、$\frac18$和$\frac14$，$r \operatorname{Re} \big( E_k e^{-ikt} \big) = \frac{1}{4\pi} \cos k(r - t)$的值：波峰向外移动。(b) 对$u = E_k$和$u = \overline{E_k}$，$r|\partial_r u - iku|$的值。前者是$\frac{1}{4\pi r}$，趋于$0$。后者趋于$\frac{2k}{4\pi} = 1$。
:::

::: proposition prop:pfs-helmholtz (出射解) {lean="none: Mathlib has no fundamental solution of the Helmholtz operator and no Green identity on balls for the radiation condition"}
设 $k > 0$。

1. $-\Delta E_k - k^2 E_k = \delta$在$\mathbb{R}^3$上。
2. 设$f \in C_c^\infty(\mathbb{R}^3)$。则$u = E_k * f$在$\mathbb{R}^3$上满足亥姆霍兹方程@eq:pfs-helmholtz，并满足索默费尔德条件@eq:pfs-sommerfeld。
3. $u$是在$\mathbb{R}^3$上属于$C^2$类、且解@eq:pfs-helmholtz并满足@eq:pfs-sommerfeld的唯一函数。只需假设当$R \to \infty$时$\int_{|x| = R} |\partial_r u - iku|^2 \, dS \to 0$即可。
:::

::: proof
*第一部分。* 我们用波核。设$\varphi \in C_c^\infty(\mathbb{R}^3)$在$|x| \ge R$上取$0$，设$\chi \in C_c^\infty(\mathbb{R})$在$[-1, R + 1]$上取$1$。用$\varphi(x) e^{ikt} \chi(t)$检验$\Box W = \delta$。在$W$的支集上，有$|x| = t$。在$\varphi(x) \ne 0$处，时间位于$[0, R]$内，此时$\chi = 1$。所以
$$ \varphi(0) = \int_0^\infty \frac{1}{4\pi t} \int_{|x| = t} \big( -k^2\varphi - \Delta\varphi \big) e^{ikt} \, dS \, dt = \int_{\mathbb{R}^3} \frac{e^{ik|x|}}{4\pi|x|} \big( -\Delta\varphi - k^2\varphi \big) \, dx . $$

*第二部分。* 方程为@prop:lcvx-solve。在$B(0, \rho)$外设$f = 0$，并设$|x| \ge 2\rho$、$|y| \le \rho$、$z = x - y$。利用单位向量$x' = \frac{x}{|x|}$和$z' = \frac{z}{|z|}$，我们得到
$$ (\partial_r - ik) E_k(x - y) = E_k(z) \Big( ik \, (x' \cdot z' - 1) - \frac{x' \cdot z'}{|z|} \Big) . $$
这里$|z| \ge \frac{|x|}{2}$。又有$|x' - z'| \le \frac{2|y|}{|x|}$和$1 - x' \cdot z' = \frac12|x' - z'|^2 \le \frac{2\rho^2}{|x|^2}$。所以该表达式不超过$\frac{C}{|x|^2}$，其中$C$只依赖于$k$和$\rho$。我们乘$f(y)$后积分，导数就可以移到积分号下。

*第三部分。* 设$w$为两个解之差，于是在$\mathbb{R}^3$上有$\Delta w = -k^2 w$。由@eq:pfs-sommerfeld或较弱的假设$J(R) = \int_{|x| = R} |\partial_r w - ikw|^2 \, dS \to 0$可得。

对$B(0, R)$上的场$\bar w \nabla w$应用散度定理，给出
$$ \int_{|x| = R} \bar w \, \partial_r w \, dS = \int_{B(0, R)} \big( |\nabla w|^2 - k^2|w|^2 \big) \, dx . $$
这是实数。由$|a - ikb|^2 = |a|^2 + k^2|b|^2 - 2k \operatorname{Im}(a\bar b)$，得到$J(R) = \int_{|x| = R} (|\partial_r w|^2 + k^2|w|^2) \, dS$。所以$I(R) = \int_{|x| = R} |w|^2 \, dS$不超过$J(R)/k^2$，且趋于$0$。

固定 $x_0$，令 $M(r)$为 $w$在球面 $\partial B(x_0, r)$上的平均值，满足 $M(0) = w(x_0)$。由 @lem:plp-mean-derivative得 $4\pi r^2 M'(r) = \int_{B(x_0, r)} \Delta w \, dx = -k^2 \int_0^r 4\pi s^2 M(s) \, ds$。因此 $(r^2 M')' = -k^2 r^2 M$，即 $(rM)'' = -k^2 (rM)$对 $r > 0$成立。当 $r \to 0$时，有 $rM \to 0$和 $(rM)' \to w(x_0)$。故得 $rM(r) = w(x_0) \frac{\sin kr}{k}$。由柯西-施瓦茨不等式得 $4\pi r^2|M(r)|^2 \le \int_{\partial B(x_0, r)} |w|^2 \, dS$。我们在 $R \le r \le R + \frac\pi k$上积分，其中 $\int \sin^2 kr \, dr = \frac{\pi}{2k}$。
$$ \frac{4\pi}{k^2} \cdot \frac{\pi}{2k} \, |w(x_0)|^2 \le \int_{R \le |x - x_0| \le R + \pi/k} |w|^2 \, dx \le \int_{R - |x_0|}^{R + \pi/k + |x_0|} I(r) \, dr . $$
最后一个区间长度固定且 $I(r) \to 0$。设 $R \to \infty$。因此 $w(x_0) = 0$。
:::

无穷远处的大小不能作出判断。函数$\frac{\sin k|x|}{|x|}$在无源时满足方程，且趋于$0$。它是入射波与出射波之和。

::: check chk:pfs-helmholtz
1. 这句话里的错误在哪里：“由@eq:pfs-laplace，$\Delta\Phi = \delta$”？
2. $\frac{\cos k|x|}{4\pi|x|}$在$\mathbb{R}^3$上满足哪个方程？它是出射的吗？
3. 第三部分对$-\Delta u = 0$（即$k = 0$）在何处失效？此时哪些$u$满足该条件？
:::
