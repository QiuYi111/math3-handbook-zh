---
title: 萨维奇定理
---

在时间方面，用确定性机器代替猜测，目前已知的最好方法会付出指数级的代价。在空间方面，迷宫方法带来的改进要大得多。

::: theorem thm:spcx-savitch (萨维奇) {lean="none: Mathlib has no space classes"}
设$S$是空间可构造的，且满足$S(n) \geq \log n$。那么
$$ \mathrm{NSPACE}(S) \subseteq \mathrm{SPACE}(S^2) . $$
这是**萨维奇定理**。
:::

证明在配置的图上运行迷宫法。这个图太大，无法存入内存，但其边可以被计算出来。

::: algorithm alg:spcx-savitch (用二分法找路径)
Reach($C$, $D$, $i$) 表示：在顶点为长度为$m$的词的图中，是否存在一条从$C$到$D$、边数不超过$2^i$的路径。

1. 如果 $i = 0$：若 $C = D$ 或存在从 $C$ 到 $D$ 的边，则返回 yes；否则返回 no
2. 对每个长度为$m$的词$E$：
3. $\quad$ 如果 Reach($C$, $E$, $i - 1$) 且 Reach($E$, $D$, $i - 1$)：返回 yes
4. 返回 no
:::

::: proof
设 $N$ 在空间 $c \, S(n)$ 内判定 $A$。像在 @thm:spcx-space-time 的证明中那样，我们把 $N$ 的一个配置写成一个长度为 $m = O(S(n))$ 的词，其中 $m$ 至少为 $1$。图 $G_x$ 的顶点是长度为 $m$ 的所有 $2^m$ 个词，边是 $N$ 在 $x$ 上的转移。不是配置的词没有边。像在 @thm:spcx-path-nl-complete 的证明中那样，$N$ 只有一个接受配置 $C_{\mathrm{acc}}$。

*算法是正确的。* 一条边数不超过$2^i$的路径，$i \geq 1$，有一个顶点$E$，把它分成两部分，每部分最多有$2^{i-1}$条边。反之，这样的两部分组成一条最多有$2^i$条边的路径。对$i$做归纳，Reach 给出的答案是正确的。如果$N$接受$x$，则从起始配置$C_0$到$C_{\mathrm{acc}}$有一条不重复顶点的路径。它的边数少于$2^m$。所以$N$接受$x$当且仅当 Reach($C_0$, $C_{\mathrm{acc}}$, $m$) 返回 yes。

*磁带。* 一台确定性机器先标记$m$个单元格。然后它用一条磁带保存一个栈。每个当前未解决的问题，在栈中占一条记录：词$C$、$D$和$E$，外加一个标志，表示正在问前半部分还是后半部分。层级$i$由记录的个数决定。要提出一个新问题，机器就添一条记录。得到答案后，机器擦除这条记录，然后根据标志，或者用下一条记录中的词$E$继续。

*计数。* 中间词为$E$的记录最多有$m$条（对应层级$m, \dots, 1$），层级$0$还有一条短记录。在层级$0$，机器比较$C$和$D$，并查$N$的表、看$x$的一个字母。一条记录最多有$3m + 1$个字母，所以空间是$O(m^2) = O(S(n)^2)$。机器会停机，因为每个循环有$2^m$轮，深度最多为$m$。
:::

::: example ex:spcx-savitch-path (一条有八个顶点的路径)
设图是路径$1 \to 2 \to \dots \to 8$，询问 Reach($1$, $8$, $3$)。中间点$E$依次遍历$1, 2, \dots, 8$。两半的边数都最多为$4$，所以第一个可行的中间点是$E = 4$。当$E = 1$时，第二半对$2$和$3$失败。下面，Reach($1$, $4$, $2$) 找到中间点$2$，Reach($4$, $8$, $2$) 找到中间点$6$。@fig:spcx-savitch显示了中间点的树。

三个开放问题各含$3$位，因此任何时刻最多占用$3 \cdot 3 \cdot 3 = 27$位。函数`Reach`在`examples/D14/space`中总共计数了$443$次调用。
:::

::: figure fig:spcx-savitch {fig=d14-spcx-savitch width=0.95}
路径上有八个顶点。问题 Reach($1$, $8$, $3$) 在这条路径上有效。深色方框表示某一时刻记忆中的问题，此时机器正在查看从$5$到$6$的边。浅色方框表示已被擦除或尚未写入。
:::

## 推论

::: corollary cor:spcx-npspace (多项式空间中的猜) {lean="none: Mathlib has no space classes"}
$\mathrm{NPSPACE} = \mathrm{PSPACE}$。此外，$\mathrm{NL} \subseteq \mathrm{SPACE}(\log^2 n)$，且$\mathrm{NL} \subsetneq \mathrm{PSPACE}$。
:::

::: proof
$n^k$的平方是$n^{2k}$。这就给出了第一个命题。第二个命题对应$S(n) = \ell(n)$的情形。由于$\log^2 n = o(n)$，由@thm:spcx-hierarchy可得$\mathrm{SPACE}(\log^2 n) \subsetneq \mathrm{SPACE}(n) \subseteq \mathrm{PSPACE}$。
:::

@fig:spcx-classes展示了我们对@eq:spcx-chain中各类的了解。

::: figure fig:spcx-classes {fig=d14-spcx-classes width=0.95}
从$\mathrm{L}$到$\mathrm{EXP}$的各类。每一类都包含其左边的所有类。这两条弧连接已知互不相同的类，因此被它们连接的所有类两两不同。对于其他所有配对，截至2026年12月24日仍是未解问题。
:::

对于$\mathrm{PATH}$，萨维奇机器需要$n^{O(\log n)}$步。广度优先搜索需要多项式时间，但大约需要$n$位内存。截至2026年12月24日，还没有已知方法能同时在多项式时间内、用$O(\log^2 n)$的空间解决$\mathrm{PATH}$。

::: check chk:spcx-savitch
1. 一台非确定性机器使用$5 n$个单元。@thm:spcx-savitch对确定性机器说明了什么？
2. 为什么记录中的符号只需一位，尽管 Reach 要问很多问题？
3. 在每一层把路径分成四段，而不是两段。空间会怎样变化？
:::
