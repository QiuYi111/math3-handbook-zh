---
title: 像与同伦
---

光滑映射会将微分形式拉回，因此它会推动电流向前。如果映射发生移动，其像会扫出一个维度多一的电流。这给出了同伦公式和锥。

## 图片

设 $V \subset \mathbb{R}^p$ 为开集，设 $f \colon U \to V$ 为光滑的。设 $T \in \mathcal{D}_m(U)$，且 $f$ 在 $\operatorname{supp} T$ 上是*恰当的*：对每个紧致集 $K \subset V$，集合 $f^{-1}(K) \cap \operatorname{supp} T$ 也是紧致的。若 $T$ 具有紧支集，则这对每一个 $f$ 都成立。*像* $f_\# T \in \mathcal{D}_m(V)$ 是
$$ f_\# T(\omega) = T(\chi \, f^*\omega) , $$ {#eq:curr-image}
其中 $\chi \in C_c^\infty(U)$ 是 $1$ 在 $f^{-1}(\operatorname{supp} \omega) \cap \operatorname{supp} T$ 附近的值。两个这样的 $\chi$ 得到相同的数值，因为两种形式在 $\operatorname{supp} T$ 附近差值消失。若 $\omega_j \to \omega$ 出现在 $\mathcal{D}^m(V)$ 中，则一个 $\chi$ 可以代表所有 $j$，因此 $f_\# T$ 是一个电流。

由于$d(f^*\omega) = f^*d\omega$（@thm:dfm-pullback-d）以及$d\chi = 0$在支撑部分附近成立，故$\partial f_\# T = f_\# \partial T$。另外，若两边均有定义，则$(g \circ f)_\# T = g_\#(f_\# T)$，且$\operatorname{supp} f_\# T \subset f(\operatorname{supp} T)$。由@prop:curr-comass-rules的第5部分可知，对$T$的有限质量成立。
$$ \mathbf{M}(f_\# T) \le \int_U \lVert \Lambda_m Df \, \vec{T} \rVert \, d\lVert T \rVert \le \Big( \sup_{\operatorname{supp} T} \lVert Df \rVert \Big)^m \mathbf{M}(T) . $$ {#eq:curr-image-mass}

::: example ex:curr-cube-map (单位圆在立方映射下的情况)
设$S$为单位圆，逆时针方向运行，$f(z) = z^3$位于$\mathbb{C} = \mathbb{R}^2$上。$f$在$S$上的限制是$\theta \mapsto 3\theta$。对于一个$1$形式，在$\omega = a(\theta) \, d\theta$上满足$S$，则$f_\#[\![S]\!](\omega) = \int_0^{2\pi} a(3\theta) \, 3 \, d\theta = 3 \int_0^{2\pi} a(\theta) \, d\theta$。因此$f_\#[\![S]\!] = 3 [\![S]\!]$成立。质量增长了因子$3 = \sup_S \lVert Df \rVert$，且@eq:curr-image-mass为等式。在@fig:curr-multiplicity中，曲线的各部分在投影到一条直线时会相互抵消或相加。
:::

::: figure fig:curr-multiplicity {fig=n20-curr-multiplicity width=0.95}
(a) $z \mapsto z^3$ 下的单位圆，画得略偏离圆周。当前的电流为 $3 [\![S]\!]$。 (b) 一条S形曲线及其在一条直线上的投影。在中间部分，曲线左右来回波动。该部分的重数为 $1 - 1 + 1 = 1$。
:::

## 同伦公式

设$J$为一个包含$[0, 1] \subset J$的开区间。在$J \times U$上的形式为$\omega = \alpha_t + dt \wedge \beta_t$，其中$\alpha_t$和$\beta_t$不包含$dt$，且关于$t$光滑变化。对于$T \in \mathcal{D}_m(U)$，令
$$ ([\![0, 1]\!] \times T)(\omega) = \int_0^1 T(\beta_t) \, dt \qquad \text{for } \omega \in \mathcal{D}^{m+1}(J \times U) . $$ {#eq:curr-product}
函数$T(\beta_t)$在$t$内连续。对于有向曲面$M$，这是$[\![ [0, 1] \times M ]\!]$，方向为$\partial_t$优先。设$\omega$的度为$m$。则$d\omega = d_x \alpha_t + dt \wedge ( \partial_t \alpha_t - d_x \beta_t )$，其中$d_x$是$U$中的导数。所以
$$ ([\![0, 1]\!] \times T)(d\omega) = \int_0^1 \frac{d}{dt} T(\alpha_t) \, dt - \int_0^1 \partial T(\beta_t) \, dt , $$
并且以$([\![s]\!] \times T)(\omega) = T(\alpha_s)$为依据，这就是
$$ \partial( [\![0, 1]\!] \times T ) = [\![1]\!] \times T - [\![0]\!] \times T - [\![0, 1]\!] \times \partial T . $$ {#eq:curr-product-boundary}

::: theorem thm:curr-homotopy (同伦公式) {lean="none: Mathlib has no currents"}
设$h \colon J \times U \to V$在$[0, 1] \times \operatorname{supp} T$上光滑且良态。设$f = h(0, \cdot)$和$g = h(1, \cdot)$。则对$T \in \mathcal{D}_m(U)$
$$ g_\# T - f_\# T = \partial \, h_\#( [\![0, 1]\!] \times T ) + h_\#( [\![0, 1]\!] \times \partial T ) , $$ {#eq:curr-homotopy}
最后一项是 $0$ 对于 $m = 0$。如果 $T$ 有有限质量，则
$$ \mathbf{M} \big( h_\#( [\![0, 1]\!] \times T ) \big) \le \int_0^1 \int_U |\partial_t h| \, \lVert D_x h \rVert^m \, d\lVert T \rVert \, dt . $$ {#eq:curr-homotopy-mass}
:::

::: proof
$[\![0, 1]\!] \times T$的支撑位于$[0, 1] \times \operatorname{supp} T$，因此函数有定义。将$h_\#$应用于@eq:curr-product-boundary，并使用$h_\# \partial = \partial h_\#$。由于$h$在$\{1\} \times U$上是$g$，在$\{0\} \times U$上是$f$，前两项得到$g_\# T - f_\# T$。这等于@eq:curr-homotopy。

对于质量，设 $\omega$ 的对偶质量至多为 $1$。质量 $h^*\omega$ 的部分 $\beta_t$ 满足 $\langle \beta_t, \xi \rangle = \langle h^*\omega, \partial_t \wedge \xi \rangle = \langle \omega, \partial_t h \wedge \Lambda_m D_x h \, \xi \rangle$ 对于 $\xi \in \Lambda_m \mathbb{R}^n$。由 @prop:curr-comass-rules 的第4和第5部分可知，这至多为 $|\partial_t h| \, \lVert D_x h \rVert^m \lVert \xi \rVert$。取 $\xi = \vec{T}(x)$ 并积分。
:::

::: example ex:curr-moving-segment (一个移动的线段)
设$h(t, x) = x + t e_2$在$\mathbb{R}^2$上。对于$T = [\![0, e_1]\!]$，当前$Q = h_\#([\![0, 1]\!] \times T)$具有$2$-向量$e_2 \wedge e_1$。因此$Q$是带有顺时针方向的单位正方形。其边界包含从左到右的上边，即$g_\# T$，从右到左的下边，即$-f_\# T$，右边向下和左边向上的两条边。这两条边是$-h_\#([\![0, 1]\!] \times \partial T)$，因为$\partial T = [\![e_1]\!] - [\![0]\!]$。所有符号与@eq:curr-homotopy和@fig:curr-homotopy一致。
:::

::: figure fig:curr-homotopy {fig=n20-curr-homotopy width=0.95}
(a) 曲线 $T$ 移动到 $g_\# T$，扫出 $Q = h_\#([\![0, 1]\!] \times T)$，其端点扫出两条边。箭头表示 $\partial Q$，是一条顺时针曲线，因此在下侧曲线上，其方向与 $T$ 相反。 (b) 以顶点 $a$ 为顶点，覆盖闭合曲线 $T$ 的锥面。
:::

在*仿射同伦* $h(t, x) = (1 - t) f(x) + t g(x)$ 中，设 $f$ 和 $g$ 在 $\operatorname{supp} T$ 上的导数范数至多为 $L$。那么在 $\lVert D_x h \rVert \le L$ 处，
$$ \mathbf{M} \big( h_\#( [\![0, 1]\!] \times T ) \big) \le \sup_{\operatorname{supp} T} |g - f| \; L^m \, \mathbf{M}(T) . $$ {#eq:curr-affine-homotopy}

::: corollary cor:curr-cone (圆锥) {lean="none: Mathlib has no currents"}
设 $m \ge 1$，设 $T \in \mathcal{D}_m(\mathbb{R}^n)$在闭球 $\overline{B}(a, R)$上具有紧支集。设 $h(t, x) = a + t(x - a)$，且设 $C_a(T) = h_\#([\![0, 1]\!] \times T)$是$T$关于顶点$a$的*锥*。若 $\partial T = 0$，则 $\partial C_a(T) = T$。若 $T$具有有限质量，则 $\mathbf{M}(C_a(T)) \le \frac{R}{m + 1} \mathbf{M}(T)$。
:::

::: proof
这里$f$是常数，因此对每个次数为$m \ge 1$和$f_\# T = 0$的形式，有$f^*\omega = 0$。映射$g$是恒等映射。该公式由@eq:curr-homotopy得出。在@eq:curr-homotopy-mass中，我们有$|\partial_t h| = |x - a| \le R$和$\lVert D_x h \rVert = t$，且$\int_0^1 t^m \, dt = \frac{1}{m + 1}$。
:::

对于$m = 0$同样的计算得到$T - T(1) [\![a]\!] = \partial h_\#([\![0, 1]\!] \times T)$。因此，一个$0$型的紧支承电流是紧支承电流的边界，当且仅当$T(1) = 0$。若缺少对支集的第二个条件，则此结论不成立：在$\mathbb{R}$上，点$[\![0]\!]$是$[\![(-\infty, 0]]\!]$的边界。

## 利普希茨映射

这些界只含映射的一阶导数。因此，如果边界也有有限质量，像对有界利普希茨（Lipschitz）映射也是有定义的。

::: proposition prop:curr-lipschitz-image (利普希茨映射的像) {lean="none: Mathlib has no currents"}
设$T \in \mathcal{D}_m(\mathbb{R}^n)$具有紧支集，且$\mathbf{M}(T) + \mathbf{M}(\partial T) < \infty$。设$f \colon \operatorname{supp} T \to \mathbb{R}^p$是利普希茨（Lipschitz）映射，利普希茨常数为$L$。若光滑映射序列$f_j \colon \mathbb{R}^n \to \mathbb{R}^p$在$\operatorname{supp} T$上一致收敛于$f$，且满足$\sup_j \sup_{\operatorname{supp} T} \lVert D f_j \rVert < \infty$，则$f_{j\#} T \to f_\# T$成立；这样的电流$f_\# T$存在且唯一。它还满足
$$ \partial f_\# T = f_\# \partial T , \qquad \mathbf{M}(f_\# T) \le L^m \, \mathbf{M}(T) , \qquad \operatorname{supp} f_\# T \subset f(\operatorname{supp} T) . $$ {#eq:curr-lipschitz-image}
如果$g \colon f(\operatorname{supp} T) \to \mathbb{R}^q$是利普希茨连续的，则$(g \circ f)_\# T = g_\#(f_\# T)$。
:::

::: proof
这样的序列是存在的。把$f$延拓为$\mathbb{R}^n$，利普希茨常数仍为$L$（@thm:lipf-kirszbraun）。光滑化$f_j = f * \rho_{1/j}$一致收敛于$f$，利普希茨常数也是$L$。

设$(f_j)$和$(g_j)$为命题中所述的两个序列，设$L'$为所有导数的公共上界。设$\delta_{ij}$为$|g_j - f_i|$在$\operatorname{supp} T$上的上确界。从$f_i$到$g_j$的仿射同伦与@eq:curr-affine-homotopy，分别对$T$和$\partial T$，给出
$$ g_{j\#} T - f_{i\#} T = \partial Q + R , \quad \mathbf{M}(Q) \le \delta_{ij} L'^m \, \mathbf{M}(T) , \quad \mathbf{M}(R) \le \delta_{ij} L'^{m-1} \, \mathbf{M}(\partial T) , $$ {#eq:curr-cauchy}
当$m = 0$时，有$R = 0$。因此对每个$\omega \in \mathcal{D}^m(\mathbb{R}^p)$
$$ |g_{j\#} T(\omega) - f_{i\#} T(\omega)| \le \mathbf{M}(Q) \sup \lVert d\omega \rVert + \mathbf{M}(R) \sup \lVert \omega \rVert \to 0 \qquad (i, j \to \infty) . $$
取$g_j = f_j$时，这表明$f_{j\#} T(\omega)$是柯西序列。一般地，这表明所有这样的序列都有相同的极限$f_\# T(\omega)$。由光滑化的@eq:curr-image-mass，有$|f_\# T(\omega)| \le L^m \mathbf{M}(T) \sup \lVert \omega \rVert$。因此$f_\# T$是一个电流，并满足命题中的界。边界的公式可以取极限得到，因为$\partial T$是同类电流。若$\operatorname{supp} \omega$与紧集$f(\operatorname{supp} T)$不相交，则当$j$充分大时，它也不与$f_j(\operatorname{supp} T)$相交；从而$f_\# T(\omega) = 0$。

对于最后一个结论，设$g_i$为$g$的延拓的光滑化。固定$i$时，映射$g_i \circ f_j$收敛于$g_i \circ f$，且导数一致有界。所以$g_{i\#}(f_\# T) = \lim_j g_{i\#}(f_{j\#} T) = \lim_j (g_i \circ f_j)_\# T = (g_i \circ f)_\# T$。当$i \to \infty$时，左端收敛于$g_\#(f_\# T)$。在右端，取$j(i)$充分大，使得$|g_i \circ f_{j(i)} - g_i \circ f| \le \frac1i$在$\operatorname{supp} T$上成立，并且$(g_i \circ f_{j(i)})_\# T(\omega)$与$(g_i \circ f)_\# T(\omega)$之差不超过$\frac1i$。映射$g_i \circ f_{j(i)}$收敛于$g \circ f$，所以极限为$(g \circ f)_\# T(\omega)$。
:::

同样的取极限论证表明，公式@eq:curr-homotopy和界@eq:curr-affine-homotopy对利普希茨映射$f, g$和这样的$T$也成立。特别地，$f_\# T$只取决于$f$在$\operatorname{supp} T$上的取值。条件$\mathbf{M}(\partial T) < \infty$是必需的。对$T(\omega) = \omega_1(0)$在$\mathbb{R}^2$上，像应当是$f(0)$处的向量$\partial_1 f(0)$，而利普希茨映射未必有这个导数。

::: check chk:curr-pushforward
1. 设$f(x, y) = (x, 0)$，设$S$是单位圆。用两种方法计算$f_\#[\![S]\!]$：一是由上半圆和下半圆，二是由$f_\#[\![D]\!]$的边界。
2. 若线段从$e_1$到$0$，@ex:curr-moving-segment中的哪些符号会改变？
3. 对圆及其圆心，@cor:curr-cone中锥形的界取等号吗？对正方形及其中心呢？
:::
