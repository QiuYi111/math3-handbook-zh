---
title: Reed-Solomon码作为循环码
---

本节中$q \ge 3$，$n = q - 1$，且$\alpha$是$\mathbb{F}_q^\times$的生成元。这些点是$\alpha_i = \alpha^{i-1}$，所以所有非零元素都出现。与第6章一样，我们从0开始给位置编号，消息$f$的码字为$c_i = f(\alpha^i)$，其中$0 \le i < n$。这是$f$本身的变换（@def:ffc-fourier）。再做一次变换就能按相反顺序恢复系数。

::: theorem thm:rsb-cyclic-rs (Reed-Solomon码是循环码。) {lean="none: needs the zeros of the codeword polynomials at the powers of a primitive element and a count of dimensions; the proof is long"}
设 $q \ge 3$，$n = q - 1$，$1 \le k < n$。以点$1, \alpha, \dots, \alpha^{n-1}$构成的码 $\operatorname{RS}_q[n, k]$ 是生成多项式为……的循环码。
$$ g(x) = \prod_{j=1}^{n-k} (x - \alpha^j) . $$ {#eq:rsb-cyclic-g}
:::

::: proof
设 $f = f_0 + \dots + f_{n-1} x^{n-1}$，其中对$l \ge k$有$f_l = 0$，并设 $c_i = f(\alpha^i)$。函数$c$的变换为
$$ C_j = \sum_{i=0}^{n-1} f(\alpha^i) \, \alpha^{ij} = \sum_{l=0}^{n-1} f_l \sum_{i=0}^{n-1} \alpha^{i(l + j)} = n f_{-j} , $$ {#eq:rsb-spectrum}
其中下标$-j$按模$n$计算。当$l + j \equiv 0 \pmod n$时，内层和为$n$。否则它是由几何级数界得到的值0，如@thm:ffc-fourier-inverse所示。对于$1 \le j \le n - k$，下标$-j$表示$n - j \ge k$，所以$C_j = 0$。

设 $T = \{1, \dots, n - k\}$。我们有 $\alpha \in \mathbb{F}_q$，所以每个分圆陪集只有一个元素，$T$ 是循环码$g$的定义集。由@thm:cycc-zeros可知，这个码包含$c$，其维数为$n - (n - k) = k$。Reed-Solomon码的维数相同，所以两个码相等。
:::

在$\mathbb{F}_q$中，数$n = q - 1$是$-1$，所以@eq:rsb-spectrum给出$C_j = -f_{-j}$。在特征为2时，负号消失（@fig:rsb-spectrum）。

::: figure fig:rsb-spectrum {fig=d5-rsb-spectrum width=1}
一个在$\mathbb{F}_{16}$上有5个系数的字$f$，它在$\operatorname{RS}_{16}[15, 5]$中的码字$c$，以及$c$的变换$C$。数$e$表示$\alpha^e$，空格为0。该变换在10个位置$1, \dots, 10$处为0。其余格子按相反顺序存放消息。
:::

## 两个编码器

::: algorithm alg:rsb-encode-cyclic (用生成多项式编码)
1. 输入：一条$\alpha$生成元$\mathbb{F}_q^\times$和一条消息$m_0, \dots, m_{k-1}$，其中$1 \le k < n = q - 1$
2. $g \leftarrow \prod_{j=1}^{n-k} (x - \alpha^j)$
3. $\rho \leftarrow x^{n-k} m(x) \bmod g(x)$，由@alg:cycc-encode的寄存器计算
4. 输出：$x^{n-k} m(x) - \rho(x)$
:::

由@prop:cycc-encoding可知，输出的最后$k$个字母是消息。对于固定的$k$，寄存器执行$k(n - k)$次乘法。

::: example ex:rsb-two (一条消息，两个码字)
取$\operatorname{RS}_{16}[15, 5]$和消息$m = 1 + x^3$，即$10010$。@alg:rsb-encode给出值$1 + \alpha^{3i}$。它们以周期5重复：
$$ 0, \ \alpha^{14}, \ \alpha^{13}, \ \alpha^7, \ \alpha^{11}, \ 0, \ \alpha^{14}, \ \dots $$
@alg:rsb-encode-cyclic给出码字
$$ \alpha^5, \ \alpha^9, \ \alpha^3, \ \alpha^6, \ \alpha^{13}, \ \alpha^2, \ \alpha^{12}, \ \alpha^3, \ \alpha^4, \ \alpha^9, \ 1, \ 0, \ 0, \ 1, \ 0 . $$
两个字都在码中，但它们不同。两个编码器把同一消息编码成不同的码字。所有码字的集合相同。
:::

`TestTwoEncoders`对九个不超过16个元素的域检验了这一点，对每个$k < n$和40条随机消息都进行了检验。这些值的变换具有零点$1, \dots, n - k$。把系统码字插值后，得到一个次数小于$k$的多项式。

::: check chk:rsb-cyclic
1. 当$q = 5$且$\alpha = 2$时，把$\operatorname{RS}_5[4, 2]$的生成多项式乘开。
2. 在@fig:rsb-spectrum中，$C$的哪一项是系数$f_4$？
3. 为什么包含点 0 的$\operatorname{RS}_q[q, k]$未被@thm:rsb-cyclic-rs覆盖？
:::
