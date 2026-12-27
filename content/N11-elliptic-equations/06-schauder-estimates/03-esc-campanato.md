---
title: 积分表示的霍尔德连续性
---

## 振荡积分

弱解以积分而非函数值的形式给出。因此希望在积分中看出霍尔德连续性。设有界可测集 $E$ 的测度为正，且 $g \in L^2(E)$ 取值于 $\mathbb{R}$ 或 $\mathbb{R}^m$，令 $g_E$ 为 $g$ 在 $E$ 上的平均值，并
$$ J(g, E) = \int_E |g - g_E|^2 \, dx . $$ {#eq:esc-oscillation}
我们称$J(g, E)$为*振荡积分*。三条规则使其使用简便：
$$ J(g, E) = \min_m \int_E |g - m|^2 \, dx , \qquad J(g, E) \le J(g, E') \ \text{ for } E \subset E' , \qquad J(g + h, E) \le 2 J(g, E) + 2 J(h, E) . $$ {#eq:esc-oscillation-rules}
最小值取遍所有常数 $m$。第一条规则成立是因为 $\int_E |g - m|^2 \, dx = J(g, E) + |E| \, |g_E - m|^2$。若在较小集合上取 $m = g_{E'}$，便得到第二条规则。第三条规则是 $|p + q|^2 \le 2|p|^2 + 2|q|^2$。

若$g$关于半范数$M$满足霍尔德连续性，则$|g - g(x)| \le M r^\gamma$在$B_r(x)$上成立，且第一条规则给出$J(g, B_r(x)) \le \omega_n M^2 r^{n + 2\gamma}$。令人惊讶的是其逆命题也成立。@fig:esc-campanato表明一个函数对两个不同的指数满足$J$。

::: figure fig:esc-campanato {fig=n11-esc-campanato width=0.95}
一个函数及其在两点处的振荡。（a）函数$u(x) = |x|^{1/2} + \frac12 |x - 1|$在其围绕$0$的三个区间上的平均值。（b）$J(u, B_r(x)) / |B_r|$的根相对于$r$，以对数坐标表示，对应于$x = 0$的斜率为$\frac12$，以及$x = 1$的斜率为$1$。
:::

::: theorem thm:esc-campanato (卡曼托的刻画)
设$U \subset \mathbb{R}^n$为开集且$0 < \gamma \le 1$。设$V \subset U$、$R_0 > 0$和$\kappa > 0$满足集合$U_r(x) = U \cap B_r(x)$在$x \in V$和$0 < r \le R_0$处具有$|U_r(x)| \ge \kappa r^n$。设$u \in L^2(U)$和$M \ge 0$，其中
$$ J(u, U_r(x)) \le M^2 \, r^{n + 2\gamma} \qquad \text{for all } x \in V , \ 0 < r \le R_0 . $$ {#eq:esc-campanato}
则 $u$ 在 $V$ 中几乎处处与一个连续函数相等，我们仍称其为 $u$，并且
$$ |u(x) - u(y)| \le C M |x - y|^\gamma \ \text{ for } x, y \in V, \ |x - y| \le \tfrac12 R_0 , \qquad \sup_V |u| \le C \big( R_0^{-n/2} \lVert u \rVert_{L^2(U)} + R_0^\gamma M \big) . $$ {#eq:esc-campanato-result}
常数$C$仅依赖于$n$、$\gamma$和$\kappa$。
:::

我们称这是**卡曼托关于霍尔德连续性的刻画**。条件$\kappa$在$V = U$下对每个有界凸集成立。若$d$为其直径，且$r \le d$，则$U$包含集合$\{ x + \frac rd (y - x) : y \in U \}$，该集合位于$B_r(x)$内，且测度为$\frac{r^n}{d^n} |U|$。因此$\kappa = |U| / d^n$对所有$r \le d$成立。对于一个球，其值为$2^{-n} \omega_n$，对于一个半球，其值为$2^{-n-1} \omega_n$。

::: proof
记 $u_r(x)$ 为 $u$ 在 $U_r(x)$ 上的平均值。

*减半球上的平均值。* 设 $x \in V$ 和 $0 < r \le R_0$。在 $U_{r/2}(x)$ 上有 $|u_r(x) - u_{r/2}(x)|^2 \le 2 |u - u_r(x)|^2 + 2 |u - u_{r/2}(x)|^2$。在测度至少为 $\kappa (r/2)^n$ 的 $U_{r/2}(x)$ 上积分，并利用 @eq:esc-campanato：
$$ |u_r(x) - u_{r/2}(x)| \le C M r^\gamma . $$
以 $r 2^{-k}$ 代替 $r$。关于 $k \ge 0$ 的和是公比为 $2^{-\gamma}$ 的几何级数。因此 $\bar u(x) = \lim_k u_{r 2^{-k}}(x)$ 存在，且对所有 $0 < r \le R_0$ 有 $|u_r(x) - \bar u(x)| \le C M r^\gamma$。用任意 $\rho \in [\frac r2, r]$ 代替 $\frac r2$ 作同样计算，得 $|u_r(x) - u_\rho(x)| \le C M r^\gamma$。另取起点 $r'$，每个 $r 2^{-k}$ 都有一个数 $r' 2^{-j}$ 落在 $[r 2^{-k-1}, r 2^{-k}]$ 中。因此极限不依赖于 $r$ 的选择。由 @thm:ldiff-lebesgue-differentiation，对几乎所有的 $x \in V$，它等于 $u(x)$。

*两个点。* 设$x, y \in V$和$d = |x - y| \le \frac12 R_0$，$d > 0$。集合$U_d(x)$位于$U_{2d}(x)$和$U_{2d}(y)$中。对$|u_{2d}(x) - u_{2d}(y)|^2 \le 2|u - u_{2d}(x)|^2 + 2|u - u_{2d}(y)|^2$在$U_d(x)$上积分。得到$\kappa d^n \, |u_{2d}(x) - u_{2d}(y)|^2 \le 4 M^2 (2d)^{n + 2\gamma}$。因此
$$ |\bar u(x) - \bar u(y)| \le |\bar u(x) - u_{2d}(x)| + |u_{2d}(x) - u_{2d}(y)| + |u_{2d}(y) - \bar u(y)| \le C M d^\gamma . $$

上确界。$|\bar u(x)| \le |u_{R_0}(x)| + C M R_0^\gamma$，且由柯西-施瓦茨不等式$|u_{R_0}(x)| \le (\kappa R_0^n)^{-1/2} \lVert u \rVert_{L^2(U)}$。
:::

## 两个例子

::: example ex:esc-power-log (幂与对数)
设 $u = |x|^\gamma$ 在 $\mathbb{R}^n$ 上。由缩放 $x = ry$ 得 $J(u, B_r) = r^{n + 2\gamma} J(u, B_1)$，这在 $0$ 处是必然的。对 $x \ne 0$ 和 $r < \frac12 |x|$，函数在 $B_r(x)$ 上光滑，且这时 $J$ 的量级更小，为 $r^{n+2} |x|^{2\gamma - 2}$。$J$ 的指数依赖于点，而定理需要最坏的指数。

现设 $u = \log |x|$。在 $B_r$ 上有 $\log |ry| = \log r + \log |y|$，常数不计。因此 $J(u, B_r) = r^n J(u, B_1)$：这正是条件 @eq:esc-campanato，取 $\gamma = 0$。在其他点附近也成立，且常数与点无关（@chk:esc-campanato）。但 $\log |x|$ 无界。因此该定理对 $\gamma = 0$ 不成立。在证明中，级数 $\sum 2^{-k\gamma}$ 发散。对数再次处在尺度的末端。
:::

满足条件$\gamma = 0$的函数在调和分析中非常重要，N13对此进行了研究。对于本章而言，它们是一种警示。

该条件在$u$于零测集上的变化以及$L^2$极限下是稳定的。它不要求导数，也不要求点处的函数值。因此，大多数椭圆方程解的霍尔德连续性证明，包括第12章关于系统的证明，最终都归结于@thm:esc-campanato。

::: check chk:esc-campanato
1. 对线性函数 $u = p \cdot x$ 计算 $J(u, B_r)$，并求出其指数。
2. 证明 $J(\log |x|, B_r(y)) \le C r^n$，其中 $C$ 与 $y$ 和 $r$ 无关。分别处理 $r < \frac12 |y|$ 和 $r \ge \frac12 |y|$ 两种情形。
3. 设对 $\mathbb{R}^n$ 中所有球，有 $J(u, B_r(x)) \le M^2 r^{n+2\gamma}$，其中 $\gamma > 1$。问 $u$ 是什么？
4. 为何需要关于 $\kappa$ 的条件？看尖点处的情形。
:::
