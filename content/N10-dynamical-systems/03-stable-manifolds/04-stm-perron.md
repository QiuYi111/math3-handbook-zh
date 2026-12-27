---
title: 佩龙方法
---

哈达玛方法同时移动整张图。佩龙方法移动单个轨道 [@perron1929]。一个点的正向轨道保持有界时，它就落在稳定流形上；有界的轨道就是一个方程的解，其中不稳定部分从未来求和得到。N4 曾用这个想法处理平面流的鞍点（@prop:lzn-planar-saddle）。这里，它给出任意维映射的稳定流形，并由此完成流的稳定流形定理的证明。

## 轨道作为不动点

设$f = A + F$满足@eq:stm-small。当对所有$k$都有$x_{k+1} = A x_k + F(x_k)$时，序列$(x_k)_{k \ge 0}$称为轨道。在稳定部分，这是一个向前递推的关系，把各步相加得到$x_{k,s} = A_s^k x_{0,s} + \sum_{i < k} A_s^{k-1-i} F_s(x_i)$。在不稳定部分，我们解出$x_{k,u} = A_u^{-1}(x_{k+1,u} - F_u(x_k))$，并从未来开始反向递推。递推$m$步后，
$$ x_{k,u} = A_u^{-m} x_{k+m,u} - \sum_{j=0}^{m-1} A_u^{-(j+1)} F_u(x_{k+j}) . $$
如果轨道有界，第一项在$m \to \infty$时趋于$0$，因为$\lVert A_u^{-m} \rVert \le \lambda^m$。因此，满足$x_{0,s} = \xi$的有界轨道有
$$ x_k = A_s^k \xi + \sum_{i=0}^{k-1} A_s^{k-1-i} F_s(x_i) - \sum_{j \ge 0} A_u^{-(j+1)} F_u(x_{k+j}) \qquad (k \ge 0) , $$ {#eq:stm-sum}
是$E^s$中的前两项与$E^u$中最后一项之和。反过来，@eq:stm-sum的有界解就是一条轨道，只要计算$x_{k+1} - A x_k$即可验证。

::: proposition prop:stm-perron (佩龙求和方程)
假设 @eq:stm-small，对于 $\xi \in E^s$，让 $T_\xi$ 向 @eq:stm-sum 的右侧发送一个有界序列 $(x_k)$。那么 $T_\xi$ 是 $\mathbb{R}^n$ 中有界序列空间 $\ell^\infty$ 的压缩映射，压缩常数为 $\delta / (1 - \lambda) < \frac12$。其不动点 $x(\xi)$ 是唯一具有在 $k = 0$ 处稳定部分 $\xi$ 的有界轨道，且具有有界正向轨道的点的集合是图形
$$ \psi(\xi) = -\sum_{j \ge 0} A_u^{-(j+1)} F_u\big( x(\xi)_j \big) , $$ {#eq:stm-perron-psi}
从$E^s$到$E^u$的映射，满足$\psi(0) = 0$，利普希茨常数为$1$。对每个满足$\lambda + \delta < \theta < 1$的$\theta$，都存在$C$，满足$\lVert x(\xi)_k \rVert \le C \theta^k \lVert \xi \rVert$。
:::

::: proof
对有界序列 $x$ 和 $y$，$T_\xi x - T_\xi y$ 的稳定部分的范数至多为 $\sum_{i < k} \lambda^{k-1-i} \delta \lVert x - y \rVert_\infty \le \frac{\delta}{1 - \lambda} \lVert x - y \rVert_\infty$，不稳定部分的范数至多为 $\sum_{j \ge 0} \lambda^{j+1} \delta \lVert x - y \rVert_\infty \le \frac{\lambda\delta}{1 - \lambda} \lVert x - y \rVert_\infty$。采用最大范数时得到常数 $\delta / (1 - \lambda)$，由 @eq:stm-small 可知它小于 $\frac12$。由@thm:cmap-banach，$T_\xi$ 恰有一个不动点；按上面的讨论，它就是唯一稳定部分为 $\xi$ 的有界轨道。它的起点是$\xi + \psi(\xi)$。

算子 $T_\xi$ 与 $T_\eta$ 相差一项 $A_s^k(\xi - \eta)$，其范数至多为 $\lVert \xi - \eta \rVert$，所以 $\lVert x(\xi) - x(\eta) \rVert_\infty \le \lVert \xi - \eta \rVert + \frac12 \lVert x(\xi) - x(\eta) \rVert_\infty$，且 $\lVert x(\xi) - x(\eta) \rVert_\infty \le 2 \lVert \xi - \eta \rVert$。因此由@eq:stm-perron-psi得$\lVert \psi(\xi) - \psi(\eta) \rVert \le \frac{\lambda\delta}{1 - \lambda} \cdot 2 \lVert \xi - \eta \rVert \le \lVert \xi - \eta \rVert$。由于$T_0$固定零序列，故$\psi(0) = 0$。

为了得到衰减，使用范数 $\lVert x \rVert_\theta = \sup_k \theta^{-k} \lVert x_k \rVert$。同样的求和配上权重，就给出这个范数下$T_\xi$的常数的估计：它不超过$\delta / (\theta - \lambda) < 1$，且 $\theta^{-k} \lVert A_s^k \xi \rVert \le \lVert \xi \rVert$。所以$T_\xi$有一个不动点，满足$\lVert x \rVert_\theta < \infty$，这就是$x(\xi)$，并且 $\lVert x(\xi) \rVert_\theta \le \lVert \xi \rVert / \big( 1 - \delta / (\theta - \lambda) \big)$。
:::

对于@prop:stm-parabola中的映射，$F = (0, -\frac74 x^2)$没有稳定部分，所以 $x_k = \xi / 2^k$，而求和式直接给出整条轨道：
$$ y_k = \sum_{j \ge 0} 2^{-(j+1)} \cdot \frac74 \cdot \frac{\xi^2}{4^{k+j}} = \frac{7 \xi^2}{8 \cdot 4^k} \sum_{j \ge 0} 8^{-j} = \frac{\xi^2}{4^k} = x_k^2 . $$
当$F_u$也依赖于不稳定坐标时，必须通过迭代来寻找不动点。@fig:stm-perron展示了此类映射的前几次迭代$T_\xi^m(0)$。

::: figure fig:stm-perron {fig=n10-stm-perron panels=2 width=1.0}
关于$f(x, y) = (x/2, \, 2y - x^2 + y^2)$的佩龙方法。（a）由@eq:stm-perron-psi（用强调色画出）算出的$0$的稳定流形，以及$x(\xi)$在$\xi = 0.8$下的轨道。（b）对$k = 0, \dots, 7$，序列$T_\xi^m(0)$的缩放后的不稳定部分$4^k y_k$：$m = 1, 2, 3, 4$为浅到深，不动点为强调色。它们趋于$\frac47 \xi^2$，所以$y_k$按$4^{-k}$衰减；并且当$m$增大时，它们收敛。
:::

## 流

::: theorem thm:stm-stable-manifold-flows (流的稳定流形定理)
@thm:lzn-stable-manifold成立。设$p$是$x' = f(x)$的一个双曲平衡点，$f$属于$C^k$类，$k \ge 1$。在$p$附近的小球里，局部稳定集是一个图像，它是在$E^s$中$0$的一个邻域上的$C^k$映射$\psi$的图像，其中映射的值域在$E^u$中，并且满足$\psi(0) = 0$和$D\psi(0) = 0$。这个集合上的解以指数速度趋于$p$。
:::

::: proof
把$p$移到$0$，并写成$z' = Bz + G(z)$。把$B$和$-B$分别限制到$E^s$和$E^u$上，再用@lem:lzn-adapted，就得到$E^s$和$E^u$上的范数，以及一个$\alpha > 0$，使得对所有$t \ge 0$，$v \in E^s$满足$\lVert e^{tB} v \rVert \le e^{-\alpha t} \lVert v \rVert$，$\lVert e^{-tB} v \rVert \le e^{-\alpha t} \lVert v \rVert$满足$v \in E^u$。再按@prop:hgr-cutoff把$G$截断，使它在整个$\mathbb{R}^n$上的利普希茨常数为$\delta \le \alpha / 4$。

*存在性。* 常数变易法把在$t = 0$处稳定部分为$\xi$的有界解，化为下式（补：下文定义）的不动点：
$$ T_\xi(z)(t) = e^{tB} \xi + \int_0^t e^{(t - \tau) B} G_s(z(\tau)) \, d\tau - \int_t^\infty e^{(t - \tau) B} G_u(z(\tau)) \, d\tau $$ {#eq:stm-perron-flow}
这个算子定义在从$[0, \infty)$到$\mathbb{R}^n$的有界连续映射上，是@eq:stm-sum的积分类比。@prop:lzn-planar-saddle的证明同样成立，只是把两个速率都换成$\alpha$，把绝对值换成上面定义的范数。$T_\xi$是压缩映射，压缩常数为$\delta / \alpha \le \frac14$，它的不动点$z_\xi$是唯一的有界解；有界解都从$\psi(\xi) = -\int_0^\infty e^{-\tau B} G_u(z_\xi(\tau)) \, d\tau$的图像开始；并且$\lVert z_\xi(t) \rVert \le 2 e^{-\alpha t / 2} \lVert \xi \rVert$。

*光滑性。* 由@thm:dep-differentiable可知，截断系统的时一映射$\varphi_1$是$C^k$微分同胚，它的双曲不动点是$0$和$D\varphi_1(0) = e^B$（@prop:hgr-time-one），其稳定子空间和不稳定子空间分别是$E^s$和$E^u$。由@thm:stm-smooth可知，在一个小球$B_r$内，它的局部稳定集是关于$E^s$的一个$C^k$映射的图像，且与$E^s$相切。该集合上的点在$\varphi_1$作用下具有有界轨道；由格朗沃尔不等式（@thm:dep-gronwall）可知，其解在每个区间$[m, m + 1]$上都被一个常数所限制，这个常数是它在$m$处取值的固定倍数。因此，解是有界的，该点位于$\psi$的图像上。反之，若一点$\xi + \psi(\xi)$满足$\lVert \xi \rVert < r/2$，则对所有$t \ge 0$都有$\lVert z_\xi(t) \rVert < r$，故该点位于$\varphi_1$的局部稳定集中。这两个集合都是关于$E^s$的图像，因此在$0$附近，映射$\psi$与一个$C^k$映射一致，该映射与$E^s$相切。
:::

流的证明利用映射定理，通过时一映射得到光滑性。也可以直接从@eq:stm-perron-flow得出，因为依赖参数的压缩映射，其不动点也光滑地依赖于该参数。这条路径需要$z \mapsto G \circ z$在函数空间上的可微性，这正是N3的@prop:bder-superposition所讨论的内容。

::: check chk:stm-perron
1. 由$x_{k+1} = A x_k + F(x_k)$推导$m = 2$时@eq:stm-sum的不稳定部分。
2. 对$f(x, y) = (x/2, \, 2y + x^2)$，解@eq:stm-sum，并求出稳定集。
3. 为何该方法对无界轨道失效？推导过程中的哪一步出错？
:::
