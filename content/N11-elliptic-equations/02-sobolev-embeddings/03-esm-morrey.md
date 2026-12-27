---
title: 莫雷不等式
---

当$p > n$时，细尖的代价很高。高度为$1$的锥，其能量$\int |\nabla u|^p \, dx = \omega_n \varepsilon^{n-p}$在$\varepsilon \to 0$时趋于$\infty$。因此我们期望$\nabla u \in L^p$能控制$u$在相邻两点处的差。为了证明，我们把$u(x)$与一个平均值比较。

## 一个函数与其均值的差

::: definition def:esm-riesz-potential (里斯势)
设$f \colon \mathbb{R}^n \to [0, \infty]$可测。$f$的**里斯势**（Riesz potential）的阶数为$1$，定义为
$$ I_1 f(x) = \int_{\mathbb{R}^n} \frac{f(y)}{|x - y|^{n-1}} \, dy \in [0, \infty] , \qquad x \in \mathbb{R}^n . $$ {#eq:esm-riesz-potential}
对于定义在某个子集上的函数$f$，我们取$f = 0$在该子集外的值。
:::

取$|x - y|^{\alpha - n}$，$0 < \alpha < n$，就得到阶数为$\alpha$的势。许多书会在前面乘一个常数因子。当$n = 3$且$\alpha = 2$时，它就是 N9 中的牛顿势，只差因子$\frac{1}{4\pi}$。

::: lemma lem:esm-riesz-potential (一个函数与其均值的差)
设$K \subset \mathbb{R}^n$为开集、有界且凸，设$d$为其直径，且设$u \in W^{1,1}(K)$。则对几乎每一个$x \in K$
$$ |u(x) - u_K| \le \frac{d^n}{n |K|} \int_K \frac{|\nabla u(y)|}{|x - y|^{n-1}} \, dy . $$ {#eq:esm-mean-bound}
如果$u$在$K$中也属于类$C^1$，则对每一个$x \in K$都成立。
:::

::: proof
计划：对于一个$C^1$类函数，沿线段从$x$到$y$，并在$y$上取平均值。对于一般的$u$，取极限。

*情况$u \in C^1(K) \cap W^{1,1}(K)$.* 兰兰在$g = |\nabla u|$上，本在$K$外，小金在$g = 0$外。对于$x, y \in K$、$x \ne y$，设$\xi = \frac{y - x}{|y - x|}$。从$x$到$y$的线段位于$K$内，所以
$$ |u(x) - u(y)| \le \int_0^{|y - x|} g(x + \rho \xi) \, d\rho \le \int_0^\infty g(x + \rho \xi) \, d\rho . $$
对$y \in K$取平均。最后的积分只依赖于方向$\xi$，且$K \subset B_d(x)$，因为$K$是开的。在以$x$为中心的极坐标下（@thm:cvar-polar；当$n = 1$时，球面是$\{-1, 1\}$，配有计数测度），
$$ |u(x) - u_K| \le \frac{1}{|K|} \int_0^d t^{n-1} \, dt \int_{S^{n-1}} \int_0^\infty g(x + \rho \xi) \, d\rho \, d\sigma(\xi) = \frac{d^n}{n |K|} \int_{\mathbb{R}^n} \frac{g(y)}{|x - y|^{n-1}} \, dy . $$
在最后一步中，我们写出$d\rho = \rho^{1-n} \rho^{n-1} \, d\rho$，然后换回直角坐标。

*一般情形。* 由@thm:esb-meyers-serrin，存在$u_j \in C^\infty(K) \cap W^{1,1}(K)$，使得$u_j \to u$在$W^{1,1}(K)$中成立。这些平均值收敛。对$f \in L^1(K)$，满足$f \ge 0$，Tonelli 定理给出
$$ \int_K I_1 f \, dx = \int_K f(y) \int_K \frac{dx}{|x - y|^{n-1}} \, dy \le n \omega_n d \int_K f \, dy , $$ {#eq:esm-potential-l1}
因为$K \subset B_d(y)$且$\int_{B_d} |z|^{1-n} \, dz = n \omega_n d$。取$f = \big| |\nabla u_j| - |\nabla u| \big| \le |\nabla u_j - \nabla u|$，可见$I_1 |\nabla u_j| \to I_1 |\nabla u|$在$L^1(K)$中成立。对子列，$u_j$和$I_1 |\nabla u_j|$在$K$中几乎处处收敛，于是@eq:esm-mean-bound可过渡到极限。
:::

对于半径为 $r$ 的球 $K$，其因子为 $\frac{(2r)^n}{n \omega_n r^n} = \frac{2^n}{n \omega_n}$。它与 $r$ 无关。

## 霍尔德连续性

::: definition def:esm-holder-space (霍尔德空间)
设$U \subset \mathbb{R}^n$为开集，$0 < \gamma \le 1$，且$m \ge 0$为整数。对$u \colon U \to \mathbb{R}$而言，
$$ [u]_\gamma = \sup_{x, y \in U, \, x \ne y} \frac{|u(x) - u(y)|}{|x - y|^\gamma} . $$ {#eq:esm-seminorm}
Hölder 空间 $C^{m,\gamma}(\bar U)$ 是所有满足所有 $\partial^\alpha u$ 在 $|\alpha| \le m$ 下有界且 $[\partial^\alpha u]_\gamma < \infty$ 在 $|\alpha| = m$ 下成立的 $u \in C^m(U)$ 的集合，其范数为
$$ \lVert u \rVert_{C^{m,\gamma}(\bar U)} = \sum_{|\alpha| \le m} \sup_U |\partial^\alpha u| + \sum_{|\alpha| = m} [\partial^\alpha u]_\gamma . $$
:::

若$[u]_\gamma < \infty$，则$u$是一致连续的。因此它在$\bar U$上有唯一的连续延拓，符号中的横线是合理的。

::: theorem thm:esm-morrey (莫雷不等式)
设$n \ge 1$，$n < p < \infty$，$\gamma = 1 - \frac np$。每个$u \in W^{1,p}(\mathbb{R}^n)$都几乎处处等于一个连续函数，我们也把这个连续函数记为$u$。存在仅依赖$n$和$p$的常数$C$，使得 **Morrey 不等式**成立
$$ |u(x) - u(y)| \le C \, |x - y|^\gamma \, \lVert \nabla u \rVert_{L^p(B)} , \qquad B = B_{2|x-y|}(x) , $$ {#eq:esm-morrey}
对所有$x \ne y$属于$\mathbb{R}^n$，且$\sup |u| \le C \lVert u \rVert_{W^{1,p}(\mathbb{R}^n)}$。特别地，$u \in C^{0,\gamma}(\mathbb{R}^n)$。
:::

::: proof
思路：对测试函数，把引理用于包含这两点的一个凸集。霍尔德不等式控制住势，因为当$p > n$时，$|z|^{1-n}$在$0$附近属于$L^{p'}$。然后取极限。

*势。* 设$R > 0$，$f \in L^p(B_R(x))$且$f \ge 0$。由霍尔德不等式和@prop:cvar-power-integrable
$$ \int_{B_R(x)} \frac{f(y)}{|x - y|^{n-1}} \, dy \le \lVert f \rVert_{L^p(B_R(x))} \Big( \int_{B_R} |z|^{-(n-1)p'} \, dz \Big)^{1/p'} = \Big( \frac{n \omega_n}{\gamma p'} \Big)^{1/p'} R^\gamma \, \lVert f \rVert_{L^p(B_R(x))} . $$ {#eq:esm-potential-holder}
这里 $n - (n-1) p' = p' \big( \frac{n}{p'} - n + 1 \big) = p' \big( 1 - \frac np \big) = \gamma p' > 0$。

*两个点。* 设$u$为一个检验函数，$x \ne y$和$r = |x - y|$。透镜$K = B_{2r}(x) \cap B_{2r}(y)$位于@fig:esm-morrey中，是凸的，并包含$x$和$y$。它的直径至多为$4r$。它包含$x$与$y$中点周围的半径为$r$的球，因此$|K| \ge \omega_n r^n$。点$x$与@eq:esm-potential-holder的引理，其中$R = 2r$和$f = |\nabla u|$在$K$上，$f = 0$在$K$外，给出
$$ |u(x) - u_K| \le \frac{(4r)^n}{n \omega_n r^n} \Big( \frac{n \omega_n}{\gamma p'} \Big)^{1/p'} (2r)^\gamma \, \lVert \nabla u \rVert_{L^p(K)} = C r^\gamma \, \lVert \nabla u \rVert_{L^p(K)} . $$
同样的界对$|u(y) - u_K|$成立。两者之和为@eq:esm-morrey，因为$K \subset B_{2r}(x)$。

*大小。* 设$u$为测试函数，$B = B_1(x)$。由霍尔德不等式，$|u_B| \le |B|^{-1/p} \lVert u \rVert_{L^p(B)}$。对$K = B$和@eq:esm-potential-holder应用引理，取$R = 1$，把$|u(x) - u_B|$控制在$C \lVert \nabla u \rVert_{L^p}$以内。所以对所有$x$都有$|u(x)| \le C \lVert u \rVert_{W^{1,p}}$。

*极限。* 设 $u \in W^{1,p}(\mathbb{R}^n)$，并取检验函数 $u_j \to u$ 属于 $W^{1,p}(\mathbb{R}^n)$。由$u_j - u_k$的最后一个估计可知，它们一致收敛。极限函数是连续的，并且几乎处处等于 $u$。两个不等式在取极限后仍成立。
:::

::: figure fig:esm-morrey {fig=n11-esm-morrey width=0.7}
两个点 $x$ 和 $y$ 相距 $r$，以它们为中心、半径为 $2r$ 的两个球体，以及它们形成的透镜 $K$。每一点上的值与 $K$ 上的平均值进行比较。以中间点为中心、半径为 $r$ 的虚线球体位于 $K$ 内。
:::

::: example ex:esm-morrey-sharp (这个指数是最优的。)
设 $p > n$，$\gamma = 1 - \frac np$ 和 $\gamma < \beta \le 1$。选取 $b$ 满足 $\gamma < b < \beta$。由 @prop:esb-powers（取 $a = -b$）可知函数 $|x|^b$ 属于 $W^{1,p}(B_1)$，因为 $(1 - b) p < (1 - \gamma) p = n$。但当 $x \to 0$ 时，$\frac{|x|^b - 0}{|x|^\beta} \to \infty$ 成立。因此不存在这样的指数 $\beta > \gamma$。对于 $n = 2$ 和 $p = 4$，该指数为 $\gamma = \frac12$。
:::

缩放也能给出指数 $\gamma$：如果 $|u(x) - u(y)| \le C |x - y|^\gamma \lVert \nabla u \rVert_{L^p}$ 对所有检验函数成立，则对 $u_r$ 应用 @eq:esm-scaling，可推出 $r^\gamma = r^{1 - n/p}$。对于 $n = 1$，不需要这个引理。在那里，对 $u(x) - u(y) = \int_y^x u' \, dt$ 应用霍尔德不等式可得 $\gamma = 1 - \frac1p$，常数为 $1$。

::: check chk:esm-morrey
@eq:esm-potential-holder中的常数当 $p \to n$ 时趋于 $\infty$。是哪个积分造成了这一点？这是证明中的偶然现象吗？
:::
