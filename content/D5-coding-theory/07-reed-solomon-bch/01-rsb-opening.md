---
title: 多项式的码
---

两点确定一条直线，$k$个点确定一个次数小于$k$的多项式。如果发送图上多于$k$个点，就有冗余，图形能容忍一些错误。

::: example ex:rsb-f13 (三次曲线上的两个错误)
@fig:rsb-opening中的多项式是$\mathbb{F}_{13}$（即$f = x^3 + 3x^2 + 1$）上的多项式。它在$1, 2, \dots, 12$处的值为
$$ 5, \ 8, \ 3, \ 9, \ 6, \ 0, \ 10, \ 3, \ 11, \ 1, \ 5, \ 3 . $$
接收方在$x = 4$处收到2而不是9，在$x = 9$处收到6而不是11。三次多项式$f$与12个接收值中的10个一致。另一个次数至多为3的多项式至多在3个点上与$f$一致。所以它至多与接收值中的$3 + 2 = 5$个一致，$f$是唯一合适的候选。
:::

## 选定点处的值

::: definition def:rsb-evaluation (求值码)
设$\alpha_1, \dots, \alpha_n$是$\mathbb{F}_q$中互不相同的元素，设$L$是$\mathbb{F}_q[x]$的一个子空间。$L$在这些点上的**求值码**是
$$ \{ (f(\alpha_1), f(\alpha_2), \dots, f(\alpha_n)) : f \in L \} \subseteq \mathbb{F}_q^n . $$
:::

::: lean def:rsb-evaluation
:::

这些点互不相同，所以$n \le q$。0也可以作为点。映射$f \mapsto (f(\alpha_1), \dots, f(\alpha_n))$是线性的，所以求值码是线性码。对次数小于$n$的所有多项式构成的空间，由插值可知该码是$\mathbb{F}_q^n$：每个字恰好属于一个次数小于$n$的插值多项式（@prop:dual-lagrange）。所以每个长度为$n \le q$的线性码都是求值码。好的码来自对$L$的好选择。

本章中，“次数小于$k$”包括多项式0。

::: algorithm alg:rsb-encode (通过求值进行编码)
1. 点 $\alpha_1, \dots, \alpha_n$，非零乘数 $v_1, \dots, v_n$ 和一条消息 $m_0, \dots, m_{k-1}$
2. 对于$i = 1, \dots, n$：
3. 设$y \leftarrow 0$，然后对$j = k - 1, \dots, 0$令$y \leftarrow y \alpha_i + m_j$。
4. $c_i \leftarrow v_i y$
5. 输出：$c$
:::

::: lean alg:rsb-encode
:::

这些乘数出现在第7.2节，这里它们都是1。第3步是霍纳法则。函数`Encode`在`examples/D5/rs`中，在$\mathbb{F}_q$中最多使用$kn$次加法和$(k + 1) n$次乘法。

::: check chk:rsb-opening
1. 一个次数不超过1的$\mathbb{F}_5$上的多项式，在$1, 2, 3$处的值为$4, 2, 0$。求它在4处的值。
2. 在@ex:rsb-f13中，同一个论证允许多少个错误值？
3. 哪个码是常数多项式在$n$个点上的求值码？
:::
