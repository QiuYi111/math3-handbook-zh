---
title: 分组密码与 AES
---

> 本节为节选，部分内容未收录。

@thm:symc-prf-encryption的密码需要一个伪随机函数。实践中，这个位置由一台具有固定规模、科学家们已攻击多年的机器占据。它做的事情比一般函数稍多一些，因为它可以反向运行。

::: definition def:symc-block-cipher (分组密码)
分组长度为$n$、密钥长度为$\kappa$的**分组密码**是一个函数$E \colon \{0, 1\}^{\kappa} \times \{0, 1\}^n \to \{0, 1\}^n$，使得对每个密钥$k$，映射$E_k = E(k, \cdot)$是$\{0, 1\}^n$的一个置换。计算$E_k(x)$和$E_k^{-1}(y)$都有快速算法。

区分器$\mathcal{D}$针对$E$的优势为$\lvert \Pr[\mathcal{D}^{E_k} = 1] - \Pr[\mathcal{D}^{P} = 1] \rvert$，其中密钥$k$从所有密钥中均匀随机选取，$P$是$\{0, 1\}^n$上的均匀随机置换。区分器可以查询它选择的分组上的取值。
:::

如果长度$n$和$\kappa$随安全参数$\lambda$增长，那么当这一优势对每个高效区分器都可忽略时，$E$称为伪随机置换。真实的分组密码用两个固定数代替$\lambda$。对于固定的规模，可忽略这个词不说明任何问题。我们改为说明在给定时间和查询次数下，优势能达到多大。对于好的分组密码，已知的最好方法应当不会比尝试所有密钥更快。分组密码是一个基本构件。如何用它加密长文本，是@sec:symc-modes的主题。

## AES 的轮

**AES**，即高级加密标准，是一种分组长度为 128 位的分组密码。Daemen 和 Rijmen 设计了它 [@daemen2002]，它赢得了一场公开竞赛。自 2001 年起，它一直是美国的标准 [@fips197]。它的密钥有 128、192 或 256 位，轮数分别为 10、12 或 14。我们描述 AES-128。

一个分组的 16 个字节按列填入一个 4 行 4 列的正方形；这个正方形称为状态。位为$b_7 \ldots b_0$的字节表示多项式$b_7 x^7 + \cdots + b_1 x + b_0$，即域$\mathbb{F}_{256} = \mathbb{F}_2[x]/(x^8 + x^4 + x^3 + x + 1)$（@def:ffld-finite-field）中的一个元素。我们用两位十六进制数字书写字节，因此$\texttt{53} = 01010011$。两个字节之和是它们的异或，@alg:ffld-arith计算乘积和逆元。一轮有四个步骤（@fig:symc-aes-round）。

- SubBytes 把每个字节$a$替换为$S(a)$，其中$S$是下面的 S 盒。
- ShiftRows 把第$i$行向左移动$i$个位置，其中$i = 0, 1, 2, 3$。移出的字节从右侧回到原位。
- MixColumns 把每一列乘以矩阵
$$ M = \begin{bmatrix} \texttt{02} & \texttt{03} & \texttt{01} & \texttt{01} \\ \texttt{01} & \texttt{02} & \texttt{03} & \texttt{01} \\ \texttt{01} & \texttt{01} & \texttt{02} & \texttt{03} \\ \texttt{03} & \texttt{01} & \texttt{01} & \texttt{02} \end{bmatrix} . $$ {#eq:symc-mix}
- AddRoundKey 加上轮密钥的 16 个字节。

::: figure fig:symc-aes-round {fig=c9-symc-aes-round width=1.0}
标准中示例 [@fips197，附录 B] 的第 1 轮。四个带阴影的字节开始时位于一条对角线上。ShiftRows 把它们移到同一列，MixColumns 用全部四个字节生成该列的每个新字节。
:::

::: algorithm alg:symc-aes (AES-128 分组密码)
1. 输入：一个 16 字节的密钥和一个 16 字节的分组
2. 用@eq:symc-key-schedule从密钥生成轮密钥$K_0, \ldots, K_{10}$
3. 把$K_0$加到状态上
4. 对于$r = 1, \ldots, 9$：SubBytes、ShiftRows、MixColumns，然后加上$K_r$
5. SubBytes、ShiftRows，然后加上$K_{10}$
6. 返回状态
:::

每一步都可以撤销，逆密码按相反的顺序执行各逆步骤。对于轮密钥，令$w_0, w_1, w_2, w_3$为密钥的四列，并对$4 \le i \le 43$令
$$ w_i = \begin{cases} w_{i-4} \oplus w_{i-1} & \text{if } 4 \nmid i, \\ w_{i-4} \oplus S(w_{i-1} \uparrow) \oplus (x^{i/4 - 1}, 0, 0, 0) & \text{if } 4 \mid i . \end{cases} $$ {#eq:symc-key-schedule}
这里$w \uparrow$是将第$w$列的顶部字节移到最底部后得到的列，$S$作用于每个字节。列$w_{4r}, \ldots, w_{4r+3}$组成$K_r$。

::: example ex:symc-aes (两个手工计算的项)
取@fig:symc-aes-round中 MixColumns 之后的第一个字节。它是$\texttt{02} \cdot \texttt{d4} \oplus \texttt{03} \cdot \texttt{bf} \oplus \texttt{5d} \oplus \texttt{30}$。因子$\texttt{02}$是$x$。它把字节向左移动，如果有一位移出，我们就加上$\texttt{1b}$。所以$\texttt{02} \cdot \texttt{d4} = \texttt{a8} \oplus \texttt{1b} = \texttt{b3}$。同样，$\texttt{02} \cdot \texttt{bf} = \texttt{7e} \oplus \texttt{1b} = \texttt{65}$，所以$\texttt{03} \cdot \texttt{bf} = \texttt{65} \oplus \texttt{bf} = \texttt{da}$。和为$\texttt{b3} \oplus \texttt{da} \oplus \texttt{5d} \oplus \texttt{30} = \texttt{04}$，如图所示。
:::

程序遵循该算法。对于密钥$\texttt{000102} \ldots \texttt{0f}$和分组$\texttt{00112233445566778899aabbccddeeff}$，它给出$\texttt{69c4e0d86a7b0430d8cdb78070b4c55a}$，与 2001 年标准在其附录 C.1 中给出的一致。在 2000 个随机密钥和分组上，它与 Go 库一致。

```go file=examples/C9/symmetric/aes.go region=encrypt
// Encrypt sends one block through AES-128.
func Encrypt(key, block [16]byte) [16]byte {
    rk := ExpandKey(key)
    s := State(block)
    s.AddRoundKey(rk[0])
    for r := 1; r <= 10; r++ {
        s.SubBytes()
        s.ShiftRows()
        if r < 10 {
            s.MixColumns()
        }
        s.AddRoundKey(rk[r])
    }
    return s
}
```

## S 盒

ShiftRows、MixColumns 和 AddRoundKey 都是$\mathbb{F}_2$上的仿射映射。如果 SubBytes 也是仿射的，那么整个密码就是一个带固定矩阵$A$的$x \mapsto Ax + v_k$；这时只要知道一对分组和密文，就能解出所有其他分组。因此，整个密码的抗分析能力都始于对 256 个字节的一个映射。**S 盒**（即置换盒）是一个由表格给出的、作用在少量字上的非线性映射。AES 的 S 盒先对$\mathbb{F}_{256}$中的元素$a^{-1}$取逆，其中$0^{-1} = 0$，然后再施加一个仿射映射。如果$b = a^{-1}$的比特为$b_7 \ldots b_0$，那么$S(a)$的比特为
$$ s_i = b_i \oplus b_{i+4} \oplus b_{i+5} \oplus b_{i+6} \oplus b_{i+7} \oplus c_i , $$ {#eq:symc-sbox}
其中下标模 8，常数为$c = \texttt{63}$。

当$a = \texttt{00}$时，所有$b_i$都是 0，因此$S(\texttt{00}) = \texttt{63}$。当$a = \texttt{53}$时，逆元是$\texttt{ca}$，即 A5 用欧几里得算法算出的结果。它的比特是$11001010$。于是$s_0 = b_0 \oplus b_4 \oplus b_5 \oplus b_6 \oplus b_7 \oplus c_0 = 0 \oplus 0 \oplus 0 \oplus 1 \oplus 1 \oplus 1 = 1$，把八个比特合起来就得到$S(\texttt{53}) = \texttt{ed}$。













## 矩阵

S 盒改变一个字节。矩阵$M$把一个被改变的字节变成多个。为了度量这一点，令$\operatorname{wt}(u)$为列$u$中非零元素的个数。可逆矩阵$M$的**分支数**是所有列$u \ne 0$上$\operatorname{wt}(u) + \operatorname{wt}(Mu)$的最小值。

::: proposition prop:symc-mixcolumns (MixColumns 的分支数)
@eq:symc-mix的矩阵$M$的分支数为 5。因此，如果两列在$j \ge 1$个字节上不同，它们在$M$下的像至少$5 - j$个字节不同。
:::

为证下界，$M$的所有方子矩阵的行列式都必须不为 0。这样的子矩阵有 69 个，@exr:symc-mixcolumns做了这项工作并推出了该结论。有一个非零字节$u$的一列变成四个非零字节$\texttt{02} u, u, u, \texttt{03} u$，所以值 5 可以达到。4 阶矩阵不可能有更多，因为$Mu$只有四个元素。

ShiftRows 把一列中的四个改变字节分散到四列中。因此，一个改变的字节经过一轮后变成 4 个，经过两轮后变成 16 个（@fig:symc-diffusion）。

::: figure fig:symc-diffusion {fig=c9-symc-diffusion width=1.0}
当 AES 的两个输入相差一个比特时，两个状态之差。空格表示取值相同的字节。第 1 轮后有一列改变。第 2 轮中，ShiftRows 把这四个字节移到四列中，然后 MixColumns 改变每个字节。
:::

::: pitfall pit:symc-aes-code (正确的程序仍然可能泄漏)
上面的程序在一个取决于密钥的位置查表。在真实处理器上，这种查表的时间取决于高速缓存中保存的内容，测量时间的对手就能得到密钥的信息。经过测试的库使用处理器的 AES 指令，或者不使用这种查表的代码。
:::



::: check chk:symc-aes
1. 由@eq:symc-sbox计算$S(\texttt{01})$。

3. 为什么最后一轮可以省略 MixColumns 而不损失安全性？考虑一个对密文作用$M^{-1}$的对手。
:::
