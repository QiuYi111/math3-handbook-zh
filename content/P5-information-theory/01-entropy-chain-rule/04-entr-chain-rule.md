---
title: 链式法则
---

告诉你一对字母$(X, Y)$。你可以一步得知它，也可以先得知$X$，再得知$Y$。两种方式的惊讶量相同，因为$p(x, y) = p(x) \, p(y \mid x)$，而对数把乘积变成和。对这个等式取平均，就得到本书最常用的公式。

::: definition def:entr-conditional (联合熵与条件熵) {lean="none: planned, with a joint law on a finite product"}
设$X$和$Y$为取值于有限字母表的变量。**联合熵**$H(X, Y)$是数对$(X, Y)$的熵。对于$x$与$p(x) > 0$，令
$$ H(Y \mid X = x) = \sum_{y : p(y \mid x) > 0} p(y \mid x) \log \frac1{p(y \mid x)} , $$
$Y$在给定$X = x$条件下的条件分布的熵。随机变量$Y$在给定$X$条件下的**条件熵**是期望值。
$$ H(Y \mid X) = \sum_{x : p(x) > 0} p(x) \, H(Y \mid X = x) . $$
:::

这里有两个名称相似的概念。$H(Y \mid X = x)$是一次观测后对$Y$的不确定性。$H(Y \mid X)$是一个数，是对所有观测取平均。把$p(x) p(y \mid x) = p(x, y)$代入定义：
$$ H(Y \mid X) = \sum_{(x, y) : p(x, y) > 0} p(x, y) \log \frac1{p(y \mid x)} . $$ {#eq:entr-conditional}

如果$X$和$Y$相互独立，则$p(y \mid x) = p(y)$，且$H(Y \mid X) = H(Y)$。如果$Y = f(X)$，则每个条件概率定律都是必然定律，且$H(Y \mid X) = 0$。

条件中的变量可以是成对或更长的词。所以$H(Y \mid X, Z)$是$Y$在成对$(X, Z)$条件下的条件熵，左端变量也可以是成对的，例如$H(X, Y \mid Z)$。

::: theorem thm:entr-chain-rule (链式法则) {lean="none: planned"}
设所有变量的取值均来自有限字母表。

1. $H(X, Y) = H(X) + H(Y \mid X) = H(Y) + H(X \mid Y)$.
2. $H(X_1, \ldots, X_n) = \displaystyle\sum_{i=1}^{n} H(X_i \mid X^{i-1})$，其中第一项是$H(X_1)$。
3. $H(X_1, \ldots, X_n \mid Z) = \displaystyle\sum_{i=1}^{n} H(X_i \mid X^{i-1}, Z)$，其中第一项是$H(X_1 \mid Z)$。对于两个变量，这是$H(X, Y \mid Z) = H(X \mid Z) + H(Y \mid X, Z)$。
:::

这是**熵的链式法则**。

::: proof
*第1部分.* 设$p(x, y) > 0$。则$p(x) > 0$；对$p(x, y) = p(x) \, p(y \mid x)$取对数，得
$$ \log \frac1{p(x, y)} = \log \frac1{p(x)} + \log \frac1{p(y \mid x)} . $$
乘以 $p(x, y)$，并对所有配对求和，得到 $p(x, y) > 0$。左边变为 $H(X, Y)$。最后一项通过 @eq:entr-conditional 变为 $H(Y \mid X)$。在中间项中，$p(x, y)$ 对 $y$ 的和为 $p(x)$，因此变为 $\sum_x p(x) \log(1/p(x)) = H(X)$。对于第二个方程，交换 $X$ 和 $Y$。

*第2部分.* 对$n = 1$，这就是$H(X_1) = H(X_1)$。设$n \ge 2$，并假设公式对$n - 1$个变量成立。对$X^{n-1}$和$X_n$这一对变量用第1部分，得$H(X^n) = H(X^{n-1}) + H(X_n \mid X^{n-1})$。再用$n - 1$个变量的公式，证明就完成了。

*第3部分.* 设$p(z) > 0$，并在给定$Z = z$的条件下用第2部分。对满足$p(w \mid z) > 0$的词$w$，给定$X^{i-1} = w$时$X_i$的分布，就是给定$X^{i-1} = w$和$Z = z$时的分布。所以
$$ H(X^n \mid Z = z) = \sum_{i=1}^n \sum_{w : p(w \mid z) > 0} p(w \mid z) \, H(X_i \mid X^{i-1} = w, Z = z) . $$
乘以$p(z)$，并对所有$z$求和，其中$p(z) > 0$成立。左边变为$H(X^n \mid Z)$。由于$p(z) \, p(w \mid z) = p(w, z)$，索引为$i$的项变为$H(X_i \mid X^{i-1}, Z)$。
:::

@fig:entr-chain用一根切成两种方式的条形，展示了第1部分。

::: figure fig:entr-chain {fig=p5-entr-chain width=0.9}
@ex:entr-table所示表格的链式法则。条形的长度为$H(X, Y) = 2.366$。上面的切法为$H(X) + H(Y \mid X) = 1 + 1.366$，下面的切法为$H(Y) + H(X \mid Y) = 1.581 + 0.785$。
:::

::: example ex:entr-table-chain (再看表格)
对于@ex:entr-table的表格，六种可能给出$H(X, Y) = 2.366$。各行的概率分别为$\frac12$和$\frac12$，所以$H(X) = 1$。各列的概率分别为0.35、0.35和0.3，所以$H(Y) = 1.581$。链式法则给出
$$ H(Y \mid X) = 2.366 - 1 = 1.366 , \qquad H(X \mid Y) = 2.366 - 1.581 = 0.785 . $$

我们用定义检验最后一个数值。已知$Y = 1$时，字母$X$服从分布$(\frac67, \frac17)$；已知$Y = 2$时，服从分布$(\frac27, \frac57)$；已知$Y = 3$时，服从分布$(\frac13, \frac23)$。对应的熵分别为0.592、0.863和0.918。它们的平均是$0.35 \cdot 0.592 + 0.35 \cdot 0.863 + 0.3 \cdot 0.918 = 0.785$。@fig:entr-table显示这三个数值。

注意$H(Y \mid X)$和$H(X \mid Y)$并不相等。$X$和$Y$共有的部分是相同的：$H(X) - H(X \mid Y) = 0.215 = H(Y) - H(Y \mid X)$。第二章会给这个数起个名字。
:::

::: figure fig:entr-table {fig=p5-entr-table width=0.8}
@ex:entr-table的联合分布律，每个$Y$取值的条形图。条形图的宽度是$p(y)$，它的两部分表示$X$的条件分布律。每根条形图上方标注$H(X \mid Y = y)$。用这些宽度作权重，求这三个数的平均，得到$H(X \mid Y) = 0.785$。
:::

## 长链

要找出复杂物体的熵，逐步构建它，并累加每一步的不确定性。

::: example ex:entr-deck (一副洗牌的扑克牌)
一副52张牌被充分洗匀，所以$52!$种排列的可能性相同。那么熵是$\log 52! = 225.58$比特。链式法则逐张卡片算，也得到同样的数。第一张牌在52种取值上均匀分布。已知前$i - 1$张牌后，第$i$张牌在剩下的$53 - i$张牌上均匀分布。所以
$$ H(X_1, \ldots, X_{52}) = \sum_{i=1}^{52} \log (53 - i) = \log 52! . $$
这些卡片远不是相互独立的。最后一张牌增加的熵是$\log 1 = 0$：当你已经看过51张牌时，你就知道它是什么了。
:::

::: example ex:entr-switch (会记住的灯)
一盏灯每晚只有开或关两种状态，第1天开和关的概率都是$\frac12$。每晚它以0.1的概率改变状态，与之前的所有状态无关。设$X_i$为它在第$i$天的状态。则$H(X_1) = 1$。已知过去$x^{i-1}$的状态，状态$X_i$与$x_{i-1}$不同的概率是0.1，因此对$i \ge 2$有$H(X_i \mid X^{i-1}) = h(0.1)$。所以
$$ H(X^n) = 1 + (n - 1) \, h(0.1) = 1 + 0.469 \, (n - 1) . $$
每一个$X_i$单独来看，都是一次单比特的公平抛硬币。但记录了1000天的数据仅有469.5比特，而不是1000比特。第四章研究这类数据源。
:::

对于可数字母表，只要允许取值$\infty$，定义和三个部分也都成立。证明中的所有项都至少为0，所以求和可以分组，也可以按任意顺序进行。左边等于$\infty$当且仅当右边有一项为$\infty$。只有当一项有限时，才可以减去它。

::: check chk:entr-chain-rule
1. 设$X$为一枚公平骰子的点数，设$Y$表示点数是否为偶数。计算$H(X, Y)$、$H(Y \mid X)$和$H(X \mid Y)$。
2. $H(X, Y) \ge H(X)$是否总是成立？定理中的哪一部分说明了这一点？
3. 在@ex:entr-switch中，如果灯每晚必定改变状态，那么$H(X^n)$是什么？
:::
