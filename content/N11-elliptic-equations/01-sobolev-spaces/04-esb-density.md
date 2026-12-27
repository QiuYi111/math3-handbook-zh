---
title: 光滑函数是稠密的
---

## 在开集内

$W^{k,p}(U)$的定义涉及检验函数，而不涉及极限。现在我们证明，每个元素都是光滑函数的极限。需要两个工具：由@sec:esb-weak介绍的磨光，以及与光滑函数相乘。

::: lemma lem:esb-leibniz (一个光滑因子)
设$u \in W^{1,p}(U)$、$1 \le p \le \infty$，且$\zeta \in C^\infty(U)$有界，其一阶导数也有界。则$\zeta u \in W^{1,p}(U)$和$\partial_i (\zeta u) = \zeta \, \partial_i u + u \, \partial_i \zeta$。若$u \in W^{k,p}(U)$以及$\zeta$的所有导数直到阶数$k$均有界，则$\zeta u \in W^{k,p}(U)$，由莱布尼茨法则得出。
:::

::: proof
对检验函数$\varphi$，乘积$\zeta \varphi$也是检验函数，且
$$ \int_U \zeta u \, \partial_i \varphi \, dx = \int_U u \, \big( \partial_i (\zeta \varphi) - \varphi \, \partial_i \zeta \big) \, dx = -\int_U (\zeta \, \partial_i u + u \, \partial_i \zeta) \, \varphi \, dx . $$
括号内的函数属于$L^p(U)$。当$k > 1$时，对$u$的导数逐阶使用此结论。
:::

::: proposition prop:esb-local-approximation (内部近似)
设 $1 \le p < \infty$ 和 $u \in W^{k,p}(U)$。

1. 若$V \Subset U$，则当$\varepsilon \to 0$时，$u * \rho_\varepsilon \to u$在$W^{k,p}(V)$中成立。
2. 若$u = 0$几乎处处在$U$的紧子集外成立，则$u \in W_0^{k,p}(U)$。
3. $C_c^\infty(\mathbb{R}^n)$在$W^{k,p}(\mathbb{R}^n)$中是稠密的，因此$W_0^{k,p}(\mathbb{R}^n) = W^{k,p}(\mathbb{R}^n)$。
:::

::: proof
*第一部分。* 由@lem:esb-mollify，对小的$\varepsilon$，$\partial^\alpha (u * \rho_\varepsilon) = (\partial^\alpha u) * \rho_\varepsilon$在$V$上成立。由@prop:lsp-mollify，这在$L^p(V)$中收敛于$\partial^\alpha u$。为使用它，在$U$中$\bar V$的紧邻域外令$\partial^\alpha u = 0$。

*第二部分。* 对小的$\varepsilon$，函数$u * \rho_\varepsilon$在$U$的一个紧子集外为$0$，因此它们是检验函数。由第一部分，它们收敛。

*第三部分。* 设$\chi$是$\bar B_1$的截断函数，支撑在$B_2$中，且$\chi_R(x) = \chi(\frac xR)$。$\chi_R$的$j$阶导数至多为$C R^{-j}$。因此由莱布尼茨法则和控制收敛定理，当$R \to \infty$时，$\chi_R u \to u$在$W^{k,p}(\mathbb{R}^n)$中成立。由第二部分，函数$\chi_R u$属于$W_0^{k,p}(\mathbb{R}^n)$。
:::

## Meyers–Serrin 定理

在$\partial U$附近，磨光子的半径必须缩小。可以对$U$的每一层使用不同的半径来实现。

::: theorem thm:esb-meyers-serrin (Meyers–Serrin 定理)
设$U$为任意开集，且$1 \le p < \infty$。则$C^\infty(U) \cap W^{k,p}(U)$中的函数在$W^{k,p}(U)$中稠密。这就是**Meyers–Serrin 定理**。
:::

::: proof
计划：把$u$切成位于薄层中的若干块，每块用各自的半径磨光，然后相加。

*分层。* 对$j \ge 1$，设$U_j$为所有满足$x \in U$且与$\mathbb{R}^n \setminus U$的距离大于$\frac1j$的$|x| < j$构成的集合，并设$U_0 = U_{-1} = \emptyset$。则$\bar U_j$是$U_{j+1}$的紧子集，且$U$是$U_j$的并。紧集$K_j = \bar U_j \setminus U_{j-1}$包含在开集$V_j = U_{j+1} \setminus \bar U_{j-2}$中（@fig:esb-meyers-serrin）。集合$K_j$覆盖$U$，且$U_m$仅当$j \le m + 1$时才与$V_j$相交。

*分块.* 设$\eta_j$是$K_j$的一个截断函数，其支撑在$V_j$内。在$U$的每一点附近，只有有限多个$\eta_j$不满足$0$，因此$\sigma = \sum_j \eta_j$是光滑的，且在$U$上满足$\sigma \ge 1$。函数$\zeta_j = \frac{\eta_j}{\sigma}$是检验函数，在$U$上满足$\sum_j \zeta_j = 1$。

*平滑化。* 设 $u \in W^{k,p}(U)$ 和 $\delta > 0$。函数 $\zeta_j u$ 在 $V_j$ 的紧子集外为 $0$。由 @prop:esb-local-approximation 可选取 $\varepsilon_j > 0$，使得 $w_j = (\zeta_j u) * \rho_{\varepsilon_j}$ 属于 $C_c^\infty(V_j)$ 且
$$ \lVert w_j - \zeta_j u \rVert_{W^{k,p}(U)} \le 2^{-j} \delta . $$

相加。设 $v = \sum_j w_j$。在每个 $U_m$ 上，仅含 $j \le m + 1$ 的项不为 $0$，因此 $v$ 在 $U$ 上是光滑的。在 $U_m$ 上有 $v - u = \sum_{j \le m+1} (w_j - \zeta_j u)$，因而得 $\lVert v - u \rVert_{W^{k,p}(U_m)} \le \delta$。对于 $m \to \infty$，单调收敛性给出 $\lVert v - u \rVert_{W^{k,p}(U)} \le \delta$。所以 $v \in W^{k,p}(U)$，且 $v$ 接近 $u$。
:::

::: figure fig:esb-meyers-serrin {fig=n11-esb-meyers-serrin width=0.7}
集合 $U_1, U_2, \dots$ 位于开集 $U$ 中。一层 $V_j = U_{j+1} \setminus \bar U_{j-2}$ 被涂阴影，其中包含一个内部的紧集 $K_j$，以更深的色调表示。小圆盘显示了每一层中光滑化函数的半径 $\varepsilon_j$。在边界处，该半径趋于 $0$。
:::

所以@sec:esb-opening的两个候选者是同一个空间：具弱导数的函数，即弱导数在$L^p$中的函数，以及光滑函数的极限。无需对$U$施加任何条件。代价是光滑函数在$\partial U$处可能表现不佳。

::: pitfall pit:esb-boundary-smooth (内部光滑并不意味着沿边界光滑。)
设 $U$ 为去掉线段 $[0, 1) \times \{0\}$ 的单位圆盘，设 $u$ 为角 $\theta \in (0, 2\pi)$ 乘以一个截断函数 $\eta(r)$，该函数在 $1$ 处为 $\frac14 \le r \le \frac34$，且在靠近 $r = 0$ 与 $r = 1$ 的区域为 $0$。则 $u$ 在 $U$ 和 $W^{1,p}(U)$ 上是光滑的，对所有 $p$ 成立。但 $u$ 不是闭圆盘 $\bar U$ 上属于类 $C^1$ 的函数 $v$ 的极限。满足这样的 $v$
$$ \int_{B_1} v \, \partial_2 \varphi \, dx = -\int_{B_1} \partial_2 v \, \varphi \, dx \qquad \text{for } \varphi \in C_c^\infty(B_1) , $$
所以$u$也会出现。但$u$在该线段上以$2\pi$跳跃，分部积分给出$2\pi \int_0^1 \eta(r) \varphi(r, 0) \, dr$作为额外结果。
:::

对于$p = \infty$，该定理不成立。如果光滑函数$v_j$在$W^{1,\infty}(-1, 1)$中收敛于$|x|$，则$v_j'$一致收敛，且极限是连续的。但$\operatorname{sgn}$几乎处处与任何连续函数都不相等。

::: check chk:esb-density
1. $C_c^\infty(U)$在$L^p(U)$中是否稠密？在$W^{1,p}(U)$中是否稠密，对于$U = (0, 1)$？取$u = 1$。
2. @thm:esb-meyers-serrin 的证明中哪里用到了 $p < \infty$？
3. 设 $u \in W^{1,p}(U)$ 与 $u \ge 0$。证明中的函数 $v$ 也是 $\ge 0$ 吗？
:::
