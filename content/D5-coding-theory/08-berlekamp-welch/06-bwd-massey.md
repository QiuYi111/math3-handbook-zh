---
title: 贝尔-马西算法
---

方程@eq:bwd-recurrence描述了一个产生校验值的移位寄存器。本节为任意有限序列寻找最短的寄存器。

## 线性复杂度

设$F$为域，$s_0, \dots, s_{M-1} \in F$。设$L \ge 0$，并设$C(x) = 1 + c_1 x + \dots + c_L x^L$是$F$上的多项式。若长度为$L$、连接多项式为$C$的寄存器生成该序列，则称
$$ s_j + c_1 s_{j-1} + \dots + c_L s_{j-L} = 0 \qquad (L \le j < M) . $$ {#eq:bwd-register}
前$L$项是初始状态，它们是自由的。数$c_L$可能为0，因此$C$的次数可能小于$L$。

::: definition def:bwd-linear-complexity (线性复杂度)
有限序列$s_0, \dots, s_{M-1}$的**线性复杂度**是最小的$L \ge 0$，使得长度为$L$的寄存器能生成它。
:::

::: lean def:bwd-linear-complexity
:::

所以$0 \le L \le M$。只有全零序列才有$L = 0$。序列$0, 0, 0, 1$的$L = 4$：因为对$L \le 3$，关于$j = 3$的方程会说$1 = 0$。

次数为$m$、反馈多项式为$f$的寄存器的递推@eq:ffc-recurrence，取$c_l = f_{m-l}$时具有这种形式。所以$C(x) = x^m f(1/x)$是反向多项式。对$f = x^4 + x + 1$，这就是$C = 1 + x^3 + x^4$（@fig:bwd-lfsr）。

::: figure fig:bwd-lfsr {fig=d5-bwd-lfsr width=0.9}
序列$100010011010111 \dots$的最短寄存器由$x^4 + x + 1$给出。这里$L = 4$，$C = 1 + x^3 + x^4$：每一项都是它前面3项和4项之和。
:::

对于周期序列，5.5节要求在$j$为所有整数时给出递推关系。下一个证明把两个概念联系起来。

::: proof
（Blahut定理，@prop:ffc-blahut。）设$v \in F^n$的非零分量是$v_{i_1}, \dots, v_{i_w}$，并设$X_l = \alpha^{i_l}$。对所有整数$j$，变换为$V_j = \sum_l v_{i_l} X_l^j$。对任意$C(x) = 1 + c_1 x + \dots + c_L x^L$，有
$$ V_j + c_1 V_{j-1} + \dots + c_L V_{j-L} = \sum_{l=1}^{w} v_{i_l} \, C(X_l^{-1}) \, X_l^j . $$ {#eq:bwd-blahut}
对于$C = \prod_l (1 - X_l x)$，右边对所有$j$都为0，因此复杂度至多为$w$。反之，设左边在$w$个连续的$j$值处为0。这些$j$对应的$X_l^j$的矩阵是范德蒙德矩阵乘以一个可逆对角矩阵。所以$v_{i_l} C(X_l^{-1}) = 0$对所有$l$成立，且$C$有$w$个不同的零点$X_l^{-1}$。由于$C \ne 0$，得到$L \ge w$。
:::

后半部分只需$w$个连续方程。所以$V$的$M \ge 2w$个连续项也有线性复杂度$w$：若$L < w$，@eq:bwd-register给出$M - L > w$个连续方程。

## 复杂度如何增长

::: proposition prop:bwd-massey-length (一个失效的寄存器) {lean="none: the module has no theory of the linear complexity of a finite sequence; the proof with two registers is long"}
假设一个长度为$L$的寄存器能生成$s_0, \dots, s_{M-1}$但不能生成$s_0, \dots, s_M$。那么，每一个能生成$s_0, \dots, s_M$的寄存器其长度至少为$M + 1 - L$。
:::

::: proof
第一个寄存器在$j = M$处失效，因此$L \le M$。设$C$为其多项式。假设一个长度为$L' \le M - L$、系数为$c'_l$的寄存器生成$s_0, \dots, s_M$。我们在$j = M$处使用第二个寄存器，在$j = M - l \ge L$处使用第一个寄存器，在$j = M - m \ge L'$处再次使用第二个寄存器：
$$ s_M = -\sum_{l=1}^{L'} c'_l s_{M-l} = \sum_{l=1}^{L'} \sum_{m=1}^{L} c'_l c_m s_{M-l-m} = -\sum_{m=1}^{L} c_m s_{M-m} . $$
所以第一个寄存器在$M$处不会失效，矛盾。
:::

::: proposition prop:bwd-lc-determined (唯一性) {lean="none: rests on prop:bwd-massey-length"}
1. 设$s_0, \dots, s_{M-1}$具有线性复杂度$L$且满足$2L \le M$。则仅有一个长度为$L$的寄存器可生成它。
2. 若两个相同长度的序列线性复杂度至多为$L$，且前$2L$项相等，则它们相等。
:::

::: proof
第一部分：假设$C \ne C'$，且二者都属于长度为$L$的寄存器。把它们的方程相减。若$l$是满足$c_l \ne c'_l$的最小下标，就可以除以$c_l - c'_l$。这得到一个长度为$L - l < L$、生成$s_0, \dots, s_{M-1-l}$的寄存器。它不能生成整个序列，所以首次在某个下标$M' \ge M - l$处失败。由@prop:bwd-massey-length得$L \ge M' + 1 - (L - l) \ge M + 1 - L$。所以$2L > M$，矛盾。

第二部分：假设序列$u$和$v$首次在下标$M \ge 2L$处不同。长度为$L$的寄存器生成$u$，它生成$v_0, \dots, v_{M-1}$，但在$v_M$处失败。所以$v$的复杂度至少为$M + 1 - L > L$，矛盾。
:::

对于$2L > M$，寄存器不唯一。序列$1, 1, 0$在$\mathbb{F}_2$上具有$L = 2$。$C = 1$和$C = 1 + x + x^2$都成立。

## 算法

**Berlekamp-Massey算法**逐项读入，寄存器出错时就修复。第4行中的数$d$用来衡量偏差，我们称之为差异。

::: algorithm alg:bwd-massey (Berlekamp与Massey)
1. 输入：$s_0, \dots, s_{M-1}$
2. $C \leftarrow 1$, $L \leftarrow 0$, $B \leftarrow 1$, $b \leftarrow 1$, $m \leftarrow 1$
3. 当$j = 0, \dots, M - 1$时：
4. | $d \leftarrow s_j + c_1 s_{j-1} + \dots + c_L s_{j-L}$
5. | 若 $d = 0$: $m \leftarrow m + 1$
6. | 否则如果 $2L > j$: $C \leftarrow C - (d/b) x^m B$ 和 $m \leftarrow m + 1$
7. | 其他情况：$(C, B) \leftarrow (C - (d/b) x^m B, \, C)$, $L \leftarrow j + 1 - L$, $b \leftarrow d$, $m \leftarrow 1$
8. 输出 $L$ 和 $C$
:::

::: theorem thm:bwd-massey (Berlekamp与Massey) {lean="none: rests on prop:bwd-massey-length"}
1. 在@alg:bwd-massey的每一步$j$之后，长度为$L$、多项式为$C$的寄存器是$s_0, \dots, s_j$的最短寄存器。
2. 如果$s$是含有$w \le t$个错误的词的综合征序列$S_1, \dots, S_{2t}$，则输出为$L = w$和$C = \Lambda$。
:::

::: proof
只要所有项都为0，$C = 1$和$L = 0$就成立。设$s_j$为第一个非零项，则$d = s_j$、$m = j + 1$，由第7行可得$L = j + 1$和$C = 1 - s_j x^{j+1}$。这个寄存器无需满足任何方程。根据@prop:bwd-massey-length，它是最短的：在$j$处，长度为0的寄存器会失效。

现在考虑后面的某一步$j$，并设$C$、$L$是它之前的两步。设$j' < j$是$L$最后一次发生变化的那一步。那么$B$就是该步之前的那个多项式。它属于某个长度为$L_B$的寄存器；该寄存器能生成$s_0, \dots, s_{j'-1}$，但在$j'$处失效，偏差为$b$。此外，有$L = j' + 1 - L_B$，并且$m = j - j'$。若$d = 0$，则该寄存器也能生成$s_j$，并且仍是最短的。令$d \ne 0$。新多项式是$C - (d/b) x^{j-j'} B$。我们把它与长度$\max(L, \, j - j' + L_B) = \max(L, \, j + 1 - L)$一起使用。它在下标$i$处的和@eq:bwd-register，等于$C$在$i$处的和，减去$d/b$乘以$B$在$i - (j - j')$处的和。当$i < j$时，这两个和都是 0。当$i = j$时，它们分别是$d$和$(d/b) \cdot b$，二者之差为 0。所以新寄存器能生成$s_0, \dots, s_j$。由@prop:bwd-massey-length可知，又因为$L$是此前的复杂度，所以没有更短的寄存器能做到这一点。当$2L > j$时，最大值为$L$，因此第 6 行是正确的。当$2L \le j$时，该最大值是$j + 1 - L > L$。然后第 7 行把旧的$C$、$L$、$d$和$j$分别存为新的$B$、$L_B$、$b$和$j'$。

对于第2部分，校验值是$e$的变换在$V_1, \dots, V_{2t}$处的值，且$2t \ge 2w$。根据@eq:bwd-blahut后的注记，它们的线性复杂度为$w$。长度为$w$、多项式为$\Lambda$的寄存器根据@eq:bwd-recurrence生成这些值。根据@prop:bwd-lc-determined，它是唯一的。
:::

第$j$步最多需要$2L + 2 \le 2j + 2$次乘法和一次求逆。因此该算法需要$O(M^2)$次运算，计算校验值需要$O(t^2)$次运算。

::: example ex:bwd-massey (运行中的示例)
对于$\mathbb{F}_7$上的$1, 1, 2, 2$，步骤如下：

| $j$ | $s_j$ | $d$ | $L$ | $C$ |
| --- | --- | --- | --- | --- |
| 0 | 1 | 1 | 1 | $1 + 6x$ |
| 1 | 1 | 0 | 1 | $1 + 6x$ |
| 2 | 2 | 1 | 2 | $1 + 6x + 6x^2$ |
| 3 | 2 | 6 | 2 | $1 + 5x^2$ |

最后一行是$L = 2$和$C = \Lambda$。
:::

当复杂度在步骤$j$发生变化时，新值为$j + 1 - L$。因此新旧两值的平均值为$(j + 1)/2$，且$L$的图像是围绕直线$M/2$（@fig:bwd-massey）的阶梯状图形。在@exr:bwd-count中，你计算具有给定$L$的序列数量。

::: figure fig:bwd-massey {fig=d5-bwd-massey width=0.95}
$\pi - 3$的前$M$个二进制位的线性复杂度$L$，其中$M = 1, \dots, 30$。虚线为$M/2$。
:::

解码器也可以不搜索零点，也不使用福尼公式而直接结束。以$\Lambda$为多项式的递推关系把$S_1, \dots, S_{2t}$延伸到所有值$e(\alpha^j)$。然后逆变换（@thm:ffc-fourier-inverse）给出$e$（@exr:bwd-transform）。

## 四种解码器的比较

`TestDecoders`发送1000个$\operatorname{RS}_{256}[255, 223]$的随机码字，每个码字有16个随机错误。四个解码器每次都返回发送的码字。@fig:bwd-counts统计工作量。

::: figure fig:bwd-counts {fig=d5-bwd-counts width=0.9}
$\mathbb{F}_q$中一个$\operatorname{RS}_q[n, n - 2t]$的码字在$t = q/16$个错误下的乘法和求逆次数，其中$q = 16, 32, \dots, 256$、$n = q - 1$。上行是Berlekamp-Welch解码器。中行是带校验值的完整解码器；其三个版本的差异小于6%。下行只统计定位多项式的搜索。
:::

对于$n = 255$，Berlekamp-Welch解码器需要约$5.75$百万次运算。带校验值的解码器需要约$23\,000$次运算，其中大部分用于计算校验值。定位多项式用矩阵法需要1768次运算，用欧几里得算法需1104次，用移位寄存器需577次。有16个错误时，第一个矩阵已经可逆，这是@alg:bwd-pgz的最佳情况。这些是对每个长度，一个程序处理一个码字的运算次数统计。

::: check chk:bwd-massey
1. 求$\mathbb{F}_2$上$1, 1, 1, 1$和$1, 0, 0, 0$的线性复杂度，并给出一个最短的寄存器。
2. 一个20项的序列有$L = 7$，下一项使寄存器失效。新的复杂度是多少？
3. 设 $w \le t$。算法需要多少个综合征，直到 $C = \Lambda$ 确定？
:::
