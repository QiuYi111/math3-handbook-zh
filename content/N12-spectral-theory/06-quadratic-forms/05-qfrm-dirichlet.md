---
title: 狄利克雷拉普拉斯算子
---

设$U \subset \mathbb{R}^n$为非空开集。算子$-\Delta$在$C_c^\infty(U)$上关于$L^2(U)$与$\langle u, -\Delta u \rangle = \int_U |\nabla u|^2 \ge 0$对称，因此具有弗里德里希扩展。

::: definition def:qfrm-dirichlet-laplacian (狄利克雷拉普拉斯算子)
**狄利克雷拉普拉斯算子** $-\Delta_U$ 的一个开集 $U \subset \mathbb{R}^n$ 是 $-\Delta$ 在 $C_c^\infty(U)$ 上的弗里德里希斯扩张。其形式域记为 $Q_U$，其闭形式为 $q_U$。
:::

对于$U = \mathbb{R}^n$，$-\Delta$在$C_c^\infty(\mathbb{R}^n)$上本质上是自伴的，其闭包为$-\Delta$在$H^2(\mathbb{R}^n)$上（@prop:sadj-laplacian），因此由@prop:sadj-maximal可知，$-\Delta_{\mathbb{R}^n}$正是这个闭包，其乘子为$4\pi^2 |\xi|^2$（@prop:spub-laplacian）。@thm:qfrm-representation的第3部分给出$Q_{\mathbb{R}^n} = H^1(\mathbb{R}^n)$，具有$q(u) = \int 4\pi^2 |\xi|^2 |\hat u|^2 \, d\xi = \int |\nabla u|^2$。

对于一般的 $U$，将其每个 $u \in C_c^\infty(U)$ 延拓为 $0$；其形式范数为 $-\Delta_{\mathbb{R}^n}$。因此，$Q_U$ 是 $C_c^\infty(U)$ 在 $H^1(\mathbb{R}^n)$（@def:tdis-sobolev）中的闭包，且在 $q_U(u) = \int |\nabla u|^2$ 上继续定义。其元素在 $U$ 之外几乎处处为零，因为它们是那些在 $L^2$ 中极限为零的函数的极限，因此将其限制在 $U$ 上，可将 $Q_U$ 识别为 $L^2(U)$ 的一个子空间；我们可以在两个图像之间自由转换。根据 @thm:qfrm-friedrichs 的第 3 部分，当 $S^*$ 是作用在 $v \in L^2(U)$ 上的算子 $-\Delta$，其分布意义下的拉普拉斯算子属于 $L^2(U)$ 时，
$$ D(-\Delta_U) = \{ v \in Q_U : \Delta v \in L^2(U) \} , \qquad -\Delta_U v = -\Delta v . $$ {#eq:qfrm-dirichlet-domain}
所以“$u = 0$在边界上”意味着$u$是$U$中紧支集函数的能量极限，不要求边界光滑。在L形区域上，该区域包含@sec:qfrm-opening的$v$（@chk:qfrm-dirichlet）。

## 有界集合

::: lemma lem:qfrm-compact-embedding (紧嵌入)
设$U$有界。则从$Q_U$（赋予形式范数）到$L^2(U)$的包含映射是紧的。
:::

::: proof
我们用$p = 2$对$Q_U$中单位球$\mathcal{F}$上的函数$\mathbb{R}^n$来验证@thm:lsp-kolmogorov-riesz。它在$L^2$中有界，并在此有界集$U$之外为零。对于平移，$\tau_h u - u$的变换是$(e^{-2\pi i h \cdot \xi} - 1) \hat u$，且$|e^{-2\pi i h \cdot \xi} - 1| \le 2\pi |h| |\xi|$，因此由帕兰切尔定理
$$ \lVert \tau_h u - u \rVert^2 \le 4\pi^2 |h|^2 \int |\xi|^2 |\hat u|^2 \, d\xi = |h|^2 \int |\nabla u|^2 \le |h|^2 . $$
所以$\mathcal{F}$在$L^2(\mathbb{R}^n)$中全有界，从而在$L^2(U)$中全有界。
:::

::: theorem thm:qfrm-dirichlet-compact (有界集合的特征函数)
设$U$有界。则$-\Delta_U$具有紧预解式。在$L^2(U)$中存在完备标准正交序列$(e_k)$，满足$-\Delta_U e_k = \lambda_k e_k$和$0 < \lambda_1 \le \lambda_2 \le \cdots \to \infty$，且
$$ \lambda_1 = \min \Big\{ \int |\nabla u|^2 : u \in Q_U , \ \lVert u \rVert = 1 \Big\} , $$
在$u = e_1$处取得。若$U$位于两个相距$a$的平行超平面之间，则$\lambda_1 \ge \pi^2 / a^2$。
:::

::: proof
预解式$G = (1 - \Delta_U)^{-1}$就是@thm:qfrm-representation的证明中的$G$，满足$\lVert G f \rVert_q \le \lVert f \rVert$，因此由@lem:qfrm-compact-embedding可知它是紧的。@thm:spub-compact-resolvent给出了特征向量，@thm:qfrm-representation的第1部分给出了$\lambda_1$的公式，其中$q_U(e_1) = \langle e_1, -\Delta_U e_1 \rangle = \lambda_1$。

将$U$移入$\{ 0 < x_1 < a \}$。对于$u \in C_c^\infty(U)$和固定的$x' = (x_2, \ldots, x_n)$，@ex:qfrm-friedrichs-interval经缩放后得到$\int_0^a |\partial_1 u|^2 \, dx_1 \ge \frac{\pi^2}{a^2} \int_0^a |u|^2 \, dx_1$。对$x'$积分，在形式核$C_c^\infty(U)$上得到$q_U(u) \ge \frac{\pi^2}{a^2} \lVert u \rVert^2$，因此$\lambda_1 \ge \pi^2 / a^2$。有界$U$位于两个这样的超平面之间，所以$\lambda_1 > 0$。
:::

::: proposition prop:qfrm-domain-inclusion (区域单调性)
设$U \subset V$为开集。用$0$延拓将$Q_U$映射到$Q_V$，且$q_V(u) = q_U(u)$，并有$\inf \sigma(-\Delta_V) \le \inf \sigma(-\Delta_U)$。
:::

证明见@exr:qfrm-domain-inclusion。第九章用极小-极大原理将不等式推广到每个特征值。

::: example ex:qfrm-box (一个盒子)
设$R = (0, a_1) \times \cdots \times (0, a_n)$，并对满足$k_j \ge 1$的$k = (k_1, \ldots, k_n)$，
$$ e_k(x) = \prod_{j=1}^n \sqrt{2 / a_j} \, \sin(k_j \pi x_j / a_j) , \qquad \lambda_k = \pi^2 \sum_{j=1}^n \frac{k_j^2}{a_j^2} . $$
每个因子都是函数$\varphi_{j, m} \in C_c^\infty(0, a_j)$（@ex:qfrm-friedrichs-interval）的$H^1$极限，乘积$\prod_j \varphi_{j, m}(x_j) \in C_c^\infty(R)$在$H^1$中收敛到$e_k$。所以$e_k \in Q_R$，并由@eq:qfrm-dirichlet-domain得$e_k \in D(-\Delta_R)$。$e_k$是完备的。若对所有$k$都有$f \perp e_k$，则由Fubini定理，$x_1 \mapsto \int f(x_1, x') \prod_{j \ge 2} \sin(k_j \pi x_j / a_j) \, dx'$与每个$\sin(k_1 \pi x_1 / a_1)$正交。所以由正弦级数的完备性（@ex:spub-dirichlet-interval，缩放到$(0, a_1)$），它为零；对$n$归纳得$f = 0$。对单位正方形，特征值为$\pi^2 (j^2 + k^2)$（@fig:qfrm-dirichlet-square）。
:::

::: figure fig:qfrm-dirichlet-square {fig=n12-qfrm-dirichlet-square width=0.95}
单位正方形的前六个狄利克雷特征函数$\sin j\pi x \sin k\pi y$，对应$(j, k) = (1, 1), (1, 2), (2, 1), (2, 2), (1, 3), (3, 1)$，每个正方形下方标注特征值$\pi^2 (j^2 + k^2)$，两色表示符号，节点线以黑色显示。
:::

::: example ex:qfrm-disk (这个圆盘，名为)
对单位圆盘，分离变量法给出特征函数$J_m(j_{m,k} r) \cos m\theta$和$J_m(j_{m,k} r) \sin m\theta$，其中$j_{m,k}$是贝塞尔函数$J_m$的第$k$个正零点，特征值为$j_{m,k}^2$；我们不证明这一点。第一个是$j_{0,1}^2 \approx 5.7832$，低于同面积正方形的值$2\pi$。由Faber–Krahn不等式，圆盘在同面积的所有区域中具有最小的第一特征值。
:::

::: example ex:qfrm-punctured (空间去掉一个点)
设$U = \mathbb{R}^n \setminus \{0\}$，其中$n \ge 2$，所以$L^2(U) = L^2(\mathbb{R}^n)$。选取$\eta_\varepsilon \in C_c^\infty(\mathbb{R}^n)$，满足$0 \le \eta_\varepsilon \le 1$，在$0$附近$\eta_\varepsilon = 1$，支集在半径为$\varepsilon$的球内，且$\int |\nabla \eta_\varepsilon|^2 \to 0$。对$n \ge 3$，固定光滑的$\eta$，支集在单位球内，满足$0 \le \eta \le 1$，在$0$附近$\eta = 1$，并取$\eta_\varepsilon(x) = \eta(x / \varepsilon)$，其中$\int |\nabla \eta_\varepsilon|^2 = \varepsilon^{n-2} \int |\nabla \eta|^2$。对$n = 2$，取$\eta_\varepsilon(x) = \psi(\log |x| / \log \varepsilon)$，其中$\varepsilon < 1$，这里$\psi$光滑，在$(-\infty, 1]$上$0$，在$[2, \infty)$上$1$。则当$|x| \le \varepsilon^2$时$\eta_\varepsilon = 1$，$|\nabla \eta_\varepsilon| \le \lVert \psi' \rVert_\infty / (|x| \log(1/\varepsilon))$，且
$$ \int |\nabla \eta_\varepsilon|^2 \le \frac{\lVert \psi' \rVert_\infty^2}{\log^2 (1/\varepsilon)} \int_{\varepsilon^2 < |x| < \varepsilon} \frac{dx}{|x|^2} = \frac{2\pi \lVert \psi' \rVert_\infty^2}{\log (1/\varepsilon)} \to 0 . $$
对$\varphi \in C_c^\infty(\mathbb{R}^n)$，函数$(1 - \eta_\varepsilon) \varphi$属于$C_c^\infty(U)$，且$\eta_\varepsilon \varphi \to 0$在$H^1$中，因为$\lVert \nabla(\eta_\varepsilon \varphi) \rVert \le \lVert \nabla \varphi \rVert_\infty \lVert \eta_\varepsilon \rVert + \lVert \varphi \rVert_\infty \lVert \nabla \eta_\varepsilon \rVert$。所以$Q_U$包含形式核$C_c^\infty(\mathbb{R}^n)$，$Q_U = H^1(\mathbb{R}^n)$，并由@thm:qfrm-representation得$-\Delta_U = -\Delta_{\mathbb{R}^n}$：膜感觉不到一个点。对$n = 1$，这不成立：$u(0)$在$H^1(\mathbb{R})$上连续（@ex:qfrm-point-form），所以$Q_U$属于$\{ u \in H^1(\mathbb{R}) : u(0) = 0 \}$。它就是整个这个集合，因为由@exr:qfrm-half-line-friedrichs，这样的$u$在每条半直线上的限制是该半直线上测试函数的$H^1$极限。所以$-\Delta_U$是第四章的半直线算子$A_D^{+}$的两个副本之和。
:::

Neumann条件需要更大的形式定义域。设$H^1(R)$为所有$u \in L^2(R)$的集合，其分布导数$\partial_j u$属于$L^2(R)$。

::: proposition prop:qfrm-neumann-box (盒子的诺伊曼拉普拉斯算子)
设$R$为@ex:qfrm-box的盒子，且对$k_j \ge 0$，$c_k(x) = \prod_j \nu_j \cos(k_j \pi x_j / a_j)$，其中当$k_j = 0$时$\nu_j = a_j^{-1/2}$，当$k_j \ge 1$时$\nu_j = (2/a_j)^{1/2}$，且$\mu_k = \pi^2 \sum_j k_j^2 / a_j^2$。

1. $c_k$构成$L^2(R)$中的一个完备正交序列。
2. $u \in L^2(R)$属于$H^1(R)$当且仅当$\sum_k \mu_k |\langle c_k, u \rangle|^2 < \infty$，此时$\int_R |\nabla u|^2 = \sum_k \mu_k |\langle c_k, u \rangle|^2$。
3. $H^1(R)$上的形式$\int_R |\nabla u|^2$是闭的。它的算子，即诺伊曼拉普拉斯算子$-\Delta_R^N$，具有特征向量$c_k$和特征值$\mu_k$，下界为$0$，并具有紧预解式。
:::

证明见@exr:qfrm-neumann-box。该形式没有边界条件，但$D(-\Delta_R^N)$在面上满足$\partial_\nu u = 0$，这是一个自然条件。

为了截去实函数的小值，对$\varepsilon > 0$，我们使用
$$ G_\varepsilon(s) = \operatorname{sign}(s) \, g_\varepsilon(|s|) , \qquad g_\varepsilon(r) = \begin{cases} 0 , & r \le \varepsilon , \\ (r - \varepsilon)^2 / (2\varepsilon) , & \varepsilon \le r \le 2\varepsilon , \\ r - \frac32 \varepsilon , & r \ge 2\varepsilon . \end{cases} $$ {#eq:qfrm-cutoff}
则$G_\varepsilon$是$C^1$，且$0 \le G_\varepsilon' \le 1$，在$[-\varepsilon, \varepsilon]$上$G_\varepsilon = 0$，并满足$|G_\varepsilon(s) - s| \le 2\varepsilon$。

::: check chk:qfrm-dirichlet
1. 在L形区域上取$v = \chi w$如@sec:qfrm-opening所示。证明$v \in Q_U$：函数$\chi G_\varepsilon(w)$，其中$G_\varepsilon$为@eq:qfrm-cutoff，是$C^1$的紧支集函数，支集在$U$中，且它们的梯度在$L^2$中收敛。
2. 证明L形区域的$\lambda_1$位于$\pi^2 / 2$和$5\pi^2 / 4$之间，用@prop:qfrm-domain-inclusion以及其中的矩形$(-1, 1) \times (0, 1)$和外包的正方形$(-1, 1)^2$。
:::
