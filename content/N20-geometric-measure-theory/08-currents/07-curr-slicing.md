---
title: 切片
---

平面截曲面得到一条曲线。当前没有可相交的点，但我们可以用集合 $\{f \le r\}$ 来截它。边界的新部分是切片。

本节中$T \in \mathcal{D}_m(U)$是具有$m \ge 1$的正常电流，$f \colon U \to \mathbb{R}$是具有常数$L$的利普希茨函数。

::: definition def:curr-slice (切片)
当前 $T$ 被 $f$ 在值 $r$ 处的**切片**是如下当前：
$$ \langle T, f, r \rangle = \partial \big( T \llcorner \{ f \le r \} \big) - (\partial T) \llcorner \{ f \le r \} $$ {#eq:curr-slice}
维度为$m - 1$。
:::

第二项去掉旧的边界。至于符号，设$f$为光滑函数。由@eq:curr-product-rule，切片$T \llcorner (\frac1h df)$是它在薄层$\{r < f \le r + h\}$上的极限。所以$df$在前，切片在后，正如外法向量在边界表达式中在前。

::: example ex:curr-disc-slices (圆盘的切片)
设$D$为在$\mathbb{R}^2$中的单位圆盘，$T = [\![D]\!]$与$f(x, y) = x$。设$|r| < 1$和$s = \sqrt{1 - r^2}$。$T \llcorner \{x \le r\}$的边界由圆的一段弧和连接$x = r$的弦组成，外法向量为$e_1$。该弧为$(\partial T) \llcorner \{x \le r\}$。所以
$$ \langle T, f, r \rangle = [\![(r, -s), (r, s)]\!] , \qquad \int_{-1}^1 \mathbf{M}(\langle T, f, r \rangle) \, dr = \int_{-1}^1 2 \sqrt{1 - r^2} \, dr = \pi = \mathbf{M}(T) . $$
在@fig:curr-slice中，弦向上延伸。弧从$(r, s)$绕左侧到$(r, -s)$，所以$\langle \partial T, f, r \rangle = [\![(r, -s)]\!] - [\![(r, s)]\!]$。这是弦边界的相反数。
:::

::: figure fig:curr-slice {fig=n20-curr-slice width=0.95}
（a）圆盘，在$x = r$处切开。弦是切片，弧属于$\partial [\![D]\!]$。（b）切片长度作为$r$的函数。
:::

::: theorem thm:curr-slicing (切片) {lean="none: Mathlib has no currents"}
设$T$和$f$如上所述。

1. $\operatorname{supp} \langle T, f, r \rangle \subset \operatorname{supp} T \cap \{f = r\}$；若$m \ge 2$，则$\partial \langle T, f, r \rangle = - \langle \partial T, f, r \rangle$。
2. 对每个$r$，有$\mathbf{M}(\langle T, f, r \rangle) \le L \liminf_{h \to 0, \, h > 0} \frac1h \lVert T \rVert \big( \{ r < f \le r + h \} \big)$。
3. 函数$r \mapsto \mathbf{M}(\langle T, f, r \rangle)$是可测的，且对于$a < b$
$$ \int_a^b \mathbf{M}(\langle T, f, r \rangle) \, dr \le L \, \lVert T \rVert \big( \{ a < f \le b \} \big) . $$ {#eq:curr-slicing}
特别地，$\int_{-\infty}^\infty \mathbf{M}(\langle T, f, r \rangle) \, dr \le L \, \mathbf{M}(T)$，且几乎每个切片都是正常流。
:::

::: proof
1. 设$\omega$的支撑集不与$\{f = r\}$相交。则$\mathbf{1}_{\{f \le r\}} \, \omega$是光滑的，且$\langle T, f, r \rangle(\omega) = T(d(\mathbf{1}_{\{f \le r\}} \omega)) - \partial T(\mathbf{1}_{\{f \le r\}} \omega) = 0$。若$\omega$的支撑集不与$\operatorname{supp} T$相交，则@eq:curr-slice中的两项均为$0$。对于边界，令$A = \{f \le r\}$。由于$\partial \partial = 0$，
$$ \partial \langle T, f, r \rangle = - \partial \big( (\partial T) \llcorner A \big) = - \Big( \partial \big( (\partial T) \llcorner A \big) - (\partial \partial T) \llcorner A \Big) = - \langle \partial T, f, r \rangle . $$

2. 设$\omega \in \mathcal{D}^{m-1}(U)$，满足$\sup \lVert \omega \rVert \le 1$，并设$h, \kappa > 0$。取光滑递减函数$\gamma \colon \mathbb{R} \to [0, 1]$，在$s \le r + \delta$处为$1$，在$s \ge r + h - \delta$处为$0$，其中$\delta > 0$很小且$|\gamma'| \le (1 + \kappa)/h$。在$\operatorname{supp} \omega$附近，令$f_\varepsilon$为$f$的光滑化。它们在$\operatorname{supp} \omega$上一致收敛到$f$，且$|df_\varepsilon| \le L$。由@eq:curr-product-rule，
$$ T(\gamma(f_\varepsilon) \, d\omega) - \partial T(\gamma(f_\varepsilon) \, \omega) = - T(\gamma'(f_\varepsilon) \, df_\varepsilon \wedge \omega) . $$
由@prop:curr-comass-rules的第 4 部分，右边至多为$(1 + \kappa) \frac{L}{h}$乘以$\operatorname{supp} \omega$中满足$r + \delta \le f_\varepsilon \le r + h - \delta$的那部分的$\lVert T \rVert$测度。当$\varepsilon$很小时，这部分落在$\{r < f \le r + h\}$中。令$\varepsilon \to 0$在左边，由控制收敛定理：
$$ T(\gamma(f) \, d\omega) - \partial T(\gamma(f) \, \omega) \le (1 + \kappa) \frac{L}{h} \, \lVert T \rVert \big( \{ r < f \le r + h \} \big) . $$
现在让$h \to 0$沿一列取值取下极限，并令$\kappa \to 0$。则每一点上$\gamma(f) \to \mathbf{1}_{\{f \le r\}}$，左边收敛到$\langle T, f, r \rangle(\omega)$。

3. 对于固定的$\omega$，数$\langle T, f, r \rangle(\omega)$是关于$\{f \le r\}$的两个积分之差，因此在$r$中是可测的。设$\mathcal{B}$为具有$\omega \in \mathcal{D}^{m-1}(U)$的$\sup \lVert \omega \rVert \le 1$的集合。以$C^1$的范数来看，这是一个可分的度量空间。若$\omega_j \to \omega$在此范数下收敛，则$\langle T, f, r \rangle(\omega_j) \to \langle T, f, r \rangle(\omega)$，因为$T$和$\partial T$具有有限质量。因此，切片的质量是可数稠密集合$\mathcal{B}$上的上确界，且是可测的。函数$F(r) = \lVert T \rVert(\{f \le r\})$是单调递增且有界的。第二部分给出，在$F$可微处，有$\mathbf{M}(\langle T, f, r \rangle) \le L F'(r)$。由@thm:ldiff-monotone可知，这几乎处处成立，且$\int_a^b F' \, dr \le F(b) - F(a)$成立。最后令$a \to -\infty$和$b \to \infty$。由第一部分可知，切片的边界（符号相反）是$\partial T$的一个切片，因此对几乎每一个$r$，它也具有有限质量。
:::

不等式可以是严格的：一条位于$f$的某个水平集上的曲线只有切片$0$。对于可求长流，余面积公式说明了丢失了什么。

::: proposition prop:curr-integral-slices (整流电流的切片) {lean="none: Mathlib has no currents and no coarea formula"}
设$T$为可求长且为正常流，由$E, \theta, \tau$给出。设$\nabla^E f(x) \in T_xE$为$f$沿$E$的梯度。对几乎每个$r$，切片$\langle T, f, r \rangle$是定义在$E_r = \{x \in E : f(x) = r, \ \nabla^E f(x) \ne 0\}$上、重数为$\theta$、定向为$\tau_r$的可求长流，且满足
$$ \frac{\nabla^E f}{|\nabla^E f|} \wedge \tau_r = \tau . $$ {#eq:curr-slice-orientation}
此外$\int_{-\infty}^\infty \mathbf{M}(\langle T, f, r \rangle) \, dr = \int_E |\nabla^E f| \, \theta \, d\mathcal{H}^m$。若$T$是整数流，则几乎每个切片都是整数流。
:::

::: proof
设$\omega \in \mathcal{D}^{m-1}(U)$，$\psi \in C_c^\infty(\mathbb{R})$，并令$\Psi(s) = \int_s^\infty \psi(r) \, dr$。则$\int \psi(r) \mathbf{1}_{\{f(x) \le r\}} \, dr = \Psi(f(x))$。由富比尼定理
$$ \int_{-\infty}^\infty \psi(r) \, \langle T, f, r \rangle(\omega) \, dr = T(\Psi(f) \, d\omega) - \partial T(\Psi(f) \, \omega) . $$
设$f_j$为一列$f$在$\operatorname{supp} \omega$附近的光滑化。对这些光滑化，由@eq:curr-product-rule，右边为$T(\psi(f_j) \, df_j \wedge \omega)$，因为$\Psi' = -\psi$。我们断言，对$j \to \infty$
$$ T(\psi(f_j) \, df_j \wedge \omega) \to \int_E \psi(f) \, \langle d^E f \wedge \omega, \tau \rangle \, \theta \, d\mathcal{H}^m . $$ {#eq:curr-slice-limit}
在$E$的一块$K = g(A)$上，左边是若干项$\int_A \partial_i(f_j \circ g) \, \psi(f_j \circ g) \, b_i \, du$之和，其中函数$b_i \in L^1(A)$与$j$无关。函数$f_j \circ g$一致收敛，所以$\psi(f_j \circ g) \, b_i$在$L^1$中收敛。它们具有同一个 Lipschitz 常数，所以对其导数与$C_c^\infty$函数配对作分部积分（这些函数在$L^1$中稠密），可知导数在$L^\infty$中弱*收敛到$f \circ g$的导数。所以每一项都收敛。所有块之和收敛，因为求和中远处的部分质量很小。

由@eq:curr-wedge-one的计算，$\langle d^E f \wedge \omega, \tau \rangle = |\nabla^E f| \, \langle \omega, \tau_r \rangle$。$f$沿$E$的雅可比行列式为$|\nabla^E f|$。因此，由余面积公式（定理@thm:rcfb-coarea，取$k = 1$），@eq:curr-slice-limit中的极限变为
$$ \int_{-\infty}^\infty \psi(r) \int_{E_r} \langle \omega, \tau_r \rangle \, \theta \, d\mathcal{H}^{m-1} \, dr . $$
这对每个$\psi$都成立。所以对几乎每个$r$，在$\omega$处的切片就是内积分。先取遍$\mathcal{D}^{m-1}(U)$中的一个可数稠密集，在$C^1$的范数下取遍其中的所有$\omega$。对几乎每个$r$，两边都质量有限或在此范数下连续，所以等式对所有$\omega$成立。由@thm:rcfb-coarea，对几乎每个$r$，$E_r$是$(m-1)$-可求长的，且$T_xE_r = \ker d^E f(x)$。$\tau_r$的平面就是这个核。当$m = 1$时，对几乎每个$r$，集合$E_r$是有限的，因为$\int \sum_{E_r} \theta \, dr < \infty$。质量公式是@eq:rcfb-coarea，取$h = \theta$。若$T$是整数流，则由@thm:curr-slicing的第 1 部分，切片的边界是可求长流$\partial T$的一个切片的相反数，该流的边界为$0$。
:::

第九章用切片对维数作归纳。取$f(x) = |x - a|$，不等式@eq:curr-slicing找到一些球，它们把$T$切出很小的切片。

::: check chk:curr-slicing
1. 计算$[\![ [0, 1]^2 ]\!]$被$f(x, y) = x + y$切出的切片$0 < r < 1$，并确定其定向。把质量在$0 < r < 2$上的积分与$L \, \mathbf{M}(T)$比较。
2. 如果在$\operatorname{supp} T$上$f \le r$，那么$\langle T, f, r \rangle$是什么？
3. 如果将$\{f \le r\}$替换为$\{f > r\}$在@eq:curr-slice中，符号会如何变化？
:::
