---
title: 填充，以及未知的问题
---

## 更长的词

一台机器的时间是按其输入长度来计算的。**填充论证**正是利用这一点。在每个词后面写上足够多的额外符号，使原本对这个集合运行缓慢的机器在新长度下变快。这样，关于小时间界限的结论就能推出关于大时间界限的结论。

::: proposition prop:tihi-padding (等式上升) {lean="none: Mathlib has no time classes"}
1. 如果 $\mathrm{P} = \mathrm{NP}$，那么 $\mathrm{EXP} = \mathrm{NEXP}$。
2. 若$\mathrm{DTIME}(n^2) = \mathrm{NTIME}(n^2)$，则对每个时间可构造的$T$，有$\mathrm{DTIME}(T) = \mathrm{NTIME}(T)$，且对所有$n$满足$T(n) \geq n^2$。
:::

::: proof
在两处中，一个包含关系都是显然的。

1. 设$N$在时间$c \, 2^{n^k}$内判定$A$，其中$k \geq 1$。填充集$A'$由满足$x \in A$和$s = 2^{|x|^k}$的词$x \, 0 \, 1^s$组成。一台非确定性机器按如下方式以多项式时间判定$A'$：它找出输入中最后一个$0$及其前面的词$x$，并把其后的 1 的个数用二进制计数。它计算$|x|^k$，并检验$\operatorname{bin}(s)$是否是恰有$|x|^k$个零的$1$，一直到$\operatorname{bin}(s)$结束。如果$s$不对，就拒绝。否则它在$x$上运行$N$，至多需要$c \, 2^{|x|^k} = c \, s$步。因此$A' \in \mathrm{NP}$，再由假设得$A' \in \mathrm{P}$。

现在无需猜测就能判定$A$。对长度为$n$的$x$，写下$x \, 0 \, 1^s$，其中$s = 2^{n^k}$。它的长度是$m = n + 1 + 2^{n^k} \leq 2^{n^k + n + 1}$。用于$A'$的机器在它上面至多需要$c' m^d \leq c' \, 2^{d(n^k + n + 1)}$步，因此$A \in \mathrm{EXP}$。

2. 设$N$在时间$c \, T$内判定$A$。设$g(n) = \lceil \sqrt{T(n)} \, \rceil$，并设$A'$由满足$x \in A$和$s = g(|x|)$的词$x \, 0 \, 1^s$组成。机器由$\operatorname{bin}(T(n))$逐位求出$\operatorname{bin}(g(n))$，所用时间关于$\log T(n)$是多项式的。因此它在$O(T(n))$步内算出$g(n)$。

我们证明$A' \in \mathrm{NTIME}(m^2)$。对长度为$m$的输入，用$O(m)$步找出最后一个$0$、它前面的词$x$以及其后的 1 的个数$s$。然后在计时$c'' m^2$步的时钟下计算$g(|x|)$，其中$c''$足够大，使这一计算至多需要$c'' \, T(|x|)$步。若时钟走完，或$g(|x|) \neq s$，就拒绝。否则在$x$上运行$N$。若$s = g(|x|)$，则$T(|x|) \leq s^2 \leq m^2$。所以对正确的词，时钟不会走完，且$N$的运行至多需要$c \, m^2$步。

由假设，一台确定性机器在$O(m^2)$步内判定$A'$。为判定$A$，用$O(T(n))$步写出$x \, 0 \, 1^{g(n)}$，然后运行这台机器。由于$T(n) \geq n^2$且$T(n) \geq 1$，我们有$n \leq g(n)$和$1 \leq g(n) \leq 2\sqrt{T(n)}$。因此$m = n + 1 + g(n) \leq 3 \, g(n) \leq 6 \sqrt{T(n)}$，运行需要$O(m^2) = O(T(n))$步。所以$A \in \mathrm{DTIME}(T)$。
:::

第二部分两次用到$T$的可构造性：一次用来检验填充后的词，一次用来写出这样的词。

::: example ex:tihi-padding ($\mathrm{NTIME}(2^n)$中的一个集合)
设机器$N$在时间$2^n$内判定$A$，其中$n \geq 2$。对于长度为$10$的词$x$，填充后的词是$x \, 0 \, 1^{1024}$，长度为$1035$。$N$在$x$上至多需要$1024$步，所以它的时间是填充后长度的线性函数。一台判定$A'$、耗时$m^3$步的确定性机器，可给出一台判定$A$的机器，它在$x$上约需$1035^3 \approx 1.1 \cdot 10^9$步，一般约需$8^n$步。
:::

所以如果$\mathrm{EXP} \neq \mathrm{NEXP}$，则$\mathrm{P} \neq \mathrm{NP}$：差异减小。反向证明不成立，因为一个词无法变得更短。第二章研究了大范围下关于$\mathrm{NP}$中词数较少的集合的等式所给出的信息。

第二部分从指数$2$开始，而不是从$1$开始，因为本章所讨论的机器满足$\mathrm{DTIME}(n) \neq \mathrm{NTIME}(n)$。W. J. Paul、N. Pippenger、E. Szemerédi 和 W. T. Trotter 在1983年证明了这一点[@paul1983]。我们这里不进行证明。他们的方法无法推广到$n^2$。

## 目前的这些类

@fig:tihi-classes展示了我们目前的情况。

::: figure fig:tihi-classes {fig=d14-tihi-classes width=0.95}
本章的各个类。从一个类向上连到另一个类的线表示下面的类包含在上面的类中。粗线表示已知是严格的包含关系。对于细线，我们尚不清楚是否严格。虚线弧也表示严格的包含关系，每个虚线弧跨两步。
:::

层级定理把同类机器中时间界限不同的类区分开来。1983年的定理则在同一个时间界限下区分两类机器。截至2026年12月24日，下列所有问题都尚未解决：

- $\mathrm{P} = \mathrm{NP}$？
- $\mathrm{NP} = \mathrm{EXP}$？
- $\mathrm{EXP} = \mathrm{NEXP}$？

由于$\mathrm{P} \subseteq \mathrm{NP} \subseteq \mathrm{EXP}$和$\mathrm{P} \neq \mathrm{EXP}$，前两个答案中至少有一个是“否”。由于$\mathrm{NP} \neq \mathrm{NEXP}$，第二和第三个答案不能同时为“是”。不等式$\mathrm{NP} \neq \mathrm{E}$容易证明，但截至2026年12月24日，仍未知其中一类是否包含另一类（@exr:tihi-np-e）。

::: check chk:tihi-padding
1. 集合$A$属于$\mathrm{NTIME}(n^6)$。当$T(n) = n^6$时，第二部分的证明对长度为$10$的词添加了多少个 1？
2. 假设 $\mathrm{P} = \mathrm{NP}$。证明 $\mathrm{NP} \neq \mathrm{EXP}$。
3. 为何无法用同样的方法证明$\mathrm{EXP} = \mathrm{NEXP}$得出$\mathrm{P} = \mathrm{NP}$？
:::
