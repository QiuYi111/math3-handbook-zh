---
title: 格林函数
---

本节决定点电荷的势在哪些曲面上存在。答案取决于无穷远处的曲面，而与电荷的位置无关。当这样的势不存在时，有界全纯函数是常数。

## 格林函数与圆盘

设$X$为黎曼面，$p \in X$，$z$为满足$z(p) = 0$的坐标图。若$h + \log |z|$能延拓为$p$附近的调和函数，则称$X \setminus \{ p \}$上的调和函数$h$在$p$处有*对数极点*。对另一个满足$z'(p) = 0$的坐标图$z'$，商$z'/z$在$p$附近全纯且不为$0$，因此$\log |z'| - \log |z|$在该处是调和的。这一性质与坐标图的选择无关。

::: definition def:unfm-green (格林函数)
**黎曼曲面$X$上以$p$为极点的格林函数**，是$X \setminus \{ p \}$上以$p$为对数极点的最小正调和函数$G_p$。也就是说，$G_p > 0$；并且，对于$X \setminus \{ p \}$上以$p$为对数极点的每个正调和函数$h$，都有$G_p \leq h$。
:::

::: lean def:unfm-green
:::

这样的函数至多有一个，也可能一个都没有。根据定义，双全纯映射$F \colon X \to Y$将一个格林函数映射到另一个格林函数，$G_{F(p)} \circ F = G_p$。

::: proposition prop:unfm-green-disc (圆盘的格林函数) {lean="none: Mathlib has no Green function of a domain or of a Riemann surface"}
设$a \in \mathbb{D}$。以$a$为极点的$\mathbb{D}$的格林函数是
$$ G_a(z) = - \log \left| \frac{z - a}{1 - \bar{a} z} \right| . $$ {#eq:unfm-green-disc}
:::

::: proof
映射 $\varphi(z) = \frac{z - a}{1 - \bar{a} z}$ 是 $\mathbb{D}$ 的自同构，并满足 $\varphi(a) = 0$（@thm:conf-disc-automorphisms）。所以 $G_a$ 在 $a$ 之外为正且调和，并在 $a$ 处有对数极点。设 $h$ 是另一个这样的函数，且 $\varepsilon > 0$。函数 $G_a - (1 + \varepsilon) h$ 在 $a$ 处趋于 $- \infty$。由于当 $|z| \to 1$ 时 $G_a(z) \to 0$，且 $h > 0$，它在单位圆上每点处的 $\limsup$ 至多为 $0$。由 $\mathbb{D} \setminus \{ a \} \subset \mathbb{C}$ 上的比较原理，$G_a \leq (1 + \varepsilon) h$。令 $\varepsilon \to 0$。
:::

图@fig:unfm-green-disc展示了圆盘和环形区域上的等值线。环形区域上没有简单公式，但本节的定理表明该函数存在。

::: figure fig:unfm-green-disc {fig=g6-unfm-green-disc width=0.95}
格林函数的等值线，对应取值$0.1$、$0.25$、$0.5$、$1$和$2$。（a）单位圆盘，极点为$0$，这些曲线都是圆。（b）环形区域$\frac{1}{4} < |z| < 1$，极点为$0.6$。这些曲线都绕着极点，而不绕孔洞。
:::

## 小截断

要判断$G_p$是否存在，我们尝试以较低代价关闭一个函数。对于一个光滑的实值函数$\chi$，其定义在紧支集上，$\| d\chi \|^2 = \int_X d\chi \wedge \star d\chi$是它的狄利克雷积分（@def:sdf-inner-product）。我们说$X$*具有小截断函数*，如果对每一个紧集$K \subset X$和每一个$\varepsilon > 0$，都存在一个光滑函数$\chi \colon X \to [0, 1]$，其支集为紧集，$\chi = 1$在$K$上成立且$\| d\chi \| < \varepsilon$。一个紧致曲面具有小截断函数，因为$\chi = 1$是允许的。

固定一个光滑递增函数$\beta \colon \mathbb{R} \to [0, 1]$，满足当$t \leq \frac{1}{8}$时$\beta(t) = 0$，当$t \geq \frac{1}{2}$时$\beta(t) = 1$（@lem:pou-step），并令$c$为$\beta'$的最大值。

::: proposition prop:unfm-compact-no-green (去掉有限个点的紧致曲面) {lean="none: the proof needs cutoff functions with small Dirichlet energy around each removed point, and Mathlib has no Dirichlet energy on a surface"}
设$Y$是紧致黎曼面，$E \subset Y$是可能为空的有限集。则$Y \setminus E$具有小截断。
:::

::: proof
选取以点$e \in E$为中心的图表$z_e$，其像包含闭单位圆盘，且集合$\{ |z_e| \leq 1 \}$互不相交。对于$0 < \delta < 1$，令
$$ \chi_\delta = 1 - \beta \Big( \frac{\log |z_e|}{\log \delta} \Big) \ \text{ for } 0 < |z_e| \leq 1 , \qquad \chi_\delta = 1 \ \text{ elsewhere} . $$ {#eq:unfm-log-cutoff}
它对$1$是$|z_e| \geq \delta^{1/8}$，对$0$是$|z_e| \leq \delta^{1/2}$。因此它是光滑的，其支撑是紧致的，并且在$Y \setminus E$的任意紧致子集上，当$\delta$足够小时，它是$1$的。使用极坐标，
$$ \| d\chi_\delta \|^2 \leq \sum_{e \in E} \int_{\delta}^{1} \frac{c^2}{(\log \delta)^2} \cdot \frac{1}{\rho^2} \, 2 \pi \rho \, d\rho = \frac{2 \pi c^2 \, |E|}{|\log \delta|} , $$
它在$\delta \to 0$时趋于$0$。
:::

所以$\mathbb{P}^1$、$\mathbb{C}$、$\mathbb{C} \setminus \{ 0, 1 \}$以及每个环面都具有小截断。

::: lemma lem:unfm-liouville (有界函数是常数) {lean="none: the proof integrates by parts with cutoff functions on the surface, and Mathlib has no integration by parts on a manifold"}
设$X$的截断值较小。设$S$是定义在$X$上的有界光滑实值函数，在每张坐标图中满足$\Delta S \geq 0$。则$S$为常数。特别地，定义在$X$上的每一有界全纯函数都是常数。
:::

::: proof
在图表$d \star dS = \Delta S \, dx \wedge dy$中。设$|S| \leq M$，且设$\chi$为一个具有紧支集且值在$[0, 1]$中的光滑函数。形式$\chi^2 (S + M) \star dS$具有紧支集，因此由斯托克斯定理（@thm:stk-stokes）
$$ 0 = \int_X \chi^2 \, dS \wedge \star dS + \int_X 2 \chi (S + M) \, d\chi \wedge \star dS + \int_X \chi^2 (S + M) \, d \star dS . $$
最后一个积分不是负数。因此，由柯西-施瓦茨不等式
$$ \| \chi \, dS \|^2 \leq 4 M \, \| d\chi \| \, \| \chi \, dS \| , \qquad \text{that is} \quad \| \chi \, dS \| \leq 4 M \| d\chi \| . $$
设$K$为紧集。利用$\chi = 1$在$K$上及$\| d\chi \| < \varepsilon$，对每个$\varepsilon > 0$可得$\int_K dS \wedge \star dS \leq (4 M \varepsilon)^2$。所以在每个$K$上都有$dS = 0$。对全纯函数，把这一结论分别应用于它的实部和虚部，而实部和虚部都是调和函数。
:::

## 定理

::: theorem thm:unfm-green (格林函数的存在性) {lean="none: the proof uses the method of Perron, the potentials of discs and the lemma that bounded harmonic functions are constant, which Mathlib does not have"}
设$X$是黎曼曲面，$p \in X$。则$X$在$p$处有格林函数，当且仅当$X$没有小截断。因此，如果格林函数对某个极点存在，那么它对每个极点都存在。设$\mathcal{F}_p$是$X \setminus \{ p \}$上所有满足如下条件的次调和函数$v \geq 0$的集合：在$X$的某个紧子集之外为$0$，并且$v + \log |z|$在$p$附近有上界。它是一个佩龙族；如果$G_p$存在，它就是$\mathcal{F}_p$的包络。
:::

对$v$的第二个条件使族远离边界，第三个条件限制了$p$处的电荷。

::: proof
小截断会排除格林函数。假设$X$具有小截断，设$h$是定义在$X \setminus \{ p \}$上的正调和函数，在$p$处有对数奇点。则$S = e^{- 2h}$，配合$S(p) = 0$，在$X$上是一个光滑函数，因为在$p$附近它等于$|z|^2 e^{-2k}$加上一个调和函数$k$。此外，$0 \leq S \leq 1$。由$dS = - 2 e^{-2h} \, dh$和$d \star dh = 0$可得
$$ d \star dS = 4 e^{- 2h} \, dh \wedge \star dh $$
在$p$之外。所以$\Delta S \geq 0$，又由连续性在$p$处也成立。由@lem:unfm-liouville得$S = S(p) = 0$，这是不可能的。

*反向情形的设定。* 假设$X$不具有小截断。则$X$不紧致。设坐标图$z$的像包含$\{ |z| \leq R \}$。固定$r < r' < R$，令$D = \{ |z| \leq r \}$，并取如@eq:unfm-omega中那样的穷竭$(\Omega_n)$及$\omega = \lim \omega_{\Omega_n}$。

*断言：$\omega < 1$在$X \setminus D$上成立。* 集合$X \setminus D$是连通的，证明同@lem:unfm-potential。所以由@prop:unfm-maximum，该断言成立，除非处处有$\omega = 1$。假设$\omega = 1$。我们来构造小截断。取$r < r_1 < r_2 < R$、一个紧集$K$以及$0 < \varepsilon < \frac{1}{2}$。在$X \setminus \operatorname{int} D$的紧子集上收敛是一致的。所以存在包含$K$的$\Omega = \Omega_n$，使得当$r \leq |z| \leq r_2$时，$w = \omega_\Omega$在$K \setminus D$上满足$w \geq 1 - \varepsilon$。令
$$ \chi = 1 \text{ on } D , \qquad \chi = \beta(w) \text{ on } \Omega \setminus D , \qquad \chi = 0 \text{ on } X \setminus \Omega . $$
则$\chi = 1$在$K$上成立，且在$|z| \leq r_2$时，并在$\partial \Omega$附近有$\chi = 0$，其中$w$趋于$0$。所以$\chi$光滑且支集紧致。

设$\varphi \colon X \to [0, 1]$光滑，在$|z| \leq r_1$处有$0$，在$\{ |z| < r_2 \}$之外有$1$，并令$\mathrm{B}(t) = \int_0^t \beta'(s)^2 \, ds$。则$\mathrm{B}(t) = 0$在$t \leq \frac{1}{8}$时成立，$\mathrm{B}(t) = \mathrm{B}(1) \leq c^2$在$t \geq \frac{1}{2}$时成立。在$\Omega \setminus D$上满足$\varphi \neq 1$的地方，有$\beta'(w) = 0$。形式$\varphi \, \mathrm{B}(w) \star dw$在$\Omega \setminus D$内有紧支集，且$d \star dw = 0$。由斯托克斯定理
$$ \| d\chi \|^2 = \int \varphi \, \beta'(w)^2 \, dw \wedge \star dw = - \int \mathrm{B}(w) \, d\varphi \wedge \star dw = - \mathrm{B}(1) \int d\varphi \wedge \star dw , $$
因为在$d\varphi$的支集上有$w \geq \frac{1}{2}$。现在$d\varphi \wedge \star dw = d(w - 1) \wedge \star d\varphi$，再由斯托克斯定理
$$ \| d\chi \|^2 = \mathrm{B}(1) \int (w - 1) \, d \star d\varphi \leq c^2 \varepsilon \int_{r_1 \leq |z| \leq r_2} |\Delta \varphi| \, dx \, dy . $$ {#eq:unfm-cutoff-energy}
$\varphi$的选择只取决于$r_1$和$r_2$，不取决于$K$和$\varepsilon$。因此$\| d\chi \|$可以小到任意程度，于是$X$的截断值很小，矛盾。

一个族的上界。设$q$为$\omega$在圆$|z| = r'$上的最大值。由命题$q < 1$。设$v \in \mathcal{F}_p$，设$M$在其在圆$|z| = r$上的最大值，且设$\Omega = \Omega_n$包含一个紧集，其外部$v = 0$成立。由$\Omega \setminus D$上的比较原理，$v \leq M \omega_\Omega \leq M \omega$在该处成立。因此$v \leq M q$对$|z| = r'$成立。对每个$\eta > 0$，函数$v + \log |z| + \eta \log(|z|/r')$在$0 < |z| < r'$下是亚调和的。它在$p$处趋于$- \infty$，且在$|z| = r'$上不超过$M q + \log r'$。由比较原理，结合$\eta \to 0$，
$$ v + \log |z| \leq M q + \log r' \qquad (0 < |z| \leq r') . $$ {#eq:unfm-green-bound}
在满足$|z| = r$和$v = M$的点处，这给出$M + \log r \leq M q + \log r'$，所以
$$ M \leq M_0 = \frac{\log(r'/r)}{1 - q} . $$

*包络线。* 集合$\mathcal{F}_p$是连通集$X \setminus \{ p \}$上的佩龙族。由上界可知，其包络线$G$在$|z| = r$上有界，因此由@thm:unfm-perron知其为调和函数。函数$\max(0, \log(R/|z|))$经$0$延拓后属于$\mathcal{F}_p$。由@eq:unfm-green-bound可得$\log R \leq G + \log |z| \leq M_0 q + \log r'$在$p$附近成立。所以$k = G + \log |z|$在$0 < |z| < r$上是有界的且为调和函数。令$k_1$为在$|z| < r$上与圆周上取值相同的调和函数。对$\eta > 0$，比较原理给出$|k - k_1| \leq - \eta \log(|z|/r)$，故$k = k_1$，且$G$在$p$处有对数奇点。我们有$G \geq 0$，且$G$非常数，因此由@prop:unfm-maximum得$G > 0$。

*最小的函数。* 设$h$是$X \setminus \{ p \}$上的正调和函数，在$p$处有对数极点，并设$v \in \mathcal{F}_p$和$\eta > 0$。函数$v - (1 + \eta) h$当$p$时趋于$- \infty$，且在某个紧集外为负。对充分大的$n$，在$\Omega_n \setminus \{ p \}$上由比较原理，它至多为$0$。令$\eta \to 0$得$v \leq h$。所以$G \leq h$，且$G = G_p$。
:::

由@prop:unfm-compact-no-green可知，紧致曲面没有格林函数，$\mathbb{C}$和$\mathbb{C} \setminus \{ 0, 1 \}$也没有。许多书籍称$X$在存在格林函数时为双曲型，在不紧致且不存在格林函数时为抛物型。本书不采用这些术语。在本卷中，“双曲型”指$X$被单位圆盘覆盖，第9.6节表明$\mathbb{C} \setminus \{ 0, 1 \}$在此意义上是双曲型的。

::: check chk:unfm-green
1. 求$H$在点$i$处有极点的格林函数。
2. 由@eq:unfm-green-disc证明$G_a(b) = G_b(a)$。
3. 设$X \subset \mathbb{C}$为有界区域。证明$X$存在格林函数，无需计算它。
:::
