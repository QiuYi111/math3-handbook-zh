---
title: 二部图的图兰数
---

极值数$\operatorname{ex}(n, H)$是具有$n$个顶点且不含与$H$同构的子图（@def:tur-extremal-number）的图的最大边数。对于二部图$H$，它是$o(n^2)$。Kővári、Sós和Turán的界（@thm:tur-kst）给出
$$ \operatorname{ex}(n, K_{s,t}) \le \frac{1}{2} (t - 1)^{1/s} \, n^{2 - 1/s} + \frac{(s - 1) \, n}{2} , $$
对于4环，$\operatorname{ex}(n, C_4) = (\frac{1}{2} + o(1)) \, n^{3/2}$（@thm:tur-c4）。依赖随机选择给出：在每一类二部图中，若某一部分的顶点度数至多为$r$，则指数为$2 - 1/r$。

::: theorem thm:drch-turan-bipartite (二部图，其中一侧的度有界) {lean="none: rests on lem:drch-embedding and subgraph containment; the proof is long"}
设$H$是具有两部分$A$和$B$的二部图，其中$a = \lvert A \rvert \ge 1$且$b = \lvert B \rvert$，并设$h = a + b$。设$r \ge 1$，并假设$B$的每个顶点至多有$r$个邻居。那么每个有$n$个顶点且至少有$h \, n^{2 - 1/r}$条边的图都包含$H$。因此
$$ \operatorname{ex}(n, H) < h \, n^{2 - 1/r} . $$
:::

证明使用@lem:drch-embedding：若集合$U$满足$\lvert U \rvert \ge \max(a, r)$，且其任意$r$个顶点都至少有$a + b$个公共邻居，则$G$包含$H$。其在@sec:drch-embedding中的贪心证明不使用该定理。

::: proof
首先假设$r > a$。$B$的每个顶点至多有$a$个邻点，且$h \, n^{2 - 1/r} \ge h \, n^{2 - 1/a}$。因此，将$a$代入$r$的情形得到该结论。从现在起$r \le a$。

设$G$有$n$个顶点和至少$h \, n^{2 - 1/r}$条边。其平均度为$d \ge 2h \, n^{1 - 1/r}$。应用@thm:drch-lemma，其中取$t = r$和$m = h$。则$d^r / n^{r - 1} \ge (2h)^r$，且$\binom{n}{r} \le n^r / r!$给出
$$ \frac{d^r}{n^{r-1}} - \binom{n}{r} \left( \frac{h}{n} \right)^r \ge (2h)^r - \frac{h^r}{r!} = h^r \left( 2^r - \frac{1}{r!} \right) \ge h^r \ge h . $$
所以$G$有一个集合$U$，满足$\lvert U \rvert \ge h \ge a \ge r$，其中任意$r$个顶点都至少有$h = a + b$个公共邻居。由@lem:drch-embedding可知，$G$包含$H$。
:::

该定理也可由Füredi的早期结果推出[@furedi1991]。上述证明采用依赖随机选择法，归功于Alon、Krivelevich和Sudakov [@alonkrivelevichsudakov2003]。对每个$r$，该指数都是最好的。对于$H = K_{r, r! + 1}$，$B$的每个顶点的度都是$r$，而Kollár、Rónyai和Szabó的范数图表明$\operatorname{ex}(n, H)$的数量级为$n^{2 - 1/r}$[@foxsudakov2011, 第3.1节]。

::: example ex:drch-turan-small (三个小图)
4-圈是$K_{2,2}$，其中$a = b = 2$且$r = 2$。该定理给出$\operatorname{ex}(n, C_4) < 4 n^{3/2}$，是真实值的8倍。立方体$Q_3$的两部分各有4个顶点，每个顶点的度都是3，因此$\operatorname{ex}(n, Q_3) < 8 n^{5/3}$。6-圈的两部分各有3个顶点，每个顶点的度都是2，因此$\operatorname{ex}(n, C_6) < 6 n^{3/2}$。
:::

@fig:drch-turan展示了该定理与Kővári、Sós和Turán界之间的差距。指数相同，且系数趋近于一个常数。

::: figure fig:drch-turan {fig=d4-drch-turan width=1}
@thm:drch-turan-bipartite的界与@thm:tur-kst的界之比，随$\log_{10} n$变化。对于$K_{2,2}$，比值为$4 n^{3/2} / (\frac{1}{2} n^{3/2} + \frac{1}{2} n)$，并在$n = 10$处从$6.08$开始上升，趋向于8。对于$K_{3,3}$，比值为$6 n^{5/3} / (\frac{1}{2} 2^{1/3} n^{5/3} + n)$，从$7.10$上升趋向于$9.52$。
:::

## 再次讨论Kővári、Sós和Turán的界限

对于$K_{s,t}$，引理直接给出界，无需嵌入步骤，且常数接近@thm:tur-kst的常数。

::: proposition prop:drch-kst-again (用依赖随机选择构造完全二部图) {lean="none: rests on thm:drch-lemma with real estimates; the proof is long"}
设 $1 \le s \le t$。每个具有 $n$个顶点且至少
$$ \frac{1}{2} \left( \frac{t^s}{s!} + s \right)^{1/s} n^{2 - 1/s} $$
边包含 $K_{s,t}$。
:::

::: proof
设 $c = (t^s / s! + s)^{1/s}$。平均度为 $d \ge c \, n^{1 - 1/s}$，因此 $d^s / n^{s - 1} \ge c^s = t^s / s! + s$。对 @thm:drch-lemma 应用 $s$ 个随机顶点，$r = s$，$m = t$ 和 $a = s$。由于 $\binom{n}{s} (t/n)^s \le t^s / s!$，条件 @eq:drch-condition 成立。所以 $G$ 存在一个大小至少为 $s$ 的顶点集 $U$，其中任意 $s$ 个顶点有至少 $t$ 个公共邻居。取 $U$ 中的 $s$ 个顶点及其 $t$ 个公共邻居。没有顶点与自身相邻，因此这些公共邻居位于 $s$ 个顶点之外。这 $s + t$ 个顶点以及两组之间的边构成一个 $K_{s,t}$。
:::

对于$s = t = 2$，常数是$1$，而@thm:tur-kst中的常数是$\frac{1}{2}$；对于$s = t = 3$，常数是$0.979$，而对应的是$0.630$。因此该命题损失了约2倍的因子，而@thm:drch-turan-bipartite则用$s + t$代替了这个常数。

::: check chk:drch-turan
1. 为什么@thm:drch-turan-bipartite的证明使用$m = a + b$而不是$m = a$？
2. @prop:drch-kst-again的证明在哪里用到了$a = s$而不是$a = 1$？
3. 将@thm:drch-turan-bipartite应用于有3个顶点的路径，其中中间顶点在$A$中。它给出什么界？实际情况又是什么？
:::
