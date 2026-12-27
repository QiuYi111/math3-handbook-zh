---
title: Ruzsa-Szemerédi 定理
---

现在我们可以回答开头的问题了。满足六点条件的系统至多有$o(n^2)$个三元组。

::: theorem thm:rmvl-ruzsa-szemeredi (Ruzsa 和 Szemerédi)
对每个$\varepsilon > 0$，存在$n_0$，使得对所有$n \ge n_0$都有$f(n; 6, 3) \le \varepsilon n^2$。换句话说，$f(n; 6, 3) = o(n^2)$。
:::

这是**Ruzsa-Szemerédi 定理**，也称为$(6, 3)$定理。思路如下：三元组的图至多有$n^2$个三角形，与$n^3$相比很少。但这些三角形没有公共边，所以每个三角形都要单独删除。

::: proof
设$S$是$n$个点上满足六点条件的三元组集合。由@lem:rmvl-linear，它有一个线性子集$S'$，其中含$t \ge \lvert S \rvert - \frac{n}{4}$个三元组。设$G$是$S'$中三元组构成的图。由@prop:rmvl-triangles，它的三角形正是$S'$中满足$t$的三元组，且任意两个都没有公共边。所以$3t \le \binom{n}{2}$，要破坏$G$中的所有三角形，至少必须删除$t$条边。

设$\delta$为$\frac{\varepsilon}{2}$满足@thm:rmvl-triangle-removal的对数。若$n \ge \frac{1}{\delta}$，则$G$有$t \le \frac{n^2}{6} \le \delta n^3$个三角形。所以至多删除$\frac{\varepsilon}{2} n^2$条边就够了，从而$t \le \frac{\varepsilon}{2} n^2$。对$n \ge \frac{1}{\varepsilon}$，也有$\frac{n}{4} \le \frac{\varepsilon}{2} n^2$。所以当$n \ge n_0 = \max\left( \frac{1}{\delta}, \frac{1}{\varepsilon} \right)$时，$\lvert S \rvert \le \varepsilon n^2$。
:::

## 下界

界$o(n^2)$有多好？设$r_3(n)$为$\{1, \dots, n\}$中不含三项等差数列的最大子集的大小。所以$r_3(9) = 5$，例如集合$\{1, 2, 6, 8, 9\}$。如果把$\{1, \dots, a + b\}$切成前$a$个数和后$b$个数，我们看到
$$ r_3(a + b) \le r_3(a) + r_3(b) . $$ {#eq:rmvl-subadditive}

::: proposition prop:rmvl-lower (由等差数列所得的下界)
对所有$n \ge 3$，有$f(n; 6, 3) \ge \dfrac{n \, r_3(n)}{64}$。
:::

::: proof
设$m$是满足$3m \le n$的最大奇数。则$n < 3(m + 2)$，所以$n \le 3m + 5 \le 8m$。设$q = \frac{m+1}{2}$，并设$A \subseteq \{1, \dots, q\}$是一个有$r_3(q)$个元素的集合，其中没有三项等差数列。

集合$A$在模$m$下也没有等差数列。对$x, y, z \in A$，$x + y$和$2z$都在2和$m + 1$之间。它们的差小于$m$。所以同余式$x + y \equiv 2z \pmod m$给出等式$x + y = 2z$，进而$x = y = z$。由@prop:rmvl-construction，$3m \le n$个点上存在$m \, r_3(q)$个满足六点条件的三元组。由于$n \le 3m + 5 \le 8q$，不等式@eq:rmvl-subadditive给出$r_3(n) \le 8 \, r_3(q)$。所以三元组的个数至少为$\frac{n}{8} \cdot \frac{r_3(n)}{8}$。
:::

这两个结论合起来说明$\frac{n \, r_3(n)}{64} \le o(n^2)$，所以$r_3(n) = o(n)$。这是 K. F. Roth 在1953年证明的定理[@roth1953]。我们用图中的三角形证明了它。在@sec:rmvl-corners中，我们将由平面点集的一个定理再次得到它。

$r_3(n)$有多大？1946年，F. A. Behrend 构造了很大的不含等差数列的集合[@behrend1946]。存在常数$c > 0$，使得
$$ r_3(n) \ge n \, e^{-c \sqrt{\log n}} \quad \text{for all } n \ge 1 . $$ {#eq:rmvl-behrend}
我们只陈述而不证明，因为 D8 专门讲 Behrend 集合。函数$e^{c \sqrt{\log n}}$比每个幂$n^{\gamma}$（$\gamma > 0$）增长得都慢。所以对每个固定的$\gamma > 0$和所有足够大的$n$，有$f(n; 6, 3) \ge n^{2 - \gamma}$，而$f(n; 6, 3)$的真实阶不是$n$的幂。

::: example ex:rmvl-power ($\varepsilon$的任何幂都不够用于删除)
Behrend 集也表明，$\delta$在@thm:rmvl-triangle-removal中不能是$\varepsilon$的幂。假设$\delta = \varepsilon^C$对某个$C \ge 1$和所有小的$\varepsilon$成立。设$m$是一个大的奇数。由@prop:rmvl-lower的证明和@eq:rmvl-behrend，存在一个有$n = 3m$个顶点的图，其中有$t \ge n^{2 - \gamma}$个边不相交的三角形，且没有别的三角形。取$\gamma = \frac{1}{2C}$，$\varepsilon = \frac{1}{2} n^{-\gamma}$。这个图需要$t > \varepsilon n^2$次删除。但它至多有$n^2$个三角形，且
$$ \varepsilon^C n^3 = 2^{-C} \, n^{3 - 1/2} > n^2 $$
对大的$n$成立。因此定理会允许$\varepsilon n^2$次删除，矛盾。
:::

$f(n; 6, 3)$的最好已知上界来自移除引理中的最好上界，而且与下界相差很远。D. Conlon 和 J. Fox 的综述介绍了当前已知的结果[@conlonfox2013]。

::: pitfall pit:rmvl-six (六点，不是七点)
数字 6 和 3 很关键。如果只禁止“4 点中含 2 个三元组”，那么两个三元组至多有一个公共点，这样的三元组系统数量约为$\frac{n^2}{6}$（施泰纳三元组系统）。如果禁止“7 点中含 4 个三元组”，目前没人知道三元组的数量是否必须达到$o(n^2)$。@exr:rmvl-seven-four给出了一个下界。
:::

::: check chk:rmvl-ruzsa-szemeredi
1. 在证明@thm:rmvl-ruzsa-szemeredi时，为什么$G$至少需要$t$次删除？
2. 计算 $n = 9$ 的 @prop:rmvl-lower 下界，并与 $f(9; 6, 3) = 6$ 比较。
3. 证明$r_3(n) \le \frac{2n + 2}{3}$由$r_3(3) = 2$和@eq:rmvl-subadditive得出。
:::
