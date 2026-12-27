---
title: 函数的极限
---

公式$f(x) = \dfrac{x^2 - 1}{x - 1}$在$x = 1$处无定义，因为在那里它要求$0/0$。在接近1的点上，它能正常给出数值：

| $x$ | $0.9$ | $0.99$ | $0.999$ | $1.001$ | $1.01$ | $1.1$ |
| --- | --- | --- | --- | --- | --- | --- |
| $f(x)$ | $1.9$ | $1.99$ | $1.999$ | $2.001$ | $2.01$ | $2.1$ |

当$x$接近1时，无论从哪一侧，函数值都趋近于2。在中小学里，这写作$\lim_{x \to 1} f(x) = 2$，并通过约分得到：$f(x) = x + 1$对$x \ne 1$。表格不能证明极限，因为它只显示有限个点。我们需要一种仿照数列极限（@def:sequence-limit）的定义，用$x$到1的距离代替下标$n$。

取$f(x) = x^2$在$a = 1$附近，此时函数值接近$L = 1$。问一个带数值的问题：要让$x^2$与1的差不超过$0.5$，$x$必须多接近1？我们需要$0.5 < x^2 < 1.5$，即$0.707\dots < x < 1.224\dots$。因此每个满足$|x - 1| < 0.22$的$x$都可行。当容差为$0.2$时，同样的计算给出$0.894\dots < x < 1.095\dots$，每个满足$|x - 1| < 0.09$的$x$都可行。@fig:cont-epsilon-delta把这两个答案画成方框。对函数值的容差是高度为$2\varepsilon$的水平带，允许的输入是宽度为$2\delta$的竖直带。竖直带上方的图像始终位于两带交叉形成的方框内。

::: figure fig:cont-epsilon-delta {fig=n1-epsilon-delta width=1}
$x^2$在$a = 1$附近、当$L = 1$时的图像。水平带包含与$L$相差不超过$\varepsilon$的值。在宽度为$2\delta$的竖直带上，图像始终留在方框内。(a) 当$\varepsilon = 0.5$时，每个$\delta \le 0.22$都可行。(b) 当$\varepsilon = 0.2$更小时，方框必须更窄，$\delta \le 0.095$。
:::

一个更小的$\varepsilon$对应一个更小的$\delta$。当能够对每一个$\varepsilon$作出回答时，极限是$L$。有两个细节需要留意。函数在$a$处不一定有定义，而该点的函数值无关紧要，因此我们只关注$x \ne a$。而且必须存在定义域中靠近$a$的点，否则这个问题就空了。

::: definition def:function-limit (函数的极限)
设$D$是一组实数，$f : D \to \mathbb{R}$是一个函数，$a$是实数，使得对每个$r > 0$的区间$(a - r, a + r)$都含有$D$中异于$a$的点。若对每个$\varepsilon > 0$都存在$\delta > 0$使（下略）——数$L$称为函数$f$在$a$处的**极限**，记作$\lim_{x \to a} f(x) = L$或当$x \to a$时$f(x) \to L$。当且仅当：
$$ |f(x) - L| < \varepsilon \quad\text{for all } x \in D \text{ with } 0 < |x - a| < \delta . $$ {#eq:cont-limit-def}
:::

条件$0 < |x - a|$排除了点$a$本身。条件$a$对包含多个点的区间内的每个点以及它的端点都成立。因此，对于定义在区间上的函数来说，这并不构成限制。有了这个条件，函数在$a$处至多有一个极限。

::: proposition prop:cont-limit-unique (极限是唯一的)
如果$\lim_{x \to a} f(x) = L$和$\lim_{x \to a} f(x) = M$，那么$L = M$。
:::

::: proof
假设$L \ne M$，并令$\varepsilon = |L - M|/2 > 0$。两个极限分别给出数$\delta_1$和$\delta_2$。令$\delta$为两者中较小者，并选取一点$x \in D$满足$0 < |x - a| < \delta$，该点由$a$的条件保证存在。则$|L - M| \le |L - f(x)| + |f(x) - M| < 2\varepsilon = |L - M|$，这是不可能的。
:::

::: lean prop:cont-limit-unique
:::

证明$\lim_{x \to a} f(x) = L$就是一个配方，把每个$\varepsilon$变成$\delta$。我们像处理数列那样找出这个配方：把$|f(x) - L|$写成因子$|x - a|$乘以某量，并对这个量作估计。

::: example ex:cont-limit-proofs (从定义求极限)
1. $\lim_{x \to 3} (2x + 1) = 7$. 这里 $|(2x + 1) - 7| = 2|x - 3|$. 已知 $\varepsilon > 0$，令 $\delta = \varepsilon/2$. 若 $0 < |x - 3| < \delta$，则 $|(2x + 1) - 7| < 2\delta = \varepsilon$.
2. $\lim_{x \to 1} x^2 = 1$。这里$|x^2 - 1| = |x - 1|\,|x + 1|$。第二个因子不是常数，所以先把$x$限制在1附近：若$|x - 1| < 1$，则$0 < x < 2$且$|x + 1| < 3$。给定$\varepsilon > 0$，取$\delta = \min(1, \varepsilon/3)$。若$0 < |x - 1| < \delta$，则$|x^2 - 1| < 3\delta \le \varepsilon$。当$\varepsilon = 0.5$时，这给出$\delta = 1/6$，比@fig:cont-epsilon-delta中最佳的$\delta \approx 0.22$要小。任何可行的$\delta$都足够。
3. $\lim_{x \to 1} \dfrac{x^2 - 1}{x - 1} = 2$。当$x \ne 1$时，函数等于$x + 1$，所以$|f(x) - 2| = |x - 1|$，且$\delta = \varepsilon$可行。定义从不考察$x = 1$。
4. $\lim_{x \to 2} \dfrac1x = \dfrac12$。这里$\left|\dfrac1x - \dfrac12\right| = \dfrac{|x - 2|}{2|x|}$。若$|x - 2| < 1$，则$x > 1$，从而该分式小于$|x - 2|/2$。所以$\delta = \min(1, 2\varepsilon)$可行。
:::

::: example ex:cont-no-limit (没有极限的函数)
令$x < 0$时$H(x) = 0$，$x \ge 0$时$H(x) = 1$。我们证明$H$在0处无极限。假设$\lim_{x \to 0} H(x) = L$，取$\varepsilon = \tfrac12$。每个区间$(-\delta, \delta)$中都含有满足$H(x) = 0$的点$x < 0$，以及满足$H(x) = 1$的点$x > 0$。这两个值都将与$L$相差不到$\tfrac12$，所以$1 = |1 - 0| < \tfrac12 + \tfrac12$，这是矛盾的。
:::

函数$H$没有极限，是因为它在0的两侧表现不同。每侧单独看都表现良好，而单侧极限只关注一侧。@fig:cont-one-sided展示了一个两侧趋近于不同高度的函数。

::: figure fig:cont-one-sided {fig=n1-one-sided-limits width=0.8}
函数对$x < 1$为$f(x) = 1 + x^2/2$，对$x \ge 1$为$f(x) = x - \tfrac12$。从左边看，数值趋近于$\tfrac32$（空心点）；从右边看，数值趋近于$\tfrac12$，这也是$f(1)$（实心点）。两个单侧极限存在但不同，因此$\lim_{x \to 1} f(x)$不存在。
:::

::: definition def:one-sided-limit (单侧极限)
设 $f : D \to \mathbb{R}$，设 $a$为一个数，使得每个区间 $(a, a + r)$满足 $r > 0$都包含 $D$的一个点。数 $L$是 $f$在 $a$处从右侧的**单侧极限**，记作 $\lim_{x \to a^+} f(x) = L$，当对任意 $\varepsilon > 0$，存在 $\delta > 0$，使得对所有 $x \in D$满足 $a < x < a + \delta$都有 $|f(x) - L| < \varepsilon$。从左侧的极限 $\lim_{x \to a^-} f(x)$与 $a - \delta < x < a$相同。
:::

对于上面的$H$，有$\lim_{x \to 0^-} H(x) = 0$和$\lim_{x \to 0^+} H(x) = 1$：在每一侧，函数都是常数，所以每个$\delta$都适用。在区间的端点处，只存在一侧。例如$\lim_{x \to 0^+} \sqrt x = 0$，因为当$0 < x < \varepsilon^2$时，有$\sqrt x < \varepsilon$。

::: proposition prop:cont-two-sides (一个极限是两个相等的单侧极限。)
设$a$在每个区间$(a - r, a + r)$内，$D$的两侧都有点。那么$\lim_{x \to a} f(x) = L$当且仅当在$a$处的两个单侧极限都存在，且都等于$L$。
:::

::: proof
如果$\lim_{x \to a} f(x) = L$，那么对$\varepsilon$的这个$\delta$在每一侧都适用，因为$a < x < a + \delta$和$a - \delta < x < a$都推出$0 < |x - a| < \delta$。反过来，设两个单侧极限都存在且等于$L$，并设$\varepsilon > 0$。两侧分别给出$\delta_1$和$\delta_2$。取$\delta = \min(\delta_1, \delta_2)$，则满足$0 < |x - a| < \delta$的每个$x$都落在某一侧，所以$|f(x) - L| < \varepsilon$。
:::

最后一种极限让$x$无界增大。函数$f(x) = \dfrac{2x + 1}{x + 1}$在$x = 1, 5, 100$处的值依次为$1.5$、$1.833\dots$、$1.990\dots$。这些值趋向 2，而@fig:cont-limit-at-infinity显示图像进入以 2 为中心的一条带，并始终留在其中。现在问题不再是“离$a$有多近”，而是“有多大”。

::: figure fig:cont-limit-at-infinity {fig=n1-limit-at-infinity width=0.8}
$f(x) = (2x + 1)/(x + 1) = 2 - 1/(x + 1)$的图像。当$\varepsilon = 0.2$时，对所有$x > M = 4$，图像都留在带$|y - 2| < \varepsilon$内。$\varepsilon$越小，所需要的$M$就越大。
:::

::: definition def:limit-at-infinity (无穷处的极限)
设 $f : D \to \mathbb{R}$，其中 $D$无上界。数 $L$是 $f$在无穷处的**极限**，记为 $\lim_{x \to \infty} f(x) = L$，当对任意 $\varepsilon > 0$，存在一个数 $M$，使得 $|f(x) - L| < \varepsilon$对所有满足 $x > M$的 $x \in D$成立。极限 $\lim_{x \to -\infty} f(x)$与 $x < M$相同，当集合 $D$无下界时成立。
:::

在这个例子中，$|f(x) - 2| = \dfrac{1}{x + 1}$，当$x > 1/\varepsilon - 1$时，它小于$\varepsilon$。所以$M = 1/\varepsilon - 1$可用，取$\varepsilon = 0.2$得$M = 4$，如图所示。数列$(a_n)$是定义在$D = \{1, 2, 3, \dots\}$上的函数；按@def:limit-at-infinity，它有@def:sequence-limit。

::: remark rem:cont-infinite-limits (无穷极限)
函数在一点附近也可以无界增长。当对每个数$K$，都存在一个$\delta > 0$，使得对所有满足$0 < |x - a| < \delta$的$x \in D$都有$f(x) > K$时，我们写$\lim_{x \to a} f(x) = \infty$。例如$\lim_{x \to 0} 1/x^2 = \infty$，取$\delta = 1/\sqrt K$，对$K > 0$成立。把相应的说法换一下，就得到$\lim_{x \to \infty} f(x) = \infty$和单侧极限的情形。无穷极限是极限不存在的一种情形，只是描述得更精确。
:::

::: pitfall pit:cont-plug-in
在中学里，求极限常常是把$x = a$代入公式。这不是定义，而且可能得到错误答案。例如$H$在@ex:cont-no-limit中，函数值$H(0) = 1$存在，但极限不存在；而对于$(x^2 - 1)/(x - 1)$，极限存在，但函数值不存在。极限只看$a$附近的点，从不看$a$本身。代入$x = a$恰好只对@sec:cont-continuity中的连续函数正确。
:::

::: check chk:cont-function-limits
1. 对于$\lim_{x \to 4} (5 - 3x) = -7$，给出一个$\delta$，使其适用于$\varepsilon = 0.03$，并给出$\delta$关于$\varepsilon$的公式。
2. 求 $\lim_{x \to 0^-} \dfrac{|x|}{x}$ 和 $\lim_{x \to 0^+} \dfrac{|x|}{x}$。$\lim_{x \to 0} \dfrac{|x|}{x}$ 是否存在？
3. 对于$\lim_{x \to \infty} \dfrac{x}{x + 3} = 1$，找出一个适用于$\varepsilon = 0.01$的$M$。
:::
