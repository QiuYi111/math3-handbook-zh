---
title: 空间类
---

@def:tihi-machine的机器在自己的带上读取输入。所以计算它使用的单元格时，不算输入。

::: definition def:spcx-space (空间) {lean="none: Mathlib does not count the cells of such machines"}
设$S \colon \mathbb{N} \to \mathbb{N}$为函数，且$S(n) \geq 1$。一台机器（无论是否允许猜测）若满足：对每个长度为$n$的输入，每条计算路径都终止，而且所有工作带合计至多访问$S(n)$个单元格，则称它*使用空间*$S$。输入带上的单元格不计。如果机器有输出带，其单元格也不计，因为机器不能再次读取它们。

**空间类**$\mathrm{SPACE}(S)$是确定性机器对某个常数$c$在空间$c \, S$内可判定的所有集合组成的类。对非确定性机器，该类为$\mathrm{NSPACE}(S)$。
:::

非确定性机器若至少有一条路径接受，则该机器接受（@def:tihi-ntime）。

界限可以比$n$小。此时机器不能复制输入，但仍能反复读取全部输入。在界限中，$\log n$表示至少$1$，同第一章。

::: example ex:spcx-two-blocks (同样长度的两块)
设$A = \{ 0^a 1^a : a \geq 0 \}$。机器$R$只读一遍输入。它在工作带上每读到一个$0$就写一个标记，每读到一个$1$就删去一个标记。如果输入形式正确，并且标记恰好在末尾用完，它就接受。在$0^a 1^a$上它使用$a + 1$个单元格。

另一台机器$R'$用二进制记录零的个数。每读到一个$0$就加$1$，每读到一个$1$就减$1$。所以它至多访问$\ell(n) + 2$个单元格：数字部分，加上两端各一个空白。这里$\ell(n)$是$n$的二进制位数（@sec:tihi-clocks），且$\ell(0) = 1$。所以$A \in \mathrm{SPACE}(\log n)$，而$22$个单元格就足以判定$n = 10^6$。
:::

## 格局

一台机器在某一时刻知道什么？全都包含在*格局*中：状态、各条工作带的内容，以及所有读头的位置。输入不属于格局的一部分，因为它不变。如果机器有输出带，它的内容和读头也不属于格局，因为机器不能读它们。对输入$x$，格局是有向图的顶点，这个图是机器在输入$x$上的**格局图**。如果一步能从$C$走到$D$，就有一条边从$C$指向$D$。机器接受$x$，当且仅当这个图中有一条从起始格局到接受格局的路径。@fig:spcx-configurations画出了这种图的一部分。

::: figure fig:spcx-configurations {fig=d14-spcx-configurations width=0.95}
图示了机器$R$在输入$0011$上的配置情况@ex:spcx-two-blocks。每个方框包含状态、输入头的位置以及工作带，工作带中头所处单元格有边框环绕。最后一个配置是接受态。灰色方框是从未从起始状态到达的配置$R$。
:::

::: lemma lem:spcx-configurations (配置数量) {lean="none: Mathlib has no such machines"}
每台机器$M$有一个常数$c$，如下所示。设$x$为长度为$n$的输入，且设$s \geq 1$。

1. 在$M$对$x$的多条路径上，若每条路径最多访问$s$个工作带单元格，则至多出现$(n + 2) \, 2^{cs}$个格局。
2. $M$在$x$上若终止且最多访问$s$个单元格，则当$M$是确定性机器时它不会重复格局。所以它的步数少于$(n + 2) \, 2^{cs}$。
3. 如果一个非确定性机器$M$在$x$上有一条接受路径且最多访问$s$个单元格，那么它还有一条接受路径，步数少于$(n + 2) \, 2^{cs}$。
:::

::: proof
1. 设$M$有$q$个状态、$k$条工作带、字母表含$g$个符号。输入带头位于$n + 2$个单元格之一，即$0, \dots, n + 1$。在工作带上，所有被访问过的单元格离起点带头的距离小于$s$，这样的单元格少于$2s$个。所以带的内容至多有$g^{2s}$种可能，而带头的位置少于$2s \leq 2^{2s}$个。格局数至多是
$$ q \, (n + 2) \, \bigl( 2^{2s} g^{2s} \bigr)^k \leq (n + 2) \, 2^{cs} \qquad \text{with } c \geq \log q + 2k (1 + \log g) . $$

2. 在确定性机器中，一个配置会决定所有后续的配置。如果某个配置重复出现，机器就会再次经过相同的配置，从而永不终止。

3. 如果一个配置在接受路径上出现两次，我们就剪去两次出现之间的部分。剩下的部分仍然是一个接受路径。它不访问新的单元格，且更短。经过有限次剪裁后，不再有配置重复。
:::

当$S(n) \geq \log n$时，因子$n + 2$至多为$2^{2 S(n) + 1}$，于是格局总数至多为$2^{O(S(n))}$。

## 停下一台机器

为及时停止机器，第一章使用了时钟。为了空间，机器必须知道它可以使用的单元格数量。

::: definition def:spcx-constructible (空间可构造函数) {lean="none: Mathlib has no such bounds"}
一个函数$S \colon \mathbb{N} \to \mathbb{N}$具有$S(n) \geq 1$是**空间可构造函数**，如果某确定性机器对每个输入$x$都能完成以下操作：它在第一个工作带上写入单词$1^{S(|x|)}$，访问至多$c \, S(|x|)$个单元格，且以常数$c$为界后停止。
:::

只需在空间$O(S(n))$内计算出$\operatorname{bin}(S(n))$。然后机器从这个数里不断减$1$，直到它变成$0$，每减一次就写一个$1$。例如，一台计数器在机器读入时算出$\operatorname{bin}(n)$，它有$\ell(n)$位数字。所以$\ell(n)$是空间可构造的。对$n^k$、$\ell(n)^k$和$\lceil \sqrt n \, \rceil$也一样，只需把$0$换成$1$，因为用$\operatorname{bin}(n)$的短计算就能算出它们的值。我们也把$\log n$叫作空间可构造的，这里是指$\ell(n)$，两者同阶。

记忆很小的机器在重复某一状态时仍可无限运行。我们通过对其步数的计数来停止它，而这个步数的数值很短。

::: lemma lem:spcx-stop (路过太空) {lean="none: Mathlib does not count the cells of such machines"}
设$S(n) \geq \log n$是空间可构造的，$M$是任意机器（允许猜测或不允许猜测）。存在一台同类型的机器$M^S$，它使用空间$O(S(n))$，并且所有路径都终止，构造如下。如果$M$在一条至多访问$S(|x|)$个单元格的路径上接受$x$，那么$M^S$接受$x$。如果$M$没有任何路径接受$x$，那么$M^S$也没有路径接受它。
:::

::: proof
*磁带。* $M^S$ 为 $M$ 的每条工作带配备一条磁带，并额外配备一条用于计数的磁带。在每条用于 $M$ 的磁带上，它首先在自己的一条轨道上标记出距离起点距离小于 $S(n)$ 的单元格。在最后一条磁带上，它写入 $2^{\ell(n + 2) + c S(n)}$ 的数值，即一个 $1$ 后面跟着 $\ell(n + 2) + c \, S(n)$ 个零，其中 $c$ 是 @lem:spcx-configurations 的常数。整个过程占用 $O(S(n))$ 个单元格。

*运行过程。* $M^S$重复两个动作：它从计数器中减去 $1$，并执行一步 $M$。如果 $M$停止运行，则给出相同的结果。如果头部离开标记的单元格，或当计数器到达 $0$时，则拒绝。因此，每条路径都会停止运行，仅当存在一条 $M$路径接受时，才接受。

*它找到短路径。* 如果$M$在一条至多$S(n)$格的路径上接受$x$，那么由@lem:spcx-configurations，它也有一条步数少于$(n + 2) \, 2^{c S(n)}$的接受路径。这条路径不离开标记的格子，计数器也不会达到$0$。
:::

因此，对于这样的界$S$，@def:spcx-space中“每条路径都终止”的条件不增加代价。对于确定性机器，这对所有$S$都成立@sipser1980。

## 时间与空间

::: theorem thm:spcx-space-time (时间与空间) {lean="none: Mathlib has no space classes"}
设$S$是空间可构造的。

1. 如果 $S(n) \geq n + 1$，那么 $\mathrm{NTIME}(S) \subseteq \mathrm{SPACE}(S)$。
2. 如果 $S(n) \geq \log n$，那么 $\mathrm{SPACE}(S) \subseteq \mathrm{NSPACE}(S) \subseteq \bigcup_{c \geq 1} \mathrm{DTIME}(2^{c \, S})$。
:::

::: proof
1. 让带有$k$条工作带的$N$在时间$c \, S(n)$内决定$A$。一台确定性机器标记$c \, S(n)$个单元格，并把它们用作一个选择串。它按二进制计数器的顺序，遍历$\{0, 1\}$上的所有串$b_1 \dots b_{c S(n)}$。对每个串，它用这些选择从头运行$N$，然后擦除$N$的带。如果其中某次运行接受，它就接受。在$c \, S(n)$步内，$N$至多访问$k (c \, S(n) + 1)$个单元格，而且每次运行都重复使用相同的单元格。因此空间是$O(S(n))$。

2. 第一个包含关系成立，是因为确定性机就是一种两个转移函数相等的非确定性机。对于第二个，设$N$在空间$c_0 \, S(n)$内决定$A$。我们把$N$的一个配置写成长度为$m = O(S(n))$的$\{0, 1\}$上的串。这个串包含状态、输入带头所在位置的编号，以及各带上被标记的单元格和读写头的位置。这是可行的，因为$S(n) \geq \log n$。一台确定性机器标记$m$个单元格。根据@lem:spcx-configurations，这台模拟机器在$2^{O(S(n))}$步后停止。

现在机器列出$N$在$x$上所有可达的配置。列表从初始配置开始。每个条目带一个标记，表示它的后继配置是否已在列表中。机器取第一个没有标记的条目，读出该配置在$x$上看到的字母，算出它的一或两个后继。它把尚未在列表中的后继加进去。当所有条目都有标记后，若列表中包含接受配置，机器就接受。

列表中至多有$2^m$个条目，每个长度为$m + 1$。对每个条目，机器都要遍历列表和$x$常数次。因此时间是$O(2^m (2^m \, m + n + 2)) = 2^{O(S(n))}$，因为$n \leq 2^{S(n) + 1}$。
:::

::: definition def:spcx-classes (类 L、类 NL 和 PSPACE) {lean="none: Mathlib has no space classes"}
**类 L** 是 $\mathrm{L} = \mathrm{SPACE}(\log n)$，**类 NL** 是 $\mathrm{NL} = \mathrm{NSPACE}(\log n)$。**类 PSPACE** 是
$$ \mathrm{PSPACE} = \bigcup_{k \geq 1} \mathrm{SPACE}(n^k) , \qquad \text{and} \quad \mathrm{NPSPACE} = \bigcup_{k \geq 1} \mathrm{NSPACE}(n^k) . $$
:::

对于$\mathrm{L}$和$\mathrm{NL}$，取$S(n) = \ell(n)$的定理给出的时间是$2^{O(\log n)} = n^{O(1)}$。对于$\mathrm{PSPACE}$，它给出的时间是$2^{O(n^k)}$。所以我们得到一条链：
$$ \mathrm{L} \subseteq \mathrm{NL} \subseteq \mathrm{P} \subseteq \mathrm{NP} \subseteq \mathrm{PSPACE} \subseteq \mathrm{EXP} . $$ {#eq:spcx-chain}

## 空间层次定理

::: theorem thm:spcx-hierarchy (空间层次) {lean="none: Mathlib has no space classes"}
设$g$空间可构造，且$g(n) \geq \log n$；又设$f \colon \mathbb{N} \to \mathbb{N}$满足$f(n) \geq 1$和$f(n) = o(g(n))$。那么$\mathrm{SPACE}(f) \subsetneq \mathrm{SPACE}(g)$。
:::

::: proof
这个包含关系成立是因为 $f(n) = O(g(n))$。我们构建一台机器 $D$，它使用空间 $O(g(n))$，并决定一个集合 $B \notin \mathrm{SPACE}(f)$。

*这台机器。* 输入是长度为$n$的串$w$。$D$标记它的第一工作带上的$g(n)$个单元格。在那里，它模拟机器$M_w$在输入$w$上的运行。标记的单元格里存放$M_w$的状态，以及它各工作带已用部分和读写头的位置。状态和符号都写成固定字母表上的串。当某个已用部分变长时，$D$会移动它后面的部分。$M_w$的转移表不会被复制，因为它位于$w$的输入带开头。因此，$D$的输入头在转移表与$M_w$正在读取的字母之间来回移动。为此，$D$用一个编号保存$M_w$输入头的位置。另一条带用二进制记录模拟的步数。

1. 如果$M_w$停止运行，$D$就会给出相反的答案。
2. 若模拟需要的单元格数量超过$g(n)$标记的单元格，则$D$拒绝。
3. 如果计数器达到$(n + 2) \, 2^{g(n)}$，$D$会拒绝。

两个计数器最多需要$\ell(n + 2) + \ell(n + 2) + g(n) + 1$个单元格。因此$D$在每个输入上都停止运行，使用空间$O(g(n))$，且$B \in \mathrm{SPACE}(g)$。

*没有一台空间更小的机器能决定$B$。* 假设$M$在空间$c_0 \, f(n)$内决定$B$。设$u$是它的描述。对每个$j \geq 0$，串$w = u10^j$是$M$的一个编码，长度为$n = |u| + 1 + j$。模拟$M$的每个单元格时，用的符号数量相同，而这个数量只取决于$u$。因此它最多需要$c_u \, (f(n) + 1)$个单元格，其中$c_u$不依赖于$j$。又根据@lem:spcx-configurations，$M$在$w$上运行不到$(n + 2) \, 2^{c c_0 f(n)}$步就停止。由于$f(n) = o(g(n))$且$g(n) \to \infty$，对某个$j$，$c_u (f(n) + 1)$和$c \, c_0 \, f(n)$都小于$g(n)$。对这个$j$，情形 2 和 3 都不会发生，所以$D$接受$w$当且仅当$M$拒绝$w$。但$D$和$M$决定同一个集合，矛盾。
:::

::: corollary cor:spcx-l-pspace (L 不等于 PSPACE) {lean="none: Mathlib has no space classes"}
$\mathrm{L} \subsetneq \mathrm{PSPACE}$。此外，对所有整数$1 \leq a < b$，都有$\mathrm{SPACE}(n^a) \subsetneq \mathrm{SPACE}(n^b)$。
:::

::: proof
我们有$\log n = o(n)$和$n^a = o(n^b)$；$n$和$n^b$都是空间可构造的，把$0$换成$1$也成立。因此$\mathrm{L} \subsetneq \mathrm{SPACE}(n) \subseteq \mathrm{PSPACE}$。
:::

所以@eq:spcx-chain中$\mathrm{L}$与$\mathrm{PSPACE}$之间的包含关系至少有一个是严格的。但不知道是哪一个（@fig:spcx-classes）。

本节、@thm:spcx-savitch和@thm:spcx-immerman-szelepcsenyi的证明只用到机器的步数和配置。只要所有机器配以同一个 oracle，并且查询所用的带格也计入空间，这些证明仍然成立。这样的证明称为*相对化*。而@thm:spcx-tqbf和@thm:spcx-williams的证明就现在的样子并不相对化：其中一步只能依赖少数几个单元格，但对 oracle 的查询可以很长。同理，我们只考虑空间为多项式或更多的 oracle。

::: check chk:spcx-classes
1. 这台机器在每个输入上至多使用$10$个单元格，并且在每个输入上都停止。证明它的时间是$O(n)$。
2. 在证明@thm:spcx-hierarchy时，为何$D$必须计入$M_w$的步骤？
3. 我们知道 $\mathrm{SPACE}(n) \neq \mathrm{SPACE}(n^2)$。为何这不能说明 $\mathrm{P} \neq \mathrm{PSPACE}$？
:::
