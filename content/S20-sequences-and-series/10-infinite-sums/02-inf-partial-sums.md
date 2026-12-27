---
title: 部分和与级数的和
---

本节给无穷级数一个含义。这个想法来自@sec:inf-zeno：先求前$n$项的和，再考察当$n$增大时这些和的趋向。

## 数列与部分和

::: definition def:inf-series (无穷级数与部分和)
设$a_1, a_2, a_3, \dots$是一个数列。表达式$a_1 + a_2 + a_3 + \dots$（也写作$\sum_{k=1}^{\infty} a_k$）是一个**无穷级数**。它的第$n$个**部分和**是它的前$n$项的和：
$$ S_n = a_1 + a_2 + \dots + a_n = \sum_{k=1}^{n} a_k. $$
:::

求和号$\infty$顶上的符号表示这些项没有尽头。它不是数，我们也从不把它代入$k$。部分和$S_1, S_2, S_3, \dots$构成一个新数列。每个部分和都是有限和，所以第3、5、6章的方法都适用于它。我们还有
$$ S_n = S_{n-1} + a_n \quad \text{for } n \ge 2, $$
因为第$n$个部分和比它前一个部分和多加了一项。

## 级数的和

::: definition def:inf-sum (级数的和)
一个数$S$是**级数**$a_1 + a_2 + a_3 + \dots$的和，如果它的部分和趋近于$S$：对每个容差$\varepsilon > 0$，都存在一个整数$N$，使得
$$ |S_n - S| < \varepsilon \quad \text{for every } n \ge N. $$
然后我们说这个级数有和，写作$a_1 + a_2 + a_3 + \dots = S$或$\sum_{k=1}^{\infty} a_k = S$。
:::

数$|S_n - S|$是数轴上$S_n$与$S$之间的距离。因此，$|S_n - S| < \varepsilon$表示$S_n$落在从$S - \varepsilon$到$S + \varepsilon$的区间内。你可以把这个定义看成一局游戏。你的朋友说出一个容差$\varepsilon$，要多小有多小。你必须找出一个位置$N$，从这以后所有部分和都落在这个区间内。如果你对每个容差都能做到，那么$S$就是这个级数的和。容差越小，通常需要的$N$就越大。

第一章用文字描述了趋于某个数的数列。上面的定义则用符号形式表达了同样的意思，针对的是部分和构成的数列。

::: theorem thm:inf-halves (芝诺级数)
$$ \frac12 + \frac14 + \frac18 + \dots = 1. $$
:::

::: proof
由@prop:dmn-halves，$S_n = 1 - \frac1{2^n}$，所以$|S_n - 1| = \frac1{2^n}$。设容差$\varepsilon > 0$，选取整数$N > \frac1\varepsilon$。由归纳法，对每个$n \ge 1$都有$2^n \ge n + 1$，因为$2^{n+1} = 2 \cdot 2^n \ge 2n + 2 \ge n + 2$。因此，对每个$n \ge N$，
$$ |S_n - 1| = \frac1{2^n} \le \frac1{2^N} < \frac1N < \varepsilon. $$
:::

@fig:inf-band展示了游戏的一轮过程，容差为$\varepsilon = 0.05$。

::: figure fig:inf-band {fig=s20-inf-band width=0.65}
$n = 1, \dots, 12$时芝诺级数的部分和$S_n = 1 - \frac1{2^n}$。阴影带包含从$0.95$到$1.05$的数，也就是容差$\varepsilon = 0.05$对应的区间。从$n = 5$起，每个部分和都落在这个区间内。
:::

证明给出了一个可行的$N$，但通常更小的$N$也有效。对于$\varepsilon = 0.05$，需要$\frac1{2^n} < 0.05$，所以$2^n > 20$，而$N = 5$是最小的选择（@fig:inf-band）。对于$\varepsilon = 0.001$，需要$2^n > 1000$，所以$N = 10$。

::: example ex:inf-unit (可以裂项的单位分数)
第6章在@ex:sig-unit-fractions中发现了
$$ \frac1{1 \cdot 2} + \frac1{2 \cdot 3} + \dots + \frac1{n(n + 1)} = 1 - \frac1{n + 1}. $$
所以$\sum_{k=1}^{\infty} \frac{1}{k(k + 1)}$的部分和是$S_n = 1 - \frac1{n + 1}$，且$|S_n - 1| = \frac1{n + 1}$。对于容差$\varepsilon$，选一个整数$N > \frac1\varepsilon$。当$n \ge N$时，$\frac1{n + 1} < \frac1N < \varepsilon$。所以该级数的和是1。对于$\varepsilon = 0.01$，需要$n + 1 > 100$，所以从$n = 100$起部分和都落在这个区间内。这个等比级数达到该区间要比芝诺级数晚得多。
:::

::: example ex:inf-thirds (循环小数)
小数$0.333\dots$是级数$0.3 + 0.03 + 0.003 + \dots$。它的部分和是一个等比数列的和，其中$a = 0.3$，$r = 0.1$，所以由@thm:gsm-sum
$$ S_n = 0.3 \cdot \frac{1 - 0.1^n}{1 - 0.1} = \frac13\left(1 - \frac1{10^n}\right). $$
所以$\left|S_n - \frac13\right| = \frac1{3 \cdot 10^n} < \frac1{10^n}$，当$10^n > \frac1\varepsilon$时，它小于$\varepsilon$。和是$\frac13$。
:::

## 级数的运算规则

一个级数能有两个和吗？答案是不能，证明用到两个不相交的区间。

::: proposition prop:inf-unique (至多一个和)
一个级数至多有一个和。
:::

::: proof
假设数$S$和$T$都是该级数的和，且$S < T$。令$\varepsilon = \frac{T - S}{2}$，再令$m = \frac{S + T}{2}$是$S$与$T$的中点。存在$N_1$，使得当$n \ge N_1$时$|S_n - S| < \varepsilon$成立；也存在$N_2$，使得当$n \ge N_2$时$|S_n - T| < \varepsilon$成立。取$n$大于$N_1$和$N_2$。那么当$S_n < S + \varepsilon = m$时$S_n > T - \varepsilon = m$也成立。不可能有一个数既小于$m$又大于$m$，所以这不可能。
:::

级数的和遵循第6章关于有限和的规则。

::: proposition prop:inf-rules (和与因式)
设$\sum_{k=1}^{\infty} a_k = A$和$\sum_{k=1}^{\infty} b_k = B$，设$c$为一个数。则
$$ \sum_{k=1}^{\infty} (a_k + b_k) = A + B \quad \text{and} \quad \sum_{k=1}^{\infty} c\,a_k = cA. $$
:::

::: proof
设$S_n$和$T_n$是两个级数的部分和。由@prop:sig-add，级数$\sum (a_k + b_k)$的部分和是$S_n + T_n$。设$\varepsilon > 0$。选取足够大的$N$，使得当$n \ge N$时$|S_n - A| < \frac\varepsilon2$和$|T_n - B| < \frac\varepsilon2$都成立。从$S_n + T_n$到$A + B$的距离至多等于这两段距离之和，所以当$n \ge N$时
$$ |(S_n + T_n) - (A + B)| \le |S_n - A| + |T_n - B| < \frac\varepsilon2 + \frac\varepsilon2 = \varepsilon. $$
由@prop:sig-factor可知，$\sum c\,a_k$的部分和为$c S_n$。若$c = 0$，则它们全为0。若$c \ne 0$，选取$N$使得$|S_n - A| < \frac{\varepsilon}{|c|}$对$n \ge N$成立。则$|cS_n - cA| = |c| \cdot |S_n - A| < \varepsilon$。
:::

例如，$\frac32 + \frac34 + \frac38 + \dots = 3 \cdot 1 = 3$，和
$$ \sum_{k=1}^{\infty} \left(\frac1{2^k} + \frac1{k(k + 1)}\right) = 1 + 1 = 2. $$

::: pitfall pit:inf-reach (和不是某个部分和)
汤姆说：“$0.999\dots$比1小一点。$0.9$、$0.99$、$0.999$以及后面所有的数都比1小。”每个部分和都比1小，但和并不是其中任何一个部分和。和是部分和趋近的那个数。由@thm:gsm-sum，$0.9 + 0.09 + 0.009 + \dots$的部分和是$1 - \frac1{10^n}$，它们趋近于1。所以$0.999\dots = 1$。你也可以用@prop:inf-rules把$0.333\dots = \frac13$乘以3。
:::

::: check chk:inf-partial-sums
1. 写出$\sum_{k=1}^{\infty} \frac{1}{k(k + 1)}$的前四项部分和，以分数形式表示。
2. 对于级数 $\sum_{k=1}^{\infty} \frac{1}{k(k + 1)}$ 和容差 $\varepsilon = 0.001$，求在 @def:inf-sum 中成立的最小 $N$。
3. 使用@prop:inf-rules求$\frac52 + \frac54 + \frac58 + \dots$的和。
4. 把$0.777\dots$写成级数。用@thm:gsm-sum求出它的部分和公式，并求出它的和。
:::
