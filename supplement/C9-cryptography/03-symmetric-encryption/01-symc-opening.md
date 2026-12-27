---
title: 从短密钥生成密钥流
---

> 本节为节选，部分内容未收录。

Alice 和 Bob 见过一次面，并约定了一个 256 位的密钥。现在 Alice 想发送一张四百万字节的照片。一次性密码本需要一个 3200 万位的密钥，并且由@thm:secd-shannon，每个完美保密的密码都需要同样长的密钥。但 Alice 只担心时间受限的对手。对它们来说，填充不必随机，但必须看起来随机。

::: definition def:symc-stream-cipher (流密码)
设$G$是一个确定性多项式时间算法，它把$\lambda$位的字映射为$\ell(\lambda) > \lambda$位的字。$G$的**流密码**以$\{0, 1\}^{\ell(\lambda)}$为消息空间。$\mathrm{Gen}(1^\lambda)$抽取$k \leftarrow \{0, 1\}^\lambda$，并且
$$ \mathrm{Enc}(k, m) = G(k) \oplus m, \qquad \mathrm{Dec}(k, c) = G(k) \oplus c . $$ {#eq:symc-stream}
这个字$G(k)$就是填充。
:::

较短的消息使用填充的起始部分。密码的安全性取决于$G$。若没有高效区分器能以不可忽略的优势区分$G(k)$与同长度的均匀字，其中$k$均匀取值，则函数$G$是安全的伪随机生成器。

::: proposition prop:symc-stream-secure (使用生成的填充发送一条消息)
如果$G$是安全伪随机生成器，那么它的流密码对一条消息是安全的。

精确地说：对于单消息游戏中的每个敌手$\mathcal{A}$，都存在一个针对$G$的区分器$\mathcal{B}$，其优势为$\mathrm{Adv}(\mathcal{B}) = \mathrm{Adv}(\mathcal{A})$。它运行$\mathcal{A}$一次，加上两个词并抛掷一枚硬币。
:::

::: proof
$\mathcal{B}$收到一个长为$\ell(\lambda)$比特的词$w$。它扮演$\mathcal{A}$的挑战者。当$\mathcal{A}$发送$m_0$和$m_1$时，它抽取$b \leftarrow \{0, 1\}$并发送$c = w \oplus m_b$。当$\mathcal{A}$回答$b'$时，如果$b' = b$，它就返回 1，否则返回 0。

如果$w = G(k)$，那么$\mathcal{A}$与流密码进行单消息游戏。因此，$\mathcal{B}$返回 1 的概率等于$\mathcal{A}$获胜的概率，而这个概率与$\frac12$相差$\mathrm{Adv}(\mathcal{A})$。如果$w$是均匀随机的，那么$c$就是一次性密码本加密。根据@thm:secd-one-time-pad，它与$b$独立，所以$\mathcal{B}$返回 1 的概率恰好为$\frac12$。这两个概率之差的绝对值为$\mathrm{Adv}(\mathcal{A})$。如果$\mathcal{A}$是高效的，那么$\mathcal{B}$也是高效的，并且其优势是可忽略的。
:::











## ChaCha20 流密码

ChaCha20 是一种带随机数（nonce）的流密码。Bernstein 于 2008 年设计了 ChaCha，这里的版本是 RFC 8439 [@rfc8439] 中的版本。它的密钥有 256 比特，随机数有 96 比特。它把密码本切成 64 字节的块，并根据密钥、随机数和块的编号计算每一块。因此，Bob 可以从长文本的中间开始解密。

状态由 16 个 32 比特的词组成，排成一个四行方阵（@fig:symc-chacha）。一个 32 比特的词也可以看作一个模$2^{32}$的数。有三种运算混合这些词。它们是模$2^{32}$的加法$x + y$、异或$x \oplus y$和旋转$x \lll s$。旋转把每个比特向上移动$s$位，移出的比特从低位重新回到末端。一个四分之一轮函数取四个词$a, b, c, d$，并依次计算
$$ \begin{aligned} a &\leftarrow a + b, & d &\leftarrow (d \oplus a) \lll 16, & c &\leftarrow c + d, & b &\leftarrow (b \oplus c) \lll 12, \\ a &\leftarrow a + b, & d &\leftarrow (d \oplus a) \lll 8, & c &\leftarrow c + d, & b &\leftarrow (b \oplus c) \lll 7 . \end{aligned} $$ {#eq:symc-quarter}

::: example ex:symc-quarter (手工计算一个四分之一轮函数)
我们用十六进制数字书写这些词。取$a = \texttt{00000001}$和$b = c = d = 0$。前半部分依次得到$a = \texttt{00000001}$，然后$d = a \lll 16 = \texttt{00010000}$，然后$c = \texttt{00010000}$，以及$b = c \lll 12 = \texttt{10000000}$。后半部分从$a = \texttt{10000001}$开始。接着是$d \oplus a = \texttt{10010001}$，向上移动两位后是$d = \texttt{01000110}$。然后是$c = \texttt{00010000} + \texttt{01000110} = \texttt{01010110}$。最后是$b \oplus c = \texttt{11010110}$，旋转 7 位后得到$b = \texttt{80808808}$。

四分之一轮函数把四个零词变为四个零词。所以，输入中有一个比特改变，输出中就会有 14 个比特改变，而且分落在全部四个词中。在一项使用 20000 个随机状态的测试中，随机数中一个比特改变后，一轮之后状态平均改变 21 个比特，两轮之后改变 161 个比特，四轮之后改变 512 个比特中的一半。
:::

::: figure fig:symc-chacha {fig=c9-symc-chacha width=1.0}
ChaCha20 的状态。(a) 初始状态：四个常量词、八个密钥词、块的编号以及三个随机数词。(b) 列轮对每一列应用四分之一轮函数。(c) 对角轮对每一条碎对角线应用四分之一轮函数。同一色调的词经过同一个四分之一轮函数。
:::

::: algorithm alg:symc-chacha20 (ChaCha20 流密码)
1. 输入：一个 32 字节的密钥$k$，一个 12 字节的随机数$r$，一条至多$2^{38}$字节的消息$m$
2. 对每个块编号$j = 0, 1, 2, \ldots$，直到密码本长度达到$m$的长度：
3. $\quad$$S \leftarrow$@fig:symc-chacha 的 16 个词 (a)：常量$\texttt{61707865}$、$\texttt{3320646e}$、$\texttt{79622d32}$、$\texttt{6b206574}$，然后依次是$k$、$j$和$r$
4. $\quad$ $T \leftarrow S$
5. $\quad$重复 10 次：
6. $\quad\quad$对$T$的词$(0, 4, 8, 12)$、$(1, 5, 9, 13)$、$(2, 6, 10, 14)$、$(3, 7, 11, 15)$应用@eq:symc-quarter
7. $\quad\quad$对$T$的词$(0, 5, 10, 15)$、$(1, 6, 11, 12)$、$(2, 7, 8, 13)$、$(3, 4, 9, 14)$应用@eq:symc-quarter
8. $\quad$密码本接下来的 64 个字节是$S + T$的各个词，逐词模$2^{32}$相加
9. 返回$m$与密码本开头的异或
:::

字节转换为词时，最低字节放在最前面。10 次双轮就是名称中的 20 轮。

```go file=examples/C9/symmetric/chacha.go region=quarter
// Quarter mixes the four words a, b, c and d.
func Quarter(a, b, c, d uint32) (uint32, uint32, uint32, uint32) {
    a += b
    d = bits.RotateLeft32(d^a, 16)
    c += d
    b = bits.RotateLeft32(b^c, 12)
    a += b
    d = bits.RotateLeft32(d^a, 8)
    c += d
    b = bits.RotateLeft32(b^c, 7)
    return a, b, c, d
}
```

为什么是这些步骤？异或和旋转在$\mathbb{F}_2$上是线性的，而只用线性步骤构成的密码本会被线性代数攻破。模$2^{32}$的加法有进位，这些进位不是线性的。每一步都可以撤销，所以各轮是对状态的置换。这就是第 8 行要加上$S$的原因。敌手经常知道消息的一部分，因此知道密码本的一整块。如果没有最后那次加法，它就可以从这一块反向运行各轮，并从初始状态中读出密钥。

::: pitfall pit:symc-assumption (没有证明它是生成器)
没有人证明 ChaCha20 会给出伪随机的密码本。这是一个假设，也是实践中通常采用的假设。本章的证明从这类假设出发。它们表明，我们使用这个基本构件的方式不会引入新的弱点。
:::

::: check chk:symc-opening

2. @eq:symc-quarter对四个零词会得到什么，@alg:symc-chacha20的哪一行使状态远离这个输入？
3. Alice 把一天中的时间（以秒计）用作随机数。会出现什么问题？
:::
