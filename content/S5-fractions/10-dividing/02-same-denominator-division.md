---
title: 同分母的除法
---

现在第二个数不是单位分数了。$\frac{6}{8}$里面有多少个$\frac{2}{8}$？

## 数一数分成了几组

看@fig:fdiv-eighths。这条长条平均分成8份，其中6份涂了色，也就是$\frac{6}{8}$。我们把涂色的6个八分之一每2个分成一组。一共有3组。

::: figure fig:fdiv-eighths {fig=s5-div-eighths width=0.95}
6 个八分之一，每 2 个八分之一为一组。一共有 3 组。
:::

所以$\frac{6}{8} \div \frac{2}{8} = 3$。这些份都是八分之一。我们只要问6里面有几个2，答案是$6 \div 2 = 3$。

::: proposition prop:fdiv-same-denominator (同分母)
对于分母相同的分数 $c$、$\frac{a}{c} \div \frac{b}{c} = a \div b = \frac{a}{b}$，当 $b$ 不为 0 时，
:::

::: proof (为什么这样做是对的)
两个分数数的都是同样大小的份 $\frac{1}{c}$。第一个分数是这些份中的 $a$，第二个分数是其中的 $b$，如 @fig:fdiv-eighths 所示。问 $a$ 份里有几组 $b$ 份，就是求 $a \div b$。每份的大小不会改变答案。写成分数，$a \div b$ 就是 $\frac{a}{b}$，跟把 $a$ 个整体平均分成 $b$ 份是一样的。
:::

## 一组中的一部分

$\frac{3}{4}$里面有多少个$\frac{2}{4}$？看@fig:fdiv-part-group。3个四分之一可以分成一组2个四分之一，还剩1个四分之一。剩下的这个四分之一是一组的一半。

::: figure fig:fdiv-part-group {fig=s5-div-part-group width=0.9}
3个四分之一，每2个四分之一为一组：1组再多$\frac{1}{2}$组。
:::

所以 $\frac{3}{4} \div \frac{2}{4} = 1\frac{1}{2}$。用规则来算：$3 \div 2 = \frac{3}{2} = 1\frac{1}{2}$。答案数的是组的个数，不一定是整数。

::: pitfall pit:fdiv-left-over (剩下的那一部分是什么？)
在 @fig:fdiv-part-group 中，剩下 1 个四分之一。答案不是 $1\frac{1}{4}$。我们数的是 2 个四分之一组成的组，所以剩下的这个四分之一是一组的一半。要一直问自己：一组是多少？
:::

## 异分母

$\frac{2}{3}$ 里有多少个 $\frac{1}{4}$？这些份的大小不一样。先把两个分数化成分母相同的分数，像第 6 章那样。3 和 4 的公分母是 12。于是 $\frac{2}{3} = \frac{8}{12}$，$\frac{1}{4} = \frac{3}{12}$。现在

$$\frac{2}{3} \div \frac{1}{4} = \frac{8}{12} \div \frac{3}{12} = 8 \div 3 = \frac{8}{3} = 2\tfrac{2}{3}.$$

$\frac{2}{3}$里面有2个四分之一，还多出三分之二个四分之一。

::: example ex:fdiv-whole-by-three-quarters (2 个四分之三)
求 $2 \div \frac{3}{4}$。把 2 写成 $\frac{8}{4}$。于是 $\frac{8}{4} \div \frac{3}{4} = 8 \div 3 = 2\frac{2}{3}$。
:::

::: check chk:fdiv-same-denominator
1. 求 $\frac{9}{10} \div \frac{3}{10}$。
2. 求 $\frac{5}{6} \div \frac{2}{6}$。画一条长条。
3. 求 $\frac{1}{2} \div \frac{1}{3}$。用分母 6。
:::
