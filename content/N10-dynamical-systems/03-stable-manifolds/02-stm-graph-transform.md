---
title: 图变换
---

阿达马通过将曲面向前推找到了不稳定流形[@hadamard1901]。从一个看起来像$E^u$的任意曲面开始，即在$E^u$上的一个斜率很小的函数图像，并反复应用$f$。这些图像沿不稳定方向拉伸，沿稳定方向变平，并且收敛到不稳定流形（@fig:stm-graph-transform）。本节把这一图像变成一个压缩。

## 基本设定

如同@sec:hgr-theorem中一样，我们先在整个$\mathbb{R}^n$上讨论。设$A$是双曲线性映射，具有分解$\mathbb{R}^n = E^s \oplus E^u$，设$A_s$和$A_u$分别是它在$E^s$和$E^u$上的限制，并固定一个适配范数，该范数满足@thm:hgr-adapted-norm中常数$\lambda < 1$，使得
$$ \lVert A_s v \rVert \le \lambda \lVert v \rVert , \qquad \lVert A_u v \rVert \ge \lambda^{-1} \lVert v \rVert , \qquad \lVert x \rVert = \max\big( \lVert x_s \rVert, \lVert x_u \rVert \big) . $$
设$F \colon \mathbb{R}^n \to \mathbb{R}^n$有界，满足$F(0) = 0$，Lipschitz 常数为$\delta$，且$f = A + F$。我们假设
$$ \delta < \tfrac12 (1 - \lambda) \qquad \text{and} \qquad \delta \lVert A^{-1} \rVert < 1 . $$ {#eq:stm-small}
由@lem:hgr-perturbation-homeomorphism，第二个条件使$f$成为$\mathbb{R}^n$的同胚。由@prop:hgr-cutoff，在$0$处的双曲不动点附近，一个$C^1$映射在$0$附近与这样的$f$一致，其中的$\delta > 0$可以任意给定。记$f$在$E^s$和$E^u$中的部分为$f_s$和$f_u$。

## 圆锥体

::: definition def:stm-cone (圆锥体)
对$\gamma > 0$，宽度为$\gamma$的*不稳定锥*和*稳定锥*是
$$ C^u_\gamma = \{ v : \lVert v_s \rVert \le \gamma \lVert v_u \rVert \} , \qquad C^s_\gamma = \{ v : \lVert v_u \rVert \le \gamma \lVert v_s \rVert \} , $$
以及$C^u = C^u_1$、$C^s = C^s_1$。若$x - y \in C$蕴含$f(x) - f(y) \in C$，则称锥$C$是$f$的**不变锥**。
:::

锥$C^u$是那些在不稳定方向上的分量不短于稳定方向上的分量的向量组成的集合。它不是凸集，但包含$E^u$，并且在$v \mapsto -v$下对称。它的补集是满足$\lVert v_u \rVert < \lVert v_s \rVert$的向量组成的集合，这些向量位于$C^s$中。线性映射$A$缩短向量的稳定部分、拉长其不稳定部分，所以它把$C^u$映到更窄的锥$C^u_{\lambda^2}$中。下一条命题说明，小扰动会保留大部分这种性质。

::: proposition prop:stm-cone-invariant (不变锥)
假设@eq:stm-small，令$\mu = \lambda^{-1} - \delta$，于是有$\mu > 1$和$\lambda + \delta < 1$。令$x, y \in \mathbb{R}^n$、$v = x - y$和$w = f(x) - f(y)$。

1. 如果$v \in C^u$，那么$w \in C^u$和$\lVert w_u \rVert \ge \mu \lVert v_u \rVert$。
2. 如果$w \in C^s$，那么$v \in C^s$和$\lVert w_s \rVert \le (\lambda + \delta) \lVert v_s \rVert$。
:::

::: proof
设 $v \in C^u$，所以 $\lVert v \rVert = \lVert v_u \rVert$。由于 $w = Av + F(x) - F(y)$ 和 $\lVert F(x) - F(y) \rVert \le \delta \lVert v \rVert$，
$$ \lVert w_s \rVert \le \lambda \lVert v_s \rVert + \delta \lVert v_u \rVert \le (\lambda + \delta) \lVert v_u \rVert , \qquad \lVert w_u \rVert \ge \lambda^{-1} \lVert v_u \rVert - \delta \lVert v_u \rVert = \mu \lVert v_u \rVert . $$ {#eq:stm-cone-bounds}
现在 $2\delta < 1 - \lambda \le (1 - \lambda)(1 + \lambda)/\lambda = \lambda^{-1} - \lambda$，所以 $\lambda + \delta < \mu$。因此 $\lVert w_s \rVert < \lVert w_u \rVert$除非 $v_u = 0$，否则 $v = 0$且 $w = 0$。在两种情况下都成立 $w \in C^u$。另外 $\mu > 1$，因为 $\delta < \frac12(1 - \lambda) < \lambda^{-1} - 1$，并且 $\lambda + \delta < 1$。

第二部分中，假设$v \notin C^s$，即$\lVert v_u \rVert > \lVert v_s \rVert$。则有$v \in C^u$和$v_u \ne 0$，所以@eq:stm-cone-bounds给出$\lVert w_s \rVert \le (\lambda + \delta) \lVert v_u \rVert < \mu \lVert v_u \rVert \le \lVert w_u \rVert$，且$w \notin C^s$。因此$w \in C^s$迫使$v \in C^s$。然后有$\lVert v \rVert = \lVert v_s \rVert$和$\lVert w_s \rVert \le \lambda \lVert v_s \rVert + \delta \lVert v_s \rVert$。
:::

第一部分说明$C^u$是一个不变锥，其中的差异会以因子$\mu$增长。第二部分说明，若差异的像落在$C^s$中，则会以因子$\lambda + \delta$缩小，因此逆向推演时会以因子@fig:stm-cones增长。

::: figure fig:stm-cones {fig=n10-stm-cones panels=2 width=1.0}
$A = \operatorname{diag}(\frac12, 2)$的锥，其中$E^s$水平，$E^u$竖直，取最大范数。(a) 不稳定锥$C^u$（浅色）以及在十二个矩阵$A + E$作用下的像，这些矩阵满足$\lVert E \rVert \le 0.2$（深色，边缘用细线画出），这些像都落在锥$C^u_{0.39}$（虚线）内。(b) 稳定锥$C^s$以及在这些矩阵的逆作用下的像，这些像都落在$C^s_{0.45}$（虚线）内。
:::

## 图变换

设$\Sigma$是满足$\sigma(0) = 0$和$\lVert \sigma(a) - \sigma(b) \rVert \le \lVert a - b \rVert$的所有有界映射$\sigma \colon E^u \to E^s$的集合，并对所有$a, b$，用$d(\sigma, \tau) = \sup_a \lVert \sigma(a) - \tau(a) \rVert$作为距离。$\Sigma$中映射的一致极限仍属于$\Sigma$，所以$\Sigma$是有界连续映射的巴拿赫空间（@thm:nsp-ck-banach）的闭子集，因而是完备的。$\sigma$的图像是集合$\{ a + \sigma(a) : a \in E^u \}$。它的两个点之差是$(a - b) + (\sigma(a) - \sigma(b))$，该差属于$C^u$。

::: lemma lem:stm-graph-image (图像的像)
假设@eq:stm-small，并设$\sigma \in \Sigma$。映射$g(a) = f_u(a + \sigma(a))$是$E^u$到$\lVert g(a) - g(b) \rVert \ge \mu \lVert a - b \rVert$的双射，并且$f$把$\sigma$的图像映到下列函数的图像上：
$$ \Gamma \sigma = f_s \circ (I + \sigma) \circ g^{-1} , $$ {#eq:stm-graph-transform}
又位于$\Sigma$中。
:::

::: proof
点$a + \sigma(a)$和$b + \sigma(b)$之差是$C^u$中的一个向量，其不稳定部分是$a - b$，所以由@prop:stm-cone-invariant的第 1 部分得$\lVert g(a) - g(b) \rVert \ge \mu \lVert a - b \rVert$，并且$g$是单射。要对给定的$c \in E^u$解$g(a) = c$，把它写成$a = A_u^{-1} \big( c - F_u(a + \sigma(a)) \big)$。右边在$a$中是压缩映射，压缩常数为$\lambda \delta < 1$，所以由@thm:cmap-banach有解，因此$g$是满射。$f(\text{graph } \sigma)$中的一个点是$f(a + \sigma(a)) = g(a) + f_s(a + \sigma(a))$，取$c = g(a)$时它就是$c + \Gamma\sigma(c)$，并且$f(\text{graph } \sigma)$是$\Gamma\sigma$的图像。

该图像上两点之差是$C^u$中的向量（由@prop:stm-cone-invariant的第 1 部分），所以$\Gamma\sigma$的利普希茨常数为$1$。由于$f(0) = 0$，我们有$g(0) = 0$和$\Gamma\sigma(0) = f_s(0) = 0$。最后，由$\lVert \Gamma\sigma(c) \rVert \le \lambda \sup \lVert \sigma \rVert + \sup \lVert F \rVert$得$\Gamma\sigma$有界。
:::

::: definition def:stm-graph-transform (图形变换)
把$\sigma$映为如下映射的@eq:stm-graph-transform中的映射$\Gamma \colon \Sigma \to \Sigma$称为$f$的**图变换**：该映射的图像是$\sigma$的图像在$f$下的像。
:::

## 不稳定流形

::: theorem thm:stm-unstable-manifold (不稳定流形定理)
设$p$是微分同胚$f$的$C^1$双曲不动点，设$A = Df(p)$，并取$A$的适配范数。存在$r > 0$、$\mu > 1$以及一个满足$\sigma(0) = 0$、Lipschitz 常数为$1$的映射$\sigma \colon \{ a \in E^u : \lVert a \rVert \le r \} \to E^s$，使得对于球$B_r = \{ x : \lVert x - p \rVert \le r \}$，
$$ W^u_{B_r}(p) = \{ p + a + \sigma(a) : \lVert a \rVert \le r \} , $$ {#eq:stm-local-graph}
且对每一个$x \in W^u_{B_r}(p)$和$k \ge 0$都有$\lVert f^{-k}(x) - p \rVert \le \mu^{-k} \lVert x - p \rVert$。局部稳定集$W^s_{B_r}(p)$同样是从$E^s$中半径为$r$的球到$E^u$的映射的图像；在该图像上$\lVert f^k(x) - p \rVert \le \mu^{-k} \lVert x - p \rVert$成立。
:::

我们首先证明$f = A + F$的全局版本。

::: proposition prop:stm-global-graph (全局图像)
假设@eq:stm-small。图变换是$\Sigma$上以$\lambda + 2\delta < 1$为常数的压缩。其不动点$\sigma^*$的图像为$W$，且满足$f(W) = W$。$W$是使逆轨道$(f^{-k}(x))_{k \ge 0}$有界的点$x$的集合。对于$x \in W$，$\lVert f^{-k}(x) \rVert \le \mu^{-k} \lVert x \rVert$。
:::

::: proof
设$\sigma, \tau \in \Sigma$满足$d(\sigma, \tau) = d$，并设$c \in E^u$。对$\sigma$上的映射$g$，设$a = g^{-1}(c)$，于是$x = a + \sigma(a)$满足$f(x) = c + \Gamma\sigma(c)$。设$z = a + \tau(a)$是$\tau$的图像上与$a$标号相同的点，并记$f(z) = c' + \Gamma\tau(c')$。差$x - z = \sigma(a) - \tau(a)$属于$E^s$，其范数至多为$d$，故
$$ \lVert c - c' \rVert = \lVert F_u(x) - F_u(z) \rVert \le \delta d , \qquad \lVert \Gamma\sigma(c) - \Gamma\tau(c') \rVert = \lVert f_s(x) - f_s(z) \rVert \le (\lambda + \delta) d . $$
由于$\Gamma\tau$的利普希茨常数为$1$，
$$ \lVert \Gamma\sigma(c) - \Gamma\tau(c) \rVert \le \lVert \Gamma\sigma(c) - \Gamma\tau(c') \rVert + \lVert \Gamma\tau(c') - \Gamma\tau(c) \rVert \le (\lambda + 2\delta) \, d . $$
由@eq:stm-small、$\lambda + 2\delta < 1$及@thm:cmap-banach，得到不动点$\sigma^*$。由@lem:stm-graph-image，其图像$W$满足$f(W) = W$，并且$0 \in W$，因为$\sigma^*(0) = 0$。

设$x \in W$。由于$f$是单射且$f(W) = W$，逆轨道$x_k = f^{-k}(x)$保持在$W$中。$W$中的点$x_{k+1}$与$0$相差一个属于$C^u$的向量，因此由@prop:stm-cone-invariant的第 1 部分，$\lVert (x_k)_u \rVert \ge \mu \lVert (x_{k+1})_u \rVert$。在$W$上，范数就是不稳定部分的范数，因为$\lVert \sigma^*(a) \rVert \le \lVert a \rVert$，所以$\lVert x_k \rVert \le \mu^{-k} \lVert x \rVert$。

设$x \notin W$，设$y = x_u + \sigma^*(x_u) \in W$，并设$x_k = f^{-k}(x)$、$y_k = f^{-k}(y)$。差$x - y$是$E^s$中的非零向量，因此属于$C^s$。由@prop:stm-cone-invariant的第 2 部分及对$k$的归纳法，每个$x_k - y_k$都属于$C^s$，并且$\lVert (x_k - y_k)_s \rVert \ge (\lambda + \delta)^{-k} \lVert x - y \rVert$，而该集合无界。由于$y_k \to 0$，$x$的逆轨道无界。
:::

::: proof (@thm:stm-unstable-manifold的)
把$p$移到$0$，并记$f(x) = Ax + F(x)$。选取满足@eq:stm-small的$\delta$。由@prop:hgr-cutoff，存在$\rho > 0$以及 Lipschitz 常数为$\delta$的有界$\tilde F$，它在半径为$\rho$的球上与$F$相同。设$\tilde f = A + \tilde F$，设$\sigma^*$、$W$由@prop:stm-global-graph对$\tilde f$给出，并选取$r > 0$，使得$B_r$位于该球内，且在$f$的定义域内。设$\sigma$为$\sigma^*$在$E^u$中半径为$r$的球上的限制。

若$x \in W \cap B_r$，则$\lVert \tilde f^{-k}(x) \rVert \le \mu^{-k} \lVert x \rVert \le r$，因此$x$在$\tilde f$下的逆轨道保持在$B_r$中，其中$\tilde f = f$。它也是$f$下的逆轨道，故$x \in W^u_{B_r}(0)$。反之，$f$的保持于$B_r$中的逆轨道也是$\tilde f$的逆轨道，因为$\tilde f = f$在$B_r$上成立且$\tilde f$是单射。它有界，所以$x \in W$。因此$W^u_{B_r}(0) = W \cap B_r$。$W$中的点$a + \sigma^*(a)$的范数为$\lVert a \rVert$，所以$W \cap B_r$是$\sigma$的图像，且满足@eq:stm-local-graph。

对稳定集，把这一结论用于$f^{-1}$。其导数$A^{-1}$是双曲的，不稳定子空间为$E^s$，稳定子空间为$E^u$；同一个适配范数对它同样适用，且$\lambda$相同。
:::

该证明是构造性的：从$\sigma_0 = 0$开始，其图像为$E^u$，并应用$\Gamma$。经过$k$步后，图像到$W$的距离不超过$(\lambda + 2\delta)^k \sup \lVert \sigma_1 \rVert$。实际计算时，不必在$E^u$的全部上计算$\Gamma\sigma$，而是把一小段$E^u$向前推，见@alg:stm-unstable。

::: figure fig:stm-graph-transform {fig=n10-stm-graph-transform width=0.62}
$f^{-1}(x, y) = (2x, \, \frac12 y + \frac72 x^2)$的图变换。它在$0$处的不稳定流形是@prop:stm-parabola中的抛物线$y = x^2$。图像$y = -x/2$及其在图变换下的像由浅到深依次为满足$\sigma_{k+1}(x) = \frac12 \sigma_k(x/2) + \frac78 x^2$的$y = \sigma_k(x)$。箭头把一个图像上的点与其像相连。
:::

::: check chk:stm-graph-transform
1. 对$A = \operatorname{diag}(\frac12, 2)$和$F = 0$，求$\sigma(a) = ma$在$|m| \le 1$中的图变换及其迭代。
2. 在@prop:stm-cone-invariant中，为何$\lVert v \rVert = \lVert v_u \rVert$适用于$v \in C^u$？
3. 对于@fig:stm-graph-transform的映射，求$\sigma_0(x) = -x/2$的$\sigma_1$和$\sigma_2$，并证明$\sigma_k(x) \to x^2$。
:::
