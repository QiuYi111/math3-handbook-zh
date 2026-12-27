---
title: 坐标下的公式
---

设$\Phi \colon V \to G$是从开集$V \subseteq \mathbb{R}^n$到$G$的一个开集上的微分同胚。第$i$条坐标曲线的左速度为$\Phi^{-1}\partial_i\Phi = d(L_{\Phi^{-1}})\partial_i\Phi \in \mathfrak{g}$。对于矩阵群，它是矩阵的乘积。设$\omega$是左不变的$n$-形式，它在$\mathfrak{g}$的一个固定基上的取值为$1$。则在该基下$\omega(\partial_1\Phi, \dots, \partial_n\Phi) = \det(\Phi^{-1}\partial_1\Phi, \dots, \Phi^{-1}\partial_n\Phi)$。因此由@lem:lhaa-density
$$ \int_{\Phi(V)} f \, d|\omega| = \int_V f(\Phi(t)) \, \big| \det(\Phi^{-1}\partial_1\Phi, \dots, \Phi^{-1}\partial_n\Phi) \big| \, dt . $$ {#eq:lhaa-velocities}
有时无需计算。

::: example ex:lhaa-three-groups (三个群，无需计算)
**可逆矩阵。** 在$GL(n, \mathbb{R})$上，测度$|\det x|^{-n} \, dx$既是左哈尔测度又是右哈尔测度（@prop:rmk-haar-examples）。该群是$\mathbb{R}^{n^2}$的开集，映射$x \mapsto gx$把每一列分别按$g$作用在$n$列上。所以它的行列式为$(\det g)^n$；用行来计算，对$x \mapsto xg$也得出相同结果。

**海森堡群。** 由@eq:gliea-heisenberg知，$\mathrm{Heis} = \mathbb{R}^3$的左平移和右平移是仿射映射，其线性部分是上三角矩阵，对角线元素全为1。所以$dx \, dy \, dz$既是左哈尔测度又是右哈尔测度。

**群$SU(2)$。** 作为单位四元数，它就是$S^3$。5.1节已说明，曲面测度$\sigma$是不变的。所以由唯一性得$\mu_{SU(2)} = \sigma/(2\pi^2)$。
:::

::: example ex:lhaa-euler (欧拉角)
将旋转写成$\Phi(\alpha, \beta, \gamma) = R_z(\alpha)R_y(\beta)R_z(\gamma)$，其中$0 < \alpha, \gamma < 2\pi$，$0 < \beta < \pi$，$R_y$和$R_z$分别是绕$\mathbf{e}_2$和$\mathbf{e}_3$的旋转。我们把$\mathfrak{so}(3)$视为$\mathbb{R}^3$。由@lem:gexp-left-velocity知，三个左速度分别是$R_z(\gamma)^{-1}R_y(\beta)^{-1}\mathbf{e}_3$、$R_z(\gamma)^{-1}\mathbf{e}_2$和$\mathbf{e}_3$。我们把这三个量都乘以$R_z(\gamma)$，这不会改变行列式。现在$R_y(\beta)^{-1}\mathbf{e}_3 = (-\sin\beta, 0, \cos\beta)$，所以行列式的绝对值为$\sin\beta$。

这里映射$\Phi$是单射。它只遗漏了含$\beta \in \{0, \pi\}$或$\alpha = 0$或$\gamma = 0$的乘积，这些乘积是曲面和曲线的像，测度为零。$\sin\beta$的积分为$2\pi \cdot 2 \cdot 2\pi = 8\pi^2$。因此
$$ d\mu_{SO(3)} = \frac{\sin\beta}{8\pi^2} \, d\alpha \, d\beta \, d\gamma . $$ {#eq:lhaa-euler}
所以$\alpha$、$\gamma$和$\cos\beta$是均匀的，但$\beta$不是（@fig:lhaa-euler）。
:::

::: figure fig:lhaa-euler {fig=g12-lhaa-euler width=1.0}
$SO(3)$的哈尔测度在欧拉角下的表示。(a) 角$\beta$的密度$\frac12\sin\beta$。六个条带概率相等，在$0$和$\pi$附近较宽。(b) 球面上的点$R_z(\alpha)R_y(\beta)\mathbf{e}_3$与$\mathbf{e}_3$的夹角为$\beta$。条带之间的五个$\beta$值把球面切成六个等高区域，所以$\cos\beta$是均匀的。
:::

## 第一类坐标

选取$\mathfrak{g}$的一组基，令$dX$为其坐标下的勒贝格测度，令$\omega$为左不变的$n$-形式，其在该基上的值为$1$。

::: proposition prop:lhaa-exp-density (第一类坐标下的哈尔测度) {lean="none: the statement uses the exponential map of a Lie group, which Mathlib does not have"}
设$V \subseteq \mathfrak{g}$是定义在上面的一个开集，使得$\exp$在此集合上是单射的，且$\operatorname{ad} X$关于$X \in V$的任一特征值都不是$2\pi ik$，其对应的整数特征指数为$k \ne 0$。则$\exp$是从$V$到一个开集的微分同胚，对每个博雷尔函数$f \ge 0$
$$ \int_{\exp V} f \, d|\omega| = \int_V f(\exp X) \, j(X) \, dX , \qquad j(X) = \Big| \det\frac{1 - e^{-\operatorname{ad} X}}{\operatorname{ad} X} \Big| = \prod_\lambda \Big| \frac{1 - e^{-\lambda}}{\lambda} \Big| . $$ {#eq:lhaa-exp-density}
乘积遍历$\operatorname{ad} X$在$\mathfrak{g} \otimes \mathbb{C}$上的特征值$\lambda$，计及重数；$\lambda = 0$对应的因子为$1$。若右哈尔测度在$e$处取相同密度，则该密度为$j(-X)$。如果$G$连通且是单模群，那么
$$ j(X) = j(-X) = \prod_\lambda \Big| \frac{\sinh(\lambda/2)}{\lambda/2} \Big| . $$ {#eq:lhaa-exp-sinh}
:::

::: proof
由@cor:gexp-regular$\exp$在$V$的每一点都是局部微分同胚，且为单射。因此它是某个开集上的微分同胚。由@thm:gexp-derivative可知，坐标曲线的左速度是矩阵$\beta(\operatorname{ad} X)$的列。其中$\beta$不是角度，而是第二章中的函数$\beta(z) = (1 - e^{-z})/z$。现在@eq:lhaa-velocities给出了带有$j(X) = |\det\beta(\operatorname{ad} X)|$的积分。在$\mathbb{C}$上，可将$\operatorname{ad} X$写成上三角矩阵。于是$\beta(\operatorname{ad} X)$是上三角矩阵，其对角线上的元素为$\beta(\lambda)$。

由@prop:lhaa-modular的第2部分可知，右哈尔测度的密度为$\Delta_G(\exp X)^{-1}j(X)$。这个密度等于$|\det e^{\operatorname{ad} X}| \, j(X)$，并且$e^z\beta(z) = \beta(-z)$，所以它也等于$j(-X)$。对于连通单模群，$\lambda$之和为$\operatorname{tr}\operatorname{ad} X = 0$，因为对所有$t$都有$1 = \det\operatorname{Ad}(\exp tX) = e^{t\operatorname{tr}\operatorname{ad} X}$。所以我们可以将乘积乘以$\prod_\lambda e^{\lambda/2} = 1$。
:::

图像$\exp V$可能遗漏一个正测度的集合，如$SL(2, \mathbb{R})$所示。如果$\mathfrak{g}$是幂零的，那么所有$\lambda$都是$0$且$j = 1$。这与海森堡群一致。

::: example ex:lhaa-so3-exp (旋转向量的球)
向量$X = \theta\mathbf{n} \in \mathbb{R}^3 = \mathfrak{so}(3)$给出旋转$\exp X = R(\mathbf{n}, \theta)$。设$V$为球$\theta < \pi$。在此球上$\exp$是单射，且$\operatorname{ad} X$是映射$\mathbf{y} \mapsto X \times \mathbf{y}$，其特征值为$0$和$\pm i\theta$。所以
$$ j(X) = \Big( \frac{\sin(\theta/2)}{\theta/2} \Big)^2 . $$ {#eq:lhaa-so3-density}
它从中心处的$1$下降到边界处的$4/\pi^2 \approx 0.405$（@fig:lhaa-exp）。像是$SO(3)$除去绕$180^\circ$的旋转后的部分。这些旋转构成一个球面的像，所以其测度为零。总质量为
$$ \int_0^\pi 4\pi\theta^2 \, \frac{4\sin^2(\theta/2)}{\theta^2} \, d\theta = 8\pi\int_0^\pi (1 - \cos\theta) \, d\theta = 8\pi^2 . $$
所以该角度具有密度$8\pi(1 - \cos\theta)/(8\pi^2) = (1 - \cos\theta)/\pi$，如@eq:lhaa-angle所示。
:::

::: figure fig:lhaa-exp {fig=g12-lhaa-exp width=1.0}
$SO(3)$在旋转向量球中的哈尔测度。（a）通过半径为$\pi$的球心的截面。颜色更深的环密度更大。（b）密度作为角度$\theta$的函数，其值在$\theta = \pi$处为$4/\pi^2$。
:::

::: check chk:lhaa-formulas
1. 一个程序均匀地选择三个欧拉角。哪些旋转出现过于频繁？
2. 在映射群$ax + b$中，设$X = xv_1 + yv_2$。$\operatorname{ad} X$的特征值为$0$和$x$。求$j(X)$，以及右哈尔测度的密度。
3. 为何@eq:lhaa-exp-density不适用于$SO(3)$和球$\theta < 2\pi$？
:::
