---
title: 练习
---

::: exercise exr:rmvl-half {level=1}
三对集合$X$、$Y$、$Z$是$\frac{1}{10}$-正则的，密度为$\frac{1}{2}$。

1. 由@lem:rmvl-triangle-counting，所有三元组$(x, y, z)$中至少有多少部分是三角形？把它与随机图中的相应部分比较。
2. @thm:rmvl-counting在这里说了什么？对于哪些密度，其下界为正的$\varepsilon$是存在的？
:::

::: exercise exr:rmvl-five-nine {level=1}
找出$\{1, \dots, 9\}$中一组不含三项成等差数列的5个数，与$\{1, 2, 6, 8, 9\}$不同。然后用手算证明$\{1, \dots, 8\}$中不存在这样的数组。这5个数中，有多少个必须位于$\{1, 2, 3, 4\}$或$\{5, 6, 7, 8\}$中？
:::

::: exercise exr:rmvl-small-corners {level=1}
求$[2]^2$和$[3]^2$中不含“角”的最大点数。用@ex:rmvl-grid-four中那样的不相交“角”证明上界。
:::

::: exercise exr:rmvl-which-critical {level=1}
下列图中，哪些有临界边？$K_4$、$C_6$、$C_7$，以及轮缘为4、5、6个顶点的轮图？对每个有临界边的图，给出$n$较大时的$\operatorname{ex}(n, H)$。轮缘为奇数个顶点的轮图，其轮毂处的边是临界边吗？
:::

::: exercise exr:rmvl-fano {level=2}
费诺平面有7个点和7条线，每条线含3个点。每个点在3条线上，任意两条线恰有一个公共点。

1. 证明：三条没有公共点的线恰好覆盖6个点。
2. 费诺平面中，满足六点条件的直线最多有多少条？
3. 这7条直线是7个点上的最大线性系统。与@sec:rmvl-computing中的$f(7; 6, 3)$作比较。
:::

::: exercise exr:rmvl-one-triangle {level=2}
设$g(n)$为$n$个顶点的图中，每条边恰属于一个三角形时边数的最大值。

1. 证明$g(n) = o(n^2)$。
2. 证明$f(n; 6, 3) \le \frac{g(n)}{3} + \frac{n}{4}$和$g(n) \le 3 f(n; 6, 3)$。所以这两个问题相差一个小项。n 较小时，指这两个问题至多相差一个低阶项。
:::

::: exercise exr:rmvl-easy-few {level=2}
1. 设$C > 0$。证明：不用移除引理，一个有$n \ge \frac{C}{\varepsilon}$个顶点、至多有$Cn$个三角形的图，删除至多$\varepsilon n^2$条边后变为无三角形图。这一论证对哪些三角形个数成立？
2. 设$k = \lceil n^{0.9} \rceil$，设$G$由$K_k$个完全图和$n - k$个孤立顶点组成。$G$有多少个三角形（至多差一个常数）？必须删除多少条边（至多差一个常数）？为什么第1部分的论证对$G$不成立，尽管只需删除少量边？
:::

::: exercise exr:rmvl-both-signs {level=2}
设$c(n)$为$[n]^2$中不含“角”的集合的最大大小，设$c^*(n)$为不含$(x, y), (x + d, y), (x, y + d)$（其中$d \ne 0$）的集合的最大大小。

1. 证明$c^*(n) \le c(n) \le (2n - 1) \sqrt{c^*(n)}$。
2. 由此推出$c(n) = o(n^2)$可由$c^*(n) = o(n^2)$得到。
3. 求$c^*(2)$，并比较$c^*(3) = 6$与$c(3) = 7$。
:::

::: exercise exr:rmvl-roth-modulo {level=2}
对奇数$m$，设$\varrho(m)$为模$m$的剩余类集合$A$的最大大小，使得$x + y \equiv 2z$仅在$x = y = z$时对$x, y, z \in A$成立。

1. 证明$r_3\left(\frac{m+1}{2}\right) \le \varrho(m) \le r_3(m)$。由此推出模$m$的 Roth 定理：$\varrho(m) = o(m)$。
2. 证明$\varrho(7) = 3$无需使用计算机。（假设$A$有4个剩余项。对于每个剩余项$z \notin A$，其余六个剩余项可组成三对$\{z - d, z + d\}$。这些配对中有多少能包含在$A$中？）
:::

::: exercise exr:rmvl-pentagon-five {level=2}
1. 证明$\operatorname{ex}(5, C_5) = 7$。对上界，计算$K_5$中包含两条给定边的5圈数。
2. 设$n = 3b + 1$，设$G$由$b$个$K_4$组成，它们只有一个公共顶点，别无其他公共顶点。证明$G$中不含$C_5$。当$b$取何值时，$G$的边数多于$T_2(n)$？$b$取何值时，边数相等？
:::

::: exercise exr:rmvl-edge-test {level=2}
设$\mathcal{P}$表示$n$个顶点的图至少有$\frac{n^2}{8}$条边的性质。设$0 < \varepsilon < \frac{1}{8}$。

1. 用@prop:rmvl-sample找出检验$\mathcal{P}$的方法，该方法抽查$q = \lceil 5 / \varepsilon^2 \rceil$个随机顶点。当$n \ge \frac{1}{\varepsilon}$时，无论图属于$\mathcal{P}$还是与$\mathcal{P}$相差$\varepsilon$，它都必须以至少$\frac{2}{3}$的概率给出正确答案。
2. 证明无论$q$取何值，$\mathcal{P}$都没有单侧误差的检验方法。
:::

::: exercise exr:rmvl-corner-search {level=2 compute=true}
对$n \le 6$计算@exr:rmvl-both-signs中的$c(n)$和$c^*(n)$。对$n \le 4$，用遍历所有子集的方法核对。在这些$n$中，$c(n)/n^2$是递减的吗？将你在$n = 4$的最优集合与@fig:rmvl-corners作比较。
:::

::: exercise exr:rmvl-lean-five {level=2 lean=true}
在Lean中证明：$\{1, \dots, 8\}$的每个5元子集都含有一个等差数列的三项$a$、$a + d$、$a + 2d$，其中公差$d > 0$。这样的集合只有$\binom{8}{5} = 56$个，所以Lean可以逐个检查。
:::

::: exercise exr:rmvl-diameter-two {level=3}
设$G$是有$n$个顶点的图，任意两个不同顶点要么相邻，要么有公共邻点。假设删去任意一条边，$G$就失去这一性质。两边几乎相等的完全二部图是一个约有$\frac{n^2}{4}$条边的例子。本题表明$G$至多有$\left( \frac{1}{4} + o(1) \right) n^2$条边。

1. 设$E_1$为图$G$中不属于任何三角形的边的集合。证明对每一条其他边$e$，存在一对不相邻的顶点$\varphi(e) = \{x, v\}$，它们恰有一个公共邻点$y$，使得$e$是$xy$或$yv$。
2. 设$Q$为所有对$\varphi(e)$的集合，设$D$为两条边$e$满足$\varphi(e)$的对数。证明$e(G) = \lvert E_1 \rvert + \lvert Q \rvert + D$。
3. 证明$D = o(n^2)$。（每个计入$D$的对给出一个三元组$\{x, y, v\}$。把每个顶点随机放入三个类之一，只保留第二类的顶点是$y$的三元组，以及第一类和第三类中的顶点分别是$x$和$v$的三元组。）
4. 设$F$为边集为$E_1 \cup Q$的图。设$b$是$G$中$a$的邻点，设$q_b(a)$是$Q$中以$b$为公共邻点的对$\{a, c\}$的个数。证明$d_F(a) \le n - d(b) + q_b(a)$。
5. 对所有$b \in N(a)$取平均，再对所有$a$求和，其中$d(a) \ge \sqrt{n}$成立。证明$2 \lvert F \rvert \le n^2 - 2 e(G) + 3 n^{3/2}$，从而完成证明。
:::

::: exercise exr:rmvl-two-graphs {level=3}
1. 设$H_1$和$H_2$分别是$h_1$个和$h_2$个顶点的图，每个至少有一条边，并设$\varepsilon > 0$。证明存在$\delta > 0$，使得每个有$n$个顶点且对$i = 1, 2$至多有$\delta n^{h_i}$个$H_i$的图，删去至多$\varepsilon n^2$条边后既不含$H_1$也不含$H_2$。
2. 现在同时考虑所有奇圈。证明对每个$\varepsilon > 0$，存在$k$和$\delta > 0$具有如下性质：若有$n$个顶点的图中，对$j = 1, \dots, k$每个$C_{2j+1}$的出现次数至多为$\delta n^{2j+1}$，则删去至多$\varepsilon n^2$条边后它变为二部图。（先对短圈用第1部分，再删去小度数顶点处的边。一个顶点在最短奇圈上最多能有多少个邻点？）
:::

::: exercise exr:rmvl-seven-four {level=3}
设$f(n; 7, 4)$为$n$个点上三元组的最大个数，使得任意至多7个点的集合都不含其中4个三元组。

1. 设$S$为满足六点条件的线性三元组集合。证明不存在7个点包含$S$中的4个三元组。（假设4个三元组落在7个点上。在这4个三元组的6对中，至少有多少对有公共点？）
2. 由此推出$f(n; 7, 4) \ge \frac{n \, r_3(n)}{64}$对$n \ge 3$成立，于是$f(n; 7, 4) \ge n^{2 - \gamma}$对每个$\gamma > 0$和所有充分大的$n$成立。
3. 证明$f(n; 7, 4) \le \binom{n}{2}$对$n \ge 7$成立。$f(n; 7, 4) = o(n^2)$是否成立是一个未解决的问题。
:::

::: exercise exr:rmvl-pentagon-stability {level=3}
不用移除引理证明@thm:rmvl-stability对$H = C_5$成立。

1. 设$G$是有$n$个顶点且最小度数大于$\frac{n + 5}{3}$的图。证明若$G$含有一个三角形，则它含有$C_5$。（先找出两个共用一条边的三角形。）
2. 由@thm:tstb-aes推出：有$n \ge 15$个顶点、$\delta(G) > \frac{9n}{20}$的无$C_5$图是二部图。
3. 设$0 < \gamma \le \frac{1}{2}$。设$G$是不含$C_5$的图，有$n$个顶点、至少$\frac{n^2}{4} - \frac{\gamma}{160} n^2$条边。只要还存在度数不超过当前顶点数的$\frac{9}{20}$的顶点，就依次删去它。用@thm:esst-erdos-stone证明：$n$充分大时，删去的顶点少于$\gamma n$个。
4. 用@thm:tstb-stability完成对$r = 2$的证明。
:::

::: exercise exr:rmvl-group-corners {level=3}
设$\Gamma$是有限阿贝尔群。

1. 证明对每个$\varepsilon > 0$，存在$N_0$具有如下性质：若$\lvert \Gamma \rvert \ge N_0$，则每个至少含$\varepsilon \lvert \Gamma \rvert^2$个元素的集合$A \subseteq \Gamma \times \Gamma$都包含$(x, y)$、$(x + d, y)$、$(x, y + d)$，其中$d \ne 0$。
2. 对网格$[n]^2$，用@exr:rmvl-both-signs的记号推出$c^*(n) = o(n^2)$。取$\Gamma = \mathbb{Z}/(2n-1)$。为什么$\mathbb{Z}/n$不够？
3. 由第2部分推出@thm:rmvl-corners。
:::

::: exercise exr:rmvl-fox {level=4 source=fox2011}
本题证明 Fox 关于三角形的界：在@thm:rmvl-triangle-removal中，对常数$K$和所有$\varepsilon \le \frac{1}{4}$，可取$\frac{1}{\delta}$为高度不超过$K \log \frac{1}{\varepsilon}$的二的幂塔。

设$A$、$B$为顶点集合，$0 < \alpha \le 1$。把$A$和$B$各划分成至多$2^{32/\alpha^2}$个部分。若密度小于$\alpha$的各部分对覆盖了$A \times B$的至少$\frac{1}{8}$，则称这些划分*破碎*了顶点对$(A, B)$。若存在这样的划分，则称该顶点对是*$\alpha$-破碎*的。

1. *主要引理。* 设 $A$、$B$、$C$ 为非空顶点集，且至多有 $\frac{\alpha^3}{2048} \lvert A \rvert \lvert B \rvert \lvert C \rvert$ 个三元组 $(a, b, c) \in A \times B \times C$ 构成三角形。按以下步骤证明：对 $(B, C)$、$(A, C)$、$(A, B)$ 中的某一对，它是 $\alpha$-可破碎的。设 $B_a = N(a) \cap B$ 和 $C_a = N(a) \cap C$，其中 $a \in A$。若 $B_a$ 与 $C_a$ 之间至多有 $\frac{\alpha^3}{256} \lvert B \rvert \lvert C \rvert$ 条边，则称 $a$ 为*稀的*。
   $A$ 中至少有 $\frac{7}{8} \lvert A \rvert$ 个稀顶点。
   - 不断选取稀顶点 $a_1, a_2, \dots$，只要新顶点能为集合 $U = \bigcup_i B_{a_i} \times C_{a_i}$ 增加至少 $\frac{\alpha^2}{32} \lvert B \rvert \lvert C \rvert$ 个点对。若最后有 $\lvert U \rvert \ge \frac{1}{4} \lvert B \rvert \lvert C \rvert$，则 $(B, C)$ 是 $\alpha$-可破碎的。
   - 否则，令 $U(c)$ 为所有满足 $(b, c) \in U$ 的 $b$ 构成的集合，令 $C'$ 为所有满足 $\lvert U(c) \rvert \le \frac{1}{2} \lvert B \rvert$ 的 $c \in C$ 构成的集合。则 $\lvert C' \rvert \ge \frac{1}{2} \lvert C \rvert$。若 $A$ 中至少有 $\frac{1}{4} \lvert A \rvert$ 个顶点在 $C'$ 中少于 $\alpha \lvert C' \rvert$ 个邻居，则 $(A, C)$ 是 $\alpha$-可破碎的。
   - 否则，任取 $\lceil \frac{8}{\alpha} \rceil$ 个随机顶点 $c \in C'$。证明：以正概率，对至少一半的 $a \in A$，其中一个满足 $\lvert B_a \setminus U(c) \rvert \le \frac{\alpha}{8} \lvert B \rvert$。则 $(A, B)$ 是 $\alpha$-可破碎的。
2. *增益。* 设 $f(x) = x \log x$，并设 $f(0) = 0$。将图的顶点划分为 $V_1, \dots, V_k$，并设 $\Phi = \sum_{i,j} \frac{\lvert V_i \rvert \lvert V_j \rvert}{n^2} f(d(V_i, V_j))$，其中求和遍历所有有序对，且包含 $i = j$。证明细化不会使 $\Phi$ 变小。设 $(V_i, V_j)$ 的密度为 $d \ge 2 \alpha$，且是 $\alpha$-可破碎的。证明它的划分使 $(i, j)$ 这一项至少增加 $\frac{d}{60} \cdot \frac{\lvert V_i \rvert \lvert V_j \rvert}{n^2}$。
3. *收尾。* 设要使图成为无三角形图，至少需要删除超过 $\varepsilon n^2$ 条边。取 $t \ge \frac{\varepsilon}{3} n^2$ 个边不相交的三角形，令 $G_0$ 为它们的并，并令 $p = \frac{6t}{n^2}$ 和 $\alpha = \frac{p}{24}$。对于分成 $k$ 个部分的划分，证明至少 $\frac{t}{2}$ 个三角形的三对密度都不低于 $2 \alpha$，且三个部分的大小都不小于 $\frac{pn}{24k}$。若 $G_0$ 的三角形太少，则推得细化使 $\Phi$ 至少增加 $\frac{p}{360}$。这可能发生多少次？
:::

## 讨论一下

1. 向朋友解释：一个三元组系统只对6个点有条件，为什么当 $n$ 很大时，三元组的数目必定少于 $\frac{n^2}{1000}$？哪一步在小例子中看不出来？
2. *讲一讲。* 准备一节十分钟的课，讲从角到罗特定理的思路。画出网格和对角线 $x - y = s$，让听众找出等差数列的位置。
3. 对一个大型社交网络的27名随机用户进行测试，发现其中没有三人相互认识。你可以得出什么结论，又不能得出什么结论？
4. 项目：修改 @sec:rmvl-computing 中的程序，使其找出 $\{1, \dots, n\}$ 中不含四项等差数列的最大集合。你能做到哪一步？搜索中哪个检验必须修改？
