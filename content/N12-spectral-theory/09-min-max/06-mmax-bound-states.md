---
title: 计算束缚态的数量
---

对于满足$\sigma_{ess}(H) = [0, \infty)$的薛定谔算子$H = -\Delta + V$，负特征值就是束缚态，$N(0, H)$统计它们的个数。由 Glazman 引理，只要该形式在某个$N$维子空间上为负，就有$N(0, H) \ge N$。库仑势有无穷多个束缚态；一维的弱势阱有一个束缚态；三维中低于$c/|x|^2$的弱势没有束缚态。

::: theorem thm:mmax-coulomb-infinite (氢原子有无穷多个束缚态)
算子$H = -\Delta - 1/|x|$在$H^2(\mathbb{R}^3)$上有无穷多个负特征值，且这些特征值聚于$0$。
:::

::: proof
固定一个实函数$\varphi \in C_c^\infty(\mathbb{R}^3)$，其支集在$\{ 1 < |x| < 2 \}$内，且$\lVert \varphi \rVert = 1$；设$a = \lVert \nabla \varphi \rVert^2$和$b = \int \varphi^2 / |x| \, dx > 0$。对$R > 0$，设$\varphi_R(x) = R^{-3/2} \varphi(x / R)$。则$\lVert \varphi_R \rVert = 1$成立，$\varphi_R$的支集位于$\{ R < |x| < 2R \}$内，变量替换$x = R y$给出
$$ \langle \varphi_R, H \varphi_R \rangle = \frac{a}{R^2} - \frac{b}{R} \le -\frac{b}{2R} \qquad \text{for } R \ge \frac{2a}{b} . $$
设 $R_0 = 2a/b$ 和 $R_k = 2^k R_0$。$\varphi_{R_0}, \varphi_{R_1}, \ldots$ 的支撑集互不相交，且 $H \varphi_{R_k}$ 在 $\varphi_{R_k}$ 的支撑集外为零，因为 $H$ 由导数和乘法作用。因此对于 $u = \sum_{k < N} c_k \varphi_{R_k}$，
$$ \langle u, H u \rangle = \sum_{k < N} |c_k|^2 \langle \varphi_{R_k}, H \varphi_{R_k} \rangle \le -\frac{b}{2 R_{N-1}} \lVert u \rVert^2 . $$
$\varphi_{R_0}, \ldots, \varphi_{R_{N-1}}$张成的空间包含于$D(H) \subset Q(H)$，维数为$N$，所以由@lem:mmax-glazman，对每个$N$都有$N(0, H) \ge N$。由@ex:essp-hydrogen和@thm:essp-schrodinger，$\sigma_{ess}(H) = [0, \infty)$，且$0$以下的谱由有限重数的特征值组成，这些特征值只能聚于$0$。由于$\operatorname{ran} E((-\infty, 0))$是无限维的，这样的特征值有无穷多个，并且聚于$0$。
:::

证明给出了更多信息：$N(-b/(4R_{N-1}), H) \ge N$，所以当$E \to 0$时，$N(-E, H)$至少按$\log(1/E)$增长。@ex:essp-hydrogen的真实特征值$-1/(4n^2)$（在第10章导出）的重数为$n^2$，所以其数量增长得更快，约为$E^{-3/2}$。论证成立是因为在大尺度上势能$b/R$压过动能$a/R^2$（@fig:mmax-coulomb）；衰减比$1/|x|^2$更快的势就不具备这一优势。

::: figure fig:mmax-coulomb {fig=n12-mmax-coulomb width=0.95}
(a) 试探函数$\varphi_R$在尺度$R = 1, 2, 4, 8$下的径向剖面，每个函数支集在$R < |x| < 2R$内，所以支集互不相交。 (b) $R/b$乘以能量$a/R^2 - b/R$（即$R_0/(2R) - 1$），对$R$画在对数坐标上。当$R > a/b$时它为负；在证明所用的尺度$R_k = 2^k R_0$上（用点标出），它至多为$-\frac12$。
:::

一维中任何吸引势阱都能束缚粒子，无论多弱。设$V$为实的有界函数，满足$\int (1 + |x|) |V| \, dx < \infty$和$c = -\int V \, dx > 0$，并设$H_\lambda = -\frac{d^2}{dx^2} + \lambda V$对$\lambda > 0$成立。由@thm:essp-schrodinger，$H_\lambda$在$H^2(\mathbb{R})$上自伴，且$\sigma_{ess}(H_\lambda) = [0, \infty)$。它在$H^1(\mathbb{R})$上的形式为$q_\lambda(u) = \lVert u' \rVert^2 + \lambda \int V |u|^2 \, dx$：@thm:krel-klmn的形式和$-\frac{d^2}{dx^2} \dotplus \lambda V$具有这一形式并延拓$H_\lambda$（@thm:qfrm-representation的第4部分），所以它就是$H_\lambda$。记$M_0 = \int |V| \, dx$和$M_1 = \int |x| |V| \, dx$，二者都是有限的。

::: proposition prop:mmax-weak-coupling (一维中的弱耦合)
对于每一个$\lambda > 0$，算子$H_\lambda$都有一个负特征值，且其最小特征值满足
$$ E(\lambda) = -\frac{\lambda^2}{4} \Big( \int V \, dx \Big)^2 + O(\lambda^3) \qquad \text{as } \lambda \to 0 . $$ {#eq:mmax-weak-coupling}
:::

::: proof
*上界。* 设$u(x) = e^{-\varepsilon |x|}$，其中$\varepsilon > 0$。则$\lVert u \rVert^2 = 1/\varepsilon$和$\lVert u' \rVert^2 = \varepsilon$，又因$0 \le 1 - e^{-2\varepsilon |x|} \le 2\varepsilon |x|$，有$\int V e^{-2\varepsilon |x|} \, dx = -c - \int V (1 - e^{-2\varepsilon |x|}) \, dx \le -c + 2\varepsilon M_1$。所以
$$ \frac{q_\lambda(u)}{\lVert u \rVert^2} \le \varepsilon^2 - \lambda c \varepsilon + 2 \lambda M_1 \varepsilon^2 . $$
当$\varepsilon$很小时，此为负，故$\mu_1(H_\lambda) < 0$；由@thm:mmax-min-max，它是特征值$E(\lambda) = -\kappa^2$，其中$\kappa > 0$。取$\varepsilon = \lambda c / 2$可得$E(\lambda) \le -\frac{\lambda^2 c^2}{4} + \frac{\lambda^3 c^2 M_1}{2}$。

*一个积分方程。* 设$u \in H^2(\mathbb{R})$是$E(\lambda) = -\kappa^2$的特征函数，所以$-u'' + \kappa^2 u = -\lambda V u$，其中$Vu \in L^1 \cap L^2$。由@ex:ftr-four和尺度变换，$G_\kappa(x) = e^{-\kappa |x|} / (2\kappa)$满足$\hat G_\kappa(\xi) = 1/(\kappa^2 + 4\pi^2 \xi^2)$。此方程的傅里叶变换为$(\kappa^2 + 4\pi^2 \xi^2) \hat u = -\lambda \widehat{Vu}$，所以$\hat u = -\lambda \hat G_\kappa \widehat{Vu}$，而由@thm:ftr-convolution，它是$-\lambda G_\kappa * (Vu)$的变换。两边都属于$L^2$，所以由@thm:plch-plancherel，其中$\rho = \lambda / (2\kappa)$，
$$ u(x) = -\rho \int e^{-\kappa |x - y|} V(y) u(y) \, dy $$ {#eq:mmax-integral-equation}
对几乎每个$x$成立；改变$u$在零测集上的取值后，对每个$x$成立。

*下界。* 设$m = \int |V| |u| \, dy$；它为正，否则由$Vu = 0$和$u = 0$与@eq:mmax-integral-equation矛盾。设$s = \int V u \, dy$。由@eq:mmax-integral-equation，$|u| \le \rho m$；乘以$|V|$并积分，得$m \le \rho m M_0$，所以$\kappa \le \lambda M_0 / 2$。若$\lambda M_1 \le \frac14$，上界给出$\kappa^2 \ge \frac{\lambda^2 c^2}{8}$，故$\kappa \ge \lambda c / 3$和$\rho \le 2/c$。将$e^{-\kappa |x - y|} = 1 - r(x, y)$写成$0 \le r \le \kappa (|x| + |y|)$，其中$\rho \kappa = \lambda / 2$和$\int |y| |V| |u| \, dy \le \rho m M_1$。于是
$$ | u(x) + \rho s | \le \frac{\lambda m}{2} \big( |x| + \rho M_1 \big) . $$
乘以$V$并积分，利用$\int V \, dx = -c$，然后乘以$|V|$并积分：
$$ | s - \rho c s | \le \frac{\lambda m M_1}{2} (1 + \rho M_0) , \qquad m \le \rho |s| M_0 + \frac{\lambda m M_1}{2} (1 + \rho M_0) . $$
当$\lambda$小到也使$\lambda M_1 (1 + 2 M_0 / c) \le 1$成立时，第二个不等式给出$m \le 2 \rho |s| M_0$，所以$s \ne 0$；第一个不等式给出$|1 - \rho c| \le \lambda \rho M_0 M_1 (1 + \rho M_0) \le C \lambda$，其中$C = \frac{2}{c} M_0 M_1 (1 + \frac{2 M_0}{c})$。所以$\frac{\lambda c}{2 \kappa} = 1 + O(\lambda)$，即$\kappa = \frac{\lambda c}{2} (1 + O(\lambda))$，进而$E(\lambda) = -\kappa^2 = -\frac{\lambda^2 c^2}{4} (1 + O(\lambda))$。
:::

当$\lambda$很小时，势$\lambda V$的作用如同点相互作用$-\lambda c \, \delta$，而@eq:mmax-weak-coupling是@ex:krel-delta-bound-state的束缚态$-\alpha^2/4$，其中$\alpha = -\lambda c$。该特征值是$\lambda^2$阶，而不是$\lambda$阶，因为$0$不是$H_0$的特征值，一阶微扰论不适用。@fig:mmax-weak-coupling对平方势阱比较了这两种情形。

::: figure fig:mmax-weak-coupling {fig=n12-mmax-weak-coupling width=0.95}
(a) 方势阱$V = -\mathbf{1}_{(-1, 1)}$，其中$\int V = -2$，以及$-\frac{d^2}{dx^2} + \lambda V$在$\lambda = 0.5$时的偶束缚态。 (b) 特征值$E(\lambda) = -\kappa^2$，由$k \tan k = \kappa$和$k^2 + \kappa^2 = \lambda$得到，对$\lambda \in [0, 1]$作图，并画出弱耦合值$-\lambda^2$（虚线）。
:::

三维中弱势不一定能束缚粒子。设$V$为实的且$|V(x)| \le c / |x|^2$，设$\lambda c < \frac14$。由@thm:krel-hardy在$n = 3$时的结论，对$u \in H^1(\mathbb{R}^3)$有$\lambda \int |V| |u|^2 \, dx \le 4 \lambda c \lVert \nabla u \rVert^2$。所以由@thm:krel-klmn可定义$H = -\Delta \dotplus \lambda V$，其形式域为$H^1(\mathbb{R}^3)$，且其形式满足
$$ q(u) \ge (1 - 4 \lambda c) \lVert \nabla u \rVert^2 \ge 0 . $$
由@thm:mmax-min-max，$\inf \sigma(H) = \mu_1(H) \ge 0$，故$H$没有负特征值。相比之下，一维和二维中任何吸引势阱都产生束缚态（@exr:mmax-two-dimensions）。

::: check chk:mmax-bound-states
1. 在证明@thm:mmax-coulomb-infinite时，为什么不能取支集互相重叠的试探函数$\varphi_{R_k}$，并保持同样的估计？
2. 对于$V = -\mathbf{1}_{(-1, 1)}$，@eq:mmax-weak-coupling对$E(0.01)$做出了怎样的预测？
:::
