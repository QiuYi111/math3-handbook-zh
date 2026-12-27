---
title: 补全所保持的内容
---

## 值与剩余类

设$K$是一个具有绝对值的域，其完备化为$\hat K$。由@lem:padl-completion可知，运算与绝对值可通过极限扩展至$\hat K$，且$\hat K$是一个域，在其中$K$是稠密的。我们也将绝对值的扩展记为$\lvert x \rvert$。

完备化可能带来很大变化。带通常绝对值的$\mathbb{Q}$的值群是可数的正有理数群，而它的完备化$\mathbb{R}$的值群是所有正数的群。在非阿基米德情形下，不会出现新的值，也不会出现新的剩余类。

::: proposition prop:lcmp-invariants (完备化后的值群与剩余域) {lean="none: Mathlib has the completion of a valued field, but not its value group and its residue field"}
设$K$的绝对值是非阿基米德的。

1. $\hat K$与$K$有相同的值群：对每个满足$x \neq 0$的$x \in \hat K$，以及每个满足$\lvert x - a \rvert < \lvert x \rvert$的$a \in K$，都有$\lvert a \rvert = \lvert x \rvert$。
2. $\mathcal{O}_{\hat K}$是$\mathcal{O}_K$在$\hat K$中的闭包，且$\mathfrak{m}_{\hat K}$是$\mathfrak{m}_K$的闭包。
3. 包含映射$\mathcal{O}_K \to \mathcal{O}_{\hat K}$给出剩余域的同构。对每个满足$c \neq 0$的$c \in \mathcal{O}_K$，它给出一个同构$\mathcal{O}_K/c\mathcal{O}_K \cong \mathcal{O}_{\hat K}/c\mathcal{O}_{\hat K}$。
:::

::: proof
1. 由于$K$稠密，存在满足$\lvert x - a \rvert < \lvert x \rvert$的$a \in K$。那么$a = x - (x - a)$是一个各项绝对值不同的和，所以由@eq:padl-isosceles得$\lvert a \rvert = \lvert x \rvert$。

2. 满足$\lvert x \rvert \leq 1$的$x \in \hat K$的集合是闭集，满足$\lvert x \rvert < 1$的集合也是闭集（@prop:labs-discs）。反过来，设$x \in \hat K$，并设$a_n \in K$满足$a_n \to x$。对于$x \neq 0$，部分 1 给出对所有足够大的$n$都有$\lvert a_n \rvert = \lvert x \rvert$。对于$x = 0$，对所有足够大的$n$都有$\lvert a_n \rvert < 1$。所以$\mathcal{O}_{\hat K}$中的元素是$\mathcal{O}_K$中元素的极限，对$\mathfrak{m}_{\hat K}$和$\mathfrak{m}_K$也同样成立。

3. 一个元素$a \in \mathcal{O}_K$在$\mathcal{O}_{\hat K}/c\mathcal{O}_{\hat K}$中映为0，当且仅当$\lvert a \rvert \leq \lvert c \rvert$，此时$\frac ac \in \mathcal{O}_K$。因此，从$\mathcal{O}_K/c\mathcal{O}_K$出发的映射是单射。设$x \in \mathcal{O}_{\hat K}$，并选择$a \in K$，满足$\lvert x - a \rvert \leq \lvert c \rvert$。则$\lvert a \rvert \leq 1$，且$x - a \in c\mathcal{O}_{\hat K}$。因此该映射是满射。对于剩余域，用$<1$代替$\leq \lvert c \rvert$。
:::

特别地，如果$K$有离散赋值，其一致化元为$\pi$，那么$\hat K$有离散赋值，且$\pi$也是$\hat K$的一致化元。数5是$\mathbb{Q}$在5进绝对值下的一致化元，也是$\mathbb{Q}_5$的一致化元。@fig:lcmp-completion比较这两个域。完备化填补了$v$每一层的空缺，但不增加新的层次。

::: figure fig:lcmp-completion {fig=t5-lcmp-completion width=0.95}
（a）$\mathbb{Q}$采用 5-进赋值，（b）为其完备化 $\mathbb{Q}_5$。每一行代表一个$v$的层级，每个方框对应四种单位类之一，乘以$5^v$。在$\mathbb{Q}$中，每个方框包含一个可数稠密集，其中标出四个元素。完备化具有相同的行和相同的方框，且方框是满的。
:::

::: example ex:lcmp-same-level (一个元素及其近似值)
设$x \in \mathbb{Q}_7$是$x^2 = 2$的根，其数字为@eq:lcmp-root-two。则$x - 3$的数字为$0, 1, 2, 6, \ldots$，因此$\lvert x - 3 \rvert = \frac17$。整数10、108、2166更接近$x$。它们与3的差都是$7u$，其中$u$是单位，所以$\lvert 10 - 3 \rvert = \lvert 108 - 3 \rvert = \lvert 2166 - 3 \rvert = \frac17$。与3的距离不趋近其极限$\frac17$。它从第一步起就等于该极限。
:::

## 映射到完备域

一个完备化是柯西序列类的集合。下一个命题让我们能在已知的域中识别它。

::: proposition prop:lcmp-extension (嵌入的扩展)
设$K$和$L$为带有绝对值的域，且$L$是完备的。设$\sigma \colon K \to L$为域的同态，且对所有$x \in K$有$\lvert \sigma(x) \rvert = \lvert x \rvert$。则存在唯一一个连续映射$\hat\sigma \colon \hat K \to L$，它扩展了$\sigma$。这是一个域的同态，且满足$\lvert \hat\sigma(x) \rvert = \lvert x \rvert$，其像为$\sigma(K)$在$L$中的闭包。
:::

::: proof
映射$\sigma$保持距离，因为$\lvert \sigma(x) - \sigma(y) \rvert = \lvert \sigma(x - y) \rvert = \lvert x - y \rvert$。所以它是均匀连续的，且@thm:cmpl-extension恰好给出一个均匀连续的延拓$\hat\sigma$，对$K$中的每一序列$a_n \to x$都有$\hat\sigma(x) = \lim \sigma(a_n)$。两个连续延拓在稠密集$K$上一致，因此处处一致。

设$a_n \to x$和$b_n \to y$。则$a_n + b_n \to x + y$和$a_nb_n \to xy$，且$L$的运算连续。所以$\hat\sigma(x + y) = \hat\sigma(x) + \hat\sigma(y)$和$\hat\sigma(xy) = \hat\sigma(x)\hat\sigma(y)$。另外，$\hat\sigma(1) = 1$和$\lvert \hat\sigma(x) \rvert = \lim \lvert a_n \rvert = \lvert x \rvert$成立。

由构造，像位于$\sigma(K)$的闭包内。由于$\hat\sigma$保持距离，像是完备空间，因此在$L$中是闭的。它包含$\sigma(K)$，所以就是整个闭包。
:::

::: lean prop:lcmp-extension
:::

::: corollary cor:lcmp-recognize (如何识别一个完备化) {lean="none: the proof is long and is left to a later pass"}
设$L$为完备域，$K$为稠密子域，带有$L$的绝对值。则包含映射延拓为保持绝对值的同构$\hat K \cong L$。
:::

::: proof
由@prop:lcmp-extension，包含映射延拓为$\hat K \to L$，其像是$K$的闭包，即$L$。该映射是单射，因为每个域同态都是单射。
:::

将$K$的绝对值$\lvert x \rvert$换成满足$s > 0$的$\lvert x \rvert^s$，前提是它确实是绝对值。柯西序列及其极限保持不变。因此完备化作为带拓扑的域归属于该素点。对于$K$的素点$v$，我们记其完备化为$K_v$。

::: example ex:lcmp-gaussian ($\mathbb{Q}(i)$在$\mathbb{Q}_5$中的两个嵌入)
由亨泽尔引理，多项式$x^2 + 1$在$\mathbb{Q}_5$中有两个根。一个是$\iota \equiv 2 \pmod 5$，另一个是$-\iota \equiv 3$。它们给出两个同态$\sigma, \tau \colon \mathbb{Q}(i) \to \mathbb{Q}_5$，满足$\sigma(i) = \iota$和$\tau(i) = -\iota$，从而在$\mathbb{Q}(i)$上给出两个绝对值$\lvert \sigma(x) \rvert_5$和$\lvert \tau(x) \rvert_5$。这两个绝对值不等价。对于$x = 2 - i$，有$\sigma(x) = 2 - \iota \equiv 0$和$\tau(x) = 2 + \iota \equiv 4 \pmod 5$。因此第一个值小于1，第二个值是1。

两者的像都包含稠密集$\mathbb{Q}$。由@cor:lcmp-recognize，$\mathbb{Q}(i)$的完备化在两种情况下都是$\mathbb{Q}_5$。这两个素点有同构的完备化，但它们来自到同一域的两个不同映射。
:::

::: pitfall pit:lcmp-abstract (域的嵌入并不足够)
@prop:lcmp-extension需要$\lvert \sigma(x) \rvert = \lvert x \rvert$，或者至少需要$\sigma$连续。包含映射$\mathbb{Q} \to \mathbb{R}$是域同态，且$\mathbb{R}$是完备的。但$\mathbb{Q}$上取5进绝对值时，它不能延拓为连续映射$\mathbb{Q}_5 \to \mathbb{R}$。在$\mathbb{Q}_5$中，$5^n$趋于0，而它们的像不趋于0。
:::

::: check chk:lcmp-completion
1. 设 $x \in \mathbb{Q}_5$ 与 $\lvert x - 50 \rvert \leq \frac{1}{125}$。求 $\lvert x \rvert$。
2. 当$K = \mathbb{Q}$取3进绝对值时，$\mathcal{O}_K/9\mathcal{O}_K$有多少个元素？
3. $\mathbb{Q}(\sqrt 2)$在延拓7进绝对值的某个绝对值下的完备化，是否等于$\mathbb{Q}_7$？使用@sec:lcmp-opening。
:::
