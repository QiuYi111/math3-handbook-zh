---
title: 斯特拉托诺维奇积分
---

第2.1节发现，$\int B \, dB$的中点和趋于$B_t^2/2$，即普通微积分中的值。斯特拉托诺维奇积分对所有半鞅都采用这种选择。它不是鞅，但满足普通的链式法则，并且是沿光滑逼近路径的普通积分的极限。

::: definition def:itoi-stratonovich (斯特拉托诺维奇积分)
设$X$和$Y$为连续半鞅。$X$关于$Y$的**斯特拉托诺维奇积分**是
$$ \int_0^t X_s \circ dY_s = \int_0^t X_s \, dY_s + \frac12 \langle X, Y \rangle_t , $$ {#eq:itoi-stratonovich}
其中$\langle X, Y \rangle$是鞅部分的协变差（@thm:qvs-semimartingale-bracket）。在微分形式下，$X \circ dY = X \, dY + \frac12 \, d\langle X, Y \rangle$。
:::

::: proposition prop:itoi-stratonovich-sums (梯形和)
设$X$和$Y$为连续半鞅。对$[0, t]$的划分，当网宽趋于$0$时，
$$ \sum_{k=0}^{n-1} \frac{X_{t_k} + X_{t_{k+1}}}{2} (Y_{t_{k+1}} - Y_{t_k}) \to \int_0^t X_s \circ dY_s \quad \text{in probability}. $$
:::

::: proof
每一项为$X_{t_k} (Y_{t_{k+1}} - Y_{t_k}) + \frac12 (X_{t_{k+1}} - X_{t_k})(Y_{t_{k+1}} - Y_{t_k})$。由@prop:itoi-riemann，第一部分之和趋于$\int_0^t X \, dY$；由@thm:qvs-semimartingale-bracket，第二部分之和趋于$\frac12 \langle X, Y \rangle_t$。
:::

对于$X = Y = B$，梯形和会相消：$\frac12 (B_{t_k} + B_{t_{k+1}})(B_{t_{k+1}} - B_{t_k}) = \frac12 (B_{t_{k+1}}^2 - B_{t_k}^2)$。因此每一个梯形和都等于$B_t^2/2$，且
$$ \int_0^t B_s \circ dB_s = \frac{B_t^2}{2} , $$ {#eq:itoi-stratonovich-bb}
这与第2.1节的中点和一致，也与@exr:itoi-strat-bb一致。若$X$或$Y$具有有限变差，则$\langle X, Y \rangle = 0$，两个积分相等。所以，只有当两个过程都有鞅部分时，伊藤积分和斯特拉托诺维奇积分才会不同。

梯形和是第2.1节左和与右和$(L_n + R_n)/2$的平均。在@ex:itoi-three-sums的路径上，对每个$n$它都等于$B_1^2/2 = 0.0014$，而中点和在$n = 10$、$100$和$1000$时分别是$-0.0719$、$-0.0779$和$0.0216$。两种和都趋于$B_1^2/2$，但中点和带有第2.1节分解中三部分的随机误差，梯形和则没有。对一般的$X$，梯形和不精确，@prop:itoi-stratonovich-sums只给出它们的极限。

两个积分满足不同的需要。有界过程对$B$的伊藤积分是鞅，其二阶矩由等距性质给出；斯特拉托诺维奇积分不具备这两个性质，因为$\mathbb{E} \int_0^t B \circ dB = t/2$。作为交换，第3章表明斯特拉托诺维奇积分满足链式法则$f(Y_t) = f(Y_0) + \int_0^t f'(Y_s) \circ dY_s$，无需二阶项，下一定理表明它正是$B$的光滑逼近所给出的结果。

设$B^n$是在二进点$k 2^{-n}$处插值$B$的多边形。它具有有限变差，因此对于连续的$f$，积分$\int_0^t f(B^n_s) \, dB^n_s$是通常意义下的积分，且对$f = F'$它等于$F(B^n_t) - F(0)$。当$n \to \infty$时，它趋于$F(B_t) - F(0)$；当$f \in C^2$时，由第3章的链式法则可知它是$\int_0^t f(B_s) \circ dB_s$。对$f(x) = x$，它是@eq:itoi-stratonovich-bb，因为$(B^n_t)^2/2 \to B_t^2/2$。微分方程的情形同理。

::: theorem thm:itoi-wong-zakai (Wong-Zakai 定理的陈述)
设$b$和$\sigma$是$\mathbb{R}$上有连续有界导数的函数，导数阶数分别为$1$和$2$，且$\sigma$有界。设$x^n$是常微分方程$\frac{d}{dt} x^n_t = b(x^n_t) + \sigma(x^n_t) \frac{d}{dt} B^n_t$在$x^n_0 = x$下的解。则对每个$T$，有$\sup_{t \le T} |x^n_t - X_t| \to 0$依概率成立，其中$X$是斯特拉托诺维奇方程的解。
$$ X_t = x + \int_0^t b(X_s) \, ds + \int_0^t \sigma(X_s) \circ dB_s . $$ {#eq:itoi-wong-zakai}
源是[@wongzakai1965]；此处给出的形式见于[@ikedawatanabe1989, 第六章, 第七节]。
:::

兰兰和扎卡伊于1965年证明了这一结果，即** Wong-Zakai 定理**。本章不进行证明：关于@eq:itoi-wong-zakai的解及其存在性将在第5章介绍。以Itô形式表示的$\sigma(X) \circ dB = \sigma(X) \, dB + \frac12 \sigma'(X) \sigma(X) \, dt$，根据第3章可知$\langle \sigma(X), B \rangle = \int \sigma'(X) \sigma(X) \, ds$。因此，对于具有光滑噪声的模型，若在Itô意义下求解，则需要漂移修正项$\frac12 \sigma \sigma'$。对于$\sigma(x) = x$和$b = 0$，该定理不适用，因为$\sigma$无界，但其解是显式的，并显示出相同的现象。解$x^n_t = x e^{B^n_t}$趋近于Stratonovich解$x e^{B_t}$，而非趋近于Itô方程$dX = X \, dB$（@fig:itoi-wong-zakai）的解$x e^{B_t - t/2}$。

::: figure fig:itoi-wong-zakai {fig=p6-itoi-wong-zakai width=0.95}
(a) $[0, 1]$上的布朗路径及其在相等步长$4$和$16$处的多边形$B^n$。(b) $\frac{d}{dt} x = x \frac{d}{dt} B^n$从$1$出发的解$e^{B^n_t}$、它们的极限$e^{B_t}$，以及伊藤解$e^{B_t - t/2}$（虚线）。
:::

::: check chk:itoi-stratonovich
1. 计算 $\int_0^t s \circ dB_s - \int_0^t s \, dB_s$。
2. 在一条满足$B_1 = 2$的路径上，求$\int_0^1 B \circ dB$和$\int_0^1 B \, dB$。
:::
