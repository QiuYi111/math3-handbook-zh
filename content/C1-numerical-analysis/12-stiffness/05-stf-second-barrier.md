---
title: 第二达利奇障碍
---

梯形法是一种A-稳定的二阶线性多步法，有同样性质的还有BDF2。@fig:stf-bdf-regions提示高阶的BDF方法会失去A-稳定性，@fig:stf-adams-regions对亚当斯方法也显示了同样的情况。达尔奎斯特在1963年证明这不是偶然[@dahlquist1963]。这一结果就是**第二达尔奎斯特障碍**。

::: theorem thm:stf-second-barrier (第二达尔奎斯特障碍) {lean="none: the proof needs the order star argument or a map of the left half plane by a rational function, and it is long"}
设一个一致的线性多步法是A-稳定的，且$\rho$与$\sigma$无公共根。则其阶数至多为2。若其阶数为2，则其误差常数$C = C_3/\sigma(1)$满足
$$ C \le -\frac{1}{12} . $$ {#eq:stf-barrier-constant}
梯形法具有阶数 2 和 $C = -\frac{1}{12}$。
:::

在A-稳定的二阶方法中，梯形法的误差常数绝对值最小；BDF2的误差常数为$C = -\frac{1}{3}$。证明沿用Dahlquist的思路，采用Hairer和Wanner[@hairer1996，第V.1节]中的形式。它把A-稳定性化为函数$\sigma/\rho$的符号条件，再把这个函数移到半平面，并比较无穷远处的两个展开式。

## 证明

::: proof
设阶数为$p \ge 1$，并设$q(\zeta) = \sigma(\zeta)/\rho(\zeta)$。

*第一步：符号条件。* 由于$0 \in \mathbb{C}^{-} \subseteq \mathcal{S}$，该方法是零稳定的，所以$\rho$没有满足$\lvert \zeta \rvert > 1$的根，并且它在单位圆上的根都是单根。不妨设$\lvert \zeta \rvert > 1$。若$\sigma(\zeta) = 0$，则$q(\zeta) = 0$；否则令$z = \rho(\zeta)/\sigma(\zeta)$。这时$\zeta$是$\rho - z \sigma$在闭圆盘外的一个根，所以$z \notin \mathcal{S}$，由A-稳定性可得$\operatorname{Re} z > 0$，从而$\operatorname{Re} q(\zeta) = \operatorname{Re} z / \lvert z \rvert^{2} > 0$。因此$q$在$\lvert \zeta \rvert > 1$上全纯，在$\infty$处也全纯，其值为$\beta_k$，且在该点满足$\operatorname{Re} q \ge 0$。

*第二步：在$\zeta = 1$处的展开式。* 由@thm:lmm-order-conditions和$y = e^{t}$，阶数$p$意味着$\rho(e^{h}) - h \sigma(e^{h}) = C_{p + 1} h^{p + 1} + O(h^{p + 2})$。令$h = \log \zeta$，它在$\zeta = 1$附近是$(\zeta - 1) + O((\zeta - 1)^{2})$：
$$ \rho(\zeta) - \log \zeta \, \sigma(\zeta) = C_{p + 1} (\zeta - 1)^{p + 1} + O((\zeta - 1)^{p + 2}) . $$
除以$\rho(\zeta) \log \zeta = \rho'(1) (\zeta - 1)^{2} + O((\zeta - 1)^{3})$，并利用一致性与零稳定性中的$\rho'(1) = \sigma(1) \ne 0$：
$$ q(\zeta) = \frac{1}{\log \zeta} - C (\zeta - 1)^{p - 1} + O((\zeta - 1)^{p}) . $$ {#eq:stf-q-expansion}
$q$ 和 $1/\log \zeta$ 在 1 处都有简单极点，留数为 1，因此它们的差在 1 附近是全纯的，@eq:stf-q-expansion 在 1 的整个邻域内成立。

*第三步：半平面。* 令$\zeta = (w + 1)/(w - 1)$，于是$w = (\zeta + 1)/(\zeta - 1)$。此时$\lvert \zeta \rvert > 1$当且仅当$\lvert w + 1 \rvert > \lvert w - 1 \rvert$，也就是$\operatorname{Re} w > 0$。圆$\lvert \zeta \rvert = 1$变为虚轴，$\zeta = 1$变为$w = \infty$，$\zeta = \infty$变为$w = 1$。令$Q(w) = q((w + 1)/(w - 1))$。由第一步，$Q$在$\operatorname{Re} w > 0$上全纯，$\operatorname{Re} Q \ge 0$，并且它可以连续延拓到虚轴，除了一些例外点$w_j = i \eta_j$，它们来自$\rho$在圆上的根$\zeta_j \ne 1$。在$w = \infty$附近有$\zeta - 1 = 2/(w - 1)$，并且
$$ \log \zeta = \log \frac{1 + 1/w}{1 - 1/w} = 2 \Big( \frac{1}{w} + \frac{1}{3 w^{3}} + \dots \Big) , \qquad \frac{1}{\log \zeta} = \frac{w}{2} - \frac{1}{6 w} + O(w^{-3}) , $$
所以 @eq:stf-q-expansion变为
$$ Q(w) = \frac{w}{2} - \frac{1}{6 w} - C \Big( \frac{2}{w - 1} \Big)^{p - 1} + O(w^{-p}) . $$ {#eq:stf-qw-expansion}

*第4步：轴上的极点。* 每个$\zeta_j$都是$\rho$和$\sigma(\zeta_j) \ne 0$的单根，因此$Q(w) = c_j/(w - w_j) + g_j(w)$在$w_j$附近关于$c_j \ne 0$和$g_j$全纯。对于$w = w_j + \varepsilon e^{i \phi}$，当$\lvert \phi \rvert < \pi/2$成立且$\varepsilon$足够小时，$\operatorname{Re} Q(w) \ge 0$给出$\operatorname{Re} (c_j e^{-i \phi}) \ge -O(\varepsilon)$。当$\varepsilon \to 0$时，对所有$\lvert \phi \rvert < \pi/2$有$\operatorname{Re} (c_j e^{-i \phi}) \ge 0$，这迫使$c_j > 0$。

*第五步：一个实部非负的函数。* 令
$$ k(w) = Q(w) - \frac{w}{2} - \sum_j \frac{c_j}{w - w_j} . $$
它在$\operatorname{Re} w > 0$上全纯，在$\operatorname{Re} w \ge 0$上连续，因为极点已经消去。在虚轴上，$w/2$和每个$c_j/(w - w_j)$都是虚数，所以$\operatorname{Re} k(i y) = \operatorname{Re} Q(i y) \ge 0$。现在假设$p \ge 2$，由@eq:stf-qw-expansion可知，当$\lvert w \rvert \to \infty$时$k(w) \to 0$成立。$k$的实部是调和函数。在$\lvert w \rvert < r$内（位于$\operatorname{Re} w > 0$中）的半圆盘上，它不小于它在边界上的最小值，而随着$r \to \infty$，边界上的最小值趋于一个数$\ge 0$。因此$\operatorname{Re} k \ge 0$在整个半平面上成立。

*第6步：比较。* 对于实数 $x \to \infty$，$Q(x)$是实数，且与 $S = \sum_j c_j \ge 0$一起，
$$ \operatorname{Re} \frac{c_j}{x - i \eta_j} = \frac{c_j x}{x^{2} + \eta_j^{2}} = \frac{c_j}{x} + O(x^{-3}) . $$
所以 @eq:stf-qw-expansion 给出
$$ x \, \operatorname{Re} k(x) \to \begin{cases} -\frac{1}{6} - S & \text{if } p \ge 3 , \\ -\frac{1}{6} - 2 C - S & \text{if } p = 2 . \end{cases} $$
当$p \ge 3$时，极限为负，与第五步矛盾，所以$p \le 2$。当$p = 2$时，极限必须$\ge 0$，所以$C \le -\frac{1}{12} - \frac{1}{2} S \le -\frac{1}{12}$。

对于梯形法，$\rho(\zeta) = \zeta - 1$，$\sigma(\zeta) = \frac{1}{2} (\zeta + 1)$，所以由@eq:lmm-constants和$\sigma(1) = 1$可得$C_3 = \frac{1}{6} - \frac{1}{2} \cdot \frac{1}{2} = -\frac{1}{12}$。
:::

@fig:stf-barrier-proof展示了第三步中的变量替换。单位圆外区域（第一步中给出符号条件的地方）变成右半平面，而圆$\lvert \zeta \rvert = r$变成围绕点$w = 1$的圆，该点是$\zeta = \infty$的像。

::: figure fig:stf-barrier-proof {fig=c1-stf-barrier-proof width=0.95}
映射 $w = (\zeta + 1)/(\zeta - 1)$。(a) $\zeta$平面，其中有单位圆以及圆 $\lvert \zeta \rvert = 1.5$、$2$ 和 $3$；圆盘外部被涂上阴影。(b) $w$平面：单位圆映射为虚轴，圆盘外部映射为 $\operatorname{Re} w > 0$，而 $\lvert \zeta \rvert = r$ 映射为以 $(r^{2} + 1)/(r^{2} - 1)$ 为圆心、半径为 $2 r/(r^{2} - 1)$ 的圆。点 A 到 E 分别对应 $\zeta = -1$、$i$、$-i$、$2$ 和 $-2$。
:::

对于梯形法，$q(\zeta) = (\zeta + 1)/(2 (\zeta - 1)) = w/2$，所以 $Q(w) = w/2$ 恰好成立，且 $k = 0$：这是证明中的极端情况。该证明也表明，@eq:stf-barrier-constant 中等号成立的时候：$S = 0$，因此 $\rho$ 在单位圆上除了 1 没有别的根。

## 阶星

G. Wanner、E. Hairer 和 S. P. Nørsett 在 1978 年发现了一种几何工具，只用几行就能给出这样的屏障 [@wanner1978]。对于稳定性函数为 $R$ 的龙格-库塔方法，**阶星**是集合
$$ A_{+} = \{ z \in \mathbb{C} : \lvert R(z) \rvert > \lvert e^{z} \rvert \} , $$ {#eq:stf-order-star}
连同 $A_{-} = \{ \lvert R(z) \rvert < \lvert e^{z} \rvert \}$。它把该方法与测试方程的精确解比较，而不是与数字 1 比较。有三个事实使它在研究中有用。

1. 在 0 附近，当 $p$ 是精确阶数时，$R(z) e^{-z} = 1 + K z^{p + 1} + O(z^{p + 2})$ 中 $K \ne 0$。所以在 0 处角度为 $\pi/(p + 1)$ 的 $\lvert R e^{-z} \rvert > 1$ 个扇区上 $p + 1$，它们与 $p + 1$ 个属于 $A_{-}$ 的扇区交替出现：阶星有 $2 (p + 1)$ 条臂。
2. $A_{+}$ 的每个有界连通分支都包含 $R$ 的一个极点。如果某个有界分支 $F$ 没有极点，那么 $g = R e^{-z}$ 在 $F$ 的闭包上全纯，边界上 $\lvert g \rvert = 1$，内部 $\lvert g \rvert > 1$，这与最大模原理矛盾。同理，$A_{-}$ 的每个有界分支都包含 $R$ 的一个零点。
3. 在虚轴上 $\lvert e^{z} \rvert = 1$。由 @prop:stf-maximum-principle 可知，该方法是 A-稳定的，当且仅当 $R$ 在 $\mathbb{C}^{-}$ 中没有极点，且 $A_{+}$ 不与虚轴相交。

@fig:stf-order-star 展示了两个阶星。阶数为 2 的梯形法有六条臂在 0 处相交。虚轴是边界的一部分，$A_{+}$ 在右侧唯一的有界分支包含极点 $z = 2$。RK4 的阶数为 4，有十条臂。它的 $R$ 是一个没有极点的多项式，所以由事实 2，$A_{+}$ 的每个分支都无界，并且 $A_{+}$ 在 $\lvert y \rvert > 2 \sqrt{2}$ 处穿过虚轴。

::: figure fig:stf-order-star {fig=c1-stf-order-star width=0.95}
阶星，其中 $A_{+} = \{ \lvert R(z) \rvert > \lvert e^{z} \rvert \}$ 涂了阴影。(a) 梯形法：6 条臂在 0 处相交，$A_{+}$ 从不穿过虚轴，它在右侧的有界部分包含极点 $z = 2$。(b) RK4：10 条臂，且 $A_{+}$ 在 $\lvert \operatorname{Im} z \rvert > 2 \sqrt{2}$ 处穿过虚轴，所以 RK4 不是 A-稳定的。
:::

当该方法是 A-稳定的时，$A_{+}$ 起始伸入右半平面的臂不能穿过虚轴。Wanner、Hairer 和 Nørsett 证明了这些臂位于有界分支中，每个分支都有一个极点。他们通过比较臂和极点的个数，证明了分母次数为 $j$ 的 A-稳定有理函数 $R$ 的阶数满足 $p \le 2 j$。他们还确定了 $e^{z}$ 的哪些 Padé 逼近是 A-稳定的 [@wanner1978]。对于多步法，$\rho - z \sigma$ 的根构成 $z$ 的一个代数函数，有 $k$ 个分支，阶星位于它的黎曼面上。同样的计数再次给出第二个障碍 [@wanner1978；@hairer1996，第 V.4 节]。

::: check chk:stf-second-barrier
1. 由$\rho(\zeta) = \zeta^{2} - \frac{4}{3} \zeta + \frac{1}{3}$和$\sigma(\zeta) = \frac{2}{3} \zeta^{2}$计算BDF2的方法误差常数，并与@eq:stf-barrier-constant进行比较。
2. 求$\zeta = 3$和$\zeta = e^{i \pi/3}$在$w = (\zeta + 1)/(\zeta - 1)$下的像。
3. 隐式欧拉法的阶星有多少条臂？$R$的极点在何处？
:::
