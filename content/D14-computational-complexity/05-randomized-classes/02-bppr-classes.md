---
title: 会抛硬币的机器
---

非确定性机器有两个转移函数，每一步都可以选用其中之一（@def:tihi-ntime）。现在由硬币来选。机器本身不变，只是我们用一种新的方式来计数接受路径。

::: definition def:bppr-machine (概率机器) {lean="none: Mathlib has no machines that toss coins"}
**概率图灵机**是有两个转移函数$\delta_0$和$\delta_1$的机器。在第$i$步之前，它抛一枚均匀的硬币，得到结果$r_i \in \{0, 1\}$，并使用$\delta_{r_i}$。各次抛掷相互独立。如果存在多项式$p$，使得对每个输入$x$和每种硬币序列，它至多经过$p(|x|)$步就停机，则称该机器*在多项式时间内运行*。

对于这样的机器$M$、长度为$n$的输入$x$以及一个词$r \in \{0, 1\}^{p(n)}$，设$M(x, r)$表示机器$M$在输入$x$上、硬币串为$r$时的回答。如果机器$M$提前停机，就不会用到$r$剩下的部分。我们规定
$$ \Pr[M(x) \text{ accepts}] = \frac{\bigl| \{ r \in \{0, 1\}^{p(n)} : M(x, r) \text{ accepts} \} \bigr|}{2^{p(n)}} . $$ {#eq:bppr-count}
:::

因此所有路径抛的硬币数相同，概率就是词的计数。换成更大的多项式$p$得到的数不变，因为每个词$r$的扩展个数相同。在某一步若$\delta_0 = \delta_1$，硬币就没有作用。在其他步骤上，我们说机器*抛硬币*。

关于这个模型的三点说明：

- 硬币在运行过程中落下。需要再次使用的结果必须写在工作带上。
- 在固定时间内，无法以恰好$\frac13$的概率从三样东西中选一样，因为$2^p$不是$3$的倍数。所以我们以$t$次抛掷从$2^t$个数中选一个。
- 固定$r$后，机器就是确定性的。一台纸带上已有$x$和$r$的确定性机器，能在多项式时间内计算$M(x, r)$。

## 五个类

一台会出错的机器“判定一个集合”是什么意思？有几种回答，每种回答对应一个类。

::: definition def:bppr-classes (随机类) {lean="none: Mathlib has no classes defined by coins"}
设$A \subseteq \{0, 1\}^*$。在每种情况下，$M$都是一台在多项式时间内运行的概率机器，并且条件对*每一个*输入$x$都成立。

1. $A$属于**类RP**，如果存在一台$M$，使得当$x \in A$时$\Pr[M(x) \text{ accepts}] \geq \frac12$，而当$x \notin A$时$\Pr[M(x) \text{ accepts}] = 0$。$\mathrm{coRP}$类包含$\mathrm{RP}$中各集合的补集。
2. $A$属于**类BPP**，如果存在一台$M$，使得当$x \in A$时$\Pr[M(x) \text{ accepts}] \geq \frac23$，而当$x \notin A$时$\Pr[M(x) \text{ accepts}] \leq \frac13$。
3. $A$属于**类ZPP**，如果存在一台$M$，它多一个终止状态“?”，并且满足两条性质：它从不拒绝满足$x \in A$的输入，也从不接受满足$x \notin A$的输入；它以至多$\frac12$的概率回答“?”。
4. $A$属于**类PP**，如果存在一台$M$，使得$x \in A$当且仅当$\Pr[M(x) \text{ accepts}] > \frac12$。
:::

这些字母分别代表*随机*（R）、*有界误差、概率*（BP）、*零误差、概率*（ZP）和*多项式时间*（最后的 P）。这些类出自 J. Gill 的论文 [@gill1977]。@fig:bppr-errors给出了这些条件。

::: figure fig:bppr-errors {fig=d14-bppr-errors width=0.95}
四类中回答“接受”的硬币词所占比例。上面一栏是允许$x \in A$取的值，下面一栏是允许$x \notin A$取的值。对于$\mathrm{BPP}$，两栏之间有空隙。对于$\mathrm{PP}$，两栏在$\frac12$处相接，而这个值属于$x \notin A$。
:::

::: example ex:bppr-members (两个集合)
由满足$AB = C$的整数矩阵三元组$\langle A, B, C \rangle$组成的集合属于$\mathrm{coRP}$。Freivalds 检验总是接受该集合中的成员，并且对其他任何三元组，以至少$\frac12$的概率拒绝它。

有完美匹配的图的集合属于$\mathrm{RP}$。设$G$有$n$个顶点。机器取满足$2^t \geq 2n$的最小$t$，并用试除法找出一个大小为$O(n)$的素数$q \geq 2^t$。然后，它用从$0$到$2^t - 1$的随机值运行@alg:gmx-tutte-test。回答“是”时总是正确的。由@thm:gmx-schwartz-zippel，回答“否”时出错的概率至多为$\frac{n}{2^t} \leq \frac12$。
:::

由通常的乘积算法和 J. Edmonds 的一个算法可知，这两个集合也都在$\mathrm{P}$中。一个著名的例子是素数集合。1977年，R. Solovay 和 V. Strassen 找到了一个检验，说明它属于$\mathrm{coRP}$[@solovay1977]。2004年，M. Agrawal、N. Kayal 和 N. Saxena 证明了它属于$\mathrm{P}$[@agrawal2004]。

::: pitfall pit:bppr-average (对输入取平均)
误差界对每个输入都成立，概率只来自抛硬币。一个对$99$个输入中的$100$个都给出正确答案的确定性程序，在这种意义下没有小的误差。对每个输入，它的误差是$0$或$1$，而对某些输入，误差是$1$。重复运行也无济于事。
:::

## 完全没有错误

$\mathrm{ZPP}$中的机器从不出错，但可能给不出答案。这个类还有第二种看法：答案总会给出，而且总是正确的，但所需时间取决于硬币。为此，还需要考虑在固定时间内不一定停机的机器。这样的机器在每一步之前都抛一枚硬币，永不停止。设$T(x)$是它的步数。$T(x) > t$是否成立只取决于前$t$枚硬币，因此这个事件的概率可以像@eq:bppr-count中那样计数。

::: proposition prop:bppr-zpp (ZPP 的三种形式) {lean="none: Mathlib has no classes defined by coins"}
对一个集合$A \subseteq \{0, 1\}^*$，下列条件等价。

1. $A \in \mathrm{ZPP}$.
2. $A \in \mathrm{RP} \cap \mathrm{coRP}$.
3. 存在一台概率机器和一个多项式$q$，使得对每个输入$x$，机器以概率$1$停机，每次停机时都给出正确答案，并且$\mathbb{E}[T(x)] \leq q(|x|)$。
:::

::: proof
*从1到2。*设$M$是判定$A \in \mathrm{ZPP}$的机器。如果把答案“?”改成“拒绝”，那么一个$x \in A$仍以至少$\frac12$的概率被接受，而一个$x \notin A$永远不会被接受。所以$A \in \mathrm{RP}$。如果把“?”改成“接受”，那么一个$x \in A$总是被接受，而一个$x \notin A$以至少$\frac12$的概率被拒绝。所以$A \in \mathrm{coRP}$。

*从 2 到 1。* 设 $M_1$ 表明 $A \in \mathrm{RP}$。设 $M_2$ 表明 $A \in \mathrm{coRP}$：它总是接受每个 $x \in A$，并以至少 $\frac12$ 的概率拒绝每个 $x \notin A$。用新的硬币运行这两台机器。如果 $M_1$ 接受，就接受。如果 $M_2$ 拒绝，就拒绝。这两件事不可能同时发生，因为前者表明 $x \in A$，后者表明 $x \notin A$。其他情况下回答“?”。对于 $x \in A$，该情况的概率至多为 $\frac12$，因为有 $M_1$；对于 $x \notin A$，因为有 $M_2$。

*从 1 到 3。* 反复运行 $M$，每次都用新的硬币，直到答案不是“?”。这个答案是正确的。第 $i + 1$ 次运行发生的概率至多为 $2^{-i}$。每次运行最多需要 $p'(|x|)$ 步，其中 $p'$ 是某个多项式，磁带清理的时间也计算在内。所以
$$ \mathbb{E}[T(x)] \leq \sum_{i \geq 0} 2^{-i} \, p'(|x|) = 2 p'(|x|) , $$
且没有一次运行给出答案的概率是 $0$。

*从 3 到 1。* 我们可以取系数为整数、至少为 $0$ 的 $q$，并且取 $q(n) \geq n + 1$。加一个 $2 q(|x|)$ 步的时钟（@lem:tihi-clock）。如果时钟停止运行，答案就是“?”。这样的运行对 $x$ 不作任何判断，所以不会产生错误。其他答案都是正确的。由 @thm:markov-inequality
$$ \Pr[T(x) > 2 q(|x|)] \leq \frac{\mathbb{E}[T(x)]}{2 q(|x|)} \leq \frac12 . $$
带有时钟的机器在走完 $O(q(|x|))$ 步后，对任何硬币序列都会停止运行。
:::

运行被截断时回答“?”这一点很重要。如果时钟改为回答“拒绝”，机器可能在某些 $x \in A$ 上出错，而这样只能表明 $A \in \mathrm{RP}$。

## P 与 PSPACE 之间

用于 $\mathrm{P}$ 的机器忽略硬币，因此 $\mathrm{P} \subseteq \mathrm{ZPP}$。由 @prop:bppr-zpp 可知，$\mathrm{ZPP}$ 包含于 $\mathrm{RP}$。对于 $\mathrm{RP} \subseteq \mathrm{BPP}$，运行这台机器两次，只要有一次接受就接受。一个 $x \in A$ 被接受的概率至少为 $\frac34 \geq \frac23$，而一个 $x \notin A$ 永远不会被接受。

此外 $\mathrm{RP} \subseteq \mathrm{NP}$。让机器猜硬币。某条路径接受 $x$ 当且仅当 $\Pr[M(x) \text{ accepts}] > 0$，而这恰好发生在 $x \in A$ 时。两个类的区别在于“好词”的*数量*：$\mathrm{NP}$ 只需要一个好词，而 $\mathrm{RP}$ 需要一半的词是好词。

::: proposition prop:bppr-pp (PP 的位置) {lean="none: Mathlib has no classes defined by coins"}
$\mathrm{NP} \subseteq \mathrm{PP} \subseteq \mathrm{PSPACE}$ 和 $\mathrm{BPP} \subseteq \mathrm{PP}$。
:::

::: proof
包含关系$\mathrm{BPP} \subseteq \mathrm{PP}$由定义成立，因为$\frac13 \leq \frac12 < \frac23$。

*NP 在 PP 中。* 设 $A \in \mathrm{NP}$。由 @prop:tihi-np，一个非确定性机器 $N$ 决定 $A$，且其所有路径在 $p(n)$ 步内停止。新机器抛一枚硬币 $b$。若 $b = 1$，则接受；若 $b = 0$，则运行 $N$，以硬币作为选择，若该路径中 $N$ 接受，则接受。设 $a$ 个 $2^{p(n)}$ 的选择词导致接受。则
$$ \Pr[\text{accept}] = \frac12 + \frac{a}{2^{p(n) + 1}} . $$
对于$x \in A$我们有$a \geq 1$，概率大于$\frac12$。对于$x \notin A$恰好是$\frac12$，这视为拒绝。

*PP 在 PSPACE 中。* 设 $M$ 是用于 $A \in \mathrm{PP}$ 的机器，运行 $p(n)$ 步。一台确定性机器遍历所有长度为 $p(n)$ 的词 $r$。对每个词，它在同一批单元格上运行 $M(x, r)$，并统计接受的次数。这个词、计数器以及 $M$ 的工作共需要 $O(p(n))$ 个单元格。最后，如果计数器大于 $2^{p(n) - 1}$，就接受。
:::

在 $\mathrm{PP}$ 中，平局算作拒绝。因此，判定补集的机器必须先消除平局（@exr:bppr-pp-complement）。

$\frac12$与$\frac12 + 2^{-p(n)-1}$之间的差距在多项式次的运行中是无法观察到的。这是$\mathrm{PP}$与$\mathrm{BPP}$之间的差异，下一节将使其精确化。

::: check chk:bppr-classes
1. 用于 $A$ 的机器以至少 $\frac{1}{10}$ 的概率接受每个 $x \in A$，并以概率 $0$ 接受每个 $x \notin A$。$A$ 是否属于 $\mathrm{RP}$？
2. 对于哪一类$\mathrm{RP}$、$\mathrm{BPP}$、$\mathrm{ZPP}$和$\mathrm{PP}$，其对补集的封闭性可以从定义中清楚看出？
3. 一台没有时钟的机器期望时间为 $n^2$，且从不出错。它需要多于 $10 n^2$ 步的概率至多是多少？
:::
