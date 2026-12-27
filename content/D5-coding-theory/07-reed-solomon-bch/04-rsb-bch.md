---
title: BCH码
---

第7.3节的证明用到了一串连续的零。不论在哪个域上，只要给出这样一串零，每个循环码就都能得到一个距离下界。

## 由连续零点得到的界限

::: theorem thm:rsb-bch-bound (BCH界)
设 $\gcd(n, q) = 1$，并设 $\alpha$ 是 $\mathbb{F}_q$ 的扩域中阶为 $n$ 的元素。设 $C \ne \{0\}$ 是 $\mathbb{F}_q$ 上长度为 $n$ 的循环码，其（相对于 $\alpha$ 的）定义集为 $T$。若 $T$ 包含连续的 $\delta - 1$ 个指数
$$ b, \ b + 1, \ \dots, \ b + \delta - 2 \pmod n $$
（其中 $b \in \mathbb{Z}$，$\delta$ 满足 $2 \le \delta \le n$），则 $C$ 的最小距离至少为 $\delta$。
:::

::: lean thm:rsb-bch-bound
:::

这就是**BCH界**。这一串零可以从 $n - 1$ 一直连到0。

::: proof
假设码字 $c \ne 0$ 的权重为 $w \le \delta - 1$，其非零元位于位置 $i_1, \dots, i_w$。令 $X_r = \alpha^{i_r}$。这些元素互不相同且非零。由 @thm:cycc-zeros，对 $0 \le s \le \delta - 2$ 有 $c(\alpha^{b+s}) = 0$。取这些方程中的前 $w$ 个：
$$ \sum_{r=1}^{w} c_{i_r} X_r^b \, X_r^s = 0 \qquad (s = 0, 1, \dots, w - 1) . $$ {#eq:rsb-bch-system}
这是关于$c_{i_r} X_r^b$的线性方程组，其矩阵是一个范德蒙德矩阵。由@prop:rsb-vandermonde可知它可逆。因此对所有$r$有$c_{i_r} X_r^b = 0$和$c_{i_r} = 0$，矛盾。
:::

::: example ex:rsb-golay-bound (戈莱码)
长度为 @prop:cycc-golay-cyclic 的循环戈莱码，其模23的定义集为 $T = \{1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18\}$。这一串 $1, 2, 3, 4$ 给出 $d \ge 5$，正如第6章所预告的。真值是7，平方根界（@thm:cycc-square-root）证明了 $d \ge 7$。所以最长的一串零并不总能给出真实距离。
:::

## 具有设计距离的码

现在从这一串零出发。包含它的最小定义集给出最大的码。

::: definition def:rsb-bch (BCH码)
设 $\gcd(n, q) = 1$，设 $\alpha$ 是 $\mathbb{F}_q$ 的扩域中阶为 $n$ 的元素，并设 $2 \le \delta \le n$ 和 $b \in \mathbb{Z}$。长度为 $n$、在 $\mathbb{F}_q$ 上、**设计距离**为 $\delta$、起点为 $b$ 的**BCH码**，是定义集如下的循环码：
$$ T = K_b \cup K_{b+1} \cup \dots \cup K_{b + \delta - 2} . $$ {#eq:rsb-bch-set}
这里 $K_s$ 是 $q$ 模 $n$、包含 $s$ 的循环陪集。
:::

::: lean def:rsb-bch
:::

如果不指定起点，则 $b = 1$。在这种情况下 $0 \notin T$，因为陪集只有是 $\{0\}$ 时才包含0。所以该码包含码字 $11 \cdots 1$，且不是 $\{0\}$。设计距离属于构造，而不属于码本身。$\delta$ 的两个不同取值可以给出同一个码，最小距离也可以大于 $\delta$。该界说明 $d \ge \delta$。

当 $q - 1 = n$ 时，每个陪集只有一个元素；由 @thm:rsb-cyclic-rs，设计距离为 $\delta$ 的 BCH 码就是 $\operatorname{RS}_q[n, n - \delta + 1]$，其中 $q \ge 3$。

::: proposition prop:rsb-bch-dimension (BCH码的维数) {lean="none: rests on thm:cycc-zeros"}
设 $m$ 是 $q$ 模 $n$ 的阶。设计距离为 $\delta$ 的 BCH 码，维数至少为 $n - m(\delta - 1)$。当 $q = 2$、$b = 1$、$\delta = 2t + 1 \le n$ 时，维数至少为 $n - mt$。
:::

::: proof
由 @thm:cycc-zeros，维数为 $n - |T|$；每个陪集至多有 $m$ 个元素（由 @prop:ffc-coset-degree）。这就得到第一个结论。当 $q = 2$ 时，有 $K_{2i} = K_i$。所以偶数次幂不增加任何东西，而 $T = K_1 \cup K_3 \cup \dots \cup K_{2t-1}$ 是 $t$ 个陪集的并。
:::

如果这个界是负数或0，它什么也不说明。

::: algorithm alg:rsb-bch (BCH码的生成多项式)
1. 输入：$q$，阶为 $n$ 的元素 $\alpha$，起点 $b$，设计距离 $\delta$
2. $T \leftarrow \varnothing$ 和 $g \leftarrow 1$
3. 对于$i = b, b + 1, \dots, b + \delta - 2$，若$i \bmod n \notin T$：
4. $g \leftarrow g \, M_i$，其中 $M_i$ 是 $\alpha^i$ 在 $\mathbb{F}_q$ 上的极小多项式
5. $T \leftarrow T \cup K_i$
6. $T$ 和 $g$
:::

该程序中，域包含 $\alpha$，`MinPoly` 是第5章中的函数。

```go file=examples/D5/rs/rs.go region=bch
g = gf.Poly{1}
for i := b; i <= b+delta-2; i++ {
    s := i % n
    if slices.Contains(zeros, s) {
        continue // a conjugate of an earlier zero
    }
    g = f.PolyMul(g, f.MinPoly(f.Pow(alpha, s), q))
    for j := s; !slices.Contains(zeros, j); j = j * q % n {
        zeros = append(zeros, j)
    }
}
```

## 长度 15 和 31

取 $q = 2$ 和 $n = 15$，其中 $\alpha \in \mathbb{F}_{16}$ 取自 @ex:ffld-f16。陪集为 $K_1 = \{1, 2, 4, 8\}$、$K_3 = \{3, 6, 9, 12\}$、$K_5 = \{5, 10\}$ 和 $K_7 = \{7, 11, 13, 14\}$，还有 $K_0 = \{0\}$。@fig:rsb-bch 展示了其中三个陪集的并。

::: figure fig:rsb-bch {fig=d5-rsb-bch width=1}
长度为15的二元 BCH 码在 $\delta = 3$、$5$、$7$ 时的定义集。实心点是 $T$ 中的指数。弧线标出构造所要求的一串 $1, \dots, \delta - 1$。
:::

::: example ex:rsb-fifteen (三个长度为15的码)
当 $\delta = 3$ 时，需要指数1和2。它们都在 $K_1$ 中，所以维数为 $15 - 4 = 11$，下面的命题表明这是汉明码。当 $\delta = 5$ 时，需要指数1到4。它们都在 $K_1 \cup K_3$ 中，所以维数为 $15 - 8 = 7$。程序求得
$$ g = 1 + x^4 + x^6 + x^7 + x^8 . $$
该界给出 $d \ge 5$，而 $g$ 是权重为5的码字。所以这是一个 $[15, 7, 5]$ 码。当 $\delta = 7$ 时，再加入 $K_5$。维数为5，而 $g = 1 + x + x^2 + x^4 + x^5 + x^8 + x^{10}$ 的权重为7。所以这是一个 $[15, 5, 7]$ 码。当长度为15且 $d = 5$ 时，汉明界至多允许270个码字，而第一个码有128个。
:::

::: proposition prop:rsb-hamming-bch (汉明码是BCH码) {lean="none: rests on prop:cycc-hamming-cyclic"}
设$m \ge 2$和$n = 2^m - 1$，且设$\alpha$生成$\mathbb{F}_{2^m}^\times$。长度为$n$、设计距离为3的二元BCH码等价于$\operatorname{Ham}(m, 2)$。
:::

::: proof
定义集是 $K_1 \cup K_2 = K_1$。这是 @prop:cycc-hamming-cyclic 中的码。
:::

下表列出了长度为31、设计距离为奇数 $\delta = 2t + 1$ 的二元 BCH 码。偶数 $\delta$ 给出与 $\delta + 1$ 相同的码，因为新指数 $\delta$ 位于 $K_{\delta/2}$ 中。程序遍历了所有码字（至多 $2^{26}$ 个），求出了真实的最小距离 $d$。

| $\delta$ | $k$ | $n - mt$ | $d$ |
| --- | --- | --- | --- |
| 3 | 26 | 26 | 3 |
| 5 | 21 | 21 | 5 |
| 7 | 16 | 16 | 7 |
| 9 | 11 | 11 | 11 |
| 11 | 11 | 6 | 11 |
| 13 | 6 | 1 | 15 |
| 15 | 6 | $-4$ | 15 |
| 17 到 31 | 1 | 负数 | 31 |

当 $\delta = 9$ 时，指数为1到8。陪集 $K_5 = \{5, 10, 20, 9, 18\}$ 还包含9和10，所以这一串的长度为10。该码与 $\delta = 11$ 时相同。当 $\delta = 5$ 时，得到 $[31, 21, 5]$ 码，它有10个校验位，可纠正两个错误。

::: check chk:rsb-bch
1. 长度为15的二元循环码的定义集为$\{0\} \cup K_1$。BCH界给出的距离是多少？
2. 求长度为63、设计距离为 $\delta = 5$ 的二元 BCH 码的维数。陪集 $K_3$ 模63有6个元素。
3. 为什么 @thm:rsb-bch-bound 需要 $C \ne \{0\}$？对于哪个循环码，$T$ 包含 $n$ 个连续的指数？
:::
