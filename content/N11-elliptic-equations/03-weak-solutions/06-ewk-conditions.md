---
title: 其他边界条件
---

## 给定边界值

设 $g \in H^1(U)$。我们说 $u \in H^1(U)$具有边界值 $g$，如果 $u - g \in H_0^1(U)$。在利普希茨域上，这意味着 $Tu = Tg$（@thm:esb-trace-kernel）。

::: proposition prop:ewk-dirichlet-data (狄利克雷问题与边界值)
设$U$有界，$L$如@thm:ewk-fredholm中所述，且$N = \{0\}$。对任意$\ell \in H^{-1}(U)$和$g \in H^1(U)$，存在唯一的$u \in H^1(U)$，在弱意义下满足$Lu = \ell$，且$u - g \in H_0^1(U)$。我们有$\lVert u \rVert_{H^1(U)} \le C \big( \lVert \ell \rVert_{H^{-1}(U)} + \lVert g \rVert_{H^1(U)} \big)$，其中常数$C$只依赖于$U$和$L$。
:::

::: proof
函数$w = u - g$必须属于$H_0^1(U)$，且$a(w, v) = \ell(v) - a(g, v)$对所有$v \in H_0^1(U)$成立。由@eq:ewk-bounded，右边属于$H^{-1}(U)$，其范数不超过$\lVert \ell \rVert_{H^{-1}(U)} + M \lVert g \rVert_{H^1(U)}$。利用@thm:ewk-fredholm中的命题1和命题4。
:::

所以边界值必须是$H^1(U)$中函数的迹。连续性并不足够：@prop:pne-hadamard中的哈达玛函数在圆上连续，但它不是这样的迹（@ex:esb-three-data）。

## Neumann问题

如果我们用所有$v \in H^1(U)$来测试，而不只是在边界上为零的函数，会怎样？设$U$是利普希茨域，$A$和$u$在$\bar U$上光滑。由@cor:esb-green，
$$ \int_U A \nabla u \cdot \nabla v \, dx = -\int_U \operatorname{div}(A \nabla u) \, v \, dx + \int_{\partial U} (A \nabla u \cdot \nu) \, v \, dS . $$ {#eq:ewk-green}
假设左边对所有的$v \in H^1(U)$都等于$\int_U fv \, dx + \int_{\partial U} hv \, dS$。先取$v \in C_c^\infty(U)$，得到在$U$中$-\operatorname{div}(A \nabla u) = f$。此时$U$上的积分相互抵消，而$\partial U$上的积分对所有$v$都相等。所以在$\partial U$上有$A \nabla u \cdot \nu = h$。这个边界条件并没有在任何地方写出来，它来自测试函数的选取，称为**自然边界条件**。条件$u = 0$不同：它必须写进空间里。

::: definition def:ewk-neumann (弱诺伊曼问题)
设$U$为Lipschitz域，$f \in L^2(U)$和$h \in L^2(\partial U)$。函数$u \in H^1(U)$是弱解的
$$ -\operatorname{div}(A \nabla u) = f \text{ in } U , \qquad A \nabla u \cdot \nu = h \text{ on } \partial U $$ {#eq:ewk-neumann}
若 $\int_U A \nabla u \cdot \nabla v \, dx = \int_U f v \, dx + \int_{\partial U} h v \, dS$ 对所有 $v \in H^1(U)$ 成立。
:::

该方程并非对所有数据都有解。一个没有热交换且从内部被加热的物体永远不会停止运动。

::: theorem thm:ewk-neumann (Neumann 问题)
设$U$为一个连通的利普希茨域，且$A$满足@eq:ewk-elliptic。问题@eq:ewk-neumann存在弱解当且仅当
$$ \int_U f \, dx + \int_{\partial U} h \, dS = 0 . $$ {#eq:ewk-compatibility}
在这种情况下，解在常数意义上是唯一的。满足 $\int_U u \, dx = 0$ 的解满足 $\lVert u \rVert_{H^1(U)} \le C \big( \lVert f \rVert + \lVert h \rVert_{L^2(\partial U)} \big)$，其中 $C$ 仅依赖于 $U$ 和 $a_0$。
:::

::: proof
*该条件是必要条件*：取 $v = 1$。

具有平均值的函数$0$。设$H = \{ v \in H^1(U) : \int_U v \, dx = 0 \}$。这是$H^1(U)$的一个闭子空间。由Poincaré-Wirtinger不等式（@thm:esm-poincare-wirtinger）可知，存在常数$C_1$，使得对$v \in H$有$\lVert v \rVert \le C_1 \lVert \nabla v \rVert$。所以
$$ \int_U A \nabla v \cdot \nabla v \, dx \ge a_0 \lVert \nabla v \rVert^2 \ge \frac{a_0}{1 + C_1^2} \lVert v \rVert_{H^1(U)}^2 , \qquad v \in H . $$
函数$\ell(v) = \int_U f v \, dx + \int_{\partial U} h v \, dS$在$H^1(U)$上有界，其上界为@thm:esb-trace，范数至多为$C_2 (\lVert f \rVert + \lVert h \rVert_{L^2(\partial U)})$。由@thm:hilb-lax-milgram可知，存在唯一的$u \in H$，使得对所有$v \in H$都有$\int_U A \nabla u \cdot \nabla v \, dx = \ell(v)$，且$u$满足该估计。

*所有测试函数。* 每个$v \in H^1(U)$都可以写成$v_0 + t$，其中$v_0 \in H$，$t$为常数。对常数项，左边等于$0$；由@eq:ewk-compatibility知$\ell(t) = 0$。因此$u$是弱解。

唯一性。设$w$为两个解的差。测试函数$v = w$给出$a_0 \lVert \nabla w \rVert^2 \le 0$。所以$w$是常数，因为$U$是连通的（@prop:esb-constant）。
:::

这又是弗雷德霍姆备择定理。$N$和$N^*$是常数，而@eq:ewk-compatibility说明数据在$N^*$上为零。@fig:ewk-neumann给出了一个例子。

::: figure fig:ewk-neumann {fig=n11-ewk-neumann width=0.9}
Neumann 问题$-u'' = f$，定义在$(0, 1)$上，带边界条件$u'(0) = u'(1) = 0$和$f = x - \frac12$。(a) 源项$f$。两块面积相等，所以@eq:ewk-compatibility成立。(b) 解$u = \frac{x^2}{4} - \frac{x^3}{6} + t$彼此相差一个常数；平均值为$0$的那个解满足$t = -\frac{1}{24}$。
:::

## Robin 问题

墙壁向空气散热，散热速率与墙和空气的温差成正比。若空气的温度为$0$，则边界条件为$A \nabla u \cdot \nu + \kappa u = h$，在$\partial U$上成立，其中系数$\kappa \ge 0$且$h = 0$。

::: proposition prop:ewk-robin (Robin 问题)
设$U$是利普希茨域，$A$满足@eq:ewk-elliptic，$\kappa \in L^\infty(\partial U)$满足$\kappa \ge \kappa_0 > 0$。对$f \in L^2(U)$和$h \in L^2(\partial U)$，存在唯一的$u \in H^1(U)$满足
$$ \int_U A \nabla u \cdot \nabla v \, dx + \int_{\partial U} \kappa u v \, dS = \int_U f v \, dx + \int_{\partial U} h v \, dS \qquad \text{for all } v \in H^1(U) . $$ {#eq:ewk-robin}
:::

::: proof
由@thm:esb-trace可知，左边是$H^1(U)$上的有界形式。我们来证明它是强制的。设$U \subset B_R$和$u \in H^1(U)$。对光滑的$u$，向量场$u^2 x$的散度定理给出
$$ n \lVert u \rVert^2 + 2 \int_U u \, x \cdot \nabla u \, dx = \int_{\partial U} u^2 \, x \cdot \nu \, dS \le R \int_{\partial U} u^2 \, dS , $$
且由稠密性可知，这对所有 $u \in H^1(U)$（@thm:esb-density-boundary）成立。由 @eq:ewk-young知，第二项至少为 $-\frac n2 \lVert u \rVert^2 - \frac{2R^2}{n} \lVert \nabla u \rVert^2$。所以
$$ \lVert u \rVert^2 \le \frac{2R}{n} \int_{\partial U} u^2 \, dS + \frac{4R^2}{n^2} \lVert \nabla u \rVert^2 . $$ {#eq:ewk-boundary-poincare}
因此 $\lVert u \rVert_{H^1(U)}^2$至多是 $a_0 \lVert \nabla u \rVert^2 + \kappa_0 \int_{\partial U} u^2 \, dS$的常数倍。现在使用 @thm:hilb-lax-milgram。
:::

空间和形式决定了我们会得到哪种边界条件。

| 条件 | $u$与$v$所在的空间 | 形式中的附加项 | 数据 |
| --- | --- | --- | --- |
| 狄利克雷，$u = 0$ | $H_0^1(U)$ | 无 | $\ell \in H^{-1}(U)$ |
| 诺伊曼，$A \nabla u \cdot \nu = h$ | $H^1(U)$，平均值为$0$ | 无 | $f$和$h$，满足@eq:ewk-compatibility |
| 罗宾，$A \nabla u \cdot \nu + \kappa u = h$ | $H^1(U)$ | $\int_{\partial U} \kappa u v \, dS$ | $f$和$h$ |
| 混合：$u = 0$在$\Gamma_0$上，其余部分为诺伊曼条件 | $v \in H^1(U)$，且在$\Gamma_0$上$Tv = 0$ | 无 | $f$和$h$（@exr:ewk-mixed） |

::: pitfall pit:ewk-normal-derivative (弱解的法向导数)
对于$u \in H^1(U)$，梯度仅存在于$L^2(U)$，且无迹。因此无法在$\partial U$的点上检验$A \nabla u \cdot \nu = h$。对于弱解，“$u$满足Neumann条件”仅表示@def:ewk-neumann。
:::

::: check chk:ewk-conditions
1. 设$h = 1$在球$B_R \subset \mathbb{R}^n$的边界上，且$f$为常数。对于哪些$f$，$-\Delta$的Neumann问题有解？求出该解。
2. 一个房间在$(0, 1)$中，内部有恒定源项$f = 1$，两端都以$\kappa$散热。求解$-u'' = 1$，边界条件为$-u'(0) + \kappa u(0) = 0$和$u'(1) + \kappa u(1) = 0$。当$\kappa \to 0$和$\kappa \to \infty$时会怎样？
3. 设$U$是两个互不相交、彼此有正距离的球的并。当$h = 0$时，诺伊曼问题对$f$的相容条件是什么？
:::
