---
title: 不含等差数列的集合
---

三个数$a, a + n, a + 2n$，其中$n \ge 1$，构成三项等差数列。中间一项是另外两项的平均值。从$1, \dots, 9$中选取若干个数，要求其中任意三个都不构成等差数列，最多能选几个？可以选五个：$\{1, 2, 4, 8, 9\}$。六个不行。对$N = 1, 2, \dots, 9$，最大的集合有$1, 2, 2, 3, 4, 4, 4, 4, 5$个元素。我们用$r_3(N)$记这个数，用$r_k(N)$记$k$项的等差数列。

@fig:fmr-opening给出了$r_3(N)$在$N \le 27$中的情形。对$N = 27$，最大的集合有$11$个元素。占比$r_3(N) / N$从$1$降到$\frac{11}{27}$。它趋于$0$，还是对所有$N$都保持在某个正数之上？同样的问题对每个$k$都成立。

## 两种密度

为了对无限集提出同样的问题，需要定义集合在整数中的占比。

::: definition def:fmr-density (上密度)
设$E \subseteq \mathbb{Z}$。$E$的**上密度**是
$$ \overline{d}(E) = \limsup_{N \to \infty} \frac{\lvert E \cap \{1, \dots, N\} \rvert}{N} . $$ {#eq:fmr-upper-density}
$E$的**上 Banach 密度**是
$$ d^*(E) = \lim_{N \to \infty} \; \max_{M \in \mathbb{Z}} \frac{\lvert E \cap [M, M + N) \rvert}{N} . $$ {#eq:fmr-banach-density}
:::

$\lvert E \cap [M, M + N) \rvert$在$M$上的最大值$s_N$是次可加的：$s_{N + N'} \le s_N + s_{N'}$，因为长度为$N + N'$的区间可分成两段。由 Fekete 引理（@lem:bkh-fekete），极限存在，且等于各数$\frac{s_N}{N}$的下确界。特别地
$$ \overline{d}(E) \le d^*(E) \le 1 . $$ {#eq:fmr-two-densities}
第一种密度只看从$1$开始的区间，第二种密度看所有区间。

::: example ex:fmr-blocks (长块)
设$E$是区间$[m^3, m^3 + m]$的并，其中$m \ge 1$（@fig:fmr-density）。每个区间含$m + 1$个整数。若$m^3 \le N < (m+1)^3$，则
$$ \lvert E \cap \{1, \dots, N\} \rvert \le \sum_{j=1}^{m} (j + 1) = \frac{m(m + 3)}{2} \le 2 m^2 \le 2 N^{2/3} . $$
所以 $\overline{d}(E) = 0$。但 $E$包含每种长度的块，因此 $d^*(E) = 1$。
:::

::: figure fig:fmr-density {fig=n16-fmr-density width=0.95}
@ex:fmr-blocks在到$N = 400$为止的范围内的情形。上：块。下：$E$在$\{1, \dots, N\}$中的占比，以及整个集合$E$中长度为$N$的最佳区间内的占比，后者为$1$。
:::

@ex:fmr-blocks的集合有各种长度的等差数列，因为它有各种长度的块。因此，先看上少数几个位置上的集合大小似乎就够了。我们要问：这是否总是够用？

## Erdős 与 Turán 的问题

1936年，Erdős 和 Turán 研究了$r_3(N)$[@erdosturan1936]。他们猜想：正密度的整数集包含各种长度的等差数列，正如 Gowers 所转述的 [@gowers2001, 第1节]。van der Waerden 定理（@thm:prc-vdw）说明，任意有限染色中总有一种颜色含长等差数列，但没有指出是哪一种颜色。该猜想说，密度最大的那种颜色含有。Roth 证明了项数为三的情形 [@roth1953]，Szemerédi 证明了所有长度的情形 [@szemeredi1975]。

本章完整证明 Szemerédi 定理：*满足$d^*(E) > 0$的整数集$E$包含各种长度的等差数列*（@thm:fmr-szemeredi）。由@eq:fmr-two-densities，若$\overline{d}(E) > 0$，则假设成立。证明归功于 Furstenberg [@furstenberg1977]。它把$E$变成系统中的一个正测度集合$A$，并把$E$中的等差数列变成$A$中一个在时刻$n, 2n, \dots, (k-1)n$回到$A$的点。我们需要一个$n$保证所有这些回归，这就是**多重回归**。Poincaré 定理（@thm:prc-poincare）是只回归一次的情形。

::: pitfall pit:fmr-infinite (不能有无限等差数列)
正密度不能保证存在无限等差数列。从正整数中去掉每个等差数列$a, a + n, a + 2n, \dots$中的一项，其中$a, n \ge 1$。这样的等差数列可数多个。对第$i$个，可以选一个大于$2^i$的数去掉，剩下的集合密度仍为$1$。
:::

::: check chk:fmr-opening
1. 在$\{1, 2, 3, 4\}$中找出一个不含三项等差数列的三元素集合。为什么$r_3(5) \ge 4$？
2. 偶数的两种密度各是多少？负整数呢？
3. 设 $d^*(E) = 1$。证明 $E$包含每种长度的块。
:::
