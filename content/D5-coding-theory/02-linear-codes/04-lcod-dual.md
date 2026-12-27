---
title: 对偶码
---

校验矩阵的各行也是$\mathbb{F}_q^n$中的向量，所以它们张成一个线性码。

## 校验码

对$x, y \in \mathbb{F}_q^n$，设$x \cdot y = x_1 y_1 + \dots + x_n y_n \in \mathbb{F}_q$为点积。它是对称双线性型，并且是非退化的（@def:form-nondegenerate）：如果对所有的$y$都有$x \cdot y = 0$，那么对每个$i$都有$x_i = x \cdot e_i = 0$，其中$e_i$是只在第$i$位为1的向量。

::: definition def:lcod-dual (对偶码)
线性码$C \subseteq \mathbb{F}_q^n$的**对偶码**是集合$C^{\perp}$，它由所有满足以下条件的$x \in \mathbb{F}_q^n$组成：对每个$c \in C$，都有$x \cdot c = 0$。
:::

::: lean def:lcod-dual
:::

它是子空间，因为$x \cdot c$在$x$上是线性的。由$c$上的线性性可知，只需检验生成矩阵的行$g_1, \dots, g_k$。所以$C^{\perp}$是$G$的零空间：$C$的生成矩阵是一组对$C^{\perp}$的奇偶校验。

::: theorem thm:lcod-dual-dimension (对偶码的维数)
设$C$是$[n, k]_q$码。则$\dim C^{\perp} = n - k$。当$1 \le k < n$时，$C$的生成矩阵是$C^{\perp}$的校验矩阵，$C$的校验矩阵是$C^{\perp}$的生成矩阵。
:::

::: proof
把$x \in \mathbb{F}_q^n$对应到函数$\varphi_x$，其中$\varphi_x(y) = x \cdot y$。这是从$\mathbb{F}_q^n$到其对偶空间的线性映射。因为点积非退化，它是单射；两个空间的维数都是$n$，所以它是同构。向量$x$属于$C^{\perp}$，当且仅当$\varphi_x$在$C$上恒为零，也就是说$\varphi_x$属于零化子$C^0$。所以由@thm:dual-annihilator-dimension得$\dim C^{\perp} = \dim C^0 = n - k$。

设$G$是$C$的生成矩阵。它的秩为$k = n - (n - k)$，零空间是$C^{\perp}$，所以它是$C^{\perp}$的校验矩阵。设$H$是$C$的校验矩阵。它的每一行都与所有码字正交，所以都在$C^{\perp}$中。这$n - k$行线性无关，且$\dim C^{\perp} = n - k$。因此它们构成一组基。
:::

::: lean thm:lcod-dual-dimension
:::

::: proposition prop:lcod-double-dual (对偶的对偶)
设$C$为一个线性码，则$(C^{\perp})^{\perp} = C$。
:::

::: proof
由$C^{\perp}$的定义，每个$c \in C$都与$C^{\perp}$中的所有向量正交。所以$C \subseteq (C^{\perp})^{\perp}$。两次应用@thm:lcod-dual-dimension，右边空间的维数为$n - (n - k) = k = \dim C$。所以两个空间相等。
:::

::: lean prop:lcod-double-dual
:::

::: example ex:lcod-dual-pairs (对偶码对)
1. 向量$11 \dots 1$生成长度为$n$的重复码。所以其对偶码由$x_1 + \dots + x_n = 0$给出。当$q = 2$时，它就是偶权码（@exr:lcod-repetition-dual）。
2. 汉明码的对偶是由@eq:hamming-matrix的各行生成的$[7, 3]$码，向量是$1010101$、$0110011$和$0001111$。它的7个非零向量的权重都是4，所以它是$[7, 3, 4]$码。
:::

::: example ex:lcod-gl3 (汉明码的168个自同构)
设$C$是校验矩阵为$H$的汉明码（见@eq:hamming-matrix），设$B$是$\mathbb{F}_2$上的可逆$3 \times 3$矩阵。映射$v \mapsto Bv$置换$\mathbb{F}_2^3$的七个非零向量，而这些向量正是$H$的各列。所以$BH$就是$H$的各列经过置换。但$BH$和$H$的零空间相同。所以这个位置置换把$C$映到自身。不同的$B$给出不同的置换，因为$H$的各列张成$\mathbb{F}_2^3$。

每个自同构都这样产生。它把$H$变成$C$的另一个校验矩阵$H'$。由@thm:lcod-dual-dimension，$H$和$H'$的各行都是$C^{\perp}$的基，所以对某个可逆的$B$有$H' = BH$。因此$\operatorname{Aut}(C)$的元素个数等于一般线性群$\mathrm{GL}_3(\mathbb{F}_2)$，由@thm:qan-gl-order知它为$7 \cdot 6 \cdot 4 = 168$。
:::

## 码可以与它的对偶码相交

在$\mathbb{R}^n$中，一个子空间$W$与其正交补空间仅在$0$处相交，因为$x \cdot x = 0$迫使$x = 0$。在有限域上，这一性质不成立。在$\mathbb{F}_2^2$中，我们有$11 \cdot 11 = 1 + 1 = 0$。长度为2的偶权码是$C = \{00, 11\}$，且$C^{\perp} = \{00, 11\} = C$。这是最小的情形。

::: definition def:lcod-self-dual (自正交码与自对偶码)
一个线性码$C$满足$C \subseteq C^{\perp}$时，称为**自正交码**，也就是说，对所有$c, c' \in C$都有$c \cdot c' = 0$。满足$C = C^{\perp}$时，称为**自对偶码**。
:::

::: lean def:lcod-self-dual
:::

由@thm:lcod-dual-dimension可知，自正交的$[n, k]_q$码满足$k \le n - k$，所以$k \le n/2$。它自对偶当且仅当$k = n/2$。它自正交当且仅当$G G^{\mathsf T} = 0$，因为矩阵中的每一项都是行与行对应分量的乘积之和。

::: example ex:lcod-extended (长度为8的自对偶码)
设码$C$的行分别为$10000111$、$01001011$、$00101101$和$00011110$（@fig:lcod-dual）。每行的权都是4，所以它与自身的乘积在$\mathbb{F}_2$中为$4 = 0$。任意两个不同的行在两个位置上都同时有1，所以它们的乘积为$2 = 0$。因此$G G^{\mathsf T} = 0$，$k = 4 = n/2$，而且$C$是自对偶的。由下文@prop:lcod-even-weights可知，它的所有权都是4的倍数。码字$11111111$是四个行的和，其余14个非零码字的权都为4。所以$C$是一个$[8, 4, 4]$码，即扩展汉明码。对这些位置作置换，就能把它变成@exr:chan-weight-parity中的码。
:::

::: figure fig:lcod-dual {fig=d5-lcod-dual width=1}
$[8, 4, 4]$码的生成矩阵$G$、其转置以及它们在$\mathbb{F}_2$上的乘积。所有16个条目都为零，维度为$4 = 8/2$，因此该码与其对偶码相同。
:::

四元码也是自对偶的。其各行的乘积$(1, 0, 1, 1)$和$(0, 1, 1, 2)$分别为$3$、$6$和$3$，这些结果对3取模为0。

## 自正交码的权

对于二元词，令$x \wedge y$为这样的词：在$x$和$y$同时为1的位置上取1，其余位置取0。则
$$ \operatorname{wt}(x + y) = \operatorname{wt}(x) + \operatorname{wt}(y) - 2 \operatorname{wt}(x \wedge y) , $$ {#eq:lcod-weight-sum}
由@exr:chan-weight-parity可得上述等式。另外，$x \cdot y$模2等于$\operatorname{wt}(x \wedge y)$。

::: proposition prop:lcod-even-weights (二元自正交码的权)
设$C$是一个二元自正交码。

1. 每个码字的权都是偶数。
2. 如果$C$有一个生成矩阵，其每一行的权都能被4整除，那么每个码字的权都能被4整除。
:::

::: proof
第1部分中，对于二元词，有$c \cdot c = \operatorname{wt}(c)$模2，因为$c_i^2 = c_i$。该码是自正交的，所以$c \cdot c = 0$，因此权是偶数。

第2部分中，每个码字都是$G$的若干行之和。我们对和中行的个数作归纳。空和的权为0。设$x$是若干行之和，且$\operatorname{wt}(x)$能被4整除，再设$g$是另一行。则$x \cdot g = 0$，所以$\operatorname{wt}(x \wedge g)$是偶数，并且$2 \operatorname{wt}(x \wedge g)$能被4整除。由@eq:lcod-weight-sum可知，$\operatorname{wt}(x + g)$也能被4整除。
:::

::: lean prop:lcod-even-weights
:::

所有码字的权都能被4整除的二元码称为双偶码。由@eq:lcod-weight-sum可知，这样的码总是自正交的。反过来不成立，$\{00, 11\}$就是反例。

::: pitfall pit:lcod-weight-four (仅有权为4的生成元还不够)
词$11110000$和$10001110$的权都是4，但它们有一个共同为1的位置，它们的和$01111110$的权为6。第2部分还需要用到行与行的乘积。
:::

::: check chk:lcod-dual
1. 求码$\{0000, 1100, 0011, 1111\}$的对偶码。
2. 一个$[9, 5]$码可以是自正交的吗？一个$[9, 4]$码可以是自对偶的吗？
3. 设由$111100$和$001111$生成的码为$C$。它是否是自正交的？哪些权重会出现？
:::
