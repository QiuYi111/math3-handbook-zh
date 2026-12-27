---
title: 边界值
---

## 迹

边界$\partial U$是零测集，所以其上各点$u \in L^p(U)$的值没有意义。当$u \in W^{1,p}(U)$时，梯度控制着$u$向边界靠近时的变化速度，这足以定义它在$L^p(\partial U)$中的边界值。

::: theorem thm:esb-trace (迹定理)
设$U$为利普希茨域，且$1 \le p < \infty$。存在唯一的有界线性映射$T \colon W^{1,p}(U) \to L^p(\partial U)$，即**迹算子**，满足$Tu = u|_{\partial U}$，对所有在$\bar U$上连续的$u \in W^{1,p}(U)$成立。存在一个仅依赖于$U$和$p$的常数$C$，使得对所有$u \in W^{1,p}(U)$成立。
$$ \lVert Tu \rVert_{L^p(\partial U)}^p \le C \big( \lVert u \rVert_{L^p(U)}^p + \lVert u \rVert_{L^p(U)}^{p-1} \, \lVert \nabla u \rVert_{L^p(U)} \big) . $$ {#eq:esb-trace-bound}
:::

::: proof
计划：找出一个在每个边界点都指向 $U$ 外部的光滑向量场，并使用散度定理。

*场。* 取@eq:esb-partition中的坐标图与函数，令$e^{(i)}$为坐标图$i$中最后一个坐标轴的单位向量，并设$X = -\sum_{i=1}^N \zeta_i \, e^{(i)}$。在$\partial U \cap B_i$上，由$-e^{(i)} \cdot \nu = (1 + |\nabla \psi_i|^2)^{-1/2}$可得@eq:esb-surface。于是取$\psi_i$的最大利普希茨常数$L$为
$$ X \cdot \nu \ge c \sum_{i=1}^N \zeta_i = c \quad \text{on } \partial U , \qquad c = \frac{1}{\sqrt{1 + L^2}} . $$

*估计。* 设$\varphi \in C_c^\infty(\mathbb{R}^n)$，并设$\delta > 0$。对$F = (\varphi^2 + \delta^2)^{p/2} X$，有
$$ c \int_{\partial U} |\varphi|^p \, dS \le \int_{\partial U} F \cdot \nu \, dS = \int_U \operatorname{div} F \, dx . $$
由于$|\varphi| \le (\varphi^2 + \delta^2)^{1/2}$，散度至多为$(\varphi^2 + \delta^2)^{p/2} |\operatorname{div} X| + p \, (\varphi^2 + \delta^2)^{(p-1)/2} \, |\nabla \varphi| \, |X|$。令$\delta \to 0$。结果是
$$ \int_{\partial U} |\varphi|^p \, dS \le C \int_U \big( |\varphi|^p + |\varphi|^{p-1} |\nabla \varphi| \big) \, dx , $$
由霍尔德不等式可知，对$\varphi$，有@eq:esb-trace-bound。

*算子.* 由@eq:esb-trace-bound可知，线性映射$\varphi|_U \mapsto \varphi|_{\partial U}$在$W^{1,p}(U)$的范数下是有界的。由@thm:esb-density-boundary知，该映射定义在稠密子空间上，因此它有且仅有一个连续延拓$T$，且该有界性对所有$u$成立。若$u$在$\bar U$上连续，则存在$\varphi_j$收敛于$u$在$W^{1,p}(U)$中，并且在$\bar U$上一致收敛。所以$Tu = u|_{\partial U}$。
:::

我们称$Tu$为$u$的**边界迹**，在$\partial U$上的积分中常把它记作$u$。这个界@eq:esb-trace-bound说的不只是$T$有界。若$u_j$在$W^{1,p}(U)$中有界，并且在$L^p(U)$中趋于$0$，则当$p > 1$时，迹在$L^p(\partial U)$中趋于$0$。第三章用这一性质处理罗宾问题。

::: corollary cor:esb-green (分部积分法)
设$U$为利普希茨域。设$u \in W^{1,p}(U)$和$v \in W^{1,p'}(U)$在$1 < p < \infty$上，或$u \in W^{1,1}(U)$和$v$在$C^1$上，定义于$\bar U$。则对$i = 1, \dots, n$
$$ \int_U u \, \partial_i v \, dx = -\int_U v \, \partial_i u \, dx + \int_{\partial U} u \, v \, \nu_i \, dS . $$ {#eq:esb-green}
:::

::: proof
对于$\varphi, \chi \in C_c^\infty(\mathbb{R}^n)$，这相当于@eq:esb-divergence，其中$F = \varphi \chi \, e_i$；即使$\chi$只在$\bar U$上属于$C^1$类，也成立。用这样的函数逼近$u$，当$p > 1$时还要逼近$v$。由霍尔德不等式和@thm:esb-trace可知，所有积分都收敛。
:::

## 迹为零

::: theorem thm:esb-trace-kernel (迹的核)
设$U$为Lipschitz域，$1 \le p < \infty$和$u \in W^{1,p}(U)$。则$u \in W_0^{1,p}(U)$当且仅当$Tu = 0$。
:::

::: proof
测试函数的迹是$0$，而$T$连续，所以$Tu = 0$对$u \in W_0^{1,p}(U)$成立。

现在设 $Tu = 0$，设 $\bar u = u$ 位于 $U$ 和 $\bar u = 0$ 上，且在 $U$ 外部。对于 $\varphi \in C_c^\infty(\mathbb{R}^n)$，@cor:esb-green 给出 $\int_U u \, \partial_i \varphi \, dx = -\int_U \varphi \, \partial_i u \, dx$。因此 $\bar u \in W^{1,p}(\mathbb{R}^n)$ 成立，其梯度为 $\nabla u$，在 $U$ 上且在 $0$ 外部。

在坐标图$i$的坐标中写出$w = \zeta_i \bar u$，并把它平移到$U$中：$w_t(y) = w(y - t e_n)$，其中$t > 0$。$w_t$在$y_n < \psi_i(y') + t$上为$0$。所以对小的$t$，它在$U \cap B_i$的某个紧子集外为$0$。由@prop:esb-local-approximation得$w_t \in W_0^{1,p}(U)$；当$t \to 0$时，$w_t \to w$在$W^{1,p}(\mathbb{R}^n)$中。所以对$i \ge 1$有$\zeta_i u \in W_0^{1,p}(U)$。对$\zeta_0 u$也同样成立。相加得$u$。
:::

这兑现了$W_0^{1,p}(U)$这个名字所承诺的性质。两步之间有一个重要事实：*$W_0^{1,p}(U)$中的函数经$0$延拓后属于$W^{1,p}(\mathbb{R}^n)$*。它对每个开集$U$都成立，因为它在测试函数上成立，并且可以取极限。

## 哪些函数是迹函数

当$n \ge 2$且$p > 1$时，迹算子不是满射到$L^p(\partial U)$。若$p = 2$且取半空间$\mathbb{R}^n_+ = \{ x_n > 0 \}$、$n \ge 2$，则可用傅里叶变换确定它的像。定理@thm:esb-trace的证明对$\mathbb{R}^n_+$中的$X = -e_n$也成立，因为@thm:esb-density-boundary的证明中的平移只需一个坐标图，而且大的$|x|$可以用截断函数处理。我们记$x = (x', t)$，其中$t = x_n$。

::: proposition prop:esb-half-trace (半空间上的迹)
设 $n \ge 2$，设 $H^{1/2}(\mathbb{R}^{n-1})$为 @def:tdis-sobolev的空间。

1. 当$u \in H^1(\mathbb{R}^n_+)$时，迹属于$H^{1/2}(\mathbb{R}^{n-1})$，并且$\lVert Tu \rVert_{H^{1/2}(\mathbb{R}^{n-1})} \le \lVert u \rVert_{H^1(\mathbb{R}^n_+)}$。
2. 每个$g \in H^{1/2}(\mathbb{R}^{n-1})$都是某个函数$u \in H^1(\mathbb{R}^n_+)$的迹，且该函数满足$\lVert u \rVert_{H^1(\mathbb{R}^n_+)} \le 5 \lVert g \rVert_{H^{1/2}(\mathbb{R}^{n-1})}$。
:::

::: proof
*第一部分。* 只需对$u \in C_c^\infty(\mathbb{R}^n)$证明这个界。设$\hat u(\xi, t)$为对固定的$t$关于$x'$的傅里叶变换。
$$ |\hat u(\xi, 0)|^2 = -\int_0^\infty \partial_t |\hat u|^2 \, dt \le 2 \int_0^\infty |\hat u| \, |\partial_t \hat u| \, dt . $$
我们乘以$(1 + |\xi|^2)^{1/2}$并使用$2ab \le a^2 + b^2$：
$$ (1 + |\xi|^2)^{1/2} \, |\hat u(\xi, 0)|^2 \le \int_0^\infty \big( (1 + |\xi|^2) \, |\hat u|^2 + |\partial_t \hat u|^2 \big) \, dt . $$
对$\xi$积分。由普朗歇尔定理，右边至多为$\lVert u \rVert_{H^1(\mathbb{R}^n_+)}^2$，因为$|\xi|^2 |\hat u|^2 \le |2\pi \xi \, \hat u|^2$。

*第二部分。* 设$m(\xi) = (1 + |\xi|^2)^{1/2}$。先设$\hat g$有界且具有紧支集，并设$u(x', t)$，使其变换为$\hat u(\xi, t) = \hat g(\xi) \, e^{-t m(\xi)}$。我们可以对逆变换积分中的积分号下求导。因此$u$对满足$u(x', 0) = g(x')$的$t \ge 0$是光滑的。由普朗歇尔定理，
$$ \lVert u \rVert_{H^1(\mathbb{R}^n_+)}^2 = \int_{\mathbb{R}^{n-1}} \int_0^\infty \big( 1 + 4\pi^2 |\xi|^2 + m^2 \big) \, e^{-2tm} \, |\hat g|^2 \, dt \, d\xi \le \frac{4\pi^2 + 1}{2} \int_{\mathbb{R}^{n-1}} m \, |\hat g|^2 \, d\xi . $$
这里$\int_0^\infty e^{-2tm} \, dt = \frac{1}{2m}$，并且$1 + 4\pi^2 |\xi|^2 + m^2 \le (4\pi^2 + 1) m^2$。这个常数小于$25$。对于一般的$g$，当$|\xi|$很大和$|\hat g|$很大时截断$\hat g$。截断后的变换对应的函数$u$在$H^1(\mathbb{R}^n_+)$中构成柯西序列，其极限的迹为$g$。
:::

$H^1$的迹在$L^2$中具有半个导数，也就是说在边界上损失了半个导数。对有光滑边界的有界域，坐标图可以把结论搬过来：$H^1(U)$的迹恰好是那些在每个图中属于$H^{1/2}$的函数。我们只需要圆盘情形，那里@sec:esb-computing有直接证明。当$p \ne 2$时，Gagliardo 求出了$W^{1,p}$的迹，而@exr:esb-gagliardo给出了他的定理。

::: check chk:esb-traces
1. 设$U = (0, 1)$。则$\partial U$是什么？$Tu$是什么？@eq:esb-green说了什么？
2. 为什么不存在从$L^p(U)$到$L^p(\partial U)$的有界迹算子？考虑这样的函数：它在$\partial U$附近为$1$，在其他地方为$0$。
3. 把$p = 1$代入@eq:esb-trace-bound，在$\mathbb{R}^n$中的球$B_r$上取$u = 1$计算两边。当$r \to 0$时，常数会怎样变化？
:::
