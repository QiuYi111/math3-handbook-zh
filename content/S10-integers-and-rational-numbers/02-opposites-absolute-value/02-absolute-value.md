---
title: 绝对值
---

一只鸟在海面上方12米处飞，一名潜水员在水面下12米处游。他们的高度分别是$12$米和$-12$米。但如果问“他们各自离水面有多远？”，答案都是12米。出租车司机向东开5公里或向西开5公里，车费相同。我们常常只需要距离0有多远，不需要知道在哪一侧。哪个数表示这个距离？

## 从 0 的距离

距离绝不会是负数。它数的是两个点之间有多少个单位，不管方向。一个数到0的距离有专门的名称。

::: definition def:opp-absolute-value (绝对值) {lean="none: school language for the absolute value as a distance on the line; Lean has abs"}
一个数的**绝对值**是它在数轴上到0的距离。我们把数$a$的绝对值写作$\lvert a \rvert$，两边各有一条竖线。
:::

@fig:opp-distance展示了三个绝对值。数字$-5$距离0有5个单位，所以$\lvert -5 \rvert = 5$。数字$5$也距离0有5个单位，所以$\lvert 5 \rvert = 5$。数字$-2.5$距离0有2.5个单位，所以$\lvert -2.5 \rvert = 2.5$。

::: figure fig:opp-distance {fig=s10-opp-distance width=1}
绝对值是离0的距离。数$-5$和$5$离0都是5个单位，所以$\lvert -5 \rvert = \lvert 5 \rvert = 5$。数$-2.5$离0有2.5个单位，所以$\lvert -2.5 \rvert = 2.5$。
:::

::: example ex:opp-abs (绝对值)
1. $\lvert 7 \rvert = 7$ 和 $\lvert -7 \rvert = 7$。
2. $\lvert -0.3 \rvert = 0.3$.
3. $\lvert -\tfrac{5}{6} \rvert = \tfrac{5}{6}$.
4. $\lvert 0 \rvert = 0$，因为0到自身的距离是0。
5. 在$-12$米深的潜水员距离水面$\lvert -12 \rvert = 12$米。
:::

::: example ex:opp-abs-non (一个反例)
$\lvert -5 \rvert = -5$？不对。距离不能是负数。数$-5$到0的距离是5个单位，所以$\lvert -5 \rvert = 5$。绝对值并不是把这个数照抄一遍，而是求它到0的距离。
:::

## 绝对值的规则

数轴的图示同时给出了三条规则。

::: proposition prop:opp-abs-rules (绝对值的规则)
1. 对每个数$a$，只有$a = 0$时，才有$\lvert a \rvert \ge 0$；也只有这时才满足$\lvert a \rvert = 0$。
2. 一个数与其相反数的绝对值相同：$\lvert -a \rvert = \lvert a \rvert$。
3. 如果$a$是正数或0，那么$\lvert a \rvert = a$。如果$a$是负数，那么$\lvert a \rvert = -a$，即$a$的相反数。
:::

::: proof
1. 距离是按单位来数的，所以是0或更多。到0的距离为0的点只有一个，就是0本身。
2. 根据相反数的定义，相反数$-a$到0的距离和$a$到0的距离相同。所以这两个数的绝对值相等。
3. 如果一个数$a$是正数或0，它就在0右边$a$个单位处，所以它到0的距离是$a$。负数$a$在0的左边。根据规则2，它的相反数$-a$是正数，并且到0的距离和它相同。所以$\lvert a \rvert = \lvert -a \rvert = -a$。
:::

规则3一开始看起来很奇怪：$\lvert a \rvert = -a$怎么会是正数呢？要记住@sec:opposites这个陷阱。当$a$是负数时，$-a$是正数。例如，如果$a = -6$，那么$-a = 6$，而且$\lvert -6 \rvert = 6$。

::: example ex:opp-abs-method (带竖线和负号的式子)
求 $-\lvert -9 \rvert$。

第1步：先算绝对值符号里面的部分。数$-9$到0的距离是9个单位，所以$\lvert -9 \rvert = 9$。

第2步：处理绝对值符号前面的负号。它表示相反数。$9$的相反数是$-9$。

第3步：写出答案。$-\lvert -9 \rvert = -9$。绝对值符号先把这个数变成正数，然后外面的负号又把它变成负数。
:::

同样地，$\lvert -(-4) \rvert = \lvert 4 \rvert = 4$，还有$-\lvert 4 \rvert = -4$。要先算里面的部分，这和带括号的式子一样。

::: pitfall pit:opp-remove-sign (绝对值符号不是橡皮擦)
“绝对值能去掉负号”是规则3的简略说法，但容易导致错误。它得出$-\lvert -4 \rvert = 4$，这是错的：绝对值符号外面的负号在符号外面，绝对值符号管不到它。想想距离：$\lvert -4 \rvert$是4，它的相反数是$-4$。
:::

::: check chk:opp-absolute-value
1. 求 $\lvert -11 \rvert$、$\lvert 0.75 \rvert$、$\lvert -\tfrac{1}{8} \rvert$ 和 $\lvert 0 \rvert$。
2. 求 $-\lvert -3 \rvert$ 和 $\lvert -(-3) \rvert$。
3. 电梯在$-4$楼。它距离地面楼层0有几层？
4. 是否存在一个数，其绝对值是$-2$？解释。
:::
