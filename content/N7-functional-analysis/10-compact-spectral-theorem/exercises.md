---
title: 练习
---

::: exercise exr:cst-kernel-quadratic {level=1}
设$T$为作用于$L^2[0, 1]$上的积分算子，其核为$x^2 + y^2$。

1. 证明$T$的值域由$1$和$x^2$张成，并求出$T$的两个非零特征值及其对应的特征函数。
2. 验证特征值之和为 $\int_0^1 k(x, x) \, dx$，其平方和为 $\lVert k \rVert_{L^2}^2$。
3. $k$是否是Mercer核？
:::

::: exercise exr:cst-hs-volterra {level=1}
由核 $1 - \max(x, y)$计算 $\lVert V^* V \rVert_{\mathrm{HS}}$，并推导出 $\sum_{n \ge 1} (2n - 1)^{-4} = \pi^4/96$。
:::

::: exercise exr:cst-rayleigh-second {level=1}
设 $f(x) = x (1 - x)(1 - 2x)$。

1. 证明$f$与每个$\sin(n \pi x)$在$n$为奇数时正交。
2. 计算 $R_K(f)$，并证明它是 $\mu_2 = 1/(4 \pi^2)$的一个下界。它接近吗？
:::

::: exercise exr:cst-volterra-square {level=2}
设 $T = V^2$，则 $T f(x) = \int_0^x (x - t) f(t) \, dt$。

1. 证明：$T^* T u = \mu u$结合$\mu > 0$可得$u'''' = u/\mu$，其中$u(1) = u'(1) = 0$和$u''(0) = u'''(0) = 0$。
2. 由此推出$s_n(T) = 1/\kappa_n^2$，其中$\kappa_1 < \kappa_2 < \cdots$是$1 + \cos\kappa \cosh\kappa = 0$的正根。
3. 计算$\kappa_1$、$s_1(T)$和$s_2(T)$的数值，并将$\lVert V^2 \rVert$与$\lVert V \rVert^2$进行比较。
:::

::: exercise exr:cst-exp-kernel {level=2}
设$k(x, y) = e^{-|x - y|}$在$[0, 1]^2$上。

1. 证明：对连续的$f$，$u = T_k f$满足$-u'' + u = 2 f$、$u'(0) = u(0)$和$u'(1) = -u(1)$。
2. 推导出特征值为 $\mu = 2/(1 + \omega^2)$，其中 $\omega > 0$满足 $\tan\omega = 2\omega/(\omega^2 - 1)$，并求出特征函数。
3. 计算前五个特征值，并将它们的和与迹 $\int_0^1 k(x, x) \, dx$ 比较。
:::

::: exercise exr:cst-periodic-kernel {level=2}
设$g(t) = \frac12 (t^2 - t + \frac16)$对$0 \le t \le 1$成立，按周期$1$延拓，并设$k(x, y) = g(x - y)$在$[0, 1]^2$上成立。

1. 证明 $g(t) = \sum_{n \ge 1} \cos(2 \pi n t)/(2 \pi^2 n^2)$。
2. 求$T_k$的特征值与特征函数及其重数。
3. 计算 $\lVert k \rVert_{L^2}$，并再次推导 $\sum_n 1/n^4 = \pi^4/90$。
:::

::: exercise exr:cst-sqrt-k {level=2}
1. 求$\sqrt{K}$的特征值和特征函数。
2. 证明$\sqrt{K}$是希尔伯特-施密特算子，但不是迹类算子。
3. 利用$L^2[-\pi, \pi]$中的$\sum_{n \ge 1} \cos(n\theta)/n = -\log|2 \sin(\theta/2)|$证明$\sqrt{K}$是核为$\frac1\pi \log \big| \sin(\frac{\pi (x + y)}{2}) / \sin(\frac{\pi (x - y)}{2}) \big|$的积分算子。
:::

::: exercise exr:cst-weyl-square {level=2}
在单位正方形$Q = [0, 1]^2$上，函数$2 \sin(m \pi x) \sin(n \pi y)$（$m, n \ge 1$）依据@thm:cst-hilbert-schmidt-kernel的证明，构成$L^2(Q)$的完备标准正交系。它们是$-\Delta u = \lambda u$的特征函数，且满足边界条件$u = 0$。

1. 求特征值，并证明$N(t)$是圆盘内满足$m, n \ge 1$的$(m, n)$的个数，其中圆盘半径为$\sqrt t/\pi$。
2. 证明$N(t) \sim t/(4 \pi)$；当$|Q| = 1$时，这就是@eq:cst-weyl。
3. 证明特征值$5 \pi^2$是二重的，并找出一个重数为$3$或更大的特征值。
:::

::: exercise exr:cst-resonance {level=2}
考虑 $f - \lambda K f = 1$。

1. 对于$\sqrt\lambda/2$不是$\pi/2$的奇数倍的情况，证明$f(x) = \cos(\sqrt\lambda (x - \frac12)) / \cos(\sqrt\lambda/2)$。
2. 写出$\lambda = 5$对应的解@eq:cst-solution，并计算它在$x = \frac12$处的部分和与$f(\frac12)$的对比。
3. 对于哪个$\lambda = n^2 \pi^2$，方程有解？求解$\lambda = 4 \pi^2$的所有解。
:::

::: exercise exr:cst-normal {level=3}
设$H$为复希尔伯特空间，$T \in B(H)$为紧正规算子。证明存在标准正交序列$(e_n)$和非零复数$\lambda_n \ne 0$，使得当序列无限时$|\lambda_n| \to 0$，且对每个$x$有$T x = \sum_n \lambda_n \langle e_n, x \rangle e_n$。利用互相交换的紧自伴算子$A = \frac12 (T + T^*)$和$B = \frac{1}{2i} (T - T^*)$，以及$A$的特征子空间。
:::

::: exercise exr:cst-min-max-proof {level=3}
证明 @thm:cst-min-max。

1. 设$E$的维数为$n$。证明$E$中存在一个与$e_1^+, \dots, e_{n-1}^+$正交的单位向量，并且$R_T \le \mu_n^+$在此向量上成立。
2. 证明：在$e_1^+, \dots, e_n^+$的张成空间中，有$R_T \ge \mu_n^+$。
3. 证明：若$T$的正特征值少于$n$个，则每个$n$维$E$都包含满足$R_T(x) \le 0$的向量$x \ne 0$。
:::

::: exercise exr:cst-mercer-proof {level=3}
证明 @thm:cst-mercer。设 $k_N(x, y) = k(x, y) - \sum_{n \le N} \mu_n e_n(x) \overline{e_n(y)}$。

1. 证明$k_N$连续，且$T_{k_N}$为正。
2. 证明$k_N(x, x) \ge 0$。若$k_N(x_0, x_0) < 0$，则将$k_N$与$x_0$附近的磨光函数作积分。
3. 推导出$\sum_n \mu_n |e_n(x)|^2 \le k(x, x)$，并利用柯西-施瓦茨不等式对@eq:cst-mercer的余项进行估计。
4. 对于固定的$x$，证明该级数在$y$中一致收敛，且其和为$k(x, y)$。
5. 在对角线上应用迪尼定理（@prop:nsp-dini），从而得出结论。
:::

::: exercise exr:cst-weak-compactness {level=3}
设$T \in B(H)$为紧自伴算子，$H$为可分的。

1. 证明$x \mapsto \langle x, T x \rangle$在闭单位球上达到其上确界。利用@prop:fred-weak-to-norm以及球的弱序列紧性（第七章）。
2. 若上确界为正，证明它可在某个单位向量处达到，且该向量是特征向量。
3. 由此推出：没有除$0$以外特征值的紧自伴算子是$0$。算子$M f(x) = x f(x)$在$L^2[0, 1]$上是自伴的（@sec:sptr-self-adjoint），且没有特征值（@ex:sptr-multiplication-no-eigenvalue）。证明$\sup \{ \langle f, M f \rangle : \lVert f \rVert \le 1 \} = 1$无法达到，因此对于$M$，第1部分不成立。
:::

::: exercise exr:cst-trace-basis {level=3}
设$T \in B(H)$是紧的、自伴的、正的且属于迹类，$H$可分。

1. 证明对每个可数完备正交归一系$(u_n)$，都有$\sum_n \langle u_n, T u_n \rangle = \lVert \sqrt T \rVert_{\mathrm{HS}}^2 = \operatorname{tr} T$。
2. 对于$K$和$1$、$\sqrt2 \cos(n \pi x)$，计算$\langle u_n, K u_n \rangle$，并验证其和为$\frac16$。
3. 证明：对某个完备标准正交系满足$\sum_n \langle u_n, T u_n \rangle < \infty$的正紧算子$T$属于迹类。
:::

::: exercise exr:cst-schmidt-best {level=4 source=schmidt1907}
设$T \colon H_1 \to H_2$是紧算子，其奇异值为$s_n$。

1. 设$F$的秩至多为$N$。证明$e_1, \dots, e_{N+1}$的张成空间中的一个单位向量属于$\ker F$，并由此推出$\lVert T - F \rVert \ge s_{N+1}$。
2. 证明@eq:cst-schmidt的前$N$项达到这个上界。
3. 对于希尔伯特-施密特算子$T$，证明$\lVert T - F \rVert_{\mathrm{HS}}^2 \ge \sum_{n > N} s_n^2$。利用$s_{m+n-1}(A + B) \le s_m(A) + s_n(B)$，它由第一部分得出。
4. 由此推出：对于$k \in L^2([0, 1]^2)$，在$L^2$中用$\sum_{j \le N} a_j(x) b_j(y)$作最佳逼近时，结果就是$T_k$的施密特展开前$N$项之和。
:::

::: exercise exr:cst-mercer-positive {level=4 source=mercer1909}
设$k$在$[a, b]^2$上连续，满足$k(y, x) = \overline{k(x, y)}$，并设$T_k$为正。证明$k$是Mercer核。给定互不相同的点$x_i$和数$c_i$，取$f = \sum_i c_i \varphi_{\varepsilon, i}$，其中$\varphi_{\varepsilon, i} \ge 0$的积分为$1$，且位于$x_i$的$\varepsilon$邻域内，再令$\varepsilon \to 0$。
:::

::: exercise exr:cst-compute {level=2 compute=true}
用@alg:cst-kernel对$K$进行离散化，划分成$n = 10$、$100$和$1000$个区间。

1. 将最大的三个特征值与$1/(k^2 \pi^2)$比较。误差如何依赖于$n$？
2. 将所有特征值的和与$\frac16$进行比较。
3. 证明：内部节点的矩阵等于$n^2$的逆矩阵乘以二阶差分矩阵，并求出其特征值的闭式表达。解释第1和第2部分的结果。
:::

::: exercise exr:cst-lean {level=1 lean=true}
在 Lean 与 Mathlib 中，设紧算子`T : E →L[ℂ] E`作用在复希尔伯特空间`E`上，且`(T : E →ₗ[ℂ] E).IsSymmetric`成立。证明`T`的特征子空间之和的闭包是整个空间。用`ContinuousLinearMap.orthogonalComplement_iSup_eigenspaces_eq_bot`和`Submodule.topologicalClosure_eq_top_iff`。然后证明：若`T`的每个特征值都是$0$且`ContinuousLinearMap.eq_zero_of_forall_hasEigenvalue_eq_zero`成立，则`T = 0`。这些陈述涉及@thm:cst-spectral的哪一部分？
:::
