---
title: 二阶方程
---

二阶方程$y'' + p(t) y' + q(t) y = 0$是具有变系数的最常见线性方程。它们没有通用解法。本节介绍两种有效工具：由一个解求出另一个解，以及欧拉方程和柯西方程，通过变量替换可转化为常系数方程。

## 降阶法

若已知一个解$y_1$，阿贝尔公式可给出$y_1$与任一第二个解$y_2$的韦朗斯基行列式，直至常数因子。在$y_1 \ne 0$处，该韦朗斯基行列式为$W = y_1 y_2' - y_1' y_2 = y_1^2 (y_2 / y_1)'$时，可得到商$y_2/y_1$的一阶方程。

::: proposition prop:lvar-reduction (降阶法)
设$y_1$解$y'' + p y' + q y = 0$且在区间$I \subset J$上无零点。固定$t_0 \in I$，令$w(t) = \exp\big(-\int_{t_0}^t p\big)$。则
$$ y_2(t) = y_1(t) \int_{t_0}^t \frac{w(s)}{y_1(s)^2} \, ds $$ {#eq:lvar-reduction}
是$I$在$W(y_1, y_2) = w$下的解，因此$y_1$，$y_2$是$I$的一个基本解系。
:::

::: proof
设 $v(t) = \int_{t_0}^t w/y_1^2$，所以 $y_2 = y_1 v$ 和 $v' = w/y_1^2$。由于 $w' = -pw$，
$$ v'' = -\frac{p w}{y_1^2} - \frac{2 y_1' w}{y_1^3} = -\Big( p + \frac{2 y_1'}{y_1} \Big) v' . $$
由$y_2' = y_1' v + y_1 v'$和$y_2'' = y_1'' v + 2 y_1' v' + y_1 v''$可知，
$$ y_2'' + p y_2' + q y_2 = v \, (y_1'' + p y_1' + q y_1) + y_1 v'' + (2 y_1' + p y_1) v' = 0 . $$
韦朗斯基行列式是$y_1 y_2' - y_1' y_2 = y_1^2 v' = w$，它在【I】上处处不为零。
:::

我们称从$y_1$求出$y_2$这种方法为**降阶法**。这个名称来源于该方法的另一种形式：代入$y = y_1 v$可得到关于$v$的方程，其中不含$v$项，即得到关于$v'$的一阶方程。最终结果相同。

::: example ex:lvar-legendre-q (勒让德方程的第二个解)
对于$(1 - t^2) y'' - 2t y' + 2y = 0$在$(0, 1)$中我们知道$y_1 = t$。这里$p = -2t/(1 - t^2)$，所以$\int p = \ln(1 - t^2)$和$w = 1/(1 - t^2)$相差一个常数因子。然后
$$ v' = \frac{1}{t^2 (1 - t^2)} = \frac{1}{t^2} + \frac{1}{1 - t^2} , \qquad v = -\frac1t + \frac12 \ln \frac{1 + t}{1 - t} , $$
并且$y_2 = t v = \frac{t}{2} \ln \frac{1 + t}{1 - t} - 1$。这是方程@ex:lvar-legendre的解$Q_1$。该公式来自区间$(0, 1)$，其中$y_1 \ne 0$，但$Q_1$在整个$(-1, 1)$上满足方程。
:::

@eq:lvar-reduction的积分有时可以求出闭合形式，如此处所示，但并非总是如此。无论如何，该方法表明第二个解具有与$\int w/y_1^2$相同的行为类型。当$y_1$快速衰减时，$y_2$则增长。

## 欧拉-柯西方程

形如
$$ t^2 y'' + a t y' + b y = 0 , \qquad t > 0 , $$ {#eq:lvar-euler-cauchy}
具有实常数$a$和$b$的方程是一个**欧拉-柯西方程**。每一项在缩放$t \mapsto ct$下保持其形式，因为$t^k \frac{d^k}{dt^k}$不变。这提示一个幂$y = t^r$。它给出$t^r \big( r(r - 1) + a r + b \big)$，所以$t^r$是解当且仅当
$$ r(r - 1) + a r + b = 0 . $$ {#eq:lvar-indicial}

::: proposition prop:lvar-euler-cauchy (欧拉-柯西方程的解)
设$r_1$、$r_2$为@eq:lvar-indicial的根。@eq:lvar-euler-cauchy在$(0, \infty)$上的一个基本解系是

1. $t^{r_1}$, $t^{r_2}$若 $r_1 \ne r_2$为实数；
2. $t^{r}$, $t^{r} \ln t$如果$r_1 = r_2 = r$；
3. $t^{\alpha} \cos(\beta \ln t)$，$t^{\alpha} \sin(\beta \ln t)$如果$r_{1,2} = \alpha \pm i\beta$与$\beta \ne 0$。
:::

::: proof
令$t = e^s$，$u(s) = y(e^s)$。则$u'(s) = t y'(t)$和$u''(s) = t^2 y''(t) + t y'(t)$，所以$t^2 y'' = u'' - u'$，而@eq:lvar-euler-cauchy变为
$$ u'' + (a - 1) u' + b u = 0 . $$
它的特征多项式$\lambda^2 + (a - 1)\lambda + b$正是@eq:lvar-indicial的多项式。由@thm:lsys-order-n-basis可知，三种情形下的基本解系分别是$e^{r_1 s}, e^{r_2 s}$，或$e^{rs}, s e^{rs}$，或$e^{\alpha s}\cos \beta s, e^{\alpha s} \sin \beta s$。借助$s = \ln t$，这些就是列表中的函数。映射$u \mapsto y = u \circ \ln$是解空间之间的线性双射，因此线性无关的函数仍线性无关。
:::

::: lean prop:lvar-euler-cauchy
:::

在$(-\infty, 0)$上，把$|t|$换成$t$，结论同样成立。在$t = 0$处，主系数$t^2$为零，解的行为展示了这样的点可能出现的情况。它们可以在该点光滑，如方程$t^2 y'' - 2ty' + 2y = 0$的$t$和$t^2$；也可以趋于无穷，如$t^{-1}$。或者可以无限次振荡，如第三种情形。第六章证明，在正则奇点附近，每个方程都类似于欧拉-柯西方程。

::: example ex:lvar-euler-double (一个重根)
对于$t^2 y'' - t y' + y = 0$，@eq:lvar-indicial是具有重根$1$的$r^2 - 2r + 1 = 0$。解为$c_1 t + c_2 t \ln t$。由$y_1 = t$降阶得到相同结果：$p = -1/t$，$w = t$，$v' = t / t^2 = 1/t$和$y_2 = t \ln t$。
:::

对于$t^2 y'' + t y' + y = 0$，根为$\pm i$，解$\cos(\ln t)$和$\sin(\ln t)$在$\ln t$中振荡，周期为$2\pi$。@fig:lvar-euler-cauchy画出它们随$t$和随$\ln t$变化的图像。

::: figure fig:lvar-euler-cauchy {fig=n4-lvar-euler-cauchy width=0.95}
方程$t^2 y'' + t y' + y = 0$的解$\cos(\ln t)$（实线）和$\sin(\ln t)$（虚线）。左图：以$t \in (0, 1.5]$为横轴；零点在$t = 0$处越积越密，位于点$e^{-k\pi}$和$e^{-k\pi - \pi/2}$。右图：同样两个函数以$\ln t \in [-12, 0.5]$为横轴，它们变成$\cos s$和$\sin s$。两幅图中，两个函数的零点都交替出现。
:::

## 两个解的零点交替出现。

图显示了一个一般事实。设$y_1$、$y_2$为$y'' + p y' + q y = 0$在$J$上的一个基本解系。则在$J$内$y_1$两个相邻零点之间，恰有一个$y_2$的零点。我们说$y_1$与$y_2$的零点交错。第八章利用斯图姆定理证明了这一点，该定理也用于比较两个不同方程的解的零点。对于函数$\cos$和$\sin$，其零点交替出现是众所周知的事实。对于$\mathrm{Ai}$和$\mathrm{Bi}$在@fig:lvar-basis上的情形，负轴上的零点也以相同方式交替出现。

::: check chk:lvar-second-order
1. 利用@prop:lvar-euler-cauchy，求出$t^2 y'' + 3t y' + y = 0$在$(0, \infty)$上的基本解系。
2. $y'' - 2y' + y = 0$的一个解是$e^t$。通过降阶法求另一个解。
3. 哪些欧拉-柯西方程具有解$t^2$和$t^3$？
:::
