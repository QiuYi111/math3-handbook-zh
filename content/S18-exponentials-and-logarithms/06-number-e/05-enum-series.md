---
title: 一条通往e的快速道路
---

第$a_n$行和第$b_n$行能逼近$e$，但很慢：$a_{1000}$只给出两位正确的小数。本节中，我们展开$a_n$，得到一个只需少量计算就能给出$e$很多位小数的和。

## 去括号

对于整数$k \ge 1$，乘积$1 \cdot 2 \cdot 3 \cdots k$写作$k!$，读作“$k$的阶乘”。所以$1! = 1$，$2! = 2$，$3! = 6$，$4! = 24$，$5! = 120$。我们还规定$0! = 1$。数$k!$是一排$k$个东西的排列方式数：第一个位置有$k$种选法，第二个位置有$k - 1$种，依此类推。

现在取$n = 3$，写出$a_3 = \left(1 + \frac13\right)\left(1 + \frac13\right)\left(1 + \frac13\right)$。展开时，从每个括号中选1或$\frac13$，再把这$2^3 = 8$种选择的乘积相加（@fig:enum-tree）。有一种选择不含任何$\frac13$，三种含一个，三种含两个，一种含三个。所以
$$ a_3 = 1 + 3 \cdot \frac13 + 3 \cdot \frac19 + 1 \cdot \frac{1}{27} = \frac{64}{27}. $$

::: figure fig:enum-tree {fig=s18-enum-tree width=0.9}
从$\left(1 + \frac13\right)^3$的三个括号中，每个括号选1或$\frac13$的八种选法。右栏按含因式$\frac13$的个数分类：不含的有1种，含一个的3种，含两个的3种，含三个的1种。总和为$\frac{64}{27} \approx 2.370$。
:::

::: proposition prop:enum-expand (把$a_n$的括号展开)
对每一个整数$n \ge 1$，
$$ a_n = 1 + 1 + \frac{1}{2!}\left(1 - \frac1n\right) + \frac{1}{3!}\left(1 - \frac1n\right)\left(1 - \frac2n\right) + \dots + \frac{1}{n!}\left(1 - \frac1n\right)\cdots\left(1 - \frac{n-1}{n}\right). $$
:::

::: proof
展开$\left(1 + \frac1n\right)^n$的$n$个括号。展开式的每一项，都从每个括号中选1或$\frac1n$。恰好从$k$个括号中选出$\frac1n$的项等于$\frac{1}{n^k}$。为计算这些项，先数由$k$个不同括号组成的有序排列：第一个有$n$种选法，第二个有$n - 1$种，一直到最后一个有$n - k + 1$种。每组$k$个括号在这些排列中出现$k!$次。所以共有$\frac{n(n-1)\cdots(n-k+1)}{k!}$项，它们合起来得到
$$ \frac{n(n-1)\cdots(n-k+1)}{k! \, n^k} = \frac{1}{k!} \cdot \frac{n}{n} \cdot \frac{n-1}{n} \cdots \frac{n-k+1}{n} = \frac{1}{k!}\left(1 - \frac1n\right)\cdots\left(1 - \frac{k-1}{n}\right). $$
当$k = 0$和$k = 1$时，它为1。对$k = 0, 1, \dots, n$求和。
:::

## 这个级数

每个括号$\left(1 - \frac{i}{n}\right)$都小于1，所以@prop:enum-expand的每一项都小于$\frac{1}{k!}$。当$n$增大时，每个括号接近1，这一项也接近$\frac{1}{k!}$。这说明$e$是所有数$\frac{1}{k!}$的和：
$$ e = 1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \frac{1}{4!} + \dots $$
设$s_j = 1 + 1 + \frac{1}{2!} + \dots + \frac{1}{j!}$为前若干项的和。定理说明了$s_j$与$e$有多接近。

::: theorem thm:enum-series (e的级数)
对每个整数$j \ge 1$，
$$ s_j < e \le s_j + \frac{1}{j! \cdot j}. $$
:::

::: proof
上界。对于$n > j$，由@prop:enum-expand得$a_n < s_n = s_j + \frac{1}{(j+1)!} + \dots + \frac{1}{n!}$。这个尾部的每一项最多是前一项的$q = \frac{1}{j+1}$倍，所以尾部小于
$$ \frac{1}{(j+1)!}\left(1 + q + \dots + q^{n-j-1}\right) < \frac{1}{(j+1)!} \cdot \frac{1}{1 - q} = \frac{1}{(j+1)!} \cdot \frac{j+1}{j} = \frac{1}{j! \cdot j}. $$
这里我们用了$1 + q + \dots + q^m = \frac{1 - q^{m+1}}{1 - q} < \frac{1}{1 - q}$，如第1章所述。设$c = s_j + \frac{1}{j! \, j}$。则对每个$n$有$a_n < c$，因为这个行在上升。假设$e > c$。则对每个$n$有$e - a_n > e - c$。但$e - a_n < b_n - a_n < \frac3n$，而对很大的$n$有$\frac3n < e - c$。这不可能，所以$e \le c$。

下界。固定$k \le j < n$。对于0与1之间的数$x$和$y$，有$(1 - x)(1 - y) = 1 - x - y + xy \ge 1 - x - y$。反复使用它，得到
$$ \left(1 - \frac1n\right)\cdots\left(1 - \frac{k-1}{n}\right) \ge 1 - \frac{1 + 2 + \dots + (k - 1)}{n} \ge 1 - \frac{j^2}{n}. $$
所以，对于$k \le j$，@prop:enum-expand的项至少为$\left(1 - \frac{j^2}{n}\right)\frac{1}{k!}$；又因为$s_j < 3$，有$e > a_n \ge \left(1 - \frac{j^2}{n}\right) s_j > s_j - \frac{3j^2}{n}$。把$j$换成$j + 1$也成立。如果$e$小于$s_{j+1}$，取足够大的$n$就会得到$\frac{3(j+1)^2}{n} < s_{j+1} - e$，这是不可能的。所以$e \ge s_{j+1} > s_j$。
:::

界$\frac{1}{j! \, j}$缩小得很快。当$j = 10$时，它小于$0.000\,000\,03$，所以从$\frac{1}{0!}$到$\frac{1}{10!}$的十一项就给出$e$的七位小数。与第$a_n$行比较：它要达到六位小数，需要$n$达到数百万（@fig:enum-race）。

| $j$ | 2 | 4 | 6 | 8 | 10 |
|---|---|---|---|---|---|
| $s_j$ | 2.5 | 2.708 33 | 2.718 06 | 2.718 279 | 2.718 281 80 |
| $\frac{1}{j! \, j}$ | 0.25 | 0.0104 | 0.000 23 | 0.000 003 1 | 0.000 000 028 |

::: figure fig:enum-race {fig=s18-enum-race width=0.85}
两条通往$e$的路。对于$j = 1, \dots, 8$（方块）的和$s_j$，几步就到达虚线$y = e$。对于$n = 1, \dots, 8$（圆点）的量$a_n$，仍远在虚线下方。
:::

::: example ex:enum-three-decimals (e精确到三位小数是2.718)
这个级数取多少项，才能得到精确到三位小数的$e$？

我们需要下面这个上界 $\frac{1}{j! \, j}$ 小于 $0.0005$。对于 $j = 6$，它是 $\frac{1}{4320} \approx 0.000\,23$。所以 $2.718\,05 < e < 2.718\,29$，四舍五入到三位小数得 $e = 2.718$。从 $\frac{1}{0!}$ 到 $\frac{1}{6!}$ 一共七项就足够了。
:::

::: check chk:enum-series
1. 计算 $5!$、$6!$ 和 $\frac{8!}{6!}$。
2. 写出@prop:enum-expand在$n = 4$时的展开式，并验证它给出$\left(\frac54\right)^4 = \frac{625}{256}$。
3. 把$s_5$算成分数，并用@thm:enum-series给出$e$的一个区间。
4. 为什么@prop:enum-expand中的每一项都小于级数中的对应项$\frac{1}{k!}$？
:::
