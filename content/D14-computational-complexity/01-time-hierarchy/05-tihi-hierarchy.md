---
title: 时间层次定理
---

画一张表，每行对应一台机器$M_i$，每列对应一个字，如@fig:tihi-diagonal所示。表中的每一格写明这台机器是否接受这个字。我们把对角线上的每一格都改掉，就得到集合$\{ w : M_w \text{ does not accept } w \}$，它和每一行都不相同。

::: figure fig:tihi-diagonal {fig=d14-tihi-diagonal width=0.8}
五台机器及其代码的表格一角，举例说明。实心方格表示“接受”，空心方格表示“不接受”。框线标示对角线，下方一行的条目与之相反。
:::

这个集合完全不可判定。对于时间定理，对角机为每台机器配备一个时钟，并且仅当答案在规定时间内到达时，才给出相反的答案。

::: theorem thm:tihi-time-hierarchy (时间层次) {lean="none: Mathlib has no time classes"}
设 $f, g \colon \mathbb{N} \to \mathbb{N}$ 与 $f(n) \geq n + 1$。设 $g$ 是时间可构造的，且设 $f(n) \log f(n) = o(g(n))$。则 $\mathrm{DTIME}(f) \subsetneq \mathrm{DTIME}(g)$。这是 **时间层次定理**。
:::

::: proof
包含关系成立是因为 $f(n) = O(g(n))$。我们构建一台机器 $D$，其运行时间为 $O(g(n))$，可判定一个集合 $B \notin \mathrm{DTIME}(f)$。

*机器。* 给定长度为$n$的输入$w$，机器$D$用$O(n)$步把一个对$\langle w, w \rangle$写到工作带上。用这条带代替输入带，机器运行@cor:tihi-universal的通用机器$U$，至多运行$g(n)$步，并使用@lem:tihi-clock的时钟。如果$U$已经停机并且拒绝，那么$D$接受$w$。如果$U$已经接受，或者时钟用完了，那么$D$拒绝$w$。因此$D$对每个输入都在$O(g(n))$步内停机，它判定的集合$B$属于$\mathrm{DTIME}(g)$。

*没有快速机器能判定$B$。* 假设机器$M$至多用$c_0 \, f(n)$步判定$B$，其中$c_0 \geq 1$。设$u$是它的描述。对每个$j \geq 0$，字$w = u10^j$是$M$的一个编码，长度为$n = |u| + 1 + j$。根据@eq:tihi-universal-cost，机器$U$在输入$\langle w, w \rangle$上停机，给出$M$在$w$上的答案，所用时间至多
$$ c \, n + c_u \bigl( 1 + c_0 f(n) \log (c_0 f(n)) \bigr) \leq C \, f(n) \log f(n) $$
大$n$的步骤。常数$C$依赖$u$和$c_0$，但不依赖$j$。因为$f(n) \log f(n) = o(g(n))$，存在一个$j$，使得右边小于$g(n)$。对于这个$j$，计时器不会超时，因此$D$接受$w$当且仅当$M$拒绝$w$。但$D$和$M$判定同一个集合$B$，矛盾。
:::

选择的顺序很重要。首先出现的是机器 $M$ 和常数 $c_u$ 与 $c_0$。之后我们取同一台机器的长代码。仅用一个代码，时钟可能会太短。

::: example ex:tihi-own-code (对角线机器在其自身代码上)
$D$也是一台机器，因此它有自己的代码$w = u10^j$。这样的单词上，$D$会做什么？机器$U$开始在$w$上模拟$D$。如果$U$在时钟周期内得出某个答案，那么$D$就会在$w$上给出相反的答案。但$U$给出的答案正是$D$在$w$上的答案。因此，对每一个$j$，时钟都会耗尽，$D$会拒绝所有自己的代码。原因很简单：$D$在运行$U$时大约需要$g(n)$步，所以$U$需要超过$g(n)$步才能模拟$D$。
:::

例如 $\mathrm{DTIME}(n^2) \neq \mathrm{DTIME}(n^{2.01})$，如果我们把最后一个上界四舍五入到一个可构造的值。因此在 $\mathrm{P}$ 内部没有最大的指数（@exr:tihi-p-not-fixed）。

## P 和 EXP

::: definition def:tihi-exp (指数时间) {lean="none: Mathlib has no time classes"}
$$ \mathrm{E} = \bigcup_{c \geq 1} \mathrm{DTIME}(2^{cn}) , \qquad \mathrm{EXP} = \bigcup_{k \geq 1} \mathrm{DTIME}(2^{n^k}) . $$
**类 EXP** 是机器在时间 $2^{p(n)}$ 内判定一个集合所构成的类，其中 p 是多项式$p$。
:::

类 $\mathrm{E}$ 小于 $\mathrm{EXP}$（@exr:tihi-e-exp）。$\mathrm{EXP}$ 在多项式时间归约下封闭，因为对多项式 $p$ 和 $q$，$2^{q(p(n))}$ 仍是这种形式的时间界。但 $\mathrm{E}$ 不封闭（@exr:tihi-e-not-closed）。

::: corollary cor:tihi-p-exp (P 不是 EXP) {lean="none: Mathlib has no time classes"}
$\mathrm{P} \subsetneq \mathrm{EXP}$.
:::

::: proof
我们有 $\mathrm{P} \subseteq \mathrm{DTIME}(2^n)$。函数 $4^n = 2^n \cdot 2^n$ 是时间可构造的，依据 @prop:tihi-constructible，且 $2^n \log 2^n = n \, 2^n = o(4^n)$。由 @thm:tihi-time-hierarchy 可知，存在一个属于 $\mathrm{DTIME}(4^n)$ 而不在 $\mathrm{DTIME}(2^n)$ 中的集合。它在 $\mathrm{EXP}$ 中，不在 $\mathrm{P}$ 中。
:::

证明中的集合 $B$ 看起来很人为。但下面这个自然的问题同样困难：机器能否在给定的时间内接受输入，其中时间用二进制给出？如果 $K \in \mathrm{EXP}$ 且对每个 $A \in \mathrm{EXP}$ 都有 $A \le_p K$，就称集合 $K$ *对* $\mathrm{EXP}$ *完全*，或称 EXP-完全。

::: proposition prop:tihi-exp-complete (一个EXP-完全集) {lean="none: Mathlib has no time classes"}
集合
$$ K_{\mathrm{EXP}} = \{ \langle \langle \alpha, x \rangle, \operatorname{bin}(t) \rangle : M_\alpha \text{ accepts } x \text{ within } t \text{ steps} \} $$
是EXP-完全的，且不在$\mathrm{P}$中。
:::

::: proof
*它在$\mathrm{EXP}$中。* 设$m$为输入的长度。则$t < 2^m$和$|\alpha| \leq m$。一台机器直接对$M_\alpha$在$x$上模拟$t$步。它把$M_\alpha$的所有磁带首尾相接放在一条工作磁带上，每条磁带占$2t + 1$个格，这些格是$M_\alpha$能到达的全部格子。模拟一步时，对每条磁带都把对应的格子扫一遍，并查阅表$\alpha$。这最多花$p(m) \, t$步，其中$p$是某个多项式。所以整个模拟最多花$p(m) \, t^2 \leq p(m) \, 4^m$步，该集合甚至属于$\mathrm{E}$。

*$\mathrm{EXP}$中的每个集合都可归约到它。* 设$M_\alpha$在时间$c \, 2^{n^k}$内判定$A$。选取一个满足$2^a \geq c$的整数$a$，并令$q(n) = n^k + a$。映射$x \mapsto \langle \langle \alpha, x \rangle, 1 \, 0^{q(|x|)} \rangle$的第二部分是$2^{q(n)} \geq c \, 2^{n^k}$的数码。因此$x \in A$当且仅当它的像属于$K_{\mathrm{EXP}}$。这个数码只有$q(n) + 1$位，所以机器能在多项式时间内写出这个像。

*它不在$\mathrm{P}$中。* 如果它在$\mathrm{P}$中，那么由@prop:npc-p-closed，$\mathrm{EXP}$中的每个集合都会在$\mathrm{P}$中。这与@cor:tihi-p-exp矛盾。
:::

在F5的有界停机问题（@prop:pnp-bounded-halting-decidable）中，时间以一进制表示，形式为$1^t$，集合在$\mathrm{P}$中。以二进制表示时，输入长度呈指数级缩短。我们不知道D12的NP完全问题是否困难，但对于$K_{\mathrm{EXP}}$我们已知其困难性。

## 对角线需要什么

@thm:tihi-time-hierarchy的证明使用了四条关于机器的事实。

1. 存在所有机器的列表，每台机器都在其中以各种长代码出现。
2. 一台机器$U$在界限@eq:tihi-universal-cost内模拟所有这些机器，而且它的常数$c_u$对同一台机器的所有代码都相同。
3. 界限$g$可以在其自身时间内计算出来，因此存在一个时钟。
4. 机器的答案可以变为它的相反：交换$q_{\mathrm{acc}}$和$q_{\mathrm{rej}}$。

$f$与$g$之间的差距来自第二个事实。只计存储的话，模拟只增加常数因子；在第3章中，条件$f = o(g)$就足够了。第三个事实不能省略，见@sec:tihi-gap；第四个事实对会猜测的机器不成立。

证明只是运行机器 $M$，而不看它的内部。因此，如果所有机器都获得同一个 oracle（预言机），这个证明仍然成立；第九章表明，这类证明无法判定 $\mathrm{P} = \mathrm{NP}$ 是否成立。

::: check chk:tihi-hierarchy
1. 在界限对$(n^2, n^2 \log n)$、$(n^2, n^2 \log^2 n)$、$(2^n, 2^{n+5})$中，哪些由@thm:tihi-time-hierarchy表明相应两类不同？把取整后的值视为可构造的。
2. 为什么机器 $D$ 在时钟耗尽时会拒绝？如果它在那时接受，证明还会成立吗？
3. 证明$K_{\mathrm{EXP}} \in \mathrm{E}$，并说明$\mathrm{E}$有一个EXP-完全集。这是否与$\mathrm{E} \neq \mathrm{EXP}$矛盾？
:::
