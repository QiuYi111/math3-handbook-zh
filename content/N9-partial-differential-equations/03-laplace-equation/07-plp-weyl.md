---
title: 韦伊引理
---

## 一个不含$u$的导数的方程

设$C_c^\infty(U)$是$U$上所有函数$\varphi$的集合，这些函数各阶导数都连续，并且在$U$的某个紧子集之外为$0$。设$u$是$U$上的$C^2$类函数。对每个变量做两次分部积分，就可以把导数移走：
$$ \int_U \Delta u \, \varphi \, dx = \int_U u \, \Delta \varphi \, dx \qquad \text{for all } \varphi \in C_c^\infty(U) . $$ {#eq:plp-parts}
没有边界项，因为$\varphi$在$0$附近是$\partial U$。（把$\varphi u$和其他乘积沿$0$延拓到$\mathbb{R}^n$，再沿直线积分。）所以，调和的$u$满足$\int_U u \, \Delta\varphi \, dx = 0$，对所有$\varphi$都成立。

右边不需要$u$的导数。它对每个局部可积函数$u$都有意义。有跳跃或尖点的函数能满足这个恒等式吗？对其他方程，这是可能的。对于波动方程$u_{tt} = u_{xx}$，函数$F(x - t)$对每个局部可积的$F$都满足相应的恒等式。而对于拉普拉斯方程，不存在这样的解。

::: theorem thm:plp-weyl (拉普拉斯算子的魏尔引理) {lean="none: Mathlib has no Weyl lemma for weakly harmonic functions or distributions"}
设$u$在开集$U \subseteq \mathbb{R}^n$上局部可积，且令
$$ \int_U u \, \Delta \varphi \, dx = 0 \qquad \text{for all } \varphi \in C_c^\infty(U) . $$ {#eq:plp-weyl}
然后在$U$上存在唯一的调和函数$v$，在几乎处处满足$u = v$。
:::

::: proof
这个方案分四步。把$u$截断并进行磨光。证明这些光滑函数在较小的集合上是调和的。证明它们一致收敛。然后把这些极限拼接起来。

*第一步.* 设$V$为开集，其紧闭包为$\bar V \subset U$。选取$\delta > 0$，使得紧集$W = \{ x : \operatorname{dist}(x, \bar V) \le \delta \}$位于$U$内。设$g = u$在$W$上，其余地方为$g = 0$。则$g \in L^1(\mathbb{R}^n)$，因为$u$在紧集$W$上可积。设$\varphi$为一个平滑核。由@prop:lsp-mollify知，$g_\varepsilon = g * \varphi_\varepsilon$在$L^1(\mathbb{R}^n)$中关于$\varepsilon \to 0$收敛于$g$。由@sec:lsp-convolution命题后的文本可知，$g_\varepsilon$的所有阶导数均连续，且这些导数落在$\varphi_\varepsilon$上。

*第二步.* 设 $x \in V$ 和 $0 < \varepsilon < \delta$。函数 $\psi(y) = \varphi_\varepsilon(x - y)$ 在 $|x - y| \ge \varepsilon$ 上是 $0$。因此它在 $W$ 的紧子集外是 $0$，且满足 $\psi \in C_c^\infty(U)$。在 $W$ 上有 $g = u$。函数 $x - y$ 的二阶导数在 $x$ 和 $y$ 处一致。因此
$$ \Delta g_\varepsilon(x) = \int g(y) \, \Delta_x \varphi_\varepsilon(x - y) \, dy = \int_U u(y) \, \Delta \psi(y) \, dy = 0 . $$ {#eq:plp-weyl-mollified}
所以$g_\varepsilon$在$V$上对所有$\varepsilon < \delta$是调和的。

*第三步.* 设$K \subset V$为紧集，并设$r > 0$使得对一切$x \in K$都有$\bar B(x, r) \subseteq V$。对于$x \in K$和$\varepsilon, \eta < \delta$，$g_\varepsilon - g_\eta$的平均值性质给出
$$ |g_\varepsilon(x) - g_\eta(x)| \le \frac{1}{\omega_n r^n} \int_{B(x, r)} |g_\varepsilon - g_\eta| \, dy \le \frac{1}{\omega_n r^n} \, \lVert g_\varepsilon - g_\eta \rVert_1 . $$ {#eq:plp-l1-to-sup}
右边与$x$无关，且当$\varepsilon, \eta \to 0$时趋于$0$。因此，对于$\varepsilon = \frac1k$和$k \to \infty$，这些函数在$V$的每个紧子集上一致收敛。由@prop:plp-limits，极限$v_V$在$V$上是调和的。在紧集$K \subset V$上，这些函数也在$L^1(K)$意义下收敛到$g = u$。所以$\int_K |u - v_V| \, dx = 0$，并且在$K$上几乎处处有$u = v_V$。由于$V$是可数个紧集的并，所以$V$上几乎处处有$u = v_V$。

*第四步.* 设$V_j = \{ x \in U : |x| < j, \ \operatorname{dist}(x, \mathbb{R}^n \setminus U) > \frac1j \}$；若$U = \mathbb{R}^n$，则去掉第二个条件。这些集合是开集，递增到$U$，它们的闭包是$U$中的紧子集。设$v_j$为第三步中针对$V_j$的调和函数。在$V_j$上，$v_j$和$v_{j+1}$都几乎处处等于$u$。它们是连续的，而两个连续函数如果只在一个点不同，那么它们在某个正测度的球上不同。因此在$V_j$上$v_{j+1} = v_j$。于是对$x \in V_j$，$v(x) = v_j(x)$定义了$U$上的调和函数$v$，并且$u = v$几乎处处成立，因为可数个零测集的并仍是零测集。关于连续函数的同样论证说明$v$是唯一的。
:::

这是**韦伊关于拉普拉斯算子的引理**。韦伊曾用它通过正交投影来求解边值问题[@weyl1940]。其中先在可积函数空间中找到一个函数，再证明该函数是光滑的。第七章沿用了这一思路研究拉普拉斯算子的特征函数。

证明的核心是@eq:plp-l1-to-sup：对于调和函数，积分的收敛性意味着一致收敛。这里不需要使用径向的光滑化核。若使用径向核，则@eq:plp-mollified能说明更多内容。调和函数在光滑化过程中不变，正如@fig:plp-mollify所示。

::: figure fig:plp-mollify {fig=n9-plp-mollify width=0.95}
带有半径为$\varepsilon = 0.4$的径向平滑函数的平面和平面上的平滑复制，分别在直线$x_2 = 0$上。 (a) 对于调和函数$e^{x_1} \cos x_2$，复制（点）位于图形上。 (b) 对于$|x_1|$，复制（虚线）与图形在$|x_1| < \varepsilon$处有差异。
:::

::: example ex:plp-weyl-kink (出现了一个尖点)
设$u(x) = |x_1|$在$\mathbb{R}^n$上。它对$x_1 \ne 0$是调和的。恒等式@eq:plp-weyl成立吗？取$\varphi \in C_c^\infty(\mathbb{R}^n)$。当$j \ge 2$时，项$|x_1| \, \partial_j^2 \varphi$的积分为$0$，先对$x_j$积分。对于$j = 1$，在$x_1 > 0$和$x_1 < 0$上各做两次分部积分，得到
$$ \int_{-\infty}^\infty |x_1| \, \partial_1^2 \varphi \, dx_1 = 2 \varphi(0, x_2, \dots, x_n) . $$
所以$\int u \, \Delta\varphi \, dx = 2 \int_{\mathbb{R}^{n-1}} \varphi(0, x') \, dx'$，它并非对一切$\varphi$都等于$0$。这个折点在平面$x_1 = 0$上就像一层电荷。
:::

::: check chk:plp-weyl
1. 设$u = 1$对有理$x_1$成立，对无理$u = x_2$成立，定义在$\mathbb{R}^2$上。@eq:plp-weyl成立吗？$v$是什么？
2. $u_k$是$U$上的调和函数，且对每个紧集$K \subset U$，它们在$u$意义下收敛到$L^1(K)$。证明：在零测集上改动后，$u$是调和的。
3. 为何不能在第1步取$V = U$？
:::
