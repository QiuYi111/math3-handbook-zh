---
title: 变量替换定理
---

非线性映射会把空间不同部分拉伸不同的倍数。但在点$\mathbf{c}$附近，$C^1$类映射$\boldsymbol{\Phi}$与它的仿射近似$\mathbf{u} \mapsto \boldsymbol{\Phi}(\mathbf{c}) + J_{\boldsymbol{\Phi}}(\mathbf{c})(\mathbf{u} - \mathbf{c})$很接近；由@thm:linear-change-volume，这个仿射映射把体积乘以$|\det J_{\boldsymbol{\Phi}}(\mathbf{c})|$。所以$\mathbf{c}$附近的小立方体映到一个小弯曲集合，其体积约为原立方体体积的$|\det J_{\boldsymbol{\Phi}}(\mathbf{c})|$倍。把区域切成小立方体，加起来，因子$|\det J_{\boldsymbol{\Phi}}|$就进入了积分。本节把这个论证讲严格。

## 微分同胚

::: definition def:diffeomorphism (微分同胚)
设$U$和$V$是$\mathbb{R}^n$中的开集。从$U$到$V$的一个**微分同胚**是一个双射$\boldsymbol{\Phi} \colon U \to V$，使得$\boldsymbol{\Phi}$在$U$上属于类$C^1$，且逆映射$\boldsymbol{\Phi}^{-1}$在$V$上属于类$C^1$。
:::

::: lean def:diffeomorphism
:::

::: definition def:jacobian-determinant (雅可比行列式)
设$\boldsymbol{\Phi} \colon U \to \mathbb{R}^n$在$\mathbf{u}$处可微。函数$\boldsymbol{\Phi}$在$\mathbf{u}$处的**雅可比行列式**为$\det J_{\boldsymbol{\Phi}}(\mathbf{u})$，即其雅可比矩阵（@def:jacobian-matrix）的行列式。当$\boldsymbol{\Phi}$将$(u, v)$映射到$(x, y)$时，我们也写作
$$ \frac{\partial(x, y)}{\partial(u, v)} = \det \begin{bmatrix} \partial x / \partial u & \partial x / \partial v \\ \partial y / \partial u & \partial y / \partial v \end{bmatrix} , $$
同样地，对于三个变量也是如此。
:::

::: lean def:jacobian-determinant
:::

微分同胚的雅可比行列式永不为零。事实上，$\boldsymbol{\Phi}^{-1}(\boldsymbol{\Phi}(\mathbf{u})) = \mathbf{u}$，所以由链式法则（@thm:chain-rule-rn）得$J_{\boldsymbol{\Phi}^{-1}}(\boldsymbol{\Phi}(\mathbf{u})) \, J_{\boldsymbol{\Phi}}(\mathbf{u}) = I$，两个因子的行列式之积为 1。反过来，第八章的反函数定理（@thm:inverse-function）说明了如何求微分同胚。设$\boldsymbol{\Phi} \colon U \to \mathbb{R}^n$属于类$C^1$，且是一一映射，其雅可比行列式永不为零。则$V = \boldsymbol{\Phi}(U)$是开集，且$\boldsymbol{\Phi}$是从$U$到$V$的微分同胚。

::: example ex:cov-polar-diffeomorphism (极坐标)
极坐标映射$\mathbf{P}(r, \theta) = (r\cos\theta, r\sin\theta)$（@def:polar-map）属于类$C^1$，其雅可比行列式为$r$（@eq:chain-polar-jacobian）。在开带形$U = (0, \infty) \times (-\pi, \pi)$上，它是一一映射，且$r > 0$。因此，$\mathbf{P}$是从$U$到去掉射线$\{ (x, 0) : x \le 0 \}$后的平面的微分同胚。在更大的集合$[0, \infty) \times [-\pi, \pi]$上，它不是一一映射：所有满足$r = 0$的点都映到原点，而$\theta = \pm\pi$给出相同的像点。
:::

## 定理

::: theorem thm:change-of-variables (变量替换)
设$U$和$V$是$\mathbb{R}^n$中的开集，设$\boldsymbol{\Phi} \colon U \to V$是微分同胚，设$D \subseteq U$是紧致且乔丹可测的。则$\boldsymbol{\Phi}(D)$是紧致且乔丹可测的，对每个在$\boldsymbol{\Phi}(D)$上连续的函数$f$，
$$ \int_{\boldsymbol{\Phi}(D)} f = \int_D (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}| . $$ {#eq:cov-formula}
:::

::: lean thm:change-of-variables
:::

在二元情形下，取$\boldsymbol{\Phi}(u, v) = (x, y)$，公式为
$$ \iint_{\boldsymbol{\Phi}(D)} f(x, y) \, dx \, dy = \iint_D f\big( x(u, v), y(u, v) \big) \left| \frac{\partial(x, y)}{\partial(u, v)} \right| du \, dv . $$
使用方法：把旧变量写成新变量的函数，找出映到积分区域上的新变量区域$D$，并把$dx \, dy$换成$|\partial(x, y)/\partial(u, v)| \, du \, dv$。

当$n = 1$，$\varphi$在$[a, b]$上递增时，@eq:cov-formula就是 N1 中的代换法则。若$\varphi$递减，则$[a, b]$的像是$[\varphi(b), \varphi(a)]$，绝对值$|\varphi'| = -\varphi'$和反向的积分限相抵消。在多元情形中，区域没有首末点之分，所以只有取绝对值才有意义。

证明的关键是一个估计：一个小立方体映到一个集合里，这个集合包含在导数所对应平行四边形的略大一些的副本中。@fig:cov-small-box-image画出了一个小立方体及其像。

::: figure fig:cov-small-box-image {fig=n2-small-box-image width=0.9}
映射$\boldsymbol{\Phi}(u, v) = (u^2 - v^2, \, 2uv)$。(a) 正方形$C = [1, 1.4] \times [0.4, 0.8]$，中心为$\mathbf{c} = (1.2, 0.6)$，分成 16 个小正方形。(b) 像$\boldsymbol{\Phi}(C)$由四段抛物线弧围成，小正方形映成小块曲线区域。虚线平行四边形是$\boldsymbol{\Phi}(\mathbf{c}) + J_{\boldsymbol{\Phi}}(\mathbf{c})(C - \mathbf{c})$，即在点$\mathbf{c}$处的仿射近似的像。它的面积为$\det J_{\boldsymbol{\Phi}}(\mathbf{c}) \cdot 0.16 = 7.2 \cdot 0.16 = 1.152$，而$\boldsymbol{\Phi}(C)$的面积为$1.169$。正方形越小，这两个集合越吻合。
:::

::: lemma lem:cov-near-parallelogram (小立方体映成近似为平行体的集合) {lean="none: the proof needs uniform bounds on the derivative of a diffeomorphism on a compact set, and it is long"}
设$\boldsymbol{\Phi} \colon U \to V$为微分同胚，设$K \subseteq U$为紧集，且设$\varepsilon > 0$。则存在一个$\delta > 0$，具有如下性质：若$C \subseteq K$是以$\mathbf{c}$为中心、边长小于$\delta$的立方体，则
$$ \boldsymbol{\Phi}(C) \subseteq \boldsymbol{\Phi}(\mathbf{c}) + J_{\boldsymbol{\Phi}}(\mathbf{c}) \big( (1 + \varepsilon)(C - \mathbf{c}) \big) , \qquad v\big( \boldsymbol{\Phi}(C) \big) \le (1 + \varepsilon)^n \, |\det J_{\boldsymbol{\Phi}}(\mathbf{c})| \, v(C) . $$
:::

这里$C - \mathbf{c}$是把立方体$C$平移、使其中心位于原点后的集合，$(1 + \varepsilon)(C - \mathbf{c})$是把这个立方体的每条边乘以$1 + \varepsilon$得到的立方体。

::: proof
由伴随矩阵求逆公式，$J_{\boldsymbol{\Phi}}(\mathbf{u})^{-1}$的元素是$\mathbf{u}$的连续函数，所以$J_{\boldsymbol{\Phi}}(\mathbf{u})^{-1}$的算子范数在紧集$K$上有界，上界为某个数$M$。$J_{\boldsymbol{\Phi}}$的元素在$K$上一致连续。因此存在$\delta > 0$，使得
$$ \lVert J_{\boldsymbol{\Phi}}(\mathbf{u}) - J_{\boldsymbol{\Phi}}(\mathbf{c}) \rVert \le \frac{\varepsilon}{M \sqrt{n}} \qquad \text{for } \mathbf{u}, \mathbf{c} \text{ in } K \text{ with } \lVert \mathbf{u} - \mathbf{c} \rVert < \sqrt{n} \, \delta . $$
设$C$的边长为$s < \delta$，写出$T = J_{\boldsymbol{\Phi}}(\mathbf{c})$，并设
$$ \mathbf{g}(\mathbf{u}) = T^{-1} \big( \boldsymbol{\Phi}(\mathbf{u}) - \boldsymbol{\Phi}(\mathbf{c}) \big) - (\mathbf{u} - \mathbf{c}) . $$
于是$\mathbf{g}(\mathbf{c}) = \mathbf{0}$，且$D\mathbf{g}(\mathbf{u}) = T^{-1} \big( J_{\boldsymbol{\Phi}}(\mathbf{u}) - T \big)$，它在$C$上的算子范数至多为$M \cdot \varepsilon / (M\sqrt{n}) = \varepsilon / \sqrt{n}$。$C$中的点$\mathbf{u}$满足$\lVert \mathbf{u} - \mathbf{c} \rVert \le \sqrt{n} \, s/2$，而立方体是凸的，所以中值不等式（@thm:mean-value-inequality）给出$\lVert \mathbf{g}(\mathbf{u}) \rVert \le \varepsilon s / 2$。$\mathbf{u} - \mathbf{c}$的每个坐标都在$[-s/2, s/2]$中，所以
$$ T^{-1} \big( \boldsymbol{\Phi}(\mathbf{u}) - \boldsymbol{\Phi}(\mathbf{c}) \big) = (\mathbf{u} - \mathbf{c}) + \mathbf{g}(\mathbf{u}) $$
在于 $[-(1 + \varepsilon)s/2, (1 + \varepsilon)s/2]$。也就是说，$T^{-1}(\boldsymbol{\Phi}(\mathbf{u}) - \boldsymbol{\Phi}(\mathbf{c}))$在于 $(1 + \varepsilon)(C - \mathbf{c})$。应用 $T$，并加上 $\boldsymbol{\Phi}(\mathbf{c})$，可得包含关系。集合 $\boldsymbol{\Phi}(C)$由 @lem:cov-lipschitz-content-zero可知是乔丹可测的，如同下面定理的证明所示。平移不会改变体积，因此 @thm:linear-change-volume给出了体积的上界。
:::

::: proof (@thm:change-of-variables的证明)
*$\boldsymbol{\Phi}(D)$是乔丹可测的。* 紧集在连续映射下的像是紧集。映射$\boldsymbol{\Phi}$连续，其逆也连续，所以它把$D$的内点映到$\boldsymbol{\Phi}(D)$的内点，并且$\partial \boldsymbol{\Phi}(D) = \boldsymbol{\Phi}(\partial D)$。集合$\partial D$的测度为零，且包含在紧集$D$中，所以由@lem:cov-lipschitz-content-zero的第 2 部分，它的像的体积为零。

*关于$f \ge 0$的一个不等式。* 由于$D$是紧集而$U$是开集，存在$r > 0$，使得与$D$的距离不超过$r$的点组成的集合$K$包含在$U$中。集合$K$是紧集。设$h = (f \circ \boldsymbol{\Phi}) |\det J_{\boldsymbol{\Phi}}|$在$D$上，$h = 0$在$D$外，又设$B$是$f$在$\boldsymbol{\Phi}(D)$上的上界。令$\varepsilon > 0$。函数$|\det J_{\boldsymbol{\Phi}}|$在$K$上一致连续，所以对于$K$中的小立方体$C$，它在$C$上的变化量小于$\varepsilon$。

把$\mathbb{R}^n$切成由边长为$s$的小立方体组成的网格，设$C_1, \dots, C_m$是与$D$相交的立方体。当$s$较小时，它们位于$K$中，并满足@lem:cov-near-parallelogram。它们的像覆盖$\boldsymbol{\Phi}(D)$，且任意两个像的交集体积为零。设$f_{\boldsymbol{\Phi}(D)}$在$f$上等于$\boldsymbol{\Phi}(D)$，在其他地方为 0。在$\boldsymbol{\Phi}(C_i)$上，它不超过$M_i$，即$f \circ \boldsymbol{\Phi}$在$C_i \cap D$上的最大值。由@prop:volume-additive和引理，
$$ \int_{\boldsymbol{\Phi}(D)} f = \sum_{i=1}^m \int_{\boldsymbol{\Phi}(C_i)} f_{\boldsymbol{\Phi}(D)} \le (1 + \varepsilon)^n \sum_{i=1}^m M_i \, |\det J_{\boldsymbol{\Phi}}(\mathbf{c}_i)| \, v(C_i) . $$
在$C_i \cap D$中的点$\mathbf{u}$处，若$f \circ \boldsymbol{\Phi}$取值为$M_i$，则$|\det J_{\boldsymbol{\Phi}}(\mathbf{c}_i)| \le |\det J_{\boldsymbol{\Phi}}(\mathbf{u})| + \varepsilon$，所以$M_i |\det J_{\boldsymbol{\Phi}}(\mathbf{c}_i)| \le \sup_{C_i} h + \varepsilon B$。因此右边的和不超过$\sum_i (\sup_{C_i} h) \, v(C_i) + \varepsilon B \, v(Q)$，其中$Q$是包含$K$的长方体。这是$h$的上和再加上一个很小的项。当$s \to 0$时，与$\partial D$相交的立方体的总体积趋于 0，如@lem:cov-lipschitz-content-zero的证明中那样；在其余立方体上，$h$一致连续。所以上和趋于$\int_D h$，如@thm:continuous-integrable-box的证明中那样。先令$s \to 0$，再令$\varepsilon \to 0$：
$$ \int_{\boldsymbol{\Phi}(D)} f \le \int_D (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}| . $$ {#eq:cov-half}

*反向不等式。* 把@eq:cov-half用于微分同胚$\boldsymbol{\Phi}^{-1} \colon V \to U$、紧的乔丹可测集$\boldsymbol{\Phi}(D)$，以及$D$上的连续非负函数$F = (f \circ \boldsymbol{\Phi}) |\det J_{\boldsymbol{\Phi}}|$：
$$ \int_D F \le \int_{\boldsymbol{\Phi}(D)} (F \circ \boldsymbol{\Phi}^{-1}) \, |\det J_{\boldsymbol{\Phi}^{-1}}| . $$
在点$\mathbf{x} = \boldsymbol{\Phi}(\mathbf{u})$处，右边的被积函数等于$f(\mathbf{x}) \, |\det J_{\boldsymbol{\Phi}}(\mathbf{u})| \, |\det J_{\boldsymbol{\Phi}^{-1}}(\mathbf{x})| = f(\mathbf{x})$，因为两个行列式之积为 1。所以$\int_D F \le \int_{\boldsymbol{\Phi}(D)} f$，结合@eq:cov-half，即得@eq:cov-formula。

*任意符号。* $\boldsymbol{\Phi}(D)$上的连续函数$f$有下界，设某个$-B$为其下界。对$f + B \ge 0$和常数$B$应用公式，再相减。
:::

上面的证明是完整的，只有一点我们只是略述过：$h$在立方体网格上的上和趋于$\int_D h$。@exr:cov-full-proof要求你补全这一点和其他细节。

## 无关的边

极坐标把矩形$[0, R] \times [0, 2\pi]$映到半径为$R$的圆盘上，但这个映射不是微分同胚。整个边$r = 0$都映到原点，边$\theta = 0$和$\theta = 2\pi$映到同一线段。这些“不合法”的点位于矩形的边上，是一个体积为零的集合，因此不造成影响。

::: corollary cor:cov-boundary (变量替换中的不良边)
设$U \subseteq \mathbb{R}^n$为开集，设$\boldsymbol{\Phi} \colon U \to \mathbb{R}^n$属于$C^1$类，设$D \subseteq U$紧致且乔丹可测。假设$\boldsymbol{\Phi}$在$D$的内部是一一对应的，且$\det J_{\boldsymbol{\Phi}} \ne 0$在其中成立。则$\boldsymbol{\Phi}(D)$是乔丹可测的，且对每个在$\boldsymbol{\Phi}(D)$上连续的$f$，@eq:cov-formula成立。
:::

::: proof
设$W$为$D$的内部。由反函数定理，$\boldsymbol{\Phi}$是从$W$到开集$\boldsymbol{\Phi}(W)$的微分同胚。因此，$\boldsymbol{\Phi}(W)$中的点是$\boldsymbol{\Phi}(D)$的内点，且$\partial \boldsymbol{\Phi}(D) \subseteq \boldsymbol{\Phi}(\partial D)$的内容为零（由@lem:cov-lipschitz-content-zero可知）。所以$\boldsymbol{\Phi}(D)$是乔丹可测的。

对每个$k$，设$D_k$为边长为$2^{-k}$的网格中所有位于$W$内的立方体的并集。它紧致且乔丹可测，由该定理应用于$W$上的微分同胚得，
$$ \int_{\boldsymbol{\Phi}(D_k)} f = \int_{D_k} (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}| . $$
一个网格立方体若与$D$相交但不包含在$W$中，则它与$\partial D$相交。所以$D \setminus D_k$包含在那些与$\partial D$相交的立方体中，这些立方体的总体积当$k \to \infty$时趋于0。由@lem:cov-lipschitz-content-zero证明中的估计，这些立方体的像的总体积也趋于0。两个被积函数都有界，所以两边分别趋于@eq:cov-formula的两边。
:::

::: lean cor:cov-boundary
:::

## 一个例子

该定理在新变量下区域有简单描述时最为有用，即使被积函数并未变得更简单。

::: example ex:cov-hyperbolas (两条双曲线之间的区域)
设$E$为第一象限内位于双曲线$xy = 1$与$xy = 2$之间、直线$y = x$与$y = 2x$之间的区域。在新变量$u = xy$和$v = y/x$下，该区域是正方形$D = [1, 2]^2$。求解旧变量：$uv = y^2$和$u/v = x^2$，所以
$$ \boldsymbol{\Phi}(u, v) = \big( \sqrt{u/v}, \ \sqrt{uv} \big) , $$
这是从开象限$u, v > 0$到开象限$x, y > 0$的微分同胚，其逆映射为$(x, y) \mapsto (xy, y/x)$。先求逆映射的雅可比行列式更方便，再利用两个行列式的乘积为1：
$$ \frac{\partial(u, v)}{\partial(x, y)} = \det \begin{bmatrix} y & x \\ -y/x^2 & 1/x \end{bmatrix} = \frac{y}{x} + \frac{y}{x} = 2v , \qquad \frac{\partial(x, y)}{\partial(u, v)} = \frac{1}{2v} . $$
所以$E$的面积是$\iint_D \frac{1}{2v} \, du \, dv = \frac12 \ln 2$，且
$$ \iint_E xy \, dA = \int_1^2 \int_1^2 \frac{u}{2v} \, du \, dv = \frac32 \cdot \frac12 \ln 2 = \frac34 \ln 2 \approx 0.520 . $$
:::

::: pitfall pit:cov-covering-twice
映射必须是单射，至少在$D$的内部如此。极坐标映射把$[0, 1] \times [0, 4\pi]$映到单位圆盘上，但圆盘被覆盖两次，而$\iint r \, dr \, d\theta = 2\pi$在这个矩形上的面积是圆盘面积的两倍。绝对值也很重要。如果没有它，像$(u, v) \mapsto (v, u)$这样翻转定向的映射会给出负面积。
:::

::: check chk:cov-theorem
1. 求$x = u^2 - v^2$、$y = 2uv$时的$\partial(x, y)/\partial(u, v)$。
2. 求$\iint_E \frac{y}{x} \, dA$在@ex:cov-hyperbolas中区域$E$上的值。
3. 对$[-1, 1]$上的映射$\Phi(u) = u^2$，公式会给出$\int_{[0,1]} f = \int_{-1}^1 f(u^2) \, 2|u| \, du$。验证这对$f = 1$不成立，并说明哪个假设不成立。
:::
