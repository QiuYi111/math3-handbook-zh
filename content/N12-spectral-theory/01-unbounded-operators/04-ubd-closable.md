---
title: 可闭算子与核
---

算子$A_c$不是闭的，但它有闭延拓。物理学中的大多数算子最初都定义在光滑函数上，之后才找到闭算子。本节讨论这种情形何时可能，以及最初的定义域可以有多小。

## 可闭算子

::: definition def:ubd-closable (可闭算子)
在$\mathcal{H}$中的算子$A$是**可闭算子**，如果它有一个闭延拓：一个闭算子$B$，满足$A \subset B$。
:::

::: proposition prop:ubd-closable-criterion (算子何时可闭)
对于算子$A$在$\mathcal{H}$中，下列条件等价。

1. $A$是可闭的。
2. 如果$x_n \in D(A)$，$x_n \to 0$和$A x_n \to y$，那么$y = 0$。
3. $\overline{\Gamma(A)}$在$\mathcal{H} \oplus \mathcal{H}$中的闭包是一个算子的图像。

则第3部分的算子是$A$的一个闭扩展，且它包含于每一个$A$的闭扩展之中。
:::

::: proof
1 推出 2。设$B$是闭的，且$A \subset B$。又设$x_n \in D(A)$，满足$x_n \to 0$和$A x_n \to y$。则$B x_n = A x_n \to y$，所以由@eq:ubd-closed-sequences对$B$，有$0 \in D(B)$和$y = B 0 = 0$。

2 蕴含 3。闭包 $G = \overline{\Gamma(A)}$ 是一个闭子空间。设 $(x, y)$ 和 $(x, y')$ 属于 $G$。存在 $x_n, x_n' \in D(A)$ 满足 $x_n \to x$、$A x_n \to y$、$x_n' \to x$ 和 $A x_n' \to y'$。于是 $x_n - x_n' \to 0$ 和 $A (x_n - x_n') \to y - y'$，因此由第 2 部分得 $y = y'$。故每个 $x$ 至多有一个 $y$ 满足 $(x, y) \in G$。令 $D$ 为那些有唯一一个 $x$ 的集合，令 $B x$ 为该 $y$。由于 $G$ 是子空间，$D$ 是子空间，且 $B$ 是线性的，故 $\Gamma(B) = G$。

3 推出 1。设$\overline{\Gamma(A)} = \Gamma(B)$。算子$B$的图像是闭的，且包含$\Gamma(A)$，所以$B$是$A$的闭延拓。

最后，为了证明等号成立，设$C$是闭集，且$A \subset C$。则$\Gamma(C)$是包含$\Gamma(A)$的闭集，因此它包含$\overline{\Gamma(A)} = \Gamma(B)$，即$B \subset C$。
:::

@exr:ubd-closable-graph不借助序列，直接从图像本身证明了同一结论。

::: definition def:ubd-closure (算子的闭包)
设$A$是可闭的。算子$A$的**闭包**是算子$\overline{A}$，其定义域为$\Gamma(\overline{A}) = \overline{\Gamma(A)}$，它是$A$由@prop:ubd-closable-criterion所生成的最小闭扩展。
:::

展开图形，当存在$x \in D(\overline{A})$，且$x_n \in D(A)$具有$x_n \to x$，$A x_n$收敛时，然后$\overline{A} x = \lim A x_n$。因此$D(\overline{A})$是$D(A)$在$\overline{A}$的图形范数下的闭包。一个闭算子是可闭的，并等于其闭包。

::: example ex:ubd-not-closable
修正 $h \in L^2(\mathbb{R})$ 与 $h \ne 0$，并令 $A f = f(0) h$ 在 $D(A) = C_c(\mathbb{R})$ 上，它在 $L^2(\mathbb{R})$ 中是稠密的，因为它包含 $C_c^\infty(\mathbb{R})$（@prop:ftr-schwartz-dense）。令 $f_n(x) = \max(0, 1 - n |x|)$，这是一个以 $1$ 为高度、位于 $[-\frac1n, \frac1n]$ 上的帐篷。则
$$ \lVert f_n \rVert_2^2 = 2 \int_0^{1/n} (1 - n x)^2 \, dx = \frac{2}{3n} \to 0 , \qquad A f_n = h \ \text{ for all } n . $$
所以$f_n \to 0$和$A f_n \to h \ne 0$，以及$A$无法由@prop:ubd-closable-criterion（@fig:ubd-not-closable）闭合。
:::

::: figure fig:ubd-not-closable {fig=n12-ubd-not-closable width=0.95}
(a) $f_n$ 对应 $n = 1, 2, 4, 8$ 的帐篷。 (b) $A$ 在 $f_n$ 的张成空间中的图形，其坐标为 $\lVert f \rVert_2$，且包含 $h$ 的倍数在 $A f$ 中。它是一条斜率为 $\sqrt{3n/2}$ 的直线，点 $(f_n, h)$ 在该直线上趋于 $(0, h)$。
:::

这个例子并非偶然。设 $\varphi$ 是定义在子空间 $D$ 上的线性泛函，且在 $\mathcal{H}$ 上无界，设 $A x = \varphi(x) h$。存在 $x_n \in D$ 满足 $\lVert x_n \rVert < \frac1n$ 和 $|\varphi(x_n)| \ge 1$，且 $y_n = x_n / \varphi(x_n)$ 满足 $y_n \to 0$ 和 $A y_n = h$。因此 $A$ 不是可闭的。

## 核心

::: definition def:ubd-core (核心)
设$A$是闭扩的。子空间$D \subset D(A)$是算子$A$的**核心**，如果限制$A|_D$的闭包是$\overline{A}$。
:::

由于总有$\overline{A|_D} \subset \overline{A}$，$D$是$D$的核心当且仅当它在$\overline{A}$的图范数下在$D(\overline{A})$中稠密。按定义，$D(A)$本身就是$\overline{A}$的一个核心。若界$\lVert A x \rVert \le c \lVert x \rVert$在一个核心上成立，则它在$D(\overline{A})$上也成立。

::: example ex:ubd-core-interval
由@ex:ubd-cc-not-closed和@exr:ubd-closure-cc可知，$C_c^\infty(0, 1)$是算子$A_{00}$的核心，该算子是在$u \in H^1(0, 1)$上的导数，满足$u(0) = u(1) = 0$。它不是$A_0$的核心：图范数通过@eq:ubd-sup-bound控制$u(1)$，因此$u(1) = 0$在极限中得以保留。事实上，$u(x) = x$属于$D(A_0)$，且对于$v \in C_c^\infty(0, 1)$，@eq:ubd-sup-bound给出$1 = |u(1) - v(1)| \le \sqrt 2 \lVert u - v \rVert_{A_0}$。
:::

在$\mathbb{R}^n$上没有边界，具有紧支集的光滑函数是拉普拉斯算子的核心。令$-\Delta$作用在
$$ D(-\Delta) = H^2(\mathbb{R}^n) = \{ u \in L^2(\mathbb{R}^n) : (1 + |\xi|^2) \hat u \in L^2 \} , $$ {#eq:ubd-laplacian-domain}
其定义域是@def:tdis-sobolev的索伯列夫空间。由@prop:tdis-sobolev-integer可知，对$u \in H^2(\mathbb{R}^n)$，有$\Delta u \in L^2$；又由@prop:fpde-laplacian-multiplier可知$\widehat{-\Delta u}(\xi) = 4\pi^2 |\xi|^2 \hat u(\xi)$，其中该式是 N8 中变换的结果。

::: proposition prop:ubd-laplacian-core (拉普拉斯算子的核心)
算子$-\Delta$在$H^2(\mathbb{R}^n)$上是闭的，其图范数等价于$H^2(\mathbb{R}^n)$的范数，并且$C_c^\infty(\mathbb{R}^n)$是它的一个核心。
:::

::: proof
根据普朗歇尔定理（@thm:plch-plancherel），
$$ \lVert u \rVert^2 + \lVert \Delta u \rVert^2 = \int_{\mathbb{R}^n} (1 + 16 \pi^4 |\xi|^4) \, |\hat u(\xi)|^2 \, d\xi . $$
因为$t = |\xi|^2$，商$(1 + 16\pi^4 t^2) / (1 + t)^2$是连续的、正的，并趋于$16\pi^4$，所以它介于两个正常数$c, C > 0$之间。因此$c \lVert u \rVert_{H^2}^2 \le \lVert u \rVert_{-\Delta}^2 \le C \lVert u \rVert_{H^2}^2$。空间$H^2(\mathbb{R}^n)$是完备的，所以$D(-\Delta)$在图范数下完备，进而由@prop:ubd-closed-graph-norm可知$-\Delta$是闭的。

下面证明$C_c^\infty(\mathbb{R}^n)$在$H^2(\mathbb{R}^n)$中稠密。首先，$\mathcal{S}(\mathbb{R}^n)$是稠密的。取$u \in H^2$和$w = (1 + |\xi|^2) \hat u \in L^2$。由@prop:ftr-schwartz-dense，存在$\psi_k \in C_c^\infty(\mathbb{R}^n)$，使得$\psi_k \to w$在$L^2$中成立。函数$\psi_k / (1 + |\xi|^2)$属于$C_c^\infty \subset \mathcal{S}$，所以存在$u_k \in \mathcal{S}(\mathbb{R}^n)$使得$\lVert u_k - u \rVert_{H^2} = \lVert \psi_k - w \rVert_2 \to 0$，并且$\hat u_k$。

其次，每一个$\varphi \in \mathcal{S}(\mathbb{R}^n)$都是$C_c^\infty$中函数的极限。设$\chi \in C_c^\infty(\mathbb{R}^n)$在球$|x| \le 1$上满足$0 \le \chi \le 1$和$\chi = 1$，且设$\varphi_R(x) = \chi(x / R) \varphi(x)$。则$\varphi_R \to \varphi$在$L^2$中由控制收敛定理（@thm:mct-dominated）得出，且
$$ \Delta \varphi_R - \Delta \varphi = \big( \chi(x/R) - 1 \big) \Delta \varphi + \frac{2}{R} \nabla \chi(x/R) \cdot \nabla \varphi + \frac{1}{R^2} (\Delta \chi)(x/R) \, \varphi . $$ {#eq:ubd-cutoff-laplacian}
每一项都在$L^2$中趋于$0$：第一项由控制收敛定理得到，另外两项则是因为$\nabla \chi$和$\Delta \chi$有界，且$\nabla \varphi, \varphi \in L^2$。因此，$\varphi_R \to \varphi$在图范数下成立。合起来，$C_c^\infty(\mathbb{R}^n)$在图范数下在$D(-\Delta)$中稠密，这正是要证的结论。
:::

@fig:ubd-core展示了$\varphi(x) = 1 / (1 + x^2)$的第二步，该步骤包含于$H^2(\mathbb{R})$中，但不包含于$\mathcal{S}(\mathbb{R})$中。@exr:ubd-graph-norm-h2求出了证明$n = 1$的最佳常数$c$和$C$。

::: figure fig:ubd-core {fig=n12-ubd-core width=0.95}
(a) $\varphi(x) = 1/(1 + x^2)$及其截断$\chi(x/R) \varphi$，其中$R = 1, 2$，而$\chi$在$[-1, 1]$上等于$1$、在$[-2, 2]$之外等于$0$。(b) $\lVert \chi(\cdot / R) \varphi - \varphi \rVert$的图范数距离$-d^2/dx^2$，采用对数坐标。它按$R^{-3/2}$的量级衰减。
:::

::: pitfall
$D(A)$的稠密子空间未必是核心，因为稠密性必须在图范数下成立。$C_c^\infty(0, 1)$在$L^2(0, 1)$中稠密，但不是$A_0$（@ex:ubd-core-interval）的核心。
:::

::: check chk:ubd-closable
1. 设$A$是可闭的。$D(\overline{A})$是否总是比$D(A)$大？
2. 为什么算子$A f = f(0) h$在@ex:ubd-not-closable中未能通过@prop:ubd-closable-criterion的第3部分？
3. $C_c^\infty(\mathbb{R})$是$M_x$在$L^2(\mathbb{R})$上的核心吗？
:::
