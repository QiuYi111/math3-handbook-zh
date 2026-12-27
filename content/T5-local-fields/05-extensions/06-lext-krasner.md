---
title: 克拉索夫斯基引理
---

一个在$\mathbb{Q}_p$上的多项式的系数只精确到一个很小的误差。如果我们稍改系数，根会怎样变化？由根生成的域又会怎样？对于根，答案是估计式。和第三章一样，$\lVert g \rVert$是$g(x)$各系数绝对值的最大值。

::: lemma lem:lext-continuity (根连续依赖于系数) {lean="none: the proof is long and is left to a later pass"}
设$M$为非阿基米德赋值域。设$g, h \in M[x]$为次数为$n$的首一多项式，且假设$h(x)$在$M$上分解为一次因式的乘积。对$g(x)$的每一个根$\alpha \in M$，存在$h(x)$的一个根$\beta$，使得
$$ \lvert \alpha - \beta \rvert \leq \bigl( \lVert g - h \rVert \cdot \max(1, \lvert \alpha \rvert)^{n - 1} \bigr)^{1/n} . $$ {#eq:lext-continuity}
:::

::: proof
设 $h(x) = \prod_i(x - \beta_i)$。多项式 $g - h$ 的次数至多为 $n - 1$，所以
$$ \prod_{i = 1}^{n} \lvert \alpha - \beta_i \rvert = \lvert h(\alpha) \rvert = \lvert h(\alpha) - g(\alpha) \rvert \leq \lVert g - h \rVert \cdot \max(1, \lvert \alpha \rvert)^{n - 1} . $$
左边$n$个因子中，至少有一个不超过右边的$n$次方根。
:::

指数$\frac1n$是必需的。当$g = x^n$和$h = x^n - \pi$时，$g(x)$的根$0$到$h(x)$的每个根的距离都是$\lvert \pi \rvert^{1/n}$。

对于实数，当$x^2$发生微小变化变为$x^2 + \varepsilon$时，根的域会从$\mathbb{R}$变为$\mathbb{C}$。对于具有重根的多项式，这种情况在$\mathbb{Q}_p$上同样成立：多项式$x^2 - \varepsilon$的根在不同的微小$\varepsilon$下会产生不同的域。如果根互不相同，该域是稳定的。原因见下一命题。

::: theorem thm:lext-krasner (克拉索夫斯基引理)
设$K$是完备的非阿基米德域，设$a, b \in \bar K$，其中$a$在$K$上可分。假设
$$ \lvert b - a \rvert < \lvert a' - a \rvert \quad \text{for all conjugates } a' \neq a \text{ of } a \text{ over } K . $$ {#eq:lext-krasner}
则$K(a) \subseteq K(b)$。
:::

::: proof
设$a''$是$a$在$K(b)$上的共轭。存在一个$K(b)$上的同构$\sigma \colon K(b, a) \to K(b, a'')$，使得$\sigma(a) = a''$。它保持绝对值（@cor:lext-conjugates），所以
$$ \lvert b - a'' \rvert = \lvert \sigma(b - a) \rvert = \lvert b - a \rvert . $$
于是$\lvert a'' - a \rvert \leq \max(\lvert a'' - b \rvert, \lvert b - a \rvert) = \lvert b - a \rvert$。另外，$a''$是$a$在$K$上的共轭。由@eq:lext-krasner，这只有在$a'' = a$时才可能。所以$a$在$K(b)$上没有其他共轭。由于$a$在$K(b)$上可分，它属于$K(b)$。
:::

::: lean thm:lext-krasner
:::

**克拉索夫斯基引理**指出：一个点$b$如果接近$a$，就能确定$a$：由$b$和$K$中的元素，可以通过域运算算出$a$。@fig:lext-krasner给出了这个圆盘。它大到不能再大，并且其中不含其他共轭。

::: figure fig:lext-krasner {fig=t5-lext-krasner width=0.9}
$a$、$a'$、$a''$是$a = \sqrt[3]2$在$\mathbb{Q}_2$上的共轭。每两个之间的距离是$2^{-1/3}$。以$a$为中心、此半径为半径的开圆盘内不含其他共轭。对于这个圆盘中的每个代数元$b$，域$K(b)$包含$K(a)$。三个元素中，只有$a$一定包含在$K(b)$中。
:::

::: proposition prop:lext-near-polynomials (近多项式产生相同的域) {lean="none: the proof needs the continuity of the roots, which this library has not stated yet"}
设$K$是完备且非阿基米德的，设$g \in K[x]$是首一、不可约且分离的，次数为$n \geq 2$的多项式。设$a$是$g(x)$在$\bar K$中的一个根，设$\rho$为$a$到另一个根的最小距离，且$R = \max(1, \lvert a \rvert)$。设$h \in K[x]$是次数为$n$的首一多项式，且
$$ \lVert g - h \rVert < \frac{\rho^n}{R^{n - 1}} . $$ {#eq:lext-krasner-bound}
则$h(x)$不可约且分离，它有一个根$b$，满足$\lvert a - b \rvert < \rho$和$K(b) = K(a)$。
:::

::: proof
由$\bar K$中的@lem:lext-continuity可知，存在$h(x)$的一个根$b$，满足$\lvert a - b \rvert < \rho$。由克拉索夫斯基引理得$K(a) \subseteq K(b)$。因此
$$ n = [K(a) : K] \leq [K(b) : K] \leq n , $$
所以 $K(a) = K(b)$，而 $h(x)$是 $b$的最小多项式。域扩张 $K(a)$中的元素是可分离的，因此 $h(x)$是可分离的。
:::

$\rho$和$R$不依赖于$a$的选择，因为共轭的大小都相同。

::: example ex:lext-near-cubic ($\sqrt[3]2$附近的域)
$g(x) = x^3 - 2$除以$\mathbb{Q}_2$。根为$a$、$a\zeta$和$a\zeta^2$，具有$\zeta^2 + \zeta + 1 = 0$。现在$1 - \zeta$是单位，因为它的范数是$3$。所以$\rho = \lvert a \rvert = 2^{-1/3}$和$R = 1$，上界为$\rho^3 = \frac12$。我们可以将三个系数乘以$4$，域$\mathbb{Q}_2(\sqrt[3]2)$保持不变。例如，$x^3 + 4x + 6$在$\mathbb{Q}_2(\sqrt[3]2)$中有一个根，该根生成此域。

这个界限是充分但非必要的。在@sec:lunr-tame中我们证明，每一个牛顿多边形仅有单一边、斜率为$-\frac13$的三次多项式都给出相同的域，例如$x^3 + 2x + 2$。
:::

::: corollary cor:lext-number-field (局部域来自数域) {lean="none: the proof needs the proposition on near polynomials, which this library has not stated yet"}
设$E$是$\mathbb{Q}_p$的有限扩张，次数为$n$。存在次数为$n$的数域$F \subseteq E$，它在$\mathbb{Q}$上，并在$E$中稠密。因此$E$是$F$在$p$上某个处的完备化。
:::

::: proof
对于$n = 1$取$F = \mathbb{Q}$。设$n \geq 2$，且$E = \mathbb{Q}_p(a)$具有$g(x)$作为$a$（@thm:sepn-primitive-element）的最小多项式。由于$\mathbb{Q}$在$\mathbb{Q}_p$中是稠密的，存在一个首一多项式$h \in \mathbb{Q}[x]$，次数为$n$，满足@eq:lext-krasner-bound。它有一个根$b$，满足$\mathbb{Q}_p(b) = E$，且该多项式在$\mathbb{Q}_p$上不可约，因此也在$\mathbb{Q}$上不可约。故$F = \mathbb{Q}(b)$的次数为$n$。元素$1, b, \dots, b^{n - 1}$是$E$关于$\mathbb{Q}_p$的一组基，且$\mathbb{Q}$在$\mathbb{Q}_p$中是稠密的。所以$F = \bigoplus \mathbb{Q}b^i$在$E$中是稠密的，我们应用@cor:lcmp-recognize。
:::

所以每个特征为$0$的局部域都是数域的完备化（@thm:lcdv-classification）。

::: check chk:lext-krasner
1. 设$a = \sqrt3 \in \bar{\mathbb{Q}}_5$。克拉索夫斯基引理在哪个半径下适用？在这个圆盘中给出一个$b \in \mathbb{Q}_5(\sqrt3)$$b \neq a$。
2. 设$K = \mathbb{F}_p((t))$、$a^p = t$和$b = 0$。定理的哪个假设不成立？结论是否仍然成立？
3. 计算 $x^2 - 5$ 在 $\mathbb{Q}_2$ 上的 @prop:lext-near-polynomials 界限。用 $x^2 - 9$ 证明此处该界限是紧的。
:::
