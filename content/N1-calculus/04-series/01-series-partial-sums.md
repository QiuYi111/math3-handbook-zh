---
title: 级数及其部分和
---

朝距离墙1公尺处走去。先走剩下距离的一半，然后走剩余距离的一半，再走剩余距离的一半。走了$n$步后，你已走了
$$ s_n = \frac12 + \frac14 + \dots + \frac1{2^n} = 1 - \frac1{2^n} $$
米，因为剩下的部分是$1/2^n$。@fig:ser-geometric-squares展示了与单位正方形分割相同的求和过程：每一块都是剩余部分的一半。数字$s_1, s_2, s_3, s_4$是$0.5$、$0.75$、$0.875$、$0.9375$。它们永远达不到1，但可以无限接近1，所以$s_n \to 1$。自然地，我们可以认为无穷级数$\tfrac12 + \tfrac14 + \tfrac18 + \dots$等于1。

::: figure fig:ser-geometric-squares {fig=n1-geometric-squares width=0.5}
单位正方形切分成面积为$\tfrac12, \tfrac14, \tfrac18, \dots$的小块：每块都是剩余部分的一半。切出$n$块后，剩下的部分面积为$1/2^n$，因此这些面积加起来是1。
:::

基本思路相同。我们无法相加无穷多个数，但可以对每一个$n$相加前$n$个数，然后问这些有限和是否具有极限。

::: definition def:series (级数)
设$(a_n)_{n \ge 1}$为一个实数序列。以$a_n$为项的**级数**是这个序列与其部分和序列（@def:partial-sum）构成的数对。我们将其写作
$$ \sum_{n=1}^{\infty} a_n \quad\text{or}\quad a_1 + a_2 + a_3 + \cdots . $$
:::

::: definition def:partial-sum (部分和)
$n$项的**部分和**是数列$\sum_{n=1}^\infty a_n$的有限和
$$ s_n = a_1 + a_2 + \dots + a_n = \sum_{k=1}^{n} a_k . $$
:::

::: definition def:series-converges (收敛级数，和)
级数$\sum_{n=1}^\infty a_n$是一个**收敛级数**，或称收敛，当且仅当它的部分和序列$(s_n)$收敛。极限$L = \lim_{n \to \infty} s_n$是该级数的和，我们写作$\sum_{n=1}^\infty a_n = L$。如果级数不收敛，则称为发散。若$s_n \to \infty$，我们说该级数发散到$\infty$，并写作$\sum_{n=1}^\infty a_n = \infty$。
:::

一个级数是序列的另一种形式。各项通过相加得到部分和，$s_n = s_{n-1} + a_n$，部分和通过相减还原为各项，$a_n = s_n - s_{n-1}$（其中包含$s_0 = 0$）。每一个关于级数的陈述都是关于序列$(s_n)$的陈述，而@def:sequence-limit说明了其极限的含义：对于每一个$\varepsilon > 0$，都存在一个$N$，使得$|s_n - L| < \varepsilon$对所有$n \ge N$成立。

符号$\sum_{n=1}^\infty a_n$有两个作用。它表示这个数列，无论是否收敛；当有和时，它也表示这个和。具体是哪一个，由上下文决定。一个数列也可能从$n = 0$开始，或从另一个下标开始，如$\sum_{n=0}^\infty r^n$；此时$s_n$是到下标$n$为止的各项之和。

## 几何级数

走向墙壁的过程是后面各章都会出现的一类级数的例子。对实数$r$，公比为$r$的**几何级数**是
$$ \sum_{n=0}^{\infty} r^n = 1 + r + r^2 + r^3 + \cdots . $$

::: proposition prop:ser-geometric (几何级数)
设$r$为一个实数。若$|r| < 1$，则几何级数收敛且
$$ \sum_{n=0}^{\infty} r^n = \frac{1}{1 - r} . $$ {#eq:ser-geometric}
如果$|r| \ge 1$，几何级数发散。
:::

::: proof
对于$r \neq 1$，将部分和$s_n = 1 + r + \dots + r^n$乘以$1 - r$。所有项成对抵消，仅剩下第一项和最后一项：
$$ (1 - r)s_n = (1 + r + \dots + r^n) - (r + r^2 + \dots + r^{n+1}) = 1 - r^{n+1} . $$
所以 $s_n = (1 - r^{n+1})/(1 - r)$。如果 $|r| < 1$，则 $r^{n+1} \to 0$由 @prop:geometric-sequence-limit得出，且极限法则（@thm:limit-algebra）给出 $s_n \to 1/(1 - r)$。

若$|r| \ge 1$，则$|r^n| = |r|^n \ge 1$对每一个$n$成立，因此各项不趋于0。一项不趋于0的级数发散，如@prop:ser-terms-to-zero下一节所示。（对于$r = 1$，我们也可直接看出：$s_n = n + 1 \to \infty$。）
:::

::: lean prop:ser-geometric
:::

走向墙壁的过程就是$r = \tfrac12$的情形去掉首项：$\sum_{n=1}^\infty (1/2)^n = 1/(1 - \tfrac12) - 1 = 1$。再看两个例子，就能看到公式如何应用。

::: example ex:ser-decimal (循环小数)
循环小数$0.\overline{36} = 0.363636\ldots$表示为级数$\tfrac{36}{100} + \tfrac{36}{100^2} + \tfrac{36}{100^3} + \cdots$。这是$\tfrac{36}{100}$倍的公比为$r = \tfrac1{100}$的几何级数，因此它的和是
$$ \frac{36}{100} \cdot \frac{1}{1 - \frac{1}{100}} = \frac{36}{99} = \frac{4}{11} . $$
同样地 $0.999\ldots = \tfrac{9}{10} \cdot \tfrac{1}{1 - 1/10} = 1$。两个小数 $0.999\ldots$ 和 $1.000\ldots$ 表示同一个实数。
:::

::: example ex:ser-telescoping (一个裂项级数)
$\sum_{n=1}^\infty \frac{1}{n(n + 1)}$的项拆分为$\frac{1}{n(n+1)} = \frac1n - \frac1{n+1}$。在部分和中，每个$-\tfrac1{k+1}$抵消了下一个$+\tfrac1{k+1}$：
$$ s_n = \Bigl(1 - \frac12\Bigr) + \Bigl(\frac12 - \frac13\Bigr) + \dots + \Bigl(\frac1n - \frac1{n+1}\Bigr) = 1 - \frac{1}{n + 1} . $$
所以$s_n \to 1$，并且$\sum_{n=1}^\infty \frac{1}{n(n+1)} = 1$。像这样，部分和像望远镜一样层层抵消的级数，称为望远镜级数。它是少数几种我们能手算出和的级数之一。
:::

::: example ex:ser-grandi (一个部分和有界的但发散的级数)
$1 - 1 + 1 - 1 + \cdots$的部分和是$1, 0, 1, 0, \dots$。它们始终在0到1之间，但没有极限，因此级数发散。将项两两分组为$(1 - 1) + (1 - 1) + \cdots$得到0，将项分组为$1 + (-1 + 1) + \cdots$得到1。这两种分组都形成了具有不同部分和的新级数，因此它们对原级数没有任何说明作用。
:::

## 收敛级数的运算法则

两个收敛级数可以逐项相加，一个收敛级数可以乘以一个常数。这两条规则都源于数列的相应规则。

::: proposition prop:ser-linear (级数的和与数乘)
设$\sum a_n = A$和$\sum b_n = B$为收敛级数，设$c$为一个实数。则$\sum (a_n + b_n)$和$\sum c\,a_n$收敛，且
$$ \sum_{n=1}^\infty (a_n + b_n) = A + B, \qquad \sum_{n=1}^\infty c\,a_n = cA . $$
:::

::: proof
$\sum (a_n + b_n)$的部分和是$\sum_{k=1}^n (a_k + b_k) = \sum_{k=1}^n a_k + \sum_{k=1}^n b_k$，即两个级数的部分和相加。由@thm:limit-algebra可知，它们趋于$A + B$。$\sum c\,a_n$的部分和是$\sum a_n$的部分和的$c$倍，且趋于$cA$。
:::

级数的前几项改变其和，但不改变其收敛性。因此在以下检验中，我们可以表述为“各项满足$n \ge N$”。

::: proposition prop:ser-tail (一个级数及其余项)
设$N \ge 1$。级数$\sum_{n=1}^\infty a_n$收敛当且仅当余项级数$\sum_{n=N+1}^\infty a_n$收敛，且此时
$$ \sum_{n=1}^\infty a_n = (a_1 + \dots + a_N) + \sum_{n=N+1}^\infty a_n . $$
特别地，收敛级数的尾项 $\sum_{n=N+1}^\infty a_n$ 当 $N \to \infty$ 时趋于 0。
:::

::: proof
对$n > N$，余项级数的部分和$t_n = a_{N+1} + \dots + a_n$为$s_n - s_N$，其中$s_N$是固定的。因此$(t_n)$收敛当且仅当$(s_n)$收敛，且$\lim t_n = \lim s_n - s_N$。若和为$L$，则$N$之后的余项之和为$L - s_N$，它趋于$L - L = 0$。
:::

::: pitfall pit:ser-sequence-or-series
一个级数与其各项构成的数列是两回事。数列$1/n$收敛于0；级数$\sum 1/n$发散，下一节将证明。数列$1, -1, 1, -1, \dots$发散，级数也发散。当你看到“收敛”这个词时，要判断它是针对各项$a_n$，还是针对部分和$s_n$。
:::

::: check chk:ser-partial-sums
1. 求$\sum_{n=1}^\infty (-\tfrac13)^n$的前四项部分和及其总和。
2. 把$0.\overline{7}$和$0.1\overline{2} = 0.1222\ldots$写成等比级数，并化成分数。
3. 级数的前n项和是 $s_n = 3 - 2/n$。求 $a_1$，级数的通项 $a_n$ 对应于 $n \ge 2$，以及和。
:::
