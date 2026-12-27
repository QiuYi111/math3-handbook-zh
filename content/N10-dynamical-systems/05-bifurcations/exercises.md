---
title: 练习
---

::: exercise exr:bif-fold-flow {level=1}
设$x' = \mu - \cosh x$。

1. 求每个$\mu$的平衡点及其稳定性。
2. 检查@prop:foe-saddle-node在$(x, \mu) = (0, 1)$处的条件。
3. 绘制$(\mu, x)$平面上的分岔图。
:::

::: exercise exr:bif-transcritical-flow {level=1}
设$x' = x(\mu - x)(1 + x)$。

1. 求当$\mu$较小时，靠近$0$的平衡点，并求它们的特征值。
2. 检查$(0, 0)$处的条件@eq:bif-transcritical-test，并比较分支$q(\mu)$及其斜率与@prop:bif-transcritical。
3. 哪一个平衡点对$\mu < 0$是吸引的，哪一个对$\mu > 0$是吸引的？
:::

::: exercise exr:bif-logistic-multiplier {level=1}
对于逻辑斯蒂映射$f_\mu(x) = \mu x(1 - x)$，其中$\mu > 0$：

1. 求固定点$0$和$p_\mu = 1 - 1/\mu$的乘子。
2. 对于哪些$\mu$，每个不动点都是吸引的？
3. 在$\mu$取哪些值时，乘子等于$1$或$-1$？此时本章中的哪种分岔会发生？
:::

::: exercise exr:bif-brusselator {level=1}
对于@ex:bif-brusselator中的布鲁塞尔模型：

1. 验证$(A, B/A)$是唯一的平衡点，并计算$J$在该点处的迹和行列式。
2. 证明特征值在$B = 1 + A^2$处穿越虚轴，此时$\alpha'(B_c) = \frac12$，且$\omega = A$。
3. 使用$a = -(A^2 + 2)/(8A^2)$，求出在坐标$(X, Y)$中，由@thm:bif-hopf预测的$A = 1$和$B = 2.03$的半径。
:::

::: exercise exr:bif-normal-form-cubic {level=2}
1. 设$f(x) = x + ax^2 + bx^3 + O(x^4)$。证明变量替换$x = y + cy^2$对每个$c$都得到$g(y) = y + ay^2 + by^3 + O(y^4)$，因此$2$次和$3$次项的系数无法通过这种方式改变。
2. 对于族$x \mapsto x + \mu + x^2 + x^3$，证明靠近$0$的不动点是方程$\mu = -x^2(1 + x)$的解。
3. 对$x > -1$令$y = x\sqrt{1 + x}$。证明不动点变为$\mu = -y^2$，即正规形$y \mapsto y + \mu + y^2$的不动点，并且$y$在$0$附近关于$x$是递增的。
:::

::: exercise exr:bif-lyapunov-system {level=2}
计算@eq:bif-lyapunov-coefficient的第一个李雅普诺夫系数。

1. $x' = -y + x^2$, $y' = x + x^2$;
2. $u' = y$，$y' = -u - u^2 + uy$，将其化为形式@eq:bif-hopf-coordinates后。

对于第一个系统，@alg:bif-lyapunov-coefficient给出$a = -0.25$，在其函数`Normal`的坐标中，从$(0.01, 0)$出发绕一圈后的位移约为$-1.56 \cdot 10^{-6}$。将此与@eq:bif-hopf-displacement比较。
:::

::: exercise exr:bif-flip-cubic {level=2}
设 $f(x, \mu) = -(1 + \mu)x + x^3$。

1. 计算@eq:bif-flip-coefficient中的$\lambda(\mu)$和$c$。在$\mu = 0$的哪一侧，@thm:bif-flip预测出现周期为$2$的周期轨道？它是吸引的吗？
2. 通过求解$f(x) = -x$精确求出该周期轨道。
3. 证明其乘子为$(2\mu - 1)^2$，并与@eq:bif-flip-multiplier比较。对于哪些$\mu > 0$，该周期轨道是吸引的？
:::

::: exercise exr:bif-snic-integral {level=2}
设$\theta' = \mu - \sin^3\theta$在圆上。

1. 证明$|\mu| \le 1$时存在平衡点，而$\mu > 1$时没有平衡点，并且当$\mu = 1$时，两个平衡点在$\theta = \pi/2$处相遇。
2. 在$\theta = \pi/2$附近将$\sin^3\theta$展开至二阶。
3. 利用@prop:bif-snic-period之后的论证，求出常数$C$，使得当$\mu \to 1^+$时$T(\mu)\sqrt{\mu - 1} \to C$。
:::

::: exercise exr:bif-henon-flip {level=2}
对于具有 $0 < b < 1$ 和 $a > 0$ 的亨诺映射 $(x, y) \mapsto (1 - ax^2 + y, \, bx)$，考虑满足 $x > 0$（@ex:bif-henon-fold）的不动点。

1. 证明不动点$(x, bx)$处雅可比矩阵的特征多项式为$\lambda^2 + 2ax\lambda - b$。
2. 证明$-1$是乘子当且仅当$x = (1 - b)/(2a)$，且这种情况发生在$a_1 = \frac34 (1 - b)^2$。
3. 求$a_1$，以及当$b = 0.3$时的不动点和第二个乘子。
:::

::: exercise exr:bif-delayed-logistic {level=2}
对于@ex:bif-delayed-logistic中的延迟逻辑斯蒂映射$(x, y) \mapsto (y, \mu y(1 - x))$：

1. 求不动点$(0, 0)$处的乘子。对于哪些$\mu > 0$，它是吸引的？
2. 证明当$1 < \mu \le \frac54$时，$(p, p)$处的乘子为实数，并且位于$(0, 1)$中。
3. 求当$\mu = 2$时乘子的辐角，以及当$\mu = 2.1$时它们的模。
:::

::: exercise exr:bif-subcritical-radii {level=2}
对于模型 @eq:bif-subcritical-model：

1. 求当$-\frac14 < \mu < 0$时和当$\mu > 0$时周期轨道的半径。
2. 根据$\mu r + r^3 - r^5$关于$r$的导数的符号，判断每个平衡点的稳定性。
3. 证明该导数在折点处为零，此时$\mu = -\frac14$，$r = 1/\sqrt2$。
:::

::: exercise exr:bif-ns-model {level=2}
设$f_\mu(z) = e^{i\theta_0} z (1 + \mu - |z|^2)$在$\mathbb{C}$上，其中$\theta_0$固定。

1. 将$f_\mu$化为极坐标形式。
2. 证明当$0 < \mu \le \frac12$时，圆$|z| = \sqrt\mu$是不变的，且每个满足$0 < |z| < 1$的$z$的轨道都趋于它。证明当$-1 < \mu \le 0$时，满足$0 < |z| < \sqrt{1 + \mu}$的轨道都趋于$0$。
3. $f_\mu$在圆上的旋转数是多少？它在圆上何时有周期轨道？
:::

::: exercise exr:bif-pitchfork-theorem {level=3}
设$f(x, \mu)$是$\mathbb{R}$上的$C^5$族，满足$f(-x, \mu) = -f(x, \mu)$，并假设$f_x(0, 0) = 0$、$f_{x\mu}(0, 0) \ne 0$和$f_{xxx}(0, 0) \ne 0$。

1. 证明$h(x, \mu) = f(x, \mu)/x$可延拓为$C^4$函数，关于$x$为偶函数，并且满足$h(0, 0) = 0$、$h_\mu(0, 0) = f_{x\mu}(0, 0)$和$h_{xx}(0, 0) = \frac13 f_{xxx}(0, 0)$。
2. 证明在$(0, 0)$附近，$x' = f(x, \mu)$的平衡点除$0$外，都位于曲线$\mu = m(x)$上，且
$$ m(x) = -\frac{f_{xxx}(0, 0)}{6 f_{x\mu}(0, 0)} x^2 + O(x^4) . $$
3. 推出：在$0$的一侧，对$\mu$除$0$外有两个平衡点$\pm x(\mu)$，满足$x(\mu)^2 = -6 f_{x\mu} \mu / f_{xxx} \, (1 + o(1))$；而在另一侧没有。证明当$f_{xxx}(0, 0) < 0$时它们是吸引的。
4. 将此方法应用于$x' = \mu \sin x - x^3$。
:::

::: exercise exr:bif-hopf-average {level=3}
设 $x' = -\omega y + f(x, y)$, $y' = \omega x + g(x, y)$，其中 $f$ 和 $g$ 是齐次三次多项式，$f = f_{30}x^3 + f_{21}x^2 y + f_{12}xy^2 + f_{03}y^3$ 以及类似地对于 $g$。

1. 证明在极坐标下$r' = r^3 \Phi(\theta)$和$\theta' = \omega + r^2 \Psi(\theta)$，满足$\Phi(\theta) = \cos\theta \, f(\cos\theta, \sin\theta) + \sin\theta \, g(\cos\theta, \sin\theta)$。
2. 证明正$x$轴的庞加莱映射为$P(r_0) = r_0 + \frac{r_0^3}{\omega} \int_0^{2\pi} \Phi(\theta) \, d\theta + O(r_0^5)$。
3. 计算$\Phi$的平均值，并证明其等于$\frac18 (3f_{30} + f_{12} + g_{21} + 3g_{03})$，即该系统的@eq:bif-lyapunov-coefficient。
:::

::: exercise exr:bif-transcritical-maps {level=3}
1. 设$f(x, \mu)$为一个$C^2$族的$\mathbb{R}$映射，具有$f(0, \mu) = 0$、$f_x(0, 0) = 1$、$f_{x\mu}(0, 0) \ne 0$和$f_{xx}(0, 0) \ne 0$。利用@prop:bif-transcritical，描述当$\mu$较小时，靠近$0$的不动点及其乘数。
2. 将此方法应用于$f(x, \mu) = x e^{\mu - x}$。精确求出第二个不动点，并求其乘数。
3. 哪个固定点对小的$\mu > 0$有吸引作用？
:::

::: exercise exr:bif-homoclinic-period {level=3}
设$u' = \lambda_+ u$、$v' = \lambda_- v$与$\lambda_- < 0 < \lambda_+$构成线性鞍点。

1. 求解$(\delta, 1)$在$0 < \delta < 1$条件下的解到达$u = 1$直线时的时间，以及此时$v$的值。
2. 一个靠近同宿环的周期轨道在$[0, 1]^2$处以$(\delta, 1)$进入正方形，其$\delta$与$\mu_c - \mu$成正比，并在正方形外停留有限时间。推得其周期为$-\ln(\mu_c - \mu)/\lambda_+ + O(1)$。
3. 与@ex:bif-homoclinic中的周期进行比较。
:::

::: exercise exr:bif-hopf-paper {level=4 source=marsden1976}
兰兰1942年的论文收录在马尔森与麦克拉克恩的书中，并附有评注。阅读译文，说明对于作用在$\mathbb{R}^n$上的向量场族，当一对特征值穿越虚轴而其余特征值保持在左半平面时，霍普夫定理的内容。解释@thm:stm-center-manifold的中心流形如何将其简化为@thm:bif-hopf，以及霍普夫在何处替代了$a \ne 0$。
:::

::: exercise exr:bif-ns-proof {level=4 source=kuznetsov2004}
依照@kuznetsov2004第4.6节和第4.7节，证明超临界情形下的@thm:bif-neimark-sacker。首先证明截断正规形具有一个吸引不变圆。然后证明闭合不变曲线在$4$阶项作用下得以保持，该曲线作为定义在曲线空间$r = R(\varphi)$上的压缩映射的不动点而存在。
:::

::: exercise exr:bif-continuation {level=2 compute=true}
在二次族$x \mapsto \mu - x^2$的固定点上，从$(x, \mu) = (0, 0)$出发，向两个方向使用@alg:bif-continuation。

1. 手动找出分支$\mu = x^2 + x$上的折叠和翻转。
2. 运行程序，并将它报告的事件与你的数值进行比较。
3. 继续到$\mu = 1$，求两个固定点处的乘子。
:::

::: exercise exr:bif-lean {level=2 lean=true}
在Lean中证明：对于$\mu \ne 0$，函数$x \mapsto \mu x(1 - x)$在$\mathbb{R}$中的不动点是$0$和$1 - 1/\mu$；说明$\mu x(1 - x) = x$成立当且仅当$x = 0$或$x = 1 - 1/\mu$，并用`field_simp`和`ring`予以证明。
:::
