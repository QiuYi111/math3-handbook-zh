---
title: 分拆的生成函数
---

$n$的一个分拆，就是把$n$写成若干个正整数之和的方法，其中不计各项的次序（@def:integer-partition）。我们把它画成 Ferrers 图：每个部分占一行格子，最大的部分在最上面。D1 第 7 章把$p(n)$的生成函数写成无穷乘积；第 4 章则按部分个数把同一级数重新整理。本节把这些乘积统一用一种记号表示，然后把每个 Ferrers 图切成三块，得到一个恒等式。

## 各类分拆的乘积

我们沿用第 4 章的做法，用$q$作变量。欧拉乘积@eq:gf-euler-product写作
$$ \sum_{n \ge 0} p(n) \, q^n = \prod_{j \ge 1} \frac{1}{1 - q^j} . $$ {#eq:ptid-euler-product}
因子$1/(1 - q^j) = 1 + q^j + q^{2j} + \dots$决定有多少个部分等于$j$。$n$的分拆中没有大于$n$的部分，所以只有满足$j \le n$的因子会影响$q^n$的系数。这正是无穷乘积能作为形式幂级数来理解的原因，如 D1 第 7 章所述。

用同样的推理，对部分逐条提出的每个条件，都能得到相应的乘积。如果各部分必须属于正整数集合$S$，就只保留满足$j \in S$的因子。如果每个部分至多出现一次，$j$对应的因子是$1 + q^j$。如果每个部分出现少于$k$次，对应的因子是$1 + q^j + \dots + q^{(k-1)j}$。这些乘积都具有形式$\prod_j (1 - a q^j)^{\pm 1}$，给这类乘积一个简写记号可以节省篇幅。

::: definition def:ptid-q-pochhammer (q-上升阶乘符号)
设$a$是一个变量，或是关于$q$及其他变量的单项式。对整数$n \ge 0$，**q-Pochhammer 符号**是
$$ (a; q)_n = (1 - a)(1 - aq)(1 - aq^2) \cdots (1 - aq^{n-1}) , $$ {#eq:ptid-q-pochhammer}
其中$(a; q)_0 = 1$。当$q$的每个幂都只来自有限多个因子时，无穷乘积$(a; q)_\infty = \prod_{i \ge 0} (1 - a q^i)$有定义。我们记作$(q)_n = (q; q)_n = (1 - q)(1 - q^2) \cdots (1 - q^n)$。
:::

::: lean def:ptid-q-pochhammer
:::

记号$(q)_k$就是第 4 章中的记号，在那里它是@eq:qan-box-limit的分母。@def:qan-q-factorial的$q$-阶乘是$[n]_q! = (q)_n / (1 - q)^n$。无穷乘积$(a; q)_\infty$在$a = \pm q^j$且$j \ge 1$时有定义，在$a = x q^j$且$j \ge 1$、其中$x$为另一个变量时也有定义。当$a = 1$或$a = q^{-1}$时它没有定义，因为此时某个因子为 0，或者出现负幂。

有了这些记号，各类主要分拆的乘积就可以写得很短：
$$ \sum_{n \ge 0} p(n) \, q^n = \frac{1}{(q; q)_\infty} , \qquad \prod_{j \ge 1} (1 + q^j) = (-q; q)_\infty , \qquad \prod_{j \text{ odd}} \frac{1}{1 - q^j} = \frac{1}{(q; q^2)_\infty} . $$ {#eq:ptid-three-products}
第二个级数数的是各部分互不相同的分拆，第三个数的是各部分都是奇数的分拆。各部分都不超过$k$的分拆，其级数是$1/(q)_k$，依据是@eq:gf-partitions-at-most。

@thm:odd-equals-distinct的证明变成一行。每个因子$1 + q^j$都是$(1 - q^{2j})/(1 - q^j)$，所以
$$ (-q; q)_\infty = \frac{(q^2; q^2)_\infty}{(q; q)_\infty} = \frac{1}{(q; q^2)_\infty} , $$ {#eq:ptid-odd-distinct}
因为分子的因子$1 - q^{2j}$与分母中指数为偶数的因子相消。常数项为 1 的级数有逆元，所以这里的除法是允许的。

## 至多 k 个部分的分拆

一个至多有$k$个部分的划分与一个所有部分都不超过$k$的划分通过共轭相关。共轭是将Ferrers图沿对角线反射，因此会把行变为列（@def:conjugate-partition）。

::: proposition prop:ptid-at-most-k-parts (至多 k 个部分)
设 $k \ge 0$。对每个 $n$，将 $n$ 分成至多 $k$ 个部分的分拆数目，等于将 $n$ 的所有部分都不超过 $k$ 的分拆数目，且
$$ \sum_{\lambda \text{ has at most } k \text{ parts}} q^{|\lambda|} = \frac{1}{(q)_k} = \frac{1}{(1 - q)(1 - q^2) \cdots (1 - q^k)} . $$ {#eq:ptid-at-most-k-parts}
恰有$k$个部分的分拆，其级数是$q^k / (q)_k$。
:::

::: proof
共轭是$n$的分拆之间的双射，它把部分个数变成最大部分（@thm:conjugate-partition）。所以两种计数相等，这个级数就是@eq:gf-partitions-at-most中部分至多$k$个的级数。恰有$k$个部分的分拆，第一列有$k$个格子。去掉这一列，剩下的是$n - k$的一个至多有$k$个部分的分拆。这是一个双射，由此得到因子$q^k$。
:::

::: lean prop:ptid-at-most-k-parts
:::

第 4 章发现，同一个级数既是高斯二项式系数的极限（@cor:qan-box-limit），也是欧拉乘积中的系数（@thm:qan-euler-infinite）。恰有$k$个互不相同的部分的分拆，其级数为$q^{k(k+1)/2} / (q)_k$（@eq:qan-distinct-by-parts）：从各部分中减去阶梯形$k, k - 1, \dots, 1$。我们在@sec:ptid-triple-product和@sec:ptid-rogers-ramanujan中对其他阶梯形使用同样的操作。

## Durfee 方块

分拆的 Ferrers 图左上角首先是一个由格子组成的正方形。最大的这样的正方形把图切成三块，每一块都是一个更小的分拆。

::: definition def:ptid-durfee-square (杜菲正方形)
设$\lambda = (\lambda_1, \dots, \lambda_\ell)$是一个分拆。它的**Durfee 方块**是其 Ferrers 图左上角最大的由$d \times d$个格子组成的正方形。它的边长$d$是满足$\lambda_i \ge i$的最大$i$；对空分拆，$d = 0$。
:::

::: lean def:ptid-durfee-square
:::

边长为$i$的正方形恰好能放进图中，当且仅当前$i$行都至少有$i$个格子，即当$\lambda_i \ge i$时。如果$\lambda_i \ge i$，那么$\lambda_{i-1} \ge \lambda_i \ge i > i - 1$，所以满足$\lambda_i \ge i$的$i$构成一个区间$1, \dots, d$。$\lambda'$的 Durfee 方块是$\lambda$的 Durfee 方块的镜像，所以两者的边长相同。

@fig:ptid-durfee画出了 34 的分拆$8 + 7 + 6 + 5 + 3 + 2 + 2 + 1$的切分。它的 Durfee 方块边长为 4，因为$\lambda_4 = 5 \ge 4$且$\lambda_5 = 3 < 5$。方块右侧的格子组成分拆$4 + 3 + 2 + 1$，下方的格子组成$3 + 2 + 2 + 1$。

::: figure fig:ptid-durfee {fig=d2-ptid-durfee width=0.9}
34 的分拆$8 + 7 + 6 + 5 + 3 + 2 + 2 + 1$及其边长为 4 的 Durfee 方块（已着色）。方块右侧的格子组成$4 + 3 + 2 + 1$，至多有 4 个部分。下方的格子组成$3 + 2 + 2 + 1$，各部分不超过 4。大小分别为$16 + 10 + 8 = 34$。
:::

::: theorem thm:ptid-durfee (Durfee 方块恒等式) {lean="none: needs the Durfee decomposition with partitions in a box"}
作为$q$的形式幂级数，
$$ \sum_{d \ge 0} \frac{q^{d^2}}{(q)_d^2} = \frac{1}{(q; q)_\infty} . $$ {#eq:ptid-durfee}
:::

::: proof
设$\lambda$的 Durfee 方块边长为$d$。方块右侧的格子组成分拆$\alpha = (\lambda_1 - d, \dots, \lambda_d - d)$，去掉其中的零部分。它至多有$d$个部分。方块下方的格子组成$\beta = (\lambda_{d+1}, \lambda_{d+2}, \dots)$。它的各部分不超过$d$，因为若$\lambda_{d+1} \ge d + 1$，就会得到更大的正方形。所以$\lambda$给出三元组$(d, \alpha, \beta)$，满足$|\lambda| = d^2 + |\alpha| + |\beta|$。

反过来，设$d \ge 0$，设$\alpha$至多有$d$个部分，设$\beta$的各部分不超过$d$。对$i \le d$取$\lambda_i = d + \alpha_i$，当$\alpha$的部分更少时取$\alpha_i = 0$，再取$\lambda_{d+i} = \beta_i$。由$\lambda_d \ge d \ge \beta_1$，这是一个分拆。它的 Durfee 方块边长为$d$，因为$\lambda_d \ge d$且$\lambda_{d+1} = \beta_1 < d + 1$。这两个映射互逆。由@prop:ptid-at-most-k-parts，给定$d$的三元组对应的级数是$q^{d^2} \cdot \frac{1}{(q)_d} \cdot \frac{1}{(q)_d}$。对$d$求和，并利用@eq:ptid-euler-product。
:::

只有满足$d^2 \le n$的项会影响$q^n$的系数，所以对每个$n$，@eq:ptid-durfee的左边大约有$\sqrt{n}$项。当$n = 4$时，项$d = 1$是$q/(1 - q)^2 = q + 2q^2 + 3q^3 + 4q^4 + \dots$，而项$d = 2$从$q^4$开始。$q^4$的系数是$4 + 1 = 5 = p(4)$。四个分拆$4$、$3 + 1$、$2 + 1 + 1$、$1 + 1 + 1 + 1$的方块边长为 1，而$2 + 2$的方块边长为 2。

这个恒等式是本章还会用到的一种方法的例子。双射把每个对象切成若干块，每块的生成函数都已知，再对切分后的形状求和，就得到已知级数的新形式。@sec:ptid-triple-product用矩形代替正方形来切分，得到 Jacobi 三重积。

::: check chk:ptid-generating-functions
1. 求$6 + 4 + 3 + 3 + 1$的Durfee方块，以及它右侧和下方的两个划分。
2. 求$q^5$在@eq:ptid-durfee左边的系数，并与$p(5)$比较。
3. 兰兰写出将数分为模 3 余 1 的部分的划分的生成函数，使用一个$q$-Pochhammer 符号。
:::
