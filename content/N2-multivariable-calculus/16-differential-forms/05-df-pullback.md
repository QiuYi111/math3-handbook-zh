---
title: 拉回
---

变量代换法则为 $\int_{\varphi(a)}^{\varphi(b)} f(y) \, dy = \int_a^b f(\varphi(x)) \, \varphi'(x) \, dx$。我们用 $\varphi(x)$替代 $y$，并用 $\varphi'(x) \, dx$替代 $dy$。拉回对多变量形式也做同样的操作。

## 定义

设$U \subseteq \mathbb{R}^m$和$V \subseteq \mathbb{R}^n$是开集，$U$上的坐标为$x_1, \dots, x_m$，$V$上的坐标为$y_1, \dots, y_n$。设$\boldsymbol{\varphi} = (\varphi_1, \dots, \varphi_n) \colon U \to V$是光滑映射。

::: definition def:pullback-form (形式的拉回)
在$V$上的$k$-形式$\omega = \sum_I a_I \, dy_I$经$\boldsymbol{\varphi}$的**拉回**，是$U$上的$k$-形式
$$ \boldsymbol{\varphi}^{*} \omega = \sum_I (a_I \circ \boldsymbol{\varphi}) \; d\varphi_{i_1} \wedge \dots \wedge d\varphi_{i_k} , \qquad d\varphi_i = \sum_{j=1}^{m} \frac{\partial \varphi_i}{\partial x_j} \, dx_j . $$ {#eq:df-pullback}
对于定义在$V$上的函数$f$，有$\boldsymbol{\varphi}^{*} f = f \circ \boldsymbol{\varphi}$。
:::

::: lean def:pullback-form
:::

所以，我们把$\mathbf{y} = \boldsymbol{\varphi}(\mathbf{x})$代入系数，并把$dy_i$替换为$d\varphi_i$。$d\varphi_i$在向量$\mathbf{v}$上的取值是$D\boldsymbol{\varphi}(\mathbf{x}) \, \mathbf{v}$的第$i$个坐标。结合@prop:df-wedge-rules的第3部分，这说明了拉回的含义：
$$ (\boldsymbol{\varphi}^{*} \omega)(\mathbf{x})(\mathbf{v}_1, \dots, \mathbf{v}_k) = \omega(\boldsymbol{\varphi}(\mathbf{x}))\big( D\boldsymbol{\varphi}(\mathbf{x}) \, \mathbf{v}_1, \dots, D\boldsymbol{\varphi}(\mathbf{x}) \, \mathbf{v}_k \big) . $$ {#eq:df-pullback-value}
拉回要测量$\mathbf{x}$处的向量：它先用导数把向量推向前方，再用$\omega$（@fig:df-pullback）测量它们的像。由@eq:df-pullback得$\boldsymbol{\varphi}^{*}(\alpha \wedge \beta) = \boldsymbol{\varphi}^{*} \alpha \wedge \boldsymbol{\varphi}^{*} \beta$。由@eq:df-pullback-value和链式法则$D(\boldsymbol{\psi} \circ \boldsymbol{\varphi}) = D\boldsymbol{\psi} \, D\boldsymbol{\varphi}$（@thm:chain-rule-rn）得$(\boldsymbol{\psi} \circ \boldsymbol{\varphi})^{*} \omega = \boldsymbol{\varphi}^{*}(\boldsymbol{\psi}^{*} \omega)$。

::: figure fig:df-pullback {fig=n2-pullback width=0.95}
极坐标映射 $\mathbf{P}(r, \theta) = (r \cos\theta, r \sin\theta)$。（a）定义域，点 $(r, \theta) = (1.5, 0.6)$ 处的向量 $\mathbf{e}_1$、$\mathbf{e}_2$ 以及网格的一个小单元。（b）像：该单元变为环的一段，$D\mathbf{P}$ 将 $\mathbf{e}_1$ 和 $\mathbf{e}_2$ 映射到 $(\cos\theta, \sin\theta)$ 和 $r(-\sin\theta, \cos\theta)$。它们构成的平行四边形面积为 $r = 1.5$，因此 $\mathbf{P}^{*}(dx \wedge dy) = r \, dr \wedge d\theta$。
:::

::: example ex:df-polar-pullback (极坐标)
对于由@def:polar-map定义的极坐标映射$\mathbf{P}$，有$x = r \cos\theta$、$y = r \sin\theta$，
$$ \mathbf{P}^{*} dx = \cos\theta \, dr - r \sin\theta \, d\theta , \qquad \mathbf{P}^{*} dy = \sin\theta \, dr + r \cos\theta \, d\theta . $$
它们的楔积是$r \cos^2\theta \, dr \wedge d\theta - r \sin^2\theta \, d\theta \wedge dr = r \, dr \wedge d\theta$。因子$r$正是极坐标积分（@thm:polar-integral）中的因子。
:::

## 拉回与 d

::: theorem thm:pullback-commutes-d (拉回与 d 可交换)
设$\boldsymbol{\varphi} \colon U \to V$属于类$C^2$，$\omega$是$V$上的$k$-形式，属于类$C^1$。则$\boldsymbol{\varphi}^{*}(d\omega) = d(\boldsymbol{\varphi}^{*} \omega)$。
:::

::: proof
对于定义在$V$上的函数$f$，链式法则给出
$$ \boldsymbol{\varphi}^{*}(df) = \sum_{i=1}^{n} \Big( \frac{\partial f}{\partial y_i} \circ \boldsymbol{\varphi} \Big) \sum_{j=1}^{m} \frac{\partial \varphi_i}{\partial x_j} \, dx_j = \sum_{j=1}^{m} \frac{\partial (f \circ \boldsymbol{\varphi})}{\partial x_j} \, dx_j = d(f \circ \boldsymbol{\varphi}) . $$
现在设$\omega = a \, dy_I$。则$\boldsymbol{\varphi}^{*} \omega = (a \circ \boldsymbol{\varphi}) \, d\varphi_{i_1} \wedge \dots \wedge d\varphi_{i_k}$。每个$d\varphi_i$都是恰当的，所以由@thm:d-squared-zero得$d(d\varphi_i) = 0$，由乘积法则@eq:df-d-product得$d(d\varphi_{i_1} \wedge \dots \wedge d\varphi_{i_k}) = 0$。再应用乘积法则，并结合函数的情形，
$$ d(\boldsymbol{\varphi}^{*} \omega) = d(a \circ \boldsymbol{\varphi}) \wedge d\varphi_{i_1} \wedge \dots \wedge d\varphi_{i_k} = \boldsymbol{\varphi}^{*}(da) \wedge \boldsymbol{\varphi}^{*}(dy_I) = \boldsymbol{\varphi}^{*}(da \wedge dy_I) = \boldsymbol{\varphi}^{*}(d\omega) . $$
:::

::: lean thm:pullback-commutes-d
:::

## 变量替换

设$m = n$。$V$上次数为$n$的形式形如$g \, dy_1 \wedge \dots \wedge dy_n$。把@prop:df-wedge-rules的第3部分用于向量$\mathbf{e}_1, \dots, \mathbf{e}_n$，得$d\varphi_1 \wedge \dots \wedge d\varphi_n = \det D\boldsymbol{\varphi} \; dx_1 \wedge \dots \wedge dx_n$，因此
$$ \boldsymbol{\varphi}^{*}\big( g \, dy_1 \wedge \dots \wedge dy_n \big) = (g \circ \boldsymbol{\varphi}) \, \det D\boldsymbol{\varphi} \; dx_1 \wedge \dots \wedge dx_n . $$ {#eq:df-pullback-det}
对于一个紧致的乔丹可测集合$D$，定义度数为$n$的微分形式的积分如下：
$$ \int_D g \, dx_1 \wedge \dots \wedge dx_n = \int_D g , $$ {#eq:df-integral-top}
第10章的积分。因子的顺序$x_1, \dots, x_n$很重要：$\int_D g \, dx_2 \wedge dx_1 \wedge \dots = -\int_D g$。现在设$\boldsymbol{\varphi}$是$U$上的微分同胚，且$\det D\boldsymbol{\varphi} > 0$。那么结合@eq:df-pullback-det，@thm:change-of-variables表明
$$ \int_{\boldsymbol{\varphi}(D)} \omega = \int_D \boldsymbol{\varphi}^{*} \omega $$ {#eq:df-cov-forms}
对每个$\omega$次连续形式$n$成立。若$\det D\boldsymbol{\varphi} < 0$在$U$上成立，右边就会加一个负号。@eq:cov-formula的绝对值换成了其行列式的符号，这个符号表明$\boldsymbol{\varphi}$是否保持定向或反转定向。

在1维情形下，公式@eq:df-cov-forms就是换元法则。曲线$\boldsymbol{\gamma} \colon [a, b] \to U$把1-形式拉回到$\boldsymbol{\gamma}^{*} \omega = \omega(\boldsymbol{\gamma}(t))(\boldsymbol{\gamma}'(t)) \, dt$，因此@eq:df-line-integral表明$\int_{\boldsymbol{\gamma}} \omega = \int_{[a, b]} \boldsymbol{\gamma}^{*} \omega$。法则$(\boldsymbol{\gamma} \circ \varphi)^{*} = \varphi^{*} \boldsymbol{\gamma}^{*}$结合换元法则，给出线积分在参数变换下的不变性（@thm:line-integral-reparametrization）。

::: check chk:df-pullback
1. 设 $\boldsymbol{\varphi}(u, v) = (u^2, uv)$。计算 $\boldsymbol{\varphi}^{*}(x \, dy)$。
2. 设 $\boldsymbol{\varphi}(u, v) = (u + v, u - v)$。计算 $\boldsymbol{\varphi}^{*}(dx \wedge dy)$。$\boldsymbol{\varphi}$是否保持方向？
:::
