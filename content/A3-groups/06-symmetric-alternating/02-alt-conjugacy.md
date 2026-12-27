---
title: 循环类型与共轭
---

@thm:alt-cycle-decomposition的分解给出了每个置换一个形状：它包含多少个不同长度的循环。共轭保持形状，仅改变点的名称。本节说明形状正是共轭所保持的全部内容，并计算每种形状的置换数量。

## 循环类型

::: definition def:alt-cycle-type (循环类型)
设 $\sigma \in S_n$。将 $\sigma$的循环长度按降序排列，每个不动点视为长度为1的循环。这个正整数列表，其和为 $n$，称为 $\sigma$的**循环类型**。我们将其写成一个和的形式，例如 $4 + 3 + 2$。
:::

@fig:alt-cycle-arrows的置换具有循环类型$4 + 3 + 2$，$S_5$中的一个对换具有循环类型$2 + 1 + 1 + 1$。一组按降序排列的正整数，其和为$n$，称为数$n$的一个划分。每个$n$的划分都是某个置换的循环类型：将$1, 2, \dots, n$划分为给定长度的连续块，并将每一块视为一个循环。数字5有七个划分，它们是@fig:alt-classes-s5中的七个方框。循环类型给出了顺序，由@prop:grp-permutation-order决定：它是各部分的最小公倍数。

## 共轭会重新命名这些点。

@ex:hom-conjugate-permutations在$S_n$中找到了共轭的规则。如果$\tau(i) = j$，那么$\sigma\tau\sigma^{-1}$把$\sigma(i)$送到$\sigma(j)$。因此，$\sigma\tau\sigma^{-1}$的箭头图就是把$\tau$的图中每个标签$i$替换为$\sigma(i)$后的图：
$$ \sigma\,(a_1\ a_2\ \dots\ a_k)\,\sigma^{-1} = (\sigma(a_1)\ \sigma(a_2)\ \dots\ \sigma(a_k)) . $$ {#eq:alt-relabel}
对于不相交的循环的乘积，我们对每个因子应用@eq:alt-relabel，因为$\sigma(c_1 c_2)\sigma^{-1} = (\sigma c_1 \sigma^{-1})(\sigma c_2 \sigma^{-1})$。@fig:alt-conjugate-relabel展示了$\tau = (1\ 2\ 3)(4\ 5)$和$\sigma = (1\ 4)(2\ 5)$的规则。

::: figure fig:alt-conjugate-relabel {fig=a3-alt-conjugate-relabel width=0.85}
共轭是一种重标记。左图：$\tau = (1\ 2\ 3)(4\ 5)$表示为两个循环。右图：相同的循环中，将每个标签$i$替换为$\sigma(i)$，对应$\sigma = (1\ 4)(2\ 5)$。结果是$\sigma\tau\sigma^{-1} = (4\ 5\ 3)(1\ 2)$，具有相同的循环类型$3 + 2$。
:::

::: theorem thm:alt-conjugacy ($S_n$中的共轭)
$S_n$中的两个置换互为共轭，当且仅当它们具有相同的循环类型。因此，$S_n$的共轭类与$n$的划分一一对应。
:::

::: proof
若$\rho = \sigma\tau\sigma^{-1}$，则由@eq:alt-relabel可知，$\rho$的循环是$\tau$的循环以新标签表示，且长度相同。$\rho$的不动点是$\tau$的不动点在$\sigma$下的像。因此$\rho$与$\tau$具有相同的循环类型。

反过来，设$\tau$和$\rho$具有相同的循环类型。将$\tau$的循环（包含不动点）按最长优先、依次排列成一行。同样地，将$\rho$的循环按相同方式排列在下方，使得$\rho$的每一个循环都位于对应长度的$\tau$的循环正下方。每个数字$1, \dots, n$在每一行中恰好出现一次。令$\sigma$为将上一行中的每个数映射到其正下方数的置换。则$\sigma$将$\tau$的每一个循环$(a_1\ \dots\ a_k)$映射到$\rho$的对应循环$(\sigma(a_1)\ \dots\ \sigma(a_k))$，因此$\sigma\tau\sigma^{-1} = \rho$由@eq:alt-relabel得到。
:::

例如，令$\tau = (1\ 2\ 3)(4\ 5)$和$\rho = (2\ 5\ 4)(1\ 3)$在$S_5$中。写
$$ \begin{matrix} (1 & 2 & 3) & (4 & 5) \\ (2 & 5 & 4) & (1 & 3) \end{matrix} $$
并读出$\sigma$：$1 \mapsto 2$，$2 \mapsto 5$，$3 \mapsto 4$，$4 \mapsto 1$，$5 \mapsto 3$。所以$\sigma = (1\ 2\ 5\ 3\ 4)$，且$\sigma\tau\sigma^{-1} = \rho$。用其他方式写$\rho$会得到其他$\sigma$。从5开始写这个3-循环，如$(5\ 4\ 2)$，可得到第二个。这些都由@exr:alt-conjugators统计。

## 一个班级的规模

为计算给定循环类型的置换数，需填写一个模板。对于$S_5$中的类型$3 + 2$，其模板为$(\cdot\ \cdot\ \cdot)(\cdot\ \cdot)$。有$5! = 120$种方法将数字$1, \dots, 5$填入五个位置。每種该类型的置换来自$3 \cdot 2 = 6$种填法，因为3-循环可从其3个点中任选起点，而对换可从其2个点中任选起点。因此，该类型的置换共有$120/6 = 20$个，即类型$3 + 2$。当多个循环长度相同时，不同填法之间还可以交换整个循环。

::: proposition prop:alt-class-size (一个班级的规模)
设数$n$的一个划分中有$m_k$个部分等于$k$，其中$k = 1, \dots, n$。那么，$S_n$中具有这种循环类型的置换个数是
$$ \frac{n!}{\prod_{k} k^{m_k}\, m_k!} . $$ {#eq:alt-class-size}
每个这样的排列的中心化子有$\prod_k k^{m_k} m_k!$个元素。
:::

::: proof
制作一个模板：对每个$k$，放入$m_k$个长度为$k$的空循环，不动点也视为长度为1的循环。以所有$n!$种方式将$1, \dots, n$填入这$n$个位置，就得到该类型的所有置换。根据@thm:alt-cycle-decomposition中的唯一性，两种填法给出同一个置换，当且仅当它们只在某些循环的起点选择或相同长度循环的排列顺序上不同。每个长度为$k$的循环有$k$种起点选择，$m_k$个长度为$k$的循环可排成$m_k!$种顺序。因此，每个置换恰好来自$\prod_k k^{m_k} m_k!$种填法，由此得到@eq:alt-class-size。由@thm:alt-conjugacy可知，该类型的置换构成一个共轭类；由@prop:act-class-size可知，其大小为$[S_n : C_{S_n}(\sigma)]$。所以$|C_{S_n}(\sigma)| = \prod_k k^{m_k} m_k!$。
:::

对于$S_5$，七个划分给出了@fig:alt-classes-s5中的共轭类。它们的大小是
$$ 1 + 10 + 15 + 20 + 20 + 30 + 24 = 120 . $$
例如，类型$2 + 2 + 1$有$m_2 = 2$和$m_1 = 1$，因此其共轭类有$120/(2^2 \cdot 2! \cdot 1) = 15$个元素。5-循环所在的共轭类有$120/5 = 24$个元素。$S_4$中的共轭类也由同一公式得到，见@fig:act-classes-s4。

::: figure fig:alt-classes-s5 {fig=a3-alt-classes-s5 width=1.0}
$S_5$的七个共轭类，每个划分对应一个。每个框中显示循环的形状、该类的大小以及其中元素的阶。四个阴影的共轭类由偶置换组成（@sec:alt-sign），它们共有60个元素。
:::

::: example ex:alt-centralizer (中心化子)
$S_5$中$(1\ 2\ 3)$所在的共轭类的类型为$3 + 1 + 1$，有$120/(3 \cdot 1 \cdot 2!) = 20$个元素。因此其中心化子有$120/20 = 6$个元素。其中有六个元素容易找出：$(1\ 2\ 3)$的幂与它交换，与它不相交的$(4\ 5)$也与它交换。所以中心化子为$\{ (1\ 2\ 3)^i (4\ 5)^j : 0 \leq i \leq 2,\ 0 \leq j \leq 1 \}$，即由$(1\ 2\ 3)(4\ 5)$生成的循环群，阶为6。
:::

::: check chk:alt-conjugacy
1. $(1\ 2)(3\ 4\ 5)$与$(1\ 4\ 2)(3\ 5)$在$S_5$中共轭吗？求一个$\sigma$，使它将前者共轭为后者。
2. $S_6$有多少个4-循环？
3. $S_4$中$(1\ 2)(3\ 4)$的中心化子有多少个元素？请列出它们。
:::
