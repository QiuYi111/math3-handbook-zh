---
title: 参数化方式的独立性
---

一个曲面可以有多种参数化方式。单位球的上半部分是球面片@ex:surf-sphere的一部分，也是函数$\sqrt{1 - x^2 - y^2}$定义在单位圆盘上的图形。我们是用坐标片来定义面积、曲面积分和通量的，因此必须证明这些数值属于曲面本身，而不属于所选的分片方式。对于曲线，这一点由@thm:line-integral-reparametrization保证。对于曲面，所用的工具是第11章的变量替换定理。

## 改变参数

设$\mathbf{r}$是$D$上的正则曲面片，定义在开集$U \supseteq D$上。设$\tilde{U}$是开集，$\boldsymbol{\phi} \colon \tilde{U} \to U$是微分同胚（@def:diffeomorphism），即$C^1$类的双射，且其逆映射也是$C^1$类的。记$\boldsymbol{\phi}(s, t) = (u(s, t), v(s, t))$。设$\tilde{D} \subseteq \tilde{U}$是区域，满足$\boldsymbol{\phi}(\tilde{D}) = D$。则
$$ \tilde{\mathbf{r}} = \mathbf{r} \circ \boldsymbol{\phi} , \qquad \tilde{\mathbf{r}}(s, t) = \mathbf{r}\big( u(s, t), \ v(s, t) \big) , $$
它是$\tilde{D}$上的参数化曲面，像集为$S$。我们称它为$\mathbf{r}$的一个[重参数化]{.idx}。

::: lemma lem:surf-normal-reparametrization (参数变化下的法线)
在这种情况下，
$$ \tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t = \det D\boldsymbol{\phi}(s, t) \; \big( \mathbf{r}_u \times \mathbf{r}_v \big)\big( \boldsymbol{\phi}(s, t) \big) . $$ {#eq:surf-normal-reparametrization}
:::

::: proof
由链式法则（@thm:chain-rule-rn），其中$\mathbf{r}_u$和$\mathbf{r}_v$在$\boldsymbol{\phi}(s, t)$处求值，
$$ \tilde{\mathbf{r}}_s = u_s \, \mathbf{r}_u + v_s \, \mathbf{r}_v , \qquad \tilde{\mathbf{r}}_t = u_t \, \mathbf{r}_u + v_t \, \mathbf{r}_v . $$
叉积对每个因子是线性的（@prop:cross-rules），所以
$$ \tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t = u_s u_t \, \mathbf{r}_u \times \mathbf{r}_u + u_s v_t \, \mathbf{r}_u \times \mathbf{r}_v + v_s u_t \, \mathbf{r}_v \times \mathbf{r}_u + v_s v_t \, \mathbf{r}_v \times \mathbf{r}_v . $$
第一项和最后一项是 $\mathbf{0}$，而 $\mathbf{r}_v \times \mathbf{r}_u = -\mathbf{r}_u \times \mathbf{r}_v$。剩下的部分是 $(u_s v_t - v_s u_t) \, \mathbf{r}_u \times \mathbf{r}_v$，而 $u_s v_t - v_s u_t$ 是$\boldsymbol{\phi}$的雅可比矩阵的行列式。
:::

::: lean lem:surf-normal-reparametrization
:::

微分同胚在每一点都有$\det D\boldsymbol{\phi} \ne 0$，因为由链式法则，$D\boldsymbol{\phi}$的逆映射是$D(\boldsymbol{\phi}^{-1})$。因此引理表明$\tilde{\mathbf{r}}$仍是正则曲面片，且两个片的法向量共线。在$\det D\boldsymbol{\phi} > 0$处它们方向相同，在$\det D\boldsymbol{\phi} < 0$处方向相反。

## 面积与曲面积分

::: theorem thm:surface-area-reparametrization (面积与参数化无关)
在引理的情形下，设$f$是定义在$S$上的连续函数。则
$$ \iint_{\tilde{D}} f\big( \tilde{\mathbf{r}}(s, t) \big) \, \lVert \tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t \rVert \, dA = \iint_D f\big( \mathbf{r}(u, v) \big) \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA . $$
特别地，取$f = 1$时，两种参数化方式给出相同的面积。
:::

::: proof
设$g(u, v) = f(\mathbf{r}(u, v)) \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert$是$D$上的连续函数。由@eq:surf-normal-reparametrization，左边的被积函数为
$$ f\big( \mathbf{r}(\boldsymbol{\phi}(s, t)) \big) \, \big| \det D\boldsymbol{\phi}(s, t) \big| \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \big( \boldsymbol{\phi}(s, t) \big) = g\big( \boldsymbol{\phi}(s, t) \big) \, \big| \det D\boldsymbol{\phi}(s, t) \big| . $$
由变量替换定理（@thm:change-of-variables），它在$\tilde{D}$上的积分等于$g$在$\boldsymbol{\phi}(\tilde{D}) = D$上的积分。
:::

::: lean thm:surface-area-reparametrization
:::

面积元素变换为$d\tilde{S} = dS$：引理中的因子$|\det D\boldsymbol{\phi}|$正是$\boldsymbol{\phi}$拉伸参数域面积所用的因子，而变量替换定理把它消去了。

## 通量

对于通量，行列式的符号保持不变，因为被积函数包含$\tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t$本身，而不是其长度。

::: theorem thm:flux-reparametrization (通量与参数化无关)
在引理的情形下，设$\mathbf{F}$是定义在包含$S$的开集上的连续向量场。假设$\tilde{D}$是路径连通的。则$\det D\boldsymbol{\phi}$在$\tilde{D}$的所有点处符号相同，且
$$ \iint_{\tilde{D}} \mathbf{F}(\tilde{\mathbf{r}}) \cdot \big( \tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t \big) \, dA = \pm \iint_D \mathbf{F}(\mathbf{r}) \cdot \big( \mathbf{r}_u \times \mathbf{r}_v \big) \, dA , $$
当$\det D\boldsymbol{\phi} > 0$成立时，符号为$+$；当$\det D\boldsymbol{\phi} < 0$成立时，符号为$-$。
:::

::: proof
函数$\det D\boldsymbol{\phi}$在路径连通集$\tilde{D}$上连续且不为 0，因此由介值定理（@prop:path-connected-ivt），它处处同号。设这个符号为$\varepsilon = \pm 1$，于是$\det D\boldsymbol{\phi} = \varepsilon \, |\det D\boldsymbol{\phi}|$。令$g(u, v) = \mathbf{F}(\mathbf{r}(u, v)) \cdot (\mathbf{r}_u \times \mathbf{r}_v)$。由引理，左边的被积函数为
$$ \det D\boldsymbol{\phi}(s, t) \; g\big( \boldsymbol{\phi}(s, t) \big) = \varepsilon \, g\big( \boldsymbol{\phi}(s, t) \big) \, \big| \det D\boldsymbol{\phi}(s, t) \big| , $$
变量替换定理将其积分变为 $\varepsilon \iint_D g \, dA$。
:::

::: lean thm:flux-reparametrization
:::

因此通量只取决于曲面及其定向。两个参数化方式诱导同一定向，即$\det D\boldsymbol{\phi} > 0$时，给出相同的通量。定向相反的两个参数化方式给出的通量符号相反。

::: example ex:surf-swap-parameters (交换参数)
设$\tilde{\mathbf{r}}(s, t) = \mathbf{r}(t, s)$，于是$\boldsymbol{\phi}(s, t) = (t, s)$，且$\det D\boldsymbol{\phi} = -1$。则$\tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t = \mathbf{r}_v \times \mathbf{r}_u = -\mathbf{r}_u \times \mathbf{r}_v$。参数的顺序决定定向。球面采用参数$(\theta, \varphi)$而不是$(\varphi, \theta)$时，法向量指向内侧，得到通量$-4\pi a^3$，如@ex:surf-radial-flux中所示。
:::

## 两个有奇点的坐标片

定理需要在开集上定义微分同胚，而半球的两个坐标片之间并不具备这种关系。从球面坐标片到图形坐标的参数变换$(\varphi, \theta) \mapsto (\sin\varphi \cos\theta, \sin\varphi \sin\theta)$采用极坐标，半径为$\sin\varphi$。该变换在边$\varphi = 0$上不是一一对应的，其行列式$\sin\varphi \cos\varphi$在边$\varphi = 0$和$\varphi = \pi/2$上为零。第11章的变量替换定理允许在内容为零的集合上存在这样的奇点，上述两个定理也具有相同的证明，对此同样成立。然而，图形坐标片还存在第二个问题。

::: example ex:surf-hemisphere-graph (半球作为图形)
半径为$a$的球面的上半部分是函数$f(x, y) = \sqrt{a^2 - x^2 - y^2}$在半径为$a$的圆盘上的图形。此时$f_x = -x/f$，$f_y = -y/f$，所以
$$ \sqrt{1 + f_x^2 + f_y^2} = \sqrt{\frac{f^2 + x^2 + y^2}{f^2}} = \frac{a}{\sqrt{a^2 - x^2 - y^2}} . $$
这个函数在圆$x^2 + y^2 = a^2$附近无界，在这里$f$没有导数，因此该图形不是闭圆盘上的正则曲面片。在半径为$b < a$的较小圆盘上，极坐标给出
$$ \int_0^{2\pi} \int_0^b \frac{a \, r}{\sqrt{a^2 - r^2}} \, dr \, d\theta = 2\pi a \big( a - \sqrt{a^2 - b^2} \big) . $$
当$b \to a$时，这趋于$2\pi a^2$，即由@prop:sphere-area得到的半球面积。图形以极限的形式给出正确的面积，这是一个反常积分。
:::

## 曲面的切平面

我们现在可以完成@sec:surf-normal中的论证。设$\mathbf{p}$是曲面$S$上的光滑点，$\mathbf{r}$和$\tilde{\mathbf{r}}$是两个正则曲面片，各自在其定义域上是一一的，并且合起来覆盖$S$在$\mathbf{p}$附近的所有点。在$\mathbf{p}$附近，映射$\boldsymbol{\phi} = \mathbf{r}^{-1} \circ \tilde{\mathbf{r}}$把一个片的参数变成另一个片的参数。第8章的反函数定理（@thm:inverse-function）表明，$\boldsymbol{\phi}$是$\mathbf{p}$的参数附近两个开集之间的微分同胚；细节从略。于是@lem:surf-normal-reparametrization表明，$\mathbf{p}$处的两个法向量互为倍数。因此两个片在$\mathbf{p}$处给出相同的切平面，以及相同的单位法向量对$\pm \mathbf{n}$。

::: check chk:surf-reparametrization
1. 设$\mathbf{r}$是单位圆盘上的图形片$(x, y, x^2 + y^2)$，并设$\tilde{\mathbf{r}}(r, \theta) = \mathbf{r}(r\cos\theta, r\sin\theta)$定义在$[0, 1] \times [0, 2\pi]$上。计算$\tilde{\mathbf{r}}_r \times \tilde{\mathbf{r}}_\theta$，并用@lem:surf-normal-reparametrization验证$\det D\boldsymbol{\phi} = r$。
2. $\tilde{\mathbf{r}}$诱导的是抛物面的向上定向还是向下定向？
:::
