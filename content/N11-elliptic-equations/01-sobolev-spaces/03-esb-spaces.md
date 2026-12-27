---
title: 这些空间
---

## 定义与完备性

::: definition def:esb-sobolev-space (索伯列夫空间)
设$k \ge 0$为整数且$1 \le p \le \infty$。

1. **开放集上的索伯列夫空间** $U$，记为 $W^{k,p}(U)$，是所有具有对所有 $|\alpha| \le k$ 的弱导数 $\partial^\alpha u \in L^p(U)$ 的 $u \in L^p(U)$ 的集合。其范数是
$$ \lVert u \rVert_{W^{k,p}(U)} = \Big( \sum_{|\alpha| \le k} \lVert \partial^\alpha u \rVert_{L^p(U)}^p \Big)^{1/p} , $$ {#eq:esb-norm}
当$p = \infty$时，范数$\lVert \partial^\alpha u \rVert_{L^\infty(U)}$的最大值。我们记作$H^k(U) = W^{k,2}(U)$，其内积为$\sum_{|\alpha| \le k} \int_U \partial^\alpha u \, \partial^\alpha v \, dx$。
2. 对于$p < \infty$，具有零边界值的**索博列夫空间**$W_0^{k,p}(U)$是$C_c^\infty(U)$在$W^{k,p}(U)$中的闭包。我们记为$H_0^k(U) = W_0^{k,2}(U)$。
:::

根据第1部分，弱导数必须存在，且属于$L^p$。这些元素是几乎处处相等的函数类，而“$u$连续”意味着该类中存在一个连续函数。$W_0^{k,p}$的名称是一种承诺。对于$k = 1$，@thm:esb-trace-kernel保证了这一承诺。

::: theorem thm:esb-complete (索伯列夫空间是完备的)
1. 对于$1 \le p \le \infty$，空间$W^{k,p}(U)$是巴拿赫空间，而$H^k(U)$是希尔伯特空间。
2. 当$1 \le p < \infty$时，空间$W^{k,p}(U)$是可分的。
3. 当$1 < p < \infty$时，空间$W^{k,p}(U)$是自反的。

同样的结论适用于闭子空间 $W_0^{k,p}(U)$, $p < \infty$。
:::

::: proof
计划：将$u$的导数并列列出，使得$W^{k,p}(U)$成为$L^p$空间的一个闭子空间。

*子空间。* 设$N$为满足$|\alpha| \le k$的多指标$\alpha$的个数，设$\tilde U$为$U$的$N$个不相交副本的并集，每个副本上赋予勒贝格测度。$L^p(\tilde U)$中的元素是$L^p(U)$中函数的族$(g_\alpha)$。从$W^{k,p}(U)$到$L^p(\tilde U)$的映射$Ju = (\partial^\alpha u)_{|\alpha| \le k}$是线性的，并保持范数。

*其像是闭集。* 设$Ju_j \to (g_\alpha)$在$L^p(\tilde U)$中，则对每个$\alpha$，$\partial^\alpha u_j \to g_\alpha$在$L^p(U)$中成立。检验函数$\varphi$下，由霍尔德不等式可对下式取极限：
$$ \int_U u_j \, \partial^\alpha \varphi \, dx = (-1)^{|\alpha|} \int_U \partial^\alpha u_j \, \varphi \, dx , $$
结果是 $\int_U g_0 \, \partial^\alpha \varphi \, dx = (-1)^{|\alpha|} \int_U g_\alpha \varphi \, dx$。所以 $g_\alpha = \partial^\alpha g_0$ 对所有 $|\alpha| \le k$ 成立。因此 $g_0 \in W^{k,p}(U)$ 和 $(g_\alpha) = Jg_0$。

*结论。* $L^p(\tilde U)$是完备的（@thm:lsp-riesz-fischer），且完备空间的闭子空间也是完备的。对于$p < \infty$，在角点为有理数、取值为有理数的矩形上的分段常函数表明$L^p(\tilde U)$是可分的（@thm:lsp-dense），且可分度量空间的任意子集都是可分的。对于$1 < p < \infty$，空间$L^p(\tilde U)$是自反的（@prop:refl-ellp），其闭子空间也是自反的（@thm:refl-subspace）。范数$H^k(U)$来自内积。同样的理由适用于$W^{k,p}(U)$的闭子空间。
:::

第二步是定义的原因。弱导数在$L^p$中极限下保持其意义，而经典导数则不然。这一步甚至更简单：只需弱极限的$u_j$和$\partial^\alpha u_j$即可。我们反复使用这一性质：*$H^1(U)$中的有界序列有一个子列在$H^1(U)$中弱收敛*（@thm:wtop-reflexive-ball）。

::: remark rem:esb-whole-space (N8 中的空间)
当$U = \mathbb{R}^n$时，由@prop:tdis-sobolev-integer可知，@def:esb-sobolev-space的空间$H^k(\mathbb{R}^n)$就是@def:tdis-sobolev的空间。书中使用两种范数。由 Plancherel 定理
$$ \lVert u \rVert_{W^{1,2}(\mathbb{R}^n)}^2 = \int_{\mathbb{R}^n} (1 + 4\pi^2 |\xi|^2) \, |\hat u(\xi)|^2 \, d\xi , $$ {#eq:esb-plancherel}
N8 的权重是 $1 + |\xi|^2$。因此，N11 的范数介于 N8 的范数与 $2\pi$倍的 N8 范数之间。在本书中，@eq:esb-norm表示范数。
:::

## 哪些幂在该空间中？

只有一个异常点的函数，是检验关于$W^{1,p}$的每个陈述的第一个例子。

::: proposition prop:esb-powers ($|x|$的幂)
设$a \ne 0$，且$1 \le p < \infty$。函数$u(x) = |x|^{-a}$属于$W^{1,p}(B_1)$当且仅当$(a + 1) p < n$。此时$\nabla u = -a |x|^{-a-2} x$。
:::

::: proof
对于$x \ne 0$，梯度是$g(x) = -a |x|^{-a-2} x$，具有$|g| = |a| \, |x|^{-(a+1)}$。由@prop:cvar-power-integrable可知，$g \in L^p(B_1)$在$(a + 1) p < n$处恰好成立，然后$u \in L^p(B_1)$也成立。

*必要性。* 设$u \in W^{1,p}(B_1)$。用在$0$附近取值为$0$的检验函数，可知$\nabla u = g$几乎处处成立。因此$g \in L^p(B_1)$。

*充分性。* 设$(a + 1) p < n$，则$a + 1 < n$。对检验函数$\varphi$和$0 < \varepsilon < 1$，在$B_\varepsilon$外应用散度定理得
$$ \int_{|x| > \varepsilon} u \, \partial_i \varphi \, dx = -\int_{|x| > \varepsilon} g_i \varphi \, dx - \int_{|x| = \varepsilon} u \varphi \, \frac{x_i}{|x|} \, dS . $$
最后一个积分至多为$n \omega_n \varepsilon^{n-1} \cdot \varepsilon^{-a} \max |\varphi|$，且$n - 1 - a > 0$。令$\varepsilon \to 0$，得到@eq:esb-weak-derivative。
:::

@fig:esb-powers展示了满足$n = 3$的$(a, p)$的取值区域。

::: figure fig:esb-powers {fig=n11-esb-powers width=0.7}
阴影部分表示满足$(a + 1) p < 3$的点对$(a, p)$：在这部分中，当$n = 3$时，$|x|^{-a}$属于$W^{1,p}(B_1)$。虚线表示$ap = 3$，它是$L^p(B_1)$的极限。在两条曲线之间，函数属于$L^p$，但其梯度不属于。满足$p = 2$的点$a = 0.4$与$a = 0.6$分别位于两侧。
:::

::: example ex:esb-energy (有限能量但具有无限值)
当$n = 3$且$p = 2$时，条件是$a < \frac12$。对$0 < a < \frac12$，函数$|x|^{-a}$在$0$处为无穷大，且
$$ \int_{B_1} |\nabla u|^2 \, dx = 4\pi \int_0^1 a^2 r^{-2a-2} \, r^2 \, dr = \frac{4\pi a^2}{1 - 2a} . $$ {#eq:esb-power-energy}
当$a = 0.4$时，其值为$10.05$。当$a = \frac12$时，积分为无穷大。
:::

在稠密集点$q_1, q_2, \dots$附近放置这种函数的小副本，会得到更糟的情况：$\sum_j 2^{-j} |x - q_j|^{-a}$属于$H^1(B_1)$，且在任一开子集上无界。在平面上，没有任何幂函数$a > 0$具有有限能量，但增长更慢是可能的。

::: example ex:esb-loglog (平面)
设$n = 2$，且$u(x) = \log \log \frac{e}{|x|}$在$B_1$上。当$0$处时它趋于$\infty$，当$|x| = 1$上时它趋于$u = 0$。令$s = \log \frac er$，可得$u_r = -\frac{1}{r s}$，以及
$$ \int_{B_1} |\nabla u|^2 \, dx = 2\pi \int_0^1 \frac{r \, dr}{r^2 \log^2 \frac er} = 2\pi \int_1^\infty \frac{ds}{s^2} = 2\pi . $$
这个函数增长得如此缓慢，以至于$\varepsilon u(\varepsilon) \to 0$；对$\varepsilon \to 0$在@prop:esb-powers中的论证再次成立。因此$u \in H^1(B_1)$。@fig:esb-loglog展示了$u$及其在小圆盘中的能量。
:::

::: figure fig:esb-loglog {fig=n11-esb-loglog width=0.95}
(a) 当$0 < r \le 1$时，函数$\log\log \frac er$。它无界，但在$r = 10^{-6}$处仅为$2.7$。(b) 半径为$r$的圆盘内，它的能量为$\frac{2\pi}{\log(e/r)}$。当$r \to 0$时，它缓慢趋于$0$。
:::

::: check chk:esb-spaces
1. 对哪些$p$，$|x|$属于$W^{1,p}(B_1)$？当$n = 3$时，它属于$W^{2,1}(B_1)$吗？
2. 对哪些$a > 0$，当$n = 3$时$|x|^{-a}$属于$W^{2,1}(B_1)$？假设二阶导数的行为与一阶导数相同。
3. 设$u_j \to u$在$L^2(U)$中，且对所有$j$有$\lVert \nabla u_j \rVert_{L^2(U)} \le 1$。证明$u \in H^1(U)$。
:::
