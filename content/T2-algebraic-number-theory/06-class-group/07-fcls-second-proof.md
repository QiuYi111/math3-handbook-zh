---
title: 无体积的证明
---

第一个证明使用了第五章的几何数论。阿道夫·赫尔维茨在1895年找到了另一个证明[@hurwitz1895a]。它依赖一种弱形式的带余除法。我们用鸽巢原理证明这个引理。

## 几乎是带余除法

在带余除法的环中，对$a$和$b \neq 0$，我们都能找到$w$，使$a - wb$小于$b$。在大多数环$\mathcal{O}_K$中，这一点不成立，因为数$a/b$可能离每个整数都很远。但$a/b$的某个较早的倍数总是接近某个整数。

::: lemma lem:fcls-hurwitz (赫尔维茨的除法引理)
设$K$是数域。存在正整数$T$，使得对满足$b \neq 0$的所有$a, b \in \mathcal{O}_K$，都有整数$t$满足$1 \leq t \leq T$，以及$w \in \mathcal{O}_K$，满足
$$ \lvert\operatorname{N}(ta - wb)\rvert < \lvert\operatorname{N}(b)\rvert . $$
:::

::: lean lem:fcls-hurwitz
:::

这就是**赫尔维茨的除法引理**。对$T = 1$而言，它就是关于范数的带余除法。思路如下。设$\gamma = a/b$，把倍数$0, \gamma, 2\gamma, \dots$写成整基$\omega_1, \dots, \omega_n$下的坐标。它们的分数部分是单位立方体中的点。我们把立方体分成$m^n$个相等的小立方体。在$m^n + 1$个倍数中，必有两个落在同一个小立方体里，这两个之差是某个倍数$t\gamma$，满足$1 \leq t \leq m^n$，且它接近某个整数$w$。@exr:fcls-hurwitz给出了具体做法和这一值：
$$ T = m^n \quad \text{with} \quad m \geq C = \max_{\sigma}\sum_{i=1}^n \lvert\sigma(\omega_i)\rvert , $$ {#eq:fcls-hurwitz-constant}
其中$\sigma$遍历$K$到$\mathbb{C}$的全部嵌入。

对虚二次域，这个引理可以用图来说明。除以$b$，令$z = a/b$。范数是绝对值的平方，所以引理要求$\lvert tz - w \rvert < 1$，即
$$ \Bigl\lvert z - \frac wt \Bigr\rvert < \frac1t . $$
因此，对满足$w \in \mathcal{O}_K$和$t \leq T$的点$w/t$，以它们为中心、半径为$1/t$的开圆盘必须覆盖$K$的所有点。只要覆盖整个平面就够了。图@fig:fcls-hurwitz展示了$\mathbb{Q}(\sqrt{-5})$的情形。

::: figure fig:fcls-hurwitz {fig=t2-fcls-hurwitz width=0.85}
$\mathbb{Q}(\sqrt{-5})$在复平面上的整数。左边，以整数为中心、半径为$1$的圆盘之间存在空隙，因此无法进行带余除法。右边，以整数一半为中心、半径为$\frac12$的圆盘填满了这些空隙，因此$T = 2$就足够了。
:::

## 从引理到有限性

::: proposition prop:fcls-divisors (一个理想在某个类中的除子)
设$T$如@lem:fcls-hurwitz所述。则$\operatorname{Cl}(K)$的每个类都包含$\mathcal{O}_K$中一个整除理想$(T!)$的理想。因此$\operatorname{Cl}(K)$是有限的。
:::

::: proof
设$\mathfrak{a}$是$\mathcal{O}_K$中给定类的一个非零理想。满足$0 \neq \beta \in \mathfrak{a}$的数$\lvert\operatorname{N}(\beta)\rvert$都是正整数。选取$b \in \mathfrak{a}$，使这个数最小。

设 $a \in \mathfrak{a}$。引理给出 $t \leq T$ 和 $w \in \mathcal{O}_K$，且满足 $\lvert\operatorname{N}(ta - wb)\rvert < \lvert\operatorname{N}(b)\rvert$。数 $ta - wb$ 在 $\mathfrak{a}$ 中，因为 $a$ 和 $b$ 都在其中。由 $b$ 的选取可知它为 $0$。因此 $ta = wb$ 在 $(b)$ 中。数 $t$ 依赖于 $a$，但在所有情况下它都整除 $T!$。所以对所有 $a \in \mathfrak{a}$，有 $T!\,a \in (b)$，即
$$ T!\,\mathfrak{a} \subseteq (b) . $$
现在令$\mathfrak{c} = T!\,b^{-1}\mathfrak{a}$。由包含关系$\mathfrak{c} \subseteq \mathcal{O}_K$，$\mathfrak{c}$是$\mathcal{O}_K$的理想。它是$K^\times$中某个元素的$\mathfrak{a}$倍，所以属于$\mathfrak{a}$的类。由于$b \in \mathfrak{a}$，我们有$T! \in \mathfrak{c}$。所以$(T!) \subseteq \mathfrak{c}$，且$\mathfrak{c}$整除$(T!)$（@prop:idfn-divides）。

由理想的唯一分解，$(T!)$只有有限多个除子。所以类只有有限多个。
:::

::: lean prop:fcls-divisors
:::

这个证明不用体积，也不用判别式。它只需要$\mathcal{O}_K$的有限基、取值为整数的范数，以及理想的唯一分解。同样的论证也适用于有限域上光滑仿射曲线的坐标环。

## 比较两个证明

::: example ex:fcls-two-bounds ($\mathbb{Q}(\sqrt{-5})$的两种证明)
用基$1, \sqrt{-5}$，有$C = 1 + \sqrt5 = 3.236\ldots$，所以由@eq:fcls-hurwitz-constant得$m = 4$和$T = 4^2 = 16$。命题说每个类都包含$(16!)$的一个除子，并且$16! = 20922789888000$。这个理想有很多除子，其范数最大到$(16!)^2$。第一个证明只需要范数不超过$M_K = 2.847\ldots$的理想，而这样的理想有两个。

但@fig:fcls-hurwitz表明，这里$T = 2$就够了。于是每个类都包含$(2) = \mathfrak{p}_2^2$的一个除子。这些除子是$\mathcal{O}_K$、$\mathfrak{p}_2$和$(2)$，所以立刻得到$h_K \leq 2$。
:::

要看出这些圆盘覆盖整个平面，只需看一个格子。利用对称和平移，可设$z = x + yi$，其中$0 \leq x \leq \frac12$，$0 \leq y \leq \frac12\sqrt5$。如果$x^2 + y^2 < 1$，那么$z$在以$0$为圆心的圆盘内。否则$y \geq \sqrt{1 - x^2} \geq \frac12\sqrt3$。所以$z$到直线$y = \frac12\sqrt5$的竖直距离至多为$\frac12\sqrt5 - \frac12\sqrt3 < 0.26$。点$\frac12\sqrt{-5}$和$\frac12(1 + \sqrt{-5})$在这条直线上，它们中有一个到$z$的水平距离至多为$\frac14$。所以$z$到它的距离小于$\frac12$。

一般而言，第一个证明给出的界更好，计算时用它。第二个证明所需理论更少，Mathlib用的就是它：这个Lean库由这类引理推出有限性（见注释）。

::: check chk:fcls-second-proof
1. 对$\mathbb{Q}(i)$和基$1, i$，由@eq:fcls-hurwitz-constant计算$C$、$m$和$T$。哪个$T$是最好的可能值？
2. 为何证明使用$T!$而非$T$？
3. @prop:fcls-divisors的证明在哪里用到$\mathfrak{a}$是理想，而不只是加法群？
:::
