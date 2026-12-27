---
title: 由旧和得到新和
---

现在我们已经知道三个和：$T_n = \sum k$、$P_n = \sum k^2$和$C_n = \sum k^3$。用第6章的规则，就能求出关于$k$的次数不超过3的多项式的各项的和对。把这一项展开，把和拆开，再代入这些公式。

## 邻居的乘积

::: proposition prop:sqc-neighbours (相邻两数的乘积)
对每一个正整数$n \ge 1$，
$$ 1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1) = \frac{n(n + 1)(n + 2)}{3}. $$
:::

::: proof
由于$k(k + 1) = k^2 + k$，求和法则@prop:sig-add得出
$$ \sum_{k=1}^{n} k(k + 1) = P_n + T_n = \frac{n(n + 1)(2n + 1)}{6} + \frac{3n(n + 1)}{6} = \frac{n(n + 1)(2n + 4)}{6} = \frac{n(n + 1)(n + 2)}{3}. $$
:::

这个公式很好记：相邻两数的乘积之和，等于三个相邻数之积除以3。同样，单个数的和$1 + 2 + \dots + n$等于两个相邻数之积$n(n + 1)$除以2。@exr:sqc-three-neighbours要求你求出下一种情形。

::: example ex:sqc-odd-squares (奇数的平方)
计算$1^2 + 3^2 + 5^2 + \dots + (2n - 1)^2$。展开$(2k - 1)^2 = 4k^2 - 4k + 1$。利用前面的规则，
$$ \sum_{k=1}^{n} (2k - 1)^2 = 4P_n - 4T_n + n = \frac{2n(n + 1)(2n + 1)}{3} - 2n(n + 1) + n. $$
提出公因式$\frac{n}{3}$：括号内为$2(n + 1)(2n + 1) - 6(n + 1) + 3 = 4n^2 - 1$。因此和为$\frac{n(2n - 1)(2n + 1)}{3}$。对于$n = 3$：$1 + 9 + 25 = 35 = \frac{3 \cdot 5 \cdot 7}{3}$。
:::

还有第二种方法。奇数平方一直到$(2n - 1)^2$为止，是$(2n)^2$以内所有的平方去掉偶数平方；而偶数平方是$(2k)^2 = 4k^2$。所以和是$P_{2n} - 4P_n$。当$n = 3$时：$P_6 - 4P_3 = 91 - 56 = 35$。

## 底面是三角形的堆垛

炮弹和橙子也可以堆成每层都是三角形的堆。最上层是1个球，下面一层是3个球组成的三角形，再下面依次是6个、10个。第$k$层是由$T_k$个球组成的三角形（见@fig:sqc-tetra）。这个堆的形状是四面体，即四个面都是三角形的棱锥。

::: figure fig:sqc-tetra {fig=s20-sqc-tetra width=0.6}
从上方看一个4层的三角形堆。每层的球数依次是1、3、6和10，所以这堆共有20个球。
:::

::: definition def:sqc-tetrahedral (四面体数)
对整数$n \ge 1$，第$n$个**四面体数**是
$$ \mathrm{Te}_n = T_1 + T_2 + \dots + T_n = \sum_{k=1}^{n} \frac{k(k + 1)}{2}. $$
它是由$n$层组成的堆中的球数，其中第$k$层是一个由$T_k$个球构成的三角形。
:::

前几个四面体数是 1、4、10、20、35、56。每个数都是三角数的和。

::: proposition prop:sqc-tetrahedral (四面体数)
对每一个整数$n \ge 1$，$\mathrm{Te}_n = \frac{n(n + 1)(n + 2)}{6}$。
:::

::: proof
每一项是相邻两项乘积的一半，$T_k = \frac12 k(k + 1)$。由@prop:sig-factor和@prop:sqc-neighbours得，$\mathrm{Te}_n = \frac12 \cdot \frac{n(n + 1)(n + 2)}{3}$。
:::

::: example ex:sqc-tetra-pile (一堆12层)
兰兰用橙子搭建了一个12层的三角堆。最底层有$T_{12} = 78$个橙子，整个堆共有$\mathrm{Te}_{12} = \frac{12 \cdot 13 \cdot 14}{6} = 364$个橙子。一个12层的正方形金字塔有$P_{12} = 650$个橙子。
:::

## 用三角堆拼出方形堆

一个$k$行$k$列的正方形层，沿对角线分成一个含$T_k$个球的三角形和一个含$T_{k-1}$个球的三角形，如图@fig:sqc-split-layers所示。这就是@prop:gau-neighbours：$k^2 = T_k + T_{k-1}$，其中$T_0 = 0$。

::: figure fig:sqc-split-layers {fig=s20-sqc-split-layers width=0.6}
1、4、9 和 16 个球组成的正方形层。对角线及其以下的深色球构成一个由 $T_k$ 个球组成的三角形，浅色球构成一个由 $T_{k-1}$ 个球组成的三角形。
:::

::: proposition prop:sqc-two-piles (一个方形金字塔由两个三角堆组成)
对每一个整数$n \ge 2$，$P_n = \mathrm{Te}_n + \mathrm{Te}_{n-1}$。
:::

::: proof
由@prop:gau-neighbours得$P_n = \sum_{k=1}^{n} \left(T_k + T_{k-1}\right) = \sum_{k=1}^{n} T_k + \sum_{k=1}^{n} T_{k-1}$。第一个和是$\mathrm{Te}_n$。在第二个和中，$k = 1$这一项是$T_0 = 0$，其余各项是$T_1, \dots, T_{n-1}$，所以第二个和是$\mathrm{Te}_{n-1}$。
:::

所以，一个球堆成的方形金字塔就是两个三角堆，一个比另一个少一层。例如，$P_4 = 30 = 20 + 10 = \mathrm{Te}_4 + \mathrm{Te}_3$。公式与此一致，因为由@prop:sqc-tetrahedral可得
$$ \frac{n(n + 1)(n + 2)}{6} + \frac{(n - 1)n(n + 1)}{6} = \frac{n(n + 1)\left((n + 2) + (n - 1)\right)}{6} = \frac{n(n + 1)(2n + 1)}{6}. $$

::: check chk:sqc-mixed
1. 计算 $1 \cdot 2 + 2 \cdot 3 + \dots + 10 \cdot 11$。
2. 计算 $\mathrm{Te}_{10}$，并验证 $\mathrm{Te}_{10} - \mathrm{Te}_9 = T_{10}$。
3. 计算 $\sum_{k=1}^{10} (k^2 - 2k)$。
4. 一个方形金字塔有9层。它一共有多少个球？把这个数写成两个四面体数之和。
:::
