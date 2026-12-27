---
title: 具有给定平均值的环路
---

假设一个导数必须保持在集合$\Omega$中，并且我们希望它在$\Omega$之外平均看起来像向量$g$。那么我们需要$\Omega$中一个平均值为$g$的环路。这样的环路何时存在？它能否光滑地依赖于参数？

## 环路的平均值

$\mathbb{R}^n$中的*环路*是指一个连续映射$\gamma \colon \mathbb{R} \to \mathbb{R}^n$，满足$\gamma(s + 1) = \gamma(s)$。它从$\gamma(0)$出发，其*平均值*为$\overline{\gamma} = \int_0^1 \gamma(s) \, ds$。对于集合$S \subseteq \mathbb{R}^n$，我们用$\operatorname{conv} S$表示它的凸包。

$\Omega$中环路的平均值位于$\operatorname{conv} \Omega$中。否则会有一个超平面把它与开凸集$\operatorname{conv} \Omega$分开。所以存在线性函数$\ell$，使得对所有$w \in \operatorname{conv} \Omega$都有$\ell(\overline{\gamma}) \geq \ell(w)$，并且由于该集合是开集，这里取$>$。于是$\ell(\overline{\gamma}) - \ell(\gamma(s)) > 0$在$[0, 1]$上的积分是正的，但它是$0$。环路也只能位于$\Omega$的一个连通分支中。本节的结论是：没有其他条件。

::: example ex:hpri-line-complement (围绕一条线)
设$\Omega \subset \mathbb{R}^3$为第三轴的补集。环路
$$ \gamma(s) = (\cos 2\pi s, \ \sin 2\pi s, \ 5 \cos 2\pi s) $$
位于$\Omega$，因为前两个坐标在单位圆上。它从$(1, 0, 5)$开始，其均值为$\mathbf{0}$，是轴上的一个点。$\Omega$的凸包是$\mathbb{R}^3$。由下述引理可知，$\mathbb{R}^3$中的每一个点都是$\Omega$中从$(1, 0, 5)$出发的一个循环的均值。

平面在$\mathbb{R}^3$中的补集则不同。它有两个连通分支，每个都是凸的。所以它里面任何环路的平均值都不在平面上。@fig:hpri-loop展示了一个在平面内有洞的集合。
:::

::: figure fig:hpri-loop {fig=g9-hpri-loop width=0.95}
平面内有洞的集合$\Omega$，其中$g$位于一个洞里。(a) 一条从$b$出发、经过$\Omega$中三点的路径，且三角形内部包含$g$。环路沿此路径去再返回。(b) 改变环路的速度：粗的部分走得慢。现在环路的平均值为$g$。
:::

图展示了这个计划。首先我们找到一个绕$g$的环路。然后改变它的速度：如果环路在某点附近停留的时间更长，平均值就移向该点。如果$g$位于$\operatorname{conv} \gamma(\mathbb{R})$的内部，则环路$\gamma$*环绕*$g$。如果一个环路包含一个环绕$g$的环路作为一部分，那么它也环绕$g$。这就是为什么不同参数的环路可以粘合在一起。

::: example ex:hpri-slow (改变速度)
环路$\gamma(s) = e^{2\pi i s}$环绕开单位圆盘中的每个$g$。设$0 \leq a < 1$和$\varphi(s) = 1 + a \cos 2\pi s$。这是$[0, 1]$上的一个正密度，其积分为$1$，并且
$$ \int_0^1 \gamma \varphi \, ds = \int_0^1 (\cos 2\pi s + i \sin 2\pi s)(1 + a \cos 2\pi s) \, ds = \frac{a}{2} . $$
设$F(s) = \int_0^s \varphi$。环路$\gamma \circ F^{-1}$经过同样的点，代换$s = F(\sigma)$表明其平均值为$a/2$。用其他密度，我们能到达圆盘中的其他所有点。
:::

## 引理

对$\Omega \subseteq X \times \mathbb{R}^n$和$x \in X$，设$\Omega_x = \{w : (x, w) \in \Omega\}$为在$x$处的*切片*。

::: lemma lem:hpri-loop (具有给定平均值的环路) {lean="none: Mathlib has convex hulls and integrals over an interval, but no lemma on families of loops; the Lean project on the sphere eversion has one outside of Mathlib"}
设$X$为无边界流形，且$\Omega \subseteq X \times \mathbb{R}^n$为开集。设$b, g \colon X \to \mathbb{R}^n$为光滑映射。对每个$x \in X$，令$b(x) \in \Omega_x$，并令$g(x) \in \operatorname{conv} \Omega_x^b$，其中$\Omega_x^b$是$\Omega_x$的包含$b(x)$的连通分支。设$C \subseteq X$为闭集，且在$C$的一个邻域上有$g = b$。

则存在光滑映射$\gamma \colon X \times \mathbb{R} \to \mathbb{R}^n$，记作$\gamma_x(s)$，使得对每个$x$

1. $\gamma_x$是$\Omega_x^b$中的环路，满足$\gamma_x(0) = b(x)$和$\overline{\gamma_x} = g(x)$；
2. $\gamma_x$在$C$的一个邻域内对所有$x$保持常数，等于$b(x)$。
:::

::: proof
*计划。* 我们在每个点附近构造一个环绕$g(x)$的环路（第一步）。通过粘合得到$X$上的一个族（第二步）。通过改变速度修正平均值（第三步）。在$C$附近环路很小，最后我们把它们收缩（第四步）。

*在$C$附近做准备。* 设$V$为$C$的一个开邻域，且在$V$上有$g = b$。选取$C$的一个闭邻域$C' \subseteq V$。

*第一步，在一点附近。* 设$x_0 \in X$。我们构造$x_0$的一个开邻域$U$和一个光滑映射$\Gamma \colon U \times [0, 1] \times \mathbb{R} \to \mathbb{R}^n$，使得$\Gamma_x^\tau = \Gamma(x, \tau, \cdot)$是$\Omega_x^b$中的环路，且在$\mathbb{Z}$附近等于$b(x)$。环路$\Gamma_x^0$保持不变，且$\Gamma_x^1$环绕$g(x)$。

由于$\Omega_{x_0}^b$是开集，它的凸包也是开集。所以该凸包包含一个以$g(x_0)$为中心的小立方体。立方体的每个顶点都是$\Omega_{x_0}^b$中有限多个点的凸组合。设$q_1, \dots, q_r$为所有这些点。则$g(x_0)$位于$\operatorname{conv}\{q_1, \dots, q_r\}$的内部。集合$\Omega_{x_0}^b$是开集且连通，因此其中有折线从$b(x_0)$出发，经过$q_1, \dots, q_r$。如果我们在每个顶点处用@eq:pou-step的步长$h$平滑地停下，这条折线就变成光滑路径$\kappa \colon [0, 1] \to \Omega_{x_0}^b$。设$\beta \colon \mathbb{R} \to [0, 1]$为光滑函数，周期为$1$，在$\mathbb{Z}$附近等于$0$，并且满足$\beta(1/2) = 1$。令
$$ \Gamma_x^\tau(s) = \kappa(\tau \beta(s)) + b(x) - b(x_0) . $$ {#eq:hpri-there-and-back}
当$x = x_0$且$\tau = 1$时，该环路经过$\kappa$并返回。取值集合$\kappa(\tau\beta(s))$是紧的，而$\Omega$是开集。因此对$U$这个邻域内的$x$，$\Gamma_x^\tau$的所有值都在$\Omega_x$中。它们也在$\Omega_x^b$中，因为把$\tau$减小到$0$就能把它们连接到$b(x)$。环路$\Gamma_x^1$经过点$q_i + b(x) - b(x_0)$，而当$x$接近$x_0$时，$g(x)$位于这些点的凸包内部。

我们如下选取$U$。如果$x_0 \notin V$，令$U \cap C' = \varnothing$。如果$x_0 \in V$，令$U \subseteq V$。此时$g(x_0) = b(x_0)$，并且我们取$\kappa$在以$b(x_0)$为中心的小球内。对小的$U$，所有环路$\Gamma_x^\tau$都位于一个以$b(x)$为中心、包含于$\Omega_x$的球内。我们称这些环路为*小环路*。

*第二步：用一个族覆盖 $X$。* 第一步的邻域 $U$ 覆盖了 $X$。设 $(\psi_i)$ 是这组覆盖的从属光滑单位分解。支撑集是局部有限的，因此只有可数多个 $\psi_i$ 不恒等于 $0$，我们用 $i = 1, 2, \dots$ 把它们编号。集合 $W_i = \{x : \psi_i(x) = \max_j \psi_j(x)\}$ 是闭集，覆盖 $X$，并且在 $W_i$ 上有 $\psi_i > 0$。由 @prop:pou-cutoff 知，存在光滑的 $\chi_i \colon X \to [0, 1]$，在 $W_i$ 上满足 $\chi_i = 1$，且其支撑集包含在开集 $\{\psi_i > 0\} \subseteq U_i$ 内。这些支撑集也是局部有限的。设 $\Gamma_{i,x}^\tau$ 为 $U_i$ 上的环路。定义 $\gamma_x(0) = b(x)$，并且
$$ \gamma_x(s) = \Gamma_{i,x}^{\chi_i(x)}(2^i s - 1) \qquad \text{for } 2^{-i} \leq s \leq 2^{1 - i} \text{ and } x \in U_i , $$ {#eq:hpri-concatenation}
当 $x \notin U_i$ 时，对这些 $s$ 有 $\gamma_x(s) = b(x)$。因此，环路 $\gamma_x$ 先停留一会儿，然后依次跑过无穷多条环路，其中只有有限多条不是常值环路。以周期 $1$ 把它延拓。每一段在其端点附近都等于 $b(x)$。在 $X$ 的任一点附近，只有有限多个 $\chi_i$ 不恒等于 $0$，因此在那里当 $0 \leq s \leq \varepsilon$ 时有 $\gamma_x(s) = b(x)$。所以 $\gamma$ 是光滑的。若 $x \in W_i$，则 $\chi_i(x) = 1$，并且 $\gamma_x$ 包含环路 $\Gamma_{i,x}^1$。因此 $\gamma_x$ 环绕 $g(x)$。

*第3步：得到正确的平均值。* 我们要找光滑函数 $\varphi \colon X \times \mathbb{R} \to (0, \infty)$，其关于 $s$ 的周期为 $1$，使得
$$ \int_0^1 \varphi_x(s) \, ds = 1 \quad \text{and} \quad \int_0^1 \gamma_x(s) \varphi_x(s) \, ds = g(x) \qquad \text{for each } x . $$ {#eq:hpri-density}
假设这样的函数已经找到。设 $F_x(s) = \int_0^s \varphi_x$。则 $(x, s) \mapsto (x, F_x(s))$ 是 $X \times \mathbb{R}$ 的微分同胚，满足 $F_x(s + 1) = F_x(s) + 1$ 和 $F_x(0) = 0$。把 $\gamma_x$ 换成 $\gamma_x \circ F_x^{-1}$。这是一条经过同样一些点、起点也相同的环路，其平均值为 $\int_0^1 \gamma_x \varphi_x = g(x)$。

*点 $x_0$ 附近的密度。* 如第1步那样，存在有限多个数 $s_1, \dots, s_r$，使得 $g(x_0)$ 位于点 $\gamma_{x_0}(s_i)$ 的凸包内部。对每个 $i$，取一个光滑密度 $\varphi_i > 0$，其周期为 $1$，满足 $\int_0^1 \varphi_i = 1$，且绝大部分质量集中在 $s_i$ 附近。令 $z_i(x) = \int_0^1 \gamma_x \varphi_i$。如果质量足够集中，则 $g(x_0)$ 仍位于 $\operatorname{conv}\{z_1(x_0), \dots, z_r(x_0)\}$ 的内部。我们需要在 $x_0$ 附近取光滑函数 $\lambda_i > 0$，满足 $\sum \lambda_i = 1$ 和 $\sum \lambda_i z_i = g$。于是 $\varphi_x = \sum \lambda_i(x) \varphi_i$ 具有性质 @eq:hpri-density。

在 $x_0$ 处，这样的数是存在的。设 $e$ 为 $z_i(x_0)$ 的平均值。对充分小的 $\varepsilon > 0$，点 $g(x_0) + \varepsilon (g(x_0) - e)$ 仍在凸包内。于是 $g(x_0)$ 等于这一点乘以 $\frac{1}{1 + \varepsilon}$ 再加上 $\frac{\varepsilon}{1 + \varepsilon} e$，且该组合的所有权重 $\lambda_i^0$ 都是正的。现在设 $L(x)$ 是以 $r$ 个列向量 $(z_i(x), 1) \in \mathbb{R}^{n+1}$ 构成的矩阵。点 $z_i(x_0)$ 不在一个超平面内，所以 $L(x_0)$ 的秩为 $n + 1$，并且当 $x$ 在 $x_0$ 附近时 $L(x)L(x)^{\mathsf{T}}$ 可逆。向量
$$ \lambda(x) = \lambda^0 + L(x)^{\mathsf{T}} \bigl( L(x) L(x)^{\mathsf{T}} \bigr)^{-1} \Bigl( \bigl( g(x), 1 \bigr) - L(x) \lambda^0 \Bigr) $$ {#eq:hpri-weights}
关于 $x$ 是光滑的，它满足 $L(x)\lambda(x) = (g(x), 1)$，且 $\lambda(x_0) = \lambda^0$。因此它的各个分量在 $x_0$ 附近取正值。

*覆盖 $X$ 的密度。* 条件 @eq:hpri-density 和 $\varphi_x > 0$ 是凸的：若两个密度在 $x$ 处满足这些条件，则它们的任一凸组合也满足。因此，我们用 $X$ 上的光滑单位分解把局部密度粘合起来。

*第4步：$C$ 附近。* 与 $C'$ 相交的邻域 $U_i$ 都包含在 $V$ 内。因此对 $x \in C'$，$\gamma_x$ 的每一段都是小环路，且 $\gamma_x$ 的每一点都落在某个球内，球心 $b(x)$ 位于 $\Omega_x$ 中。设 $\theta \colon X \to [0, 1]$ 光滑，在 $C$ 附近等于 $1$，且其支撑集包含在 $C'$ 的内部。把 $\gamma_x$ 换成 $b(x) + (1 - \theta(x)) (\gamma_x - b(x))$。对 $x \notin C'$，什么也不变。对 $x \in C'$，新环路留在这些球内，因此在 $\Omega_x^b$ 中。它的平均值是 $b(x) + (1 - \theta(x))(g(x) - b(x)) = b(x) = g(x)$。它在 $C$ 附近是常数。
:::

看看凸性条件起了什么作用。在第2步中，我们不能对环路取凸组合，因为 $\Omega_x$ 不是凸的。所以我们把各条环路首尾相接。在第3步中，环路固定不变，只有速度在变，这时可以取平均。

::: check chk:hpri-loops
1. 在 $\Omega = \mathbb{C} \setminus \{0\}$ 中，是否存在从 $1$ 出发、平均值为 $10$ 的环路？请给出一个。
2. 设 $\Omega = \{w \in \mathbb{R}^2 : |w| > 1\}$。在 $\Omega$ 中，哪些点可以作为环路的平均值？
3. 在第2步中，为什么环路 @eq:hpri-concatenation 要用到数 $\chi_i(x)$，而不只用环路 $\Gamma_{i,x}^1$？
:::
