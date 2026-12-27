---
title: 对角线上的和
---

在@fig:pas-opening中，将从第 2 行末端向左下方延伸的数$1, 3, 6, 10$相加，和是 20，而 20 位于第 6 行，在 10 的右下方。其他斜线上也是如此：$1 + 4 + 10 = 15$，而 15 位于第 6 行。这种规律就是**曲棍球棒恒等式**。

::: theorem thm:pas-hockey (曲棍球棒恒等式)
设$k$和$n$为整数，且满足$0 \le k \le n$。则
$$ \binom{k}{k} + \binom{k + 1}{k} + \binom{k + 2}{k} + \dots + \binom{n}{k} = \binom{n + 1}{k + 1}. $$
:::

@fig:pas-hockey展示了$k = 2$与$n = 5$之间的恒等式。左边的数字排成一条长线，如同棍子的手柄。右边的数字是刀刃。

::: figure fig:pas-hockey {fig=s21-pas-hockey width=0.6}
$k = 2$与$n = 5$的曲棍棒：$\binom{2}{2} + \binom{3}{2} + \binom{4}{2} + \binom{5}{2} = 1 + 3 + 6 + 10 = 20 = \binom{6}{3}$。
:::

::: proof
首先，用计数方法证明。数出$\{1, 2, \dots, n + 1\}$中由$k + 1$个元素组成的子集。这样的子集有$\binom{n + 1}{k + 1}$个。按其中最大的元素$m$给这些子集排序。$m$的取值至少是$k + 1$，至多是$n + 1$。如果最大的元素是$m$，那么其余$k$个元素是$\{1, \dots, m - 1\}$的子集，所以这样的子集有$\binom{m - 1}{k}$个。当$m = k + 1, k + 2, \dots, n + 1$时，这些数是$\binom{k}{k}, \binom{k + 1}{k}, \dots, \binom{n}{k}$。由加法原理，它们的和是$\binom{n + 1}{k + 1}$。

其次，用帕斯卡法则证明。对固定的$k$，关于$n$用数学归纳法。当$n = k$时，两边都等于 1。设$n > k$，并假设恒等式对$n - 1$成立。那么到$\binom{n - 1}{k}$为止各项之和是$\binom{n}{k + 1}$，所以
$$ \binom{k}{k} + \dots + \binom{n - 1}{k} + \binom{n}{k} = \binom{n}{k + 1} + \binom{n}{k} = \binom{n + 1}{k + 1}, $$
利用第$n + 1$行的@thm:pas-rule，并代入$k + 1$。
:::

帕斯卡法则的这个证明展示了三角形中的曲棍球棒。刀刃$\binom{n + 1}{k + 1}$等于第$n$行中的$\binom{n}{k}$加上它右边那个数。那个数又是一个和，如此沿棒柄向上递推。

::: example ex:pas-gauss (和 $1 + 2 + \dots + n$)
当$k = 1$时，棒柄是$\binom{1}{1} + \binom{2}{1} + \dots + \binom{n}{1} = 1 + 2 + \dots + n$。所以
$$ 1 + 2 + \dots + n = \binom{n + 1}{2} = \frac{(n + 1) n}{2}. $$
这是 S20 第 3 章中的高斯求和。取$n = 100$得$\binom{101}{2} = 5050$。
:::

::: example ex:pas-pyramid (球堆金字塔)
球堆成一个底面为三角形的金字塔。最上层有 1 个球，下面各层分别有$3, 6, 10, \dots$个球，是三角形数。从上往下数第$m$层有$\binom{m + 1}{2}$个球。一个 4 层的金字塔共有
$$ \binom{2}{2} + \binom{3}{2} + \binom{4}{2} + \binom{5}{2} = \binom{6}{3} = 20 $$
个球，如@fig:pas-hockey。这些金字塔中的球数$\binom{m + 2}{3} = 1, 4, 10, 20, 35, \dots$称为四面体数。
:::

::: pitfall pit:pas-hockey-start (棒柄从边缘开始)
恒等式要求求和从边缘处的$\binom{k}{k} = 1$开始。如果求和从更低处开始，就减去缺少的部分。例如，
$$ \binom{4}{2} + \binom{5}{2} + \binom{6}{2} = \binom{7}{3} - \Bigl(\binom{2}{2} + \binom{3}{2}\Bigr) = 35 - \binom{4}{3} = 35 - 4 = 31, $$
而确实有$6 + 10 + 15 = 31$。
:::

::: check chk:pas-patterns
1. 用曲棍球棒恒等式计算$1 + 4 + 10 + 20 + 35$。
2. 用曲棍球棒恒等式计算$1 + 2 + 3 + \dots + 30$。
3. 计算 $\binom{5}{2} + \binom{6}{2} + \binom{7}{2} + \binom{8}{2} + \binom{9}{2}$。
4. 由对称性，每根曲棍球棒都有镜像。将@fig:pas-hockey的镜像写成$\binom{n}{0}$、$\binom{n + 1}{1}$等的和。
:::
