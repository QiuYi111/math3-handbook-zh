---
title: 伊藤公式
---

乘积法则处理$x^2$、$x^3$以及所有多项式，每次处理一个因子。属于$C^2$的函数在每个紧集上都可以用一列多项式及其一阶、二阶导数来逼近，而公式在取极限后仍然成立。先做近似。我们用$\lvert x \rvert$表示欧几里得范数，用$\operatorname{dist}(x, F)$表示点$x$到闭集$F$的距离。

::: lemma lem:itof-approx (用多项式及其一阶、二阶导数进行逼近)
设$U \subseteq \mathbb{R}^m$为开集，$f \in C^2(U)$，$K \subset U$为紧集，且$\varepsilon > 0$。存在关于$m$个变量的多项式$p$，使得对所有$i$和$j$，在$K$上有$\lvert p - f \rvert < \varepsilon$、$\lvert \partial_i p - \partial_i f \rvert < \varepsilon$和$\lvert \partial_{ij} p - \partial_{ij} f \rvert < \varepsilon$。同样的结论对$U = \mathbb{R} \times V$也成立，其中$V \subseteq \mathbb{R}^d$为开集，对$f \in C^{1,2}(\mathbb{R} \times V)$及其导数$\partial_t f$、$\partial_i f$和$\partial_{ij} f$成立，这里$\partial_i$作用于最后$d$个变量。
:::

::: proof
先构造截断函数。函数$\psi(u) = 6u^5 - 15u^4 + 10u^3$（定义在$[0, 1]$上）：当$u < 0$时$\psi = 0$，当$u > 1$时$\psi = 1$；该函数属于$C^2(\mathbb{R})$，因为$\psi'$和$\psi''$在$0$和$1$处都为零。对中心为$c$、半边长为$r$的立方体$Q$，令$\chi_Q(x) = \prod_i \psi(2 - \lvert x_i - c_i \rvert / r)$。该函数属于$C^2$，在$Q$上恒等于$1$，且在以同一中心、半边长$2r$的立方体$2Q$外为零。用有限多个开立方体$Q_1, \dots, Q_N$覆盖$K$，满足$2\overline{Q}_l \subset U$，并令$\chi = 1 - \prod_l (1 - \chi_{Q_l})$。则$g = \chi f$（在$U$外取$0$）属于$C^2(\mathbb{R}^m)$，具有紧支集，并且在$K$的某个邻域上$g = f$。把$g$换成$g_c(x) = g(cx)$，其中$c \ge 1$取得足够大，使$g_c$在$[-\frac12, \frac12]^m$外为零且$K/c \subset [-\frac14, \frac14]^m$。若多项式$p$在$K/c$上连同直到$2$阶的导数以误差$\varepsilon$逼近$g_c$，则$p(x/c)$在$K$上以误差$\varepsilon$逼近$g$。事实上，$p(x/c) - g(x)$的$k$阶导数等于$c^{-k}$倍的$p - g_c$在$x/c$处的同一阶导数。而$p(x/c)$是多项式。因此可以假设$g$在$[-\frac12, \frac12]^m$外为零且$K \subset [-\frac14, \frac14]^m$。

设$Q_n(s) = c_n (1 - s^2)^n$为@eq:sw-landau中的兰道核（Landau kernel），这里把它看作整个$\mathbb{R}$上的多项式，并令$L_n(z) = \prod_{i=1}^m Q_n(z_i)$。则
$$ p_n(x) = \int_{\mathbb{R}^m} g(y) \, L_n(x - y) \, dy $$
它是关于$x$的多项式：把$L_n(x - y)$按$x_i$的幂展开。在$y$中直接对积分求导，再分部积分；边界项为零，因为$g$具有紧支集。由此，对$g$所具有的每个阶数不超过$2$的导数$\partial^\alpha$，都有$\partial^\alpha p_n(x) = \int \partial^\alpha g(y) \, L_n(x - y) \, dy$。

设$h$为这些连续函数$\partial^\alpha g$之一，它们在$[-\frac12, \frac12]^m$之外均恒为零。对于$x \in [-\frac14, \frac14]^m$，定义$z = x - y$。则$h(x - z) = 0$，除非$z \in [-1, 1]^m$，此时$L_n \ge 0$由$\int_{[-1, 1]^m} L_n = 1$根据@lem:sw-landau-kernel(1)得出。
$$ \lvert \partial^\alpha p_n(x) - h(x) \rvert \le \int_{[-1, 1]^m} \lvert h(x - z) - h(x) \rvert \, L_n(z) \, dz . $$
给定$\eta > 0$，选取$\delta \in (0, 1)$，使得只要$u - v$的每个坐标的绝对值都小于$\delta$，就有$\lvert h(u) - h(v) \rvert < \eta$成立；这是可行的，因为$h$一致连续。在$\lvert z_i \rvert < \delta$对每个 i 都成立的部分，被积函数至多为$\eta L_n(z)$。在其余部分，存在某个$\lvert z_i \rvert \ge \delta$，而@lem:sw-landau-kernel(3) 给出$Q_n(z_i)$的上界$\sqrt n \, (1 - \delta^2)^n$，所以这部分的贡献至多为$2 \lVert h \rVert_\infty \cdot m \cdot 2 \sqrt n \, (1 - \delta^2)^n$，它趋于$0$。因此$\partial^\alpha p_n \to \partial^\alpha g$在$[-\frac14, \frac14]^m \supseteq K$上一致成立，其中$\partial^\alpha g = \partial^\alpha f$。在$C^{1,2}$的情形下，同样的论证只涉及导数$\partial_t$、$\partial_i$和$\partial_{ij}$。
:::

::: theorem thm:itof-ito (伊藤公式)
设$U \subseteq \mathbb{R}^d$为开集，$f \in C^2(U)$，且$X = (X^1, \dots, X^d)$为连续半鞅，使得$X$的每条路径均位于$U$内。则几乎必然地，对所有$t \ge 0$，
$$ f(X_t) = f(X_0) + \sum_{i=1}^d \int_0^t \partial_i f(X_s) \, dX^i_s + \frac12 \sum_{i, j = 1}^d \int_0^t \partial_{ij} f(X_s) \, d\langle X^i, X^j \rangle_s . $$ {#eq:itof-ito}
特别地，$f(X)$是一个连续半鞅，其鞅部分为$\sum_i \int \partial_i f(X) \, dM^i$，其中$M^i$是$X^i$的鞅部分。
:::

::: proof
最后的积分是逐条路径关于有限变差过程$\langle X^i, X^j \rangle$的斯蒂尔切斯积分。设$\mathcal{A}$为满足下述条件的$f \in C^2(\mathbb{R}^d)$构成的集合：对每个$X$都有@eq:itof-ito成立。它是一个向量空间，包含常函数以及坐标函数$x_i$，对后者，@eq:itof-ito即$X^i_t = X^i_0 + \int_0^t dX^i$。

*步骤1：$\mathcal{A}$对乘积封闭。* 设$f, g \in \mathcal{A}$，并令$F = f(X)$和$G = g(X)$。由@eq:itof-ito知，$F$和$G$是半鞅，其鞅部分分别为$\sum_i \int \partial_i f(X) \, dM^i$和$\sum_j \int \partial_j g(X) \, dM^j$，因此由@prop:itoi-stopping(2)的局部形式可知，
$$ \langle F, G \rangle_t = \sum_{i, j} \int_0^t \partial_i f(X_s) \, \partial_j g(X_s) \, d\langle X^i, X^j \rangle_s . $$
由积分的结合律（@eq:itoi-associativity，分别用于@def:itoi-semimartingale-integral的两部分），有$\int F \, dG = \sum_j \int f \partial_j g(X) \, dX^j + \frac12 \sum_{i, j} \int f \partial_{ij} g(X) \, d\langle X^i, X^j \rangle$；把$f$和$g$互换，也得到同样的结果。将其代入$FG$的@thm:itof-product。由于$\partial_i (fg) = f \partial_i g + g \partial_i f$和
$$ \partial_{ij}(fg) = f \partial_{ij} g + g \partial_{ij} f + \partial_i f \, \partial_j g + \partial_j f \, \partial_i g , $$
又因为$\langle X^i, X^j \rangle$关于$i$和$j$对称，协变差$\langle F, G \rangle$恰好是关于$d\langle X^i, X^j \rangle$的上述两个积分之和的一半。所以$fg \in \mathcal{A}$；于是由关于次数的归纳，每个多项式都属于$\mathcal{A}$。

*第二步：取极限。* 设 $K_k = \{ x : \lvert x \rvert \le k, \ \operatorname{dist}(x, U^c) \ge 1/k \}$；这些是 $U$ 的紧子集，且 $U$ 的每一个紧子集都包含于其中之一。由 @lem:itof-approx，选取多项式 $p_k$，使其在 $p_k$ 上满足 $\partial_i p_k$，在 $\partial_{ij} p_k$ 上满足 $1/k$ 内接近 $f$，在 $\partial_i f$ 上接近 $\partial_{ij} f$，在区间 $K_k$ 上成立。则这三个函数在每个 $K_m$ 上一致收敛，因此数值 $\varphi(m) = \sup_k \sup_{K_m} \sum_{i, j} (\lvert \partial_i p_k \rvert + \lvert \partial_{ij} p_k \rvert)$ 是有限的，并随 $m$ 增大而增大。将 $\varphi$ 延拓到 $[1, \infty)$ 上，方式为 $\varphi(r) = \varphi(\lceil r \rceil)$，并令 $\bar\varphi(r) = \int_r^{r + 1} \varphi(u) \, du$，这是一个连续的递增函数，满足 $\bar\varphi \ge \varphi$。

修正 $t$。在 $[0, t]$中，每条路径 $X$都是 $U$的一个紧子集，因此位于某个 $K_m$内，并且位于某个 $p_k(X_s) \to f(X_s)$中，且对所有 $s \le t$而言，其导数也具有同样的性质。设 $\lambda_s = 1 + \sup_{r \le s} \max(\lvert X_r \rvert, 1/\operatorname{dist}(X_r, U^c))$，这是一个连续的适应过程（若 $U = \mathbb{R}^d$成立，则具有 $1/\operatorname{dist} = 0$），使得 $X_r \in K_{\lceil \lambda_s \rceil}$对所有 $r \le s$成立。则对所有 $k$，有 $\lvert \partial_i p_k(X_s) \rvert \le \bar\varphi(\lambda_s)$，这是一个连续的适应上界。由步骤1，
$$ p_k(X_t) = p_k(X_0) + \sum_i \int_0^t \partial_i p_k(X_s) \, dX^i_s + \frac12 \sum_{i, j} \int_0^t \partial_{ij} p_k(X_s) \, d\langle X^i, X^j \rangle_s . $$
如$k \to \infty$，左边趋于$f(X_t)$。随机积分在概率意义下趋于$\int_0^t \partial_i f(X) \, dX^i$，由@thm:itoi-dominated可知。Stieltjes积分对每条路径都收敛，因为被积函数在$[0, t]$上一致收敛，且$\langle X^i, X^j \rangle$在该区间上有有限变差。因此，对每个$t$，@eq:itof-ito几乎必然成立，且由连续性，对所有$t$同时成立。鞅部分可从@def:itoi-semimartingale-integral中直接读出。
:::

在一维情况下，以$U = \mathbb{R}$为公式，表达式为
$$ f(X_t) = f(X_0) + \int_0^t f'(X_s) \, dX_s + \frac12 \int_0^t f''(X_s) \, d\langle X \rangle_s , $$
对 $X = B$，它是 @eq:itof-one。两者都是**伊藤公式**，也称伊藤公式（Itô formula）或伊藤引理。用微分来写，即 $df(X) = \sum_i \partial_i f(X) \, dX^i + \frac12 \sum_{i, j} \partial_{ij} f(X) \, dX^i \, dX^j$：展开到二阶，并按照有限变差情形下 $A$ 的乘积规则 $dX^i \, dX^j = d\langle X^i, X^j \rangle$、$dA \, dX = 0$ 以及 $dt \, dt = 0$ 计算微分的乘积。对 $\mathbb{R}^d$ 中的布朗运动，其分量满足 $\langle B^i \rangle_t = t$，且对 $i \ne j$（@ex:qvs-correlated）有 $\langle B^i, B^j \rangle = 0$，由此得到 @fig:itof-table 的表格：
$$ dB^i \, dB^j = \delta_{ij} \, dt , \qquad dB^i \, dt = 0 , \qquad dt \, dt = 0 , $$
以及公式
$$ f(B_t) = f(B_0) + \int_0^t \nabla f(B_s) \cdot dB_s + \frac12 \int_0^t \Delta f(B_s) \, ds , $$ {#eq:itof-brownian}
其中 $\int \nabla f(B) \cdot dB = \sum_i \int \partial_i f(B) \, dB^i$。

::: figure fig:itof-table {fig=p6-itof-table width=0.62}
步长为$h$的增量乘积为$\Delta B^i \, \Delta B^i$，其量级为$h$，总和等于经过的时间。乘积$\Delta B^i \, \Delta B^j$在$i \ne j$上的量级为$h$，但具有平均值$0$，总和为$0$。乘积$\Delta B \, h$的量级为$h^{3/2}$，而$h^2$的量级为$h^2$，因此它们的和在极限情况下消失。
:::

::: example ex:itof-powers (幂与平方距离)
1. 对于$f(x) = x^n$与$n \ge 2$，
$$ B_t^n = B_0^n + n \int_0^t B_s^{n - 1} \, dB_s + \frac{n(n - 1)}{2} \int_0^t B_s^{n - 2} \, ds . $$ {#eq:itof-powers}
对于$n = 2$这是@eq:itoi-square。对于$n = 3$，$B_t^3 - 3 \int_0^t B_s \, ds = 3 \int_0^t B_s^2 \, dB_s$是局部鞅。
2. 在$B$中$\mathbb{R}^d$和$f(x) = \lvert x \rvert^2$，$\partial_i f = 2x_i$和$\Delta f = 2d$，所以
$$ \lvert B_t \rvert^2 = \lvert B_0 \rvert^2 + 2 \sum_i \int_0^t B^i_s \, dB^i_s + d \, t . $$
平均而言，平方距离每单位时间增长$d$，等于各$d$的方差之和。
:::

该公式也给出协变。由于$f(X)$的鞅部分是$\sum_i \int \partial_i f(X) \, dM^i$，@prop:itoi-stopping(2)给出，对每一个连续半鞅$Y$，
$$ \langle f(X), Y \rangle_t = \sum_i \int_0^t \partial_i f(X_s) \, d\langle X^i, Y \rangle_s . $$ {#eq:itof-covariation}
这解决了第2.7节关于斯特拉托诺维奇积分的承诺。设$f \in C^3(\mathbb{R})$，设$Y$为连续半鞅。由@thm:itof-ito，$f'(Y)$是半鞅，且由@eq:itof-covariation，$\langle f'(Y), Y \rangle = \int f''(Y) \, d\langle Y \rangle$。则@eq:itoi-stratonovich，而$f$的公式给出
$$ \int_0^t f'(Y_s) \circ dY_s = \int_0^t f'(Y_s) \, dY_s + \frac12 \int_0^t f''(Y_s) \, d\langle Y \rangle_s = f(Y_t) - f(Y_0) . $$ {#eq:itof-stratonovich-chain}
Stratonovich 积分满足普通微积分的链式法则。取 $Y = B$ 和 $f = F \in C^3$，这就在第2.7节的多边形 $B^n$ 上把积分 $\int_0^t F'(B^n) \, dB^n$ 的极限 $F(B_t) - F(0)$ 认作 $\int_0^t F'(B) \circ dB$。同样地，对 $\sigma \in C^2$ 有 $\langle \sigma(X), B \rangle = \int \sigma'(X) \, d\langle X, B \rangle$，这正是第2.7节从 Stratonovich 形式到伊藤形式的转换。

::: check chk:itof-formula
1. 计算 $d \cos(B_t)$，并找出使 $\cos(B_t) + \frac12 \int_0^t \cos(B_s) \, ds$ 成为局部鞅的有限变差过程。
2. 对于$B$在$\mathbb{R}^2$中的情况，用@thm:itof-ito结合$f(x) = x_1 x_2$计算$d(B^1_t B^2_t)$，并与@thm:itof-product比较。
:::
