---
title: 氢原子
---

质量为$m$、电荷为$-e$的电子，在固定质子的场中，其能量算符为$-\frac{\hbar^2}{2m} \Delta - \frac{e^2}{|x|}$。我们选用单位制，使$\frac{\hbar^2}{2m} = 1$和$e^2 = 1$成立，并研究
$$ H = -\Delta - \frac{1}{|x|} \qquad \text{on } H^2(\mathbb{R}^3) . $$ {#eq:schr-hydrogen}
由 @ex:krel-hydrogen 和 @thm:krel-kato 知，$H$ 自伴，且 $C_c^\infty(\mathbb{R}^3)$ 是算子核的定义域。薛定谔算子的本征值若低于其本质谱，则对应的本征向量称为**束缚态**。如果谱的下确界是某个本征值，则对应本征向量称为**基态**，该本征值称为基态能量。

设 $\chi \in C^\infty(\mathbb{R})$ 在 $(-\infty, 1]$ 上取 $0$，在 $[2, \infty)$ 上取 $1$，并令 $\chi_\varepsilon(x) = \chi(|x|/\varepsilon)$ 在 $\mathbb{R}^3$ 上成立。则 $|\nabla \chi_\varepsilon| \le C/\varepsilon$ 和 $|\Delta \chi_\varepsilon| \le C/\varepsilon^2$ 都支撑在壳层 $\varepsilon \le |x| \le 2\varepsilon$ 中，该壳层体积为 $28\pi\varepsilon^3/3$。

::: proposition prop:schr-ground-state (氢原子的基态)
函数$\psi_0(x) = e^{-|x|/2}$属于$H^2(\mathbb{R}^3)$和$H \psi_0 = -\frac14 \psi_0$。对每一个$f \in H^2(\mathbb{R}^3)$，都有$\langle f, H f \rangle \ge -\frac14 \lVert f \rVert^2$。因此$-\frac14$是$H$谱的下界。
:::

::: proof
*特征向量。* 我们对@thm:schr-hydrogen证明更强的结论。设$f \in C^2(\mathbb{R}^3 \setminus \{0\})$，其中$f$和$\nabla f$在$0 < |x| < 1$上有界，且$f$和$g = -\Delta f - f/|x|$在$\mathbb{R}^3 \setminus \{0\}$上的取值属于$L^2(\mathbb{R}^3)$。我们证明$f \in H^2(\mathbb{R}^3)$和$H f = g$。设$\varphi \in C_c^\infty(\mathbb{R}^3)$。函数$\chi_\varepsilon f$在$\mathbb{R}^3$上属于$C^2$，因此两次分部积分得
$$ \int \chi_\varepsilon f \, \Delta \bar\varphi \, dx = \int \big( \chi_\varepsilon \Delta f + 2 \nabla \chi_\varepsilon \cdot \nabla f + f \Delta \chi_\varepsilon \big) \bar\varphi \, dx . $$
最后两项是$O(\varepsilon^{-1} \varepsilon^3)$和$O(\varepsilon^{-2} \varepsilon^3)$。由于$\Delta f = -g - f/|x|$成立，且$1/|x|$在$0$附近可积，由控制收敛定理（@thm:mct-dominated）可得，当$\varepsilon \to 0$时，$\langle H \varphi, f \rangle = \langle \varphi, g \rangle$。由于$C_c^\infty(\mathbb{R}^3)$是核心，$H$限制在其上的伴随算子是$H^* = H$，因此$f \in H^2(\mathbb{R}^3)$和$H f = g$。对$\psi_0$，@chk:schr-radial给出$g = -\frac14 \psi_0$，并且$|\nabla \psi_0| = \frac12 \psi_0$。

*界的估计。* 不等式两边在$H$的图范数下都连续，所以只需取$f \in C_c^\infty(\mathbb{R}^3)$。写$f = \psi_0 g$，其中$g = e^{|x|/2} f$是紧支撑的 Lipschitz 函数。由$\nabla \psi_0 = -\frac12 \psi_0 \, x/|x|$，
$$ |\nabla f|^2 = e^{-r} \Big( |\nabla g|^2 - \frac{x}{2r} \cdot \nabla |g|^2 + \frac{|g|^2}{4} \Big) . $$
设$F = e^{-r} x/r$，以$\operatorname{div} F = e^{-r} (2/r - 1)$表示$x \ne 0$。对$\chi_\varepsilon F \cdot \nabla |g|^2$分部积分，伴随误差$O(\varepsilon^2)$来自$\nabla \chi_\varepsilon$，得$-\frac12 \int F \cdot \nabla |g|^2 \, dx = \frac12 \int e^{-r} (2/r - 1) |g|^2 \, dx$。所以
$$ \langle f, H f \rangle = \int |\nabla f|^2 \, dx - \int \frac{|f|^2}{r} \, dx = \int e^{-r} |\nabla g|^2 \, dx - \frac14 \lVert f \rVert^2 \ge -\frac14 \lVert f \rVert^2 . $$
:::

设$Y_{\ell m}$为$\mathcal{H}_\ell$的正交归一基，如@prop:schr-radial-reduction所示。

::: theorem thm:schr-hydrogen (氢的光谱)
算子$H = -\Delta - 1/|x|$在$H^2(\mathbb{R}^3)$上的本质谱为$[0, \infty)$，且
$$ \sigma(H) = \Big\{ -\frac{1}{4n^2} : n = 1, 2, 3, \ldots \Big\} \cup [0, \infty) . $$ {#eq:schr-hydrogen-spectrum}
每一个$-1/(4n^2)$都是重数为$n^2$的特征值，对应的特征向量为$\psi_{n\ell m} = r^{-1} u_{n\ell}(r) Y_{\ell m}(\omega)$，其中$0 \le \ell \le n - 1$、$-\ell \le m \le \ell$。这里$u_{n\ell}(r) = r^{\ell + 1} e^{-r/(2n)} v_{n\ell}(r)$，且$v_{n\ell} = \sum_k c_k r^k$是次数为$n - \ell - 1$的多项式，满足$c_0 = 1$和
$$ c_{k+1} = \frac{2\kappa (k + \ell + 1) - 1}{(k + 1)(k + 2\ell + 2)} \, c_k , \qquad \kappa = \frac{1}{2n} . $$ {#eq:schr-series}
:::

集合@eq:schr-hydrogen-spectrum是氢原子的**谱**。

::: proof
*思路。* 特征向量的径向系数@eq:schr-radial-coefficient满足$\tau_\ell u = \lambda u$，并在$0$处为零。我们用幂级数求解；要得到$L^2$解，级数必须终止，它恰好在$\lambda = -1/(4n^2)$时终止。

*第0步。* 由@ex:essp-hydrogen（它适用于@thm:essp-schrodinger），有$\sigma_{ess}(H) = [0, \infty)$，且$\sigma(H) \cap (-\infty, 0)$由有限重数的特征值组成。

*第1步。* 设$H\psi = \lambda \psi$，其中$\psi \ne 0$、$\lambda = -\kappa^2 < 0$。由@lem:krel-sobolev-infinity，$\psi$有界且连续。对$Y \in \mathcal{H}_\ell$，设$u(r) = r \int_{S^2} \overline{Y(\omega)} \psi(r\omega) \, d\sigma(\omega)$。则$u$连续，$|u(r)| \le C r$，且由@prop:schr-radial-reduction得$u \in L^2(0, \infty)$。对实数$w \in C_c^\infty(0, \infty)$，$\varphi = r^{-1} w(r) Y(\omega)$属于$C_c^\infty(\mathbb{R}^3)$，且由@eq:schr-radial（取$v(r) = -1/r$）得$H\varphi = r^{-1} (\tau_\ell w) Y$。极坐标把$\langle H\varphi, \psi \rangle = \lambda \langle \varphi, \psi \rangle$化为
$$ \int_0^\infty (\tau_\ell w) \, u \, dr = \lambda \int_0^\infty w u \, dr . $$
所以在$(0, \infty)$上作为分布有$u'' = q u$，其中$q(r) = \ell(\ell + 1)/r^2 - 1/r + \kappa^2$。函数$F(r) = \int_1^r (r - s) q(s) u(s) \, ds$属于$C^2$，且$F'' = q u$，所以$(u - F)'' = 0$，而$u - F$是仿射函数（可做光滑化）。因此$u$是$u'' = q u$的一个$C^2$解。

*第2步。* 令$u = r^{\ell + 1} e^{-\kappa r} v$。则$u'' = q u$变为
$$ r v'' + 2(\ell + 1 - \kappa r) v' + \big( 1 - 2\kappa(\ell + 1) \big) v = 0 . $$
幂级数$v = \sum c_k r^k$是解，当且仅当系数满足@eq:schr-series。由于$c_{k+1}/c_k \to 0$，且$c_0 = 1$，该级数对所有$r$收敛，并给出一个解$u_0 = r^{\ell + 1} e^{-\kappa r} v_0$，当$r \to 0$时满足$u_0(r)/r^{\ell + 1} \to 1$。Wronskian$W = u_0 u' - u_0' u$为常数。在满足$u_0 > 0$的区间$(0, r_1]$上，$(u/u_0)' = W/u_0^2$，所以
$$ u(r) = u_0(r) \Big( \frac{u(r_1)}{u_0(r_1)} - W \int_r^{r_1} \frac{ds}{u_0(s)^2} \Big) . $$
当$r \to 0$时，积分约为$r^{-2\ell - 1}/(2\ell + 1)$，而含$W$的项约为$-W r^{-\ell}/(2\ell + 1)$。除非$W = 0$，否则它不是$O(r)$。所以在$(0, r_1]$上$u = C u_0$，并由@thm:cmap-picard-lindelof中的唯一性，在$(0, \infty)$上也成立。

*第3步。* 假设级数不终止，即没有$c_k$为$0$。对$k \ge K$，当$K$足够大时，@eq:schr-series中的因子至少为$\frac{3\kappa/2}{k + 1}$，所以当$k \ge K$时$c_k$同号，且当$c' > 0$时$|c_k| \ge c' (3\kappa/2)^k / k!$。于是对某个多项式$p$有$|v_0(r)| \ge c' e^{3\kappa r/2} - p(r)$，且对大的$r$有$|u_0(r)| \ge e^{\kappa r/2}$。因此$u_0 \notin L^2$且$C = 0$。级数终止当且仅当对某个$k$有$c_{k+1} = 0 \ne c_k$，即$2\kappa(k + \ell + 1) = 1$，或$\lambda = -1/(4n^2)$且$n = k + \ell + 1 \ge \ell + 1$。于是$v_0 = v_{n\ell}$且$u_0 = u_{n\ell}$。

*第4步。* 若对所有$n$有$\lambda \ne -1/(4n^2)$，则$\psi$的所有系数都为零，所以$\psi = 0$。若$\lambda = -1/(4n^2)$，则$\psi$沿$Y_{\ell m}$的系数，在$\ell \ge n$时为$0$，在$\ell < n$时是$C_{\ell m} u_{n\ell}$的倍数。所以映射$\psi \mapsto (C_{\ell m})$→$\mathbb{C}^N$是单射，且$N = \sum_{\ell < n} (2\ell + 1) = n^2$。反之，写$Y_{\ell m} = p|_{S^2}$，其中$p \in h_\ell$。则$\psi_{n\ell m} = e^{-r/(2n)} v_{n\ell}(r) p(x)$在$0$以外光滑，在$0$附近连同梯度有界，与其导数一起指数衰减，并由@eq:schr-radial在$0$以外满足$-\Delta f - f/|x| = \lambda f$。由@prop:schr-ground-state的证明，$H \psi_{n\ell m} = \lambda \psi_{n\ell m}$。$n^2$个函数$\psi_{n\ell m}$由@prop:schr-radial-reduction正交，所以重数为$n^2$。
:::

能量$-1/(4n^2)$不依赖于$\ell < n$。旋转不变性解释了因子$2\ell + 1$，但解释不了这一点；@exr:schr-pauli1926揭示了其背后更大的对称性。特征值在$0$处聚集，总重数无穷，正如@thm:mmax-coulomb-infinite所预测。在$[0, \infty)$中没有特征值（@cor:schr-no-positive）。

::: example ex:schr-hydrogen-states (氢的基态)
对于$n = 1$，唯一的$\ell$是$0$，且$v_{10} = 1$。由于$\int_0^\infty r^2 e^{-r} \, dr = 2$，归一化的径向函数是$u_{10} = r e^{-r/2}/\sqrt 2$，并结合$Y_{00} = (4\pi)^{-1/2}$，基态为$\psi_{100} = (8\pi)^{-1/2} e^{-r/2}$。$r$的概率密度是$\frac12 r^2 e^{-r}$，在$r = 2$处最大，即这些单位下的玻尔半径。平均半径是
$$ \langle r \rangle = \frac12 \int_0^\infty r^3 e^{-r} \, dr = 3 , \qquad \Big\langle \frac1r \Big\rangle = \frac12 \int_0^\infty r e^{-r} \, dr = \frac12 . $$
对于$n = 2$和$\ell = 1$，@eq:schr-series给出$v_{21} = 1$和$u_{21} = r^2 e^{-r/4}$，其中$\int_0^\infty r^4 e^{-r/2} \, dr = 768$。取$p = x_3$，特征向量为$x_3 e^{-|x|/4}$。对于$n = 2$和$\ell = 0$，有$c_1 = -\frac14$和$v_{20} = 1 - r/4$，在$r = 4$处有一个节点（@fig:schr-hydrogen）。
:::

::: figure fig:schr-hydrogen {fig=n12-schr-hydrogen width=0.95}
氢原子的归一化径向函数$u_{n\ell}$随$r$变化的情况。（a）$n = 1, \ell = 0$和$n = 2, \ell = 0, 1$。（b）$n = 3$、$\ell = 0, 1, 2$。每个$u_{n\ell}$在$(0, \infty)$中有$n - \ell - 1$个零点，函数的分布呈$n^2$状。
:::

对于电荷为$Z > 0$的原子核，设$e^\theta = Z$，其中@prop:ston-dilation。由于$U(\theta)$把$-\Delta$按$Z^{-2}$缩放、把$|x|^{-1}$按$Z^{-1}$缩放，
$$ -\Delta - \frac{Z}{|x|} = Z^2 \, U(\theta) H U(\theta)^{-1} . $$
它的特征值为$-Z^2/(4n^2)$，重数为$n^2$，对应的特征向量为$\psi_{n\ell m}(Zx)$；基态是$e^{-Z|x|/2}$。

::: check chk:schr-hydrogen
1. 为什么$H$没有属于$r^{-1} u(r) Y(\omega)$（其中$Y \in \mathcal{H}_2$）且特征值为$-\frac1{16}$的特征向量？
2. $-\Delta - 3/|x|$的基态能量是多少？其基态的平均半径是多少？
:::
