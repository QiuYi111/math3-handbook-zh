---
title: 练习
---

::: exercise exr:qfrm-multiplication {level=1}
设$\mu$在$X$上是 σ-有限的，且$g \ge 0$可测。设$q(u) = \int g |u|^2 \, d\mu$定义在$Q(q) = \{ u \in L^2 : g^{1/2} u \in L^2 \}$上。证明$q$是闭的，且其算子在最大定义域$\{ u : g u \in L^2 \}$上是$M_g$。证明$C = \{ u \in L^2 : u = 0 \text{ where } g > n, \text{ for some } n \}$是形式芯。
:::

::: exercise exr:qfrm-c1-closure {level=1}
设$q(u) = \int_0^1 |u'|^2$在$C^1[0, 1] \subset L^2(0, 1)$上。证明$q$是可闭的，其闭包是@ex:qfrm-interval-forms的形式$q_N$，因此其算子是 Neumann 算子。证明$q$限制在$\{ u \in C^1[0, 1] : u(0) = u(1) = 0 \}$上的闭包为$q_D$。
:::

::: exercise exr:qfrm-half-line-friedrichs {level=1}
设$S = -\frac{d^2}{dx^2}$在$C_c^\infty(0, \infty) \subset L^2(0, \infty)$上。证明$S \ge 0$，$q_S$的闭包的形式域为$\{ u \in H^1(0, \infty) : u(0) = 0 \}$，且$S$的 Friedrichs 延拓是第 4 章的算子$A_D^{+}$。哪个非负延拓满足 Neumann 条件$u'(0) = 0$？它的形式是什么？
:::

::: exercise exr:qfrm-robin-large {level=1}
设$\lambda_1(h)$是@ex:qfrm-interval-forms中 Robin 算子的第一特征值。由形式证明$\lambda_1(h)$随$h \ge 0$增大而增大，且不超过$\pi^2$。偶特征函数$\cos k (x - \frac12)$导出方程$k \tan \frac k2 = h$。令$k = \pi - \delta$，并证明
$$ \lambda_1(h) = \pi^2 - \frac{4\pi^2}{h} + O(h^{-2}) \qquad (h \to \infty) . $$
当$h = 10$时与$6.9047$比较，当$h = 100$时与$9.4865$比较。
:::

::: exercise exr:qfrm-lsc-weak {level=2}
用弱紧性代替凸组合，再证明一次@prop:qfrm-lower-semicontinuous。设$q$是闭的，下有界，下界为$m$；设$u_n \to u$∈$\mathcal{H}$，且$\liminf q(u_n) = c < \infty$。取子列使$q(u_n) \to c$，且在形式范数下有界；用希尔伯特空间$Q(q)$中@thm:wtop-reflexive-ball的第 2 部分找到弱极限$v$。证明$v = u$，并用@cor:wtop-lower-semicontinuous得到$Q(q)$的范数。然后证明逆命题：下半连续的形式是闭的。
:::

::: exercise exr:qfrm-domain-inclusion {level=2}
证明@prop:qfrm-domain-inclusion。证明用$0$延拓将$C_c^\infty(U)$映入$C_c^\infty(V)$，且在$H^1(\mathbb{R}^n)$中范数相同，然后取闭包。再用@thm:qfrm-representation的第 1 部分。还要证明：$\inf \sigma(-\Delta_U)$是$U$的递减函数，即$U \subset V$给出该不等式，且对$U \ne V$等号可以成立。
:::

::: exercise exr:qfrm-neumann-box {level=2}
证明@prop:qfrm-neumann-box。第 1 部分化归到一个区间，并用周期为$2a$的偶延拓。第 2 部分令$k_j \ge 1$，令$s_{k,j}$为$c_k$，其中因子$\cos(k_j \pi x_j / a_j)$换成$\sin(k_j \pi x_j / a_j)$。证明$\langle s_{k,j}, \partial_j u \rangle = -(k_j \pi / a_j) \langle c_k, u \rangle$对$u \in H^1(R)$成立，且以$s_{k,j}$和$k_j \ge 1$构成的另一组正交归一基。第 3 部分与@exr:qfrm-multiplication比较。
:::

::: exercise exr:qfrm-half-line-robin {level=2}
对实数$\alpha$，设$q(u) = \int_0^\infty |u'|^2 + \alpha |u(0)|^2$在$H^1(0, \infty)$上。证明$|u(0)|^2 \le \varepsilon \lVert u' \rVert^2 + \varepsilon^{-1} \lVert u \rVert^2$对$\varepsilon > 0$成立，并推出$q$是闭的且有下界。证明其算子是$-u''$，满足条件$u'(0) = \alpha u(0)$。当$\alpha < 0$时，证明$e^{\alpha x}$是特征函数，特征值为$-\alpha^2$，且$q(u) \ge -\alpha^2 \lVert u \rVert^2$。
:::

::: exercise exr:qfrm-form-sum {level=2}
设$q_1 \ge m_1$和$q_2 \ge m_2$是闭形式，算子分别为$A_1$和$A_2$。证明$q = q_1 + q_2$在$Q(q_1) \cap Q(q_2)$上是闭的，下有界，下界为$m_1 + m_2$。若$Q(q_1) \cap Q(q_2)$稠密，则$q$的算子是形式和$A_1 \dotplus A_2$。证明$A_1 + A_2 \subset A_1 \dotplus A_2$。设$V \ge 0$是$\mathbb{R}^n$上的可测函数，在有界集上可积。证明$-\Delta \dotplus M_V$有定义，尽管$D(-\Delta) \cap D(M_V)$可能为$\{0\}$。
:::

::: exercise exr:qfrm-ball {level=3}
设$B$是$\mathbb{R}^n$中的单位球。在$B$内放一个立方体，再在外面放一个立方体，并用@prop:qfrm-domain-inclusion和@ex:qfrm-box证明
$$ \frac{n \pi^2}{4} \le \lambda_1(B) \le \frac{n^2 \pi^2}{4} . $$
当$n = 2$时，与@ex:qfrm-disk的真值$j_{0,1}^2 \approx 5.7832$比较。哪个界更接近？为什么？
:::

::: exercise exr:qfrm-punctured-disk {level=3}
设$D$是单位圆盘，$p_k = (2^{-k}, 0)$∈$k \ge 1$，且$U = D \setminus (\{0\} \cup \{ p_k : k \ge 1 \})$是一个边界为无穷的开集。证明$Q_U = Q_D$和$-\Delta_U = -\Delta_D$。用@ex:qfrm-punctured的截断函数：先去掉$0$的一个邻域，再去掉支集中剩下的有限多个点$p_k$。
:::

::: exercise exr:qfrm-krein-zero {level=3}
设$A_K$是@ex:qfrm-krein-interval的算子。用分部积分直接证明$A_K$是对称的且$\ge 0$，并且$\ker A_K$由$1$和$x$张成。证明$A_K - z$对$z = -1$是满射，因此$A_K$是自伴的。求出所有特征值：证明奇特征函数$\sin k (x - \frac12)$需满足$\tan \frac k2 = \frac k2$，并用二分法求出第一个根$k \approx 8.9868$。
:::

::: exercise exr:qfrm-interval-positivity {level=3}
用@thm:qfrm-beurling-deny的第 2 部分和形式$q_D$证明$e^{-tA_D}$在$L^2(0, 1)$上保正。把$e^{-tA_D}$的核写成级数$2 \sum_{k \ge 1} e^{-k^2 \pi^2 t} \sin k\pi x \sin k\pi y$。为什么当$t$小时，从级数看不出它保正？当$t$大时，从第一项证明它保正。
:::

::: exercise exr:qfrm-half-square {level=3}
设$T = \{ (x, y) : 0 < y < x < \pi \}$，即正方形$W = (0, \pi)^2$中位于对角线下方的一半。证明$u = \sin x \sin 2y - \sin 2x \sin y$在$\partial T$上为零，$-\Delta u = 5 u$，且$u \ne 0$在$T$中成立。设$v$是$-\Delta_T$的特征函数，按$v(y, x) = -v(x, y)$把它延拓到$W$。证明该延拓属于$Q_W$，是$-\Delta_W$的特征函数，并推出$\lambda_1(T) = 5$。
:::

::: exercise exr:qfrm-friedrichs1934 {level=4 source=friedrichs1934}
Friedrichs 不用形式语言就构造了他的延拓 [@friedrichs1934]。设$S$是稠定对称的，且$S \ge 1$。

1. 在$D(S)$上设$[u, v] = \langle u, S v \rangle$。证明它是满足$[u, u] \ge \lVert u \rVert^2$的内积，并令$\mathcal{K}$为其完备化。
2. 证明$D(S)$到$\mathcal{H}$的包含可延拓为单射有界映射$\mathcal{K} \to \mathcal{H}$。为证单射性，设$u_n$对$[\cdot, \cdot]$是柯西列，且$u_n \to 0$∈$\mathcal{H}$，并用$[u_n, u_n] = [u_n, u_n - u_m] + \langle S u_n, u_m \rangle$。
3. 对$f \in \mathcal{H}$，设$Gf \in \mathcal{K}$满足$[w, Gf] = \langle w, f \rangle$，其中$w \in \mathcal{K}$。证明$G$在$\mathcal{H}$上有界、单射且自伴，并且$A = G^{-1}$延拓了$S$。
4. 证明$A$是@thm:qfrm-friedrichs中的算子$A_F$。
:::

::: exercise exr:qfrm-beurlingdeny1958 {level=4 source=beurlingdeny1958}
Beurling 和 Deny 研究的是对取值的收缩 [@beurlingdeny1958]。设$\mathcal{H} = L^2(X, \mu)$，并设$q \ge 0$是算子为$A$的闭形式，满足：对$u \in Q(q)$，有$\bar u \in Q(q)$和$q(\bar u) = q(u)$。假设对每个实数$u \in Q(q)$，函数$\min(u, 1)$属于$Q(q)$且$q(\min(u, 1)) \le q(u)$。

1. 设$\lambda > 0$和$f$为实数，满足$f \le 1$，并设$u = \lambda (\lambda + A)^{-1} f$。证明$u$在$Q(q)$上使$J(w) = q(w) + \lambda \lVert w - f \rVert^2$取极小。
2. 证明$J(\min(u, 1)) \le J(u)$，并推出$u \le 1$。
3. 用@prop:ston-euler证明$e^{-tA} f \le 1$对$L^2$中的实数$f \le 1$成立。若$q$还满足@thm:qfrm-beurling-deny第 2 部分的条件，则推出$0 \le f \le 1$给出$0 \le e^{-tA} f \le 1$。对本章的形式$q_D$和$q_U$检验这两个假设。
:::

::: exercise exr:qfrm-lshape-compute {level=2 compute=true}
用函数`FirstEigenvalue`的`examples/N12/forms`，计算L形区域在网格步长为$\ell = \frac18, \frac1{16}, \frac1{32}, \frac1{64}$时的第一个特征值$\lambda_\ell$。从$2^p \approx (\lambda_{2\ell} - \lambda_\ell) / (\lambda_\ell - \lambda_{\ell/2})$中估计收敛速率$p$，并与$\frac43$比较。然后进行外推：若$\lambda_\ell \approx \lambda + c \ell^p$，则证明$\lambda \approx \lambda_\ell - (\lambda_{2\ell} - \lambda_\ell) / (2^p - 1)$，并将结果与$9.6397238440$比较。对单位正方形情形也做相同处理，其中$p = 2$。
:::

::: exercise exr:qfrm-lax-milgram {level=2 lean=true}
设`V`为实希尔伯特空间，`B : V →L[ℝ] V →L[ℝ] ℝ`为有界双线性型，且满足`IsCoercive B`。这是@thm:qfrm-representation的有界情形。在Lean中使用Mathlib证明：对每一个`f : V`，存在唯一的`u : V`，使得对所有`v`都有`B u v = ⟪f, v⟫`，利用`IsCoercive.continuousLinearEquivOfBilin`及其引理`continuousLinearEquivOfBilin_apply`。
:::

## 讨论

- 向同学解释：为什么二次型比它对应的算子少需要一些导数。
- 哪些边界条件可以写成域内的形式，哪些必须是自然边界条件？
- 不借助精确值，如何仅凭有限元数值看出L形区域的角点特征？
- 项目：为带有从中心到一边中点的切口的正方形$(-1, 1)^2$构建一个`Grid`，并测量`FirstEigenvalue`的速率。哪个指数替代了$\frac23$？
