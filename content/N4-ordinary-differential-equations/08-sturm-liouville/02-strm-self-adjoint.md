---
title: 自伴形式
---

由@thm:spectral-real可知，实对称矩阵有实特征值和正交的特征向量。满足条件@eq:strm-conditions的算子$L y = -(p y')' + q y$在含有权$w$的内积意义下同样是对称的。本节证明：它的特征值是实数，不同特征值对应的特征函数正交，且每个特征值只有一个特征函数（差一个常数因子）。

## 加权内积

::: definition def:strm-weighted (加权内积)
设$w$在$[a, b]$上连续，且$w > 0$。两个在$[a, b]$上连续的函数$f$和$g$的**加权内积**为
$$ \langle f, g \rangle_w = \int_a^b f(t) \, \overline{g(t)} \, w(t) \, dt , $$ {#eq:strm-weighted}
具有范数 $\| f \|_w = \langle f, f \rangle_w^{1/2}$。
:::

::: lean def:strm-weighted
:::

按A2中的意义，它是一个内积：它关于$f$是线性的，满足$\langle g, f \rangle_w = \overline{\langle f, g \rangle_w}$，并且对连续的$f \ne 0$有$\langle f, f \rangle_w = \int |f|^2 w \, dt > 0$，因为被积函数连续，处处非负，且在某点为正。由于$w$介于两个正常数$m_w$和$M_w$之间，
$$ m_w \int_a^b |f|^2 \, dt \le \| f \|_w^2 \le M_w \int_a^b |f|^2 \, dt , $$
所以，加权范数与积分的普通范数是可比较的。对于弦，$\| y \|_w^2 = \int y^2 \rho / T \, dt$衡量某模式的动能。这里允许复数值，因为第一个证明需要它们。所有系数都是实数，因此解的实部和虚部也是解，从下一节开始，我们仅考虑实函数。

## 拉格朗日恒等式

::: proposition prop:strm-lagrange (拉格朗日恒等式)
设$y$和$z$在$[a, b]$上属于类$C^2$，且$L y = -(p y')' + q y$具有实数$p$和$q$。则
$$ z \, L y - y \, L z = -\big( p \, (y' z - y z') \big)' , $$ {#eq:strm-lagrange}
$$ \int_a^b \big( z \, L y - y \, L z \big) \, dt = \Big[ p \, (y z' - y' z) \Big]_a^b . $$ {#eq:strm-green}
如果$y$和$z$都满足条件@eq:strm-conditions，则@eq:strm-green的右端为$0$。
:::

::: proof
乘积法则得 $\big( p (y' z - y z') \big)' = (p y')' z + p y' z' - p y' z' - y (p z')' = (p y')' z - y (p z')'$。式$z L y - y L z$中含$q$的项相消，得$z L y - y L z = -(p y')' z + y (p z')'$，即@eq:strm-lagrange。对$[a, b]$积分得@eq:strm-green。

在端点$a$，向量$\big( y(a), p(a) y'(a) \big)$和$\big( z(a), p(a) z'(a) \big)$都垂直于非零向量$(\cos\alpha, -\sin\alpha)$。所以它们在平面内位于同一条过$0$的直线上，行列式$y(a) \, p(a) z'(a) - p(a) y'(a) \, z(a)$为$0$。在$b$处同样成立。
:::

::: lean prop:strm-lagrange
:::

恒等式@eq:strm-lagrange是算子$L$的**拉格朗日恒等式**。函数$p (y' z - y z')$等于$p$乘以$z$和$y$的朗斯基行列式。第7章中遇到过同一恒等式@eq:bvp-lagrange，那里对应的是算子$(P y')' + Q y$。本命题的最后一句说，对于积分的普通内积，$L$是对称的：
$$ \int_a^b (L y) \, z \, dt = \int_a^b y \, (L z) \, dt $$
对所有满足条件的 $y$ 和 $C^2$ 类 $z$ 成立。对于复的 $z$，我们将其应用于 $\bar z$，它也满足条件，因为角度是实数。

## 实特征值与正交特征函数

::: theorem thm:strm-real-orthogonal (特征值是实数，特征函数是正交的。) {lean="none: this library has the orthogonality of the eigenfunctions, but not that every eigenvalue is real"}
在正则斯蒂尔姆-刘维尔问题中，每个特征值都是实数。如果$y$和$z$是分别对应特征值$\lambda \ne \mu$的特征函数，则$\langle y, z \rangle_w = 0$。
:::

::: proof
设$L y = \lambda w y$，其中$y \ne 0$。函数$\bar y$满足条件，并满足$L \bar y = \bar\lambda w \bar y$，因为$p$、$q$和$w$是实数。由@prop:strm-lagrange，取$z = \bar y$，得
$$ 0 = \int_a^b \big( \bar y \, L y - y \, L \bar y \big) \, dt = (\lambda - \bar\lambda) \int_a^b |y|^2 w \, dt . $$
这个积分是正数，所以 $\lambda = \bar\lambda$。

现在设$L y = \lambda w y$和$L z = \mu w z$，其中实数$\lambda \ne \mu$。我们可以取$y$和$z$为实函数，因为特征函数的实部或虚部仍是实特征函数。于是@eq:strm-green给出$0 = \int (z L y - y L z) \, dt = (\lambda - \mu) \int y z w \, dt$，所以$\langle y, z \rangle_w = 0$。
:::

权重出现在正交性中。对于@ex:strm-euler，定理说
$$ \int_0^1 \sin\Big( \frac{k\pi \ln(1 + t)}{\ln 2} \Big) \sin\Big( \frac{j\pi \ln(1 + t)}{\ln 2} \Big) \frac{dt}{1 + t} = 0 \qquad (j \ne k) , $$
因为$y_j y_k w = \sin(\cdot) \sin(\cdot) / (1 + t)$。代入$s = \ln(1 + t) / \ln 2$可得$\ln 2 \int_0^1 \sin k\pi s \, \sin j\pi s \, ds = 0$，其为@eq:bvp-sine-orthogonal。没有权重时积分不$0$：当$j = 1$和$k = 2$时，普通积分$\int_0^1 y_1 y_2 \, dt$约为$-0.18$。

## 简单特征值

::: proposition prop:strm-simple (特征值是单重的)
对于一个正规的斯蒂尔-刘维尔问题，某一特征值 $\lambda$ 的特征函数是同一实特征函数 $y$ 的倍数 $c \, y$、$c \ne 0$。特征函数在任何点都不同时为零及其导数。
:::

::: proof
设$y$和$z$是$\lambda$的特征函数。两者都满足一个二阶线性方程，并且在$a$处满足边界条件。如同@prop:strm-lagrange的证明一样，它们的韦朗斯行列式在$a$处为零，因此由@prop:lvar-wronskian-zero可知二者线性相关。特征函数或其虚部的实部不是$0$，且是一个实特征函数$y$，所以每一个特征函数都是$c y$。若$y(t_0) = y'(t_0) = 0$在某点成立，则由初值问题的唯一性可知$y = 0$，这对于特征函数而言是错误的。
:::

证明仅使用一端条件。对于周期性条件$y(a) = y(b)$、$p(a) y'(a) = p(b) y'(b)$，由于两端相连，该证明失效。这些条件也使$L$对称，因为@eq:strm-green的边界项在此时变为$p(b) W(b) - p(a) W(a) = 0$当$p(a) = p(b)$成立。因此@thm:strm-real-orthogonal对它们成立，但特征值未必简单：由@prop:bvp-dirichlet-eigen可知，$-y'' = \lambda y$在$[0, 2\pi]$上的周期性问题具有特征函数$\cos nt$和$\sin nt$对应于$\lambda = n^2$。@exr:strm-periodic要求详细说明。

归一化特征函数是 $\varphi_k = y_k / \| y_k \|_w$。它们构成 $\langle \cdot , \cdot \rangle_w$ 的一组正交归一基，且为实数，符号可定。仍有两个问题：特征值是否存在，以及有多少个？并且，任意函数能否在 $\varphi_k$ 中展开，如同有限空间中的向量在一组正交归一的特征向量基中展开？@sec:strm-pruefer 和 @sec:strm-oscillation 用普鲁弗角回答了第一个问题，@sec:strm-expansion 用格林函数回答了第二个问题。

::: check chk:strm-self-adjoint
1. 证明 $\langle 1, t \rangle_w = 0$ 在 $[-1, 1]$ 对于 $w = 1 + t^2$。
2. 计算 $L y = -(t^2 y')'$ 对于 $y = t$，并检验 @eq:strm-lagrange 对于 $y = t$ 和 $z = 1$。
3. 一个常规问题能否对同一个特征值拥有特征函数$\sin t$和$\cos t$？
:::
