---
title: 有限域上的傅里叶变换
---

本节中$F = \mathbb{F}_{q^m}$，长度$n$整除$q^m - 1$，且$\alpha \in F$的阶为$n$。特征不整除$q^m - 1$，所以$n$在$F$中可逆。

## 变换及其反变换

::: definition def:ffc-fourier (有限域上的傅里叶变换)
设$v = (v_0, \dots, v_{n-1}) \in F^n$。它的**有限域上的傅里叶变换**是一个词$V = (V_0, \dots, V_{n-1})$，其中
$$ V_j = \sum_{i=0}^{n-1} v_i \alpha^{ij} . $$
:::

::: lean def:ffc-fourier
:::

取$v(x) = v_0 + v_1 x + \dots + v_{n-1} x^{n-1}$，这意味着$V_j = v(\alpha^j)$。由于$\alpha^n = 1$，我们可以把下标$j$看作模$n$的。

::: theorem thm:ffc-fourier-inverse (反变换)
对于$i = 0, \dots, n - 1$，
$$ v_i = \frac{1}{n} \sum_{j=0}^{n-1} V_j \alpha^{-ij} . $$
所以该变换是从$F^n$到$F^n$的双射。
:::

::: proof
关于$j$的和是$\sum_k v_k \sum_j \alpha^{(k-i)j}$。当$k = i$时，内层和是$n$。当$k \ne i$时，令$\beta = \alpha^{k-i}$。此时$\beta \ne 1$，且$\beta^n = 1$，所以内层和是$(\beta^n - 1)/(\beta - 1) = 0$。因此这个双重和等于$n v_i$。这个公式说明该变换是一一映射，且$F^n$是有限集。
:::

::: lean thm:ffc-fourier-inverse
:::

A2 的离散傅里叶变换中，$e^{-2\pi i/N}$替代了$\alpha$，且两边都包含因子$1/\sqrt{N}$（@def:cip-dft）。这种选择使变换成为酉变换。在有限域上，整个因子归入逆变换，不存在舍入。

::: algorithm alg:ffc-fourier (有限域上的傅里叶变换)
1. $v \in F^n$和$\alpha \in F$的阶为$n$
2. 对于$j = 0, \dots, n - 1$: $V_j \leftarrow v(\alpha^j)$，使用霍纳法则
3. 返回 $V$
:::

::: lean alg:ffc-fourier
:::

在$F$中，这大约需要$n^2$次乘积和$n^2$次加法。

## 卷积

对$u, v \in F^n$，卷积$u * v$是一个词，它的第 k 个分量是$(u * v)_k = \sum u_i v_l$，即对所有满足$i + l \equiv k \pmod n$的数对求和所得的结果。它给出$u(x) v(x)$模$x^n - 1$的系数。

::: proposition prop:ffc-convolution (卷积变成乘积)
设$U$、$V$和$W$分别是$u$、$v$和$w = u * v$的变换。那么对每个$j$，都有$W_j = U_j V_j$。
:::

::: proof
由于$\alpha^n = 1$，数$\alpha^{kj}$只取决于$k$模$n$的余数。所以$W_j$是对所有数对$i, l$求$u_i v_l \alpha^{(i + l)j}$的和，结果是$U_j V_j$。
:::

::: lean prop:ffc-convolution
:::

## 小域上的词

在$\mathbb{F}_q$上的码中的词，其变换在更大的域$F$上。

::: proposition prop:ffc-conjugate-spectrum (共轭值)
设$V$是$v \in F^n$的变换。$v$的所有字母都在$\mathbb{F}_q$中，当且仅当对每个$j$都有$V_{qj} = V_j^q$，其中下标按模$n$理解。
:::

::: proof
映射$a \mapsto a^q$是加性的，所以$V_j^q = \sum_i v_i^q \alpha^{qij}$。这是词$v' = (v_0^q, \dots, v_{n-1}^q)$在指标$qj$处的变换。如果所有$v_i$都在$\mathbb{F}_q$中，那么$v' = v$，且$V_j^q = V_{qj}$。反过来，设对所有$j$有$V_j^q = V_{qj}$。由于$\gcd(q, n) = 1$，指标$qj$取遍所有剩余类。所以$v'$和$v$有相同的变换，由@thm:ffc-fourier-inverse得$v' = v$。因此$v_i^q = v_i$，且$v_i \in \mathbb{F}_q$。
:::

::: lean prop:ffc-conjugate-spectrum
:::

所以，对于$\mathbb{F}_q$上的词，一个位置的值决定了整个分圆陪集上的值。如果$V_s = 0$，那么$V$在整个$K_s$上都是 0。

::: example ex:ffc-spectrum (一个长度为15的词)
设$q = 2$，并取$\alpha$如@ex:ffld-f16中所示。长度为 15 的词$v$，其中$v(x) = 1 + x + x^4$，它的 1 位于位置 0、1、4。由于$v(\alpha) = 0$，当$j = 1, 2, 4, 8$时$V_j = 0$。程序算出：当$j = 0, 5, 10$时$V_j = 1$，当$j = 3, 11, 12, 14$时$V_j = \alpha^5$，当$j = 6, 7, 9, 13$时$V_j = \alpha^{10}$。例如$V_6 = V_3^2$（@fig:ffc-fourier）。
:::

::: figure fig:ffc-fourier {fig=d5-ffc-fourier width=1}
一个长度为15的$\mathbb{F}_2$上的字（顶部）及其在$\mathbb{F}_{16}$上的变换（底部）。每条线下连接一个循环共轭类的索引。在$2j$处的值是$j$处值的平方。
:::

这个变换还能刻画权重。把$V$延拓成周期序列，对所有整数$j$都满足$V_{j+n} = V_j$。它的线性复杂度是使这样的常数$c_1, \dots, c_L \in F$存在的最小$L \ge 0$：对所有整数$j$，都有$V_j = c_1 V_{j-1} + \dots + c_L V_{j-L}$。

::: proposition prop:ffc-blahut (布洛赫特定理) {lean="none: needs the theory of the shortest register of a periodic sequence, which the module does not have; the proof is long"}
设$V$为$v \in F^n$的变换。权重$\operatorname{wt}(v)$是周期序列$V$的线性复杂度。
:::

当$v = 0$时，两个数都是 0。第八章证明这个定理，并用它来译码。@ex:ffc-spectrum对应的词权重为 3，所以它的 15 个值满足一个三项递推式。

::: check chk:ffc-fourier
1. 设 $n = 1$。$v = (v_0)$的变换是什么？
2. 求长度为$n$的单词$(1, 1, \dots, 1)$的变换，以及$(1, 0, \dots, 0)$的变换。
3. 一个词$v \in \mathbb{F}_2^{15}$满足$V_5 = \alpha$。为什么这是不可能的？
:::
