---
title: 练习
---

::: exercise exr:ckl-satisfy {level=1}
找出$(x_1 \vee x_2 \vee \neg x_3) \wedge (\neg x_1 \vee x_3) \wedge (\neg x_2 \vee x_3) \wedge (\neg x_1 \vee \neg x_2)$的所有满足赋值。然后用@alg:ckl-dpll对它运行，变量顺序为$x_1, x_2, x_3$，先尝试值 1。
:::

::: exercise exr:ckl-graph-hand {level=1}
对$\varphi = (x_1 \vee x_2 \vee x_3) \wedge (\neg x_1 \vee \neg x_2 \vee x_3) \wedge (x_1 \vee \neg x_2 \vee \neg x_3)$，画出@sec:ckl-independent-set对应的图$G_\varphi$。数出它的边数，找出一个含三个顶点的独立集，并由此读出赋值。给出三个顶点，每个三角形中各取一个，使它们不构成独立集。
:::

::: exercise exr:ckl-subset-sum-hand {level=1}
对贯穿全章的示例（@ex:ckl-running），写出@thm:ckl-subset-sum中归约所用的数及目标值，各列按@fig:ckl-subset-sum的顺序排列。对赋值$x_1 = x_2 = 1$、$x_3 = 0$，找出一个和为$t$的子集。
:::

::: exercise exr:ckl-two-occurrences {level=2}
证明：如果每个变量至多出现在两个子句中，那么 CNF-SAT 属于 P。提示：若$x$出现在子句$C$中，而$\neg x$出现在子句$D$中，就把这两个子句合并成一个。
:::

::: exercise exr:ckl-colour-search {level=2}
设$D$是一个判定 3-COLOURING 的过程。给出一个算法：当图可以用三种颜色着色时，至多调用$D$$n(n-1)/2 + 1$次，就能找出该图的三色着色。
:::

::: exercise exr:ckl-bin-packing {level=2}
证明 PARTITION 可归约到 SUBSET-SUM。BIN-PACKING 问：大小为$s_1, \dots, s_k$的$k$个物品，能否装入$b$个容量各为$C$的箱子？证明它是 NP 完全的。
:::

::: exercise exr:ckl-ham-path {level=2}
HAM-PATH 问一个图是否有经过所有顶点的路径。证明 HAM-CYCLE 可归约到 HAM-PATH，从而 HAM-PATH 是 NP 完全的。提示：复制一个顶点，再添加两个度为 1 的新顶点。
:::

::: exercise exr:ckl-start-clauses {level=2}
设$V$是一个验证器，$x = 1$，$p(1) = 2$，$T = 5$。写出证明@thm:ckl-cook-levin时第2组的子句。第0行的填法里，有多少种同时满足第1组和第2组？它们分别对应哪些证书？
:::

::: exercise exr:ckl-three-cells {level=3}
给出两个配置：它们在第$j$和第$j + 1$个单元格所在的行上相同，但在后继配置的第$j$个单元格上不同。由此得出，一个窗口也必须包含第$j - 1$个单元格。然后让$M$的移动也保持读写头不动，并满足$D = \mathrm{S}$。针对这些移动，修改规则$\nu$和证明@lem:ckl-windows。
:::

::: exercise exr:ckl-set-cover {level=3}
集合覆盖问题问：给定有限集$U$、$U$的子集$S_1, \dots, S_r$和一个数$k$，是否存在$k$个子集，它们的并集是$U$？支配集问题问：一个图是否有一个由$k$个顶点组成的集合$D$，使每个顶点都在$D$中，或者有一个邻点在$D$中？通过从顶点覆盖问题归约，证明这两个问题都是NP完全的。
:::

::: exercise exr:ckl-planar {level=3}
交叉装置是一个平面图$H$，它的四个顶点$N$、$E$、$S$、$W$按此顺序排在外部面上。用三种颜色给$H$着色的每一种方案，都会使$N$和$S$同色，也使$E$和$W$同色。这四个顶点的每一种这样的颜色选择，都能扩展成$H$的一种着色。这样的装置是存在的[@garey1976]。利用它证明3-着色问题在平面图上仍是NP完全的。
:::

::: exercise exr:ckl-four-occurrences {level=3}
证明：即使每个变量至多出现在四个子句中，3-SAT 仍是 NP 完全问题。提示：把每个变量的若干处出现替换为新变量，并让蕴含构成的环迫使这些新变量取值相同。为了把一个蕴含写成含三个文字的子句，再添加一个新变量，并用一个小公式迫使它为假。
:::

::: exercise exr:ckl-integer-programs {level=3}
0-1 整数规划问题问：给定整数矩阵$A$和整数向量$b$，是否存在各分量取$\{0, 1\}$中值的向量$x$，使得$Ax \ge b$？证明它是NP完全的。
:::

::: exercise exr:ckl-cook-paper {level=4 source=cook1971}
Cook [@cook1971] 证明，凡是非确定性机器在多项式时间内接受的集合，都能归约到析取范式中的永真式。阅读这篇论文。把他的归约概念与第11章的$\le_p$比较，把他的永真式集合与 CNF-SAT 比较。说出他还证明了哪些集合同样难。
:::

::: exercise exr:ckl-karp-paper {level=4 source=karp1972}
Karp [@karp1972] 把可满足性问题归约到团问题，把每个子句至多含三个文字的可满足性问题归约到染色数问题。阅读这两个归约，与@prop:ckl-independent-set和@thm:ckl-colouring比较。然后把他对 0-1 整数规划问题的归约与@exr:ckl-integer-programs比较。
:::

::: exercise exr:ckl-levin-paper {level=4 source=levin1973}
Levin [@levin1973] 定义了通用搜索问题。阅读这段笔记。说明在他的意义下什么是搜索问题，以及什么使一个搜索问题成为通用的。把它与 NP 完全判定问题以及@thm:npc-search-decision比较。
:::

::: exercise exr:ckl-tovey-paper {level=4 source=tovey1984}
Tovey [@tovey1984] 证明，在 3-SAT 公式中，如果每个变量至多出现在三个子句里，那么该公式总是可满足的。阅读这个证明，并用二部图上的 Hall 定理把它写出来。解释这个证明如何在多项式时间内找到一个满足赋值。
:::

::: exercise exr:ckl-threshold {level=2 compute=true}
就$n = 10$个、$20$个和$40$个变量运行`SatisfiableFraction`，每个比例$r = 2, 2.5, \dots, 7$下取400个公式。对每个$n$，画出可满足公式所占比例随$r$变化的图，并测量每个公式的运行时间。比例在哪里骤降？它怎样随$n$变化？
:::
