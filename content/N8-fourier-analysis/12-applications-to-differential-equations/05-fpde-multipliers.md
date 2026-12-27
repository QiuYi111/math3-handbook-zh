---
title: 傅里叶乘子与椭圆方程
---

目前所有的解都是把变换乘以$\xi$的一个函数。

::: definition def:fpde-multiplier (傅里叶乘子)
设$m$是定义在$\mathbb{R}^n$上的函数。算子$T_m$将$u$映射为$m \hat u$的逆变换。它在两种情况下定义。

1. 如果 $m$ 是温和增长的，则 $T_m$ 作用于所有 $u \in \mathcal{S}'(\mathbb{R}^n)$，并将 $\mathcal{S}(\mathbb{R}^n)$ 映射到自身。
2. 如果$m$有界且可测，则$T_m$作用于$L^2(\mathbb{R}^n)$，其变换为$\mathcal{F}$。

函数$m$是一个**傅里叶乘子**，而$T_m$是具有乘子$m$的算子。
:::

::: lean def:fpde-multiplier
:::

如果对$m$两种情形都适用，则它们由@thm:tdis-l2-restriction在$L^2(\mathbb{R}^n)$上一致。两种情形下都有$T_m T_k = T_{mk}$，所以这些算子可交换。在第二种情形下，普朗歇尔定理给出$\lVert T_m f \rVert_2 \le \lVert m \rVert_\infty \lVert f \rVert_2$，而@exr:fpde-multiplier-norm表明$T_m$的范数是$\lVert m \rVert_\infty$。

热、波和薛定谔的因子都属于情形 1。半平面的因子$e^{-2\pi y|\xi|}$和希尔伯特变换的乘子$-i \operatorname{sgn}(\xi)$只属于情形 2。@fig:fpde-multiplier比较了其中三个。

::: figure fig:fpde-multiplier {fig=n8-fpde-multiplier width=0.85}
直线上时间$0.1$时的三个乘子：热的乘子$e^{-4\pi^2 t \xi^2}$，半平面在$y = 0.1$处的乘子$e^{-2\pi y|\xi|}$，以及波的乘子$\cos(2\pi t|\xi|)$。在$\xi = 1$处，它们的值分别为$0.019$、$0.533$和$0.809$。
:::

::: proposition prop:fpde-laplacian-multiplier (微分算子作为乘子)
1. 拉普拉斯算子是$\mathcal{S}'(\mathbb{R}^n)$上的算子$T_m$，其中$m(\xi) = -4\pi^2 |\xi|^2$。
2. 具有常数系数的算子$\sum_\beta a_\beta \partial^\beta$（有限和）的乘子为$\sum_\beta a_\beta (2\pi i \xi)^\beta$。
:::

::: proof
第二部分是导数的法则（@prop:tdis-rules），第一部分是情形$\sum_j (2\pi i \xi_j)^2 = -4\pi^2 |\xi|^2$。
:::

::: lean prop:fpde-laplacian-multiplier
:::

## 一个椭圆方程

为了求解$u - \Delta u = f$，我们除以$1 + 4\pi^2 |\xi|^2$，它没有零点。像$1 - \Delta$这样、当$|\xi|$很大时其乘子的绝对值至少是$|\xi|^2$的常数倍的算子，称为*椭圆*算子。下一个定理表明，$u$比$f$多两个导数。

::: theorem thm:fpde-elliptic (两个导数获得）{lean="none: Mathlib 包含贝塞尔势和算子 1 减去 (2 pi) 的索伯列夫空间}) to the power -2 times the Laplacian, but not the solution of u minus the Laplacian of u equal to f with these bounds"}
设$f \in \mathcal{S}'(\mathbb{R}^n)$。存在唯一的$u \in \mathcal{S}'(\mathbb{R}^n)$满足$u - \Delta u = f$。它由$\hat u = \frac{\hat f}{1 + 4\pi^2 |\xi|^2}$给出。如果对某个$s \in \mathbb{R}$，有$f \in H^s(\mathbb{R}^n)$，则$u \in H^{s + 2}(\mathbb{R}^n)$，且
$$ \lVert u \rVert_{H^{s + 2}} \le \lVert f \rVert_{H^s} \le 4\pi^2 \lVert u \rVert_{H^{s + 2}} . $$ {#eq:fpde-elliptic}
如果 $f \in \mathcal{S}(\mathbb{R}^n)$，那么 $u \in \mathcal{S}(\mathbb{R}^n)$。
:::

::: proof
该方程等价于$(1 + 4\pi^2 |\xi|^2) \hat u = \hat f$。函数$1 + 4\pi^2 |\xi|^2$和$m = \frac{1}{1 + 4\pi^2 |\xi|^2}$都是缓增的，而它们的乘积是$1$。因此该方程等价于$\hat u = m \hat f$，这给出存在性和唯一性，并且对$f \in \mathcal{S}(\mathbb{R}^n)$有$u = T_m f \in \mathcal{S}(\mathbb{R}^n)$。如果$\hat f$是一个函数，那么$\hat u$也是函数，且$1 + |\xi|^2 \le 1 + 4\pi^2 |\xi|^2 \le 4\pi^2 (1 + |\xi|^2)$给出$(1 + |\xi|^2) |\hat u| \le |\hat f| \le 4\pi^2 (1 + |\xi|^2) |\hat u|$。我们平方，乘以$(1 + |\xi|^2)^s$，然后积分。
:::

由索伯列夫嵌入（@thm:tdis-sobolev-embedding），只要$s + 2 > \frac n2 + k$，$u$就属于类$C^k$。

::: example ex:fpde-elliptic-box (右侧有跳跃)
设$n = 1$且$f = \mathbf{1}_{[-1, 1]}$。核为$\frac12 e^{-|x|}$（@ex:ftr-four），所以$u(x) = \frac12 \int_{-1}^1 e^{-|x - y|} \, dy$，即
$$ u(x) = 1 - e^{-1} \cosh x \quad (|x| \le 1) , \qquad u(x) = \sinh(1) \, e^{-|x|} \quad (|x| \ge 1) . $$
在$x = \pm 1$处，$u$和$u'$都连续，而$u'' = u - f$在$f$跳跃处发生跳跃。当$f$时，变换的衰减如$|\xi|^{-1}$；当$u$时，衰减如$|\xi|^{-3}$（@fig:fpde-elliptic）。
:::

::: figure fig:fpde-elliptic {fig=n8-fpde-elliptic width=0.95}
左：$f = \mathbf{1}_{[-1, 1]}$（细线）以及$u - u'' = f$的解$u$，其中$u(0) = 0.632$和$u(1) = 0.432$。右：$\hat f(\xi) = \frac{\sin 2\pi\xi}{\pi \xi}$（细线）和$\hat u(\xi) = \frac{\hat f(\xi)}{1 + 4\pi^2 \xi^2}$。
:::

相同的除法可以求解卷积形式的方程。

::: example ex:fpde-integral-equation (卷积型积分方程)
设 $f \in L^2(\mathbb{R})$，寻找 $u \in L^2(\mathbb{R})$ 与
$$ u(x) + \int_{-\infty}^{\infty} e^{-|x - y|} \, u(y) \, dy = f(x) . $$
对$a > 0$，$e^{-a|x|}$的变换是$\frac{2a}{a^2 + 4\pi^2 \xi^2}$。所以$\big( 1 + \frac{2}{1 + 4\pi^2 \xi^2} \big) \hat u = \hat f$，并且
$$ \hat u = \frac{1 + 4\pi^2 \xi^2}{3 + 4\pi^2 \xi^2} \, \hat f = \hat f - \frac{2}{3 + 4\pi^2 \xi^2} \, \hat f , \qquad u(x) = f(x) - \frac{1}{\sqrt 3} \int_{-\infty}^\infty e^{-\sqrt3 |x - y|} f(y) \, dy . $$
这是$L^2(\mathbb{R})$中唯一的解，因为$\hat u$前面的因子至少为$1$。
:::

## 拉普拉斯算子本身

对于$-\Delta u = f$，因子$4\pi^2 |\xi|^2$在$\xi = 0$处为零。唯一性不成立：在$\mathcal{S}'(\mathbb{R}^n)$内的$\Delta u = 0$的解是调和多项式（@exr:tdis-liouville）。在$\mathbb{R}^3$上的$-\Delta \Phi = \delta$的一个解是$\Phi(x) = \frac{1}{4\pi|x|}$，由@eq:tdis-newton得出。热核再次出现。对于$\xi \ne 0$，我们有$\int_0^\infty e^{-4\pi^2 t|\xi|^2} \, dt = \frac{1}{4\pi^2 |\xi|^2}$。代入$s = \frac{|x|^2}{4t}$后，得到$n = 3$。
$$ \int_0^\infty K_t(x) \, dt = \frac{1}{4 \pi^{3/2} |x|} \int_0^\infty s^{-1/2} e^{-s} \, ds = \frac{1}{4\pi|x|} , $$ {#eq:fpde-heat-newton}
由于最后一个积分是$\sqrt\pi$。因此$\Phi$是$x$处温度在所有时间上的累加，表示单位热量在$0$处的情况。对于$n = 1$和$n = 2$，在大$t$上的积分发散，因为$t^{-n/2}$在该区域不可积。

::: check chk:fpde-multipliers
1. 哪个算子的乘数是$e^{2\pi i h \cdot \xi}$，其中$h \in \mathbb{R}^n$？
2. 设$u, f \in \mathcal{S}'(\mathbb{R}^n)$且$\Delta u + u = f$。为什么除法失效？给出一个有界的$u \ne 0$，使得$\Delta u + u = 0$。
3. $\delta$是否属于某个$H^s(\mathbb{R}^3)$？@thm:fpde-elliptic对$f = \delta$说了什么？
:::
