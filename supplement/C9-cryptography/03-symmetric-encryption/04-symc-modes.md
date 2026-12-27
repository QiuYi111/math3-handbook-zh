---
title: 工作模式
---

> 本节为节选，部分内容未收录。

AES 加密 16 个字节。一张照片有数百万个字节。第一个想法是把消息切成若干块$m_1, \ldots, m_\ell$，每块$n$比特，然后发送$E_k(m_1), \ldots, E_k(m_\ell)$。这种方式叫电子密码本模式，简称 ECB。它不做任何随机选择，因此根据@prop:symc-deterministic，它没有 CPA 安全性。这种危害很容易看出来。





::: figure fig:symc-modes {fig=c9-symc-modes width=1.0}
一张图片，以及 AES-128 在同一密钥下的两个密文。如果密文某像素的 16 个比特中第一个是 1，该像素就是暗的。
:::

缺陷不在 AES。一个完美的随机置换也会这样。我们需要一种规则，把分组密码变成用于长消息的密码，这就是工作模式。这种规则必须引入随机选择，并且必须确保每个块都让$E_k$遇到新的输入。

::: definition def:symc-cbc (密码分组链接)
令$E$为块长为$n$的分组密码。在**密码分组链接**（CBC 模式）中，由$\ell$个块$m_1, \ldots, m_\ell$组成的消息用一个新的均匀块$c_0 \leftarrow \{0, 1\}^n$加密，并且
$$ c_i = E_k(m_i \oplus c_{i-1}) \qquad (i = 1, \ldots, \ell) . $$ {#eq:symc-cbc}
密文是$c_0 \,\|\, c_1 \,\|\, \cdots \,\|\, c_\ell$，且$m_i = E_k^{-1}(c_i) \oplus c_{i-1}$。
:::

块$c_0$称为初始值。每个密文块充当下一消息块的随机掩码。计数器模式有另一个想法。它完全不把消息送入$E_k$，而是用$E_k$生成一个填充串（@fig:symc-cbc-ctr）。

::: definition def:symc-ctr (计数器模式)
令$E$为块长为$n$的分组密码，令$n = \nu + t$。在**计数器模式**（CTR 模式）中，由$\ell \le 2^t$个块组成的消息用一个新的随机数$N \leftarrow \{0, 1\}^\nu$加密，并且
$$ c_i = E_k(N \,\|\, \langle i - 1 \rangle) \oplus m_i \qquad (i = 1, \ldots, \ell) , $$ {#eq:symc-ctr}
其中$\langle j \rangle$是数$j$按$t$比特写出的形式。密文是$N \,\|\, c_1 \,\|\, \cdots \,\|\, c_\ell$。消息的最后一个块可能短于$n$比特。这时只使用最后一个填充串的开头部分。
:::

::: figure fig:symc-cbc-ctr {fig=c9-symc-cbc-ctr width=1.0}
三块消息的两种模式。在 (a) 中，每个块等待前一个块。在 (b) 中，各列互不依赖。
:::

使用 AES 的计数器模式常用$\nu = 96$和$t = 32$，因此一条消息最多可以有$2^{32}$个块，即 64 GiB。程序使用相同的规模。在 0 到 200 字节的随机消息上，它与 Go 库的结果一致。最后一个不完整的块不需要额外的行，因为函数`Xor`在较短的字末尾停止。

```go file=examples/C9/symmetric/modes.go region=modes
// CBC encrypts msg, whose length is a multiple of 16, by cipher block
// chaining. The block c0 must be random.
func CBC(key, c0 [16]byte, msg []byte) []byte {
    out, last := c0[:], c0
    for ; len(msg) > 0; msg = msg[16:] {
        last = Encrypt(key, [16]byte(Xor(last[:], msg[:16])))
        out = append(out, last[:]...)
    }
    return out
}

// CTR encrypts or decrypts msg in counter mode. The nonce must be new.
func CTR(key [16]byte, nonce [12]byte, msg []byte) []byte {
    var out []byte
    for i := 0; i < len(msg); i += 16 {
        x := binary.BigEndian.AppendUint32(nonce[:], uint32(i/16))
        pad := Encrypt(key, [16]byte(x))
        out = append(out, Xor(pad[:], msg[i:])...)
    }
    return out
}
```

## 这些模式保证什么

如果分组密码是伪随机置换，两种模式都是安全的。代价取决于文本的总量。在接下来的两个定理中，对手进行至多$q$对查询的游戏，消息$m_b^1, \ldots, m_b^q$合起来至多有$\sigma$个块。

::: theorem thm:symc-ctr (计数器模式的安全性)
令$E$为伪随机置换，令$\nu(\lambda) \ge \lambda$。那么带$E$的计数器模式具有 CPA 安全性。

精确形式：对每个对手$\mathcal{A}$，存在一个针对$E$的区分器$\mathcal{D}$，它运行$\mathcal{A}$一次，至多发出$\sigma$次查询，并满足
$$ \mathrm{Adv}(\mathcal{A}) \le \mathrm{Adv}(\mathcal{D}) + \frac{\sigma(\sigma - 1)}{2^{n+1}} + \frac{q(q-1)}{2^{\nu+1}} . $$ {#eq:symc-ctr-bound}
:::

::: proof
令$W$为$\mathcal{A}$获胜的事件。游戏 0 是带$q$对查询的游戏。在游戏 1 中，$\{0, 1\}^n$的一个均匀置换$P$代替$E_k$。区分器$\mathcal{D}$扮演挑战者，并用自己的预言机请求填充串，如同@thm:symc-prf-encryption的证明中那样。因此$\lvert \Pr_0[W] - \Pr_1[W] \rvert = \mathrm{Adv}(\mathcal{D})$。

在游戏 2 中，一个均匀函数$R$代替了$P$。挑战者至多需要$\sigma$个输入处的值。对于$R$，它可以为每个新输入独立地抽取一个均匀块。对于$P$，它做同样的事，但当抽到的块与先前的答案重复时，它会重新抽取，直到块是新的。因此，游戏 1 和游戏 2 一致，除非某个块在最初几次抽取中重复。这正是@ex:secd-repeats的情形，其中块长度为$n$位，而@eq:secd-repeats给出了第二项。

在游戏 3 中，每个块都会得到一个全新的均匀填充串。游戏 2 和游戏 3 一致，除非$R$的两个输入相等。同一条消息的两个输入具有不同的计数器。不同消息的两个输入只有在随机数相等时才可能相等，而这发生在某对消息上的概率至多为$q(q-1)/2^{\nu+1}$。现在@lem:secd-difference给出了第三项。在游戏 3 中，密文与$b$无关，因此$\Pr_3[W] = \frac12$。

如果$\mathcal{A}$是高效的，那么$q$和$\sigma$至多是$\lambda$的多项式。由于$n \ge \nu \ge \lambda$，这三项都是可忽略的。
:::

使用随机数 $0, 1, 2, \ldots$ 的发送方从不重复随机数，因此第三项为 0。那么，发送方必须记住最后一个随机数，断电之后也必须记住。

::: theorem thm:symc-cbc (密码分组链接的安全性)
设$E$是块长为$n(\lambda) \ge \lambda$的伪随机置换。那么，使用$E$的 CBC 模式具有 CPA 安全性。

精确形式：对每个对手$\mathcal{A}$，存在一个针对$E$的区分器$\mathcal{D}$，它运行$\mathcal{A}$一次，至多发出$\sigma$次查询，并满足
$$ \mathrm{Adv}(\mathcal{A}) \le \mathrm{Adv}(\mathcal{D}) + \frac{\sigma(\sigma - 1)}{2^{n}} . $$ {#eq:symc-cbc-bound}
:::

::: proof
游戏 0、1 和 2 与之前相同，从游戏 0 到游戏 2 的步骤代价为$\mathrm{Adv}(\mathcal{D}) + \sigma(\sigma-1)/2^{n+1}$。在游戏 3 中，以$i \ge 1$为输入的每个块$c_i$都是一个全新的均匀字，无论输入是什么。于是$\mathcal{A}$只看到均匀独立的分组，并且$\Pr_3[W] = \frac12$。

游戏 2 和游戏 3 一致，直到$R$的两个输入相等。我们来界定该事件在游戏 3 中的概率。按游戏中的顺序给所有消息的所有块编号。输入编号$j$是$x_j = m \oplus c$，其中$m$是消息块，$c$是它之前的密文块，或者是初始值。$\mathcal{A}$在看到这段密文的任何部分之前就选定了$m$。因此，$c$是均匀的，并且与$m$独立。它还与每个$i < j$对应的$x_i$独立，因为$x_i$只依赖于在$c$之前抽取的字。因此$\Pr[x_i = x_j] = 2^{-n}$。至多有$\sigma(\sigma-1)/2$对$i < j$，所以该事件的概率至多为$\sigma(\sigma-1)/2^{n+1}$。根据@lem:secd-difference，这就是最后一步的代价。所有代价之和为@eq:symc-cbc-bound。渐近结论如前面所述。
:::

该证明说明了初始值为什么必须是随机的。如果$\mathcal{A}$能预测$c_0$，它就可以选择$m_1$，使得$m_1 \oplus c_0$是一个旧的输入。@exr:symc-cbc-iv将其转化为攻击。因此，对 CBC 模式来说，用计数器作初始值是错误的，尽管它对计数器模式是正确的。这类模式的第一类证明见 [@bellare1997]。

## 块的大小

阶为$\sigma^2 / 2^n$的项确实存在。当同一密钥下 CBC 密文的两个块$c_i = c_j$相等时，它们的输入也相等，因为$E_k$是置换。所以
$$ m_i \oplus m_j = c_{i-1} \oplus c_{j-1} , $$ {#eq:symc-cbc-collision}
于是敌手读出两个消息块的异或。根据@prop:birthday，在大约$2^{n/2}$个块之后，这种情况是必然会发生的。

::: example ex:symc-sizes (64 位分组和 128 位分组)
像 DES 这样较旧的分组密码有$n = 64$。在$\sigma = 2^{32}$个块之后，重复的概率约为$1 - e^{-1/2} \approx 0.39$。这相当于$2^{32} \cdot 8$字节，即 32 GiB。一条每秒$10^9$位的线路不到五分钟就能传完这些数据。

对于$n = 128$的 AES，取$\sigma = 2^{48}$个块，即$2^{52}$字节，也就是 4 PiB。@eq:symc-cbc-bound的最后一项低于$2^{96 - 128} = 2^{-32}$。
:::

所以密钥有有效期，并且按块数来衡量。发送方必须在远少于$2^{n/2}$个块之前就更换新密钥。

::: remark rem:symc-which-mode (应该选哪种模式？)
计数器模式只需要$E_k$，从不需要$E_k^{-1}$。它的块可以由许多处理器同时计算，并且不读其他块就能读取第 1000 个块。它也不需要填充。CBC 加密必须一个块接一个块地进行。另一方面，随机数只要重复一次，就会严重破坏计数器模式，因为两条消息随后共用同一个填充串（@exr:symc-ctr-repeat）。CBC 模式中初始值重复，只会暴露两条消息开头有多长的部分相同。较新的系统大多使用计数器模式，并结合第 4 章的身份验证。
:::

::: check chk:symc-modes
1. CBC 密文的块$c_2$在传输途中有一位被改动。接收方会弄错哪些消息块？
2. 为什么 CBC 密文可以由许多处理器同时解密，却不能用这种方式加密？
3. 一个密钥在计数器模式下使用$\nu = 96$个随机位，用于$2^{32}$条消息。用 2 的幂来界定@eq:symc-ctr-bound的最后一项。
:::
