---
title: 分裂域
---

@thm:splf-existence域包含$f$的所有根，且仅包含这些根所必需的元素。这样的域有一个名称。

::: definition def:splf-splitting-field (分裂域)
设$f \in K[x]$的次数为$n \geq 1$。若$f$在$L$上分解为$c(x - \alpha_1) \cdots (x - \alpha_n)$，且$L = K(\alpha_1, \dots, \alpha_n)$，则称扩域$L/K$是$f$在$K$上的**分裂域**。
:::

::: lean def:splf-splitting-field
:::

所以@thm:splf-existence说明每一个$f$都有一个分裂域。当$f$在大的域$M \supseteq K$上已经分裂时，它的根$\alpha_1, \dots, \alpha_n$位于$M$中，因此$K(\alpha_1, \dots, \alpha_n) \subseteq M$是一个分裂域。对于$K = \mathbb{Q}$，我们总是取$M = \mathbb{C}$，其中每个多项式根据代数基本定理都分裂。一个分裂域$L$也是$f$分裂的最小域：如果$f$在$E$上分裂且$K \subseteq E \subseteq L$，那么$E$包含所有根，所以$E = L$。

::: proposition prop:splf-degree-bound (分裂域的次数)
设$L$是$f \in K[x]$的分裂域，次数为$n$。则$L/K$是有限的且$[L : K] \le n!$。若$f$有一个不可约因式次数为$d$，则$d$整除$[L : K]$。
:::

::: proof
这个界限是@thm:splf-existence的第二部分。如果$p$是次数为$d$的不可约因式，则$p$在$L$中有一个根$\alpha$，因为$p$在$L$上分裂，依据@prop:splf-split-factors。$\alpha$的最小多项式是$p$除以其首项系数，因此为$[K(\alpha) : K] = d$，且$d$整除$[L : K]$，依据@cor:fext-degree-divides。
:::

::: lean prop:splf-degree-bound
:::

若$L$中的每个元素在$K$上都是代数的，则扩域$L/K$是**代数扩张**。有限扩张一定是代数扩张（@thm:fext-finite-algebraic）。所以分裂域是有限次的代数扩张。代数数域$\overline{\mathbb{Q}}$在$\mathbb{Q}$上是代数扩张，但不是有限扩张。

## 六个关于有理数域 Q 的分裂域

下面的例子是本书的基本内容。它们的图形绘制在@fig:splf-degrees中，位于有边框的$n!$旁。

::: figure fig:splf-degrees {fig=a5-splf-degrees width=0.95}
六个多项式在$\mathbb{Q}$上的分裂域次数以条形表示，每个条形上都用刻度标出@prop:splf-degree-bound的上界$n!$。只有$x^2 - 2$和$x^3 - 2$达到上界。
:::

::: example ex:splf-six (六个分裂域)
1. $x^2 - 2$的根为$\pm\sqrt 2$，其分解域为$\mathbb{Q}(\sqrt 2)$，次数为2。
2. $x^3 - 2$的根为$\theta, \omega\theta, \omega^2\theta$，具有$\theta = \sqrt[3]{2}$。它的分裂域是$\mathbb{Q}(\theta, \omega\theta, \omega^2\theta) = \mathbb{Q}(\theta, \omega)$，次数为6（@ex:fext-cbrt2-omega）。
3. $x^4 - 2$的根为$\pm\delta$和$\pm i\delta$，具有$\delta = \sqrt[4]{2}$。其分裂域包含$\delta$和$i = i\delta/\delta$，因此它是$\mathbb{Q}(\delta, i)$。@exr:splf-x4-minus-2表明其次数为8。
4. 设$p$为素数，$\zeta = e^{2\pi i/p}$。方程$x^p - 1$的根是幂$1, \zeta, \dots, \zeta^{p-1}$，因此分裂域是$\mathbb{Q}(\zeta)$。由于$x^p - 1 = (x - 1)\Phi_p$在$\Phi_p = x^{p-1} + \dots + x + 1$上不可约（A4，@prop:irrt-cyclotomic-prime），其次数为$p - 1$。
5. $x^4 + 1$：见 @ex:splf-x4-plus-1。它的分裂域是 $\mathbb{Q}(i, \sqrt 2)$，次数为 4。
6. $x^3 - 3x + 1$：见@ex:splf-cubic-one-root。其分裂域的次数为 3。
:::

$x^4 - 2$的根在平面上构成一个正方形（@fig:splf-x4-minus-2-roots）。其分裂域由一个实根$\delta$和一个将一个角顶点转到下一个角顶点的四分之一旋转$i$生成。

::: figure fig:splf-x4-minus-2-roots {fig=a5-splf-x4-minus-2-roots width=0.55}
$x^4 - 2$的四个根$\pm\delta$和$\pm i\delta$（其中$\delta = \sqrt[4]{2}$）是半径$\delta$的圆周上正方形的四个顶点。两个顶点在$\mathbb{R}$中。乘以$i$把正方形转四分之一圈，并把每个根送到下一个根。
:::

## 8次单位根

设 $\zeta = e^{2\pi i/8} = (1 + i)/\sqrt 2$。则 $\zeta^4 = e^{\pi i} = -1$，所以 $\zeta$是 $x^4 + 1$的一个根。四个根是奇次幂 $\zeta, \zeta^3, \zeta^5, \zeta^7$，单位圆上正方形的顶点（@fig:splf-x4-plus-1）。

::: figure fig:splf-x4-plus-1 {fig=a5-splf-x4-plus-1 width=0.9}
左图：单位圆上$x^4 + 1$的根$\zeta, \zeta^3, \zeta^5, \zeta^7$（其中$\zeta = e^{2\pi i/8}$），偶次幂$\pm 1, \pm i$用空心点表示。右图：域$\mathbb{Q}(\zeta) = \mathbb{Q}(i, \sqrt 2)$及其三个二次子域，并标出每个子域中来自$\zeta$的元素。
:::

::: example ex:splf-x4-plus-1 (x⁴ + 1 的分裂域)
分裂域是$\mathbb{Q}(\zeta)$，因为其他根都是$\zeta$的幂。我们证明$\mathbb{Q}(\zeta) = \mathbb{Q}(i, \sqrt 2)$。首先$\zeta^2 = i$，且$\zeta + \zeta^7 = \zeta + \overline{\zeta} = 2\cos(\pi/4) = \sqrt 2$，因为$\zeta^7 = \zeta^{-1} = \overline\zeta$。所以$i$和$\sqrt 2$属于$\mathbb{Q}(\zeta)$。反过来$\zeta = (1 + i)/\sqrt 2$属于$\mathbb{Q}(i, \sqrt 2)$。域$\mathbb{Q}(i, \sqrt 2)$的次数为4，因为$\mathbb{Q}(\sqrt 2) \subset \mathbb{R}$不包含$i$。所以$x^4 + 1$是$\zeta$的最小多项式，且它在$\mathbb{Q}$上不可约。三个次数为2的子域是$\mathbb{Q}(i)$、$\mathbb{Q}(\sqrt 2)$和$\mathbb{Q}(i\sqrt 2)$，满足$i\sqrt 2 = \zeta + \zeta^3$。
:::

## 有三个实根的三次方程

::: example ex:splf-cubic-one-root (根是某个根的多项式的三次方程)
设 $f = x^3 - 3x + 1$。它没有有理根，因为 $f(1) = -1$ 和 $f(-1) = 3$，所以它在 $\mathbb{Q}$ 上不可约。令 $x = 2\cos\phi$。恒等式 $\cos 3\phi = 4\cos^3\phi - 3\cos\phi$ 给出
$$ f(2\cos\phi) = 2\cos 3\phi + 1 , $$
当$\cos 3\phi = -1/2$成立时为零。因此根为
$$ r_1 = 2\cos\tfrac{2\pi}{9}, \qquad r_2 = 2\cos\tfrac{4\pi}{9}, \qquad r_4 = 2\cos\tfrac{8\pi}{9} , $$
关于$1.532$、$0.347$和$-1.879$。现在$(2\cos\phi)^2 - 2 = 2\cos 2\phi$。所以$r_1^2 - 2 = r_2$、$r_2^2 - 2 = r_4$和$r_4^2 - 2 = 2\cos\frac{16\pi}{9} = r_1$。每个根都是其他根的多项式，因此分裂域是$\mathbb{Q}(r_1)$，次数为3，是界$3! = 6$的一半。
:::

$x^3 - 2$和$x^3 - 3x + 1$的差别不在实根的个数。第10章将说明，差别在于判别式：$x^3 - 2$的判别式是$-108$，$x^3 - 3x + 1$的判别式是$81 = 9^2$，后者是一个平方数。

::: check chk:splf-splitting
1. 求 $x^4 - 5x^2 + 6$在 $\mathbb{Q}$上的分裂域及其次数。
2. $x^3 - 1$在$\mathbb{Q}$上的分裂域是什么？$x^4 - 1$呢？
3. $\mathbb{R}$是$\mathbb{Q}$的代数扩张吗？$\mathbb{C}$是$\mathbb{R}$的代数扩张吗？
4. 数值检验$1.532^2 - 2 \approx 0.347$。
:::
