---
title: 答案与解法
---

## 自我检测

::: answer chk:nle-brackets
1. 经过$(1, -1)$和$(2, 2)$的弦与x轴交于$x = 2 - 2/3 = 4/3$。由于$f(4/3) = -2/9 < 0$，新的区间是$[4/3, 2]$。
2. 弦位于凸函数图像上方，因此其零点在根的左侧，即$f < 0$。左端点移动，右端点不动。
3. 区间检验：根在区间内，因此区间长度是误差的上界。
:::

::: answer chk:nle-fixed-point
1. $g'(x) = -2/x^2$，所以$g'(\sqrt{2}) = -1$。从$x_0 = 1$出发，各点为$1, 2, 1, 2, \dots$，构成一个循环。
2. $\Delta x_0 = -1/2$和$\Delta^2 x_0 = 1/4$，所以$\hat{x}_0 = 1 - (1/4)/(1/4) = 0$，这就是极限。
3. 它用差商代替$f'$，所取的点与$p$的距离随误差一起缩小，因此差商足够快地变得精确。@exr:nle-aitken-secant说明了它与割线法的联系。
:::

::: answer chk:nle-newton
1. $x_1 = 2 - 2/4 = 1.5$ 和 $x_2 = 1.5 - 0.25/3 = 17/12 \approx 1.41667$。
2. $1 - a x_n (2 - a x_n) = 1 - 2 a x_n + a^2 x_n^2 = (1 - a x_n)^2$.
3. 收敛阶为$1/2$。用$x - 2 f(x)/f'(x)$这一步可以恢复二阶收敛。
:::

::: answer chk:nle-secant
1. $f(1) = -1$ 和 $f(2) = 2$，所以 $x_2 = 2 - 2 \cdot 1/3 = 4/3$。
2. $F_{11} = 144$。经过十一步后，误差上界为$\delta^{144}$，例如当$\delta = 1/2$时，上界为$2^{-144}$。
3. 当$\theta = 1 > 0.44$时，用割线法。
:::

::: answer chk:nle-brent
1. 利用$(a, f_a) = (0, -1)$、$(b, f_b) = (1, 1)$和$(c, f_c) = (2, 5)$，@eq:nle-iqi得到$0 + 5/8 - 1/12 = 13/24 \approx 0.542$。
2. $a$和$b$可能位于根的同一侧。点$c$保持符号变化，因此总能进行二分。
3. 当$a = c$时，只有两个不同的点是已知的：一个在开始时，一个在二分之后。
:::

::: answer chk:nle-polynomials
1. $q = 1, 1, -1, -6$ 和 $d = 0, 1, 2, 1$，所以 $p(1) = -6$ 和 $p'(1) = 1$。
2. 前向：$b_2 = 1$，$b_1 = -6 + 1 = -5$，$b_0 = 11 - 5 = 6$。后向：$b_0 = 6$，$b_1 = (6 - 11)/1 = -5$，$b_2 = (-5 + 6)/1 = 1$。两者均得$x^2 - 5x + 6$。
3. 矩阵的行是$(0, -2)$和$(1, 3)$。它的特征多项式是$\lambda^2 - 3\lambda + 2 = (\lambda - 1)(\lambda - 2)$。
:::

::: answer chk:nle-systems
1. $J_{\mathbf{f}}$有行$(y, x)$和$(1, -1)$。在$(2, 1)$、$\mathbf{f} = (1, 1)$和$s_1 + 2 s_2 = -1$处，$s_1 - s_2 = -1$给出$\mathbf{s} = (-1, 0)$。该步骤落在根$(1, 1)$上。
2. 该半径使$J_{\mathbf{f}}$在整个球上可逆，且满足$\lVert J_{\mathbf{f}}^{-1} \rVert \le 2\beta$，并使误差在第一步就缩小。
3. 第一步之后，它保留雅可比矩阵和分解的结果，但失去了二次收敛：它是线性收敛的。
:::

## 习题

::: solution exr:nle-by-hand
1. 中点分别是 $1.5$、$1.25$ 和 $1.375$，误差为 $0.175$、$-0.075$ 和 $0.050$。
2. 两者都得到$1.16667$和$1.25311$，因为割线法接连两步都使用区间的两个端点。接着，试位法得到$1.29344$，误差为$-0.031$，割线法得到$1.33721$，误差为$0.012$。
3. $1.347826$、$1.325200$和$1.3247182$，误差分别为$2.3 \cdot 10^{-2}$、$4.8 \cdot 10^{-4}$和$2.2 \cdot 10^{-7}$。
:::

::: solution exr:nle-half-plus
不动点是$p = \sqrt{2}$。$g'(x) = 1/2 - 1/x^2$在该点为零，而$g''(x) = 2/x^3$不为零，因此由@thm:nle-fixed-point-order，阶为2，常数为$g''(p)/2 = 1/(2\sqrt{2}) \approx 0.354$。这是求$x^2 - 2$的牛顿法。
:::

::: solution exr:nle-reciprocal
1. $f'(x) = -1/x^2$，所以 $x - f/f' = x + x^2 (1/x - a) = x(2 - ax)$。
2. $r_n = r_0^{2^n}$趋于0当且仅当$\lvert r_0 \rvert < 1$，即$0 < x_0 < 2/a$。
3. $r_0 = 0.1$，且$x_1 = 0.33$、$x_2 = 0.3333$、$x_3 = 0.33333333$，其中$r_3 = 10^{-8}$。
:::

::: solution exr:nle-stopping
残差检验会接受满足$\lvert x - 1 \rvert < 10^{-1.2} \approx 0.063$的每一个$x$。由@prop:nle-multiple-root，牛顿法是线性收敛的，收敛因子为$9/10$，因此误差约为步长的9倍。区间检验无法开始，因为$f \ge 0$不变号。
:::

::: solution exr:nle-falsi-sqrt2
1. 从$[1, 2]$出发，弦法给出$4/3$，此时$f = -2/9$；然后给出$2 - 2 (2/3)/(20/9) = 7/5$，此时$f = -1/25$；再给出$2 - 2 (3/5)/(51/25) = 24/17$。
2. $f'(p)(2 - p)/f(2) = 2\sqrt{2}(2 - \sqrt{2})/2 = 2\sqrt{2} - 2$，所以收敛因子是$3 - 2\sqrt{2}$。误差$-0.0809$、$-0.0142$、$-0.00245$的比值分别为$0.176$和$0.172$。
:::

::: solution exr:nle-aitken-secant
1. $f(x_n) = \Delta x_n$和$f(x_{n + 1}) = \Delta x_{n + 1}$，所以割线步为$x_{n + 1} - \Delta x_{n + 1} \Delta x_n / \Delta^2 x_n$。它与$\hat{x}_n$之差为$\Delta x_n - \Delta x_n (\Delta x_{n + 1} - \Delta x_n)/\Delta^2 x_n = 0$。
2. $\Delta x_n = -1/((n + 1)(n + 2))$和$\Delta^2 x_n = 2/((n + 1)(n + 2)(n + 3))$给出$\hat{x}_n = 1/(2(n + 2))$。比值$e_{n + 1}/e_n$趋于$C = 1$，这是命题所排除的。
:::

::: solution exr:nle-triple
1. $f/f' = (x - 1)/3$，所以 $x - f/f' - 1 = \frac{2}{3}(x - 1)$，和 $x - 3f/f' = 1$。
2. $(m - 1)/m = 0.75$给出$m = 4$。
:::

::: solution exr:nle-cos-forms
$\lvert g_1'(p) \rvert = \sin p = 0.674$。由于$\sqrt{1 - p^2} = \sin p$，$\lvert g_2'(p) \rvert = 1/\sin p = 1.485 > 1$，所以$g_2$远离$p$。$\lvert g_3'(p) \rvert = (1 - \sin p)/2 = 0.163$。形式$g_1$和$g_3$均收敛，其中$g_3$最快。
:::

::: solution exr:nle-system-circle
在$(2, 0)$处，$\mathbf{f} = (2, 2)$，而$J_{\mathbf{f}}$的行是$(4, 0)$和$(1, -1)$，所以$\mathbf{x}_1 = (1.5, 1.5)$。在对角线上，该方法就是求解$2t^2 - 2$的牛顿法：$\mathbf{x}_2 = (13/12, 13/12)$和$\mathbf{x}_3 = (1.003205, 1.003205)$。误差$0.5$、$0.0833$、$0.0032$、$5.1 \cdot 10^{-6}$的比值$e_{n + 1}/e_n^2$依次为$0.33$、$0.46$、$0.50$。
:::

::: solution exr:nle-cost-digits
牛顿法使有效数字翻倍：用4步达到$1, 2, 4, 8, 16$，代价为$4(1 + \theta)$，即$5$或$8$。割线法以最近两步的有效数字之和作为下一精度：$1, 1, 2, 3, 5, 8, 13, 21$用6步达到，代价为6。如@eq:nle-cost所说，当$\theta = 0.25$时牛顿法更优，当$\theta = 1$时牛顿法不占优。
:::

::: hint exr:nle-secant-full
设$\rho_n = \lvert e_{n + 1} \rvert / \lvert e_n \rvert^\phi$，$c_n = e_{n + 1}/(e_n e_{n - 1}) \to C$。利用$\phi^2 = \phi + 1$证明$\rho_n = \lvert c_n \rvert \rho_{n - 1}^{-1/\phi}$。然后$\log \rho_n$满足一个公比为$-1/\phi$的线性递推关系，并趋于$\log \lvert C \rvert / (1 + 1/\phi) = \log \lvert C \rvert / \phi$。
:::

::: hint exr:nle-halley
证明哈利步就是函数$h = f/\sqrt{\lvert f' \rvert}$的牛顿步，并证明$h''(p) = 0$成立。于是把@thm:nle-newton-local的第1部分用于$h$，即得$e_{n + 1} = O(e_n^3)$。
:::

::: hint exr:nle-convex-everywhere
切线位于图形下方，因此对每一个$x_0$，都有$f(x_1) \ge 0$和$x_1 \ge p$。从那时起，@prop:nle-newton-convex成立。对于$f(x) = e^x - 2$和$x_0 = -5$，我们得到$x_1 = 2e^5 - 6 \approx 290.8$。
:::

::: hint exr:nle-double-condition
泰勒定理给出$p(x) - \varepsilon = \tfrac12 p''(r) (x - r)^2 + O(\lvert x - r \rvert^3) - \varepsilon$。系数中的相对误差$u$造成的影响相当于$\varepsilon \approx u \sum \lvert a_i r^i \rvert$，因此根误差的量级为$\sqrt{u}$，约为$10^{-8}$。
:::

::: hint exr:nle-basins-four
对于$z = t(1 + i)$，牛顿步给出$(1 + i)(12 t^4 - 1)/(16 t^3)$，同样在对角线上；而那里没有1的四次方根。
:::
