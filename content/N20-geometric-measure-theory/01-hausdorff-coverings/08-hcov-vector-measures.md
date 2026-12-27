---
title: 向量测度及其极限
---

本节为Radon测度添加一个方向。目标是紧致性：有界的一列此类测度具有收敛的子列。第6、9和10章均从这一步开始。

## 有方向的测度

::: definition def:hcov-vector-measure (向量Radon测度)
设 $\Omega \subset \mathbb{R}^n$ 为开集。在 $\Omega$ 上取值于 $\mathbb{R}^N$ 的**向量 Radon 测度**是映射 $\nu$，它为 $\Omega$ 中每个闭包为紧集的 Borel 集 $B$ 分配一个向量 $\nu(B) \in \mathbb{R}^N$。若 $B$ 是不相交的 Borel 集 $B_1, B_2, \dots$ 的并集，则 $\nu(B) = \sum_j \nu(B_j)$。其*总变差*是函数
$$ |\nu|(B) = \sup \sum_j |\nu(B_j)| $$ {#eq:hcov-variation}
对Borel集$B \subset \Omega$。上确界取遍所有在$\Omega$中闭包为紧集、互不相交的Borel集族$B_j \subset B$。
:::

例如，若对每个紧集$K \subset \Omega$都有$\int_K |g| \, dx < \infty$，则$\nu(B) = \int_B g \, dx$是向量Radon测度。对直线上的$g(x) = \operatorname{sign} x$，不存在值$\nu(\mathbb{R})$。这就是$B$必须有紧闭包的原因。

::: proposition prop:hcov-polar (极分解形式)
设$\nu$是定义在$\Omega$上的向量Radon测度。则$|\nu|$是一个Radon测度，且存在一个Borel函数$\sigma \colon \Omega \to \mathbb{R}^N$，满足$|\sigma| = 1$和
$$ \nu(B) = \int_B \sigma \, d|\nu| $$ {#eq:hcov-polar}
对每个在$\Omega$中闭包为紧集的Borel集$B$。这样的两个函数$|\nu|$-几乎处处相等。
:::

::: proof
设$\Omega' \subset \Omega$在$\Omega$中是开集且闭包紧致。各分量$\nu^1, \dots, \nu^N$是$\Omega'$上的有限带号测度。令$\lambda$为各分量变差之和（@thm:radn-jordan）。它是有限测度，由@thm:radn-radon-nikodym存在Borel函数$g$，满足$\nu(B) = \int_B g \, d\lambda$且$\int_{\Omega'} |g| \, d\lambda < \infty$。我们断言，对每个Borel集$B \subset \Omega'$，都有$|\nu|(B) = \int_B |g| \, d\lambda$。不等式$\le$由$|\nu(B_j)| \le \int_{B_j} |g| \, d\lambda$推出。对另一个不等式，令$\varepsilon > 0$，并把$\mathbb{R}^N$分成可数多个Borel集$Q_j$，其直径至多为$B_j = B \cap g^{-1}(Q_j)$。在$\varepsilon$上，函数$g$与常数$q_j \in Q_j$相差至多$\varepsilon$。所以$|\nu(B_j)| \ge |q_j| \, \lambda(B_j) - \varepsilon \lambda(B_j) \ge \int_{B_j} |g| \, d\lambda - 2 \varepsilon \lambda(B_j)$。对$j$求和，并令$\varepsilon \to 0$。$|\nu|$于是是$\Omega'$上的有限测度，@eq:hcov-polar对$\sigma = g / |g|$成立。在$|\nu|$的零测集$\{ g = 0 \}$上，令$\sigma$为固定的单位向量。

现设$\Omega_1 \subset \Omega_2 \subset \dots$为这类开集，且其并为$\Omega$，并设$R_m = \Omega_m \setminus \Omega_{m-1}$且$\Omega_0 = \varnothing$。若把@eq:hcov-variation中的集合$B_j$沿$R_m$切开，和不会减少。所以$|\nu|(B) = \sum_m |\nu|(B \cap R_m)$，且$|\nu|$是Radon测度。在$R_m$上取$\Omega_m$中的函数$\sigma$。若$\sigma'$是另一函数，则对每个$B$都有$\int_B (\sigma - \sigma') \, d|\nu| = 0$，所以$\sigma = \sigma'$几乎处处成立。
:::

对于$\varphi \in C_c(\Omega; \mathbb{R}^N)$，一个具有紧支集的连续映射，令$\int \varphi \cdot d\nu = \int \varphi \cdot \sigma \, d|\nu|$。这是$\varphi$的线性函数，且其值至多等于$\sup |\varphi| \cdot |\nu|(\operatorname{supp} \varphi)$。

## 每一个有界的泛函都是一种测度。

::: theorem thm:hcov-vector-riesz (向量测度表示)
设$L \colon C_c(\Omega; \mathbb{R}^N) \to \mathbb{R}$是线性的。假设对每个紧集$K \subset \Omega$，都存在一个数$C_K$，使得对支撑在$K$内的所有$\varphi$都有$|L(\varphi)| \le C_K \sup |\varphi|$。则存在唯一的向量 Radon 测度$\nu$，使得对所有$\varphi$都有$L(\varphi) = \int \varphi \cdot d\nu$。对每个开集$V \subset \Omega$
$$ |\nu|(V) = \sup \big\{ L(\varphi) : \varphi \in C_c(V; \mathbb{R}^N) , \ |\varphi| \le 1 \big\} . $$ {#eq:hcov-variation-sup}
:::

::: proof
*第1步：为“大小”定义一种测度。* 对于满足$f \ge 0$的$f \in C_c(\Omega)$，令$\lambda(f) = \sup \{ L(\varphi) : \varphi \in C_c(\Omega; \mathbb{R}^N) , \ |\varphi| \le f \}$。它是有限的，因为这些$\varphi$的支撑都在$\operatorname{supp} f$内。对$c \ge 0$，我们有$\lambda(cf) = c \lambda(f)$。我们断言$\lambda(f_1 + f_2) = \lambda(f_1) + \lambda(f_2)$。不等式$\ge$成立，因为由$|\varphi_i| \le f_i$可得$|\varphi_1 + \varphi_2| \le f_1 + f_2$。反过来，设$|\varphi| \le f_1 + f_2$。令$\varphi_i = f_i \varphi / (f_1 + f_2)$其中分母不为$0$，在其余处令$\varphi_i = 0$。这些映射是连续的，因为$|\varphi_i| \le |\varphi|$，并且$|\varphi_i| \le f_i$。所以$L(\varphi) = L(\varphi_1) + L(\varphi_2) \le \lambda(f_1) + \lambda(f_2)$。

*第2步：表示。* 对$\mathbb{R}^N$中的单位向量$e_\alpha$，令$\Lambda_\alpha(f) = \lambda(f) + L(f e_\alpha)$。它至少为$0$，因为$|-f e_\alpha| \le f$。$\lambda$和$\Lambda_\alpha$在非负函数上都是可加的。因此，由$f = f^+ - f^-$，它们延拓为$C_c(\Omega)$上的正线性泛函。由@thm:rmk-riesz，存在 Radon 测度$\mu$和$\mu_\alpha$，满足$\lambda(f) = \int f \, d\mu$和$\Lambda_\alpha(f) = \int f \, d\mu_\alpha$。设$\nu$的分量为$\nu^\alpha = \mu_\alpha - \mu$。对$\varphi = \sum_\alpha \varphi^\alpha e_\alpha$，得到$L(\varphi) = \sum_\alpha \int \varphi^\alpha \, d\nu^\alpha = \int \varphi \cdot d\nu$。

*第3步：公式。* @eq:hcov-variation-sup中的不等式$\ge$由$\varphi \cdot \sigma \le 1$推出。对于另一个不等式，设紧集$K \subset V$，取开集$V' \supset K$，使其闭包在$V$中是紧的，并设$\varepsilon > 0$。由@thm:rmk-cc-dense，存在$\psi \in C_c(V'; \mathbb{R}^N)$使得$\int_{V'} |\psi - 1_K \sigma| \, d|\nu| < \varepsilon$。令$\varphi = \psi / \max(1, |\psi|)$。这是$\psi$在闭单位球中的最近点。取最近点不会增大距离，因此也有$\int_{V'} |\varphi - 1_K \sigma| \, d|\nu| < \varepsilon$和$L(\varphi) = \int_{V'} \varphi \cdot \sigma \, d|\nu| \ge \int_K \sigma \cdot \sigma \, d|\nu| - \varepsilon = |\nu|(K) - \varepsilon$。令$\varepsilon \to 0$，对$K$取上确界。测度$|\nu|$是正则的，因此得到$|\nu|(V)$。

*第4步：唯一性。* 如果$\nu$和$\nu'$都表示$L$，那么$\nu - \nu'$表示$0$。由第3步可知，它的总变分是$0$。
:::

## 弱星极限

::: definition def:hcov-weak-star (弱星收敛)
设$\nu_j$和$\nu$是$\Omega$上的向量 Radon 测度，取值于$\mathbb{R}^N$。**测度的弱*收敛**$\nu_j \to \nu$是指
$$ \lim_{j \to \infty} \int \varphi \cdot d\nu_j = \int \varphi \cdot d\nu \qquad \text{for all } \varphi \in C_c(\Omega; \mathbb{R}^N) . $$ {#eq:hcov-weak-star}
对于取值于$[0, \infty]$的 Radon 测度，条件相同，只需把$\varphi \in C_c(\Omega)$用于检验。
:::

由@thm:hcov-vector-riesz，极限是唯一的。N6 中@def:rmk-weak-convergence的弱收敛更强，因为它用所有有界连续函数来检验。例如，直线上的点质量$\delta_j$按@eq:hcov-weak-star的意义收敛到$0$，但在 N6 的意义下不收敛。质量可以流失到无穷远，也可以流失到$\partial \Omega$。

::: theorem thm:hcov-weak-compactness (紧致性)
设$\nu_j$是$\Omega$上的向量 Radon 测度，且对每个紧集$K \subset \Omega$都有$\sup_j |\nu_j|(K) < \infty$。则有一个子列弱*收敛到$\Omega$上的某个向量 Radon 测度。
:::

::: proof
设$K_1 \subset K_2 \subset \dots$是紧集，使得$\Omega$的每个紧子集都包含在某个$K_m$中。设$X_m$是支撑在$K_m$内的$\varphi \in C_c(\Omega; \mathbb{R}^N)$构成的空间，范数为$\sup |\varphi|$。它是完备的。由@cor:sw-separable，空间$C(K_m)$可分，因此$C(K_m; \mathbb{R}^N)$及其子集$X_m$都可分。作用在$X_m$上的泛函$\varphi \mapsto \int \varphi \cdot d\nu_j$的范数至多为$\sup_j |\nu_j|(K_m)$。由@prop:wtop-sequential，这些泛函的一个子列在每个$\varphi \in X_m$处收敛。

先对$m = 1$这样做，再在选定的子列中选$m = 2$的子列，依此类推，最后取对角子列。沿这个子列，对每个$\varphi \in C_c(\Omega; \mathbb{R}^N)$，$\int \varphi \cdot d\nu_j$都收敛；极限$L(\varphi)$是线性的，且对$\varphi \in X_m$有$|L(\varphi)| \le \sup_j |\nu_j|(K_m) \cdot \sup |\varphi|$。由@thm:hcov-vector-riesz，它是一个向量 Radon 测度。
:::

::: proposition prop:hcov-weak-limits (极限中保留下来的部分)
设$\nu_j \to \nu$在$\Omega$上弱*收敛。

1. 总变分是*下半连续*的：对每个开集$V \subset \Omega$，都有$|\nu|(V) \le \liminf_j |\nu_j|(V)$。
2. 设$\mu_j \to \mu$是取值于$[0, \infty]$的 Radon 测度。则对紧集$K \subset \Omega$，有$\limsup_j \mu_j(K) \le \mu(K)$。若$B$是$\Omega$中闭包为紧集的 Borel 集，且$\mu(\partial B) = 0$，则$\mu_j(B) \to \mu(B)$。
3. 假设也有$|\nu_j| \to \lambda$。则$|\nu| \le \lambda$。若$B$是$\Omega$中闭包为紧集的 Borel 集，且$\lambda(\partial B) = 0$，则$\nu_j(B) \to \nu(B)$。
:::

::: proof
*第1部分。* 设$\varphi \in C_c(V; \mathbb{R}^N)$满足$|\varphi| \le 1$。则$\int \varphi \cdot d\nu = \lim_j \int \varphi \cdot d\nu_j \le \liminf_j |\nu_j|(V)$。对$\varphi$取上确界，并使用@eq:hcov-variation-sup。

*第2部分。* 设$U \supset K$是$\Omega$中的开集。由@thm:rmk-urysohn-lch，存在$f \in C_c(U)$使得$0 \le f \le 1$，并且在$K$上有$f = 1$。所以$\limsup_j \mu_j(K) \le \lim_j \int f \, d\mu_j = \int f \, d\mu \le \mu(U)$。对$U$取下确界。对$B$，把这一结论用于$B$的闭包，第1部分用于它的内部。两者都有相同的测度$\mu(B)$。

*第3部分。* 设 $V$ 在 $\Omega$ 中开且闭包紧致。由第1部分和第2部分，得 $|\nu|(V) \le \liminf_j |\nu_j|(V) \le \lambda(\overline{V})$。开集 $W$ 是可数个递增开集 $V_i$ 的并，且它们在 $W$ 中闭包紧致，因此 $|\nu|(W) \le \lambda(W)$。由正则性，对所有 Borel 集有 $|\nu| \le \lambda$。

现在设$\varepsilon > 0$。集合$\partial B$是紧的，且$\lambda(\partial B) = 0$成立，因此它有开邻域$W$，其闭包在$\Omega$中为紧，且$\lambda(\overline{W}) < \varepsilon$。设$\chi \in C_c(W)$满足$0 \le \chi \le 1$，并且在$\partial B$上有$\chi = 1$。函数$f = (1 - \chi) 1_B$连续且具有紧支集，因为当趋于$\partial B$时，$1 - \chi$趋于$0$。所以$\int f \, d\nu_j \to \int f \, d\nu$，且$|\nu_j(B) - \nu(B)| \le | \int f \, d\nu_j - \int f \, d\nu | + |\nu_j|(W) + |\nu|(W)$。由第2部分，右边函数的上极限至多为$\lambda(\overline{W}) + \lambda(W) < 2\varepsilon$。
:::

::: example ex:hcov-oscillation (相互抵消的质量)
在直线上，令$\nu_j = \sin(jx) \, dx$，如@fig:hcov-oscillation所示。平移$\frac\pi j$会改变$\sin(jx)$的符号。因此，对$\varphi \in C_c(\mathbb{R})$
$$ 2 \int \varphi(x) \sin(jx) \, dx = \int \Big( \varphi(x) - \varphi \big( x + \tfrac\pi j \big) \Big) \sin(jx) \, dx \to 0 , $$
因为$\varphi$一致连续，所以$\nu_j \to 0$。但$|\nu_j| = |\sin(jx)| \, dx$收敛到$\lambda = \frac2\pi \, dx$，因为$\frac2\pi$是$|\sin|$在每个周期上的平均。所以$|\nu| = 0$严格小于$\lambda$。
:::

::: figure fig:hcov-oscillation {fig=n20-hcov-oscillation width=0.95}
(a) 对$j = 2$和$j = 8$，测度$\nu_j$在$[0, \pi]$上的密度$\sin(jx)$。(b) 函数$\nu_j([0, x])$趋于$0$。函数$|\nu_j|([0, x])$趋于$\frac{2x}{\pi}$，即虚线。
:::

::: check chk:hcov-vector-measures
1. 求$\nu = 3 \delta_0 - 2 \delta_1$在直线上的$|\nu|$和$\sigma$。
2. 设$\mu_j = \delta_{1/j}$在直线上。求极限$\mu$。下列集合$[0, 1]$、$(0, 1]$和$[-1, 1]$中哪些具有$\mu_j(B) \to \mu(B)$？
3. $\nu_j \to \nu$对$\nu_j = \delta_{1/j} - \delta_0$成立吗？把$|\nu|$与$|\nu_j|$的极限作比较。
:::
