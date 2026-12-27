---
title: 弱估计
---

## 算子

固定$i$和$j$。设$T$是将$f$映到$\partial_{ij} u$的映射，其中$-\Delta u = f$。傅里叶变换可以把这一点精确化。由@prop:fpde-laplacian-multiplier可得方程$4\pi^2 |\xi|^2 \hat u = \hat f$，且$\partial_{ij} u$的变换是$-4\pi^2 \xi_i \xi_j \hat u$。于是设$T$是$L^2(\mathbb{R}^n)$上的算子，其乘子为
$$ m(\xi) = -\frac{\xi_i \xi_j}{|\xi|^2} , \qquad \widehat{Tf} = m \hat f . $$ {#eq:ecz-multiplier}
在空间中，远离 $f$ 支撑区域的点上，同一算子表现为具有核函数 $K = \partial_{ij} \Phi$ 的积分算子。对于 $x \ne 0$
$$ K(x) = \frac{1}{n \omega_n} \Big( \frac{n x_i x_j}{|x|^{n+2}} - \frac{\delta_{ij}}{|x|^n} \Big) , \qquad |\nabla K(x)| \le \frac{C}{|x|^{n+1}} , $$ {#eq:ecz-kernel}
其中$\omega_n = |B_1|$。核的大小为$|x|^{-n}$，在$0$处和无穷远处都不可积。在每个球面上，它的正负号相互抵消，如@fig:ecz-kernel所示。

::: figure fig:ecz-kernel {fig=n11-ecz-kernel width=0.62}
平面中的核$\partial_{12} \Phi = \frac{xy}{\pi r^4}$在两个象限为正（实线等值线），在另两个象限为负（虚线等值线）。沿每条圆周的积分为$0$。对每个环状区域$\rho < r < 2\rho$，绝对值的积分为$\frac{2}{\pi} \log 2$，对每个$\rho$都成立。
:::

::: proposition prop:ecz-operator ($L^2$上的算子)
1. $\lVert Tf \rVert_2 \le \lVert f \rVert_2$和$\int (Tf) g \, dx = \int f \, (Tg) \, dx$适用于实数$f, g \in L^2(\mathbb{R}^n)$，且$Tf$是实数。
2. 当$u \in C_c^\infty(\mathbb{R}^n)$时，$\partial_{ij} u = -T(\Delta u)$成立。若$f$是$C^1$类函数且具有紧支集，$u$是它的牛顿势，则$Tf = \partial_{ij} u$。
3. 设$f \in L^2(\mathbb{R}^n)$在开集$W$上为$0$。则对几乎每一个$x \in W$
$$ Tf(x) = \int_{\mathbb{R}^n} K(x - y) \, f(y) \, dy . $$ {#eq:ecz-off-support}
:::

::: proof
第一部分：我们有$|m| \le 1$，且$m$是实数且为偶函数。现在使用普朗歇尔定理（@thm:plch-plancherel）。

*第二部分.* 对$u \in C_c^\infty$的两边取变换。现在设$f$是$C^1$类函数，且具有紧支集。由@thm:pgn-newtonian可知，$u$是$C^2$类函数，且满足$-\Delta u = f$。在$f$的支集之外，可以在积分号下求导，因此$V = \partial_{ij} u$是连续的，且当$|x|$很大时满足$|V(x)| \le C|x|^{-n}$。所以$V \in L^2$。对$\varphi \in C_c^\infty$
$$ \int V \, \Delta \varphi \, dx = \int \Delta u \, \partial_{ij} \varphi \, dx = -\int f \, \partial_{ij} \varphi \, dx = \int (Tf) \, \Delta \varphi \, dx . $$
最后一步是普朗歇尔定理：$m \hat f$乘以$-4\pi^2|\xi|^2 \, \overline{\hat\varphi}$等于$\hat f$乘以$4\pi^2 \xi_i \xi_j \, \overline{\hat\varphi}$。所以$h = V - Tf$属于$L^2$，且由魏伊引理（@thm:plp-weyl）可知它是调和函数。由平均值性质和霍尔德不等式$|h(x)| \le |B_r|^{-1/2} \lVert h \rVert_2$对任意$r$成立。因此$h = 0$。

*第三部分.* 只需考虑一个球$B_\rho(x_0)$，其中$B_{3\rho}(x_0) \subset W$。设$f_k$是$C^1$类函数，具有紧支集，在$B_{2\rho}(x_0)$上$f_k = 0$，且在$L^2$中$f_k \to f$。对$f_k$，由第二部分，公式成立，导数可以放到积分号下。由于$K$在$B_\rho$之外属于$L^2$，积分在$B_\rho(x_0)$上一致收敛。左边在$L^2$中收敛。
:::

## 一个均值为零的函数

设$b$是定义在边长为$s$、中心为$y_Q$的立方体$Q$上的函数，且设$\int_Q b \, dx = 0$。在远离$Q$处，积分$Tb(x)$对$b$求和，而$K(x - y)$在$y \in Q$范围内几乎为常数。常数本身无贡献。因此，只有$K$的变化量起作用，且其变化量比$K$小一个因子$\frac{s}{|x - y_Q|}$（@fig:ecz-cancellation）。这足以使$Tb$在无穷远处可积。

::: lemma lem:ecz-cancellation (由抵消产生的衰减)
设$b \in L^2(\mathbb{R}^n)$在立方体$Q$之外为$0$，该立方体的中心为$y_Q$，边长为$s$，并设$\int b \, dx = 0$。设$B$是以$y_Q$为圆心、半径为$s\sqrt n$的球。则
$$ \int_{\mathbb{R}^n \setminus B} |Tb| \, dx \le C \, \lVert b \rVert_1 , $$ {#eq:ecz-cancellation}
其中$C$仅依赖于$n$。
:::

::: proof
对$y \in Q$，有$|y - y_Q| \le \frac12 s \sqrt n$。设$x \notin B$。则从$x - y$到$x - y_Q$的线段上每一点，其范数至少为$\frac12 |x - y_Q|$。由@eq:ecz-kernel
$$ |K(x - y) - K(x - y_Q)| \le \frac{C \, |y - y_Q|}{|x - y_Q|^{n+1}} \le \frac{C s}{|x - y_Q|^{n+1}} . $$ {#eq:ecz-kernel-difference}
由@eq:ecz-off-support和$\int b \, dx = 0$可知，对几乎每一个$x \notin B$都有$Tb(x) = \int_Q \big( K(x - y) - K(x - y_Q) \big) b(y) \, dy$。所以
$$ \int_{\mathbb{R}^n \setminus B} |Tb| \, dx \le \lVert b \rVert_1 \int_{|z| > s\sqrt n} \frac{Cs}{|z|^{n+1}} \, dz = C \, n \omega_n \, \frac{s}{s \sqrt n} \, \lVert b \rVert_1 . $$
:::

::: figure fig:ecz-cancellation {fig=n11-ecz-cancellation width=0.9}
在平面中，对$T = T_{12}$的$T b$，以及单位正方形上的两个函数，沿方向$(1, 1)$的射线，在对数尺度下。对于指示函数（虚线），$|Tb|$以$r^{-2}$的速度下降，而它是不可积的。对于均值为$0$的函数（实线），它以$r^{-3}$或更快的速度下降。
:::

## 定理

::: theorem thm:ecz-weak-bound (弱估计)
存在一个仅依赖于$n$的常数$C$，使得
$$ \big| \{ x : |Tf(x)| > t \} \big| \le \frac{C}{t} \, \lVert f \rVert_1 \qquad \text{for all } f \in L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n) , \ t > 0 . $$ {#eq:ecz-weak-bound}
:::

::: proof
设$Q_k$是$f$在高度$t$处的停止立方体，并设$f = g + b$如@lem:ecz-stopping-cubes所述。在$|Tf| > t$处，$|Tg|$与$|Tb|$中有一个大于$\frac t2$。

*好的部分.* 由马尔可夫不等式、@prop:ecz-operator的第一部分和@eq:ecz-good-l2
$$ \big| \{ |Tg| > \tfrac t2 \} \big| \le \frac{4}{t^2} \lVert Tg \rVert_2^2 \le \frac{4}{t^2} \lVert g \rVert_2^2 \le \frac{2^{n+2}}{t} \lVert f \rVert_1 . $$

*坏的部分.* 设$b_k = b$在$Q_k$上成立，在其余地方$b_k = 0$。设$B_k$是由@lem:ecz-cancellation对$Q_k$给出的球，并设$E = \bigcup_k B_k$。由@eq:ecz-stop-volume
$$ |E| \le \sum_k |B_k| = \omega_n n^{n/2} \sum_k |Q_k| \le \frac Ct \lVert f \rVert_1 . $$
在$E$之外，我们进行积分。由于$b \in L^2$，且各个$b_k$分布在互不相交的集合上，故在$L^2$中$\sum_k b_k = b$。所以在$L^2$中$\sum_k T b_k = Tb$，且几乎处处$|Tb| \le \sum_k |T b_k|$。由@eq:ecz-cancellation
$$ \int_{\mathbb{R}^n \setminus E} |Tb| \, dx \le \sum_k \int_{\mathbb{R}^n \setminus B_k} |T b_k| \, dx \le C \sum_k \lVert b_k \rVert_1 = C \lVert b \rVert_1 \le 2C \lVert f \rVert_1 . $$
由马尔可夫不等式，在$E$之外满足$|Tb| > \frac t2$的点的集合，其测度至多为$\frac{4C}{t} \lVert f \rVert_1$。
:::

证明使用了关于$T$的三个事实：$L^2$中的界、远离支集时的公式@eq:ecz-off-support，以及估计@eq:ecz-kernel-difference。它没有用到$K$的公式。因此，它适用于具有这三个性质的每个算子。

::: check chk:ecz-weak-bound
1. 验证 @eq:ecz-kernel 对于 $n = 2$、$i = 1$、$j = 2$ 成立。
2. 计算$\{ x : |K(x)| > t \}$对$K = \frac{xy}{\pi r^4}$的积分，精确到常数因子，并将其测度与@eq:ecz-weak-bound比较。
3. 证明中在哪里用到$b$在每个立方体上的均值为$0$，而不只是在整个空间$\mathbb{R}^n$上？
4. 为什么$\sum_i T_{ii} f = -f$成立，其中$T_{ii}$是$i = j$时的算子？
:::
