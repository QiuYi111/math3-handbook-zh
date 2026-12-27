---
title: 用比值表示概率
---

兰兰的袋子里有6个计数片，其中3个是红色的。在S8中你说过，红色的机会是“6个中的3个”。所以红色计数片占全部计数片的一半，多次抽取时，大约有一半会抽到红色。现在我们给这个数起个名字，并给它一个符号。

## 一个事件的概率

事件是试验中可能发生的事情，例如兰兰袋子中的“红色”，或骰子的“偶数”。每个事件在一些结果中发生，在另一些结果中不发生。事件“偶数”在结果2、4和6中发生。我们说这些结果属于这个事件。

::: definition def:prb-probability (概率) {lean="none: the school definition of the probability of an event as a ratio of counts of equally likely outcomes, the uniform measure on a finite set"}
取一个结果等可能的试验和一个事件A。A的**概率**是A中的结果个数除以所有结果的个数。我们把它写作$P(A)$：
$$P(A) = \frac{\text{number of outcomes in } A}{\text{number of all outcomes}}.$$
:::

字母$P$代表“概率”。我们把$P(A)$读作“A的概率”。字母也可以换成用文字写的事件，例如$P(\text{red})$或$P(\text{an even number})$。

概率是S9中部分与整体的比：部分是事件中的结果，整体是所有的结果。和每个比一样，它可以写成分数、小数或百分数。

::: example ex:prb-bag (兰兰的袋子)
袋子里有6个等可能的计数片，其中3个红色，2个蓝色，1个绿色。所以
$$P(\text{red}) = \frac{3}{6} = \frac{1}{2} = 0.5 = 50\%,$$
以及$P(\text{blue}) = \tfrac{2}{6} = \tfrac{1}{3}$和$P(\text{green}) = \tfrac{1}{6}$。这就是@fig:prb-opening中的三个点。
:::

对于转盘，我们用@sec:prb-outcomes中的等分部分。@fig:prb-spinners中的转盘有四个相等的部分，红色占其中两个。所以$P(\text{red}) = \tfrac{2}{4} = \tfrac{1}{2}$，这正是圆中红色所占的份额。

## 更细致的结果具有相同的概率

我们也可以把转盘分成8等份。红色占其中4份，即$P(\text{red}) = \tfrac{4}{8}$，也就是$\tfrac{1}{2}$。这不是巧合。下一个命题说明：只要结果是等可能的，概率就不受结果划分粗细的影响。

::: proposition prop:prb-finer (把结果分成相等的若干份)
取一个实验，它有$n$个等可能的结果；事件A包含其中$a$个结果。把每个结果再分成$k$个更小的结果，使全部$k \times n$个更小的结果都等可能。那么A包含$k \times a$个更小的结果，概率不变：
$$\frac{k \times a}{k \times n} = \frac{a}{n}.$$
:::

::: proof
A中的$a$个结果各有$k$个更小的结果，所以A包含$k \times a$个更小的结果。一共有$k \times n$个更小的结果。分数$\dfrac{k \times a}{k \times n}$的分子和分母都有公因数$k$，所以它等于$\dfrac{a}{n}$。这是S9中的相等比。
:::

同一个命题也解释了Mai的袋子。如果她把每种计数器再放一份，袋子里就有6个红色、4个蓝色和2个绿色计数器。每种颜色的概率都不变。

::: example ex:prb-letters (单词 STATISTICS 中的一个字母)
单词 STATISTICS 的十个字母分别写在十张相同的卡片上，Leo不看，取出一张卡片。求$P(\text{T})$和$P(\text{a vowel})$。

第一步：所有结果是10张卡片，且可能性相等。

第2步：数出每个事件中的卡片数。字母是 S、T、A、T、I、S、T、I、C、S。字母 T 有3张。元音字母A、I和I，共3张卡片。

第3步：除以所有卡片的数量：$P(\text{T}) = \tfrac{3}{10} = 0.3 = 30\%$和$P(\text{a vowel}) = \tfrac{3}{10} = 30\%$。

第4步：检查：S出现在3张卡片上，T出现在3张卡片上，A出现在1张卡片上，I出现在2张卡片上，C出现在1张卡片上，且$3 + 3 + 1 + 2 + 1 = 10$。
:::

::: example ex:prb-rain (不是例子：下雨或不下雨)
Leo说：“明天要么下雨，要么不下雨。这就有两种结果，所以$P(\text{rain}) = \tfrac{1}{2}$。”这个定义在这里不适用。下雨和不下雨不是等可能的：旱季下雨很少，雨季下雨很常见。下雨的概率来自很多天的数据，如第8章所述，而不是靠数两种结果得出来的。
:::

::: pitfall pit:prb-part-part (用红对蓝的比，代替红对全部的比)
袋子里有2个红色、3个蓝色计数器。Leo写下了$P(\text{red}) = \tfrac{2}{3}$。他用红色计数器数除以蓝色计数器数，这是部分对部分的比。概率比较的是部分与整体：$P(\text{red}) = \tfrac{2}{2 + 3} = \tfrac{2}{5}$。始终要除以所有结果的个数。
:::

::: check chk:prb-ratio
1. 掷一枚骰子。用分数和百分数分别表示$P(\text{a number greater than 4})$。
2. 袋子里有4个红色、5个白色和1个黑色计数器。求$P(\text{white})$和$P(\text{black})$。
3. 转盘分成8个相等的部分：3个黄色、4个蓝色、1个红色。用小数表示$P(\text{blue})$。
4. 班里有12名女生和18名男生。随机选一名学生。Leo说$P(\text{girl}) = \tfrac{12}{18}$。找出他的错误，并求出正确的概率。
:::
