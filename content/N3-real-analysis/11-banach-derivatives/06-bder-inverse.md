---
title: 反函数定理
---

具有有界逆的有界线性映射$A$是$X$到$Y$的双射。一个$C^1$映射在某点附近接近它的导数。反函数定理说明，当$Df(a)$有有界逆时，这个双射在该点附近仍然成立。我们用第八章的压缩映射原理求解$f(x) = y$，证明还给出了明确的半径。

## 局部反函数

::: definition def:bder-local-inverse (局部反函数)
设$U \subseteq X$是开集，$f \colon U \to Y$，$a \in U$。设$U_0 \subseteq U$是包含$a$的开集，$V_0 \subseteq Y$是包含$f(a)$的开集，使得$f$将$U_0$双射到$V_0$上。这个双射的逆$g \colon V_0 \to U_0$是$f$在$a$处的一个**局部逆**。
:::

::: lean def:bder-local-inverse
:::

局部反映$x \in U_0$给出了方程$f(x) = y$在$y \in V_0$时的所有解：恰有一个，就是$g(y)$。其他解可能在$U_0$之外。

## 定理

证明的思路见@fig:bder-contraction-inverse。设$A = Df(a)$。为解$f(x) = y$，我们用$f$的线性部分代替它，再作修正：$x_{k+1} = x_k + A^{-1}(y - f(x_k))$。这是映射$\varphi_y(x) = x + A^{-1}(y - f(x))$的迭代，它的不动点就是解。它的导数$I - A^{-1} Df(x)$在$a$附近很小，因此$\varphi_y$在该处是压缩映射。

::: figure fig:bder-contraction-inverse {fig=n3-bder-contraction-inverse width=0.9}
在$a = 1$附近，$f(x) = x^3 + x$的压缩映射，其中$f(a) = 2$，$A = f'(1) = 4$。（a）$f$的图像与高度为$y = 2.3$的直线，该直线与图像相交于阴影框内。（b）$\varphi(x) = x + (2.3 - f(x))/4$在$[0.6, 1.4]$上的映射，其中$|\varphi'| \le 0.72$。从$0.6$出发的迭代趋于不动点$1.0712$，即$f(x) = 2.3$的解。
:::

::: theorem thm:bder-inverse-function (反函数定理)
设$X$和$Y$为巴拿赫空间，设$U \subseteq X$为开集，设$f \colon U \to Y$为一个$C^1$映射。设$a \in U$，且设$Df(a)$可逆。则$f$在$a$处有局部反函数$g \colon V_0 \to U_0$。映射$g$是$C^1$，且
$$ Dg(y) = Df(g(y))^{-1} \qquad \text{for } y \in V_0 . $$ {#eq:bder-inverse-derivative-g}
:::

::: proof
*第1步：半径。* 设$A = Df(a)$和$\beta = \lVert A^{-1} \rVert$。由于$Df$连续，而$U$是开集，存在$r > 0$，使得闭球$\bar B = \bar B(a, r)$包含于$U$中，且
$$ \lVert Df(x) - A \rVert \le \frac{1}{2\beta} \qquad \text{for } x \in \bar B . $$ {#eq:bder-inverse-radius}

*第2步：压缩。* 对$y \in Y$，在$U$上定义$\varphi_y(x) = x + A^{-1}(y - f(x))$。由于$A^{-1}$是单射，$\varphi_y(x) = x$当且仅当$f(x) = y$。导数为$D\varphi_y(x) = I - A^{-1} Df(x) = A^{-1}(A - Df(x))$，其在$\bar B$上的范数至多为$\beta / (2\beta) = \frac12$。该球是凸的，因此由@thm:bder-mean-value得
$$ \lVert \varphi_y(x) - \varphi_y(x') \rVert \le \tfrac12 \lVert x - x' \rVert \qquad \text{for } x, x' \in \bar B . $$

*第3步：下界。* 对$x, x' \in \bar B$，有$x - x' = \varphi_y(x) - \varphi_y(x') + A^{-1}(f(x) - f(x'))$，所以$\lVert x - x' \rVert \le \frac12 \lVert x - x' \rVert + \beta \lVert f(x) - f(x') \rVert$。因此
$$ \lVert x - x' \rVert \le 2 \beta \, \lVert f(x) - f(x') \rVert \qquad \text{for } x, x' \in \bar B . $$ {#eq:bder-inverse-lower}
特别地，$f$在$\bar B$上是单射的。

*第4步：求解。* 设$V_0 = B(f(a), r / (2\beta))$，设$y \in V_0$。对$x \in \bar B$，
$$ \lVert \varphi_y(x) - a \rVert \le \lVert \varphi_y(x) - \varphi_y(a) \rVert + \lVert \varphi_y(a) - a \rVert \le \tfrac12 r + \beta \lVert y - f(a) \rVert < r . $$
于是$\varphi_y$把$\bar B$映入开球$B(a, r)$。闭球$\bar B$是 Banach 空间的闭子集，所以是完备的；由@thm:cmap-banach得到不动点$x \in \bar B$。它落在$B(a, r)$中，因为$x = \varphi_y(x)$。于是每个$y \in V_0$恰好对一个$x \in \bar B$等于$f(x)$，并且这个$x$落在$B(a, r)$中。令$U_0 = B(a, r) \cap f^{-1}(V_0)$。它是开集，因为$f$连续，并且它包含$a$。映射$f$是$U_0$到$V_0$上的双射，令$g \colon V_0 \to U_0$为它的逆映射。由@eq:bder-inverse-lower，$\lVert g(y) - g(y') \rVert \le 2\beta \lVert y - y' \rVert$，所以$g$连续。

*第5步：求$g$的导数。* 设$y \in V_0$和$x = g(y)$。由@eq:bder-inverse-radius和@prop:bder-inverse-operators可知，$B = Df(x)$可逆，且$\lVert B^{-1} \rVert \le 2\beta$。对小的$k$，令$h = g(y + k) - x$，于是有$f(x + h) = y + k$和$\lVert h \rVert \le 2\beta \lVert k \rVert$。设$r_x$为$f$在$x$处的余项。则
$$ g(y + k) - g(y) - B^{-1} k = h - B^{-1}\big( f(x + h) - f(x) \big) = -B^{-1} r_x(h) . $$
设 $\varepsilon > 0$。当 $k$较小时，$h$较小，$\lVert r_x(h) \rVert \le \varepsilon \lVert h \rVert$，且右边的范数至多为 $2\beta \varepsilon \cdot 2\beta \lVert k \rVert$。因此 $g$在 $y$处可微，其导数为 $Dg(y) = B^{-1}$，即 @eq:bder-inverse-derivative-g。

*第6步：连续性。* 映射$Dg$是$g$、$Df$以及反演$B \mapsto B^{-1}$的复合。这三个映射都是连续的，其中最后一个由@prop:bder-inverse-operators保证。因此$g$是$C^1$。
:::

::: lean thm:bder-inverse-function
:::

证明中用了两个数来确定半径：$A^{-1}$的范数$\beta$，以及使$Df$与$1/(2\beta)$相差不超过$A$的半径。图@fig:bder-inverse-balls展示了复平方函数的情况。

::: figure fig:bder-inverse-balls {fig=n3-bder-inverse-balls width=0.8}
$f(z) = z^2$在$\mathbb{C} = \mathbb{R}^2$上、在点$a = 1 + 0.5i$处的证明所用半径。这里$Df(p) h = 2 p h$，$\beta = 1/|2a| = 1/\sqrt5$和$\lVert Df(p) - Df(a) \rVert = 2 |p - a|$，所以$r = \sqrt5 / 4$。（a）球$B(a, r)$以及阴影所示的集合$U_0$。（b）像$f(B(a, r))$，以及以$f(a) = 0.75 + i$为中心、半径为$r/(2\beta) = 5/8$的球$V_0$（虚线）。
:::

该定理给出的是局部逆，而不是全局逆，即使对所有 $x$，$Df(x)$ 都是可逆的。

::: pitfall
指数函数$f(z) = e^z$在$\mathbb{C} = \mathbb{R}^2$上的导数为$h \mapsto e^z h$，在每个$z$处可逆。因此$f$在每一点处都有局部反函数，即对数的一个分支。但$f$不是单射，因为$e^{z + 2\pi i} = e^z$。要得到全局反函数，还需要更多条件。例如，若$f$在整个$X$上是$C^1$，对所有$x$有$\lVert Df(x) - A \rVert \le 1/(2 \lVert A^{-1} \rVert)$，且某个$A$可逆，则$f$是$X$到$Y$的双射（@exr:bder-global-inverse）。
:::

## 一个微分方程

该定理适用于函数空间之间的映射。当线性化方程有有界逆时，它可在已知解附近解出非线性方程。

::: example ex:bder-riccati (一个利卡蒂方程)
设$X = \{ u \in C^1[0, 1] : u(0) = 0 \}$，其范数为$\lVert u \rVert_{C^1} = \lVert u \rVert_\infty + \lVert u' \rVert_\infty$。它是巴拿赫空间$C^1[0, 1]$（由@prop:nsp-derivative-limit）的闭子空间，因此是完备的。设$Y = C[0, 1]$，并令
$$ F(u) = u' + u^2 . $$
映射$u \mapsto u'$是有界线性的，$u \mapsto u^2$是@ex:bder-linear-bilinear的有界双线性乘积。因此$F$是$C^1$映射，且$DF(u) h = h' + 2 u h$。在$u = 0$处，导数$DF(0) h = h'$的逆为$c \mapsto \int_0^x c$，且$\lVert \int_0^x c \rVert_{C^1} \le 2 \lVert c \rVert_\infty$。由@thm:bder-inverse-function可知，对每个最大范数很小的$c \in C[0, 1]$，问题
$$ u' + u^2 = c , \qquad u(0) = 0 $$
在$X$中、在$0$附近有唯一解$u$，且$u$作为$c$的函数是$C^1$映射。当$c > 0$为常数时，解为$u(x) = \sqrt{c} \tanh(\sqrt{c} \, x)$。当$c < 0$为常数时，解为$u(x) = -\sqrt{|c|} \tan(\sqrt{|c|} \, x)$，它只在$c > -\pi^2/4$成立时在$[0, 1]$上存在。若$c \le -\pi^2/4$，则在$[0, 1]$上无解。因此，该定理在$c$上也是局部的。
:::

::: check chk:bder-inverse
1. 设$f(x) = x^3 + x$在$a = 1$附近，如@fig:bder-contraction-inverse所示。对局部反函数$g$，计算$g'(2)$。
2. 设$f(x) = x^2$在$\mathbb{R}$上。定理在哪里给出局部反函数？在$0$处有局部反函数吗？
3. 对于@ex:bder-riccati中的 Riccati 映射$F$，求$F$在$0$处的局部反函数$G$的$DG(0)$。
:::
