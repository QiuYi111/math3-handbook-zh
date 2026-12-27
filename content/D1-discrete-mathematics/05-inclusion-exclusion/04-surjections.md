---
title: 满射
---

第一章计算了从一个$n$元集到一个$k$元集的所有函数，第二章计算了单射函数。满射函数——即映射到目标集的函数——则被留待本章解决：在十二种情形的表格中，其对应单元格指向了本章。容斥原理填补了这一空白。

## 满射数

从集合$X$到集合$Y$的满射个数只取决于$\lvert X \rvert$和$\lvert Y \rvert$：双射$X \to [n]$和$Y \to [k]$把每个满射$X \to Y$变为一个满射$[n] \to [k]$，反过来也一样。所以只需计算从$[n]$到$[k]$的满射个数。

::: definition def:surjection-count (满射函数的个数)
对整数$n, k \ge 0$，**满射数**$\operatorname{Sur}(n, k)$是从$[n]$到$[k]$的满射函数的个数。
:::

::: lean def:surjection-count
:::

从$[3]$到$[2]$的函数若不是常值函数就是满射，所以$\operatorname{Sur}(3, 2) = 2^3 - 2 = 6$。若$n < k$，则从$[n]$出发的函数至多取到$n$个值，所以$\operatorname{Sur}(n, k) = 0$。从$[n]$到$[n]$的满射是双射，所以$\operatorname{Sur}(n, n) = n!$。又$\operatorname{Sur}(0, 0) = 1$，即空函数；而当$n \ge 1$时，$\operatorname{Sur}(n, 0) = 0$。

::: theorem thm:surjection-count (计算满射函数的个数)
对整数$n, k \ge 0$，
$$ \operatorname{Sur}(n, k) = \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n . $$ {#eq:ie-surjections}
:::

::: proof
设$U$为从$[n]$到$[k]$的所有函数的集合；由@thm:count-functions可知共有$k^n$个。对$i \in [k]$，设$A_i$为漏掉值$i$的函数的集合。一个函数是满射，当且仅当它不属于任何$A_i$。对$J \subseteq [k]$，$A_J$中的函数漏掉$J$的每个值，所以它们是从$[n]$到$[k] \setminus J$的函数，共有$\lvert A_J \rvert = (k - \lvert J \rvert)^n$个。这只依赖于$\lvert J \rvert$，由@cor:ie-symmetric得到@eq:ie-surjections。
:::

::: lean thm:surjection-count
:::

把四个球放入三个盒子且没有空盒时，由@eq:ie-surjections得到$3^4 - 3 \cdot 2^4 + 3 \cdot 1^4 - 0 = 81 - 48 + 3 = 36$。$\operatorname{Sur}(n, k)$对$1 \le k \le n \le 5$的前几个值如下。

| | $k = 1$ | $k = 2$ | $k = 3$ | $k = 4$ | $k = 5$ |
| --- | --- | --- | --- | --- | --- |
| $n = 1$ | 1 | | | | |
| $n = 2$ | 1 | 2 | | | |
| $n = 3$ | 1 | 6 | 6 | | |
| $n = 4$ | 1 | 14 | 36 | 24 | |
| $n = 5$ | 1 | 30 | 150 | 240 | 120 |

定理中$n < k$和$n = k$的情形给出两个恒等式，它们从求和式本身很难看出。

::: corollary cor:ie-surjection-identities (两个恒等式)
对整数$k \ge 1$和$0 \le n < k$，
$$ \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n = 0 , \qquad \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^k = k! . $$
:::

::: lean cor:ie-surjection-identities
:::

对于$k = 3$，第二个恒等式为$27 - 3 \cdot 8 + 3 \cdot 1 - 0 = 6$。

## 第二类斯特林数

满射$f$从$[n]$到$[k]$把$[n]$分成$k$个块$f^{-1}(1), \dots, f^{-1}(k)$，每块都非空。在第二章的十二种情形中，这就是球不同、盒子不同、每盒至少一个球的情形。如果忽略盒子的名字，剩下的就只有这个划分：$[n]$分成$k$个非空块的一个划分。这种划分的个数是第二类斯特林数$S(n, k)$，第八章将研究它（@def:stirling-second）。

::: proposition prop:ie-stirling-formula ($S(n, k)$的公式)
对整数$n, k \ge 0$，有$\operatorname{Sur}(n, k) = k! \, S(n, k)$，因此
$$ S(n, k) = \frac{1}{k!} \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n . $$
:::

::: proof
把每个满射$f$映到$[n]$的划分$\{ f^{-1}(1), \dots, f^{-1}(k) \}$。每个由$k$个非空块组成的划分恰好来自$k!$个满射，每个满射对应着给$k$个块分配$k$个名字$1, \dots, k$的一种方式（即从块的集合到$[k]$的双射，@thm:count-permutations）。由除法法则@prop:sel-division-rule，得到$\operatorname{Sur}(n, k) = k! \, S(n, k)$。然后用@eq:ie-surjections。
:::

::: lean prop:ie-stirling-formula
:::

@fig:ie-surjections展示了$n = 4$、$k = 3$的情形：六种划分，每种用$3! = 6$种方式命名，得到 36 个满射。

::: figure fig:ie-surjections {fig=d1-surjection-boxes width=0.8}
六个把球$1, 2, 3, 4$分成三个非空块的划分；每个划分中都有一个块装两个球。所以$S(4, 3) = 6$，而把各块命名为$a$、$b$、$c$有$3!$种方式，得到$\operatorname{Sur}(4, 3) = 36$。
:::

::: example ex:ie-toys (三个孩子的玩具)
六个不同的玩具分给三个孩子，每个孩子至少得到一个玩具。一份礼物分配方案是从玩具到孩子的满射函数，因此共有
$$ \operatorname{Sur}(6, 3) = 3^6 - 3 \cdot 2^6 + 3 \cdot 1^6 = 729 - 192 + 3 = 540 $$
种方案。如果改为把玩具放入三个相同的袋子，没有空袋，且袋子不加区分，则有$S(6, 3) = 540 / 6 = 90$种方式。
:::

::: example ex:ie-two-blocks (两个块的情况)
对于$k = 2$，由公式得$n \ge 1$下的$S(n, 2) = \frac12 (2^n - 2) = 2^{n-1} - 1$。直接计数结果一致：把$[n]$分成两个块的划分由不含$n$的块$B$确定，而$B$可以是$[n - 1]$的任意非空子集，这给出$2^{n-1} - 1$种选择。
:::

@prop:ie-stirling-formula的公式含有正负号和除法，所以不容易看出$S(n, k)$是非负整数。第八章给出$S(n, k)$的只含加法的递推关系，以及它的数值表。

::: check chk:ie-surjections
1. 由@eq:ie-surjections计算$\operatorname{Sur}(4, 2)$，并用直接计数来验证。
2. 计算 $\operatorname{Sur}(5, 3)$ 和 $S(5, 3)$。
3. 有多少种方法可以将5个人分成3个非空队伍，分别命名为红色、绿色和蓝色？
:::
