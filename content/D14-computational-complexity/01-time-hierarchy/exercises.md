---
title: 练习
---

::: exercise exr:tihi-copy {level=1}
一台如@def:tihi-machine所述的机器会在输出带上写出词$xx$。请描述这样一台机器，并对长度为$n$的输入精确计算它的步数。一台机器至少需要多少步？
:::

::: exercise exr:tihi-cube {level=1}
不使用@prop:tihi-constructible，直接证明$n^3$是时间可构造的，且当$n \leq 1$时其值为$n + 1$。当$n = 1000$时，说明这些数各有多少位数字。
:::

::: exercise exr:tihi-square-cube {level=1}
证明 $\mathrm{DTIME}(n^2) \neq \mathrm{DTIME}(n^3)$。你检验 @thm:tihi-time-hierarchy 中哪些假设？
:::

::: exercise exr:tihi-p-closed {level=1}
设 $A, B \in \mathrm{P}$。用本章的机器证明 $A$的补集与 $A \cup B$的并集属于 $\mathrm{P}$。同样地，证明 $\mathrm{DTIME}(T)$属于任意 $T$。
:::

::: exercise exr:tihi-composition {level=2}
设$S$和$T$为时间可构造的。证明$T(S(n))$是时间可构造的。
:::

::: exercise exr:tihi-to-and-fro {level=2}
一个$M$读写头左右交替移动，共走$T$步。

1. 证明具有区段的模拟器在其轨道上移动$2T$个符号。
2. 更一般地，设头从未偏离其起始位置超过$2^q$个单元格。证明在区段$q$之后的各区段永远不会改变，且最多有$2(q + 1)T$个符号移动，按@ex:tihi-zones中的方式计数。将头与其起始位置的距离与数值$e_i$进行比较。
:::

::: exercise exr:tihi-p-not-fixed {level=2}
证明对每个$k \geq 1$都有$\mathrm{P} \neq \mathrm{DTIME}(n^k)$。为什么这并不能说明$\mathrm{P}$与$\mathrm{NP}$的关系？
:::

::: exercise exr:tihi-e-exp {level=2}
证明 $\mathrm{E} \neq \mathrm{EXP}$。
:::

::: exercise exr:tihi-e-not-closed {level=2}
证明$\mathrm{E}$对$\le_p$不封闭：存在集合$A \le_p B$，使得$B \in \mathrm{E}$且$A \notin \mathrm{E}$。请使用@exr:tihi-e-exp中的一个集合并进行填充。
:::

::: exercise exr:tihi-np-e {level=2}
证明 $\mathrm{NP} \neq \mathrm{E}$。你的证明是否表明某个类包含一个不属于另一个类的集合？
:::

::: exercise exr:tihi-exp-hard {level=2}
设$K$为任意一个 EXP 完全集。证明$K \notin \mathrm{P}$。再进一步证明：存在一个依赖于$K$的实数$a > 0$，使得$K \notin \mathrm{DTIME}(2^{n^a})$。
:::

::: exercise exr:tihi-np-fixed {level=2}
假设$\mathrm{NP} \subseteq \mathrm{DTIME}(n^{10})$。证明$\mathrm{P} \neq \mathrm{NP}$。因此，只靠一个上界就可以分离这两个类。
:::

::: exercise exr:tihi-one-tape-speedup {level=3}
设$M$是一台 F5 中的单带机，输入写在它的带上。它在至多$T(n)$步内判定$A$，且$T(n) \geq n + 1$。设$\varepsilon > 0$。证明一台单带机在至多$\varepsilon (T(n) + n^2) + O(n)$步内判定$A$。其中$n^2$这一项从何而来？它为什么没有出现在@thm:tihi-speedup中？
:::

::: exercise exr:tihi-not-constructible {level=3}
设$t$是@thm:tihi-gap对$r(m) = m \, 2^m$给出的函数。证明$t$是可计算的，但不是时间可构造的。请使用@eq:tihi-gap-classes。
:::

::: exercise exr:tihi-cook-padding {level=3 source=cook1973a}
证明$\mathrm{NTIME}(n^2) \neq \mathrm{NTIME}(n^3)$采用Cook的方法，不依赖@thm:tihi-ntime-hierarchy。假设两个复杂度类相等。设$D_0$为所有满足非确定性机器$N_x$在至多$|x|^3$步内不接受$x$的字符串$x$的集合。

1. 证明确定性机器在时间$2^{O(n^3)}$内决定$D_0$。
2. 对词$\alpha$和$x$，设$z(\alpha, x, N)$为长度为$N$的词$\langle \langle \alpha, x \rangle, 1^j \rangle$。设$R$是作用在$z(\alpha, x, N)$上的如下机器。如果$N \geq 2^{|x|^4}$成立，它不做任何猜测，直接判定是否有$x \in D_0$。否则，它在$z(\alpha, x, 2N)$上模拟$N_\alpha$。以上所有步骤总共限时$N^3$步。证明$R$判定一个集合$B \in \mathrm{NTIME}(n^3)$。在第一种情况生效之前，长度最多翻倍多少次？
3. 由假设，机器$N_\beta$在时间$O(n^2)$内判定$B$。证明对所有足够长的$x$和所有$N$，$x \in D_0$当且仅当$z(\beta, x, N) \in B$。由此推出$D_0 \in \mathrm{NTIME}(n^2)$，并找出矛盾。
:::

::: exercise exr:tihi-crossing {level=4 source=hartmanis1968}
证明@thm:tihi-regular。设$M$是一台有$q$个状态、能在一卷带上判定$A$的机器，其运行时间为$T(n) = o(n \log n)$。

1. 设$w = w_1 w_2 w_3$，其中$w_1, w_2 \neq \varepsilon$。又设$w$在$w_2$两端的交叉序列相等。证明$M$在$w_1 w_3$上的输出相同，并且$w_2$以外的所有其他边界都保持其交叉序列。
2. 假设存在交叉序列任意长的词。对每个数$K$，取一个最短的词$w$，使得其中某个交叉序列的长度至少为$K$。证明$w$中每个字母右侧的$n$个边界上，每个交叉序列最多出现两次。由此推出与$T(n) = o(n \log n)$矛盾。
3. 因此，存在某个$K$，使得所有交叉序列的长度至多为$K$。对词$u$，考虑所有满足$uv \in A$的词$v$所构成的集合。证明这样的集合只有有限多个，且$A$是正则的。
:::

::: exercise exr:tihi-random-walk {level=2 compute=true}
让$M$的读写头每轮以概率$\frac12$向左或向右移动；每轮的移动都是随机且相互独立的。使用包`examples/D14/zones`统计在$2^{10}$、$2^{13}$、$2^{16}$和$2^{19}$轮中移动的符号数，并与读写头沿单一方向移动$2^m$轮所需的每轮$m + 2$个符号作比较。解释为什么平均值不随轮数的增加而增长。
:::

::: exercise exr:tihi-lean {level=2 lean=true}
设$e(0), e(1), e(2), \dots$是可判定数集的列表，由一个可计算的二元函数给出。在 Lean 中用对角论证证明：存在一个可判定集合不在该列表中。

```lean
import Mathlib.Computability.Partrec

theorem diagonal (e : ℕ → ℕ → Bool) (he : Computable₂ e) :
    ∃ d : ℕ → Bool, Computable d ∧ ∀ i, d ≠ e i := by
  sorry
```
:::
