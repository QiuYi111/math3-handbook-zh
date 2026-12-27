---
title: 稳定解与德吉奥尔吉猜想
---

## 能量的二阶导数

两种金属，或同一合金的两个相，在一层薄层处相接。模型用一个函数$u$，在一个相中其值接近$1$，在另一相中接近$-1$，并考虑能量
$$ E(u) = \int \Big( \frac12 |\nabla u|^2 + \frac14 (1 - u^2)^2 \Big) \, dx . $$ {#eq:eei-allen-cahn-energy}
第一项不喜欢陡峭的过渡层，第二项不喜欢相之间的中间值。临界点满足**Allen-Cahn方程** [@allencahn1979]。
$$ -\Delta u = u - u^3 . $$ {#eq:eei-allen-cahn}
我们在自然界中看到的是那些小扰动无法破坏的临界点。所以我们考察二阶导数。

设$f$在$\mathbb{R}$上属于$C^1$类，$U \subset \mathbb{R}^n$为开集，可以无界。对$-\Delta u = f(u)$的解和紧支集扰动$\xi$，$u + s\xi$的能量在$s = 0$处有二阶导数$\int ( |\nabla \xi|^2 - f'(u) \xi^2 )$。

::: definition def:eei-stable (稳定解)
$u$在$-\Delta u = f(u)$中关于$U$属于类$C^2$的解是一个**稳定解**，如果
$$ \int_U |\nabla \xi|^2 \, dx \ge \int_U f'(u) \, \xi^2 \, dx \qquad \text{for all } \xi \in C_c^\infty(U) . $$ {#eq:eei-stable}
:::

若$U$有界且$f'(u)$有界，则@eq:eei-stable表明，由@eq:eei-minmax，$-\Delta - f'(u)$在$U$中的第一特征值$\ge 0$。第一特征值是关于正函数的结论，这就是我们所用的检验。

::: proposition prop:eei-positive-stable (一个正函数证明了稳定性)
设$u$在$U$上是$C^2$类函数，且$-\Delta u = f(u)$。若存在$v > 0$在$U$上是$C^2$类函数，且$-\Delta v \ge f'(u) v$，则$u$是稳定的。
:::

::: proof
设$\xi \in C_c^\infty(U)$。把不等式乘以$\xi^2 / v \ge 0$并分部积分：
$$ \int_U f'(u) \, \xi^2 \, dx \le \int_U \nabla v \cdot \nabla \frac{\xi^2}{v} \, dx = \int_U \Big( 2 \xi \nabla \xi \cdot \frac{\nabla v}{v} - \xi^2 \frac{|\nabla v|^2}{v^2} \Big) \, dx \le \int_U |\nabla \xi|^2 \, dx , $$
因为$2 a \cdot b - |b|^2 \le |a|^2$，其中$a = \nabla \xi$，$b = \xi \nabla v / v$。
:::

设$f$为$C^\infty$类函数，且$u$是$\mathbb{R}^n$中沿某一方向递增的解，即$\partial_n u > 0$。由@prop:esc-semilinear，$u$属于$C^\infty$类，所以可以对方程求导：$v = \partial_n u$满足$-\Delta v = f'(u) v$。因此$u$是稳定的。

::: example ex:eei-log (稳定性取决于维度)
对$n \ge 3$，函数$v = |x|^{-(n-2)/2}$在$\mathbb{R}^n \setminus \{0\}$上满足$-\Delta v = \frac{(n-2)^2}{4} \, |x|^{-2} v$。证明中的计算给出
$$ \int |\nabla \xi|^2 \, dx \ge \frac{(n-2)^2}{4} \int \frac{\xi^2}{|x|^2} \, dx \qquad \text{for all } \xi \in C_c^\infty(\mathbb{R}^n \setminus \{0\}) . $$ {#eq:eei-hardy}
这是哈代不等式。常数是最优的：对$\xi = |x|^{-(n-2)/2} \, \psi(\log |x|)$，两个积分之商为$\frac{(n-2)^2}{4} + \int \psi'^2 / \int \psi^2$，而最后的分数可以任意小。

现在设$u = -2 \log |x|$。它满足$-\Delta u = \frac{2(n-2)}{|x|^2} = f(u)$，其中$f(s) = 2(n-2) e^s$，且$f'(u) = f(u)$。所以$u$稳定当且仅当$2(n-2) \le \frac{(n-2)^2}{4}$，即$n \ge 10$。这个无界解是稳定的，但只在高维时如此。
:::

这个例子说明了可能成立的上限。设$U$有界且边界光滑，设$f \ge 0$递增且凸，且$f(s)/s \to \infty$。Cabré、Figalli、Ros-Oton和Serra在2020年证明：$\bar U$上$C^2$类的稳定解，若在$\partial U$上满足$u = 0$的条件，则其界仅依赖于$U$和$f$，前提是$n \le 9$[@cabre2020]。我们不证明这一点。

## 一个变量就够了

::: example ex:eei-layer (轮廓)
寻找@eq:eei-allen-cahn的一个解，它只依赖于$y$，并从$-1$变到$1$。有$-g'' = g - g^3$。乘以$g'$并积分：$\frac12 g'^2 = \frac14 (1 - g^2)^2$，其中常数为$0$，因为在无穷远处$g' \to 0$且$g^2 \to 1$。所以$g' = \frac{1}{\sqrt2} (1 - g^2)$，且
$$ g(y) = \tanh \frac{y - y_0}{\sqrt2} . $$ {#eq:eei-profile}
其单位面积的能量为$\int_{-\infty}^\infty g'^2 \, dy = \int_{-1}^1 \frac{1 - g^2}{\sqrt2} \, dg = \frac{2 \sqrt2}{3} = 0.9428$。这个数值是该层的表面张力。
:::

1978年，德吉奥尔吉提出[@degiorgi1979]：设$u$是@eq:eei-allen-cahn在整个$\mathbb{R}^n$中的有界解，且$\partial_n u > 0$。那么$u$的水平集是否是超平面，至少在$n \le 8$时？此时$u$沿某个方向是轮廓@eq:eei-profile。我们在平面情形证明了这一点。工具是一个带权重的Liouville型定理，而我们对这个权重几乎一无所知。

::: lemma lem:eei-liouville (一个带权的利奥维尔定理)
设$\varphi > 0$在$\mathbb{R}^n$上属于类$C^1$，$\sigma$属于类$C^2$，且满足$\operatorname{div}(\varphi^2 \nabla \sigma) = 0$。假设有常数$C$，使得
$$ \int_{B_R} \varphi^2 \sigma^2 \, dx \le C R^2 \qquad \text{for all } R \ge 1 . $$ {#eq:eei-growth}
则$\sigma$是常数。
:::

::: proof
设$\eta$为在$B_R$上满足$\eta = 1$、在$B_{2R}$之外满足$\eta = 0$、且满足$|\nabla \eta| \le \frac1R$的利普希茨函数。将方程乘以$\eta^2 \sigma$并分部积分：
$$ I = \int \eta^2 \varphi^2 |\nabla \sigma|^2 \, dx = -2 \int \eta \, \varphi^2 \sigma \, \nabla \eta \cdot \nabla \sigma \, dx \le 2 \Big( \int_{B_{2R} \setminus B_R} \eta^2 \varphi^2 |\nabla \sigma|^2 \, dx \Big)^{1/2} \Big( \int \varphi^2 \sigma^2 |\nabla \eta|^2 \, dx \Big)^{1/2} . $$
由@eq:eei-growth，最后一个因子至多为$2 \sqrt C$。另一个因子至多为$I^{1/2}$，所以对每个$R$，$I \le 16 C$。因此$\int_{\mathbb{R}^n} \varphi^2 |\nabla \sigma|^2 \, dx$有限。它在$B_{2R} \setminus B_R$上的部分当$R \to \infty$时趋于$0$，而不等式给出$I \to 0$。所以$\nabla \sigma = 0$。
:::

在平面情形，这解决了整个问题。所有沿某一方向递增的有界解都具有@fig:eei-profile的轮廓。

::: theorem thm:eei-de-giorgi-plane (平面中的德·吉奥尔吉猜想)
设$u$是$-\Delta u = u - u^3$在$\mathbb{R}^2$中的$C^2$类有界解，且$\partial_y u > 0$。则存在单位向量$e$，满足$e_2 > 0$，以及数$s_0$，使得
$$ u(z) = \tanh \frac{z \cdot e - s_0}{\sqrt2} \qquad \text{for all } z \in \mathbb{R}^2 . $$
:::

::: proof
由@prop:esc-semilinear，$u$属于$C^\infty$类。由@prop:emx-bernstein，取$R = 1$，在平面中每个半径为$1$的球内，$u$的梯度有界。

*一个方向。* 设$\varphi = u_y > 0$，$\sigma = u_x / u_y$。则$u_x$和$u_y$都满足线性方程$-\Delta w = f'(u) w$。所以
$$ \operatorname{div}(\varphi^2 \nabla \sigma) = \operatorname{div}(u_y \nabla u_x - u_x \nabla u_y) = u_y \Delta u_x - u_x \Delta u_y = 0 . $$
由于$\varphi \sigma = u_x$有界，$\int_{B_R} \varphi^2 \sigma^2 \le C R^2$。这里我们使用维度$2$。由@lem:eei-liouville可知，$\sigma$是一个常数$\kappa$。因此$\nabla u = u_y \, (\kappa, 1)$，且$u$在垂直于$e = (\kappa, 1) / \sqrt{1 + \kappa^2}$的线上是常数。故$u(z) = g(z \cdot e)$，其中$g$是关于一个变量$g' > 0$的函数，且$-g'' = g - g^3$。

*轮廓。* $g$有界且单调递增，因此在 $-\infty$ 和 $\infty$ 处有极限 $g_- < g_+$。函数 $\frac12 g'^2 - \frac14 (1 - g^2)^2$ 的导数为 $g' (g'' + g - g^3) = 0$，所以它是常数 $h$。由于 $g$ 有界，存在点 $s_j \to \infty$ 满足 $g'(s_j) \to 0$，同样在 $-\infty$ 处也存在这样的点。因此 $h = -\frac14 (1 - g_\pm^2)^2$。此外，$g''$ 收敛于 $g_\pm^3 - g_\pm$，且该极限为 $0$，否则 $g'$ 将无界。所以 $g_\pm \in \{ -1, 0, 1 \}$。值 $0$ 给出 $h = -\frac14$，值 $\pm 1$ 给出 $h = 0$。因此 $g_- = -1$、$g_+ = 1$ 和 $h = 0$，而 @ex:eei-layer 给出 $g$。
:::

::: figure fig:eei-profile {fig=n11-eei-profile width=0.95}
(a) 预测曲线 $\tanh(s / \sqrt2)$（实线）及其能量密度（虚线），以及积分 $0.9428$。 (b) $u(x, y) = \tanh \frac{x + 2y}{\sqrt{10}}$ 的等值线，对应于 $-0.9$、$-0.5$、$0$、$0.5$ 和 $0.9$ 的值。这些等值线是平行的，垂直于向量 $e$。
:::

前半部分证明对每一类 $C^\infty$ 的 $f$ 都成立。对于 $n = 3$，@eq:eei-growth 中的积分可能增长如 $R^3$，需要对球内的能量给出更好的估计（@exr:eei-three-dimensions）。

当前情况如下。Ghoussoub 和 Gui 在1998年证明了 $n = 2$ 情况 [@ghoussoubgui1998]，Ambrosio 和 Cabré 在2000年证明了 $n = 3$ 情况 [@ambrosiocabre2000]。对于 $4 \le n \le 8$，Savin 在2009年在附加条件 $u \to \pm 1$ 下证明了 $x_n \to \pm \infty$ [@savin2009]。对于 $n \ge 9$，这是错误的：del Pino、Kowalczyk 和 Wei 在2011年构造了一个反例 [@delpino2011]。数字 $8$ 来自最小曲面，其等值面在大尺度上类似于 $u$。

::: check chk:eei-stable
1. 常数解$u = 0$是否为@eq:eei-allen-cahn在$\mathbb{R}^n$中的稳定解？$u = 1$呢？
2. 在$(0, l)$中，将$u = 0$视为@eq:eei-allen-cahn的零边界值解。对于哪些$l$它是稳定的？
3. 证明轮廓@eq:eei-profile是稳定的，具有@prop:eei-positive-stable。
4. @thm:eei-de-giorgi-plane 的证明中使用了 $\partial_y u > 0$。
:::
