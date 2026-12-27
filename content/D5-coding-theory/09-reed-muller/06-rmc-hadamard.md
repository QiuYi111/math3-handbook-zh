---
title: 哈达玛码与快速变换
---

一阶码也可用仅含1和$-1$的矩阵来描述，从而得到一个快速解码器。

## 各行两两正交的矩阵

阶为$N$的哈达玛矩阵是$N \times N$矩阵$H$，其元素为1和$-1$，且满足$H H^{\mathsf T} = N I$。因此任意两行都正交：它们在一半位置上相同。

西尔维斯特构造使阶数加倍。令$H_0 = (1)$，并放入
$$ H_{m+1} = \begin{pmatrix} H_m & H_m \\ H_m & -H_m \end{pmatrix} . $$ {#eq:rmc-sylvester}
用$\mathbb{F}_2^m$中的点按我们的顺序给$H_m$的行和列编号。那么第$a$行、第$x$列的元素是
$$ (-1)^{a \cdot x} , \qquad a \cdot x = a_1 x_1 + \dots + a_m x_m \in \mathbb{F}_2 . $$ {#eq:rmc-character}
确实，符号只在最后一块改变，那里$a_{m+1} = x_{m+1} = 1$。两行$a \ne a'$在满足$(a - a') \cdot x = 0$的点上相同。这样的点占所有点的一半，所以$H_m$是阶为$2^m$的哈达玛矩阵（@fig:rmc-hadamard）。

::: figure fig:rmc-hadamard {fig=d5-rmc-hadamard width=0.6}
阶为16的西尔维斯特矩阵$H_4$。深色格子表示$-1$。两条长线把@eq:rmc-sylvester分成四个块，最后一块是其他几块的相反数。
:::

其他阶也会出现。如果$N \ge 3$，那么$N$是4的倍数。为此，取三行$h, h', h''$。由正交性，$(h_j + h'_j)(h_j + h''_j)$对$j$求和得到$\sum_j h_j^2 = N$，而每一项是0或4。对于满足$p \equiv 3 \pmod 4$的素数$p$，佩利利用模$p$的平方构造了阶为$p + 1$的哈达玛矩阵 [@paley1933]。第一个不是2的幂的阶是12，来自$p = 11$。

把1写成0，把$-1$写成1。那么$H$和$-H$的各行变成$2N$个长度为$N$的二进制词。两个不同的词距离为$N/2$或$N$。取$N = 2d$，就得到$4d$个长度为$2d$、距离为$d$的词，而@prop:cbd-plotkin-2d说明不可能更多。所以只要存在阶为$2d$的哈达玛矩阵，就有$A_2(2d, d) = 4d$。当$N \ge 4$时，数$d$是偶数。这正是@ex:cbd-plotkin-equality所断言的等号情形。

## 哈达玛码

::: definition def:rmc-hadamard-code (哈达玛码)
设$m \ge 1$。维数为$m$的**哈达玛码**，是由所有$a \in \mathbb{F}_2^m$对应的词$(a \cdot x)_{x \in \mathbb{F}_2^m}$构成的二进制码。
:::

::: lean def:rmc-hadamard-code
:::

它的词是$H_m$的各行写成0和1。它是$[2^m, m, 2^{m-1}]$码，所有非零词的重量都是$2^{m-1}$。坐标为$x = 0$处的字母总是0。去掉这个字母，它就是第3章中$m \ge 2$的单纯码，它在@thm:cbd-plotkin中达到等号。有些书把$\operatorname{RM}(1, m)$称为哈达玛码，它也包括各词的补。

::: proposition prop:rmc-first-order-weights (一阶权重)
设$m \ge 1$。码$\operatorname{RM}(1, m)$由形如$a \cdot x + b$且满足$a \in \mathbb{F}_2^m$和$b \in \mathbb{F}_2$的词构成。它有一个重量为0的词，一个重量为$2^m$的词，以及$2^{m+1} - 2$个重量为$2^{m-1}$的词。
:::

::: proof
次数不超过1的约化多项式是$a_1 x_1 + \dots + a_m x_m + b$。当$a = 0$时，词是常数，重量为0或$2^m$。设$a_i = 1$。这些点两两配成$x, x + e_i$，每对中两个值不同。所以重量是$2^{m-1}$。
:::

::: lean prop:rmc-first-order-weights
:::

当$m = 5$时，这些数是1、62和1。词是$H_m$和$-H_m$的各行，所以它们的个数对这种长度和距离是可能的最大值。

## 变换

设$y$为收到的词。为了找出$\operatorname{RM}(1, m)$中离它最近的词，我们同时计算它与所有词$a \cdot x$相同的位数。

::: definition def:rmc-wht (瓦尔什-哈达玛变换)
设$F \colon \mathbb{F}_2^m \to \mathbb{R}$。$F$的[沃尔什–哈达玛变换]{.idx}是函数$\widehat{F} \colon \mathbb{F}_2^m \to \mathbb{R}$，其中
$$ \widehat{F}(a) = \sum_{x \in \mathbb{F}_2^m} F(x) (-1)^{a \cdot x} . $$ {#eq:rmc-wht}
:::

::: lean def:rmc-wht
:::

如果我们将$F$写成$2^m$个数的列，则$\widehat{F} = H_m F$。矩阵$H_m$是对称的，因此$H_m^2 = 2^m I$。所以$\widehat{F}$的变换是$2^m F$，平方和增长了$2^m$倍：
$$ \sum_{a} \widehat{F}(a)^2 = F^{\mathsf T} H_m^{\mathsf T} H_m F = 2^m \sum_x F(x)^2 . $$ {#eq:rmc-parseval}

::: proposition prop:rmc-nearest-affine (最接近的词)
设$y$是长度为$2^m$的二进制词，并设$F(x) = (-1)^{y(x)}$。从$y$到$a \cdot x + b$的这个词的距离是
$$ \tfrac{1}{2} \bigl( 2^m - (-1)^b \, \widehat{F}(a) \bigr) . $$ {#eq:rmc-nearest}
所以，只要$|\widehat{F}(a)|$最大，对应的词就是$\operatorname{RM}(1, m)$中离得最近的词：当$\widehat{F}(a) > 0$时取$b = 0$，当$\widehat{F}(a) < 0$时取$b = 1$。
:::

::: proof
数$(-1)^b \widehat{F}(a)$是$(-1)^{y(x) + a \cdot x + b}$对$x$求和所得。两个词相同的位置贡献1，不同的位置贡献$-1$。如果它们在$D$个位置上不同，和就是$2^m - 2D$。再解出$D$。所以要使距离最小，就要使$(-1)^b \widehat{F}(a)$最大。由@eq:rmc-parseval，$\widehat{F}(a)$不全为0，所以这个最大值满足$\max |\widehat{F}(a)| > 0$。
:::

::: lean prop:rmc-nearest-affine
:::

如果$|\widehat{F}(a)|$的最大值在多个$a$处取得，就有多个最近的词，解码器必须从中选一个。

## 快速变换

直接计算@eq:rmc-wht需要对每个$a$进行$2^m - 1$次加法或减法，共$2^m (2^m - 1)$次。通过@eq:rmc-sylvester，我们可以先处理$F$的两部分，再用一层操作将它们合并。

::: algorithm alg:rmc-fht (快速瓦尔什-哈达玛变换)
1. 输入：由$2^m$个数构成的列表$F$
2. 对于$i = 1, \dots, m$：
3. | 对每个点 $x$ 且 $x_i = 0$：$(F(x), F(x + e_i)) \leftarrow (F(x) + F(x + e_i), \; F(x) - F(x + e_i))$
4. 输出：$F$
:::

```go file=examples/D5/reedmuller/reedmuller.go region=fht
for h := 1; h < len(F); h *= 2 {
    for x := range F {
        if x&h == 0 {
            F[x], F[x+h] = F[x]+F[x+h], F[x]-F[x+h]
            count += 2
        }
    }
}
```

::: theorem thm:rmc-fht (快速变换) {lean="none: needs an invariant of the rounds of the fast transform and a count of its operations; the proof is long"}
对于由$2^m$个数构成的列表$F$，@alg:rmc-fht返回$\widehat{F}$。它使用$m 2^m$次加法和减法。
:::

::: proof
对$i$归纳可知，在处理完$x_i$的那一趟之后，位置$(a_1, \dots, a_i, x_{i+1}, \dots, x_m)$处的元素是
$$ \sum_{x_1, \dots, x_i \in \mathbb{F}_2} F(x_1, \dots, x_m) (-1)^{a_1 x_1 + \dots + a_i x_i} . $$
第一趟之前，这是$F$。在处理$x_i$的那一趟中，一对元素的两个值分别满足$x_i = 0$和$x_i = 1$，其余位置相同。对于$a_i = 0$，新值是两者之和；对于$a_i = 1$，新值是两者之差。这是对$x_i$求和，并带有符号$(-1)^{a_i x_i}$。当$i = m$时，位置$a$处的元素是$\widehat{F}(a)$。

每趟有 $2^{m-1}$ 对，包含一次加法和一次减法。$m$ 趟需要 $m 2^m$ 次运算。
:::

@fig:rmc-butterfly展示了$m = 3$时的三趟变换。快速傅里叶变换也是用同样的方式构造的。

::: figure fig:rmc-butterfly {fig=d5-rmc-butterfly width=0.95}
$m = 3$时的快速变换。每一层都把成对的元素组合起来。带负号的路径用虚线进入。输入是词$y = 00011110$的列表$(-1)^{y(x)}$。
:::

::: example ex:rmc-decode ($\operatorname{RM}(1, 5)$中的七处错误)
发送$1 + x_1 + x_3$的信息，使编号为$1, 6, 11, 14, 19, 24, 30$的点上的字母出错。接收到的信息变换需要$5 \cdot 32 = 160$次操作，而直接求和需要$32 \cdot 31 = 992$次操作。结果在@fig:rmc-decode中。$a = (1, 0, 1, 0, 0)$处的值为$-18$，其余值介于$-10$和10之间。因此$b = 1$，距离为$(32 - 18)/2 = 7$。解码器返回$x_1 + x_3 + 1$。

最多7个错误始终在发送$a$处留下至少$32 - 14 = 18$的数值，在其他所有位置的数值至多为14。
:::

::: figure fig:rmc-decode {fig=d5-rmc-decode width=1}
@ex:rmc-decode在32个点$a$处接收词的变换，编号如@eq:rmc-order所示。编号为5处的值是$-18$。阴影区域为$-14$到14的范围，对于7个错误，所有其他值必须位于此范围内。
:::

地面站以硬件方式完成了这些步骤。用于快速变换的机器被称为“绿机”，以它的设计者@massey1992命名。真正的接收器并不会先决定每一位。它使用测得的信号值作为列表$F$。

## 两个字母中取一位

要找出一个哈达玛码字的消息位$a_i$，只需两个字母。
$$ a \cdot x + a \cdot (x + e_i) = a_i \quad \text{for every } x . $$ {#eq:rmc-two-letters}

::: proposition prop:rmc-local (双字母局部解码)
设$m \ge 1$，$a \in \mathbb{F}_2^m$和$0 \le \delta \le 1$。设$y$与词$(a \cdot x)_x$在至多$\delta 2^m$个位置上不同。以均匀方式选择$x \in \mathbb{F}_2^m$。则$y(x) + y(x + e_i) = a_i$以至少$1 - 2 \delta$的概率成立。
:::

::: proof
点$x$是均匀的，因此$y(x)$错误的概率至多为$\delta$。点$x + e_i$也是均匀的，因此$y(x + e_i)$错误的概率至多为$\delta$。这两个事件不独立，但其中一个发生的机会至多为$2 \delta$。若两者均未发生，则@eq:rmc-two-letters给出$a_i$。
:::

::: lean prop:rmc-local
:::

对于$\delta < 1/4$来说，这比抛硬币更好，我们可以重复进行并取多数结果。读出的字母数量与$m$无关。价格是速率$m/2^m$。

## 群体上的波 {#sec:rmc-link-n8 link=N8}

N8 对群 $\mathbb{F}_2^m$ 研究相同的变换，并通过矩阵 (@prop:fagr-walsh) 的块形式证明了 @thm:rmc-fht。标志 $(-1)^{a \cdot x}$ 是该群的波。

## 平衡符号 {#sec:rmc-link-d4 link=D4}

D4 将这些矩阵称为哈达玛矩阵（@def:dsc-hadamard）。在那篇文章中，他们给出了若干集合族，其中每种两色染色都是不平衡的。是否每个4的倍数都是这类矩阵的阶，仍是未解之题。

::: check chk:rmc-hadamard
1. 设 $y = 0010$与$m = 2$。求 $(-1)^y$的变换。$y$在$\operatorname{RM}(1, 2)$中有多少个最近邻词？
2. $\operatorname{RM}(1, 6)$能纠正多少个错误？发送$a$时，$|\widehat{F}(a)|$至少是多少？
3. 兰兰说：一个哈达玛码字有10%的字母错误。@prop:rmc-local说了什么？
:::
