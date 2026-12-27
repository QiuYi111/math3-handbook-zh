---
title: 负分数
---

星期一湖面的高度是$-\tfrac{3}{4}$米。这个数在数轴上的位置是哪里？从$\tfrac{3}{4}$开始。它在0的右方3/4处，位于0和1之间。它的相反数$-\tfrac{3}{4}$是关于0的镜像。因此，它在0的左方3/4处，位于$-1$和0之间，如@fig:rq-opening所示。同样的道理适用于每一个负分数。

::: definition def:rq-negative-fraction (负分数) {lean="none: school language for the opposite of a positive fraction; in Mathlib it is the negation of a positive element of Rat"}
负分数是正分数的相反数。对于整数$a$和$b$，其中$a$和$b$大于0，数$-\tfrac{a}{b}$是距离0为$\tfrac{a}{b}$、位于0左侧的点。
:::

所以$\lvert -\tfrac{a}{b} \rvert = \tfrac{a}{b}$，且$-\tfrac{a}{b} + \tfrac{a}{b} = 0$，就像每一个数及其相反数一样。

::: example ex:rq-negative-fractions (数轴上的负分数)
1. $-\tfrac{1}{2}$是$-1$与0之间的中点。
2. $-\tfrac{5}{2} = -2\tfrac{1}{2}$是$-3$和$-2$之间的中点。它的小数形式是$-2.5$。
3. $-\tfrac{6}{8} = -\tfrac{3}{4}$，因为$\tfrac{6}{8} = \tfrac{3}{4}$，相等的数具有相等的相反数。
4. $-\tfrac{8}{4} = -2$。有些负分数是整数。
:::

::: example ex:rq-negative-fractions-non (一个反例)
兰兰把$-\tfrac{3}{4}$放在$-3$和$-4$之间，因为她看到了数字3和4。但$\tfrac{3}{4}$小于1。所以它的镜像$-\tfrac{3}{4}$到0的距离小于1个单位。它位于$-1$和0之间，而不是在$-4$和$-3$之间。
:::

## 书写负分数的三种方法

分数线表示除法。在第六章我们看到$\tfrac{-12}{3} = (-12) \div 3 = -4$和$\tfrac{12}{-3} = 12 \div (-3) = -4$。这对每个分数都成立。@fig:rq-share用两种方式展示$-\tfrac{3}{4}$。上一行是$-\tfrac{1}{4}$的3步。下一行是$-3$的4等份中的一份，所以是$(-3) \div 4$。

::: figure fig:rq-share {fig=s10-rq-share width=0.9}
上图：$-\tfrac{1}{4}$走三步到$-\tfrac{3}{4}$。下图：$-\tfrac{3}{4}$走4个相等的步到$-3$，所以$(-3) \div 4 = -\tfrac{3}{4}$。
:::

::: proposition prop:rq-three-ways (书写负分数的三种方法)
对于整数$a$和$b$，其中$b$不为0，
$$-\frac{a}{b} = \frac{-a}{b} = \frac{a}{-b}, \qquad \frac{-a}{-b} = \frac{a}{b}.$$
:::

::: proof
分数$\tfrac{-a}{b}$表示$(-a) \div b$。在第六章中，商$(-a) \div b$是唯一满足$c \times b = -a$的数$c$。试试$c = -\tfrac{a}{b}$。负数乘正数得负数，所以$(-\tfrac{a}{b}) \times b = -(\tfrac{a}{b} \times b) = -a$。因此$c = -\tfrac{a}{b}$符合要求，而且商只有一个。所以$\tfrac{-a}{b} = -\tfrac{a}{b}$。同样，$(-\tfrac{a}{b}) \times (-b) = \tfrac{a}{b} \times b = a$，因为两个负因数相乘得正数。所以$\tfrac{a}{-b} = -\tfrac{a}{b}$。最后，$\tfrac{a}{b} \times (-b) = -a$，所以$\tfrac{-a}{-b} = \tfrac{a}{b}$。
:::

所以负号可以从分数前面移到分子上或分母上。一个分数里若有两个负号，它们会相互抵消。在本书中，我们把负号放在前面或分子上，并让分母保持为正。

::: example ex:rq-three-ways (移动负号)
1. $\tfrac{-5}{8} = \tfrac{5}{-8} = -\tfrac{5}{8}$.
2. $\tfrac{-6}{-10} = \tfrac{6}{10} = \tfrac{3}{5}$.
3. $\tfrac{7}{-21} = -\tfrac{7}{21} = -\tfrac{1}{3}$。化简时，除以$\gcd(7, 21) = 7$，如第8章所述。
4. $-\tfrac{-2}{3} = \tfrac{2}{3}$，因为$-\tfrac{2}{3}$的相反数是$\tfrac{2}{3}$。
:::

## 放置负分数的方法

::: example ex:rq-method-place (放置一个负分数)
在数轴上标出$-\tfrac{7}{3}$。

第一步，暂时忽略符号，将$\tfrac{7}{3}$写成带分数：$7 = 2 \times 3 + 1$，所以$\tfrac{7}{3} = 2\tfrac{1}{3}$。

第2步：放置$\tfrac{7}{3}$：它位于2和3之间，是从2到3的三分之一处。

第3步：关于0取镜像。所以$-\tfrac{7}{3}$在$-3$和$-2$之间，从$-2$到$-3$的三分之一处。

步骤4. 验证：$-\tfrac{7}{3} = -2\tfrac{1}{3}$，和$-3 < -2\tfrac{1}{3} < -2$。
:::

::: pitfall pit:rq-mixed (负的带分数)
带分数$-2\tfrac{1}{3}$是$2\tfrac{1}{3}$的相反数。所以$-2\tfrac{1}{3} = -(2 + \tfrac{1}{3}) = -2 - \tfrac{1}{3}$。它不是$-2 + \tfrac{1}{3}$，而$-1\tfrac{2}{3}$。负号属于整个带分数，属于整数部分和分数部分。
:::

::: check chk:rq-negative-fractions
1. $-\tfrac{11}{4}$介于哪两个整数之间？写成带分数。
2. 把$\tfrac{9}{-12}$写成负号在前的形式，并化为最简形式。
3. $\tfrac{-4}{-5}$是正数还是负数？
4. 哪个数是$-1\tfrac{1}{2}$：$-\tfrac{1}{2}$还是$-\tfrac{3}{2}$？
:::
