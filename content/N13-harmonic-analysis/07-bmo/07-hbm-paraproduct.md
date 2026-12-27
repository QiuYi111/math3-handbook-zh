---
title: 副乘积
---

函数$b \in \mathrm{BMO}$不一定有界，所以$f \mapsto b f$不一定把$L^2$映到$L^2$。我们像第 5 章那样把$b$和$f$分成 Littlewood–Paley 分量。只有$b$频率低于$f$的那部分才是问题所在。其余部分的界都可用$\lVert b \rVert_{\mathrm{BMO}}$估计。

对$b \in \mathrm{BMO}(\mathbb{R}^n)$，我们按@eq:hlp-pieces定义$\Delta_j b = b * \psi_{2^{-j}}$。由@eq:hbm-growth，该积分收敛。由于$\int \psi \, dx = 0$，常数的各分量是$0$，所以$\Delta_j b$只依赖于$b$的类。设$Q$是以$x$为中心、边长为$2^{-j}$的立方体。有$|\psi_{2^{-j}}(w)| \le C 2^{jn}$和$|\psi_{2^{-j}}(w)| \le C 2^{-j} |w|^{-n-1}$。$Q$的第一个界，以及在$Q$外取@lem:hbm-tail时的第二个界，给出
$$ |\Delta_j b(x)| = \Big| \int \psi_{2^{-j}}(x - y) \, (b(y) - b_Q) \, dy \Big| \le C \, \lVert b \rVert_{\mathrm{BMO}} . $$ {#eq:hbm-piece-bound}
所以每个分量都有界。下一个引理是关于尺度$t = 2^{-j}$的@thm:hbm-bmo-carleson。

::: lemma lem:hbm-discrete-carleson (分块与 Carleson 测度) {lean="none: new; Mathlib has neither BMO nor Littlewood-Paley pieces"}
对于$b \in \mathrm{BMO}(\mathbb{R}^n)$，设$\mu_b$是半空间上的测度：它在每个平面$t = 2^{-j}$上的密度为$|\Delta_j b(x)|^2$，并且只分布在这些平面上。于是对$F \ge 0$有$\int F \, d\mu_b = \sum_{j \in \mathbb{Z}} \int F(x, 2^{-j}) \, |\Delta_j b(x)|^2 \, dx$。那么$\mu_b$是一个 Carleson 测度，其常数为$C \lVert b \rVert_{\mathrm{BMO}}^2$，其中$C$只依赖于$n$。
:::

::: proof
设$B = B_r(x_0)$，并设$Q$、$f_1$和$f_2$如@thm:hbm-bmo-carleson的证明中那样。则$\Delta_j b = \Delta_j f_1 + \Delta_j f_2$。由@eq:hlp-l2和@cor:hbm-lp-norms，$f_1$的那部分至多为$\lVert f_1 \rVert_2^2 \le C |B| \, \lVert b \rVert_{\mathrm{BMO}}^2$。对$x \in B$和$z \notin Q$，有$|x - z| \ge \frac12 |z - x_0|$。因此由$\psi_{2^{-j}}$和@lem:hbm-tail的第二个界可得$|\Delta_j f_2(x)| \le C 2^{-j} r^{-1} \lVert b \rVert_{\mathrm{BMO}}$。以$B$为底的帐篷只包含满足$2^{-j} \le r$的点，并且
$$ \sum_{2^{-j} \le r} \int_B |\Delta_j f_2|^2 \, dx \le C^2 |B| \, \lVert b \rVert_{\mathrm{BMO}}^2 \sum_{2^{-j} \le r} \frac{2^{-2j}}{r^2} \le \frac{4 C^2}{3} \, |B| \, \lVert b \rVert_{\mathrm{BMO}}^2 . $$
:::

::: definition def:hbm-paraproduct (仿积) {lean="none: Mathlib has no paraproducts"}
设$b \in \mathrm{BMO}(\mathbb{R}^n)$。以$b$为函数的**仿积**是算子
$$ \Pi_b f = \sum_{j \in \mathbb{Z}} \Delta_j b \cdot \Delta_{<j-2} f \qquad (f \in L^2(\mathbb{R}^n)) . $$ {#eq:hbm-paraproduct}
:::

::: theorem thm:hbm-paraproduct (仿积的界) {lean="none: new; Mathlib has no paraproducts"}
设$b \in \mathrm{BMO}(\mathbb{R}^n)$和$f \in L^2(\mathbb{R}^n)$。@eq:hbm-paraproduct中的和按任意顺序在$L^2$中收敛。存在只依赖于$n$的$C$，使得
$$ \lVert \Pi_b f \rVert_2 \le C \, \lVert b \rVert_{\mathrm{BMO}} \lVert f \rVert_2 . $$ {#eq:hbm-paraproduct-bound}
:::

这一想法分两部分。每一项的频率都在一个环带内，所以这些项几乎正交。它们范数的平方和是关于 Carleson 测度$\mu_b$的积分。

::: proof
设$h_j = \Delta_j b \cdot \Delta_{<j-2} f$。由@eq:hbm-piece-bound得$h_j \in L^2$。

*频率。* 我们证明$\hat h_j(\xi) = 0$对几乎所有的$\xi$在环域之外成立$G_j = \{ 2^{j-2} \le |\xi| \le 2^{j+2} \}$。首先令$b \in L^2$，并令$f$为Schwartz函数。则$\Delta_j b$的变换落在$2^{j-1} \le |\xi| \le 2^{j+1}$，而$\Delta_{<j-2} f$的变换落在$|\xi| \le 2^{j-2}$。由@prop:plch-product $\hat h_j$是二者的卷积。因此它落在$2^{j-1} - 2^{j-2} \le |\xi| \le 2^{j+1} + 2^{j-2}$内，而该区域包含于$G_j$.

现在设$b \in \mathrm{BMO}$，并设$b_R = b \, 1_{B_R(0)}$。由@cor:hbm-lp-norms，它在$L^2$中。由控制收敛定理，对每个点，当$R \to \infty$时$\Delta_j b_R \to \Delta_j b$。另外$|\Delta_j b_R(x)| \le \int |\psi_{2^{-j}}(x - y)| \, |b(y)| \, dy \le C_{j, b} \, (1 + |x|)^{n+1}$，因为$(1 + |x - y|)^{-n-1} \le (1 + |x|)^{n+1} (1 + |y|)^{-n-1}$。函数$\Delta_{<j-2} f$是 Schwartz 函数。因此这些乘积在$L^2$中收敛，而结论对极限也成立。对$f \in L^2$，取$L^2$中的 Schwartz 函数$f_i \to f$（@prop:ftr-schwartz-dense）。由于$\Delta_j b$有界，这些乘积仍在$L^2$中收敛。

*几乎正交的项。* 一点$\xi \ne 0$至多属于$5$个环带$G_j$。对有限的指标集$J$，由 Plancherel 定理和 Cauchy-Schwarz 不等式得
$$ \Big\lVert \sum_{j \in J} h_j \Big\rVert_2^2 = \int \Big| \sum_{j \in J} \hat h_j \Big|^2 d\xi \le 5 \sum_{j \in J} \lVert h_j \rVert_2^2 . $$ {#eq:hbm-almost-orthogonal}

*Carleson 测度。* 设当$t = 2^{-j}$时$F(y, t) = \Delta_{<j-2} f(y)$，而对其余的$t$设$F = 0$。则$\sum_j \lVert h_j \rVert_2^2 = \int |F|^2 \, d\mu_b$。我们有$\Delta_{<j-2} f = f * \Phi_{8t}$，其中$t = 2^{-j}$，并且$|\Phi| \le c P_1$。对$|y - x| < t$，有$|y - x| < 8t$，所以由@eq:hmx-cone-maximal得$|F(y, t)| \le 2^{n+1} c \, Mf(x)$。因此$NF \le C Mf$。取@thm:hbm-carleson和@lem:hbm-discrete-carleson，
$$ \sum_j \lVert h_j \rVert_2^2 \le C \, \lVert b \rVert_{\mathrm{BMO}}^2 \int (Mf)^2 \, dx \le C' \, \lVert b \rVert_{\mathrm{BMO}}^2 \lVert f \rVert_2^2 . $$
左边的级数收敛。因此由@eq:hbm-almost-orthogonal可知，$\sum_j h_j$的部分和在任意顺序下都是一个柯西序列，其极限满足@eq:hbm-paraproduct-bound。
:::

## 分三部分的乘积

我们把两个分解式$b = \sum_j \Delta_j b$和$f = \sum_k \Delta_k f$相乘。满足$k \le j - 3$的配对$(j, k)$给出$\Pi_b f$，满足$j \le k - 3$的配对给出$\Pi_f b$，其余的都在对角线附近（@fig:hbm-paraproduct）。

::: figure fig:hbm-paraproduct {fig=n13-hbm-paraproduct width=0.95}
左：三部分的配对$(j, k)$。浅色：$\Pi_b f$。深色：$\Pi_f b$。两者之间：对角部分$R(b, f)$。右：当$n = 2$和$j = 0$时，两个项可能具有的频率。环带属于$\Delta_0 b \cdot \Delta_{<-2} f$，并远离$0$。圆盘属于$\Delta_0 b \cdot \Delta_0 f$。
:::

::: proposition prop:hbm-product (乘积的三部分) {lean="none: new; Mathlib has no paraproducts"}
设 $R(b, f) = \sum_{|j - k| \le 2} \Delta_j b \cdot \Delta_k f$。

1. 对$b \in \mathrm{BMO}(\mathbb{R}^n)$和$f \in L^2(\mathbb{R}^n)$，$R(b, f)$中的和在$L^2$中收敛，并且$\lVert R(b, f) \rVert_2 \le C \lVert b \rVert_{\mathrm{BMO}} \lVert f \rVert_2$，其中$C$只依赖于$n$。
2. 如果$b$和$f$是施瓦茨函数，则$b f = \Pi_b f + \Pi_f b + R(b, f)$。
:::

::: proof
*第一部分。* 固定满足$|i| \le 2$的$i$，并设$J$是有限的指标集。由上一证明中的论证，$\Delta_j b \cdot \Delta_{j+i} f$的频率位于$|\xi| \le 2^{j+1} + 2^{j+3} \le 2^{j+4}$中。在那里，$\Delta_{<j+5}$的符号是$1$。所以对$g \in L^2$，把$g$换成$\Delta_{<j+5} g$时，$\Delta_j b \cdot \Delta_{j+i} f \cdot g$的积分不变，并且
$$ \Big| \int \sum_{j \in J} \Delta_j b \cdot \Delta_{j+i} f \cdot g \, dx \Big| \le \Big( \sum_{j \in J} \lVert \Delta_{j+i} f \rVert_2^2 \Big)^{1/2} \Big( \sum_j \lVert \Delta_j b \cdot \Delta_{<j+5} g \rVert_2^2 \Big)^{1/2} . $$
和前面一样，最后一个因子至多为$C \lVert b \rVert_{\mathrm{BMO}} \lVert g \rVert_2$。只有@eq:hmx-cone-maximal中的常数改变，因为现在$|y - x| < 2^{-j} = 16 \cdot 2^{-4-j}$。所以和在$J$上的范数至多为$C \lVert b \rVert_{\mathrm{BMO}} (\sum_{j \in J} \lVert \Delta_{j+i} f \rVert_2^2)^{1/2}$。由@eq:hlp-l2得收敛性和这一界。

*第二部分。* 因为$\int \psi \, dx = 0$，有$|\Delta_j b(x)| = \big| \int \psi_{2^{-j}}(y) (b(x - y) - b(x)) \, dy \big| \le C 2^{-j} \sup |\nabla b|$。另外$|\Delta_j b| \le \lVert \psi_{2^{-j}} \rVert_\infty \lVert b \rVert_1 = C 2^{jn}$。所以$\sum_j \sup |\Delta_j b| < \infty$。同样地，$\lVert \Delta_k f \rVert_2$至多为$C 2^{-k} \lVert \nabla f \rVert_2$，也至多为$\lVert \psi_{2^{-k}} \rVert_2 \lVert f \rVert_1 = C 2^{kn/2}$，所以$\sum_k \lVert \Delta_k f \rVert_2 < \infty$。由@prop:hlp-decomposition，这些和分别为$b$和$f$。所以所有$\Delta_j b \cdot \Delta_k f$的二重和按任意顺序在$L^2$中绝对收敛到$bf$，我们可以把配对$(j, k)$归入三组。
:::

所以只有部分$\Pi_f b$需要$b$有界。对$f \in L^2$和有界的$b$，我们用同样的和$\sum_k \Delta_k f \cdot \Delta_{<k-2} b$来定义它。借助$b \, 1_{B_R(0)}$的论证再次表明，各项的频率位于环带$G_k$中。由$|\Delta_{<k-2} b| \le C \lVert b \rVert_\infty$、@eq:hbm-almost-orthogonal和@eq:hlp-l2得在$L^2$中的收敛性以及界$\lVert \Pi_f b \rVert_2 \le C \lVert b \rVert_\infty \lVert f \rVert_2$。

对$f = 1$，有$\Delta_{<j-2} f = 1$。所以形式上$\Pi_b 1 = \sum_j \Delta_j b$，即$b$差一个常数。因此，在@rem:hcz-t1的 T1 定理的证明中，要从$T$中减去以$T1$和$T'1$的仿积。

::: check chk:hbm-paraproduct
1. 关于$\psi$的哪一个假设能使$\Delta_j b$与$b$中的常数无关？
2. $R(b, f)$的项在@eq:hbm-almost-orthogonal的意义下并不几乎正交。为什么？
3. 设$n = 1$，$f \in L^2$和$b = \operatorname{sgn}$。$\Pi_b f \in L^2$吗？$\Pi_f b \in L^2$吗？
:::
