---
title: 正性
---

在$\mathbb{R}^n$上，$e^{t\Delta} f = K_t * f$，其中$K_t$是@def:fpde-heat-kernel的正高斯核。对一般的开集没有核公式，我们从形式直接读出正性。

设$\mathcal{H} = L^2(X, \mu)$，其中$\mu$是$\sigma$-有限的。有界$T$若由$f \ge 0$可推出几乎处处$T f \ge 0$，则称其为保正的。则$T$把实函数$f = f^+ - f^-$映为实函数，且$|T f| \le T |f|$，因为对可数稠密集中的$\theta$有$\operatorname{Re}(e^{i\theta} T f) = T \operatorname{Re}(e^{i\theta} f) \le T |f|$。这类算子的范数极限也是保正的。

::: theorem thm:qfrm-beurling-deny (Beurling–Deny准则)
设$A \ge m$在$L^2(X, \mu)$上为自伴算子，其闭形式为$q$。下列条件等价。

1. $e^{-tA}$对每个$t > 0$都是保正的。
2. 如果$u \in Q(q)$，那么$|u| \in Q(q)$和$q(|u|) \le q(u)$。
3. $(\lambda + A)^{-1}$对每个$\lambda > -m$都是保正的。
:::

第2部分是**Beurling–Deny准则**（@fig:qfrm-beurling-deny）。

::: proof
将$A$换成$A - m$使$e^{-tA}$乘以$e^{tm}$，使$\lambda$平移，并在第2部分两边减去$m \lVert u \rVert^2 = m \lVert |u| \rVert^2$，所以可设$m = 0$。

1 推出 2。设 $P_t = e^{-tA}$ 和 $q_t(u) = \frac1t \langle u, (1 - P_t) u \rangle$。由于 $\langle u, P_t u \rangle$ 是实数且 $|P_t u| \le P_t |u|$，
$$ \langle u, P_t u \rangle \le \int |u| \, |P_t u| \, d\mu \le \langle |u|, P_t |u| \rangle , $$
所以由@eq:qfrm-form-limit，对$u \in Q(q)$有$q_t(|u|) \le q_t(u) \le q(u)$；当$t \to 0$时，同一等式给出$|u| \in Q(q)$和$q(|u|) \le q(u)$。

*2推出3。* 设$\lambda > 0$，$f \ge 0$且$u = (\lambda + A)^{-1} f$。闭形式$p = q + \lambda \lVert \cdot \rVert^2$的算子是$\lambda + A$，所以对$v \in Q(q)$有$p(v, u) = \langle v, f \rangle$，且
$$ J(v) = p(v) - 2 \operatorname{Re} \langle f, v \rangle = p(v - u) - p(u) . $$
由于$p(w) \ge \lambda \lVert w \rVert^2$，$u$是$J$在$Q(q)$上的唯一最小值点。由第2部分得$p(|u|) \le p(u)$，又因为$f \ge 0$，所以$\operatorname{Re} \langle f, u \rangle \le \langle f, |u| \rangle$。于是$J(|u|) \le J(u)$，从而$|u| = u$，进而$u \ge 0$。

*3 蕴含 1。* 由@prop:ston-euler可知，算子$(1 + \frac tn A)^{-n} = (\frac nt)^n (\frac nt + A)^{-n}$保持正性，并且在范数意义下趋于$e^{-tA}$。
:::

::: figure fig:qfrm-beurling-deny {fig=n12-qfrm-beurling-deny width=0.95}
两个函数$u$在$H_0^1(0, 1)$中的情形及其模，以及能量$\int |u'|^2$。（a）$u = \sin 2\pi x$：$|u|$在$\frac12$处有角点，且具有相同的能量$2\pi^2$。（b）$u = \sin(\pi x) e^{2\pi i x}$，由其实部和虚部表示：$|u| = \sin \pi x$的能量为$\pi^2 / 2$，小于$q(u) = 5\pi^2 / 2$。
:::

## 狄利克雷拉普拉斯算子

对于$-\Delta_U$，我们需要$|u| \in Q_U$，而下面的控制关系还需两个事实。证明中用到@eq:qfrm-cutoff的截断$G_\varepsilon$。

::: lemma lem:qfrm-lattice (形式域的格)
设$U \subset \mathbb{R}^n$为开集。

1. 如果$u \in Q_U$，那么$|u| \in Q_U$和$\int |\nabla |u||^2 \le \int |\nabla u|^2$。
2. 若$u \in H^1(\mathbb{R}^n)$在$U$的紧子集外恒为零，则$u \in Q_U$。若$u \in H^1(\mathbb{R}^n)$为实值且连续，并具有有界支撑，且$u = 0$在$U$外成立，则同样成立。
3. 如果$u \in Q_U$，$w \in H^1(\mathbb{R}^n)$和$0 \le w \le |u|$，那么$w \in Q_U$。
:::

::: proof
*第一部分.* 对于 $u \in C_c^\infty(U)$ 和 $\varepsilon > 0$，$g = (|u|^2 + \varepsilon^2)^{1/2} - \varepsilon \in C_c^\infty(U)$ 包含 $\nabla g = \operatorname{Re}(\bar u \nabla u) / (|u|^2 + \varepsilon^2)^{1/2}$，因此包含 $|\nabla g| \le |\nabla u|$，且 $g \to |u|$ 与 $\varepsilon \to 0$ 一致。根据 @prop:qfrm-lower-semicontinuous，$|u| \in Q_U$ 与 $q_U(|u|) \le q_U(u)$ 相关。对于一般的 $u$，取 $u_k \in C_c^\infty(U)$ 与 $u_k \to u$ 的范数形式。则 $|u_k| \to |u|$ 属于 $L^2$ 和 $q_U(|u_k|) \le q_U(u_k) \to q_U(u)$，且同样的命题成立。

*第二部分.* 对于一个光滑化函数$\varphi_\delta$和小的$\delta$，$\varphi_\delta * u \in C_c^\infty(U)$，以及$\hat \varphi_\delta \hat u \to \hat u$，在$L^2((1 + |\xi|^2) \, d\xi)$中由控制收敛定理可得，因此$u \in Q_U$。对于第二个结论，我们首先证明$G_\varepsilon(u) \in H^1$成立，其中$\nabla G_\varepsilon(u) = G_\varepsilon'(u) \nabla u$。令$u_k = \varphi_{1/k} * u$，它在$H^1$中趋于$u$，且对某个子列几乎处处收敛。则$G_\varepsilon(u_k) \to G_\varepsilon(u)$在$L^2$中成立，且
$$ G_\varepsilon'(u_k) \nabla u_k - G_\varepsilon'(u) \nabla u = G_\varepsilon'(u_k) (\nabla u_k - \nabla u) + (G_\varepsilon'(u_k) - G_\varepsilon'(u)) \nabla u \to 0 $$
在$L^2$中，第二项由控制收敛定理处理；对$G_\varepsilon(u_k) \partial_j \varphi$分部积分并取极限。现在$G_\varepsilon(u)$在紧集$\{ |u| \ge \varepsilon \} \subset U$之外为零，所以结合$q_U(G_\varepsilon(u)) \le \int |\nabla u|^2$可得$G_\varepsilon(u) \in Q_U$，且$G_\varepsilon(u) \to u$在$L^2$中成立。由@prop:qfrm-lower-semicontinuous得$u \in Q_U$。

*第三部分.* 将$u_k \in C_c^\infty(U)$与$u_k \to u$以范数形式相乘，并取$z_k = \min(w, |u_k|) = \frac12 (w + |u_k| - |w - |u_k||)$。由第1部分对$\mathbb{R}^n$，得$z_k \in H^1(\mathbb{R}^n)$与$\lVert \nabla z_k \rVert \le \lVert \nabla w \rVert + \lVert \nabla u_k \rVert$，有界，且由第2部分得$z_k \in Q_U$。由于$|\min(w, a) - \min(w, b)| \le |a - b|$，$z_k \to \min(w, |u|) = w$在$L^2$中成立，且@prop:qfrm-lower-semicontinuous得出$w \in Q_U$。
:::

由第1部分和@thm:qfrm-beurling-deny，$e^{t\Delta_U}$对每个开集$U$都保持正性。

::: proposition prop:qfrm-domination (热算子的主导性)
设$U \subset V$为开集，$f \in L^2(U)$经$0$扩展至$V$，且$t > 0$。则在$V$上几乎处处有，
$$ |e^{t\Delta_U} f| \le e^{t\Delta_V} |f| \le K_t * |f| , $$
其中$e^{t\Delta_U} f$在$U$外按$0$延拓，$K_t$是@def:fpde-heat-kernel的热核。
:::

::: proof
*预解式。* 设$\lambda > 0$，$f \ge 0$，$u = (\lambda - \Delta_U)^{-1} f \ge 0$，$v = (\lambda - \Delta_V)^{-1} f \ge 0$（@thm:qfrm-beurling-deny）。令$p(w) = \int |\nabla w|^2 + \lambda \lVert w \rVert^2$，则$u$和$v$分别是$J(w) = p(w) - 2 \operatorname{Re} \langle f, w \rangle$在$Q_U$上和$Q_V \supset Q_U$上的唯一最小值点（@prop:qfrm-domain-inclusion）。由于$0 \le \min(u, v) = \frac12 (u + v - |u - v|) \le u$，@lem:qfrm-lattice的第3部分说明它在$Q_U$中，第1部分说明$\max(u, v) = \frac12 (u + v + |u - v|)$在$Q_V$中。由平行四边形法则和第1部分，
$$ p(\min(u, v)) + p(\max(u, v)) = \tfrac12 \big( p(u + v) + p(|u - v|) \big) \le \tfrac12 \big( p(u + v) + p(u - v) \big) = p(u) + p(v) , $$
而线性项相加得到 $\langle f, u \rangle + \langle f, v \rangle$。因此 $J(\min(u, v)) + J(\max(u, v)) \le J(u) + J(v)$，结合 $J(\min(u, v)) \ge J(u)$ 和 $J(\max(u, v)) \ge J(v)$ 可推出 $\min(u, v) = u$，即 $u \le v$。

*热算子。* 以$R_U = (\lambda - \Delta_U)^{-1}$和$R_V = (\lambda - \Delta_V)^{-1}$，以及$0 \le g \le h$和$g$在$U$上支撑，可得$R_U g \le R_V g \le R_V h$，因此$R_U^k f \le R_V^k f$对$f \ge 0$成立。取$\lambda = k/t$，令$k \to \infty$：@prop:ston-euler得出$e^{t\Delta_U} f \le e^{t\Delta_V} f$。对于复数$f$，有$|e^{t\Delta_U} f| \le e^{t\Delta_U} |f| \le e^{t\Delta_V} |f|$。第二个不等式是$(V, \mathbb{R}^n)$这对的首个不等式，因为$e^{t\Delta_{\mathbb{R}^n}}$是$e^{-4\pi^2 t |\xi|^2}$乘以@prop:spub-laplacian，而这正是$K_t$（@def:fpde-heat-kernel）的变换，因此由@thm:fpde-heat的第一部分得$e^{t\Delta_{\mathbb{R}^n}} |f| = K_t * |f|$。
:::

设$(0, \pi)$（@ex:spub-heat-interval）的连续核为$p_t(x, y)$，$f \ge 0$集中在$y$附近时得$0 \le p_t(x, y) \le K_t(x - y)$（@fig:qfrm-heat-domination）。

::: figure fig:qfrm-heat-domination {fig=n12-qfrm-heat-domination width=0.95}
$(0, \pi)$（实线）的狄利克雷热核 $p_t(x, \pi/4)$ 和自由核 $K_t(x - \pi/4)$（虚线），对应于 $t = 0.05$、$0.2$ 和 $0.5$。热量通过两端流失：$\int_0^\pi p_t(x, \pi/4) \, dx$ 等于 $0.99$、$0.79$ 和 $0.55$，而自由核保持积分 $1$。
:::

::: pitfall
并非每一个闭形式都成立。在闭子空间$\{ u \in H^1(0, 1) : u(1) = -u(0) \}$（@eq:ubd-sup-bound）上取$q(u) = \int_0^1 |u'|^2$。若$u(0) = 1$，则$|u|$不在其中。该算子的特征值为$(2j + 1)^2 \pi^2$，对应的特征函数为$\cos (2j+1)\pi x$和$\sin (2j+1)\pi x$。当$f = \chi_{(0, 1/2)}$且$t$较大时，$e^{-tA} f \approx \frac{2}{\pi} e^{-\pi^2 t} (\cos \pi x + \sin \pi x)$，其在$x = 1$附近为负。
:::

::: check chk:qfrm-positivity
1. 证明：对所有正性保持的自伴算子$T$，若$\lVert T \rVert \le 1$，则$\langle |u|, (1 - T) |u| \rangle \le \langle u, (1 - T) u \rangle$。
2. 设$u \in C^1[0, 1]$为实数且仅有有限个零点。证明$|u| \in H^1(0, 1)$成立，其中$\int_0^1 |(|u|)'|^2 = \int_0^1 |u'|^2$。
:::
