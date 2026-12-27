---
title: 带有额外自同态的曲线
---

每条椭圆曲线都有自同态$[n]$，其中$n \in \mathbb{Z}$。第 9 章遇到过一条有更多自同态的曲线。在$y^2 = x^3 - x$ 上，映射$[i](x, y) = (-x, iy)$ 满足$[i]^2 = [-1]$（@exr:isog-i-squared）。所以$a + bi \mapsto a + b[i]$ 把高斯整数$\mathbb{Z}[i]$ 映入$\operatorname{End}(E)$，且$\deg(a + b[i]) = a^2 + b^2$（@sec:isog-endomorphisms）。

## 曲线 y^2 = x^3 + 1

设$\omega = (-1 + \sqrt{-3})/2$。则$\omega^2 + \omega + 1 = 0$ 和$\omega^3 = 1$，而$\omega$ 就是 N5 第 13 章中的点$\rho = e^{2\pi i/3}$。在$\mathbb{C}$ 上的曲线$E : y^2 = x^3 + 1$ 上，令
$$ [\omega](x, y) = (\omega x, \ y) , \qquad [\omega](O) = O . $$ {#eq:cmul-omega}
由于$(\omega x)^3 + 1 = x^3 + 1$，这个映射把$E$ 映到自身。它是满足$O \mapsto O$ 的有理映射，其第一坐标$r = \omega x$ 的次数为 1。所以$[\omega]$ 是次数为 1 的自同态，即自同构，且它的三次方是恒等映射。

三点$P$、$[\omega]P$ 和$[\omega]^2P$ 之和为$O$。取$P = (x, y)$，其中$x \neq 0$。直线$Y = y$ 与$E$ 交于满足$X^3 = y^2 - 1 = x^3$ 的点，即$X = x$、$\omega x$ 和$\omega^2 x$。这就是那三个点；同一直线上的三个点$P$、$Q$、$R$ 满足$R = P * Q$，所以由@def:glaw-group 得$P + Q + R = O$。若$x = 0$，则$P = (0, \pm1)$ 被$[\omega]$ 固定。直线$Y = \pm1$ 与$E$ 只在$P$ 处相交，而且是三次，所以仍有$3P = O$。因此
$$ [\omega]^2 + [\omega] + 1 = 0 \quad \text{in } \operatorname{End}(E) . $$ {#eq:cmul-omega-relation}

所以 $a + b\omega \mapsto a + b[\omega]$ 是一个环同态 $\mathbb{Z}[\omega] \to \operatorname{End}(E)$。@thm:isog-endomorphism-classification 的第一部分给出 $\alpha^2 - t\alpha + 1 = 0$ 对于 $\alpha = [\omega]$。减去 @eq:cmul-omega-relation 得到 $(1 + t)\alpha = 0$，且 $\alpha$ 是满射，因此 $t = -1$。故
$$ \deg(a + b[\omega]) = a^2 - ab + b^2 , $$ {#eq:cmul-omega-degree}
$a + b\omega$的范数。它仅在$a = b = 0$时为零，因此这个同态是单射的。

自同态$1 - [\omega]$的度为$1 + 1 + 1 = 3$。特征为0时它是可分的，因此由@thm:isog-kernel-degree可知，它的核有3个点。这些点是$O$和不动点$(0, \pm1)$。

## 内射作为乘法因子

在$\mathbb{C}$上，两个映射都是环面的旋转。由@thm:ctor-j-agree可知，曲线$y^2 = x^3 + ax + b$在$\mathbb{C}$上是$\mathbb{C}/\Lambda$，且$x = \wp(z)$、$y = \wp'(z)/2$、$g_2(\Lambda) = -4a$、$g_3(\Lambda) = -4b$。对于$y^2 = x^3 + 1$，@exr:cmul-lattice-x3-plus-1表明$\omega\Lambda = \Lambda$，也表明对某个$c \in \mathbb{C}^\times$有$\Lambda = c(\mathbb{Z} + \mathbb{Z}\omega)$。

当$\omega\Lambda = \Lambda$时，代换$\lambda = \omega\mu$会重排$\wp$的级数各项。因此$\wp(\omega z) = \omega^{-2}\wp(z) = \omega\wp(z)$，进而$\wp'(\omega z) = \omega^{-3}\wp'(z) = \wp'(z)$。在坐标下，$z \mapsto \omega z$是$(x, y) \mapsto (\omega x, y)$，也就是$[\omega]$。同样，第八章中$y^2 = x^3 - x$的格$\varpi(\mathbb{Z} + \mathbb{Z}i)$有$\wp(iz) = -\wp(z)$和$\wp'(iz) = i\wp'(z)$。因此$z \mapsto iz$是$[i]$。

对定义在$\mathbb{C}$上的每条曲线都成立。由@thm:ctor-maps可知，固定 0 的全纯映射$\mathbb{C}/\Lambda \to \mathbb{C}/\Lambda$是形式为$z \mapsto \alpha z$的映射，且满足$\alpha\Lambda \subseteq \Lambda$。每一个这样的映射都由有理函数给出，且每一个内射都来源于其中某一个@silverman2009，定理 VI.4.1。因此，如同在@thm:isog-endomorphism-classification第3部分的证明一样，
$$ \operatorname{End}(E) \cong R(\Lambda) = \{ \alpha \in \mathbb{C} : \alpha\Lambda \subseteq \Lambda \} , $$ {#eq:cmul-end-lattice}
由@thm:ctor-maps和@thm:isog-kernel-degree后的注记，自同态$\alpha$的度为$[\Lambda : \alpha\Lambda] = |\alpha|^2$，因为特征0中每个同源都可分。由于$R(c\Lambda) = R(\Lambda)$，我们可以在上半平面$\mathbb{H}$中取$\Lambda = \Lambda_\tau = \mathbb{Z} + \mathbb{Z}\tau$，使得$\tau$。

::: lemma lem:cmul-quadratic-tau (额外的乘数)
设$\tau \in \mathbb{H}$。则$R(\Lambda_\tau) \neq \mathbb{Z}$当且仅当存在整数$a, b, c$使$a\tau^2 + b\tau + c = 0$且$a \neq 0$。此时$a\tau \in R(\Lambda_\tau)$。
:::

::: proof
设$\alpha \in R(\Lambda_\tau)$且$\alpha \notin \mathbb{Z}$。则$\alpha = m + n\tau$，并且$\alpha\tau = k + l\tau$，其中$k, l, m, n$是整数。若$n = 0$，则$\alpha = m \in \mathbb{Z}$，所以$n \neq 0$。将第一个方程代入第二个，得$n\tau^2 + (m - l)\tau - k = 0$。反之，设$a\tau^2 + b\tau + c = 0$且$a \neq 0$。则$a\tau \cdot 1 = a\tau$和$a\tau \cdot \tau = -b\tau - c$都属于$\Lambda_\tau$。因此$a\tau \in R(\Lambda_\tau)$，且$a\tau \notin \mathbb{Z}$，因为$\operatorname{Im}(a\tau) \neq 0$。
:::

满足这种方程的$\tau \in \mathbb{H}$称为*虚二次*数。例如$i$、$\omega$、$\sqrt{-2}$和$(1 + \sqrt{-7})/2$，它们是$\tau^2 - \tau + 2 = 0$的根。

::: definition def:cmul-cm (复乘法)
设$E$是定义在$\mathbb{C}$的一个子域$K$上的椭圆曲线。当它在$\mathbb{C}$上的自同构环大于$\mathbb{Z}$时，称$E$具有**复乘法**。我们也将$E$称为CM曲线。
:::

由@eq:cmul-end-lattice和@lem:cmul-quadratic-tau可知，$E$具有复乘法当且仅当它格的$\tau$是虚二次的。此时$\operatorname{End}(E)$可交换且大于$\mathbb{Z}$。因此由@thm:isog-endomorphism-classification第2部分可知，它是某个虚二次域中的序，第10.2节对此有定义。

在$\mathbb{F}_p$上，这一定义说明不了什么，因为弗罗贝尼乌斯自同态的度是$p$，不是平方数，因而在$\mathbb{Z}$中。

## 开场问题

曲线$y^2 = x^3 - x$和$y^2 = x^3 + 1$分别有$j = 1728 = j(i)$和$j = 0 = j(\omega)$。第10.4节求出$j(\sqrt{-2}) = 8000$和$j((1 + \sqrt{-7})/2) = -3375$，它们也是有理数。本章问的是：哪些CM曲线的j不变量是有理数？由@thm:glaw-j-classifies可知，这些正是$\mathbb{C}$上的CM曲线，其定义方程在$\mathbb{Q}$上。

答案是13个值，每个类数为1的序对应一个（@thm:cmul-class-one）。第10.5节会给出这些值。

::: check chk:cmul-examples
1. 证明$(x, y) \mapsto (-x, -iy)$是$y^2 = x^3 - x$的自同态，并用$[i]$表示它。
2. 找出一个数$\alpha \notin \mathbb{Z}$，使得$\alpha\Lambda_{2i} \subseteq \Lambda_{2i}$。
3. $y^2 = x^3 + 1$在$\mathbb{Q}$上是否有复乘法？哪个$\tau \in \mathbb{H}$给出的格与它的格位似？
:::
