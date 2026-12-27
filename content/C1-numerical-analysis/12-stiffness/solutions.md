---
title: 答案与解法
---

## 自我检测

::: answer chk:stf-stiffness
1. 显式欧拉法把误差乘以$1 - 1000 h$，因此它在$h \le 2 \cdot 10^{-3}$时稳定。隐式欧拉法把误差乘以$1/(1 + 1000 h)$，因此对所有$h > 0$都稳定。
2. $(-0.04 y_1 + 10^{4} y_2 y_3) + (0.04 y_1 - 10^{4} y_2 y_3 - 3 \cdot 10^{7} y_2^{2}) + 3 \cdot 10^{7} y_2^{2} = 0$，所以$y_1 + y_2 + y_3$是常数。
3. $h \le 2.8 \cdot 10^{-6}$，所以大约需要$100/(2.8 \cdot 10^{-6}) \approx 3.6 \cdot 10^{7}$步，但慢分量只需要很少的步数。
:::

::: answer chk:stf-regions
1. $A = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ 和 $b = (\frac{1}{2}, \frac{1}{2})$，所以 $(I - z A)^{-1} \mathbb{1} = (1, 1 + z)$ 和 $R(z) = 1 + z (1 + \frac{1}{2} z) = 1 + z + \frac{1}{2} z^{2}$。
2. $\lvert 1 + (-1 + i) \rvert = \lvert i \rvert = 1$，所以$z = -1 + i$位于该区域的边界上，也在该区域内。对RK4，$R(-2.5) = 0.648$，所以$-2.5$位于该区域内。
3. 当$\Delta x = 1/41$时，模最大的特征值为$-4 \cdot 41^{2} \sin^{2} (40 \pi/82) \approx -6714$，所以$h \le 2.79/6714 \approx 4.15 \cdot 10^{-4}$。把$\Delta x$减半，步长约缩小为原来的四分之一。
:::

::: answer chk:stf-multistep-regions
1. $\rho(\zeta) = \zeta - 1$和$\sigma(\zeta) = \frac{1}{2} (\zeta + 1)$，所以$\rho - z \sigma = (1 - \frac{1}{2} z) \zeta - (1 + \frac{1}{2} z)$。它的根是$\zeta = (1 + \frac{1}{2} z)/(1 - \frac{1}{2} z)$，即该方法的$R(z)$。
2. 由$\zeta = i$：$\rho(i) = -1 - i$和$\sigma(i) = \frac{1}{2} (3 i - 1)$，得$z = 2 (-1 - i)/(-1 + 3 i) = -0.4 + 0.8 i$。
3. 当$z = 3$时，$\rho - z \sigma$的根满足$\zeta^{2} + \frac{4}{3} \zeta - \frac{1}{3} = 0$，它们是$0.215$和$-1.549$。当$z = 5$时，根满足$7 \zeta^{2} + 4 \zeta - 1 = 0$，它们是$0.188$和$-0.760$。BDF2的不稳定集在实轴上达到4，因此3在其中，5不在其中。
:::

::: answer chk:stf-a-stability
1. $\lvert R(i y) \rvert = 1/\sqrt{1 + y^{2}} \le 1$。由于当$\operatorname{Re} z \le 0$时$\lvert 1 - z \rvert \ge 1$，所以该方法是 A-稳定的；又因为当$z \to \infty$时$R(z) \to 0$，所以它是 L-稳定的。
2. 对$y' = \lambda y$，该方法给出$y_1 = y_0 + (1 - \theta) z y_0 + \theta z y_1$，所以对给定的$R$有$y_1 = R(z) y_0$。于是$R(\infty) = -(1 - \theta)/\theta$，它在$\theta = 1$时为0，在$\theta = \frac{1}{2}$时为$-1$。
3. 不对。角BDF5为$51.84°$，且$\lvert \arg (1 - 100 i) \rvert = 89.4°$，因此$h \lambda$离开该扇区。根的计算表明，对于$h$约在$[0.0078, 0.093]$时，BDF5在此对上是不稳定的。特征值$-10^{4}$对任何$h$均无影响。
:::

::: answer chk:stf-second-barrier
1. 由@eq:lmm-constants，取$\alpha = (\frac{1}{3}, -\frac{4}{3}, 1)$和$\beta = (0, 0, \frac{2}{3})$：$C_3 = \frac{1}{6} (-\frac{4}{3} + 8) - \frac{1}{2} \cdot \frac{8}{3} = \frac{10}{9} - \frac{4}{3} = -\frac{2}{9}$。当$\sigma(1) = \frac{2}{3}$时，误差常数为$C = -\frac{1}{3} \le -\frac{1}{12}$，是梯形法的四倍。
2. $\zeta = 3$趋近于$w = 4/2 = 2$。对于$\zeta = e^{i \phi}$、$w = -i \cot (\phi/2)$，所以$\zeta = e^{i \pi/3}$趋近于$w = -i \sqrt{3}$，在虚轴上。
3. 隐式欧拉法的阶为1，因此$2 (p + 1) = 4$在0处相交。$R(z) = 1/(1 - z)$的极点在$z = 1$，位于$A_{+}$的有界部分。
:::

::: answer chk:stf-implicit-rk
1. $\ell_1 = 1$，所以$a_{11} = \theta$，$b_1 = 1$和$c_1 = \theta$：$k = f(t_0 + \theta h, y_0 + \theta h k)$和$y_1 = y_0 + h k$。
2. $M(\tau) = \tau^{2} - \frac{4}{3} \tau + \frac{1}{3}$、$M' = 2 \tau - \frac{4}{3}$和$M'' = 2$。所以$D(z) = \frac{1}{3} z^{2} - \frac{4}{3} z + 2$和$N(z) = 0 \cdot z^{2} + \frac{2}{3} z + 2$，以及$N/D = (1 + \frac{1}{3} z)/(1 - \frac{2}{3} z + \frac{1}{6} z^{2})$。
3. 三个阶段，每个阶段有三个分量：共九个未知数。矩阵$I - h A \otimes J$的尺寸为$9 \times 9$。
:::

::: answer chk:stf-milestone
1. 阶数为3的A-稳定三步法被排除。A($80°$)-稳定的方法则没有：因为BDF3是A($86.03°$)-稳定的。龙格-库塔方法也没有被排除：该屏障针对多步法，而三阶段的高斯方法阶数为6且A-稳定。
2. BDF2每步求解一个规模为$n$的方程组，并用过去的值代替阶段，因此每步约需2.5次计算。其阶数为2，因此在容差$10^{-6}$下，它的步长必须比5阶Radau IIA的步长小得多。
3. 控制器在估计值较小时增加$h$，直到$h \lambda$离开最快特征值所在的区域。此时快分量增长，估计值拒绝该步长。同时，最快特征值沿解的变化而变化，因此最稳定步长也随之改变，控制器通过试错再次找到它。
:::

## 习题

::: solution exr:stf-three-r
显式欧拉法：$y_1 = (1 + z) y_0$；当$A = 0$时，由$b = 1$、@eq:stf-stability-function得$1 + z$。隐式欧拉法：$y_1 = y_0 + z y_1$，所以$R = 1/(1 - z)$；当$A = 1$时，由$b = 1$得$1 + z/(1 - z) = 1/(1 - z)$。梯形法：$y_1 = y_0 + \frac{1}{2} z (y_0 + y_1)$，所以$R = (1 + \frac{1}{2} z)/(1 - \frac{1}{2} z)$。它的表为$c = (0, 1)$，其中$(0, 0)$和$(\frac{1}{2}, \frac{1}{2})$两行在$A$中，且$b = (\frac{1}{2}, \frac{1}{2})$。于是$\det (I - z A) = 1 - \frac{1}{2} z$，以及$\det (I - z A + z \mathbb{1} b^{T}) = 1 + \frac{1}{2} z$。
:::

::: solution exr:stf-euler-step
这个因子是$R = 1 - 100 h$。它对$0 < h \le 0.02$满足$\lvert R \rvert \le 1$，对$h \le 0.01$满足$R \ge 0$。当$0.01 < h \le 0.02$时，数值解虽然衰减，但每步都变号，而精确解从不如此。
:::

::: solution exr:stf-ab2-poly
AB2 具有 $\rho(\zeta) = \zeta^{2} - \zeta$ 和 $\sigma(\zeta) = \frac{1}{2} (3 \zeta - 1)$，因此稳定性多项式为 $\zeta^{2} - (1 + \frac{3}{2} z) \zeta + \frac{1}{2} z$。对于 $z = -1$，其为 $\zeta^{2} + \frac{1}{2} \zeta - \frac{1}{2} = (\zeta + 1)(\zeta - \frac{1}{2})$，根为 $-1$ 和 $\frac{1}{2}$。根 $-1$ 是单根且位于圆上，因此解保持有界，且 $z = -1$ 位于该区域内。它是 AB2 稳定区间 $[-1, 0]$ 的左端点。
:::

::: solution exr:stf-midpoint
显式中点法有$R(z) = 1 + z + \frac{1}{2} z^{2}$，它是多项式。由@thm:stf-explicit-not-a-stable可知它A-不稳定；例如$R(-3) = 2.5$。隐式中点法对测试方程给出$y_1 = y_0 + \frac{1}{2} z (y_0 + y_1)$，与梯形法相同的$R$。因此由@prop:stf-trapezoid-a-stable可知它A-稳定。
:::

::: solution exr:stf-rk4-r
对RK4的各阶段，$(I - z A)^{-1} \mathbb{1} = (1, \; 1 + \frac{1}{2} z, \; 1 + \frac{1}{2} z + \frac{1}{4} z^{2}, \; 1 + z + \frac{1}{2} z^{2} + \frac{1}{4} z^{3})$。当$b = \frac{1}{6} (1, 2, 2, 1)$时，$b^{T} (I - z A)^{-1} \mathbb{1} = 1 + \frac{1}{2} z + \frac{1}{6} z^{2} + \frac{1}{24} z^{3}$，所以
$$ R(z) = 1 + z + \frac{z^{2}}{2} + \frac{z^{3}}{6} + \frac{z^{4}}{24} . $$
$R(x) + 1$没有实根，所以在实轴上条件是$R(x) \le 1$。方程$R(x) = 1$即$x (1 + \frac{1}{2} x + \frac{1}{6} x^{2} + \frac{1}{24} x^{3}) = 0$，其三次因式有实根$x = -2.785$。所以区间是$[-2.785, 0]$。
:::

::: solution exr:stf-trapezoid-l
A-稳定性由@prop:stf-trapezoid-a-stable给出。当$z \to -\infty$时，$R(z) = (1 + \frac{1}{2} z)/(1 - \frac{1}{2} z) \to -1 \ne 0$，所以该方法不是L-稳定。当$h \lambda = -1000$时，$R = -499/501 = -0.996$。前五步的误差$y_n - \cos t_n$为$-0.996$、$0.992$、$-0.988$、$0.984$、$-0.980$。精确误差每步衰减因子为$e^{-1000}$，而计算的误差每步变号，只缩小$0.4 \%$。
:::

::: solution exr:stf-am1-locus
$\rho(\zeta) = \zeta - 1$和$\sigma(\zeta) = \zeta$，所以$z(\theta) = (e^{i \theta} - 1)/e^{i \theta} = 1 - e^{-i \theta}$。这是圆$\lvert z - 1 \rvert = 1$。$\rho - z \sigma$的根是$\zeta = 1/(1 - z)$，且$\lvert \zeta \rvert \le 1$当且仅当$\lvert 1 - z \rvert \ge 1$。因此该区域是圆的外部，包含圆本身。
:::

::: solution exr:stf-bdf2-a-stable
$\rho(\zeta)/\sigma(\zeta) = \frac{3}{2} (1 - \frac{4}{3} \zeta^{-1} + \frac{1}{3} \zeta^{-2})$。当$\zeta = e^{i \theta}$时，
$$ \operatorname{Re} z(\theta) = \tfrac{3}{2} \big( 1 - \tfrac{4}{3} \cos \theta + \tfrac{1}{3} \cos 2 \theta \big) = \tfrac{3}{2} \cdot \tfrac{2}{3} \big( 1 - 2 \cos \theta + \cos^{2} \theta \big) = (1 - \cos \theta)^{2} . $$
所以该轨迹位于$\operatorname{Re} z \ge 0$内，且只在$z = 0$处与虚轴相交。集合$\{ \operatorname{Re} z \le 0 \} \setminus \{ 0 \}$连通且不与轨迹相交，因此它位于一个分支$G$中，而$z_\infty = \frac{3}{2}$不在其中。当$z = -1$时，多项式$5 \zeta^{2} - 4 \zeta + 1$的根为$0.4 \pm 0.2 i$，位于圆盘内。由@prop:stf-boundary-locus可知，整个$G$都在该区域内。由零稳定性，$z = 0$也在其中，因此BDF2是A-稳定的。
:::

::: solution exr:stf-gauss-one
当$s = 1$时，$M(\tau) = \tau - c_1$必须满足$\int_0^{1} M \, d\tau = \frac{1}{2} - c_1 = 0$，所以$c_1 = \frac{1}{2}$。于是$a_{11} = \int_0^{1/2} 1 \, d\tau = \frac{1}{2}$和$b_1 = 1$。该步为$k = f(t_0 + \frac{1}{2} h, y_0 + \frac{1}{2} h k)$，$y_1 = y_0 + h k$。因为$y_0 + \frac{1}{2} h k = \frac{1}{2} (y_0 + y_1)$，这就是隐式中点法。它的阶数为$2 s = 2$。
:::

::: solution exr:stf-rk4-robertson
用$f_1 = -0.04 y_1 + 10^{4} y_2 y_3$、$f_2 = 0.04 y_1 - 10^{4} y_2 y_3 - 3 \cdot 10^{7} y_2^{2}$和$f_3 = 3 \cdot 10^{7} y_2^{2}$。
$$ J = \begin{bmatrix} -0.04 & 10^{4} y_3 & 10^{4} y_2 \\ 0.04 & -10^{4} y_3 - 6 \cdot 10^{7} y_2 & -10^{4} y_2 \\ 0 & 6 \cdot 10^{7} y_2 & 0 \end{bmatrix} \approx \begin{bmatrix} -0.04 & 2842 & 0.092 \\ 0.04 & -3393 & -0.092 \\ 0 & 551 & 0 \end{bmatrix} . $$
列的和为0，所以0是一个特征值。另外两个特征值是$-0.0214$和$-3393$。RK4需要$3393 h \le 2.785$，因此需要$h \le 8.2 \cdot 10^{-4}$，步长约为$4.9 \cdot 10^{4}$（取在$[0, 40]$上）。这与Dormand-Prince方法的36140步在量级上一致，该方法的区间达到$-3.31$。
:::

::: solution exr:stf-robertson-compute
在服务器3上，绝对容差为$10^{-4}$倍的相对容差：

| 解算器 | 相对误差容限 | 步数 | 评估次数 | 被拒绝的步数 |
| --- | --- | --- | --- | --- |
| 兰兰IIA | $10^{-6}$ | 23 | 1026 | 0 |
| 兰兰IIA | $10^{-8}$ | 35 | 1407 | 0 |
| BDF2 方法 | $10^{-6}$ | 393 | 987 | 3 |
| BDF2 方法 | $10^{-8}$ | 1747 | 3498 | 3 |
| 兰兰-普林斯 | $10^{-6}$ | 36140 | 296305 | 13244 |

阶数为$p$的方法控制的局部误差大小为$h^{p + 1}$，因此$h$的尺度约为$\mathrm{tol}^{1/(p + 1)}$。对于BDF2，容差中的因子100预示着步数变为$100^{1/3} = 4.6$倍，而步数实际增加$4.4$。对于Radau IIA方法，它预示着$100^{1/6} = 2.2$，而步数实际增加$1.5$。步数这样少时，起始点和控制器对$h$增长的限制在很大程度上决定了这些步数。
:::

::: hint exr:stf-explicit-bound
$R$是次数不超过$s$的多项式，满足$R(0) = 1$和$R'(0) = 1$。令$P(t) = R(\frac{1}{2} \beta (t - 1))$，则在$[-1, 1]$上有$\lvert P \rvert \le 1$，且$P'(1) = \frac{1}{2} \beta$成立。马尔科夫不等式指出，在$[-1, 1]$上有$\lvert P'(t) \rvert \le s^{2} \max_{[-1, 1]} \lvert P \rvert$。对于多项式$T_s(1 + z/s^{2})$，用$T_s(1) = 1$和$T_s'(1) = s^{2}$。
:::

::: hint exr:stf-pade
$N$和$D$在@eq:stf-mnd中次数都不超过$s$，而由@thm:stf-collocation-order可得$R(z) - e^{z} = O(z^{s + r + 1})$。次数为$k$和$j$的Padé逼近，是唯一具有这些次数、且与$e^{z}$相差为$z^{k + j}$阶的有理函数。对高斯方法，有$r = s$。对Radau IIA方法，有$M(1) = 0$，因此$N$的次数不超过$s - 1$，且有$r = s - 1$。
:::

::: hint exr:stf-barrier-two
由$C_0 = \dots = C_3 = 0$与$\alpha_2 = 1$可推出这一族方法。当$-1 \le a < 1$时，它是零稳定的。按步骤3的（设置），取$\zeta = (w + 1)/(w - 1)$，并设$b = (1 + a)/(1 - a) \ge 0$。简单计算可得，
$$ Q(w) = \frac{\sigma}{\rho} = \frac{w}{2} - \frac{1}{6 (w + b)} . $$
对于小的实数$w > 0$，有$Q(w) < 0$。这与步骤1矛盾。
:::

::: hint exr:stf-bdf3-angle
对于BDF$k$，有$\rho(\zeta)/\sigma(\zeta) = \sum_{j = 1}^{k} \frac{1}{j} (1 - \zeta^{-1})^{j}$。在$\theta \in (0, \pi]$的细网格上计算$z(\theta)$，只保留满足$\operatorname{Re} z < 0$的点，这些点出现在$\theta < 1.318$的情形下，并取最小的$\lvert \arg(-z) \rvert$。你应当发现在$\theta \approx 53.8°$处有$\alpha = 86.03°$，其中$z \approx -0.076 + 1.097 i$。
:::

::: hint exr:stf-dahlquist
两个证明都从单位圆外$\operatorname{Re} (\sigma/\rho)$的符号出发。注意找出在步骤5中起最大值原理作用的那一步，以及圆上极点的处理方式。
:::

::: hint exr:stf-order-stars
对于$R(z) = 1/(1 - z + \frac{1}{2} z^{2} - \frac{1}{6} z^{3})$，阶数为3，因此有8条臂在0点相交。在虚轴上，$\lvert 1/R(i y) \rvert^{2} = 1 - \frac{1}{12} y^{4} + \frac{1}{36} y^{6}$，它在$y^{2} = 2$附近小于1。因此$A_{+}$在这里与虚轴相交。把这一相交情况与三个极点处的臂数作比较。
:::
