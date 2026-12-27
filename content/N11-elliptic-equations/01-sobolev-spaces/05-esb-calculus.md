---
title: 微积分的规则
---

## 乘积与复合

弱导数在每一项都有意义时，遵循通常的规则。

::: proposition prop:esb-chain (乘积法则与链式法则)
设 $1 \le p < \infty$。

1. 如果$u$和$v$在$W^{1,p}(U)$内且有界，则$uv \in W^{1,p}(U)$和$\partial_i (uv) = u \, \partial_i v + v \, \partial_i u$。
2. 设 $f \in C^1(\mathbb{R})$ 与 $|f'| \le M$，若 $U$ 的测度为无穷，则设 $f(0) = 0$。若 $u \in W^{1,p}(U)$，则 $f(u) \in W^{1,p}(U)$ 且 $\partial_i f(u) = f'(u) \, \partial_i u$。
:::

::: proof
*第一部分.* 设$\varphi$为一个检验函数，并在其支撑集的邻域内设$u_\varepsilon = u * \rho_\varepsilon$和$v_\varepsilon = v * \rho_\varepsilon$。对于这些光滑函数
$$ \int_U u_\varepsilon v_\varepsilon \, \partial_i \varphi \, dx = -\int_U (u_\varepsilon \, \partial_i v_\varepsilon + v_\varepsilon \, \partial_i u_\varepsilon) \, \varphi \, dx . $$
当序列$\varepsilon \to 0$时，几乎处处有$u_\varepsilon \to u$，且在$\varphi$的支撑集附近有$\partial_i v_\varepsilon \to \partial_i v$在$L^p$中成立。另外$|u_\varepsilon| \le \lVert u \rVert_{L^\infty}$。所以
$$ u_\varepsilon \, \partial_i v_\varepsilon - u \, \partial_i v = u_\varepsilon (\partial_i v_\varepsilon - \partial_i v) + (u_\varepsilon - u) \, \partial_i v \to 0 $$
在$\varphi$的支撑集附近在$L^1$中成立：第一项由$u_\varepsilon$的界估计，第二项由控制收敛得到。其余各项类似。取极限后得结论，乘积法则右边属于$L^p(U)$。

*第二部分.* 由@thm:esb-meyers-serrin可知，存在光滑的$u_j \to u$，且在$W^{1,p}(U)$中，取子列后几乎处处有$u_j \to u$。由中值定理$|f(u_j) - f(u)| \le M |u_j - u|$，因此$f(u_j) - f(u) \to 0$在$L^p(U)$中成立。对于梯度
$$ f'(u_j) \nabla u_j - f'(u) \nabla u = f'(u_j) (\nabla u_j - \nabla u) + \big( f'(u_j) - f'(u) \big) \nabla u , $$
且两项在$L^p(U)$中均趋于$0$，第二项由控制收敛且以$2M |\nabla u|$为界得出。现在对$f(u_j)$在@eq:esb-weak-derivative中取极限。最后$|f(u)| \le |f(0)| + M|u|$属于$L^p(U)$。
:::

## 正部分

在某一高度截取函数是本书最实用的操作，因为它不需要方程的光滑性。对于一个数$t$，令$t_+ = \max(t, 0)$和$t_- = \max(-t, 0)$，于是有$t = t_+ - t_-$和$|t| = t_+ + t_-$。函数$t_+$不属于$C^1$类。其拐角并无害处。

::: lemma lem:esb-truncation (截断函数)
设 $1 \le p < \infty$ 和 $u \in W^{1,p}(U)$。

1. 函数$u_+$、$u_-$和$|u|$属于$W^{1,p}(U)$。我们在$\{u > 0\}$上几乎处处有$\nabla u_+ = \nabla u$，在$\{u \le 0\}$上几乎处处有$\nabla u_+ = 0$。
2. 对于每一个$c \in \mathbb{R}$，在$\{u = c\}$上几乎处处有$\nabla u = 0$。
3. 对于$k \ge 0$，函数$\min(u, k)$和$(u - k)_+$属于$W^{1,p}(U)$。它们的梯度在$\{u < k\}$和$\{u > k\}$上为$\nabla u$，在其余处为$0$。
:::

::: proof
*第一部分.* 对于 $\varepsilon > 0$，令$t > 0$时$f_\varepsilon(t) = \sqrt{t^2 + \varepsilon^2} - \varepsilon$，$t \le 0$时$f_\varepsilon(t) = 0$。这是$C^1$类的，且$f_\varepsilon(0) = 0$、$0 \le f_\varepsilon' < 1$。由@prop:esb-chain
$$ \int_U f_\varepsilon(u) \, \partial_i \varphi \, dx = -\int_{\{u > 0\}} \frac{u}{\sqrt{u^2 + \varepsilon^2}} \, \partial_i u \, \varphi \, dx . $$
当$\varepsilon \to 0$时，$f_\varepsilon(u) \to u_+$且该分数趋于$1$。被积函数至多为$|u \, \partial_i \varphi|$和$|\varphi \, \partial_i u|$。因此$u_+$的弱导数为$\mathbf{1}_{\{u > 0\}} \partial_i u$。然后利用$u_- = (-u)_+$和$|u| = u_+ + u_-$。

*第二部分.* 当$c = 0$时，第一部分给出$\nabla u = \nabla u_+ - \nabla u_- = \mathbf{1}_{\{u \ne 0\}} \nabla u$。对于另一个$c$，将其用于球$B \Subset U$上的$u - c$，其中常数属于$W^{1,p}$。

*第三部分.* 在每个球 $B \Subset U$ 上，第一部分用于 $u - k$，给出 $(u - k)_+$ 的梯度。由于 $0 \le (u - k)_+ \le u_+$，该函数属于 $L^p(U)$。并且 $\min(u, k) = u - (u - k)_+$。
:::

@fig:esb-truncation展示了这些运算。根据第2部分，第3部分中我们计算集合$\{u = k\}$时，不论从哪一侧计算都无关紧要。

::: figure fig:esb-truncation {fig=n11-esb-truncation width=0.95}
一个函数$u$在某个区间上的定义，其正部$u_+$，以及在高度$k$处切割得到的两部分$\min(u, k)$和$(u - k)_+$。
:::

::: example ex:esb-split (能量在某一高度处分裂)
对于$u \in H^1(U)$和$k \ge 0$，设$v = \min(u, k)$和$w = (u - k)_+$。则$u = v + w$，且$\nabla v \cdot \nabla w = 0$几乎处处成立，因为在每一点上两者之一是$0$。所以$\int |\nabla u|^2 = \int |\nabla v|^2 + \int |\nabla w|^2$。第九章在无穷多个高度处使用了这一点。
:::

## Lipschitz 函数与变量替换

::: proposition prop:esb-lipschitz (Lipschitz 函数)
1. 设$u$在$U$的每个紧子集上满足 Lipschitz 条件。则$u$有弱梯度，且几乎处处等于经典梯度。若$|u(x) - u(y)| \le L|x - y|$在$U$上成立，则$|\nabla u| \le L$几乎处处成立。
2. 设$B$为球。函数$u \in L^\infty(B)$属于$W^{1,\infty}(B)$当且仅当它几乎处处与一个 Lipschitz 函数一致。最小的 Lipschitz 常数为$|\nabla u|$的上确界，除去零测集。
:::

::: proof
*第一部分.* 设$\varphi$为检验函数。乘以$\varphi$的支撑集的一个截断函数并用$0$延拓后，$u$是$\mathbb{R}^n$上的 Lipschitz 函数。由 Rademacher 定理（@prop:phj-rademacher），对几乎每个$x$，商$\frac{u(x + h e_i) - u(x)}{h}$趋于$\partial_i u(x)$。这些商以 Lipschitz 常数为界。变量平移给出
$$ \int \frac{u(x + he_i) - u(x)}{h} \, \varphi(x) \, dx = -\int u(x) \, \frac{\varphi(x) - \varphi(x - he_i)}{h} \, dx , $$
且当$h \to 0$时，控制收敛给出@eq:esb-weak-derivative。在$u$可微的点处，$|\nabla u|$是沿$\nabla u$方向的斜率，因此至多为$L$。

*第二部分.* 一个方向是第一部分。设 $u \in W^{1,\infty}(B)$，且 $|\nabla u| \le L$ 几乎处处成立。在与中心相同的较小球上，对小的 $\varepsilon$，有 $|\nabla (u * \rho_\varepsilon)| = |(\nabla u) * \rho_\varepsilon| \le L$。球是凸的，因此 $u * \rho_\varepsilon$ 在该处的 Lipschitz 常数为 $L$。当 $\varepsilon \to 0$ 时，对零测集外的所有 $x, y$ 都有 $|u(x) - u(y)| \le L|x - y|$。因此 $u$ 几乎处处与一个 Lipschitz 函数一致。
:::

球可以换成任意凸开集，但不能换成任意开集。在@pit:esb-boundary-smooth中的狭缝圆盘内，$u$的梯度有界，且在狭缝附近，$u$一侧接近$0$，另一侧接近$2\pi$。

为了把边界拉平或反射函数，我们用带角点的映射作变量替换。开集之间的双射$\Phi \colon V \to U$称为**双 Lipschitz 映射**，如果存在常数$M \ge 1$使得
$$ \frac1M |x - y| \le |\Phi(x) - \Phi(y)| \le M |x - y| \qquad \text{for all } x, y \in V . $$

::: proposition prop:esb-change (变量替换)
设$\Phi \colon V \to U$是常数为$M$的双 Lipschitz 映射，设$1 \le p < \infty$和$u \in W^{1,p}(U)$。则$u \circ \Phi \in W^{1,p}(V)$，且几乎处处有$\nabla(u \circ \Phi) = D\Phi^T \, (\nabla u \circ \Phi)$，并且$\lVert u \circ \Phi \rVert_{W^{1,p}(V)} \le C \lVert u \rVert_{W^{1,p}(U)}$。常数$C$只依赖于$n$、$p$和$M$。
:::

::: proof
*测度。* 边长为 $s$、单位为 $U$ 的立方体，包含在以其球心为中心、半径为 $\sqrt n \, s$ 的球内。因此，该立方体在 $\Phi^{-1}$ 下的像，位于一个半径为 $\sqrt n M s$ 的球内。利普希茨映射保持零测集（@thm:cvar-lipschitz-null）。对每个可测集 $A \subseteq U$，用小立方体 $|\Phi^{-1}(A)| \le C_1 |A|$ 覆盖它，且满足 $C_1 = \omega_n n^{n/2} M^n$。由此可得：对简单函数成立，进而对所有可测集 $g \ge 0$ 有 $\int_V g \circ \Phi \, dx \le C_1 \int_U g \, dx$。

*光滑函数。* 设 $u \in C^\infty(U) \cap W^{1,p}(U)$。则 $u \circ \Phi$ 在 $V$ 的紧子集上是利普希茨连续的。$\Phi$ 的各分量是利普希茨连续的，因此 $\Phi$ 几乎处处可微。在这些点上，经典链式法则给出公式，且由 @prop:esb-lipschitz 可知这就是弱梯度。$D\Phi$ 的每个元素至多为 $M$，而第一步给出了该估计。

*所有函数。* 设$u_j \to u$在$W^{1,p}(U)$中满足这样的$u_j$。由估计可知$(u_j \circ \Phi)$是$W^{1,p}(V)$中的柯西序列。由第一步可知$u_j \circ \Phi \to u \circ \Phi$和$\nabla u_j \circ \Phi \to \nabla u \circ \Phi$在$L^p(V)$中成立。因此，该公式及估计对$u$成立。
:::

::: check chk:esb-calculus
1. 设 $u \in H^1(U)$。若 $u$ 有界，则 $\nabla (u^2)$ 是哪个函数，它属于哪个空间？
2. 计算$(\sin x)_+$在$(-\pi, \pi)$上的弱导数。
3. 设 $u \in H^1(U)$ 满足 $\int_U \nabla u \cdot \nabla u_- \, dx \ge 0$。那么关于 $\nabla u_-$ 能得出什么结论？
:::
