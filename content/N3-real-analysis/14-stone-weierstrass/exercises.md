---
title: 练习
---

::: exercise exr:sw-separate {level=1}
判断每一组是否是函数代数，是否分离点，以及是否在任何点都不消失。

1. $[-1, 2]$上$x^2$中的多项式。
2. $\sin x$中的多项式，常数项为零，在$[0, \pi]$和$[-\frac\pi2, \frac\pi2]$上。
3. 满足$f(\frac12) = 0$的函数$f \in C[0, 1]$。
4. 在正方形$[0, 1]^2$上的函数$f(x, y) = g(x)$，对于$g \in C[0, 1]$。
:::

::: exercise exr:sw-chebyshev-small {level=1}
1. 利用@eq:sw-chebyshev-recurrence计算$T_4$和$T_5$，并列出$T_4$的零点与极值点。
2. 证明 $T_m(T_n(x)) = T_{mn}(x)$ 对于 $x \in [-1, 1]$。
3. 证明 $T_n(1) = 1$ 和 $T_n(-x) = (-1)^n T_n(x)$。
:::

::: exercise exr:sw-square-root-line {level=1}
1. 在$[0, 1]$上，求$\sqrt x$的最佳次数为$0$的近似。
2. 证明$1$在$\sqrt x$上关于$[0, 1]$的最佳逼近是$x + \frac18$，误差为$\frac18$。等振荡的三个点分别是：________、________、________。
:::

::: exercise exr:sw-even {level=2}
1. 证明偶多项式在$C[0, 1]$中稠密，但在$C[-1, 1]$中不稠密。
2. 证明它们在$C[-1, 1]$中的闭包是$C[-1, 1]$中的偶函数集。
3. 由$x^3$生成的代数在$[-1, 1]$上逼近哪些函数？由$x^3$和$1$生成的代数呢？
:::

::: exercise exr:sw-landau-constants {level=2}
设 $I_n = \int_{-1}^{1} (1 - t^2)^n \, dt$，所以 $c_n = 1/I_n$ 在 @eq:sw-landau中。

1. 用分部积分证明$I_n = \frac{2n}{2n + 1} I_{n-1}$，并推出$I_n = \dfrac{2 \cdot 4^n (n!)^2}{(2n + 1)!}$。
2. 计算 $c_1$、$c_2$ 和 $c_3$，并验证 $c_n < \sqrt n$。
3. 计算@thm:sw-weierstrass的兰道多项式$P_1$在$f(x) = \sin \pi x$处的值。
:::

::: exercise exr:sw-exponentials {level=2}
使用空间 $C[0, \infty]$ 和代换 $t = e^{-x}$ 以及 @sec:sw-applications。

1. 证明$\sum_{k=1}^{n} c_k e^{-kx}$在$f \in C[0, \infty]$的子空间中是稠密的，且满足$f(\infty) = 0$。
2. 设$f \in C[0, \infty]$，对所有$k \ge 1$都有$\int_0^\infty f(x) e^{-kx} \, dx = 0$。证明$f = 0$。
3. $\sin x$是$[0, \infty)$上部分和$\sum_{k=0}^{n} c_k e^{-kx}$的一致极限吗？
:::

::: exercise exr:sw-vanishing-point {level=2}
设$A$是$C(K)$的一个子代数，且能分离点；假设$A$中所有函数在点$x_0$处取值为零，且对每个$x \ne x_0$，存在某个$f \in A$满足$f(x) \ne 0$。

1. 证明$A + \mathbb{R} = \{ f + c : f \in A, \ c \in \mathbb{R} \}$是一个满足@thm:sw-stone-weierstrass条件的代数。
2. 推导出$A$的闭包是$\{ f \in C(K) : f(x_0) = 0 \}$。
3. 将其应用于$[0, 1]$中没有常数项的多项式。
:::

::: exercise exr:sw-cosines {level=2}
1. 证明 $\cos k\theta = T_k(\cos\theta)$。
2. 用两种方法证明每一个$f \in C[0, \pi]$都是求和$\sum_{k=0}^{n} a_k \cos k\theta$的均匀极限：使用@thm:sw-stone-weierstrass，以及使用第1部分和魏尔斯特拉斯关于$[-1, 1]$的定理。
3. $\sum_{k=1}^{n} b_k \sin k\theta$的和在$C[0, \pi]$中是否稠密？
:::

::: exercise exr:sw-abs-best {level=2}
1. 证明$x^2 + \frac18$是$|x|$在$[-1, 1]$上的次数为$2$的最佳逼近。指出等振荡点。
2. 它也是次数为$3$的最佳逼近。
3. 证明：对于定义在$[-1, 1]$上的偶函数$f$，其次数为$n$的最佳逼近也是偶函数。使用@exr:sw-unique。
:::

::: exercise exr:sw-abs-weierstrass {level=2}
给出魏尔斯特拉斯定理中@prop:sw-square-root的另一个证明。选取满足$\lVert |t| - q_n \rVert_{[-1, 1]} \to 0$的多项式$q_n$，将$q_n$替换为$q_n - q_n(0)$，并用$q_n(f/M)$代替$M = \lVert f \rVert_\infty$。为何步骤$q_n - q_n(0)$是必要的？
:::

::: exercise exr:sw-injective {level=3}
设$K$是紧致度量空间，$g \colon K \to \mathbb{R}^n$连续且为单射，其各分量为$g_1, \dots, g_n$。

1. 证明$g_1, \dots, g_n$中的多项式在$C(K)$中是稠密的。
2. 证明$g(K)$是紧集，且每个$f \in C(K)$均可表示为$F \circ g$的形式，其中$F \in C(g(K))$。由@cor:sw-several-variables推导出第1部分。
3. 证明：当$g_1$是单射时，每个$f \in C(K)$都是一元函数$g_1$的多项式的一致极限。在单位圆上找出这样的函数，或证明它不存在。
:::

::: exercise exr:sw-products {level=3}
设$K$和$L$是两个紧致度量空间。

1. 证明由$\sum_{j=1}^{m} f_j(x) g_j(y)$组成的和（其中$f_j \in C(K)$，$g_j \in C(L)$）在$C(K \times L)$中稠密，并补全@sec:sw-applications中的细节。
2. 设$F$在$[a, b] \times [c, d]$上连续。证明
$$ \int_a^b \Big( \int_c^d F(x, y) \, dy \Big) dx = \int_c^d \Big( \int_a^b F(x, y) \, dx \Big) dy . $$
先对$F(x, y) = f(x) g(y)$的情形验证，再取极限。在过程中证明两个内层积分都是连续函数。
:::

::: exercise exr:sw-unique {level=3}
设 $f \in C[a, b]$ 和 $n \ge 0$。

1. 证明：次数至多为$n$的$f$的最佳逼近构成一个凸集。
2. 设$p$和$q$为最佳逼近，且设$r = \frac12 (p + q)$。将@thm:sw-equioscillation应用于$r$，并证明$p$和$q$在$n + 2$个点上一致。推得最佳逼近是唯一的。
3. 证明映射$f \mapsto p^*$（把$f$映到其最佳逼近）不是线性的。对$[-1, 1]$取$n = 0$，使用$f = |x|$和$f = x$。
:::

::: exercise exr:sw-muntz {level=4 source=muntz1914}
设$0 < \lambda_1 < \lambda_2 < \dots$且$\lambda_k \to \infty$。穆恩茨定理指出：$1, x^{\lambda_1}, x^{\lambda_2}, \dots$的张成空间在$C[0, 1]$中稠密，当且仅当$\sum_k 1/\lambda_k = \infty$。本题证明这个条件是充分的。直接接受下面来自格拉姆行列式理论的公式：当$m \ge 0$不等于任何$\lambda_k$时，在范数$\big( \int_0^1 h^2 \big)^{1/2}$下，$x^m$到$x^{\lambda_1}, \dots, x^{\lambda_n}$的张成空间的距离$D_n$为
$$ D_n = \frac{1}{\sqrt{2m + 1}} \prod_{k=1}^{n} \frac{|\lambda_k - m|}{\lambda_k + m + 1} . $$

1. 证明当$\sum_k 1/\lambda_k = \infty$时，$D_n \to 0$。使用$\ln(1 - u) \le -u$。
2. 对每个$k$都有$\lambda_k > 1$，并设$h(x) = x^m - \sum_k a_k x^{\lambda_k}$对$m \ge 1$成立。写出$h(x) = \int_0^x h'(t) \, dt$，利用不等式$\big( \int_0^1 |u| \big)^2 \le \int_0^1 u^2$证明$\lVert h \rVert_\infty \le \big( \int_0^1 h'^2 \big)^{1/2}$。
3. 对指数$\lambda_k - 1$和$m - 1$应用第1部分，并利用第2部分推出每个$x^m$都是形如$\sum_k a_k x^{\lambda_k}$的和的一致极限。由此结合魏尔斯特拉斯定理得出结论。
:::

::: exercise exr:sw-c0 {level=4}
设$C_0(\mathbb{R})$是由$\mathbb{R}$上满足当$x \to \pm\infty$时$f(x) \to 0$的连续函数$f$组成的空间，范数为$\sup |f|$。设$A$是所有形如$\sum_{k=1}^{n} p_k(x) e^{-k x^2}$的和（其中$p_k$为多项式）组成的集合。

1. 证明$A$是$C_0(\mathbb{R})$的子代数。
2. 映射$\phi(x) = \big( \frac{1 - x^2}{1 + x^2}, \frac{2x}{1 + x^2} \big)$把$\mathbb{R}$映到单位圆$S$去掉点$s_0 = (-1, 0)$后的集合上，而且映满该集合。证明每个$f \in C_0(\mathbb{R})$在$S$上定义了一个连续函数$F$，满足$F \circ \phi = f$和$F(s_0) = 0$。
3. 利用@exr:sw-vanishing-point证明$A$在$C_0(\mathbb{R})$中稠密。
:::

::: exercise exr:sw-heat {level=4 source=weierstrass1885}
这就是魏尔斯特拉斯本人的证明。设$f$在$\mathbb{R}$上连续，在$[0, 1]$之外取值为$0$，并对$s > 0$令
$$ W_s f(x) = \frac{1}{\sqrt{\pi s}} \int_{-\infty}^{\infty} f(t) \, e^{-(x - t)^2 / s} \, dt . $$
接受 $\int_{-\infty}^{\infty} e^{-u^2} \, du = \sqrt\pi$。

1. 证明：当$s \to 0$时，$W_s f \to f$在$\mathbb{R}$上一致成立。仿照@thm:sw-weierstrass的证明。
2. 固定$s$。函数$e^{-u}$的幂级数在$0 \le u \le 1/s$上一致收敛。将$e^{-(x - t)^2 / s}$换成部分和，并证明$W_s f$在$[0, 1]$上是多项式序列的一致极限。
3. 由此推出魏尔斯特拉斯定理。
:::

::: exercise exr:sw-remez-compute {level=2 compute=true}
按照@alg:sw-remez中的步骤来做。

1. 复制@sec:sw-chebyshev的表格。比较$E_n(e^x)$与$1/\big(2^n (n + 1)!\big)$，级数$e^x$在减去其最佳近似后，第$x^{n+1}/(n + 1)!$项的范数。
2. 运行程序，对$|x|$取$n = 2$和$n = 3$，并与@exr:sw-abs-best比较。
3. 对$|x|$取$n = 4$运行，说明第3步的等幅方程为什么对起始参考值给出$E = 0$，以及程序为什么会停止。改用$n = 5$再运行一次。
:::

::: exercise exr:sw-lean {level=2 lean=true}
在 Mathlib 中，`polynomialFunctions s`是定义在集合`s`上的连续函数的子代数，由多项式构成。用 Lean 陈述并证明如下：

1. 存在多项式$p$，对所有$x \in [-1, 1]$都满足$|p(x) - |x|| < \frac1{100}$；
2. `polynomialFunctions (Set.Icc (0 : ℝ) 1)`的闭包是整个空间。

第一部分使用`exists_polynomial_near_of_continuousOn`。第二部分使用`ContinuousMap.subalgebra_topologicalClosure_eq_top_of_separatesPoints`和`polynomialFunctions_separatesPoints`，如@thm:sw-stone-weierstrass所示。
:::

::: lean exr:sw-lean
:::
