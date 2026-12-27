---
title: 韦伊引理
---

$L^2(X)$中的元素$\xi$没有取值，但它与每个$\varphi \in A^1_c(X)$都有配对$\langle \xi, \varphi \rangle$。若$\varphi$是某点附近的鼓包形式，则该配对是$\xi$在该点附近的加权平均。我们证明：对$\xi \in \mathcal{H}(X)$，这些平均值构成一个调和微分，且这个微分就是$\xi$。

::: theorem thm:hodg-weyl (韦伊引理) {lean="none: Mathlib has no lemma of Weyl that a weakly harmonic function is smooth"}
设$X$为一个黎曼面，$U \subseteq X$为开集，且$\xi \in L^2(X)$具有

$$ \langle \xi, df \rangle = 0 \quad \text{and} \quad \langle \xi, \star df \rangle = 0 \qquad \text{for all } f \in C^\infty_c(U) . $$ {#eq:hodg-weak}

则$\xi$是$U$上的调和微分$\omega$。如果$U = X$，那么$\| \omega \| < \infty$，且$\omega = \xi$在$L^2(X)$中。
:::

这是关于微分形式的**韦伊引理**。方程@eq:hodg-weak不需要用到$\xi$的导数就能写出来。由@prop:hodg-orthogonal可知，它们是$d \star \xi = 0$和$d \xi = 0$的弱形式。结论是$\xi$是光滑的。

## 坐标卡中的平均

设$z = x + iy$是$U$上一点处的坐标卡，它把开集$D \subseteq U$映到圆盘$|z| < R$上。我们把$D$中的点写成复数：用$w = u + iv$表示平均的中心，用$dA$表示面积$dx \, dy$。设$\rho \colon \mathbb{C} \to [0, \infty)$光滑且是径向的，即它是$|z|$的函数，并且$\rho(z) = 0$当$|z| \ge 1$时成立，以及$\int \rho \, dA = 1$。$|z|^2$中光滑阶梯函数的倍数就是这样的函数（@lem:pou-step）。对$\varepsilon > 0$，令$\rho_\varepsilon(z) = \varepsilon^{-2} \rho(z / \varepsilon)$。当$|z| \ge \varepsilon$时它等于$0$，其积分为$1$。

对于$|w| < R - \varepsilon$，函数$z \mapsto \rho_\varepsilon(z - w)$在$D$中具有紧支集。置

$$ P_\varepsilon(w) = \langle \xi, \, \rho_\varepsilon(z - w) \, dx \rangle , \qquad Q_\varepsilon(w) = \langle \xi, \, \rho_\varepsilon(z - w) \, dy \rangle . $$ {#eq:hodg-averages}

若$\xi$是$D$上的光滑形式$P \, dx + Q \, dy$，则$P_\varepsilon(w) = \int \rho_\varepsilon(z - w) P(z) \, dA(z)$，即以权重$\rho_\varepsilon$对$P$在以$\varepsilon$为半径的圆盘上取平均。@fig:hodg-mollify展示了这样的平均。

::: figure fig:hodg-mollify {fig=g6-hodg-mollify width=0.95}
沿一条直线画出的径向加权平均。（a）$\varepsilon = 0.5$、$0.7$和$1$对应的权重$\rho_\varepsilon$。（b）一个粗糙函数（虚线）在$\varepsilon = 0.25$（蓝色）和$0.6$（橙色）时的平均。它们是光滑的，并随$\varepsilon$变化。（c）对同样的两个半径，调和函数$\operatorname{Re}(z^3 - z)$的平均落在该函数本身上，这是由中值定理得到的。
:::

我们用一个关于范数的事实。设$\varphi_n$和$\varphi$是支集都在同一个紧集$K \subseteq D$中的光滑形式，且$\varphi_n$的系数一致收敛到$\varphi$的系数。则$\| \varphi_n - \varphi \|^2$至多是坐标卡中$K$的面积乘以$\sup (|a_n - a|^2 + |b_n - b|^2)$，其中$a_n, b_n$和$a, b$是系数。所以$\varphi_n \to \varphi$按范数收敛，且由柯西-施瓦茨不等式得$\langle \xi, \varphi_n \rangle \to \langle \xi, \varphi \rangle$。它有两种用法：

- *导数。* 由二阶导数有界的泰勒公式，$\rho_\varepsilon(z - w)$在$u$和$v$方向的差商在$z$上一致收敛到它的偏导数。当$w$在$w_0$附近时，所有支集都落在$D$的同一个紧子集中。所以$P_\varepsilon$和$Q_\varepsilon$可以在配对下求导。这可以重复进行，所以它们是光滑的。由于$\partial_u \rho_\varepsilon(z - w) = - (\partial_x \rho_\varepsilon)(z - w)$，例如$\partial_u P_\varepsilon(w) = - \langle \xi, (\partial_x \rho_\varepsilon)(z - w) \, dx \rangle$。
- *积分。* 设$c(w)$在$|w| < R - \varepsilon$中连续且具有紧支集。$\int c(w) \rho_\varepsilon(z - w) \, dA(w)$在$w$上的黎曼和在$z$上一致收敛。所以实函数$c$可以放到配对里面：$\int c(w) P_\varepsilon(w) \, dA(w) = \langle \xi, \int c(w) \rho_\varepsilon(z - w) \, dA(w) \, dx \rangle$。复的$c$可以从第二个位置提出，如$\bar c$。

## 证明

::: proof
*第一步：$P_\varepsilon$和$Q_\varepsilon$是调和的。* 固定$w$，取$f(z) = \rho_\varepsilon(z - w)$，它是$C^\infty_c(D)$中的函数。则$df = f_x \, dx + f_y \, dy$和$\star df = - f_y \, dx + f_x \, dy$。由求导法则，@eq:hodg-weak变成
$$ 0 = \langle \xi, df \rangle = - (\partial_u P_\varepsilon + \partial_v Q_\varepsilon)(w) , \qquad 0 = \langle \xi, \star df \rangle = (\partial_v P_\varepsilon - \partial_u Q_\varepsilon)(w) . $$ {#eq:hodg-averaged-equations}
由@eq:hodg-harmonic-chart可知，形式$P_\varepsilon \, du + Q_\varepsilon \, dv$是$|w| < R - \varepsilon$上的调和微分形式。特别地，$P_\varepsilon$和$Q_\varepsilon$是调和函数。

*第二步：它们不依赖$\varepsilon$。* 设$h$在$|z| < r$上调和，且$|w| < r - \delta$。在以$w$为中心的极坐标下，权重$\rho_\delta$在每个圆上是常数，而由@thm:harm-mean-value，$h$在每个圆上的平均是$h(w)$。所以
$$ \int \rho_\delta(z - w) \, h(z) \, dA(z) = h(w) . $$ {#eq:hodg-reproduce}
设$\varepsilon, \delta > 0$，且$|w| < R - \varepsilon - \delta$。将其应用于$h = P_\varepsilon$，并使用积分的法则：
$$ P_\varepsilon(w) = \int \rho_\delta(z' - w) \, P_\varepsilon(z') \, dA(z') = \Big\langle \xi, \int \rho_\delta(z' - w) \, \rho_\varepsilon(z - z') \, dA(z') \; dx \Big\rangle . $$
代换$z' \mapsto z + w - z'$表明，当$\varepsilon$和$\delta$互换时内层积分不变。所以$P_\varepsilon(w) = P_\delta(w)$，同样地$Q_\varepsilon(w) = Q_\delta(w)$。

对于$|w| < R$，设$P(w)$和$Q(w)$为所有$\varepsilon < (R - |w|)/2$的公共值。对于每个$\varepsilon < (R - r)/2$，在$|w| < r$上有$r < R$、$P = P_\varepsilon$和$Q = Q_\varepsilon$。因此，由步骤1可知，$\omega = P \, dx + Q \, dy$是$D$上的调和微分。

*第3步：$\xi$在$D$上是$\omega$。* 设$\varphi = a \, dx + b \, dy$为光滑且支集包含于$|z| \le r < R$中的函数，并设$\varepsilon < (R - r)/2$。由积分法则，
$$ \int_D \omega \wedge \star \bar\varphi = \int (P_\varepsilon \bar a + Q_\varepsilon \bar b) \, dA = \langle \xi, \varphi_\varepsilon \rangle , \quad \varphi_\varepsilon(z) = \int \rho_\varepsilon(z - w) \big( a(w) \, dx + b(w) \, dy \big) \, dA(w) . $$
$\varphi_\varepsilon$的系数是$a$和$b$在半径为$\varepsilon$的圆盘上的平均值。当$\varepsilon \to 0$时，它们一致收敛到$a$和$b$，这两个函数都是一致连续的，且支集都包含在$|z| \le (R + r)/2$中。因此$\langle \xi, \varphi_\varepsilon \rangle \to \langle \xi, \varphi \rangle$。左边与$\varepsilon$无关，所以$\langle \xi, \varphi \rangle = \int_D \omega \wedge \star \bar\varphi$。

*第4步：从圆盘到$U$。* 这些圆盘$D$覆盖$U$。由第3步，$\xi$在每个圆盘上都光滑，因此由@lem:hodg-embed之后的注记，它是$U$上的光滑形式$\omega$，且$\omega$在每个圆盘上都是调和的。

*第5步：范数。* 设$U = X$，设$\chi \colon X \to [0, 1]$为具有紧支集的光滑函数。则$\chi^2 \omega \in A^1_c(X)$，且
$$ \| \chi \omega \|^2 = \int_X \omega \wedge \star \overline{\chi^2 \omega} = \langle \xi, \chi^2 \omega \rangle \le \| \xi \| \, \| \chi^2 \omega \| \le \| \xi \| \, \| \chi \omega \| . $$
所以$\| \chi \omega \| \le \| \xi \|$对所有$\chi$成立。对@eq:hodg-norm中的每个$\chi'$，存在$\chi$，使得$\chi = 1$在$\chi'$的支集上成立，因此$\int \chi' \, \omega \wedge \star \bar\omega \le \| \chi \omega \|^2 \le \| \xi \|^2$，且$\| \omega \| < \infty$。由@lem:hodg-embed知，$\omega$是$L^2(X)$中的元素，且与$\xi$具有相同的配对，因此它就是$\xi$。此步骤只用到$\xi$在$X$上光滑，因此对每个这样的$\xi$都成立。
:::

所以$\mathcal{H}(X)$是有限范数的调和微分所构成的空间。在紧致曲面上，它就是所有调和微分的空间。

## 另外两部分

光滑形式到$E$和$E^\star$的投影也是光滑的。为此，我们在一个坐标图中求解方程$\Delta u = \kappa$，其中$\Delta u = u_{xx} + u_{yy}$。

::: lemma lem:hodg-poisson (对数势) {lean="none: Mathlib has no theorem on the Laplacian of the logarithmic potential and no identity of Green in the plane"}
设$\kappa \colon \mathbb{C} \to \mathbb{C}$为具有紧支集的光滑函数。则

$$ u(z) = \frac{1}{2 \pi} \int_{\mathbb{C}} \log |w| \; \kappa(z + w) \, dA(w) $$ {#eq:hodg-log-potential}

是$\mathbb{C}$上的光滑函数，且满足$\Delta u = \kappa$。
:::

::: proof
在极坐标中 $w = s e^{i \theta}$ 和 $dA = s \, ds \, d\theta$，所以
$$ u(z) = \frac{1}{2 \pi} \int_0^{2 \pi} \int_0^{\infty} (s \log s) \, \kappa(z + s e^{i \theta}) \, ds \, d\theta . $$
函数$s \log s$在$[0, \infty)$上连续，在$0$处取值为$0$。对于有界集合中的$z$，当$s$足够大时，被积函数为$0$。因此我们可以对积分任意次求导（@lem:li-differentiate-under），而$\Delta u$就是把$\kappa$换成$\Delta \kappa$后的同一积分。固定$z$，令$m(s) = \frac{1}{2 \pi} \int_0^{2 \pi} \kappa(z + s e^{i \theta}) \, d\theta$。在极坐标下，$\Delta = \partial_s^2 + \frac{1}{s} \partial_s + \frac{1}{s^2} \partial_\theta^2$，且最后一项对$\theta$的平均值为$0$。因此，$\Delta \kappa$在圆上的平均值为$m'' + m'/s = (s m')'/s$，并且
$$ \Delta u(z) = \int_0^\infty \log s \; (s m'(s))' \, ds = \Big[ s \log s \; m'(s) \Big]_0^\infty - \int_0^\infty m'(s) \, ds = 0 + m(0) = \kappa(z) . $$
这里$m$在$s$较大时为$0$，而$m'$在$0$附近有界。
:::

::: proposition prop:hodg-smooth-parts (光滑形式的组成部分) {lean="none: the proof needs the lemma of Weyl and the square integrable forms on a surface, which Mathlib does not have"}
设$\xi \in L^2(X)$的三个部分为$e \in E$、$e^\star \in E^\star$和$h \in \mathcal{H}(X)$。若$\xi$是开集$U$上的光滑形式$\omega$，则$e$和$e^\star$在$U$上光滑。在那里有$de = 0$、$d \star e^\star = 0$、$d \star e = d \star \omega$和$d e^\star = d\omega$。
:::

::: proof
设$D \subseteq U$为一个坐标图圆盘，$D' \subseteq D$为其中更小的同心圆盘，且$\overline{D'} \subseteq D$。取$\psi \in C^\infty_c(D)$，使得$\psi = 1$在$D'$上成立，并在$D$上写$d \star \omega = \kappa \, dx \wedge dy$。由@lem:hodg-poisson，在$D$上存在光滑的$u$，使得$\Delta u = \psi \kappa$成立，因此在$D'$上有$d \star du = d \star \omega$。形式$\psi \, du$属于$A^1_c(X)$。我们在$D'$上对$e - \psi \, du$应用@thm:hodg-weyl。令$f \in C^\infty_c(D')$。由于$e^\star$和$h$都与$df$正交，由@eq:hodg-by-parts得
$$ \langle e, df \rangle = \langle \xi, df \rangle = - \int \bar f \, d \star \omega = - \int \bar f \, d \star du = \langle \psi \, du, df \rangle . $$
又$\langle e, \star df \rangle = 0$，且$\langle \psi \, du, \star df \rangle = - \int \bar f \, d(du) = 0$。所以$e - \psi \, du$是$D'$上的调和微分，且$e$在$D'$上光滑，满足$de = 0$和$d \star e = d \star du = d \star \omega$。

星算子把$\xi$映为$\star \xi$，它在$E$中的部分为$\star e^\star$。所以$\star e^\star$在$U$上光滑，满足$d \star e^\star = 0$和$d \star \star e^\star = d \star \star \omega$，即$d e^\star = d\omega$。
:::

::: check chk:hodg-weyl
1. 在第一步中，如果仅满足@eq:hodg-weak的第一个方程，那么$P_\varepsilon$和$Q_\varepsilon$会发生什么？
2. 第二步中如何使用$\rho$是径向的？
3. 检验一点处的@lem:hodg-poisson：设$\kappa$仅依赖于$|z|$。用$s$上的积分表示$u(0)$。若$\kappa \ge 0$的支集在$|z| < 1$中且不恒等于$0$，则$u(0)$的符号是什么？
:::
