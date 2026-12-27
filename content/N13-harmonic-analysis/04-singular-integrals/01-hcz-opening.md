---
title: 拉普拉斯算子的所有二阶导数
---

设$u \in \mathcal{S}(\mathbb{R}^n)$。由@prop:fpde-laplacian-multiplier，$\Delta u$和$\partial_i \partial_j u$的变换分别为$-4\pi^2 |\xi|^2 \hat u$和$-4\pi^2 \xi_i \xi_j \hat u$。因此，不经过$u$，就能从一个过渡到另一个：
$$ \widehat{\partial_i \partial_j u}(\xi) = \frac{\xi_i \xi_j}{|\xi|^2} \, \widehat{\Delta u}(\xi) \qquad (\xi \ne 0) . $$ {#eq:hcz-second-symbol}
商$\xi_i \xi_j / |\xi|^2$的绝对值至多为$1$。由 Plancherel 定理，
$$ \lVert \partial_i \partial_j u \rVert_2 \le \lVert \Delta u \rVert_2 . $$ {#eq:hcz-second-l2}
设$T_{ij}$是作用于$L^2(\mathbb{R}^n)$上的算子，其乘子为$\xi_i \xi_j / |\xi|^2$。则@eq:hcz-question问$T_{ij}$在$L^p$的范数下是否有界。普朗歇尔定理对此范数没有说明，因此我们考察其核。

在平面中，设$f \in \mathcal{S}(\mathbb{R}^2)$。函数$N(x) = \frac{1}{2\pi} \log |x|$满足$\Delta (N * f) = f$（N9在第4章中证明了这一点）。如果把$\partial_1 \partial_2 (N * f)$的两个导数移到$N$上，就形式上得到$f$与下列函数的卷积：
$$ \partial_1 \partial_2 N(x) = - \frac1\pi \cdot \frac{x_1 x_2}{|x|^4} . $$ {#eq:hcz-mixed-kernel}
第4.5节证明了$T_{12}$的核是这样的。@fig:hcz-kernel展示了不含因子$-\frac1\pi$的核。

::: figure fig:hcz-kernel {fig=n13-hcz-kernel width=0.72}
平面中的核$K(x) = \frac{x_1 x_2}{|x|^4}$在蓝色象限为正，在红色象限为负。颜色在高度$\pm\frac14, \pm1, \pm4, \pm16$处改变。同一高度的曲线形状相同，因为$K(rx) = r^{-2} K(x)$。在以$0$为圆心的每个圆周上，$K$的平均值为$0$。
:::

这类核的大小为$|x|^{-n}$，这是最坏的大小。用极坐标，
$$ \int_{r < |x| < R} \frac{dx}{|x|^n} = n \omega_n \log \frac Rr , $$ {#eq:hcz-log}
哪一个在$r \to 0$处无极限，在$R \to \infty$处也无极限。因此核在$0$附近不可积，在$0$远处也不可积，Young不等式无法给出界。积分$\int K(x - y) f(y) \, dy$甚至在具有$f(x) \ne 0$的点上都不绝对收敛。若存在界，它必须来自$K$的符号。

::: example ex:hcz-no-cancellation (不带符号的核)
在直线上令 $K(x) = \frac{1}{|x|}$ 和 $f = 1_{[0, 1]}$。对于 $\varepsilon < x < 1 - \varepsilon$，积分在 $|x - y| > \varepsilon$ 上的部分是
$$ \int_{|x - y| > \varepsilon} \frac{f(y)}{|x - y|} \, dy = \log \frac x\varepsilon + \log \frac{1 - x}{\varepsilon} = \log \frac{x (1 - x)}{\varepsilon^2} . $$
当$\varepsilon \to 0$时，这个积分在块的每一点处都增长到$\infty$，它在每个$L^p$中的范数也是如此。核$\frac1x$的大小相同。在那里两个对数相减，极限$\log \frac{x}{1 - x}$有限。
:::

证明分三步。在$L^2$上由傅里叶变换决定，如@eq:hcz-second-l2（4.4节）所示。在$L^1$上没有强界。由$L^2$上的界可得弱界，因为每个$f$都是一个$L^2$中的函数与若干积分为$0$的小部分之和（4.2节和4.3节）。对$1 < p < 2$作插值，对$p > 2$用对偶。

::: check chk:hcz-opening
1. 证明：对$i \ne j$，@eq:hcz-second-l2中的常数可以替换为$\frac12$。
2. 用$u(x) = v(x_1) w(x_2)$证明$\lVert \partial_1^2 u \rVert_2 \le C \lVert \Delta u \rVert_2$在平面内对每个$C < 1$不成立。
3. 哪些幂$|x|^{-a}$在$\mathbb{R}^n$上满足$k(rx) = r^{-n} k(x)$？哪些在$0$附近可积，哪些在$0$远处可积？
:::
