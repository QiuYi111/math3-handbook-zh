---
title: 非A，以及两个骰子的点数和
---

Leo要掷出5或6才能赢一局游戏。他赢的概率是$\tfrac{2}{6} = \tfrac{1}{3}$。他不赢的概率是多少？他掷出1、2、3或4时不赢，所以是$\tfrac{4}{6} = \tfrac{2}{3}$。这两个概率相加等于1。本节将证明这总是成立。

## 事件“非A”

::: definition def:prb-complement (互补事件) {lean="none: the school name for the complement of an event in the finite set of outcomes"}
取一个实验中的事件 A。事件“非 A”包含不在 A 中的结果。它是 A 的**补事件**。
:::

每个结果要么在A中，要么在“非A”中，绝不会同时在两者中。@fig:prb-not展示了Leo游戏中的这一情况。

::: figure fig:prb-not {fig=s13-prb-not width=0.9}
骰子的六个面。事件A（5或6）包含两个阴影面。互补事件（非A）包含其余四个面。两者合起来包含全部六面，且没有公共面。
:::

::: theorem thm:prb-not (“非A”的概率)
对于等可能结果试验中的每个事件A，
$$P(\text{not } A) = 1 - P(A).$$
:::

::: proof
设$n$为所有可能结果的总数，设$a$为事件A中的结果数。其余$n - a$个结果属于“非A”。所以
$$P(\text{not } A) = \frac{n - a}{n} = \frac{n}{n} - \frac{a}{n} = 1 - P(A).$$
:::

当“非A”比A更容易数时，这个定理很有用。它还提供一种检验：$P(A) + P(\text{not } A)$必须等于1。

::: example ex:prb-not-six (不是六)
掷一枚骰子时，$P(\text{a 6}) = \tfrac{1}{6}$。因此$P(\text{not a 6}) = 1 - \tfrac{1}{6} = \tfrac{5}{6}$。我们可以通过计数来验证：结果为1、2、3、4和5的情况不是6，共有5种。
:::

## 没有共同结果的事件

同样的计数也能用于概率。拿一个骰子来说，事件“出现1”和事件“出现5或6”没有共同结果。事件“出现1、5或6”包含$1 + 2 = 3$个结果，所以它的概率是$\tfrac{1}{6} + \tfrac{2}{6} = \tfrac{3}{6}$。

::: proposition prop:prb-or (概率相加)
设A和B是等可能结果试验中的事件，且没有结果同时属于A和B。那么
$$P(A \text{ or } B) = P(A) + P(B).$$
:::

::: proof
设$n$为所有结果的个数，$a$和$b$分别为A和B中结果的个数。事件“A或B”包含A的结果和B的结果。因为没有结果同时属于两者，所以没有结果被数两次。因此“A或B”包含$a + b$个结果，且$P(A \text{ or } B) = \dfrac{a + b}{n} = \dfrac{a}{n} + \dfrac{b}{n} = P(A) + P(B)$。
:::

::: example ex:prb-overlap (不是例子：是偶数，或大于3)
掷骰子时，$P(\text{even}) = \tfrac{3}{6}$，$P(\text{greater than 3}) = \tfrac{3}{6}$。Mai把它们相加，得到$P(\text{even or greater than 3}) = 1$。但1既不是偶数，也不大于3，所以这个事件不是必然的。两个事件共有结果4和6，Mai把它们数了两次。这个事件包含2、4、5和6，所以它的概率是$\tfrac{4}{6} = \tfrac{2}{3}$。@prop:prb-or要求两个事件没有共同结果。
:::

## 两个骰子的点数和

掷两个骰子时，点数和可以是2到12之间的任意整数。这十一个和出现的可能性并不相等。为了求它们的概率，我们使用等可能的结果：S8中的36组数对。可以这样想：一个红骰子和一个蓝骰子。数对(2, 5)表示红骰子是2点，蓝骰子是5点，它与(5, 2)是不同的结果。@fig:prb-two-dice列出了这36组数对及它们的和。

::: figure fig:prb-two-dice {fig=s13-prb-two-dice width=1}
(a) 两个骰子的36组等可能数对，第一个骰子的点数排在左边一列，第二个骰子的点数排在上方一行。每个格子中是两数之和。和为7的六个格子涂了色。(b) 每个和对应的数对数量：和为2有1组，增加到和为7的6组，再减少到和为12的1组。
:::

和为7出现6次，所以$P(\text{sum } 7) = \tfrac{6}{36} = \tfrac{1}{6}$。和为2只出现在(1, 1)，所以$P(\text{sum } 2) = \tfrac{1}{36}$。和为7的出现概率是和为2的6倍。

::: example ex:prb-at-least-4 (和至少为4)
掷两个骰子。求$P(\text{the sum is at least } 4)$。

第一步：该事件包括的和为4、5、…、12。要数的格子太多了。相反的事件是和为2或3，要简单得多。

第2步：计算互补事件：和为2有1组，(1, 1)；和为3有2组，(1, 2) 和 (2, 1)。由@prop:prb-or，$P(\text{sum 2 or 3}) = \tfrac{1}{36} + \tfrac{2}{36} = \tfrac{3}{36}$。

步骤3. 使用@thm:prb-not：$P(\text{sum at least } 4) = 1 - \tfrac{3}{36} = \tfrac{33}{36} = \tfrac{11}{12}$。
:::

::: pitfall pit:prb-eleven-sums (十一种和，所以每种的概率都是1/11)
本说：“两个骰子有十一种和，从2到12。所以$P(\text{sum } 7) = \tfrac{1}{11}$。”但是这些和的概率并不相等：和为7有6组数对，和为12只有1组。本的规则还会得出$P(\text{sum } 2) = \tfrac{1}{11}$，这个值太大了。要用36组数对，它们的可能性相等。
:::

::: check chk:prb-not
1. 一个袋子里有7个计数器，其中2个是黑色的。求$P(\text{not black})$。
2. 掷两个骰子。求$P(\text{sum } 8)$和$P(\text{not sum } 8)$。
3. 掷一个骰子，$P(\text{a 1 or a 2}) = P(\text{a 1}) + P(\text{a 2})$成立吗？$P(\text{odd or less than 3}) = P(\text{odd}) + P(\text{less than 3})$成立吗？
4. 掷两个骰子。求两个骰子显示相同数字的概率。
:::
