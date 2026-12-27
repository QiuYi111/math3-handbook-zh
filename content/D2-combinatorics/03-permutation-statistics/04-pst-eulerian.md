---
title: 欧拉数
---

下降数的分布与逆序数不同。它的数值构成一个新的三角形，欧拉于1755年在求级数$\sum_k k^n x^k$的和时遇到了它。本节按下降数对排列进行计数，证明该三角形的递推关系，并只用一个词的计数，证明沃尔皮茨基和欧拉的两个恒等式。

## 三角形

::: definition def:pst-eulerian-number (欧拉数)
对$1 \le k \le n$，**欧拉数**$A(n, k)$是满足$\operatorname{des}(w) = k - 1$的排列$w \in S_n$的个数。[欧拉多项式]{.idx}为$A_n(x) = \sum_{k=1}^{n} A(n, k) \, x^k$。
:::

::: lean def:pst-eulerian-number
:::

所以$A_n(x) = \sum_{w \in S_n} x^{\operatorname{des}(w) + 1}$是$\operatorname{des} + 1$的生成多项式。平移一位使下面的等式更简洁。我们沿用Knuth [@knuth1998，第5.1.3节]的约定；其他书按$\operatorname{des}(w) = k$计数，并相应平移下标。对于$n = 3$，排列$123$没有下降，$132$、$213$、$231$、$312$各有一个下降，$321$有两个下降。所以$A(3, 1) = 1$、$A(3, 2) = 4$、$A(3, 3) = 1$。

::: proposition prop:pst-eulerian-recurrence (欧拉数的递推关系) {lean="none: insertion bijection on descents, long"}
$A(1, 1) = 1$，以及对于$n \ge 2$和$1 \le k \le n$，
$$ A(n, k) = k \, A(n - 1, k) + (n - k + 1) \, A(n - 1, k - 1) , $$ {#eq:pst-eulerian-rec}
其中$A(n - 1, 0) = A(n - 1, n) = 0$。此外，$A(n, k) = A(n, n + 1 - k)$。
:::

::: proof
把$n$插入$v \in S_{n-1}$中，如@thm:pst-macmahon的证明中那样。四类间隙对$\operatorname{des}$的改变如下。末尾的间隙和下降之后的$\operatorname{des}(v)$个间隙不改变下降数：在下降$v_i > v_{i+1}$处，所得结果$v_i < n > v_{i+1}$是用一个下降换另一个下降。开头的间隙和上升之后的间隙会增加一个下降。所以，有$k - 1$个下降的$v$给出$k$个有$k - 1$个下降的排列。有$k - 2$个下降的$v$有$n - 2 - (k - 2) = n - k$个上升，因此给出$n - k + 1$个有$k - 1$个下降的排列。这就是@eq:pst-eulerian-rec。

为了证明对称性，[补映射]{.idx}$w \mapsto (n + 1 - w_1) \cdots (n + 1 - w_n)$把每个下降变成上升，把每个上升变成下降。因此它是有$k - 1$个下降的排列与有$n - k$个下降的排列之间的双射。
:::

@fig:pst-eulerian-triangle显示了直到$n = 7$的三角形，旁边是同样形状的帕斯卡三角形。两者的每一行都对称。帕斯卡三角形每一行各项之和为$2^{n-1}$，欧拉三角形每一行各项之和为$n!$。帕斯卡三角形的规则是把上面的两个数相加。欧拉三角形的规则是分别以$k$和以$n - k + 1$为权重相加，这两个数就是两类间隙的个数。

::: figure fig:pst-eulerian-triangle {fig=d2-pst-eulerian-triangle width=1.0}
左：帕斯卡三角形，第$n$行的$\binom{n-1}{k-1}$。右：欧拉三角形，第$n$行的$A(n, k)$。着色项展示了@eq:pst-eulerian-rec在$n = 5$、$k = 3$时的情形：$66 = 3 \cdot 11 + 3 \cdot 11$。
:::

## 沃尔皮茨基恒等式

::: theorem thm:pst-worpitzky (沃尔皮茨基恒等式) {lean="none: rests on the Eulerian recurrence or barred permutations"}
对每一个$n \ge 1$，作为$x$的多项式，
$$ x^n = \sum_{k=1}^{n} A(n, k) \binom{x + k - 1}{n} . $$ {#eq:pst-worpitzky}
:::

::: proof
两边都是关于$x$的次数不超过$n$的多项式，因此只需证明该恒等式对正整数$x$成立。然后$x^n$计算字母来自$[x]$的单词$f = f(1) f(2) \cdots f(n)$的个数。我们按一个排列对这些单词进行排序。

对于字母串$f$，令$w(f)$按字母顺序列出位置$1, \dots, n$，相同字母按位置从小到大排列。因此$f(w_1) \le f(w_2) \le \dots \le f(w_n)$。如果$w_i > w_{i+1}$是下降，那么字母$f(w_i)$和$f(w_{i+1})$不可能相等，因为相同字母保持原有的位置顺序。所以
$$ f(w_1) \le f(w_2) \le \dots \le f(w_n), \quad \text{with } f(w_i) < f(w_{i+1}) \text{ for each descent } i \text{ of } w . $$ {#eq:pst-compatible}
反之，对于每个排列$w$和在$[x]$中的序列$a_1 \le \dots \le a_n$，若它在$w$的下降处满足$a_i < a_{i+1}$，就对应恰好一个词，满足$f(w_i) = a_i$，并且$w(f) = w$。

固定$w$，它有$d$个下降。从$a_i$中减去$w$在位置$i$之前的下降数。这会把@eq:pst-compatible的序列变为形如$1 \le b_1 \le \dots \le b_n \le x - d$的序列，并且可以反过来做。由@thm:stars-and-bars知，这样的序列共有$\binom{x - d + n - 1}{n}$个，它们是从$[x - d]$中取$n$个元素的多重集；当$x \le d$时，这个二项式系数为0。所以
$$ x^n = \sum_{w \in S_n} \binom{x - \operatorname{des}(w) + n - 1}{n} = \sum_{k=1}^{n} A(n, k) \binom{x + n - k}{n} . $$
把$k$替换为$n + 1 - k$，并使用@prop:pst-eulerian-recurrence中的$A(n, n + 1 - k) = A(n, k)$。
:::

@fig:pst-worpitzky说明了这个计数。对于$n = 2$和$x = 4$，16个词分为满足$f(1) \le f(2)$的10个和满足$f(1) > f(2)$的6个，并且$16 = \binom{5}{2} + \binom{4}{2}$。对于$n = 3$和$x = 3$，$27 = 1 \cdot \binom{5}{3} + 4 \cdot \binom{4}{3} + 1 \cdot \binom{3}{3}$。从几何上看，立方体$[0, 1]^n$分成$n!$个单纯形$t_{w_1} \le \dots \le t_{w_n}$，每个单纯形对应一种坐标顺序。沃尔皮茨基恒等式逐个单纯形地计算立方体$[x]^n$的格点数，并去掉了下降处的面。

::: figure fig:pst-worpitzky {fig=d2-pst-worpitzky width=1.0}
这些词$f \colon [n] \to [x]$看作点，按它们排列$w(f)$的下降数着色：实心表示 0，空心表示 1，大圆点表示 2。左图，$n = 2$，$x = 4$：$10 + 6 = 16$。右图，$n = 3$，$x = 3$：$10 + 16 + 1 = 27$。
:::

## 欧拉级数

::: theorem thm:pst-eulerian-gf (幂的级数) {lean="none: rests on Worpitzky"}
对每一个$n \ge 1$，作为形式幂级数，
$$ \sum_{m \ge 0} m^n x^m = \frac{A_n(x)}{(1 - x)^{n+1}} . $$ {#eq:pst-eulerian-gf}
:::

::: proof
由@eq:pst-worpitzky与$x = m$，
$$ \sum_{m \ge 0} m^n x^m = \sum_{k=1}^{n} A(n, k) \sum_{m \ge 0} \binom{m + k - 1}{n} x^m . $$
填入$j = m + k - 1$。由于$\binom{j}{n} = 0$对$j < n$和$k - 1 < n$成立，内层求和为$x^{1-k} \sum_{j \ge n} \binom{j}{n} x^j$。由@prop:gf-negative-powers得$\sum_{j \ge n} \binom{j}{n} x^j = x^n / (1 - x)^{n+1}$。因此内层求和为$x^{n+1-k} / (1 - x)^{n+1}$，且
$$ \sum_{m \ge 0} m^n x^m = \frac{1}{(1 - x)^{n+1}} \sum_{k=1}^{n} A(n, k) \, x^{n+1-k} . $$
由对称性$A(n, k) = A(n, n + 1 - k)$，最后一个和为$A_n(x)$。
:::

当$n = 1$时，这是$\sum_m m x^m = x/(1 - x)^2$；当$n = 2$时，它是$\sum_m m^2 x^m = (x + x^2)/(1 - x)^3$。欧拉以这种形式发现了分子 [@euler1755]。测试`TestEulerian`将@eq:pst-eulerian-rec与$n \le 9$的下降数进行核对，并将@eq:pst-worpitzky和@eq:pst-eulerian-gf与`examples/D2/poly`的多项式在$n \le 12$时进行核对。

::: check chk:pst-eulerian
1. 由第4行$1, 11, 11, 1$，通过@eq:pst-eulerian-rec计算欧拉三角形的第5行。
2. 检查 @eq:pst-worpitzky 是否符合 $n = 3$ 和 $x = 2$。
:::
