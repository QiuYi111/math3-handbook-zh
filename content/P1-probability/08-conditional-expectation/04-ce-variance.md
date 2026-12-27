---
title: 条件方差公式
---

十二株植物分别生长在三种土壤中，每种土壤中各有四株。一个月后，它们的高度（单位：厘米）分别为：土壤A中为2、3、3、4；土壤B中为4、5、7、8；土壤C中为6、8、10、12。所有十二株植物高度的平均值为6，高度偏离6的平方偏差的平均值为$\frac{104}{12} = \frac{26}{3}$。这种离散性来自何处？

其中一部分来自土壤：各组的均值 3、6 和 9 互不相同。其余部分来自同一土壤内的植株，它们即使在同一土壤中也有所不同。各组均值围绕 6 的离散程度为$\frac13 (9 + 0 + 9) = 6$。组内的离散程度分别为$\frac12$、$\frac52$和$5$，其平均值为$\frac83$。而$6 + \frac83 = \frac{26}{3}$给出总离散程度。@fig:ce-total-variance画出了这两部分。

::: figure fig:ce-total-variance {fig=p1-total-variance width=1}
组内和组间的离散程度。（a）三种土壤中十二株植株的高度，每种土壤的均值（短实线）以及全部植株的均值（虚线）。（b）所有高度的方差$\frac{26}{3}$等于各土壤内部方差的平均值$\frac83$加上各土壤均值的方差$6$。
:::

这个总和并非巧合。随机选取十二株植株中的一株，设$X$为它所在的土壤，$Y$为它的高度。则土壤$x$的组均值是$\mathbb{E}[Y \mid X = x]$，而土壤$x$内部的离散程度是条件分布对应的方差。这两部分分别是条件方差的平均值和条件平均值的方差。本节证明，对于我们这两种类型的任意一对$(X, Y)$，这个总和都成立。

## 定义

::: definition def:conditional-variance (条件方差)
设$\mathbb{E}[Y^2] < \infty$，设$X$为离散型，或设$(X, Y)$具有联合密度，且设$g(x) = \mathbb{E}[Y \mid X = x]$。$Y$在给定$X = x$下的**条件方差**是$Y$在条件分布下的方差，
$$ \operatorname{Var}(Y \mid X = x) = \mathbb{E}\big[(Y - g(x))^2 \mid X = x\big] = \mathbb{E}[Y^2 \mid X = x] - g(x)^2 . $$
$Y$在已知$X$条件下的条件方差是随机变量$\operatorname{Var}(Y \mid X) = v(X)$，其中$v(x) = \operatorname{Var}(Y \mid X = x)$。
:::

::: lean def:conditional-variance
:::

$\operatorname{Var}(Y \mid X = x)$的第二种形式是@prop:variance-formula，其中概率取$\mathbb{P}(\cdot \mid X = x)$。当@prop:ce-take-out时，该随机变量可写作$\operatorname{Var}(Y \mid X) = \mathbb{E}\big[(Y - \mathbb{E}[Y \mid X])^2 \mid X\big] = \mathbb{E}[Y^2 \mid X] - \mathbb{E}[Y \mid X]^2$。

::: example ex:ce-variance-examples (条件方差)
1. 四次抛掷（第1节）：给定$X = x$，变量$Y$等于$x$加上两次公平抛掷中正面的次数，因此$\operatorname{Var}(Y \mid X) = 2 \cdot \frac14 = \frac12$，是一个常数。
2. 两辆公交车（第2节）：给定$X = x$，变量$Y$等于$x$加上一个速率为1的指数时间，因此$\operatorname{Var}(Y \mid X) = 1$。
3. 骰子与硬币：已知$N = n$，数$H$服从二项分布，有$n$次试验，每次试验的概率为$\frac12$，因此$\operatorname{Var}(H \mid N) = \frac{N}{4}$（第五章）。
4. 如果$Y = h(X)$是$X$的函数，则$\operatorname{Var}(Y \mid X) = 0$：一旦你知道$X$，$Y$的一切就不再随机。
:::

## 公式

::: theorem thm:total-variance (条件方差公式)
设 $\mathbb{E}[Y^2] < \infty$，且设 $X$为离散型，或设 $(X, Y)$具有联合密度。则
$$ \operatorname{Var}(Y) = \mathbb{E}\big[\operatorname{Var}(Y \mid X)\big] + \operatorname{Var}\big(\mathbb{E}[Y \mid X]\big) . $$
:::

::: proof
设$g(x) = \mathbb{E}[Y \mid X = x]$和$v(x) = \operatorname{Var}(Y \mid X = x)$。首先，公式中所有的期望都存在。变量$Y^2$有期望，因此由@thm:tower-rule可知，变量$\mathbb{E}[Y^2 \mid X]$也有期望，其期望为$\mathbb{E}[Y^2]$。方差非负，所以$0 \le v(x) = \mathbb{E}[Y^2 \mid X = x] - g(x)^2$，且$v(x)$和$g(x)^2$均在0与$\mathbb{E}[Y^2 \mid X = x]$之间。因此$v(X)$和$g(X)^2$都有期望。

现在取$\mathbb{E}[Y^2 \mid X] = v(X) + g(X)^2$的平均值。塔法则给出
$$ \mathbb{E}[Y^2] = \mathbb{E}[v(X)] + \mathbb{E}[g(X)^2] . $$
塔式法则还给出$\mathbb{E}[g(X)] = \mathbb{E}[Y]$。从等式两边减去$\mathbb{E}[Y]^2 = \mathbb{E}[g(X)]^2$，并两次运用@prop:variance-formula：
$$ \operatorname{Var}(Y) = \mathbb{E}[v(X)] + \mathbb{E}[g(X)^2] - \mathbb{E}[g(X)]^2 = \mathbb{E}[v(X)] + \operatorname{Var}(g(X)) . $$
:::

::: lean thm:total-variance
:::

这两个术语在统计学中有专门名称。$\mathbb{E}[\operatorname{Var}(Y \mid X)]$是组内方差，$\operatorname{Var}(\mathbb{E}[Y \mid X])$是组间方差。

两项都非负，因此定理给出两个不等式。首先，$\operatorname{Var}(\mathbb{E}[Y \mid X]) \le \operatorname{Var}(Y)$：条件平均值的离散程度不超过$Y$的离散程度。等号成立当且仅当$\mathbb{E}[\operatorname{Var}(Y \mid X)] = 0$，也就是说，$Y$以概率1是$X$的函数（@exr:ce-variance-zero）。其次，$\mathbb{E}[\operatorname{Var}(Y \mid X)] \le \operatorname{Var}(Y)$：平均来看，知道$X$会使$Y$更不那么不确定。

## 一个完整的例子：骰子和硬币

设$N$为一颗公平的骰子，$H$为$N$次抛掷公平硬币中出现正面的次数。我们求$\operatorname{Var}(H)$。由@ex:ce-variance-examples的第3部分可得，$\operatorname{Var}(H \mid N) = \frac{N}{4}$，且$\mathbb{E}[H \mid N] = \frac{N}{2}$。公平骰子满足$\mathbb{E}[N] = \frac72$和$\operatorname{Var}(N) = \frac{35}{12}$（第4章）。所以
$$ \operatorname{Var}(H) = \mathbb{E}\Big[\frac{N}{4}\Big] + \operatorname{Var}\Big(\frac{N}{2}\Big) = \frac{7}{8} + \frac14 \cdot \frac{35}{12} = \frac{42}{48} + \frac{35}{48} = \frac{77}{48} \approx 1.60 . $$
其中组内部分$\frac78$来自硬币的噪声，组间部分$\frac{35}{48}$来自骰子。

::: pitfall pit:ce-variance-each-value (平均而言离散程度更小，但并非对每个取值都如此)
该定理说明，$\operatorname{Var}(Y \mid X = x)$在$x$上的平均值至多为$\operatorname{Var}(Y)$，而不是对每个$x$都成立。设$X = 1$的概率为0.9，然后$Y = 0$；设$X = 0$的概率为0.1，然后$Y = \pm 10$以概率$\frac12$各自发生。因此$\operatorname{Var}(Y) = 10$，但$\operatorname{Var}(Y \mid X = 0) = 100$。罕见事件的消息可能使你信心降低。此外，该公式包含$\operatorname{Var}(\mathbb{E}[Y \mid X])$，即条件均值的方差，而非$\mathbb{E}[\operatorname{Var}(Y \mid X)]$的两倍。
:::

::: check chk:ce-variance
1. 对于十二株植物，计算每种土壤的$\operatorname{Var}(Y \mid X = x)$，并检验三个开花数值。
2. 设 $X$ 在 $(0, 1)$ 上服从均匀分布，给定 $X = x$ 时，$Y$ 在 $(0, x)$ 上服从均匀分布。求 $\operatorname{Var}(Y)$ 与 @thm:total-variance。
3. 兰兰：当$X$和$Y$相互独立时，$\operatorname{Var}(\mathbb{E}[Y \mid X]) = \operatorname{Var}(Y)$可能成立吗？什么时候成立？
:::
