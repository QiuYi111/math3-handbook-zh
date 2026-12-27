---
title: 除法编码
---

乘积$m(x) g(x)$能给消息$m$编码，但会把消息藏起来。除法得到的码字则把消息直接保留在里面。

## 结尾的信息

::: proposition prop:cycc-encoding (除法编码)
设$C$为长度为$n$、维数$k \ge 1$的循环码，生成多项式为$g$，次数为$r = n - k$。设$m = m_0 + \dots + m_{k-1} x^{k-1}$是一条消息。则
$$ c(x) = x^r m(x) - \bigl( x^r m(x) \bmod g(x) \bigr) $$
是唯一一个最后$k$个字母为$m_0, \dots, m_{k-1}$的码字。
:::

::: proof
设 $\rho = x^r m \bmod g$（@thm:pring-division）。则 $g$整除 $x^r m - \rho$，其次数小于 $n$，所以 $c$是码字。多项式 $\rho$为 0 或次数小于 $r$。因此位置 $r, \dots, n - 1$存放消息。两个具有相同最后 $k$个字母的码字之差，其次数小于 $r$或为 0。由于 $g$整除它，故它为 0。
:::

::: lean prop:cycc-encoding
:::

::: example ex:cycc-encode (四比特的信息)
设$g = 1 + x + x^3$，消息为$1011$，所以$m = 1 + x^2 + x^3$。模$g$，有$x^3 = 1 + x$，$x^5 = 1 + x + x^2$和$x^6 = 1 + x^2$。因此$x^3 m = x^3 + x^5 + x^6$的余数是 1，码字为$1001011$。
:::

## 寄存器

一个同时读取消息的线性反馈移位寄存器计算余数。其状态是次数小于$r$的多项式$s$。

::: algorithm alg:cycc-encode (使用移位寄存器进行编码)
1. 输入：次数为$r \ge 1$的首一$g$，它整除$x^n - 1$；消息$m_0, \dots, m_{k-1}$，其中$k = n - r$
2. 令$s_j \leftarrow 0$，对所有$j = 0, \dots, r - 1$
3. 对于$i = k - 1, \dots, 0$：
4. | $t \leftarrow m_i + s_{r-1}$
5. | 对所有$j = r - 1, \dots, 1$，令$s_j \leftarrow s_{j-1} - t g_j$；并令$s_0 \leftarrow - t g_0$
6. 返回码字$(-s_0, \dots, -s_{r-1}, m_0, \dots, m_{k-1})$
:::

在完成步骤$i$后，状态是$x^r (m_i + m_{i+1} x + \dots + m_{k-1} x^{k-1-i})$除以$g$的余数。下一步将和$P$替换为$xP + m_i$。模$g$，结合$x^r P \equiv s$，
$$ x^r (xP + m_i) \equiv x s + m_i x^r = s_0 x + \dots + s_{r-2} x^{r-1} + (s_{r-1} + m_i) x^r , $$
并且 $x^r \equiv - (g_0 + \dots + g_{r-1} x^{r-1})$。这是第4和第5行的规则，因此该算法是正确的。

`examples/D5/cyclic`中的函数`Encode`做的是同一件事。对于$q = 2$，电路有$r$个单元，最多$r$个异或门，每处理一个消息比特需要一步（@fig:cycc-encoder）。输入为 0 时，它就是 A5 的寄存器（@def:ffld-lfsr）。

::: figure fig:cycc-encoder {fig=d5-cycc-encoder width=0.95}
$g = 1 + x + x^3$的寄存器（左），以及@ex:cycc-encode的消息$1011$对应的各状态（右）。比特依次从$m_3$到$m_0$输入。最后的状态$100$给出校验位。
:::

## 伴随式是一个余数

设$1 \le r = \deg g$。由@thm:cycc-generator，满足$y \bmod g = 0$的字$y$就是码字。映射$y \mapsto y \bmod g$是线性的，且满射到次数小于$r$的多项式上。在坐标下它是$y \mapsto H y^{\mathsf T}$，其中$H$的第$i$列是$x^i \bmod g$的系数。前$r$列构成单位矩阵，所以$H$是校验矩阵，而$y \bmod g$是$y$的伴随式（@def:lcod-syndrome）。

所以接收端也用除法求出伴随式。对于$g = 1 + x + x^3$，矩阵$H$就是@eq:cycc-seven-h中的那个。

## 错误的爆发

盘片上的划痕会改变相邻的字母。

::: definition def:cycc-burst (错误爆发)
设$e \ne 0$是一个长度为$n$的词，其位置位于一个圆上。$e$作为**错误爆发**的长度，是使得某些$b$个连续位置$i, i + 1, \dots, i + b - 1$（按模$n$计算）包含$e$中所有非零字母的最小$b$。
:::

::: lean def:cycc-burst
:::

当位置从$n - 1$变为0时，我们也称之为循环突发（@fig:cycc-burst）。

::: figure fig:cycc-burst {fig=d5-cycc-burst width=0.6}
一个长度为15的词，在位置13、14和2处有非零字母。它是一个长度为5的突发错误，发生在位置13、14、0、1、2上。具有$g = 1 + x + x^4$的二进制码可以检测到所有长度不超过4的突发错误。
:::

::: proposition prop:cycc-burst (循环码能检测突发错误) {lean="none: needs the cyclic shifts that move a burst to the front together with the degree of the generator polynomial; the proof is long"}
设$C$为一个循环$[n, k]_q$码。任意非零码字都不是长度不超过$n - k$的突发错误。因此$C$能检测到所有长度不超过$n - k$的突发错误。若$1 \le k < n$，则存在一个码字是长度为$n - k + 1$的突发错误。
:::

::: proof
设$e$为从位置$i$开始、长度为$b \le n - k$的突发错误。在$R_n$中，有$e = x^i f(x)$，其中$f \ne 0$是次数不超过$b - 1$的多项式。$x$的类是一个单位，因为$x \cdot x^{n-1} = 1$。若$e \in C$，则$f = x^{-i} e \in C$，且$g$整除$f$，由@thm:cycc-generator得出。但$\deg f \le n - k - 1 < \deg g$，且$f \ne 0$。这是矛盾。所以$e \notin C$。

若发送$c \in C$，接收到的词$c + e$就不在$C$中，接收方会发现错误。

对$1 \le k < n$，字$g$的所有非零字母都位于位置$0, \dots, n - k$上。所以它作为突发错误串的长度至多为$n - k + 1$，由第一部分可知恰好就是这个长度。
:::

更长的突发错误被遗漏的频率是多少？设$r = n - k \ge 1$和$k \ge 1$。固定$r + 1$个连续的位置，考察仅在这些位置及两端有非零字母的字。这样的字共有$(q - 1)^2 q^{r-1}$个。其中编码字是$q - 1$个移位的$g$的倍数。因此被遗漏的比例是$1/((q - 1) q^{r-1})$。对于$q = 2$和$r = 32$，该比例为$2^{-31}$。

## 循环冗余校验

网络、磁盘和文件格式会在数据块中附加$r$个校验位，这些校验位通过除以一个固定的$g$（次数为$r$）运算得到的余数来计算。这称为循环冗余校验，或CRC。如果$x$模$g$的阶为$n$，那么正确的$L \le n$个字母组成的块构成一个长度为$n$的循环码，并在$n - L$个位置上缩短（@def:hgol-shortened）。对于$g(0) \ne 0$和任意$L$，$g$不能整除$x^i f$，且$f \ne 0$与$\deg f < r$互素。因此，所有长度不超过$r$且未超出末端的突发错误都能被检测到。

::: example ex:cycc-crc (一个32位的校验)
网络上用于磁盘的iSCSI协议使用一个次数为32的$g$，其系数以16进制表示，从最高次幂开始为$\texttt{11EDC6F41}$。测试`TestCRC`表明$x + 1$整除$g$，且$x$对模$g$的阶为$2^{31} - 1$。因此可以检测到奇数个错误。在最多$2^{31} - 1$位的一组数据中，可检测到两个错误，因为$g$不能整除$x^i + x^j$。
:::

实际上，寄存器往往从非零值开始，且校验位会被翻转。对于固定长度而言，这会使所有码字多出一个固定字，因此仍能检测到相同的错误。

::: check chk:cycc-encoding
1. 用$g = 1 + x + x^3$编码消息$0001$。
2. $1111011$出现，且$g = 1 + x + x^3$。求其校验子，并找出能解释这一现象的单个错误。
3. 长度为7的字$e$在位置0和3处有非零字母。它的burst长度是多少？
:::
