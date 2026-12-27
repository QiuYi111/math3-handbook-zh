---
title: 负 Pell 方程与一般 Pell 方程
---

## 负佩尔方程

方程$x^2 - d y^2 = -1$称为**负佩尔方程**。对于$d = 2$，它有解$(1, 1)$；而对于$d = 3$，它没有解：平方数模3只能为$0$或$1$，所以$x^2 \equiv -1 \pmod 3$不可能成立。连分数可以判定所有情况。

::: theorem thm:pell-negative (负佩尔方程)
方程$x^2 - d y^2 = -1$有整数解，当且仅当$\sqrt d$的周期长度$k$为奇数。此时它的最小正解$\eta = p_{k-1} + q_{k-1}\sqrt d$满足$\eta^2 = \varepsilon$。
:::

::: proof
一个解满足$y \neq 0$，因此改变符号可得到正解。由@thm:pell-from-cf，方程$\pm 1$的正解为$(p_{jk-1}, q_{jk-1})$，其符号为$(-1)^{jk}$。若$k$为偶数，则所有符号都是$+1$，方程$-1$无解。若$k$为奇数，则由$j = 1$得到方程$-1$的最小正解$\eta$，由$j = 2$得到$\varepsilon$。此时$\eta^2 > 1$的范数为$(-1)^2 = 1$，所以由@thm:pell-all-solutions可知$\eta^2 = \varepsilon^n$，其中$n \geq 1$。由于$1 < \eta < \varepsilon$，我们得到$\eta^2 < \varepsilon^2$，因此$n = 1$。
:::

对于$d = 61$这得到$\eta = 29718 + 3805\sqrt{61}$和$\eta^2 = 1766319049 + 226153980\sqrt{61}$。@fig:pell-period-parity显示了具有奇数周期的$d \leq 100$。一个简单条件可排除许多情况。

::: figure fig:pell-period-parity {fig=t1-pell-period-parity width=0.95}
满足方程$x^2 - d y^2 = -1$有解的整数$d \leq 100$用橙色标出，平方数用灰色标出。每个格子中的小数字是$\sqrt d$的周期长度；它恰好在橙色格子中为奇数。每个满足$p \equiv 1 \pmod 4$的素数都是橙色。
:::

若$x^2 - d y^2 = -1$，则$x^2 \equiv -1$对每个素数$p \mid d$都成立。由补充定理（@thm:qres-supplements），$-1$是奇素数$p$模下的平方，当且仅当$p \equiv 1 \pmod 4$。另外$x^2 \equiv -1 \pmod 4$不可能成立。因此，若$d$满足$4 \mid d$，或有素因子满足$p \equiv 3 \pmod 4$，则无解。逆命题不成立：$d = 34 = 2 \cdot 17$通过此检验，但$\sqrt{34} = [5; \overline{1, 4, 1, 10}]$的周期为偶数。对于满足$d = p \equiv 1 \pmod 4$的素数，总有解（@exr:pell-prime-negative）。

## 一般方程

现在设$N \neq 0$为任意整数，考虑$x^2 - d y^2 = N$。将Pell方程的一个解$\beta = x + y\sqrt d$乘以另一个解$\varepsilon^n$，得到一个新的解，因为$N(\beta \varepsilon^n) = N(\beta)$。我们称两个范数为$N$的解等价，如果它们的商是$\pm\varepsilon^n$。每个等价类都包含一个窗口大小有界的解。

::: proposition prop:pell-general-classes (解的类别)
设$N \neq 0$。方程$N(\alpha) = N$在$\mathbb{Z}[\sqrt d]$中的每个解$\alpha > 0$都可写成$\beta \varepsilon^n$，其中$n \in \mathbb{Z}$唯一，且$\beta$唯一并满足
$$
\sqrt{|N|} \leq \beta < \varepsilon \sqrt{|N|} .
$$
这样的$\beta = u + v\sqrt d$满足$|u| \leq (\varepsilon + 1)\sqrt{|N|}/2$和$|v| \leq (\varepsilon + 1)\sqrt{|N|}/(2\sqrt d)$。因此只有有限多个类，而窗口在每个类中给出一个解。
:::

::: proof
如同@thm:pell-all-solutions，存在唯一的$n$满足$\varepsilon^n \sqrt{|N|} \leq \alpha < \varepsilon^{n+1} \sqrt{|N|}$。设$\beta = \alpha \varepsilon^{-n}$；它具有范数$N$，且位于窗内。因此$|\beta'| = |N|/\beta$属于$(\sqrt{|N|}/\varepsilon, \sqrt{|N|}]$。所以$|u| = |\beta + \beta'|/2$与$|v| = |\beta - \beta'|/(2\sqrt d)$至多为$(\varepsilon + 1)\sqrt{|N|}/2$和$(\varepsilon + 1)\sqrt{|N|}/(2\sqrt d)$。窗内两个相差因子$\varepsilon^j$的解具有$j = 0$，因为窗的长度小于因子$\varepsilon$。
:::

为找出所有解，列出由界限允许的有限多个$(u, v)$，保留范数为$N$的那些，再将每一个乘以$\pm\varepsilon^n$。若列表为空，则该方程无解。

::: example ex:pell-general-7 (方程 $x^2 - 2y^2 = 7$)
这里$\varepsilon = 3 + 2\sqrt 2 \approx 5.83$，$\sqrt 7 \approx 2.65$，所以$|v| \leq 6.83 \cdot 2.65/(2\sqrt 2) < 6.4$。尝试$v = 0, \dots, 6$，数$7 + 2v^2$只有在$v = 1$和$v = 3$时才是平方数。窗口$[2.65, 15.42)$包含$3 + \sqrt 2 \approx 4.41$和$5 + 3\sqrt 2 \approx 9.24$，但不含$3 - \sqrt 2$和$5 - 3\sqrt 2$。所以有两个类，每个解都是$\pm(3 + \sqrt 2)\varepsilon^n$或$\pm(5 + 3\sqrt 2)\varepsilon^n$。@fig:pell-general画出了它们。
:::

::: figure fig:pell-general {fig=t1-pell-general width=0.7}
$x^2 - 2y^2 = 7$的右支及格点。$3 + \sqrt 2$所在的类为蓝色，$5 + 3\sqrt 2$所在的类为橙色；窗口代表元$(3, 1)$和$(5, 3)$画得较大。沿该支向上，颜色交替出现。
:::

一个类的共轭也是一个类：因为$3 - \sqrt 2 = (5 + 3\sqrt 2)\varepsilon^{-1}$，所以这里两个类互为共轭。对于$N = \pm 1$，由@thm:pell-all-solutions可知只有一个类。第9章将讨论其他二次方程，T2则用二次域的理想来解释这些类。

::: check chk:pell-general
1. 用两种方法证明$x^2 - 7y^2 = -1$无解：模7，以及利用$\sqrt 7$的周期。
2. $\sqrt{17}$的周期是奇数吗？求$x^2 - 17y^2 = -1$的最小正解。
3. 求$x^2 - 3y^2 = -2$的窗口范围$|v|$。
:::
