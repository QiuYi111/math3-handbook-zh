---
title: 计数电路
---

有$2^{2^n}$个$n$变量的布尔函数。门数较少的电路描述很短，所以这样的电路要少得多。C. E. 香农在1949年得出结论[@shannon1949a]：大多数函数需要很多门。

## 大多数函数都很难

::: theorem thm:ckts-shannon (香农) {lean="none: Mathlib has no Boolean circuits; @exr:ckts-lean proves the abstract count"}
设$n \geq 6$。超过一半的$n$变量布尔函数的规模大于$\dfrac{2^n}{2n}$。
:::

::: proof
设$S = \lfloor 2^n / (2n) \rfloor$，所以$S \geq 5$。规模至多为$S$的函数也有一个恰好有$S$个门的电路，其输出是最后一个门。为了看出这一点，删去输出门之后的所有门，再在输出之前放上未被用到的门。如果输出是常量或输入，就让最后一个门复制它。

第$i$个门有$16$种可能的类型，它的两个节点中的每一个都是$2 + n + (i - 1) = n + 1 + i$个节点之一。所以规模至多为$S$的函数个数至多为
$$ N(n, S) = \prod_{i=1}^{S} 16 \, (n + 1 + i)^2 . $$ {#eq:ckts-count}
对于$n \geq 6$我们有$n + 1 \leq \frac{7}{64} 2^n$和$S \leq \frac{1}{12} 2^n$，所以$n + 1 + S < \frac15 2^n$。@eq:ckts-count的每一个因数都小于$16 \cdot 2^{2n} / 25 < 2^{2n - 0.6}$。所以
$$ \log N(n, S) \leq \frac{2^n}{2n} (2n - 0.6) = 2^n - 0.3 \cdot \frac{2^n}{n} \leq 2^n - 3.2 , $$
因为 $2^n / n \geq 64 / 6$。所以 $N(n, S)$ 小于 $2^{2^n}$ 的一半。
:::

::: example ex:ckts-count (六个变量和一百)
对于$n = 6$，定理的界限是$64 / 12$，所以$S = 5$。然后$N(6, 5) = 9\,471\,369\,255\,321\,600 \approx 9.5 \cdot 10^{15}$。这是$8, 9, 10, 11, 12$和$16^5$平方的乘积。共有$2^{64} \approx 1.8 \cdot 10^{19}$个函数。因此，少于一个函数在$1900$中具有五个门的电路。对于六个门，计数无结果，因为$N(6, 6) \approx 2.6 \cdot 10^{19}$大于$2^{64}$。

对于 $n = 100$，大多数函数需要的门数量超过 $2^{100} / 200 > 6 \cdot 10^{27}$。一个包含所有值的表格仅具有 $200$ 倍的条目数量。@fig:ckts-count 显示了 $n = 10$ 的两个数值。
:::

::: figure fig:ckts-count {fig=d14-ckts-count width=0.8}
$\log N(10, s)$的数量用于$s$个门对$\log 2^{2^{10}} = 1024$进行对抗。对于$s = \lfloor 2^{10} / 20 \rfloor = 51$而言，计数远低于临界线。从$s = 70$开始，计数大于函数的数量。
:::

## 每个函数都有一个接近这个大小的电路。

一个函数最多由$2^n$个项构成，每一项对应一个$x$并带有$f(x) = 1$。该电路最多包含约$n 2^n$个门。可以节省因子$n^2$。

::: proposition prop:ckts-upper (所有函数的上界) {lean="none: Mathlib has no Boolean circuits"}
每个$n \geq 1$变量的布尔函数的最大规模为$13 \cdot 2^n / n$。
:::

::: proof
其想法是，先计算少数变量的全部函数，然后多次使用它们。

对于$n = 1$，一个门就够了，对于$n = 3$，四个门就够了（@sec:ckts-opening）。设$n = 2$或$n \geq 4$，设$k \geq 0$为具有$\frac n4 < 2^k \leq \frac n2$的整数。

*所有$x_1, \dots, x_k$函数的函数。* 从常量和变量开始，只要新增一个门会得到一个新的$x_1, \dots, x_k$函数，就添加该门。 每个函数都有对应的电路，因此只有当所有$2^{2^k}$函数都出现时，这个过程才会停止。 这个过程所需门的数量少于$2^{2^k} \leq 2^{n/2}$个。

*选择。*对于$(x_{k+1}, \dots, x_n)$的每个取值$2^{n-k}$，函数$f$成为已存在的$x_1, \dots, x_k$的函数。变量$x_n$通过具有三个选通门的$(x_n \wedge a) \vee (\neg x_n \wedge b)$在两个值$a$与$b$之间进行选择。具有$2^{n-k} - 1$个此类选择的完全二叉树给出$f(x)$。这需要少于$3 \cdot 2^{n-k} < 12 \cdot 2^n / n$个选通门。

对于$n = 2$和对于$n \geq 4$我们有$n \leq 2^{n/2}$，所以$2^{n/2} \leq 2^n / n$。和小于$13 \cdot 2^n / n$。
:::

O. B. Lupanov 找到了最佳常数@lupanov1958。

::: theorem thm:ckts-lupanov (卢帕诺夫) {lean="none: stated only; Mathlib has no Boolean circuits"}
存在数$\varepsilon_n$，满足$\varepsilon_n \to 0$，使得每个$n \geq 1$元布尔函数的规模至多为$(1 + \varepsilon_n) \, 2^n / n$。
:::

我们仅描述思路。把$f$的值写成一个表格，有$2^k$行对应$(x_1, \dots, x_k)$，有$2^{n-k}$列对应其余的变量，其中$k = \lceil 3 \log n \rceil$。把各行切成每段$s = \lceil n - 5 \log n \rceil$行的条带。在每一段中，每一列只有$2^s$种模式之一。因此，对每一段和每一种模式，$x_1, \dots, x_k$中的一个回路就足以处理所有具有该模式的列。剩下的门电路说明哪些列具有哪种模式。每一段和每一列各需一个或门$\vee$，总共约$\frac{2^k}{s} \cdot 2^{n-k} \approx \frac{2^n}{n}$个。其余部分只需$O(2^n / n^2)$个门电路。

::: example ex:ckts-lupanov (四个变量的条带)
令$f(x) = 1$，当且仅当$(2x_1 + x_2) + (2x_3 + x_4)$为质数。表格的行是$0011$、$0110$、$1101$和$1010$（@fig:ckts-lupanov）。取每两行为一个条带。在下层条带中，列$01$和列$11$具有相同的模式：$1$在第$0$行之上。该模式代表第$x_1 = 1$行、$x_2 = 0$列，这两列合起来就是条件$x_4 = 1$。所以$f$的这一部分是$(x_1 \wedge \neg x_2) \wedge x_4$，两列只需付一次费用。
:::

::: figure fig:ckts-lupanov {fig=d14-ckts-lupanov width=0.7}
函数@ex:ckts-lupanov的表格被切成两个条带。在下层条带中，有两列具有相同的模式。
:::

## 所有规模都会出现

::: theorem thm:ckts-size-hierarchy (规模层级) {lean="none: Mathlib has no Boolean circuits"}
设$n \geq 1$，并设$S_n$为$n$元布尔函数的最大规模。对每个满足$0 \leq s < S_n$的整数$s$，都存在一个$n$元函数$f$，其规模大于$s$且不超过$s + n$。
:::

::: proof
设$h$是一个规模为$S_n$的函数。从规模为$0$的常数$0$开始，依次把$0$改为$1$，直到得到$h$。若$f$在点$a$处发生变化，新函数就是$f \vee m$，其中$m$仅在$a$处取值为$1$。函数$m$是$n$个变量或其否定的合取。否定项属于后面的门。所以$m$与最后一个$\vee$合起来，比$f$最多多需$n$个门。

大小在每一步最多增长$n$。取这个序列中大小超过$s$的第一个函数，前一个函数的大小至多为$s$，因此这个函数的大小至多为$s + n$。
:::

## 一个我们可以具体写出的函数

由@thm:ckts-shannon可知，难函数处处存在，但计数法不能指出具体的一个。对于一个依赖于其全部$n$个变量的函数，$n - 1$个门是必需的（@exr:ckts-all-variables）。要证明$\mathrm{P} \neq \mathrm{NP}$，@cor:ckts-lower-bound的证明需要在$\mathrm{NP}$中找到一个集合，其规模比每个多项式增长得都快。

J. Li 和 T. Yang 于 2022 年证明，某个可在多项式时间内计算的函数需要$3.1 \, n - o(n)$个门@liyang2022。这是一个常数乘以$n$，而该推论要求超过每个多项式。在一份 2026 年 10 月 25 日发布、截至 2026 年 12 月 25 日未经同行评审的手稿中，OpenAI 声称给出了一种算法，求解$\mathrm{3SAT}$的$n$个变量所需时间为$2^{o(n)}$@openai2026an。据称，这给出了$\mathrm{E}$中的一个集合，该集合配有一个$\mathrm{NP}$中的预言机，对每个常数$c$和无穷多个$n$，都需要超过$c \, n$个门。

::: check chk:ckts-counting
1. @thm:ckts-shannon的证明在哪里用到了“输出是最后一个门”这一条件？
2. @prop:ckts-upper的证明对$n = 20$取哪个整数$k$？比较$2^{2^k}$与$2^{n-k}$。
3. 由@sec:ckts-opening可知$S_3 = 4$。@thm:ckts-size-hierarchy对$n = 3$和$s = 3$说明了什么？
:::
