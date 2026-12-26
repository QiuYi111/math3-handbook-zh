---
title: 倒数
---

1 里有多少个 $\frac{3}{4}$？这个问题引出了一个新概念。

## 一个里面能装进多少个？

看 @fig:fdiv-reciprocal。跳一步 $\frac{3}{4}$，就从 0 到了 $\frac{3}{4}$。从 $\frac{3}{4}$ 到 1 还有 1 个四分之一。完整的一步是 3 个四分之一，所以 1 个四分之一是一步的 $\frac{1}{3}$。

::: figure fig:fdiv-reciprocal {fig=s5-div-reciprocal width=0.85}
从0到1，有$\frac{3}{4}$的一步，再多$\frac{1}{3}$步。
:::

所以$1 \div \frac{3}{4} = 1\frac{1}{3} = \frac{4}{3}$。分数$\frac{3}{4}$在1里面有$\frac{4}{3}$个。看：把$\frac{3}{4}$上下颠倒，就是答案。

## 倒数

分数$\frac{a}{b}$的**倒数**是分数$\frac{b}{a}$。我们把分子和分母交换位置。例如：

- $\frac{3}{4}$ 的倒数是 $\frac{4}{3}$；
- $\frac{1}{5}$ 的倒数是 $\frac{5}{1} = 5$；
- 7 的倒数是 $\frac{1}{7}$，因为 $7 = \frac{7}{1}$。

::: proposition prop:fdiv-reciprocal (一个数乘它的倒数)
对一个分数 $\frac{a}{b}$，其中 $a$，且 $b$ 不为 0，
$$\frac{a}{b} \times \frac{b}{a} = 1, \qquad 1 \div \frac{a}{b} = \frac{b}{a}.$$
:::

::: proof (为什么这样做是对的)
按第9章的规则，$\frac{a}{b} \times \frac{b}{a} = \frac{a \times b}{b \times a}$。分子和分母是同一个数，所以这个分数等于1。再来看第二部分，看@fig:fdiv-reciprocal。一个整体是$b$个大小为$\frac{1}{b}$的份，而$\frac{a}{b}$的一步是其中$a$份。所以1里面有$b \div a = \frac{b}{a}$步。
:::

所以，一个数的倒数回答了这个问题：“1里面有多少个这个数？”1里面有2个二分之一，所以$\frac{1}{2}$的倒数是2。1里面有$\frac{3}{4}$的4个三分之一，所以$\frac{3}{4}$的倒数是$\frac{4}{3}$。

::: example ex:fdiv-check-reciprocal (检验倒数)
$\frac{5}{2}$ 是 $\frac{2}{5}$ 的倒数吗？相乘：$\frac{2}{5} \times \frac{5}{2} = \frac{10}{10} = 1$。是的，它是。
:::

::: example ex:fdiv-two-fifths-in-one (1 里能装下几个五分之二？)
一个整体是5个五分之一。把这5个五分之一每2个分成一组。有2个整组，还剩1个五分之一。1个五分之一是2个五分之一那一组的一半。所以$\frac{2}{5}$在1里面有$2\frac{1}{2} = \frac{5}{2}$个。$\frac{2}{5}$的倒数是$\frac{5}{2}$，正如规则所说。
:::

::: pitfall pit:fdiv-zero (0 没有倒数)
没有一个数与 0 相乘能得到 1，所以 0 没有倒数。同样地，我们不能除以 0。1 里能装下几个 0？多少个 0 也填不满 1。
:::

::: pitfall pit:fdiv-mixed-reciprocal (带分数的倒数)
$2\frac{1}{2}$ 的倒数不是 $2\frac{2}{1}$。先把 $2\frac{1}{2} = \frac{5}{2}$ 写出来。它的倒数是 $\frac{2}{5}$。检验：$\frac{5}{2} \times \frac{2}{5} = 1$。
:::

::: check chk:fdiv-reciprocal
1. 写出 $\frac{7}{9}$、4 和 $\frac{1}{8}$ 的倒数。
2. 1 里能装下几个 $\frac{2}{3}$？
3. 求 $1\frac{1}{3}$ 的倒数。
:::
