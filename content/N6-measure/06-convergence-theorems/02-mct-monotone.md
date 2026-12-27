---
title: 单调收敛定理
---

从一个函数递增的例子开始。设$f(x) = x^{-1/2}$在$(0, 1]$上，截取至高度$n$：$f_n = \min(f, n)$。@fig:mct-monotone显示$f_1, \dots, f_4$上升以填充$f$下方的区域。

::: figure fig:mct-monotone {fig=n6-mct-monotone width=0.8}
函数$f(x) = x^{-1/2}$在$(0, 1]$（虚线）上的表现及其截断形式$f_n = \min(f, n)$适用于$n = 1, 2, 3, 4$。截断形式$f_n$在$(0, n^{-2})$处具有平坦顶部$n$，并与$f$在$[n^{-2}, 1]$处一致。其面积为$2 - \frac1n$，各面积上升至$2$，即$f$下的面积。
:::

$f_n$的平顶部分面积为$n \cdot n^{-2} = \frac1n$，其余部分面积为$\int_{n^{-2}}^{1} x^{-1/2} \, dx = 2 - \frac2n$。因此$\int f_n = 2 - \frac1n$。极限$2$是$f$的广义黎曼积分，下面的定理说明它也是$\int f \, dm$。

## 定理

::: theorem thm:mct-monotone (单调收敛定理)
设$f_1, f_2, \dots$为可测函数$X \to [0, \infty]$且满足$f_1 \le f_2 \le \cdots$，并设$f = \lim_n f_n$。则
$$ \int f \, d\mu = \lim_{n \to \infty} \int f_n \, d\mu . $$ {#eq:mct-monotone}
:::

这是**单调收敛定理**。在每一个点上，极限$f$存在，它是$[0, \infty]$中递增序列的极限，并且由@thm:mfn-limits可知它是可测的。等式@eq:mct-monotone的两边都可能$\infty$。

::: proof
由于$f_n \le f_{n + 1} \le f$，积分$\int f_n$递增且不超过$\int f$。所以$L = \lim_n \int f_n$在$[0, \infty]$中存在，且$L \le \int f$。

对于另一个不等式，我们在$f_n$下构造简单函数。由@thm:mfn-simple-approx知，每个$f_n$都有阶梯状函数$\varphi_{n, 1} \le \varphi_{n, 2} \le \cdots$，这些简单函数以$0 \le \varphi_{n, k} \le f_n$和$\varphi_{n, k} \to f_n$为$k \to \infty$。将
$$ \psi_k = \max(\varphi_{1, k}, \varphi_{2, k}, \dots, \varphi_{k, k}). $$
每一个$\psi_k$都是一个简单函数，且$\psi_k \le \psi_{k + 1}$，因为每个$\varphi_{n, k} \le \varphi_{n, k + 1}$。对于$n \le k$，我们有$\varphi_{n, k} \le f_n \le f_k$，所以$\psi_k \le f_k \le f$。现在固定$n$。对于$k \ge n$，$\psi_k \ge \varphi_{n, k}$，因此$\lim_k \psi_k \ge f_n$。这对每一个$n$都成立，所以$\lim_k \psi_k \ge f$，结合$\psi_k \le f$得到$\psi_k \to f$。

所以简单函数 $\psi_k$ 递增到 $f$。由 @thm:lint-simple-increasing，得 $\int \psi_k \to \int f$。由于 $\int \psi_k \le \int f_k \le L$，我们得到 $\int f \le L$。
:::

该定理只需要求$f_n$增加；它们可以增加任意数量。如果$f_n$仅几乎处处增加，则在顺序失效的零测集上将所有项设为$0$。由@prop:lint-zero-ae可知积分不变，因此对于任何可测的$f$，只要其满足$f = \lim_n f_n$几乎处处，@eq:mct-monotone仍然成立。

@sec:mct-escape的序列并不递增，因此该定理不适用于它们。递减序列也可能失去质量：$\mathbf{1}_{[n, \infty)}$递减至$0$，但每一个积分都是$\infty$（@exr:mct-decreasing）。

## 非负函数的级数

一个各项非负的级数的部分和是递增的，因此该定理可以对这样的级数逐项积分。

::: proposition prop:mct-series
设$g_1, g_2, \dots$为可测函数$X \to [0, \infty]$。则
$$ \int \sum_{k=1}^{\infty} g_k \, d\mu = \sum_{k=1}^{\infty} \int g_k \, d\mu . $$ {#eq:mct-series}
:::

::: proof
部分和$S_n = g_1 + \dots + g_n$是可测的，并且递增到$\sum_k g_k$。由@thm:lint-additive，得$\int S_n = \sum_{k \le n} \int g_k$。令$n \to \infty$，并使用@thm:mct-monotone。
:::

::: example ex:mct-series-geometric
在$[0, 1)$，$\sum_{k=0}^{\infty} x^k = \frac{1}{1 - x}$。各项非负且$\int_0^1 x^k \, dx = \frac1{k + 1}$，因此@eq:mct-series给出$\int_{[0, 1)} \frac{dx}{1 - x} = \sum_k \frac1{k + 1} = \infty$。该定理也计算了无穷积分。
:::

## 具有密度的测度

::: proposition prop:mct-density-measure
设$g : X \to [0, \infty]$可测，定义
$$ \nu(A) = \int_A g \, d\mu \qquad (A \in \mathcal{A}). $$
然后 $\nu$是定义在 $\mathcal{A}$上的测度，当 $\mu(A) = 0$成立时满足 $\nu(A) = 0$，且对每一个可测集 $f : X \to [0, \infty]$
$$ \int f \, d\nu = \int f g \, d\mu . $$ {#eq:mct-density}
:::

::: proof
$\nu(\varnothing) = 0$。若$A_1, A_2, \dots$两两不交且并集为$A$，则$g \mathbf{1}_A = \sum_k g \mathbf{1}_{A_k}$；由@prop:mct-series可得$\nu(A) = \sum_k \nu(A_k)$。若$\mu(A) = 0$，则几乎处处有$g \mathbf{1}_A = 0$，于是由@prop:lint-zero-ae得$\nu(A) = 0$。

对于$f = \mathbf{1}_A$，@eq:mct-density是$\nu$的定义。两边在$f$（@thm:lint-additive）上都是线性的，因此对简单$f \ge 0$成立。对于一般的$f$，取其阶梯$\varphi_k \uparrow f$。则有$\varphi_k g \uparrow f g$，将@thm:mct-monotone应用于两边得@eq:mct-density。
:::

我们说$\nu$是关于$\mu$的**密度为$g$的测度**，记作$\nu = g \cdot \mu$。例如，$g(x) = e^{-x}$在$[0, \infty)$上给出P1的指数分布，且$\nu([0, t]) = 1 - e^{-t}$。第九章询问哪些测度具有密度，答案是拉东-尼科迪姆定理。

::: check chk:mct-monotone
1. 求 $\int_0^1 \min(x^{-1/3}, n) \, dx$ 及其极限。
2. 兰兰的@thm:mct-monotone的证明中，为何使用了每一个$\varphi_{n, k} \le \varphi_{n, k + 1}$？
3. 设 $\nu = g \cdot m$ 与 $g = 2 \cdot \mathbf{1}_{[0, 1]}$。求 $\nu([\frac12, 3])$ 和 $\int x \, d\nu$。
:::
