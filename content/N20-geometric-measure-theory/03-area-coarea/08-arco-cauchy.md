---
title: 柯西公式
---

立方体的影子平均有多大？太阳在天空中随机位置时，投下的影子面积是一个面的$1$到$\sqrt3$倍。柯西公式利用表面积，给出了每个凸体的平均影子面积。

$\mathbb{R}^n$中的*凸体*是指有内点的紧凸集$K$。对于单位向量$e$，令$\pi_e$为到$e^\perp$（即与$e$正交的向量空间）的正交投影。集合$\pi_e(K)$是$K$沿方向$e$的*影子*。它是$n - 1$维空间中的紧凸子集。我们用$\mathcal{H}^{n-1}$度量$e^\perp$的子集。

## 带重数的影子

::: lemma lem:arco-shadow (从一个方向看到的面积)
设$K \subset \mathbb{R}^n$为凸体，$n \ge 2$。则$\mathcal{H}^{n-1}(\partial K) < \infty$，且存在一个博雷尔映射$\nu$在$\partial K$上，满足$|\nu| = 1$，在$\partial K$上于$\mathcal{H}^{n-1}$几乎每一点处正交。
$$ \int_{\partial K} |\nu(x) \cdot e| \, d\mathcal{H}^{n-1}(x) = 2 \, \mathcal{H}^{n-1}(\pi_e(K)) \qquad \text{for every unit vector } e . $$ {#eq:arco-shadow}
:::

::: proof
*影子中一个点上方的$\partial K$中的点。* 设$q$是$\pi_e(K)$的相对内点。内部$K$的像是$e^\perp$中的凸开集，并在$\pi_e(K)$中稠密。所以它就是相对内部；直线$q + \mathbb{R} e$含有$K$的一个内点$x$。该直线与$K$交于一条线段，端点为$a \ne b$，且这些端点在$\partial K$中。位于$a$与$x$之间或$x$与$b$之间的点是$K$的内点，因为$x$附近的小球和一个端点一起张成的集合在$K$中是凸集。所以$\partial K$中恰好有两个点在$q$上方。

影子的其余点构成它的相对边界，该边界的测度为$0$。设$C$是$n - 1$维紧凸集，内点为$0$。则对每个$\lambda < 1$，$\lambda C$都在$C$的内部。所以$\partial C \subset C \setminus \lambda C$，而此差集的测度为$(1 - \lambda^{n-1}) \, \mathcal{H}^{n-1}(C)$。令$\lambda \to 1$。于是
$$ \int_{e^\perp} \mathcal{H}^0 \big( \partial K \cap \pi_e^{-1}(q) \big) \, d\mathcal{H}^{n-1}(q) = 2 \, \mathcal{H}^{n-1}(\pi_e(K)) . $$ {#eq:arco-two-points}

*法向量*。$K$的内部是一个有界凸的开集，因此是一个利普希茨域（@ex:esb-domains）。故$\partial K$互不相交的博雷尔集的有限并，每个集合经旋转后都是某个利普希茨函数图像的一部分。设$\Phi(p) = (p, u(p))$、$p \in P$为这样的部分，并令
$$ \nu(\Phi(p)) = \frac{(-Du(p), 1)}{\sqrt{1 + |Du(p)|^2}} $$ {#eq:arco-normal}
其中$u$是可微的。在其余点，也就是一个测度为$0$的集合上，设$\nu$为任意固定的单位向量。向量@eq:arco-normal与向量$\partial_i \Phi(p)$正交。集合$P$有界，且$J\Phi$有界，因此$\mathcal{H}^{n-1}(\partial K) < \infty$。

两个面积公式。设 $M = D\Phi(p)$，一个 $n \times (n-1)$ 阶矩阵，且设 $\nu = \nu(\Phi(p))$。矩阵 $(M, e)$ 增加一列 $e$ 后，其行列式为 $\pm J_M \, (\nu \cdot e)$。为此，将 $e$ 替换为 $(\nu \cdot e) \, \nu$，它与 $e$ 相比仅是 $M$ 的若干列的线性组合，因此有 $\det (M, \nu)^2 = \det M^{\mathsf T} M$。如果我们从其他列中减去 $e$ 的倍数，则得到行列式相同的矩阵 $(\pi_e M, e)$。其绝对值为 $J_{\pi_e M}$。所以
$$ J(\pi_e \circ \Phi) = |\nu \cdot e| \, J\Phi \qquad \text{almost everywhere on } P . $$ {#eq:arco-tilt}
$\pi_e \circ \Phi$在$P$上的面积公式表明，左边的积分等于$\mathcal{H}^0(\Phi(P) \cap \pi_e^{-1}(q))$在$q \in e^\perp$上的积分。由关于$\Phi$的@eq:arco-change-injective，右边的积分等于$|\nu \cdot e|$在$\Phi(P)$上的积分。对$\partial K$的各个部分求和，并使用@eq:arco-two-points。
:::

因子$|\nu \cdot e|$是法线与光线方向夹角的余弦的绝对值。一块倾斜的表面，其阴影按这个因子缩小。

## 在所有方向上的平均值

::: theorem thm:arco-cauchy (柯西表面积公式)
设$K \subset \mathbb{R}^n$为凸体，$n \ge 2$，并设$\sigma$为$S^{n-1}$上的表面测度。则
$$ \mathcal{H}^{n-1}(\partial K) = \frac{1}{\omega_{n-1}} \int_{S^{n-1}} \mathcal{H}^{n-1}(\pi_e(K)) \, d\sigma(e) . $$ {#eq:arco-cauchy}
:::

这是**柯西表面积公式**。阴影的平均值等于积分除以$\sigma(S^{n-1}) = n \omega_n$。因此，面积等于$\frac{n \omega_n}{\omega_{n-1}}$乘以平均阴影。该系数在平面中为$\pi$，在空间中为$4$。

::: proof
对单位向量$\nu$，设$c(\nu) = \int_{S^{n-1}} |\nu \cdot e| \, d\sigma(e)$。由于$\sigma$在旋转下不变（@thm:cvar-polar），$c(\nu) = c$与$\nu$无关。我们从单位球求出$c$。对于$K = \overline{B}(0, 1)$，@lem:arco-shadow在$x \in S^{n-1}$处的法向量为$\pm x$，其影子是$n - 1$维单位球。在球面上取$\sigma = \mathcal{H}^{n-1}$（@prop:arco-surfaces）时，该引理给出
$$ c = \int_{S^{n-1}} |x \cdot e| \, d\sigma(x) = 2 \omega_{n-1} . $$ {#eq:arco-cosine}
现在设$K$为任意凸体。将@eq:arco-shadow在$e \in S^{n-1}$上积分，并交换积分顺序，这些积分是关于有限测度（@thm:fub-tonelli）的：
$$ 2 \int_{S^{n-1}} \mathcal{H}^{n-1}(\pi_e(K)) \, d\sigma(e) = \int_{\partial K} c \, d\mathcal{H}^{n-1} = 2 \omega_{n-1} \, \mathcal{H}^{n-1}(\partial K) . $$
:::

当$n = 1$时，凸体是线段，其边界有两个点，它的两个影子都是单点。此时公式变为$2 = 1 + 1$。

::: example ex:arco-cube (立方体的平均影子)
设$K = [0, 1]^3$。在垂直于$e_i$的两个面上，有$|\nu \cdot e| = |e_i|$，其中此时$e = (e_1, e_2, e_3)$。因此，由@eq:arco-shadow得阴影$|e_1| + |e_2| + |e_3|$。它沿一条棱为$1$，沿一个面的对角线为$\sqrt2$，沿立方体的体对角线为$\sqrt3$（@fig:arco-shadow）。$|e_i|$在球面上的平均值为$\frac{2 \omega_2}{4\pi} = \frac12$。因此平均影子为$\frac32$，这就是$\frac64$，即立方体表面积的四分之一。
:::

::: figure fig:arco-shadow {fig=n20-arco-shadow width=0.95}
单位立方体在地面上的三个影子，光线从上方射来。光线分别沿（a）一条棱，（b）一个面的对角线，（c）立方体的体对角线方向照射。三个影子的面积分别为$1$、$\sqrt2$和$\sqrt3$。
:::

::: corollary cor:arco-monotone (一个凸体位于另一个凸体内部)
设$K \subset K'$为$\mathbb{R}^n$中的凸体，$n \ge 2$。则$\mathcal{H}^{n-1}(\partial K) \le \mathcal{H}^{n-1}(\partial K')$。
:::

::: proof
对于每一个$e$，我们有$\pi_e(K) \subset \pi_e(K')$。在$e$上积分，并使用@eq:arco-cauchy。
:::

内部的凸体必须是凸的。单位圆盘内有许多细长尖刺的星形，其边界可以任意长。证明在@eq:arco-two-points处失效：一条直线可以与边界交于两个以上的点。

外层集合不必是凸的。设$K'$为任意紧集，它包含凸体$K$。设$\pi$把每个点映到$K$中离它最近的点。把@thm:lsp-projection第2部分对两点$x$和$x'$的不等式相加，得到$|\pi x - \pi x'|^2 \le (x - x') \cdot (\pi x - \pi x')$。因此$\pi$的常数为$1$。对于$x \in \partial K$，取过$x$且使$K$位于一侧的超平面；另一侧是从$x$出发、与该超平面垂直的射线。这条射线上所有点的最近点都是$x$。该射线在$K'$的一点离开$\partial K'$。因此$\pi$把$\partial K'$映满到$\partial K$上，再由@prop:haus-lipschitz得到该不等式。

::: check chk:arco-cauchy
1. 在平面中，对于半径为$r$的圆盘，柯西公式说明了什么？它如何描述凸多边形的影子长度？
2. $\mathbb{R}^3$中面积为$4\pi$的哪些凸体，其平均影子为$\pi$？
3. @thm:arco-cauchy的证明在哪里用到了单位球？
:::
