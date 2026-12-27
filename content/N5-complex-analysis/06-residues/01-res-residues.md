---
title: 留数
---

设$f$在去心圆盘$0 < |z - a| < r$上全纯。由洛朗定理（@thm:laur-laurent），该函数有展开式
$$ f(z) = \sum_{n = -\infty}^{\infty} c_n (z - a)^n , \qquad 0 < |z - a| < r , $$ {#eq:res-laurent}
在每条圆周$C(a, \rho)$上一致收敛于$0 < \rho < r$。将它在这样的圆周上逐项积分（@prop:cint-uniform-limit）。由@prop:cint-circle-powers，所有含$n \ne -1$的项都给出$0$，而含$n = -1$的项给出$2\pi i \, c_{-1}$。因此，函数$f$在圆周上的积分仅依赖于级数的一个系数。

## 定义

::: definition def:res-residue (留数)
设$f$在$0 < |z - a| < r$上是全纯的，因此$a$是$f$的孤立奇点，或是$f$全纯的点。$f$在$a$处的**留数**是@eq:res-laurent的系数$c_{-1}$。我们记为$\operatorname{Res}(f, a)$。对每个$\rho$满足$0 < \rho < r$，
$$ \operatorname{Res}(f, a) = \frac{1}{2\pi i} \oint_{C(a, \rho)} f(z) \, dz . $$ {#eq:res-residue-integral}
:::

::: lean def:res-residue
:::

留数仅取决于$f$在$a$附近的值，且具有线性性质：$\operatorname{Res}(\alpha f + \beta g, a) = \alpha \operatorname{Res}(f, a) + \beta \operatorname{Res}(g, a)$。若$f$在$a$处全纯或仅有可去奇点，则所有$n < 0$的系数均为$0$，留数为$0$。函数$\frac{1}{z - a}$在$a$处的留数是$1$，函数$\frac{1}{(z - a)^2}$的留数是$0$。因此，$2$阶极点可以有留数$0$。

::: example ex:res-essential (本在本质奇点处的留数)
指数函数的级数给出，当$z \ne 0$时，$e^{1/z} = \sum_{n \ge 0} \frac{1}{n!} z^{-n}$。其中$z^{-1}$的系数是$1$，因此$\operatorname{Res}(e^{1/z}, 0) = 1$。同样地，$z^2 e^{1/z}$由$z^2 \cdot \frac{1}{3!} z^{-3}$项得到$z^{-1}$处的系数$\frac{1}{3!}$，它在$0$处的留数是$\frac16$。
:::

在本质奇点处，级数是唯一通用的方法。在极点处则有不需要完整展开级数的规则。

## 单极点

::: proposition prop:res-simple-pole (简单极点处的留数)
1. 如果$f$在$a$处有阶数为$1$的极点，则$\operatorname{Res}(f, a) = \lim_{z \to a} (z - a) f(z)$。
2. 设$g$和$h$在$a$附近全纯，且满足$h(a) = 0$和$h'(a) \ne 0$。则
$$ \operatorname{Res}\Big( \frac{g}{h}, a \Big) = \frac{g(a)}{h'(a)} . $$ {#eq:res-simple-pole}
:::

::: proof
第一部分：级数@eq:res-laurent是$f(z) = \frac{c_{-1}}{z - a} + \sum_{n \ge 0} c_n (z - a)^n$，因此$(z - a) f(z) = c_{-1} + \sum_{n \ge 0} c_n (z - a)^{n+1}$。右边的幂级数在$a$处连续，其值为$c_{-1}$。

第二部分：$h$在$a$处的泰勒级数从$h'(a)(z - a)$开始，因此$h(z) = (z - a) h_1(z)$。这里$h_1$在$a$附近全纯，且$h_1(a) = h'(a) \ne 0$。于是$(z - a) \frac{g(z)}{h(z)} = \frac{g(z)}{h_1(z)} \to \frac{g(a)}{h'(a)}$。若$g(a) \ne 0$，则极点是一阶极点，第一部分适用。若$g(a) = 0$，则奇点是可去奇点，两边均为$0$。
:::

::: lean prop:res-simple-pole
:::

::: example ex:res-quartic ($1/(1 + z^4)$的极点)
$1 + z^4$的零点是四个数$a_k = e^{i\pi(2k+1)/4}$、$k = 0, 1, 2, 3$。导数$4z^3$在这些点上不为$0$，而@eq:res-simple-pole给出
$$ \operatorname{Res}\Big( \frac{1}{1 + z^4}, a_k \Big) = \frac{1}{4 a_k^3} = \frac{a_k}{4 a_k^4} = -\frac{a_k}{4} , $$
因为$a_k^4 = -1$。在$a_0 = e^{i\pi/4} = \frac{1 + i}{\sqrt2}$处，留数是$-\frac{1 + i}{4\sqrt2}$。
:::

::: example ex:res-cot ($\pi \cot \pi z$的留数)
设$g(z) = \pi \cos \pi z$和$h(z) = \sin \pi z$。$h$的零点是整数$n$（@prop:cps-trig-zeros）和$h'(n) = \pi \cos \pi n = \pm \pi \ne 0$。因此$\pi \cot \pi z = g/h$在每个整数处有一个单极点，留数为$\frac{\pi \cos \pi n}{\pi \cos \pi n} = 1$。同样地，$\frac{\pi}{\sin \pi z}$在$n$处的留数为$\frac{\pi}{\pi \cos \pi n} = (-1)^n$。第@sec:res-sums节用到了这两个函数。
:::

## 高阶极点

::: proposition prop:res-higher-pole (阶数为$m$的极点处的留数) {lean="none: needs the iterated derivatives of a removable extension and the limit of these derivatives; the proof is long"}
若$f$在$a$处有阶数为$m$的极点，则
$$ \operatorname{Res}(f, a) = \frac{1}{(m - 1)!} \lim_{z \to a} \frac{d^{m-1}}{dz^{m-1}} \big( (z - a)^m f(z) \big) . $$ {#eq:res-higher-pole}
:::

::: proof
级数@eq:res-laurent中对应$n = -m$的项开始出现。因此$g(z) = (z - a)^m f(z) = \sum_{n \ge -m} c_n (z - a)^{n+m}$是在$a$附近的幂级数。系数$c_{-1}$是它$(z - a)^{m-1}$项的系数，由第四章的泰勒系数公式，它等于$g^{(m-1)}(a)/(m - 1)!$。导数$g^{(m-1)}$在$a$处连续，所以它在该处的值就是该极限。
:::

对$f(z) = \frac{1}{(z^2 + 1)^2}$，点$i$是$2$阶极点。这里$g(z) = (z - i)^2 f(z) = (z + i)^{-2}$和$g'(z) = -2(z + i)^{-3}$。所以$\operatorname{Res}(f, i) = -2 (2i)^{-3} = \frac{-2}{-8i} = -\frac{i}{4}$。

该公式需要求$m - 1$阶导数，而短级数往往更快。我们需要$\cot$在$0$附近的级数。利用$\sin w = w (1 - \frac{w^2}{6} + \frac{w^4}{120} - \dots)$和$\cos w = 1 - \frac{w^2}{2} + \frac{w^4}{24} - \dots$，将级数相除可得
$$ \pi \cot \pi z = \frac{1}{z} - \frac{\pi^2}{3} z - \frac{\pi^4}{45} z^3 - \dots , \qquad 0 < |z| < 1 . $$ {#eq:res-cot-series}
第五章用伯努利数表示所有系数（@prop:laur-bernoulli）。由@eq:res-cot-series，函数$\frac{\pi \cot \pi z}{z^2}$在$0$处有$3$阶极点，其留数是$\pi \cot \pi z$中$z$项的系数，即$-\frac{\pi^2}{3}$。@eq:res-higher-pole需要对$\pi z \cot \pi z$求两次导数。

## 在无穷远点的留数

在$|z| > R$上全纯的函数在那里有洛朗级数$f(z) = \sum_{n \in \mathbb{Z}} c_n z^n$，其沿圆$C(0, \rho)$的积分（其中$\rho > R$）是$2\pi i \, c_{-1}$，如上所述。该圆绕$0$逆时针方向，因此它绕扩充复平面上的点$\infty$顺时针方向。这解释了下一个定义中的符号。

::: definition def:res-residue-infinity (无穷远点的留数)
设$f$在$|z| > R$上是全纯的。$f$在$\infty$处的留数是
$$ \operatorname{Res}(f, \infty) = -\frac{1}{2\pi i} \oint_{C(0, \rho)} f(z) \, dz = -c_{-1} , \qquad \rho > R . $$ {#eq:res-residue-infinity}
:::

::: lean def:res-residue-infinity
:::

代换$z = 1/w$将$C(0, \rho)$映到$C(0, 1/\rho)$，方向为顺时针，且$dz = -dw/w^2$。因此$\operatorname{Res}(f, \infty) = -\operatorname{Res}\big( f(1/w)/w^2, 0 \big)$。例如$\operatorname{Res}(\frac1z, \infty) = -1$，尽管$\frac1z$在第五章的意义下于$\infty$处全纯（@def:laur-infinity）。有理函数$P/Q$若满足$\deg Q \ge \deg P + 2$，则当$|z|$很大时有$|f(z)| \le K/|z|^2$，所以$c_{-1} = 0$，它在$\infty$处的留数为$0$。

::: check chk:res-residues
1. 求$\frac{z}{z^2 - 1}$在$1$及在$-1$处的留数。
2. 求$\frac{e^z}{z^2}$在$0$处的留数。
3. 求$z^3 e^{1/z}$在$0$处的留数，以及$\frac{z^2 + 1}{z^3}$在$\infty$处的留数。
:::
