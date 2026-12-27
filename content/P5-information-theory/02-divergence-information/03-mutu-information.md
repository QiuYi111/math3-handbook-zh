---
title: 互信息
---

两封信$X$和$Y$被寄给一位朋友。一位玩家知道两个边缘分布，但不知道这两封信相互依赖，于是他按分布$P_X(x) P_Y(y)$来计算。他因这个错误信念付出代价，即真实联合分布与乘积分布之间的分歧。这个代价衡量$X$和$Y$相互说明了多少信息。

::: definition def:mutu-information (互信息) {lean="none: not in Mathlib"}
设$X$和$Y$为取值于有限集合的随机变量。$X$与$Y$的**互信息**是
$$ I(X; Y) = \sum_{x, y} P_{XY}(x, y) \log \frac{P_{XY}(x, y)}{P_X(x) P_Y(y)} . $$ {#eq:mutu-information}
这是$P_{XY}$相对于两个独立变量的分布的散度，这两个独立变量具有相同的边缘分布。
:::

若$P_{XY}(x, y) > 0$，则$P_X(x)$和$P_Y(y)$也为正数。因此互信息总是有限的。由@thm:mutu-nonnegative可知它永不为负，且当且仅当$X$和$Y$相互独立时等于$0$。它具有对称性：$I(X; Y) = I(Y; X)$。逗号将变量合并为一组，因此$I(X; Y, Z)$表示$X$与组合$(Y, Z)$之间的信息量。

::: proposition prop:mutu-forms (互信息的四种形式) {lean="none: not in Mathlib"}
对所有取有限多个值的$X$和$Y$，
$$ I(X; Y) = H(X) + H(Y) - H(X, Y) = H(X) - H(X \mid Y) = H(Y) - H(Y \mid X) . $$ {#eq:mutu-forms}
如果$W_x$是$Y$在$X = x$条件下的条件分布，那么还有
$$ I(X; Y) = \sum_{x : P_X(x) > 0} P_X(x) \, D(W_x \,\Vert\, P_Y) . $$ {#eq:mutu-mean-divergence}
:::

::: proof
@eq:mutu-information的所有项与$P_{XY}(x, y) > 0$相乘后均为有限值。将对数写成$\log \frac1{P_X(x)} + \log \frac1{P_Y(y)} - \log \frac1{P_{XY}(x, y)}$。第一部分的平均值为$H(X)$，因为对$y$求和得到$P_{XY}(x, y)$的和为$P_X(x)$。同样地，其他部分分别给出$H(Y)$和$H(X, Y)$。由@thm:entr-chain-rule得$H(X, Y) = H(Y) + H(X \mid Y) = H(X) + H(Y \mid X)$。这得到@eq:mutu-forms。

对于@eq:mutu-mean-divergence使用@prop:mutu-divergence-chain。$P_{XY}$及其与乘积的边际分布均为$P_X$，因此它们的散度为$0$。$y$在$x$条件下的条件分布分别为$W_x$和$P_Y$。
:::

所以$I(X; Y)$是$Y$使$X$平均减少不确定性的比特数，反过来也一样。因此得到$I(X; Y) \le \min(H(X), H(Y))$。对于$Y = X$，我们有$I(X; X) = H(X)$。@fig:mutu-bars展示了这些量之间的关系。

::: figure fig:mutu-bars {fig=p5-mutu-bars width=1.0}
表格中@ex:mutu-table的数值以条形图的形式显示在同一个刻度上。$H(X, Y) = 2.366$的条形被$H(X) = 1$和$H(Y \mid X) = 1.366$覆盖，也被$H(X \mid Y) = 0.785$和$H(Y) = 1.581$覆盖。信息$I(X; Y) = 0.215$是$H(X)$和$H(Y)$条形图的重叠部分。
:::

::: example ex:mutu-table (第一章的表格)
设$X$有两个取值，$Y$有三个取值，其联合概率为
$$ \begin{array}{c|ccc} & y_1 & y_2 & y_3 \\ \hline x_1 & 0.3 & 0.1 & 0.1 \\ x_2 & 0.05 & 0.25 & 0.2 \end{array} $$
熵分别为 $H(X) = 1$、$H(Y) = 1.5813$ 和 $H(X, Y) = 2.3660$。共 $I(X; Y) = 1 + 1.5813 - 2.3660 = 0.2153$ 位。

形式@eq:mutu-mean-divergence显示信息的来源。$Y$定律是$(0.35, 0.35, 0.3)$。在给定$x_1$的情况下，它是$(0.6, 0.2, 0.2)$，其发散为$0.1881$。在给定$x_2$的情况下，它是$(0.1, 0.5, 0.4)$，其发散为$0.2426$。均值是$0.2153$。
:::

::: example ex:mutu-two-bits (两个比特及其和)
设$X$和$Y$为相互独立的公平比特，且$S = X + Y$。$S$在$\{0, 1, 2\}$上的分布为$(\frac14, \frac12, \frac14)$，因此$H(S) = 1.5$。若已知$X$，$S$仍具有$Y$的不确定性，其为$1$比特。所以$I(X; S) = 1.5 - 1 = 0.5$。

我们可以从另一侧验证这一点。对于$S = 0$或$S = 2$，我们知道$X$，而对于$S = 1$，我们对其一无所知。因此得到$H(X \mid S) = \frac12$和$I(X; S) = 1 - \frac12$。数对$(X, Y)$确定了$S$，所以得到$I(X, Y; S) = H(S) = 1.5$。
:::

::: example ex:mutu-noisy-bit (一位比特的噪声副本)
设$X$为一个比特，其值为$\mathbb{P}(X = 1) = a$，设$Y$为二元对称信道的输出，噪声为$p$。已知$X$时，$Y$的分布具有熵$h(p)$，无论输入如何。输出为$1$的概率是$a * p$。所以
$$ I(X; Y) = h(a * p) - h(p) . $$ {#eq:mutu-noisy-bit}
对于$p = 0.1$而言，这是$1 - 0.469 = 0.531$持续一段时间，以及$h(0.18) - h(0.1) = 0.211$对于$a = 0.1$。
:::

## 在给定第三个变量的情况下的信息

::: definition def:mutu-conditional (条件互信息) {lean="none: not in Mathlib"}
设$X, Y, Z$为取值于有限集合的随机变量。对于$z$满足$\mathbb{P}(Z = z) > 0$，令$I(X; Y \mid Z = z)$为在给定$Z = z$的条件下$X$与$Y$的互信息。**条件互信息**是
$$ I(X; Y \mid Z) = \sum_{z : \mathbb{P}(Z = z) > 0} \mathbb{P}(Z = z) \, I(X; Y \mid Z = z) . $$ {#eq:mutu-conditional}
:::

这是一个非负数的平均值。因此，$I(X; Y \mid Z) \ge 0$成立，当且仅当$X$和$Y$在每个正概率值$z$下相互独立。对每个$z$应用@prop:mutu-forms，并取平均值。这得到
$$ I(X; Y \mid Z) = H(X \mid Z) - H(X \mid Y, Z) = H(Y \mid Z) - H(Y \mid X, Z) . $$ {#eq:mutu-conditional-forms}

::: theorem thm:mutu-chain-rule (信息的链式法则) {lean="none: not in Mathlib"}
对于取有限个值的随机变量$X_1, \ldots, X_n, Y, Z$，
$$ I(X_1, \ldots, X_n; Y) = \sum_{i=1}^n I(X_i; Y \mid X^{i-1}) , $$ {#eq:mutu-chain-rule}
$$ I(X_1, \ldots, X_n; Y \mid Z) = \sum_{i=1}^n I(X_i; Y \mid X^{i-1}, Z) . $$ {#eq:mutu-chain-rule-z}
对于$i = 1$没有条件$X^{i-1}$。
:::

::: proof
带有常数$Z$的第二个公式就是第一个公式。使用@thm:entr-chain-rule的第3部分，并满足条件$Z$和条件$(Y, Z)$：
$$ H(X^n \mid Z) = \sum_{i=1}^n H(X_i \mid X^{i-1}, Z) , \qquad H(X^n \mid Y, Z) = \sum_{i=1}^n H(X_i \mid X^{i-1}, Y, Z) . $$
所有这些数都是有限的。由@eq:mutu-conditional-forms可知，左右两边的差是$I(X^n; Y \mid Z)$。索引为$i$的项的差是$I(X_i; Y \mid X^{i-1}, Z)$。
:::

变量的顺序是自由的。对于三个变量，这会给出同一个数的两种展开形式，
$$ I(X; Y, Z) = I(X; Y) + I(X; Z \mid Y) = I(X; Z) + I(X; Y \mid Z) . $$ {#eq:mutu-two-expansions}
本章大多数证明都从这两行开始。一个结论是：变量越多，并不意味着信息越少：$I(X; Y) \le I(X; Y, Z)$。

在@ex:mutu-two-bits，$I(X, Y; S) = I(X; S) + I(Y; S \mid X)$。第一项是$0.5$。若$X$已知，则$S$精确地说明了$Y$，因此第二项是$1$。和为$1.5$，如前所述。

::: pitfall pit:mutu-condition (一个条件可以增加或减少信息。)
一个条件在平均情况下不会增加熵，由@thm:entr-conditioning可知。对于信息而言，并没有这样的规则。设$X$和$Y$为独立的公平比特，且设$Z = X + Y$模$2$。则$I(X; Y) = 0$成立。但如果已知$Z$，$Y$可推出$X$，因此$I(X; Y \mid Z) = 1$成立。该条件产生了信息。

现在设$X = Y = Z$为一个公平比特。则$I(X; Y) = 1$。若已知$Z$，则无需再学习任何内容，因此$I(X; Y \mid Z) = 0$。此处条件会破坏信息。
:::

@fig:mutu-xor比较两种情形。许多书籍将熵画成三个重叠的圆盘。三个圆盘共有的区域大小为$I(X; Y) - I(X; Y \mid Z)$。对于第一个三元组，其大小是$-1$。因此，没有任何一幅包含三个点集的图能同时适用于所有三元组。

::: figure fig:mutu-xor {fig=p5-mutu-xor width=1.0 panels=2}
$X$与$Y$之间，在满足条件$Z$前后，关于两组公平比特的信息。左图：$Z = X + Y$模$2$。信息从$0$上升至$1$。右图：$X = Y = Z$。信息从$1$下降至$0$。
:::

何时一个条件仅增加信息？如果$X$和$Z$相互独立，那么@eq:mutu-two-expansions给出
$$ I(X; Y) \le I(X; Y, Z) = I(X; Z) + I(X; Y \mid Z) = I(X; Y \mid Z) . $$ {#eq:mutu-independent-condition}

::: check chk:mutu-information
1. 设 $X$ 在 $\{1, 2, 3, 4\}$ 上服从均匀分布，且当 $X$ 为偶数时，$Y$ 等于 $1$，否则等于 $0$。求 $I(X; Y)$。
2. 一个哈希函数将每个密码映射到一个$20$位的词。设$X$是一个随机密码，其长度为$H(X) = 30$，其哈希值为$Y$。$I(X; Y)$最大可以是多少？
3. 设$X_1, X_2, X_3$为独立的公平比特，$Y = X_1 + X_2 + X_3$模$2$。求@eq:mutu-chain-rule的前三项。
:::
