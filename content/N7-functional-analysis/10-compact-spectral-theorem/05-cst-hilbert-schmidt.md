---
title: 希尔伯特-施密特算子
---

第三章通过核的范数对积分算子进行有界性估计：$\lVert T_k \rVert \le \lVert k \rVert_{L^2}$（@prop:bop-kernel-bound）。对于$K$，核具有
$$ \lVert k \rVert_{L^2}^2 = \int_0^1 \!\! \int_0^1 \big( \min(x, y) - x y \big)^2 \, dy \, dx = 2 \int_0^1 \frac{x^3}{3} (1 - x)^2 \, dx = \frac{1}{90} , $$
因为核是$y (1 - x)$对于$y \le x$。所以$\lVert K \rVert \le 1/\sqrt{90} = 0.10541$，而$\lVert K \rVert = 1/\pi^2 = 0.10132$。本节说明核的范数测度了整个特征值序列。

## 希尔伯特-施密特范数

本节中$H_1$和$H_2$是可分希尔伯特空间，因此它们具有可数的完备正交归一系（@thm:hilb-separable）。

::: definition def:cst-hilbert-schmidt (希尔伯特-施密特算子)
设 $T \in B(H_1, H_2)$，且设 $(u_n)$是 $H_1$的一个可数完备正交归一系。则 $T$是一个 **希尔伯特-施密特算子**，如果
$$ \lVert T \rVert_{\mathrm{HS}}^2 = \sum_n \lVert T u_n \rVert^2 < \infty . $$
$\lVert T \rVert_{\mathrm{HS}} \ge 0$是$T$的希尔伯特-施密特范数。
:::

::: lean def:cst-hilbert-schmidt
:::

该和与系统 $(u_n)$ 无关。设 $(v_m)$ 是 $H_2$ 的一个可数完备正交归一系。由 @thm:hilb-parseval 两次应用，并且由于 $\ge 0$ 的双重级数可以任意顺序求和，
$$ \sum_n \lVert T u_n \rVert^2 = \sum_n \sum_m |\langle v_m, T u_n \rangle|^2 = \sum_m \sum_n |\langle T^* v_m, u_n \rangle|^2 = \sum_m \lVert T^* v_m \rVert^2 . $$
右边与$(u_n)$和$\lVert T^* \rVert_{\mathrm{HS}} = \lVert T \rVert_{\mathrm{HS}}$无关。

::: proposition prop:cst-hs-compact (希尔伯特-施密特算子是紧算子)
设$T \in B(H_1, H_2)$为希尔伯特-施密特算子，则：

1. $\lVert T \rVert \le \lVert T \rVert_{\mathrm{HS}}$;
2. $T$是紧致的；
3. $\lVert T \rVert_{\mathrm{HS}}^2 = \sum_n s_n(T)^2$，且若$H_1 = H_2$且$T$是自伴的，则$\lVert T \rVert_{\mathrm{HS}}^2 = \sum_n \mu_n^2$。
:::

::: proof
第一部分，设 $x = \sum_n c_n u_n$ 与 $c_n = \langle u_n, x \rangle$。由连续性，得 $T x = \sum_n c_n T u_n$，且由求和的柯西-施瓦茨不等式，得 $\lVert T x \rVert \le \sum_n |c_n| \lVert T u_n \rVert \le \lVert x \rVert \, \lVert T \rVert_{\mathrm{HS}}$。

对于第 2 部分，设$P_N$是到$u_1, \dots, u_N$张成的空间的正交投影。则$T P_N$具有有限秩。算子$T - T P_N$在$n \le N$时把$u_n$映到$0$，在$n > N$时把它映到$T u_n$。由第 1 部分，$\lVert T - T P_N \rVert^2 \le \sum_{n > N} \lVert T u_n \rVert^2 \to 0$。所以由@prop:fred-ideal，$T$是紧的。

第3部分中，$T$是紧的，因此取$T^* T$的特征向量$e_n$取自@thm:cst-schmidt，再加上$\ker T$的一个可数完备正交归一系。这构成$H_1$的一个完备正交归一系。于是$\lVert T e_n \rVert^2 = s_n^2$，且$T$在$\ker T$上为$0$。若$T$是自伴的，则$s_n(T) = |\mu_n|$。
:::

::: lean prop:cst-hs-compact
:::

反之，由同一个基可知，满足$\sum_n s_n^2 < \infty$的紧算子$T$是希尔伯特-施密特算子。

## 平方可积核的积分算子

::: theorem thm:cst-hilbert-schmidt-kernel (希尔伯特-施密特算子与核) {lean="none: Mathlib has no integral operators with a kernel in L2 and no complete system of products in L2 of the square"}
1. 设 $k \in L^2([0, 1]^2)$。则积分算子 $T_k$ 在 $L^2[0, 1]$ 上是希尔伯特-施密特算子，且 $\lVert T_k \rVert_{\mathrm{HS}} = \lVert k \rVert_{L^2}$。
2. $L^2[0, 1]$上的每个希尔伯特-施密特算子$T$都恰好是某个$k \in L^2([0, 1]^2)$的$T_k$。
:::

::: proof
设$(u_n)$是$L^2[0, 1]$中的一个完备正交序列，例如$\sqrt2 \sin(n \pi x)$。设$w_{mn}(x, y) = u_m(x) \overline{u_n(y)}$。由菲比尼定理（@thm:fub-fubini），得$\langle w_{mn}, w_{m'n'} \rangle = \langle u_m, u_{m'} \rangle \overline{\langle u_n, u_{n'} \rangle}$，因此$w_{mn}$在$L^2([0, 1]^2)$中是正交的。

它们是完备的。对$f, g \in L^2[0, 1]$，乘积$f(x) \overline{g(y)}$的范数为$\lVert f \rVert \lVert g \rVert$，因此在$u_n$中展开$f$和$g$，就知它属于$w_{mn}$的闭线性张成。于是这闭线性张成包含矩形的指示函数，从而包含阶梯函数；而阶梯函数在$L^2([0, 1]^2)$中稠密，见@ex:fred-l2-kernels。

对第1部分，菲比尼定理给出
$$ \langle u_m, T_k u_n \rangle = \int_0^1 \!\! \int_0^1 \overline{u_m(x)} \, k(x, y) \, u_n(y) \, dy \, dx = \langle w_{mn}, k \rangle . $$
因此在$L^2[0, 1]$中应用@thm:hilb-parseval，再在$L^2([0, 1]^2)$中应用，
$$ \sum_n \lVert T_k u_n \rVert^2 = \sum_n \sum_m |\langle u_m, T_k u_n \rangle|^2 = \sum_{m, n} |\langle w_{mn}, k \rangle|^2 = \lVert k \rVert_{L^2}^2 . $$

对第2部分，设$c_{mn} = \langle u_m, T u_n \rangle$。则$\sum_{m, n} |c_{mn}|^2 = \lVert T \rVert_{\mathrm{HS}}^2 < \infty$，所以$k = \sum_{m, n} c_{mn} w_{mn}$在$L^2([0, 1]^2)$中收敛（@lem:hilb-series）。由上面的恒等式，对所有$m$和$n$有$\langle u_m, T_k u_n \rangle = c_{mn} = \langle u_m, T u_n \rangle$。因此对每个$n$有$T_k u_n = T u_n$，且由连续性有$T_k = T$。若还有$T = T_{k'}$，则$\lVert k - k' \rVert_{L^2} = \lVert T_{k - k'} \rVert_{\mathrm{HS}} = 0$。
:::

因此$k$在基$w_{mn}$下的系数，就是$T_k$在基$u_n$下的矩阵元素。若$T_k$是自伴的，则在由其特征向量组成的基$e_n$中（在$\ker T_k$中补全），矩阵是对角阵，且
$$ k(x, y) = \sum_n \mu_n \, e_n(x) \, \overline{e_n(y)} \quad \text{in } L^2([0, 1]^2) . $$ {#eq:cst-kernel-expansion}
第10.6节说明了该级数在什么情况下一致收敛。

## $1/n^4$的和

对于$K$、@prop:cst-hs-compact和@thm:cst-hilbert-schmidt-kernel给出
$$ \sum_{n=1}^{\infty} \frac{1}{n^4 \pi^4} = \lVert K \rVert_{\mathrm{HS}}^2 = \frac{1}{90} , \qquad \text{so} \qquad \sum_{n=1}^{\infty} \frac{1}{n^4} = \frac{\pi^4}{90} . $$

::: check chk:cst-hilbert-schmidt
1. $\ell^2$上的恒等算子是希尔伯特-施密特算子吗？它是紧算子吗？
2. 求$L^2[0, 1]$上核为$x y$的积分算子的$\lVert T \rVert_{\mathrm{HS}}$，并与$\lVert T \rVert$比较。
3. 设$T$是作用在$H_1$上的希尔伯特-施密特算子，且设$S \in B(H_1)$。证明$S T$是希尔伯特-施密特算子，且满足$\lVert S T \rVert_{\mathrm{HS}} \le \lVert S \rVert \, \lVert T \rVert_{\mathrm{HS}}$。
:::
