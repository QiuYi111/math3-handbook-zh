---
title: 在算术中为序列编码
---

@prop:inc-derivation-check中的程序处理有限序列：公式的符号序列和树的节点序列。$\mathcal{L}_A$中的公式只谈论数，只用到$0$、$S$、$+$、$\cdot$和$<$。它没有表示$p_i^{a_i + 1}$中乘方的符号，也没有直接说“存在一个序列”的办法。哥德尔的$\beta$函数解决了这个问题。它用两个数编码任意长度的有限序列，并且只用$+$和$\cdot$来定义。

::: definition def:inc-beta (哥德尔的β函数)
**哥德尔的$\beta$函数**是函数$\beta : \mathbb{N}^3 \to \mathbb{N}$，它满足
$$ \beta(c, d, i) = \text{the remainder of } c \text{ divided by } 1 + (i + 1) d . $$
:::

::: lean def:inc-beta
:::

$\beta$的图像在$\mathfrak{N}$中由一个受限公式定义。下面的公式$B(c, d, i, w)$表示$w = \beta(c, d, i)$：
$$ w < S(S(i) \cdot d) \wedge \exists q < S(c) \; \bigl( c = q \cdot S(S(i) \cdot d) + w \bigr) . $$
由@prop:pa-delta-zero-absolute可知，$\mathsf{Q}$能判定$B$的每个数字实例。

::: theorem thm:inc-beta (β 引理)
对于每一个有限的自然数序列$a_0, a_1, \dots, a_k$，都存在$c, d \in \mathbb{N}$，使得对每个$i \leq k$都有$\beta(c, d, i) = a_i$。
:::

::: proof
设$s$是$k, a_0, \dots, a_k$中最大的数，并设$d = s!$。对每个$i \leq k$取$m_i = 1 + (i + 1) d$。

首先，各$m_i$两两互素。设$i < j \leq k$，并假设素数$p$同时整除$m_i$和$m_j$。那么$p$整除
$$ (j + 1) m_i - (i + 1) m_j = (j + 1) - (i + 1) = j - i . $$
所以$p \leq j - i \leq k \leq s$，且$p$整除$s! = d$。但$p$整除$m_i = 1 + (i + 1) d$，所以$p$整除$1$，这是错的。

其次，对每个$i$都有$a_i \leq s \leq d < m_i$。由中国剩余定理（@thm:chinese-remainder），应用$k$次，可得$c$，使得对每个$i \leq k$都有$c \equiv a_i \pmod{m_i}$。由于$0 \leq a_i < m_i$，$c$除以$m_i$的余数是$a_i$，即$\beta(c, d, i) = a_i$。
:::

::: lean thm:inc-beta
:::

证明的$d$通常远大于实际需要。对于序列$3, 1, 4, 1, 5$，证明需要$s = 5$和$d = 120$，以及模数$121, 241, 361, 481, 601$。但$d = 6$也适用：模数$7, 13, 19, 25, 31$两两互素且大于各项。@fig:inc-beta展示了解码过程。

::: figure fig:inc-beta {fig=f2-inc-beta width=0.95}
由两个数 $c = 763\,101$ 和 $d = 6$ 编码的序列 $3, 1, 4, 1, 5$。第 $i$ 项是 $c$ 除以 $1 + (i + 1) d$ 的余数，因此五个模数为 $7, 13, 19, 25, 31$。数 $c$ 是具有这些五个余数的最小数，由中国剩余定理求得。
:::

::: algorithm alg:inc-beta (β 函数的参数)
输入：一个序列$a_0, \dots, a_k$。输出：$c$和$d$，使得对每个$i \leq k$都有$\beta(c, d, i) = a_i$。

1. 设$s$为$k, a_0, \dots, a_k$中的最大值，且$d = s!$
2. 设$c = 0$和$M = 1$
3. 对$i = 0, 1, \dots, k$：令$m = 1 + (i + 1) d$；用$M$模$m$的逆元求$t < m$，使得$c + t M \equiv a_i \pmod{m}$；把$c$换成$c + t M$，把$M$换成$M m$
4. 返回 $c$ 和 $d$
:::

对$i$做完第3步后，数$c$对模$m_0, \dots, m_i$余数正确，且$M$是这些模数的乘积。逆元存在，是因为$M$与$m$互素。这就是把@thm:chinese-remainder的证明逐个模数做出来。

```go file=examples/F2/godel/beta.go region=beta

// FindBeta returns c and d with β(c, d, i) = a[i] for each i, as in the proof of Theorem thm:inc-beta. It takes
// d = s! for s the largest of k and the entries, where a has k + 1 entries, so that the moduli 1 + (i + 1)d are
// pairwise coprime and larger than the entries. Then the Chinese remainder theorem gives c below their product.
func FindBeta(a []int64) (c, d *big.Int) {
    s := int64(len(a) - 1)
    for _, x := range a {
        s = max(s, x)
    }
    d = big.NewInt(1)
    for j := int64(2); j <= s; j++ {
        d.Mul(d, big.NewInt(j))
    }
    c, M := big.NewInt(0), big.NewInt(1) // c solves the congruences for the entries so far, modulo M
    for i, x := range a {
        m := new(big.Int).Mul(big.NewInt(int64(i)+1), d)
        m.Add(m, big.NewInt(1))
        // Find c' = c + tM with c' ≡ x (mod m): t = (x − c)·M⁻¹ mod m.
        t := new(big.Int).Sub(big.NewInt(x), c)
        t.Mul(t, new(big.Int).ModInverse(M, m))
        t.Mod(t, m)
        c.Add(c, t.Mul(t, M))
        M.Mul(M, m)
    }
    return c, d
}
```

测试对每个长度不超过$3$、各项不超过$20$的序列，以及$3000$个长度为$4$到$6$的随机序列运行@alg:inc-beta，并用$\beta$检查每一项。

## 递归与加法、乘法

$\beta$引理让公式能说“存在具有这些性质的有限序列”。由递归定义的函数，其值是计算序列的最后一个值，所以它的图像可被定义。例如，$y = 2^x$在$\mathfrak{N}$中成立当且仅当存在序列$a_0, \dots, a_x$，使得$a_0 = 1$，对$i < x$有$a_{i + 1} = 2 a_i$，且$a_x = y$。由@thm:inc-beta，这当且仅当
$$ \exists c \, \exists d \; \Bigl( B(c, d, 0, \bar{1}) \wedge \forall i < x \; \exists w < S(c) \; \bigl( B(c, d, i, w) \wedge B(c, d, S(i), w + w) \bigr) \wedge B(c, d, x, y) \Bigr) $$
在$x$和$y$处成立。同样的方法定义了$p_i$、编码$\langle a_1, \dots, a_k \rangle$以及@prop:inc-derivation-check中程序的每一步。量词$\exists w$是有界的，因为$\beta(c, d, i) \leq c$。所以该公式形如$\exists c \, \exists d \; \theta$，其中$\theta$是有界的，并且在$\mathfrak{N}$中与一个$\Sigma_1$公式$\exists e \; \theta'$等价，其中$e$限制$c$和$d$的取值。@sec:inc-representable给出了接下来的结论。

::: check chk:inc-beta
1. 计算$\beta(100, 2, i)$，其中$i = 0, 1, 2, 3$。
2. 为什么@thm:inc-beta的证明需要$s \geq k$，而不是仅对每一个$i$使用$s \geq a_i$？
3. 写出一个在$\mathfrak{N}$中定义集合$\{(x, y) : y = x!\}$的公式，仿照$2^x$的公式的写法。
:::
