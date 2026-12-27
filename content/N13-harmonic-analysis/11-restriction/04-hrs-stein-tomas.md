---
title: 斯坦-托马斯定理
---

当曲面具有曲率时，Knapp条件是$q = 2$的充分条件。

::: theorem thm:hrs-stein-tomas (斯坦-托马斯定理) {lean="none: Mathlib has no surface measures on graphs and no restriction estimates"}
设$S$是$\mathbb{R}^n$$n \ge 2$中的一个光滑超曲面。设$\psi \ge 0$是定义在$S$上的具紧支集的光滑函数，使得$S$在$\operatorname{supp} \psi$的每一点处具有非零高斯曲率，并设$\mu = \psi\sigma$。那么对任意$1 \le p \le \frac{2(n+1)}{n+3}$，存在常数$C$使得
$$ \lVert \hat f \rVert_{L^2(\mu)} \le C \, \lVert f \rVert_p \qquad (f \in \mathcal{S}(\mathbb{R}^n)) . $$ {#eq:hrs-stein-tomas}
:::

这是**斯坦-托马斯定理**。对于单位球面，我们取$\psi = 1$。由@lem:hrs-tt-star可知，它同时也说明当$s \ge \frac{2(n+1)}{n-1}$时$\lVert Eg \rVert_{s} \le C \lVert g \rVert_{L^2(\mu)}$成立。

::: example ex:hrs-exponents (小$n$的指数)
$p$的最大值是：在$n = 2$时为$\frac65$，在$n = 3$时为$\frac43$，在$n = 4$时为$\frac{10}{7}$。对偶指数分别为$6$、$4$和$\frac{10}{3}$。当$n \to \infty$时，两者都趋于$2$。
:::

## 指数从何而来

这一段不属于证明。我们把核分割成环$\check\mu = \sum_j K_j$，其中$K_j$是$\check\mu$靠近$|x| = 2^j$的部分（@fig:hrs-pieces）。目前$f \mapsto f * K_j$有两个可用的界。从$L^1$到$L^\infty$，它的范数至多为$\sup |K_j| \le C 2^{-j(n-1)/2}$。从$L^2$到$L^2$，它的范数是$\sup |\hat K_j|$。函数$\hat K_j$是分布在厚度为$2^{-j}$的壳层上的测度$\mu$，因此其大小约为$2^j$。对两者进行插值，可得从$L^p$到$L^{p'}$的幂$2^{j e(p)}$，且$e(p) < 0$当且仅当$p < \frac{2(n+1)}{n+3}$。在端点$e(p) = 0$处，所有环的界大小相同。我们无法将它们相加。

::: figure fig:hrs-pieces {fig=n13-hrs-pieces width=0.95}
左图：平面内的环$2^j \le |x| < 2^{j+1}$，对应$j = 0, 1, 2$。右图：环$j$的界中的指数$e(p) = 1 - \frac{n+1}{2} (\frac{2}{p} - 1)$关于$\frac1p$的图，对应$n = 2$和$n = 3$。它在$\frac1p = \frac{n+3}{2(n+1)}$处取值为$0$，因此在$\frac56$和$\frac34$处也有此取值。
:::

因此，端点还需要另一种切割。我们只沿一个变量进行切割。这样，在其余变量中的$L^2$界没有损失，再由Hardy-Littlewood-Sobolev不等式将各部分相加。

## 证明

::: proof thm:hrs-stein-tomas
*化归为图形。* 我们用有限多个开集覆盖$\operatorname{supp} \psi$，在每个开集中，$S$经过旋转后是图形@eq:hos-graph，并取如@eq:hos-partition所述的那些函数$\eta_j$。于是$\lVert \hat f \rVert_{L^2(\mu)}^2$是各个数$\lVert \hat f \rVert_{L^2(\eta_j \mu)}^2$之和。$f$的旋转会使$\hat f$旋转，但不改变$\lVert f \rVert_p$。所以我们可以设$S$是单个图形$\{(y, h(y)) : y \in V\}$。每一块中，最后一根坐标轴的方向可以不同。令$w(y) = \psi(y, h(y)) \, (1 + |\nabla h(y)|^2)^{1/2}$。这是$C_c^\infty(V)$中的函数，并且
$$ \check\mu(x', t) = \int_V e^{2\pi i x' \cdot y} \, e^{2\pi i t h(y)} \, w(y) \, dy \qquad (x' \in \mathbb{R}^{n-1}, \ t \in \mathbb{R}) . $$ {#eq:hrs-slice}

*一个切片。* 固定$t$，令$K_t(x') = \check\mu(x', t)$，并令$T_t F = F * K_t$作用于$\mathbb{R}^{n-1}$上的函数$F$。由@eq:hrs-slice，函数$K_t$属于$\mathcal{S}(\mathbb{R}^{n-1})$，其变换为$e^{2\pi i t h} \, w$。这是一个有界密度乘以模为$1$的因子。于是由Plancherel定理可得
$$ \lVert T_t F \rVert_2 \le \max |w| \, \lVert F \rVert_2 , \qquad \lVert T_t F \rVert_\infty \le \sup |K_t| \, \lVert F \rVert_1 \le C \, |t|^{-(n-1)/2} \, \lVert F \rVert_1 . $$ {#eq:hrs-slice-bounds}
第一个界与$t$无关。第二个界是@thm:hos-surface-decay，因为$\check\mu(x) = \hat\mu(-x)$且$|(x', t)| \ge |t|$。

*插值。* 令$p = \frac{2(n+1)}{n+3}$，$a = \frac{2}{n+1}$。则$\frac1p = \frac{1 - a}{2} + a$，$\frac{1}{p'} = \frac{1-a}{2}$。由@thm:hip-riesz-thorin，取$\theta = a$，可得
$$ \lVert T_t F \rVert_{p'} \le C \, |t|^{-a(n-1)/2} \, \lVert F \rVert_p = C \, |t|^{-(1 - a)} \, \lVert F \rVert_p \qquad (t \ne 0) . $$ {#eq:hrs-slice-p}

*对切片求和。* 令$f \in \mathcal{S}(\mathbb{R}^n)$，$f_s(x') = f(x', s)$，$\varphi(s) = \lVert f_s \rVert_p$。则$(f * \check\mu)(\cdot, t) = \int_{\mathbb{R}} T_{t-s} f_s \, ds$。由Minkowski不等式和@eq:hrs-slice-p，
$$ \lVert (f * \check\mu)(\cdot, t) \rVert_{L^{p'}(\mathbb{R}^{n-1})} \le C \int_{\mathbb{R}} |t - s|^{-(1-a)} \, \varphi(s) \, ds . $$
在右侧我们看到阶数为$a$、维度为$1$的分数积分。指数符合@thm:hip-hls：我们有$\frac1p - \frac{1}{p'} = a$，以及$1 < p < \frac1a$，因为$\frac{2}{n+3} < \frac12$。所以
$$ \lVert f * \check\mu \rVert_{p'} \le C \, \lVert \varphi \rVert_{L^p(\mathbb{R})} = C \, \lVert f \rVert_p , $$
而@lem:hrs-tt-star在终点处给出@eq:hrs-stein-tomas。

*更小的指数。* 对于$p = 1$，该界以$C = \mu(\mathbb{R}^n)^{1/2}$成立。映射$f \mapsto \hat f$定义在$L^1$上，并可延拓到端点$p$处的$L^p$上；由第11.1节，这两个映射在交集上一致。Riesz-Thorin定理给出它们之间的所有$p$。
:::

证明中，曲率只通过衰减的指数起作用。衰减较慢的曲面对应的定理中$p$更小，我们在@exr:hrs-cone中对锥面进行这一推导。

::: check chk:hrs-stein-tomas
1. 证明利用$\mathbb{R}^{n-1}$中的普朗歇尔定理得到了@eq:hrs-slice-bounds中的第一个界。为什么不能在$p = 2$处取值并沿$s$积分？
2. 哪一步对超平面的一段不成立？
3. 设$\hat f = 1$在$S^2 \subset \mathbb{R}^3$上。定理对$\lVert f \rVert_{4/3}$说明了什么？
:::
