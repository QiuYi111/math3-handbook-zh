---
title: 「λ-可定义函数」
---

本节证明：λ项在数字上计算的函数就是部分递归函数。对元组$n = (n_1, \dots, n_k)$，我们用$F c_n$表示$F c_{n_1} \cdots c_{n_k}$。

::: definition def:lcalc-definable (λ-可定义函数)
部分函数$f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$是**λ-可定义的**，当且仅当存在一个闭项$F$，使得对每个$n \in \mathbb{N}^k$：

1. 如果 $f(n) = m$，那么 $F c_n =_\beta c_m$；
2. 若$f(n)$无定义，则$F c_n$没有β-标准形。
:::

::: lean def:lcalc-definable
:::

$\lambda x_1 \cdots x_j.\, (\lambda u.\, M) N R_1 \cdots R_l$的*头归约项*是$(\lambda u.\, M) N$。它是最左 outermost 的最外层归约项，对另一个归约项走一步后，它仍是头归约项。

::: lemma lem:lcalc-head (头步) {lean="none: the proof is long and is left to a later pass"}
若$P \twoheadrightarrow_\beta \lambda x y.\, y$，则正常序把$P A B$变为$B$。
:::

::: proof
取从$P$到$\lambda x y.\, y$的标准归约。每一步都收缩头归约项，只要还有头归约项；否则该归约项会保留到最后，而$\lambda x y.\, y$就不含归约项。项$\lambda x_1 \cdots x_j.\, z R_1 \cdots R_l$只能归约成形状相同的项。所以头步把$P$变为$\lambda x y.\, y$。

我们证明：若头步把$P$变为$\lambda x_1 \cdots x_j.\, x_j$，则头步也把$P A_1 \cdots A_j$变为$A_j$。证明对步数和$j$作归纳。零步时，$j$步头步得到$A_j$。若$P$不是抽象项，它的头归约项就是$P A_1 \cdots A_j$的头归约项。若$P = \lambda x_1.\, P_1$，则走$P A_1 \cdots A_j$步到$P_1[A_1/x_1]\, A_2 \cdots A_j$。$P_1$的每个头步，由@prop:lcalc-substitution对应于$P_1[A_1/x_1]$的一个头步，因此可用归纳法。正常序走的都是头步，引理得证。
:::

::: proposition prop:lcalc-recursive-definable (递归函数是λ-可定义的) {lean="none: the proof needs the arithmetic on numerals and the predecessor, which this library has not stated yet"}
每个部分递归函数都是λ-可定义的。
:::

::: proof
*第一步：原始递归函数。* 我们对@def:prec-primitive-recursive作归纳，证明每个原始递归函数$f$都有一个闭项$F$，使对所有$n$，有$F c_n =_\beta c_{f(n)}$。零函数是$\lambda x.\, c_0$，后继是$\mathsf{succ}$，投影$\operatorname{proj}^k_i$是$\lambda x_1 \cdots x_k.\, x_i$。对复合函数$g \circ (f_1, \dots, f_l)$，取$\lambda x.\, G (F_1 x) \cdots (F_l x)$，其中$x$代表$x_1, \dots, x_k$。对由$h(x, 0) = f(x)$和$h(x, y + 1) = g(x, y, h(x, y))$给出的$h$，像前驱函数那样对有序对迭代：
$$ H = \lambda x y.\, \mathsf{snd}\, \bigl( y\, (\lambda p.\, \mathsf{pair}\, (\mathsf{succ}\, (\mathsf{fst}\, p))\, (G x (\mathsf{fst}\, p) (\mathsf{snd}\, p)))\, (\mathsf{pair}\, c_0 (F x)) \bigr). $$
对$y$归纳可得：迭代$y$次的结果β等于$\mathsf{pair}\, c_y\, c_{h(x, y)}$，所以$H c_x c_y =_\beta c_{h(x, y)}$。当没有$x$时，又由$h(0) = a$，取$c_a$作为$F x$。

*第二步：一次搜索。* 设$f$是部分递归函数。由@prop:murec-one-mu，存在原始递归函数$g$和$u$，使$f(x) \simeq u(\mu s \, [\, g(x, s) = 0 \,])$。设$G$和$U$是第一步中给它们的项，并令
$$ Q_x = \lambda h s.\, \mathsf{if}\, (\mathsf{iszero}\, (G x s))\, (U s)\, (h\, (\mathsf{succ}\, s)), \qquad F = \lambda x.\, \Theta\, Q_x\, c_0, $$ {#eq:lcalc-search}
其中$\Theta$由@prop:lcalc-y-combinator给出。由@prop:lcalc-y-combinator可得$\Theta Q_x S =_\beta \mathsf{if}\, (\mathsf{iszero}\, (G x S))\, (U S)\, (\Theta Q_x (\mathsf{succ}\, S))$。若$s_0$是使$g(x, s) = 0$成立的最小$s$，则对$s \le s_0$归纳可得$F c_x =_\beta \Theta Q_x c_s$，因此$F c_x =_\beta U c_{s_0} =_\beta c_{f(x)}$。

若不存在这样的$s$，则依正常顺序从$\Theta Q_x S$开始，经由$S =_\beta c_s$。其头部步骤展开为$\Theta$、$Q_x$、$\mathsf{if}$和$\mathsf{iszero}$，最终到达$P\, (U S)\, (\Theta Q_x (\mathsf{succ}\, S))$，并经由$P = G x S\, (\lambda z.\, \mathsf{false})\, \mathsf{true}$。如同$g(x, s) \ne 0$，$P \twoheadrightarrow_\beta \mathsf{false}$依据@thm:lcalc-unique-normal-form的第三部分，因此正常顺序继续至$\Theta Q_x (\mathsf{succ}\, S)$，由@lem:lcalc-head完成。它永远不会终止，所以$F c_x$在@thm:lcalc-standardization下无正常形式。
:::

::: theorem thm:lcalc-equivalence (λ-可定义等价于部分递归) {lean="none: the proof needs that recursive functions are lambda definable and a coding of terms, which this library has not stated yet"}
部分函数$f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$是λ-可定义的，当且仅当它是部分递归的。所以λ-可定义函数就是第1章的可计算函数。
:::

::: proof
一个方向是@prop:lcalc-recursive-definable。另一方向，设$F$定义$f$。用@prop:prec-coding的序列编码来编码德布鲁因项：索引$i$编码为$\operatorname{code}(0, i)$，$\lambda M$编码为$\operatorname{code}(1, \ulcorner M \urcorner)$，$M N$编码为$\operatorname{code}(2, \ulcorner M \urcorner, \ulcorner N \urcorner)$。各部分编码更小，所以由值递归（@prop:prec-course-of-values），正常序步骤、标准形判定和$n \mapsto \ulcorner c_n \urcorner$都是原始递归的。在绑定器下，代入会把被替换的索引的深度提高$k$。因此它一次算出所有$k \le \ulcorner M \urcorner$的结果列表，而以$N$为固定参数。细节从略。

设$r(n, s)$是从$F c_n$出发走$s$步正常序后到达的项的编码；若更早到达标准形，则取该标准形的编码。它对$s$作原始递归，所以是原始递归的。设$\operatorname{val}(z)$为满足$z = \ulcorner c_m \urcorner$时的数$m$（由有界搜索求得），否则为$0$。于是
$$ f(n) \simeq \operatorname{val}\bigl( r(n, \mu s \, [\, r(n, s) \text{ is in normal form} \,]) \bigr). $$
若$f(n) = m$，则正常序到达$c_m$，搜索在此停止。若$f(n)$无定义，则$F c_n$没有标准形，搜索永不停止。由@thm:murec-equivalence，这些函数就是可计算函数。
:::

该定理补全@fig:lcalc-opening。

::: check chk:lcalc-equivalence
1. 给出一个λ-定义的一元空函数的闭合表达式。
2. 写出步骤1中$H$项对应$h(x, 0) = x$和$h(x, y + 1) = h(x, y) + 1$的表达式，并说明它定义了哪个函数。
:::
