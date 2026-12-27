---
title: 第一类和第二类
---

根据维津定理，$\chi'(G)$取两个值中的一个。这将简单图分为两类。

::: definition def:ecol-class (第一类和第二类)
一个有边的简单图$G$，如果$\chi'(G) = \Delta(G)$，就属于**第一类**；如果$\chi'(G) = \Delta(G) + 1$，就属于**第二类**。
:::

::: lean def:ecol-class
:::

由@thm:ecol-konig，二部图属于第一类。由@prop:col-round-robin，当$n$为偶数时$K_n$属于第一类，当$n$为奇数时属于第二类。奇圈属于第二类。一个$r$正则图属于第一类当且仅当它有1-因子分解，因为这时用$r$种颜色的边着色中，每种颜色类都是一个完美匹配。

## 边数过多

二类图的最简单原因是计数。一个具有$n$个顶点的图，其匹配最多有$\lfloor n/2 \rfloor$条边。

::: definition def:ecol-overfull (过满图)
一个有$n$个顶点、$m$条边的图$G$，如果$m > \Delta(G) \lfloor n/2 \rfloor$，就称为**过满图**。
:::

::: lean def:ecol-overfull
:::

过满图有奇数个顶点，因为当$n$为偶数时，度数之和给出$2m \le \Delta n$。

::: theorem thm:ecol-overfull (过满图属于第二类) {lean="none: needs the chromatic index and a count of color classes; the proof is long"}
设$G$是简单图。如果$G$有一个过满的子图$H$，且$\Delta(H) = \Delta(G)$，那么$G$属于第二类。特别地，顶点数为奇数的每个正则图都属于第二类。
:::

::: proof
一个$G$的边着色，使用$\Delta(G)$种颜色，限制为一个$H$的着色，使用$\Delta(H)$种颜色。其颜色类是$\Delta(H)$个$H$的匹配，每个最多包含$\lfloor n_H/2 \rfloor$条边。它们无法覆盖超过$\Delta(H) \lfloor n_H/2 \rfloor$条边，这少于$H$的边数。对于第二个结论，一个$r$正则图有$n$个顶点，其中$n$为奇数，则有$rn/2 > r(n-1)/2$条边，因此是过满图。
:::

@fig:ecol-overfull展示了两个过满图。第二个图不是正则图。

::: figure fig:ecol-overfull {fig=d3-ecol-overfull width=0.65}
两个五顶点的过满图，所以匹配至多有两条边。$K_5$有$\Delta = 4$和10条边。$K_4$的其中一条边被细分后，有$\Delta = 3$和7条边。
:::

许多第二类图要么是过满图，要么包含同最大度的过满子图。彼得森图不是过满图：它有$n = 10$、$\Delta = 3$和$15 = 3 \cdot 5$条边。需要另一种论证。

## 彼得森图

第三章曾说明彼得森图没有1-因子分解。一个三正则图属于第一类当且仅当它有1-因子分解。

::: theorem thm:ecol-petersen-class-two (彼得森图属于第二类) {lean="none: D1 has the Petersen graph, but a check of all edge colorings with three colors by decide is too slow"}
彼得森图 $P$ 有 $\chi'(P) = 4$。
:::

::: proof
假设$P$有一个使用三种颜色的边着色。每个颜色类是一个匹配。每个顶点的度数为3，并且与三种颜色都相关，所以每个颜色类都是完美匹配。两个颜色类的并是一个2-正则生成子图，其中的圈在两种颜色之间交替，所以这些圈都是偶圈。

现在取$P$的任意一个2-正则生成子图$Q$。它由若干个不相交的圈组成，共有10个顶点。彼得森图的围长为5（@exr:vcol-petersen-girth），所以它没有长为3或4的圈。它没有长为10的圈，因为它不是哈密顿图（@thm:ham-petersen）。若有一个圈长至少为6，其他圈至多只剩4个顶点，太少了。所以$Q$由两个长为5的圈组成，它们都是奇圈。这与第一段矛盾。
:::

@exr:ecol-petersen-parity用奇偶计数给出了第二种证明。`examples/D3/edgecolor`中的搜索证实了结果：`ChromaticIndex`尝试用三种颜色给15条边的所有边着色，但没有找到。

## 斯纳克图

具有桥的三次图没有1-因子分解（@prop:fctr-bridge-no-matching），所以它属于二类，原因很简单。没有桥的二类三次图很少见，而且有个专门的名字。

::: definition def:ecol-snark (斯纳克图)
**斯纳克图**是一种没有桥的三次图，而且属于二类。
:::

::: lean def:ecol-snark
:::

彼得森图是最小的斯纳克图。有些作者还要求围长至少为5，并要求更高的连通性，以排除从小图明显构造出的斯纳克图。J. 彼得森于1898年为这个目的发现了他的图[@petersen1898]。它表明，无桥的三次图不一定有三个互不相交的完美匹配，尽管根据他的定理它至少有一个完美匹配（@thm:match-petersen）。几十年来，人们知道的斯纳克图很少。R. 艾萨克斯于1975年构造了无限族[@isaacs1975]。M. 加德纳于1976年用刘易斯·卡罗尔一首诗里很难找到的一种生物给它们命名。

由@sec:ecol-tait可知，四色定理说明没有斯纳克图是平面图。斯纳克图也很难识别。

::: theorem thm:ecol-holyer (霍利尔) {lean="none: NP-completeness needs a model of computation and reductions, which Mathlib does not have"}
判断一个三次图能否用三种颜色边着色，这个问题是NP完全的。
:::

I. 霍利尔于1981年通过从满足性问题归约证明了这一点[@holyer1981]。因此，目前还不知道有多项式时间判断一个图属于哪一类的算法；除非$P = NP$，否则这样的算法不存在。维津定理给出的着色与最优着色只差一点，Misra-Gries算法能很快找到它。最后一种颜色才是难点。

::: check chk:ecol-classes
1. 有五个轮缘顶点和一个轮心的轮图$W_5$属于第一类还是第二类？$W_4$呢？
2. 证明：$K_{2n+1}$减去任意$n - 1$条边后仍是过满图。
3. $K_4$是否过满？$K_4$属于哪一类？把$K_4$的一条边细分后属于哪一类？
:::
