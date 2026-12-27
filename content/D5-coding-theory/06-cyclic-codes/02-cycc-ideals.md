---
title: 循环码是理想
---

::: theorem thm:cycc-ideals (循环码是理想。)
子集$C$是$R_n$的一个循环码，当且仅当它是$R_n$的理想。
:::

::: proof
设 $C$ 为循环码，且 $c \in C$。由 @eq:cycc-shift，有 $xc \in C$，所以对所有 $i \ge 0$ 都有 $x^i c \in C$。因为 $C$ 是线性的，它对所有 $a_i \in \mathbb{F}_q$ 都包含 $\sum_i a_i x^i c$。所以对每个 $a \in R_n$ 都有 $ac \in C$。作为子空间，$C$ 非空，且对差封闭。由 @prop:rng-ideal-test，它是一个理想。

反之，一个理想在求和及乘以 $\mathbb{F}_q$ 中的常数下是封闭的，因此它是一个子空间。它在乘以 $x$（即平移）下也是封闭的。
:::

::: lean thm:cycc-ideals
:::

## 每个编码对应一个多项式

环 $\mathbb{F}_q[x]$是主理想整环（@thm:ufd-euclidean-pid）。其商环 $R_n$一般不是整环。

::: proposition prop:cycc-principal (理想与除数)
对 $R_n$ 的每个理想 $C$，在 $\mathbb{F}_q[x]$ 中恰好有一个首一多项式 $g$，它整除 $x^n - 1$，使得 $C$ 是由 $g$ 生成的理想。即使 $\gcd(n, q) > 1$，这也成立。
:::

::: proof
设 $J$ 是那些类属于 $C$ 的 $f \in \mathbb{F}_q[x]$ 的集合。由 @thm:rquo-correspondence，映射 $C \mapsto J$ 是从 $R_n$ 的理想，到包含 $x^n - 1$ 的 $\mathbb{F}_q[x]$ 的理想的——双射。每个这样的 $J$ 都由一个多项式 $g \ne 0$ 生成，我们可以取它为首一多项式，且 $g$ 整除 $x^n - 1$。生成 $J$ 的两个首一多项式互相整除，所以它们相等。反过来，$x^n - 1$ 的每个首一因子 $g$ 都给出理想 $(g)$，它包含 $x^n - 1$。
:::

::: lean prop:cycc-principal
:::

::: definition def:cycc-generator (生成多项式)
长度为 $n$ 的循环码 $C$ 的**生成多项式**，是 $x^n - 1$ 的首一因子 $g$，它作为 $R_n$ 中的理想生成 $C$。
:::

::: lean def:cycc-generator
:::

其他元素生成相同的主理想，如同$xg$一样，因为$x$是单位。只有$g$是首一多项式且整除$x^n - 1$。

::: theorem thm:cycc-generator (码字是生成多项式的倍数。)
设$C$为长度为$n$的循环码，其生成多项式为$g = g_0 + \dots + g_r x^r$，次数为$r$。

1. 一个字$c$属于$C$，当且仅当在$\mathbb{F}_q[x]$中$g$整除$c(x)$。
2. 每个码字都可以写成$m(x) g(x)$，其中$m$是满足其为 0 或次数小于$n - r$的唯一多项式。因此$\dim C = n - r$。若$r < n$，则一个字$g, xg, \dots, x^{n-r-1} g$分别是生成矩阵的行。
3. 若$C \ne \{0\}$，则$g$是所有非零码字中次数最低的首一多项式，而且是唯一的。
:::

::: proof
1. 设$J$如上一证明所述。字$c$属于$C$，当且仅当$c(x) \in J = (g)$。
2. 由第 1 部分，在$\mathbb{F}_q[x]$中$c(x) = m(x) g(x)$，且$m$是唯一的。对$c \ne 0$，有$\deg m = \deg c - r < n - r$。反之，每个这样的$m$都给出一个次数小于$n$的多项式。$m$中有$n - r$个自由系数。
3. 若$C \ne \{0\}$，则$r < n$且$g$是码字。由第1部分可知，非零码字的次数至少为$r$。若其次数为$r$且为首一多项式，则它是$g$。
:::

::: lean thm:cycc-generator
:::

整个空间有$g = 1$。零码有$g = x^n - 1$，它在$R_n$中等于 0，而第 3 部分没有把它算进去。

对于@ex:cycc-seven中的码，$g = 1 + x + x^3$。这是一个码字，因为$1 + \alpha + \alpha^3 = 0$，而且其次数符合$\dim C = 4$。生成矩阵是
$$ G = \begin{bmatrix} 1 & 1 & 0 & 1 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 1 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 & 1 & 0 & 1 \end{bmatrix} . $$

## 校验多项式与对偶码

::: definition def:cycc-check (校验多项式)
设$C$为长度为$n$的循环码，其生成多项式为$g$。$C$的**校验多项式**为$h = (x^n - 1)/g$。
:::

::: lean def:cycc-check
:::

它是首一的，次数为$n - \deg g = \dim C$。字$c$属于$C$，当且仅当在$R_n$中$c(x) h(x) = 0$。这是因为在$\mathbb{F}_q[x]$中$gh$整除$ch$，从而$g$整除$c$。

::: theorem thm:cycc-dual (循环码的对偶码) {lean="none: needs the reversed check polynomial and the products of its shifts with all codewords; the proof is long"}
设$C$为长度为$n$、维数为$k$的循环码，其校验多项式为$h = h_0 + h_1 x + \dots + h_k x^k$。定义
$$ h^*(x) = x^k h(1/x) = h_k + h_{k-1} x + \dots + h_0 x^k . $$
那么$h_0 \ne 0$，对偶码$C^{\perp}$是循环码，其生成多项式为$h_0^{-1} h^*(x)$。对于$k < n$，字$h^*, x h^*, \dots, x^{n-k-1} h^*$是$C$的校验矩阵的行。
:::

::: proof
$gh = x^n - 1$的常数项给出$g_0 h_0 = -1$，所以$h_0 \ne 0$。设$c = mg$为一个码字，满足$m = 0$或$\deg m < k$。则$c(x) h(x) = m(x) (x^n - 1) = x^n m(x) - m(x)$。因此，$x^j$在$c(x) h(x)$中的系数对$k \le j \le n - 1$为0，即
$$ h_k c_{j-k} + h_{k-1} c_{j-k+1} + \dots + h_0 c_j = 0 . $$ {#eq:cycc-check-row}
这是$c$与字$x^{j-k} h^*$的点积，该字在位置$j - k, \dots, j$处为$h_k, \dots, h_0$。因此，对于$0 \le i < n - k$，$n - k$个字$x^i h^*$都属于$C^{\perp}$。它们线性无关，因为$h_k = 1$，并且每个字都比前一个字晚一个位置开始。由于$\dim C^{\perp} = n - k$（@thm:lcod-dual-dimension），它们构成$C^{\perp}$的一组基。

因此$C^{\perp}$由形如$m h^*$的字组成，其中$m = 0$或$\deg m < n - k$。把$gh = x^n - 1$的系数倒序排列得到$g^* h^* = 1 - x^n$，其中$g^* = x^{n-k} g(1/x)$。所以$h_0^{-1} h^*$是$x^n - 1$的首一因式。由@thm:cycc-generator，以它为生成多项式的循环码含有相同的字。
:::

::: example ex:cycc-dual-seven (长度为7的码的对偶码)
对于$g = 1 + x + x^3$，有$h = (x + 1)(x^3 + x^2 + 1) = 1 + x + x^2 + x^4$。对偶码的生成多项式是$h^* = 1 + x^2 + x^3 + x^4$。字$1011100$、$0101110$和$0010111$构成校验矩阵。对偶码就是第 3 章中的$[7, 3, 4]$单形码，只是按循环顺序排列。注意有反转：$h$本身不与$xg$正交。
:::

## 同一长度的所有循环码

::: proposition prop:cycc-count (循环码的个数) {lean="none: rests on thm:ffc-xn-factor"}
设$\gcd(n, q) = 1$，设$s$为$q$模$n$的循环陪集个数。则$\mathbb{F}_q$上长度为$n$的循环码共有$2^s$个。
:::

::: proof
由@prop:cycc-principal，我们数的是$x^n - 1$的首一因式。由@thm:ffc-xn-factor，这个多项式是$s$个互异的首一不可约多项式的乘积。由于分解唯一，每个因式都是其中若干个的乘积。
:::

若$\gcd(n, q) > 1$，因式会重复出现，这时@exr:ffc-repeated-roots给出因式的个数。

::: algorithm alg:cycc-codes (同一长度的所有循环码)
1. 输入：$q$和$n$满足$\gcd(n, q) = 1$，以及$\mathbb{F}_q$的扩域中阶为$n$的$\alpha$
2. 以二元组$(\emptyset, 1)$开始列表
3. 对$q$模$n$的每个循环陪集$K$：
4. | $M \leftarrow$$\alpha^s$在$\mathbb{F}_q$上的极小多项式，其中某个$s \in K$
5. | 对当前列表中的每一对$(T, g)$：追加$(T \cup K, g M)$
6. 返回列表
:::

集合$T$的名字在第 6.4 节才给出。对于$q = 2$和$n = 7$，有三个因式（@ex:ffc-xn），所以有八个码，如@fig:cycc-ideals所示。

| $g$ | 码 | 对偶码的$g$ |
| --- | --- | --- |
| $1$ | 全空间，$[7, 7, 1]$ | $x^7 - 1$ |
| $1 + x$ | 偶数权重，$[7, 6, 2]$ | $1 + x + \dots + x^6$ |
| $1 + x + x^3$ | 汉明码，$[7, 4, 3]$ | $1 + x^2 + x^3 + x^4$ |
| $1 + x^2 + x^3$ | 汉明码，$[7, 4, 3]$ | $1 + x + x^2 + x^4$ |
| $1 + x^2 + x^3 + x^4$ | 单形码，$[7, 3, 4]$ | $1 + x + x^3$ |
| $1 + x + x^2 + x^4$ | 单形码，$[7, 3, 4]$ | $1 + x^2 + x^3$ |
| $1 + x + \dots + x^6$ | 重复码，$[7, 1, 7]$ | $1 + x$ |
| $x^7 - 1$ | 零码 | $1$ |

::: figure fig:cycc-ideals {fig=d5-cycc-ideals width=0.9}
长度为 7 的八个二元循环码，每个码都附有其生成多项式和维数。一条线从一个码连到一个包含它的更大的码。
:::

由@thm:cycc-generator，$g_1$的码包含$g_2$的码，当且仅当$g_1$整除$g_2$。

::: check chk:cycc-ideals
1. 求长度为$n$、在$\mathbb{F}_q$上的重复码的$g$和$h$。
2. 一个长度为15的二元循环码，其生成多项式次数为11。它有多少个码字？
3. 字$x + x^5 + x^6$属于长度为 7 的二元循环码$C$。证明$C$包含表中两个汉明码之一。是哪一个？
:::
