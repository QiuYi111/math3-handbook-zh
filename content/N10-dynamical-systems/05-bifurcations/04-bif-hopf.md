---
title: 霍普夫分岔
---

N4 陈述了霍普夫分岔定理（@thm:lzn-hopf），并把证明和数$a$留给文献。有了正规形@eq:bif-hopf-polar，现在这两件事都能完成。本节用泰勒系数给出$a$的公式，通过射线上的庞加莱映射证明该定理，并描述当$a > 0$时的情形。

## 第一个李雅普诺夫系数

设$x' = F(x, y)$、$y' = G(x, y)$是平面向量场，在$0$处有平衡点，其特征值为$\pm i\omega$，且$\omega > 0$。一次线性坐标变换把线性部分化为$x' = -\omega y$，$y' = \omega x$，即正向旋转；@alg:bif-lyapunov-coefficient给出了一种做法。于是
$$ x' = -\omega y + f(x, y) , \qquad y' = \omega x + g(x, y) , $$ {#eq:bif-hopf-coordinates}
其中$f$和$g$及其一阶导数在$0$处为零。

::: definition def:bif-lyapunov-coefficient (第一个李雅普诺夫系数)
对于系统@eq:bif-hopf-coordinates，所有导数均在$0$处取值，其**第一个李雅普诺夫系数**是
$$ a = \tfrac{1}{16} \big( f_{xxx} + f_{xyy} + g_{xxy} + g_{yyy} \big) + \tfrac{1}{16\omega} \big( f_{xy}(f_{xx} + f_{yy}) - g_{xy}(g_{xx} + g_{yy}) - f_{xx} g_{xx} + f_{yy} g_{yy} \big) . $$ {#eq:bif-lyapunov-coefficient}
:::

这是在临界参数下正规形@eq:bif-hopf-normal的第一个系数$a = \operatorname{Re} c_1$。找一个变量变换消去二次项，再看剩下的三次项系数，过程虽长但直接；结果为@eq:bif-lyapunov-coefficient[@guckenheimer1983, 第3.4节]。当$f$和$g$不含二次项时，第二个括号为零，而@exr:bif-hopf-average通过将$r'$在一个周期内取平均，得到第一个系数。

$a$的值取决于坐标。保持形式@eq:bif-hopf-coordinates的线性变换是旋转后再缩放$x \mapsto kx$，而缩放会把$a$乘以$k^{-2}$。因此，只有$a$的符号是系统的性质。周期轨道的半径涉及$a$，也是在同一坐标系中测量的。

::: example ex:bif-van-der-pol (范德波尔方程)
方程$x'' - (\mu - x^2) x' + x = 0$是系统$x' = y$、$y' = -x + (\mu - x^2) y$。在$0$处，雅可比矩阵$\left(\begin{smallmatrix} 0 & 1 \\ -1 & \mu \end{smallmatrix}\right)$的特征值为$\frac{\mu}{2} \pm i\sqrt{1 - \mu^2/4}$，因此$\alpha(\mu) = \mu/2$且$\omega(0) = 1$。在$\mu = 0$处，旋转方向是反的，而$v = -y$把系统变为@eq:bif-hopf-coordinates：$x' = -v$、$v' = x - x^2 v$。所以$f = 0$且$g = -x^2 v$，其中$g_{xxv} = -2$，@eq:bif-lyapunov-coefficient中其他导数都为零。因此$a = -\frac18$。由下文@thm:bif-hopf可知，当$\mu$经过$0$时，会产生一个稳定的周期轨道，其半径为
$$ \sqrt{\frac{\alpha'(0) \mu}{|a|}} = \sqrt{\tfrac12 \cdot 8 \mu} = 2\sqrt\mu $$
精确到主导阶。@fig:bif-hopf-super把这一结果与数值计算的轨道作了比较。
:::

::: figure fig:bif-hopf-super {fig=n10-bif-hopf-super panels=3 width=1.0}
范德波尔方程$x' = y$，$y' = -x + (\mu - x^2)y$。（a）当$\mu = -0.1$时，从$(1, 0)$出发的解会螺旋进入稳定焦点。（b）当$\mu = 0.2$时，从$(0.1, 0)$和$(1.6, 0)$出发的解趋近周期轨道（深色）。它在正$x$轴上经过$0.8946$，接近预测值$2\sqrt{0.2} = 0.8944$。（c）振幅（即周期轨道上最大的$x$）随$\mu$的变化（点），以及曲线$2\sqrt\mu$。
:::

::: example ex:bif-brusselator (布鲁塞尔振子)
普里高津与利弗的振荡化学反应模型[@prigogine1968]是
$$ x' = A - (B + 1)x + x^2 y , \qquad y' = Bx - x^2 y , $$
其中常数$A, B > 0$。它唯一的平衡点是$(A, B/A)$，其雅可比矩阵为
$$ J = \begin{pmatrix} B - 1 & A^2 \\ -B & -A^2 \end{pmatrix} , \qquad \operatorname{tr} J = B - 1 - A^2 , \quad \det J = A^2 . $$
以$B$为参数，在$B_c = 1 + A^2$附近特征值为复数，其中$\alpha(B) = \frac12 (B - B_c)$，$\omega(B_c) = A$。在坐标$X = x - A$和$Y = -A\big( (x - A) + (y - B/A) \big)$下，系统在$B = B_c$处具有形式@eq:bif-hopf-coordinates，其中$\omega = A$，$g = 0$，并且
$$ f = \Big( \frac1A - A \Big) X^2 - 2XY - X^3 - \frac1A X^2 Y . $$
于是$f_{xx} = 2/A - 2A$，$f_{xy} = -2$，$f_{yy} = 0$，$f_{xxx} = -6$，$f_{xyy} = 0$，并且
$$ a = \frac{-6}{16} + \frac{-2(2/A - 2A)}{16A} = -\frac{A^2 + 2}{8A^2} . $$
因此对每个$A$都有$a < 0$：当$B$增大并超过$1 + A^2$时，平衡点失去稳定性，出现稳定的振荡（@exr:bif-brusselator）。
:::

::: algorithm alg:bif-lyapunov-coefficient (第一个李雅普诺夫系数)
1. 输入：一个平面向量场$V$和一个平衡点$p$，其雅可比矩阵$J$的迹为$0$，行列式为$\omega^2 > 0$
2. 设$v + iw$是$J$属于特征值$i\omega$的特征向量；令$P$为以$w$和$v$为列的矩阵，则由$x = p + Pu$给出的坐标$u$的线性部分为$u' = (-\omega u_2, \omega u_1)$
3. 在坐标$u$下，把向量场写成$(-\omega u_2 + f, \; \omega u_1 + g)$
4. 用步长$h$的中心差分，计算$f$和$g$在$0$处的$2$阶和$3$阶导数
5. 返回@eq:bif-lyapunov-coefficient中的$\omega$和$a$
:::

```go file=examples/N10/continuation/continuation.go region=lyapunov
f := func(x, y float64) float64 { r, _ := U(x, y); return r + omega*y }
g := func(x, y float64) float64 { _, r := U(x, y); return r - omega*x }
a = Taylor(f, g).Coefficient(omega)
```

第2步成立，因为$J(v + iw) = i\omega(v + iw)$给出$Jv = -\omega w$和$Jw = \omega v$，所以$J P = P \left(\begin{smallmatrix} 0 & -\omega \\ \omega & 0 \end{smallmatrix}\right)$。特征向量只确定到相差一个复因子，程序对它进行缩放，使得$|v|^2 + |w|^2 = 2$。在这个坐标系中，当$A = 1$时，布鲁塞尔振子给出$a = -\frac14$，而不是$-\frac38$，符号相同。程序的测试还从$(r_0, 0)$出发，以$r_0 = 0.01$沿向量场绕行一周，并检查位移接近$2\pi a r_0^3/\omega$，与下文@eq:bif-hopf-displacement的预测一致。

## 定理

::: theorem thm:bif-hopf (霍普夫分岔)
设$V(x, \mu)$是$\mathbb{R}^2$上的一族$C^\infty$向量场，且满足$V(0, \mu) = 0$。假设$D_x V(0, \mu)$的特征值为$\alpha(\mu) \pm i\omega(\mu)$，并满足$\alpha(0) = 0$、$\omega(0) > 0$和$\alpha'(0) \ne 0$，且在$\mu = 0$处第一Lyapunov系数$a$不等于$0$。那么存在$0$的一个邻域$U$和一个$\mu_0 > 0$，使得当$0 < |\mu| < \mu_0$时：

1. 当$\alpha'(0)\mu / a < 0$时，向量场$V_\mu$在$U$中恰有一个周期轨道。它在@eq:bif-hopf-polar坐标中的半径为$\sqrt{-\alpha'(0)\mu/a} \, (1 + o(1))$，周期为$2\pi/\omega(0) + o(1)$。当$a < 0$时，它吸引附近的解；当$a > 0$时，它排斥附近的解。
2. 当$\alpha'(0)\mu / a > 0$时，向量场$V_\mu$在$U$中没有周期轨道。
:::

::: proof
一个依赖于$\mu$的光滑坐标变换把$D_x V(0, \mu)$化为形式$\left(\begin{smallmatrix} \alpha & -\omega \\ \omega & \alpha \end{smallmatrix}\right)$。由@thm:bif-normal-form，再作一个依赖于$\mu$的变换$x = y + h_2(y) + h_3(y) + h_4(y)$，就得到极坐标形式@eq:bif-hopf-polar，其中$a(0)$是第一个李雅普诺夫系数。极坐标在$0$处奇异，但$r' = \cos\theta \, x' + \sin\theta \, y'$和$\theta' = (\cos\theta \, y' - \sin\theta \, x')/r$是$(r, \theta, \mu)$的光滑函数，即使对$r \le 0$也是如此，因为$x'$和$y'$在$0$处为零。在$r = 0$附近，有$\theta' > \omega(0)/2 > 0$，因此我们可以把$\theta$当作时间：
$$ \frac{dr}{d\theta} = R(r, \theta, \mu) = \frac{\alpha(\mu) r + a(\mu) r^3 + O(r^4)}{\omega(\mu) + O(r)} . $$
设$r(\theta; r_0, \mu)$为满足$r(0) = r_0$和$P(r_0, \mu) = r(2\pi; r_0, \mu)$的解。这是正$x$轴（@thm:orb-poincare-map）的庞加莱映射。它光滑，且$P(0, \mu) = 0$，因为$R(0, \theta, \mu) = 0$。所以**位移**
$$ D(r_0, \mu) = \frac{P(r_0, \mu) - r_0}{r_0} = \int_0^1 P_r(s r_0, \mu) \, ds - 1 $$
也光滑，也在$r_0 = 0$处。

在以$0$为中心的小圆盘中，周期轨道绕$0$一圈，因为$\theta$递增，并且它与正轴相交于$P$的一个不动点。反过来，$P$的一个不动点$r_0 > 0$给出一个周期轨道。如果轴上的一个点转若干圈后又回到原处，那么它已经是$P$的一个不动点，因为$P$关于$r_0$是递增的。事实上，$r$的标量方程的不同解不会相交。因此，$0$附近的周期轨道对应于$D$的零点，其中$r_0 > 0$。

需要三个$D$的值。在$r = 0$上，线性方程$dr/d\theta = (\alpha/\omega) r$给出$P_r(0, \mu) = e^{2\pi\alpha(\mu)/\omega(\mu)}$，所以
$$ D(0, \mu) = e^{2\pi\alpha(\mu)/\omega(\mu)} - 1 , \qquad D_\mu(0, 0) = \frac{2\pi\alpha'(0)}{\omega(0)} \ne 0 . $$
对于$\mu = 0$，$dr/d\theta = (a/\omega) r^3 + O(r^4)$，所以$r(\theta) = r_0 + O(r_0^3)$和
$$ P(r_0, 0) = r_0 + \frac{2\pi a}{\omega} r_0^3 + O(r_0^4) , \qquad D(r_0, 0) = \frac{2\pi a}{\omega} r_0^2 + O(r_0^3) , $$ {#eq:bif-hopf-displacement}
利用$a = a(0)$和$\omega = \omega(0)$。特别地，$D(0, 0) = D_r(0, 0) = 0$和$D_{rr}(0, 0) = 4\pi a/\omega$。

由@thm:bder-implicit-function可知，靠近$(0, 0)$处，函数$D$的零点构成一条光滑曲线$\mu = m(r_0)$，具有$m(0) = 0$。在$r_0 = 0$处对$D(r_0, m(r_0)) = 0$二次求导得$m'(0) = -D_r/D_\mu = 0$和
$$ m''(0) = -\frac{D_{rr}(0, 0)}{D_\mu(0, 0)} = -\frac{2a}{\alpha'(0)} . $$
所以 $m(r_0) = k r_0^2 + O(r_0^3)$与$k = -a/\alpha'(0) \ne 0$相加，且$m'(r_0) = 2k r_0 + O(r_0^2)$在小$r_0 > 0$时具有$k$的符号。因此$m$在$(0, \delta)$上严格单调，其值具有$k$的符号。对于小$\mu$且具有$k$符号的情况，即当$\alpha'(0)\mu/a < 0$成立时，存在唯一的$r^* \in (0, \delta)$满足$m(r^*) = \mu$，且$r^{*2} = (\mu/k)(1 + o(1))$，即所给半径。对于具有另一符号的$\mu$，则不存在。这证明了命题1和2的存在性部分。

对于稳定性、$P_r = 1 + D + r_0 D_r$和$D(r^*, \mu) = 0$。对$D(r_0, m(r_0)) = 0$求一次导得到$D_r = -D_\mu \, m'$和$D_\mu(r^*, \mu) = D_\mu(0, 0) + o(1)$。所以
$$ P_r(r^*, \mu) = 1 - r^* D_\mu \, m'(r^*) = 1 + \frac{4\pi a}{\omega} r^{*2} (1 + o(1)) . $$
如果$a < 0$位于$(0, 1)$内，且$r^*$是$P$（@thm:orb-attracting）的吸引不动点：接近周期轨道的解会趋近于它。如果$a > 0$超过$1$，它们就会远离。周期沿轨道为$\int_0^{2\pi} d\theta/\theta'$，且为$\theta' = \omega(\mu) + O(r^*)$。
:::

在原坐标系中，周期轨道是半径为$r^*$的圆在变量变换下的像，该变换在阶数为$2$的项以内与恒等变换一致。因此，它是一条位于$O(r^{*2})$附近的椭圆内的闭合曲线。

## 超临界与亚临界

两个$a$的符号呈现出不同的图像。以$\alpha'(0) > 0$为例，它使得平衡点对$\mu < 0$有吸引作用，对$\mu > 0$有排斥作用。

- 若$a < 0$，则分岔是**超临界**的。稳定的周期轨道存在于$\mu > 0$的一侧，也就是平衡点失去稳定性的一侧，其半径按$\sqrt\mu$增长。系统经过$\mu = 0$时，会从静止进入小幅振荡；当$\mu$再次减小时，又回到静止状态。
- 若$a > 0$，则分岔是**亚临界**的。当$\mu < 0$时，存在一个排斥的周期轨道，它包围着稳定的平衡点。当$\mu \to 0$时，它收缩到平衡点上。

::: proposition prop:bif-subcritical (亚临界霍普夫分岔)
在@thm:bif-hopf的设定下，假设$\alpha'(0) > 0$和$a > 0$成立，并在@eq:bif-hopf-polar的坐标系中进行分析。存在一个$\delta > 0$，使得对于足够小的$\mu > 0$，所有从盘$0 < r \le \delta$内出发的解都将离开该盘。对于足够小的$\mu < 0$，从周期轨道@thm:bif-hopf内部出发的解趋于$0$，而从轨道与圆$r = \delta$之间的区域出发的解将离开该盘。
:::

::: proof
选择$\delta$使得$a(\mu) r^3 + O(r^4) \ge \frac{a}{2} r^3$在@eq:bif-hopf-polar中对$0 < r \le \delta$及所有小的$\mu$成立，其中$a = a(0) > 0$。对于$\mu > 0$，我们有$\alpha(\mu) > 0$，因此$r' \ge \alpha r + \frac{a}{2} r^3 \ge \frac a2 r^3 > 0$对$0 < r \le \delta$成立。然后$r$递增，若它始终不超过$\delta$，则$r' \ge \frac a2 r(0)^3$会使它超出任何界限。对于$\mu < 0$，证明中的映射$P$在$(0, \delta)$内恰好有一个不动点$r^*$，且$P(r_0) < r_0$对$r_0 < r^*$成立，因为$D(r_0, \mu) \to e^{2\pi\alpha/\omega} - 1 < 0$当$r_0 \to 0$时成立。因此轴上的轨道点单调趋近于一个位于$r^*$以下的不动点，该点只能是$0$。在外侧，$P(r_0) > r_0$，同样的论证表明轨道不可能停留在区域内。
:::

所以在亚临界分岔中，原本对$\mu < 0$稳定的平衡点，其吸引域会缩小到$0$，且当$\mu \to 0$时如此。当$\mu$越过$0$时，解会突然跳到远处吸引它们的那个状态。该模型
$$ r' = \mu r + r^3 - r^5 , \qquad \theta' = 1 $$ {#eq:bif-subcritical-model}
有$a = 1$，而项$-r^5$提供了一个远处吸引子。它的周期轨道是满足$\mu + r^2 - r^4 = 0$的圆，即$r^2 = \frac12 \big( 1 \pm \sqrt{1 + 4\mu} \big)$。对于$-\frac14 < \mu < 0$，有两个：一个是半径为@thm:bif-hopf的小的排斥轨道，另一个是大的吸引轨道。它们在$\mu = -\frac14$、$r = 1/\sqrt2$处相遇，形成周期轨道的折叠，而对于$\mu < -\frac14$，这两者都不存在。从静止出发，初始状态为$\mu < 0$，当$\mu$增大越过$0$时，系统跳到半径约为$1$的大轨道上。再减小$\mu$时，系统停留在大轨道上，直到$\mu = -\frac14$，然后才回到静止状态。这就是**滞后现象**：在$(-\frac14, 0)$上，状态依赖于历史（@fig:bif-hopf-sub）。

::: figure fig:bif-hopf-sub {fig=n10-bif-hopf-sub panels=2 width=1.0}
模型@eq:bif-subcritical-model。（a）对于$\mu = -0.15$的稳定平衡点，存在半径为$0.4287$的排斥周期轨道（虚线）和半径为$0.9035$的吸引周期轨道（浅色高亮）。两个解从虚线圆附近出发，分别在虚线圆的两侧离开它。（b）周期轨道的半径随$\mu$变化的关系图：吸引分支（浅色高亮）、排斥分支（虚线，它从$\mu = 0$处的$r = 0$出发）、$\mu = -\frac14$处的折叠，以及滞后环（箭头）。
:::

::: check chk:bif-hopf
1. 计算$x' = -y - x^3$、$y' = x - y^3$的首个李雅普诺夫系数。
2. 对于@eq:lzn-hopf-example、$\alpha(\mu) = \mu$和$a = -1$。@thm:bif-hopf给出的半径是多少？它与精确半径相比如何？
3. 在@eq:bif-subcritical-model中取$\mu = -0.1$，两个周期轨道的半径分别是多少？从$r = 0.5$出发的解趋近于哪一个轨道？
:::
