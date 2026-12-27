---
title: 对换与符号
---

除恒等置换外，最简单的置换是交换两个点的置换。每个置换都是这种交换的乘积，且有多种方式。交换的个数不是固定的，但A1已经发现它的奇偶性不变（@lem:sign-exchange）。本节不用行列式，再次证明符号是同态，并直接由循环类型读出符号。

## 对换生成

::: definition def:alt-transposition (对换)
**对换**是一个2-循环$(a\ b)$：它交换两个点$a \neq b$，并固定所有其他点。
:::

对换的逆是它自身。一个循环可写成对换的乘积，所有这些对换都以该循环的第一个点为起点：
$$ (a_1\ a_2\ \dots\ a_k) = (a_1\ a_k)(a_1\ a_{k-1}) \cdots (a_1\ a_3)(a_1\ a_2) . $$ {#eq:alt-cycle-transpositions}
为了验证这一点，从右到左追踪一个点。点$a_1$在第一个因子中变为$a_2$，后续因子固定$a_2$。点$a_i$带有$1 < i < k$，直到因子$(a_1\ a_i)$将其送到$a_1$，下一个因子$(a_1\ a_{i+1})$再将其送往$a_{i+1}$。点$a_k$在最后一个因子中变为$a_1$。例如，$(1\ 2\ 3) = (1\ 3)(1\ 2)$和$(1\ 5\ 9\ 4) = (1\ 4)(1\ 9)(1\ 5)$。

::: proposition prop:alt-transpositions-generate (对换生成)
设 $n \geq 2$。

1. $S_n$中的每一个排列都是对换的乘积。
2. $S_n$中的每个置换都是这$n - 1$个相邻对换$(1\ 2), (2\ 3), \dots, (n-1\ n)$的乘积。
:::

::: proof
1. 恒等置换是$(1\ 2)(1\ 2)$。其他每个置换都由@thm:alt-cycle-decomposition写成循环的乘积，而每个循环由@eq:alt-cycle-transpositions写成对换的乘积。
2. 由第 1 部分，只需把每个满足 $i < j$ 的对换 $(i\ j)$ 写成相邻对换的乘积。我们对 $j - i$ 用归纳法。对于 $j = i + 1$，无需处理。对于 $j > i + 1$，重标号法则 @eq:alt-relabel 给出
$$ (i\ j) = (i\ i{+}1)\,(i{+}1\ j)\,(i\ i{+}1) , $$
这是因为$(i\ i{+}1)$的逆是它自身，且它交换标签$i$和$i + 1$。中间因子的距离$j - i - 1$更小，所以由归纳假设，它是相邻对换的乘积。
:::

相邻对换的乘积就是@fig:alt-adjacent-swaps中的接线图。每个交叉交换相邻两个位置上的线。这就是A1中的弦图（@fig:permutation-sign），只是每次画一个交叉。

::: figure fig:alt-adjacent-swaps {fig=a3-alt-adjacent-swaps width=0.7}
三次相邻交换将列表$1\ 2\ 3\ 4$变成$3\ 1\ 4\ 2$：先在位置2和3交换，再在位置3和4交换，最后在位置1和2交换。列表$3\ 1\ 4\ 2$有三个逆序对：$3 > 1$、$3 > 2$和$4 > 2$。任何用交换来排序的方法都要用奇数次交换。
:::

## 符号是一个同态

A1定义了符号$\operatorname{sgn} \sigma = (-1)^{N(\sigma)}$，其中$N(\sigma)$是列表$\sigma(1), \dots, \sigma(n)$的逆序数（@def:permutation-sign）。第3章用行列式的乘积法则证明了$\operatorname{sgn}$是同态。下面只借助对换再证一次。

::: proposition prop:alt-sign-hom (积的符号)
对所有 $\sigma, \tau \in S_n$，
$$ \operatorname{sgn}(\sigma\tau) = \operatorname{sgn} \sigma \operatorname{sgn} \tau . $$
一个对换的符号是$-1$，$m$个对换的乘积的符号是$(-1)^m$。一个$k$-循环的符号是$(-1)^{k-1}$。
:::

::: proof
设$t = (i\ j)$，其中$i < j$。$\sigma t$的列表是$\sigma(t(1)), \dots, \sigma(t(n))$。它就是把$\sigma$的列表中位置$i$和$j$上的项互换所得的列表。因此，由@lem:sign-exchange可得$\operatorname{sgn}(\sigma t) = -\operatorname{sgn} \sigma$。取$\sigma = e$时，得到$\operatorname{sgn} t = -1$。

现在把$\tau = t_1 t_2 \cdots t_m$写成若干个对换的乘积（@prop:alt-transpositions-generate）。把第一步连续应用$m$次，得到$\operatorname{sgn}(\sigma t_1 \cdots t_m) = (-1)^m \operatorname{sgn} \sigma$。取$\sigma = e$，上式即为$\operatorname{sgn} \tau = (-1)^m$，因此$\operatorname{sgn}(\sigma\tau) = \operatorname{sgn} \sigma \operatorname{sgn} \tau$。由@eq:alt-cycle-transpositions，一个$k$循环是$k - 1$个对换的乘积，所以它的符号是$(-1)^{k-1}$。
:::

所以一个排列不可能既是偶数个对换的乘积，又是奇数个对换的乘积。现在可以从循环类型读出排列的符号：偶数长度的循环是奇排列，奇数长度的循环是偶排列。@fig:alt-cycle-arrows的置换，其类型为$4 + 3 + 2$，符号为$(-1)^3 (-1)^2 (-1)^1 = 1$。一般地，若$\sigma \in S_n$有$c$个循环（包括不动点），则$\operatorname{sgn} \sigma = (-1)^{n - c}$，因为长度为$k$的循环对指数的贡献是$k - 1$。

## 交错群

::: definition def:alt-alternating-group (交错群)
若排列$\sigma$满足$\operatorname{sgn} \sigma = 1$，就称它为**偶排列**；若满足$\operatorname{sgn} \sigma = -1$，就称它为**奇排列**。$S_n$中的偶排列构成**交错群**。
$$ A_n = \ker(\operatorname{sgn} : S_n \to \{1, -1\}) . $$
:::

作为核，$A_n$是$S_n$的正规子群。对于$n \geq 2$，符号映射是满射，因为$\operatorname{sgn}(1\ 2) = -1$。所以由同态基本定理（@thm:hom-first-isomorphism），$S_n / A_n$的阶为2，并且$|A_n| = n!/2$。奇排列构成另一个陪集，即$(1\ 2) A_n$。

几个小的情形是：$A_2 = \{e\}$，以及$A_3 = \{e, (1\ 2\ 3), (1\ 3\ 2)\}$（一个阶为3的循环群）。群$A_4$有12个元素：单位元、三个“两个不相交对换的乘积”，以及八个3循环。在$S_5$中，偶排列所在的类是@fig:alt-classes-s5中四个涂了阴影的方框，它们的类型分别为$1+1+1+1+1$、$2+2+1$、$3+1+1$和$5$，并且$1 + 15 + 20 + 24 = 60$。

在映射$\sigma \mapsto M_\sigma$到置换矩阵下，$\operatorname{sgn} \sigma = \det M_\sigma$成立。因此，$A_n$就是矩阵属于$\mathrm{SL}_n$的那些置换的集合。让立方体的旋转群按@sec:act-orbit-stabilizer作用于四条对角线。使对角线产生偶置换的旋转是：恒等变换、8个绕顶点轴的三分之一圈旋转，以及3个绕面轴的半圈旋转。

::: check chk:alt-sign
1. 求$(1\ 2\ 3\ 4)$、$(1\ 2)(3\ 4\ 5)$和$(1\ 2\ 3)(4\ 5\ 6\ 7\ 8)$的符号。
2. 把$(1\ 4)$写成若干个相邻对换的乘积。
3. 由兰兰作出的置换$\{1, \dots, 8\}$，其底行是$2\ 1\ 4\ 3\ 6\ 5\ 8\ 7$，它是偶排列还是奇排列？
:::
