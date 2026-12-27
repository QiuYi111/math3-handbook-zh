---
title: 最佳常数
---

## 气泡就是最佳函数

@thm:esm-sobolev中的常数$K_{n,p}$来自证明。最佳常数与证明无关。当$n \ge 3$和$p = 2$时，它是
$$ S_n = \sup_{u} \frac{\lVert u \rVert_{L^{2^*}(\mathbb{R}^n)}}{\lVert \nabla u \rVert_{L^2(\mathbb{R}^n)}} = \frac{1}{\sqrt{\pi n (n - 2)}} \Big( \frac{\Gamma(n)}{\Gamma(n/2)} \Big)^{1/n} , $$ {#eq:esm-best-constant}
其中$u$取遍所有不为$0$的检验函数。这个值由 Aubin 和 Talenti 求出 [@aubin1976; @talenti1976]。这里不加证明地给出。没有检验函数能达到它。含$S_n$的不等式对所有满足$\nabla u \in L^2(\mathbb{R}^n)$的$u \in L^{2^*}(\mathbb{R}^n)$成立。在这些函数中，除$u = 0$外，等号恰好对所有函数成立，即
$$ u(x) = a \, \big( 1 + b^2 |x - x_0|^2 \big)^{-(n-2)/2} , \qquad a \ne 0 , \ b > 0 , \ x_0 \in \mathbb{R}^n . $$ {#eq:esm-extremals}
这些都是*极值函数*。在常数因子的意义下，它们是某个气泡的平移和缩放版本。商在缩放下保持不变。因此一个极值函数对应整个一族函数，这些函数集中在一点上，再次说明嵌入到$L^{2^*}$中不是紧的。

::: example ex:esm-extremal (三维空间中的值)
设$n = 3$和$u = (1 + r^2)^{-1/2}$，其中$r = |x|$。则$|\nabla u|^2 = r^2 (1 + r^2)^{-3}$，并作$r = \tan t$。
$$ \int |\nabla u|^2 \, dx = 4\pi \int_0^\infty \frac{r^4 \, dr}{(1 + r^2)^3} = \frac{3\pi^2}{4} , \qquad \int u^6 \, dx = 4\pi \int_0^\infty \frac{r^2 \, dr}{(1 + r^2)^3} = \frac{\pi^2}{4} . $$
所以商是
$$ \Big( \frac{\pi^2}{4} \Big)^{1/6} \Big( \frac{3\pi^2}{4} \Big)^{-1/2} = \frac{2^{2/3}}{\sqrt 3 \, \pi^{2/3}} = 0.42726 . $$
这就是$n = 3$时的@eq:esm-best-constant。当$n = 4$和$n = 5$时，公式给出$0.31219$和$0.25983$。

函数 $u$ 不在 $L^2(\mathbb{R}^3)$ 中，所以不在 $H^1(\mathbb{R}^3)$ 中。但它是一列属于这两个空间的函数的极限。设 $\chi$ 为截断函数，在 $B_1$ 上 $\chi = 1$，在 $B_2$ 之外 $\chi = 0$。$u(x) \chi(x/R)$ 与 $u$ 的梯度之差落在 $L^2$ 中，其 L^2 范数至多是 $\nabla u$ 的范数在 $|x| > R$ 上的值加上 $\frac CR \big( \int_{R < |x| < 2R} u^2 \, dx \big)^{1/2} \le C R^{-1/2}$。因此，$u \, \chi(\cdot/R)$ 的商趋于 $0.42726$。
:::

@fig:esm-extremal将极值函数与其他形式相似的函数进行比较。

::: figure fig:esm-extremal {fig=n11-esm-extremal width=0.95}
(a) 函数$u_a(x) = (1 + |x|^2)^{-a}$在$\mathbb{R}^3$中作为$r = |x|$的函数，取$a = 0.3$、$0.5$和$1.5$。(b) 商$\lVert u_a \rVert_{L^6} / \lVert \nabla u_a \rVert_{L^2}$作为$a$的函数。对$a \le \frac14$，两个范数都无穷大。最大值$0.42726$在$a = \frac12$处取得，虚线标出最佳常数。
:::

极值函数绝不会是$0$。因此，在有界$U$上，不等式$\lVert u \rVert_{L^{2^*}} \le S_n \lVert \nabla u \rVert_{L^2}$在$H_0^1(U)$中的最佳常数相同，因为我们可以缩放试验函数，直到它适合$U$。但$H_0^1(U)$中没有任何函数$u \ne 0$能取等号：把它用$0$延拓后，它就会成为@eq:esm-extremals中的一个函数，而这样的函数绝不会是$0$。

## 一的情况：体积与表面积

对于$p = 1$，这个不等式是关于集合的。取$u$为在集合$E$上$1$、在集合外$0$的函数。它发生跳跃，其梯度位于$\partial E$。因此$\lVert \nabla u \rVert_{L^1}$应为$\partial E$的面积。

::: proposition prop:esm-isoperimetric (等周不等式)
设$n \ge 2$，并设$E \subset \mathbb{R}^n$为利普希茨区域，例如一个有界开集，其边界属于类$C^1$。设$S(\partial E)$为边界的面积。则
$$ |E|^{(n-1)/n} \le \frac{1}{2 \sqrt n} \, S(\partial E) . $$ {#eq:esm-isoperimetric}
:::

::: proof
设$u_\varepsilon(x) = \int_E \rho_\varepsilon(x - y) \, dy$，它是$\mathbb{R}^n$上的试验函数。它的导数集中在$\rho_\varepsilon(x - y)$上，并且它在$x$中的导数等于它在$y$中导数的相反数。因此，散度定理（@thm:esb-divergence）给出
$$ \nabla u_\varepsilon(x) = -\int_E \nabla_y \, \rho_\varepsilon(x - y) \, dy = -\int_{\partial E} \rho_\varepsilon(x - y) \, \nu(y) \, dS(y) . $$
由于$\int \rho_\varepsilon = 1$，Tonelli定理给出$\lVert \nabla u_\varepsilon \rVert_{L^1} \le \int_{\partial E} \int_{\mathbb{R}^n} \rho_\varepsilon(x - y) \, dx \, dS(y) = S(\partial E)$。由@thm:esm-sobolev取$p = 1$，可得$\lVert u_\varepsilon \rVert_{L^{n/(n-1)}} \le \frac{1}{2\sqrt n} S(\partial E)$。当$\varepsilon \to 0$时，左边趋于$|E|^{(n-1)/n}$（@prop:lsp-mollify）。
:::

最佳常数在球上取到。在球上，$|E| = \omega_n r^n$，$S(\partial E) = n \omega_n r^{n-1}$，因此两边之比为
$$ \frac{|E|^{(n-1)/n}}{S(\partial E)} = \frac{1}{n \, \omega_n^{1/n}} . $$ {#eq:esm-ball-quotient}
在平面中，这是$\frac{1}{2\sqrt\pi} = 0.282$，而@eq:esm-isoperimetric的值为$\frac{1}{2\sqrt2} = 0.354$。对于平面曲线，@thm:fwrk-isoperimetric用傅里叶级数证明了最佳常数。在所有维数下，@eq:esm-ball-quotient中的数是集合的最佳常数，也是@thm:esm-sobolev中当$p = 1$时关于函数的最佳常数。对于函数，$W^{1,1}(\mathbb{R}^n)$中没有任何$u \ne 0$能取等号：最佳函数应在球内等于$1$，在球外等于$0$，而这种跳跃不属于$W^{1,1}$。

::: check chk:esm-best-constant
由@eq:esm-best-constant计算$S_4$。$n = 4$中，哪个函数属于@eq:esm-extremals，满足$x_0 = 0$和$u(0) = 1$，在$|x| = 1$处的值为$\frac12$？
:::
