---
title: 五个状态就足够了
---

一台机器按固定顺序读取$x$的各个字母，其中一些字母会被读取多次。在两次读取之间，它只保存少量信息：一个取自$w$的状态。对于固定的$w$，它能计算多少内容？用$w = 2$可以求出奇偶性。多数函数似乎需要一个计数器，因此大约需要$\log n$位。

::: definition def:ckts-branching (分支程序) {lean="none: Mathlib has no branching programs"}
一个有$n$个输入、*宽度*为$w$、*长度*为$\ell$的**分支程序**（*branching program*）是一列$\ell$条*指令*$(v_t, g_t, h_t)$，以及一个集合$F \subseteq \{1, \dots, w\}$。这里，$v_t$是输入$x_1, \dots, x_n$之一或常量，$g_t$和$h_t$是从$\{1, \dots, w\}$到自身的函数。程序从状态$1$开始。在第$t$步，如果$v_t = 1$，它将状态$a$变为$g_t(a)$；如果$v_t = 0$，则变为$h_t(a)$。在最后一步之后，若状态属于$F$，则程序*接受*$x$。
:::

对于奇偶性，取$w = 2$，每个输入对应一条指令：在$g_t$时交换$1$和$2$，在$h_t$时保持$F = \{2\}$不变。

## 记住“且”的乘积

现在设所有$g_t$和$h_t$都是$\{1, 2, 3, 4, 5\}$上的置换。我们把置换的乘积从左到右书写：$pq$表示先做$p$，再做$q$。这正是程序运行的顺序。对于固定的$x$，程序是一串置换的乘积。我们用$e$表示恒等置换，用$(1\,2\,3\,4\,5)$表示把$1 \to 2 \to 3 \to 4 \to 5 \to 1$的*5-循环*。

::: definition def:ckts-computes (用循环计算) {lean="none: Mathlib has no branching programs"}
设$\sigma$是一个5-循环。若一个由置换构成的指令列表的乘积对每个满足$f(x) = 1$的$x$等于$\sigma$，且对每个满足$f(x) = 0$的$x$等于$e$，则称该列表*以$\sigma$计算布尔函数$f$*。
:::

设$P$以$p$计算$f$，$Q$以$q$计算$g$。设$P'$和$Q'$分别以$p^{-1}$和$q^{-1}$计算相同的函数。则列表$P \, Q \, P' \, Q'$的乘积为
$$ p \, q \, p^{-1} q^{-1} \text{ if } f(x) = g(x) = 1 , \qquad \text{and } e \text{ otherwise} , $$ {#eq:ckts-and}
因为$p p^{-1} = q q^{-1} = e$。因此，若*交换子*$p \, q \, p^{-1} q^{-1}$又是5-循环，它计算$f \wedge g$。

::: lemma lem:ckts-commutator (每一个5循环都是5循环的交换子。) {lean="none: a finite check, done by the program"}
设$\alpha = (1\,2\,3\,4\,5)$，$\beta = (1\,3\,5\,4\,2)$。则$\alpha \beta \alpha^{-1} \beta^{-1} = (1\,3\,2\,5\,4)$。对每个5-循环$\sigma$，都存在5-循环$p$和$q$满足$p \, q \, p^{-1} q^{-1} = \sigma$。
:::

::: proof
我们依次追踪每个点经过$\alpha$、$\beta$、$\alpha^{-1}$和$\beta^{-1}$的变化：
$$ 1 \to 2 \to 1 \to 5 \to 3 , \qquad 3 \to 4 \to 2 \to 1 \to 2 , \qquad 2 \to 3 \to 5 \to 4 \to 5 , $$
$$ 5 \to 1 \to 3 \to 2 \to 4 , \qquad 4 \to 5 \to 4 \to 3 \to 1 . $$
所以乘积为$\gamma = (1\,3\,2\,5\,4)$。设$\sigma = (s_1\,s_2\,s_3\,s_4\,s_5)$，并设$\theta$为满足$1 \to s_1$、$3 \to s_2$、$2 \to s_3$、$5 \to s_4$、$4 \to s_5$的置换。则$\theta^{-1} \gamma \theta = \sigma$。令$p = \theta^{-1} \alpha \theta$，$q = \theta^{-1} \beta \theta$。它们又都是5-循环，其中每个点都通过$\theta$改名。在$p \, q \, p^{-1} q^{-1}$中，所有内因子$\theta \theta^{-1}$相消，剩下$\theta^{-1} \gamma \theta = \sigma$。
:::

5-循环是偶置换。因此，$p$、$q$以及所有乘积都属于由$60$个偶排列组成的*交错群*$A_5$。置换$\theta$可能是奇置换，但它不会出现在程序中。

## Barrington的定理

::: theorem thm:ckts-barrington (巴林顿) {lean="none: Mathlib has no branching programs"}
设$C$是一个深度为$D$的电路，其中没有类型为$\oplus$或$\leftrightarrow$的门。对每个5-循环$\sigma$，都存在一个至多含$4^D$条指令的列表，其中的置换属于$A_5$，能以$\sigma$计算$C$。特别地，$C$有一个宽度为$5$、长度至多为$4^D$的分支程序。
:::

这就是**巴林顿定理**[@barrington1989]。宽度与电路无关。

::: proof
对$D$进行归纳，我们一次证明：对于深度至多为$D$的节点，关于所有5-循环$\sigma$的论断都成立。

*深度$0$。* 该节点是一个输入或常量$v$。一条指令$(v, \sigma, e)$即可计算它。

*否定。* 设某个列表以$\sigma^{-1}$计算$f$。在其最后一条指令$(v, g, h)$中，将$g$替换为$g \sigma$，将$h$替换为$h \sigma$。乘积$\sigma^{-1}$变为$e$，乘积$e$变为$\sigma$。因此，新列表以$\neg f$计算$\sigma$，且长度不变。

*深度为$D \geq 1$的门。* 若该门不同时依赖两个节点，则它是常量，或是某个节点的值或其否定。此时结论由前面的情形得出。否则，它的类型是$8$个函数$a' \wedge b'$和$\neg (a' \wedge b')$之一，其中$a'$是$a$或$\neg a$，$b'$是$b$或$\neg b$。另外两个同时依赖两个比特的函数是$\oplus$和$\leftrightarrow$，我们已将它们排除。从@lem:ckts-commutator中取$p$和$q$。由归纳假设及取否定的步骤，$a'$和$b'$分别可用$p$、$q$和$p^{-1}$、$q^{-1}$，由长度至多为$4^{D-1}$的列表计算。由@eq:ckts-and，四个列表合在一起以$\sigma$计算$a' \wedge b'$，至多使用$4 \cdot 4^{D-1} = 4^D$条指令。对于$\neg (a' \wedge b')$，对$\sigma^{-1}$做同样的操作并取否定。

*分支程序。* 如果最后的状态不是$1$，则接受。这是对的，因为$\sigma$会移动点$1$，而$e$不会。
:::

门$\oplus$或$\leftrightarrow$是一个深度为$2$、含另外三个门的电路，例如$a \oplus b = (a \wedge \neg b) \vee (\neg a \wedge b)$。因此，一个包含所有类型门的深度为$D$的电路，其程序长度至多为$4^{2D} = 16^D$。

代码中的函数`Program`遵循上述证明。一个门由其节点数量及其真值表给出，而`both`将四个列表连接起来。

```go file=examples/D14/circuits/barrington.go region=program
// Program returns instructions whose product is s if the wire w is 1, and One if w is 0. Here s
// is a 5-cycle. No gate may be Xor or Iff.
func (c *Circuit) Program(w int, s Perm) []Step {
    if w < 2+c.N { // a constant or an input
        return []Step{{w, s, One}}
    }
    g := c.Gates[w-2-c.N]
    for i := range 4 {
        a, b := i >= 2, i%2 == 1 // the place i of the table of the gate
        switch g.Op {
        case 1 << i: // 1 only at (a, b)
            return c.both(g, a, b, s)
        case 15 ^ 1<<i: // 0 only at (a, b)
            return negate(c.both(g, a, b, s.Inverse()), s)
        }
    }
    switch g.Op { // the function depends on at most one of its bits
    case 0, 15:
        return c.Program(int(g.Op&1), s)
    case 0b1100, 0b0011:
        return c.literal(g.A, g.Op == 0b1100, s)
    case 0b1010, 0b0101:
        return c.literal(g.B, g.Op == 0b1010, s)
    }
    panic("circuits: replace the gates Xor and Iff first")
}

// both gives s if the wires of g have the values a and b, and One if not.
func (c *Circuit) both(g Gate, a, b bool, s Perm) []Step {
    t := Conjugator(Gamma, s)
    p, q := Alpha.Conjugate(t), Beta.Conjugate(t) // the commutator of p and q is s
    return slices.Concat(c.literal(g.A, a, p), c.literal(g.B, b, q),
        c.literal(g.A, a, p.Inverse()), c.literal(g.B, b, q.Inverse()))
}
```

::: example ex:ckts-barrington (“且”门的四条指令)
当$\sigma = (1\,3\,2\,5\,4)$时，门$x \wedge y$给出程序：*
$$ (x, \alpha, e) , \quad (y, \beta, e) , \quad (x, \alpha^{-1}, e) , \quad (y, \beta^{-1}, e) . $$
@fig:ckts-barrington跟踪五个标记。当$x = y = 1$时，标记$1$最终到达$3$。当$x = 1$或$y = 0$时，只有$\alpha$和$\alpha^{-1}$起作用，每个标记都会回到原处。

深度为$6$、不含门$\oplus$和$\leftrightarrow$的电路，至多给出$4^6 = 4096$条指令。对于深度为$6$、由门$\wedge$和$\vee$构成的完全树，该构造恰好给出这个数。宽度为$2^{6}$的程序本可以存储更多内容，但这里$5$个状态就足够了。
:::

::: figure fig:ckts-barrington {fig=d14-ckts-barrington width=0.95}
$x \wedge y$的程序。左边是$x = y = 1$，标记按循环$(1\,3\,2\,5\,4)$的顺序结束。右边是$x = 1$和$y = 0$，所有标记都回到原处。
:::

::: corollary cor:ckts-width-five (固定宽度与小深度) {lean="none: Mathlib has no branching programs"}
对于一个集合$A \subseteq \{0, 1\}^*$，下列条件等价。

1. $A$由一族深度为$O(\log n)$的电路判定。
2. $A$由宽度为$5$、长度为多项式的分支程序判定，每个$n$对应一个。
3. 对某个$w$，$A$由宽度为$w$、长度为多项式的分支程序判定，每个$n$对应一个。
:::

::: proof
从1到2：对于深度$D \leq c \log n + c$，长度最多为$16^D \leq 16^c n^{4c}$，且满足$n \geq 1$。从2到3无需证明。从3到1：用$w^2$位编码一个从$\{1, \dots, w\}$到自身的函数，每条指令依赖一个位。两个函数的组合构成一个固定大小的电路，而平衡树可以将$\ell$个函数在深度$O(1 + \log \ell)$内组合。
:::

同样，大多数$n$位具有宽度为$5$且长度为多项式的程序。要看到深度$O(\log n)$是足够的，只需统计一下“1”的数量。一个常数深度的块将三个数字转化为两个，其和相同：$a \oplus b \oplus c$的各位数字和进位。经过$O(\log n)$层这样的块后，剩下两个具有$O(\log n)$位数字的数。可以将它们相加，并将结果与$\frac n2$在深度$O(\log n)$处进行比较。该程序无需计数器。信息被分散在一个长乘积中。

::: check chk:ckts-barrington
1. 哪一列能计算出$x \vee y$并使用$\sigma = (1\,3\,2\,5\,4)$？它有多长？
2. 计算 $\beta \alpha \beta^{-1} \alpha^{-1}$。它与 $\gamma$有何关系？
3. 证明在哪里用到了该命题对所有5-循环$\sigma$同时成立？
:::
