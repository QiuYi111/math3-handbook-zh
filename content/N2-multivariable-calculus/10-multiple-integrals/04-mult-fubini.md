---
title: 盒子上的富比尼定理
---

要计算一个面包的体积，把它切成薄片，把每片的面积乘以其厚度，再相加。@fig:mult-fubini-slices展示了在矩形上方的图形下方求立体的方法。固定$x$处的切片是曲线$y \mapsto f(x, y)$下方的区域，所以它的面积是一元积分$A(x) = \int_c^d f(x, y) \, dy$。体积应为$\int_a^b A(x) \, dx$，同样是一元积分。富比尼定理说明这是正确的。

::: figure fig:mult-fubini-slices {fig=n2-fubini-slices width=0.95}
(a)$f(x, y) = 1.2 + 0.4x - 0.6y^2$在$[0, 2] \times [0, 1]$上方的图形下的立体，以及它在$x = 1.2$处的切片。(b)$x$处切片的面积为$A(x) = \int_0^1 f(x, y) \, dy = 1 + 0.4x$。该立体的体积为$\int_0^2 A(x) \, dx = 2.8$，也就是 (b) 中直线下方的面积。
:::

我们把$\mathbb{R}^{m+k}$中的点写成$(\mathbf{x}, \mathbf{y})$，其中$\mathbf{x}$在$\mathbb{R}^m$中，$\mathbf{y}$在$\mathbb{R}^k$中。如果$A$是$\mathbb{R}^m$中的盒子，$B$是$\mathbb{R}^k$中的盒子，那么$A \times B$是$\mathbb{R}^{m+k}$中的盒子，且$v(A \times B) = v(A) \, v(B)$。$A$的划分$P_A$和$B$的划分$P_B$一起构成$A \times B$的划分$P$。它的子盒子是$P_A$的子盒子$S$与$P_B$的子盒子$T$的乘积$S \times T$。$A \times B$的每个划分都具有这种形式。

::: theorem thm:fubini-box (盒子上的富比尼定理)
设$A \subseteq \mathbb{R}^m$和$B \subseteq \mathbb{R}^k$是盒子，设$f \colon A \times B \to \mathbb{R}$可积。假设对$A$中的每个$\mathbf{x}$，函数$\mathbf{y} \mapsto f(\mathbf{x}, \mathbf{y})$在$B$上可积，并设
$$ F(\mathbf{x}) = \int_B f(\mathbf{x}, \mathbf{y}) \, d\mathbf{y} . $$
那么$F$在$A$上可积，且
$$ \int_{A \times B} f = \int_A F = \int_A \Big( \int_B f(\mathbf{x}, \mathbf{y}) \, d\mathbf{y} \Big) d\mathbf{x} . $$ {#eq:mult-fubini}
如果$f$连续，则假设成立，$F$连续；并且交换$\mathbf{x}$和$\mathbf{y}$的角色后，结论也同样成立：
$$ \int_A \Big( \int_B f(\mathbf{x}, \mathbf{y}) \, d\mathbf{y} \Big) d\mathbf{x} = \int_B \Big( \int_A f(\mathbf{x}, \mathbf{y}) \, d\mathbf{x} \Big) d\mathbf{y} . $$
:::

::: proof
设$P$是由$P_A$和$P_B$构成的$A \times B$的划分。固定$P_A$的子盒子$S$，并固定$S$中的点$\mathbf{x}$。对$P_B$的每个子盒子$T$和$T$中的每个$\mathbf{y}$，点$(\mathbf{x}, \mathbf{y})$位于$S \times T$中，所以$f(\mathbf{x}, \mathbf{y}) \ge m_{S \times T}(f)$。因此，$\mathbf{y} \mapsto f(\mathbf{x}, \mathbf{y})$在$T$上的下确界至少为$m_{S \times T}(f)$，且
$$ F(\mathbf{x}) \ge L\big(f(\mathbf{x}, \cdot), P_B\big) \ge \sum_T m_{S \times T}(f) \, v(T) . $$
右边不依赖于$\mathbf{x}$，所以它也是$m_S(F)$的下界。乘以$v(S)$，并在$S$上求和：
$$ L(F, P_A) = \sum_S m_S(F) \, v(S) \ge \sum_S \sum_T m_{S \times T}(f) \, v(S) \, v(T) = L(f, P) . $$
同样地，$U(F, P_A) \le U(f, P)$。合起来，
$$ L(f, P) \le L(F, P_A) \le U(F, P_A) \le U(f, P) . $$ {#eq:mult-fubini-chain}
由于$f$可积，对每个$\varepsilon > 0$，存在划分$P$使$U(f, P) - L(f, P) < \varepsilon$，于是$U(F, P_A) - L(F, P_A) < \varepsilon$。所以由@prop:mult-riemann-criterion可知$F$可积。$\int_A F$和$\int_{A \times B} f$都介于$L(f, P)$和$U(f, P)$之间，所以它们的差小于$\varepsilon$，因而它们相等。

现在设$f$连续。那么$f$在$A \times B$上可积，并且每个函数$\mathbf{y} \mapsto f(\mathbf{x}, \mathbf{y})$在$B$上连续，所以由@thm:continuous-integrable-box可知它可积。由@thm:uniform-continuity-rn可知，对每个$\varepsilon > 0$，存在$\delta > 0$，使得当$\lVert \mathbf{x} - \mathbf{x}' \rVert < \delta$时$|f(\mathbf{x}, \mathbf{y}) - f(\mathbf{x}', \mathbf{y})| < \varepsilon$，因为这两点间的距离为$\lVert \mathbf{x} - \mathbf{x}' \rVert$。于是由@thm:mult-integral-properties得$|F(\mathbf{x}) - F(\mathbf{x}')| \le \varepsilon \, v(B)$，所以$F$连续。另一种积分顺序的证明相同，只需交换$\mathbf{x}$和$\mathbf{y}$的角色。
:::

::: lean thm:fubini-box
:::

@eq:mult-fubini右边的积分是**累次积分**。我们通常省略括号，写作$\int_a^b \int_c^d f(x, y) \, dy \, dx$；内层积分对应内层的那一对$\int_c^d \dots dy$。反复应用该定理，可把连续函数在盒子上 n 元的积分化为$n$个一元积分。

::: corollary cor:mult-iterated (累次积分) {lean="none: the statement has n nested integrals, and this library states Fubini's theorem only for a box split into two factors"}
设$f$在$Q = [a_1, b_1] \times \dots \times [a_n, b_n]$上连续。那么
$$ \int_Q f = \int_{a_1}^{b_1} \Big( \int_{a_2}^{b_2} \cdots \Big( \int_{a_n}^{b_n} f(x_1, \dots, x_n) \, dx_n \Big) \cdots dx_2 \Big) dx_1 , $$
并且这$n$个积分可以按任意顺序计算。
:::

::: proof
对$n$用归纳法。当$n = 1$时，无需证明。当$n \ge 2$时，把@thm:fubini-box用于$\mathbf{x} = (x_1, \dots, x_{n-1})$和$y = x_n$。函数$F(\mathbf{x}) = \int_{a_n}^{b_n} f(\mathbf{x}, x_n) \, dx_n$在$\mathbb{R}^{n-1}$中的盒子上连续，所以可应用归纳假设。盒子、它的划分和它的体积在按另一种顺序列出坐标时都不变，所以同一论证对每种顺序都适用。
:::

::: example ex:mult-fubini-exp (积分顺序会影响计算量)
我们来计算$\iint_Q x e^{xy} \, dA$，其中积分区域为$Q = [0, 2] \times [0, 1]$。把$y$放在内层时，内层积分很容易，因为$x$是常数因子：
$$ \int_0^1 x e^{xy} \, dy = \big[ e^{xy} \big]_{y=0}^{y=1} = e^x - 1 , \qquad \int_0^2 (e^x - 1) \, dx = e^2 - 3 \approx 4.389 . $$
把$x$放在内层时，内层积分需要用分部积分法，当$y > 0$时得到$\frac{2e^{2y}}{y} - \frac{e^{2y} - 1}{y^2}$。这是$(e^{2y} - 1)/y$的导数，所以外层积分为$(e^2 - 1) - 2 = e^2 - 3$，其中在$y = 0$处的极限为 2。正如定理所说，两种积分顺序给出相同的数，但其中一种顺序要简洁得多。
:::

::: example ex:mult-product (乘积)
如果$f(x, y) = g(x) h(y)$，其中$g$在$[a, b]$上连续，$h$在$[c, d]$上连续，那么$g(x)$是内层积分中的常数因子，并且
$$ \iint_{[a,b] \times [c,d]} g(x) h(y) \, dA = \int_a^b g(x) \Big( \int_c^d h(y) \, dy \Big) dx = \Big( \int_a^b g \Big) \Big( \int_c^d h \Big) . $$
所以$\iint_{[0,1]^2} e^{x+y} \, dA = \big( \int_0^1 e^x \, dx \big)^2 = (e - 1)^2$，这是@ex:mult-midpoint-sum中用到的值。
:::

::: pitfall pit:mult-fubini-unbounded
该定理需要有界可积函数；没有这一条件，两个累次积分可能不同。设
$$ f(x, y) = \frac{x^2 - y^2}{(x^2 + y^2)^2} $$
在去掉原点的单位正方形上。当$x > 0$时，$y/(x^2 + y^2)$对$y$的导数为$f(x, y)$，所以
$$ \int_0^1 f(x, y) \, dy = \frac{1}{1 + x^2} , \qquad \int_0^1 \frac{dx}{1 + x^2} = \arctan 1 = \frac{\pi}{4} . $$
但$f(y, x) = -f(x, y)$，所以按另一种顺序做同样的计算，得到$-\pi/4$。@fig:mult-fubini-failure说明了原因。该函数在对角线下方为正，在上方为负，并且在原点附近，它取到绝对值任意大的正值和负值：$f(x, 0) = 1/x^2$。它无界，所以在正方形上不可积，定理对它不适用。
:::

::: figure fig:mult-fubini-failure {fig=n2-fubini-failure width=0.95}
(a)$f(x, y) = (x^2 - y^2)/(x^2 + y^2)^2$在单位正方形中的等值线$f = \pm 1, \pm 2, \pm 4, \pm 8$。它们是经过原点的闭曲线，并且$f$在原点附近无界。(b) 内层积分：$\int_0^1 f(t, y) \, dy = 1/(1 + t^2)$和$\int_0^1 f(x, t) \, dx = -1/(1 + t^2)$。它们在$[0, 1]$上的积分分别为$\pi/4$和$-\pi/4$。
:::

::: check chk:mult-fubini
1. 按两种顺序计算$\iint_{[0,1] \times [1,2]} (x^2 + y) \, dA$。
2. 计算 $\iiint_{[0,1]^3} xyz \, dV$ 和 $\iiint_{[0,1]^3} (x + yz) \, dV$。
:::
