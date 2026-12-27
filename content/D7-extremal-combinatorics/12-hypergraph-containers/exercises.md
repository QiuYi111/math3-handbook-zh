---
title: 练习
---

::: exercise exr:hcon-two-densities {level=1}
计算$m_2(K_{3,3})$和$m_2(K_5)$。不要忘记真子图。哪些幂$n^{-1/m_2(H)}$属于这些图？
:::

::: exercise exr:hcon-four-cycles {level=1}
设$n \ge 5$。设$\mathcal{C}_n$为顶点是$[n]$中所有数对的4-一致超图，其边是$K_n$中4圈的边集。

1. 它有多少个顶点和边？
2. 计算 $\Delta_1, \Delta_2, \Delta_3$ 和 $\Delta_4$。
3. 在条件@eq:hcon-condition与$\ell = 1$允许的范围内，最大的$r$是多少？
:::

::: exercise exr:hcon-maximal-five {level=1}
设$G$是五个顶点上的无三角形图，并且加入任一条新边都会产生三角形。

1. 证明$G$是一个5圈或一个完全二部图。
2. 在顶点集$[5]$上有多少个这样的图？
:::

::: exercise exr:hcon-sum-free-four {level=1}
列出$[4]$的所有和无子集。其中哪些不被更大的无和子集包含？
:::

::: exercise exr:hcon-path-seven {level=2}
按顶点$1, 2, \dots, 7$的顺序构成的路径上，用$R = 3$运行@alg:hcon-graph-container。

1. 求当$I = \{2, 5, 7\}$时和当$I = \{1, 3, 7\}$时的$S(I)$与$A(I)$。
2. 列出所有指纹及其对应的集合 $A(I)$。每个指纹包含多少个独立集合？
:::

::: exercise exr:hcon-same-fingerprint {level=2}
设$G$为一个顶点有序的图，且设$R \ge 0$。

1. 设$I$为独立集，$S = S(I)$和$A = A(I)$如@alg:hcon-graph-container中定义。证明指纹为$S$的独立集恰好是集合$S \cup T$，其中$T$是$A$的独立子集。用此检查@ex:hcon-cycle表中的数值。
2. 我们修改第3步。如果$I$中有最大度的顶点，就取其中第一个。否则取第一个最大度顶点。这样选择就依赖于$I$。证明指纹相同的两个独立集仍有相同的容器。（如果把$S$换成题目中的$I$，算法会选哪个顶点？）
:::

::: exercise exr:hcon-regular {level=2}
设$G$是一个有$n$个顶点的图，其中每个顶点的度为$d \ge 1$，且设$0 < \varepsilon \le 1$。

1. 证明对每个顶点集$U$，都有$2 e(G[U]) \ge d (2 \lvert U \rvert - n)$。
2. 使用@alg:hcon-graph-container，取$R = (1 + \varepsilon) \frac n2$。证明每个指纹至多有$\frac{n}{\varepsilon d}$个元素。
3. 由此得出$G$的独立集个数至多为$2^{(1/2 + \eta(d)) n}$，其中$\eta(d)$与$n$和$G$无关，且当$d \to \infty$时$\eta(d) \to 0$。
4. 设$2d$整除$n$。构造一个至少有$2^{n/2}$个独立集的图。
:::

::: exercise exr:hcon-few-triangles {level=2}
设$W$是1000个顶点上的图，至多有$10^6$个三角形。

1. 设$W$有$245\,000$条边。证明：删去至多$11\,000$条适当的边后，它成为二部图。
2. 由@lem:tstb-far，$W$最多能有多少条边？
3. 图$K_{1000}$有$\binom{1000}{3}$个三角形。其中$10^6$占多少？
:::

::: exercise exr:hcon-lower-bound {level=2}
某个固定图的子图给出了下界$F_n(K_3) \ge 2^{\lfloor n^2/4 \rfloor}$。现在我们使用所有与Turán图同构的图。

1. 对于$n \ge 4$，设$A \cup B = [n]$为划分且$\lvert A \rvert = \lfloor n/2 \rfloor$。独立地以概率$\frac12$连接$A$中的每个顶点与$B$中的每个顶点。证明当$n \to \infty$时，该图连通的概率趋于1。（$A$中的两个顶点何时有公共邻居？）
2. 由此得出$F_n(K_3) \ge \big( \frac12 - o(1) \big) \binom{n}{\lfloor n/2 \rfloor} 2^{\lfloor n^2/4 \rfloor}$。
3. 为什么这不与@thm:hcon-count矛盾？
:::

::: exercise exr:hcon-density {level=2}
设$H$是一个含环的图。

1. 证明$m_2(H) > 1$。
2. 证明$m_2(H) > \frac{e(H)}{v(H)}$，并由此得出：对$H$的每个至少含一个顶点的子图$F$，都有$m_2(H) > \frac{e(F)}{v(F)}$。
3. 这说明了关于密度$n^{-1/m_2(H)}$以及在$G(n, p)$中出现$H$的阈值（@thm:gnp-subgraph-threshold）的什么？
4. 对哪些至少有一条边且至少有三个顶点的图$H$，有$m_2(H) < \frac{e(H)}{v(H)}$？
:::

::: exercise exr:hcon-progression-degrees {level=2}
设$k \ge 3$和$n \ge 4(k-1)$。设$\mathcal{P}$为顶点集$[n]$上的$k$-一致超图，其边是满足$\{a, a + d, \dots, a + (k-1) d\} \subseteq [n]$且$d \ge 1$的等差数列。

1. 证明 $e(\mathcal{P}) \ge \frac{n^2}{4(k-1)}$。
2. 证明$\Delta_1(\mathcal{P}) \le 2n$，并对$2 \le \ell \le k$证明$\Delta_\ell(\mathcal{P}) \le \binom k2$。
3. 设 $n \ge 8(k-1)$。证明条件 @eq:hcon-condition 对于 $r = \big\lfloor \frac{n}{8(k-1)} \big\rfloor$ 和 $b = \big\lceil k^2 n^{1 - 1/(k-1)} \big\rceil$ 成立。
:::

::: exercise exr:hcon-count-containers {level=2}
对@thm:hcon-random-turan的一个更短证明没有用到$S$属于$G(n, p)$这一事实。它对所有容器取并集界，每个容器的概率为$\exp \big( {-\frac{\varepsilon^2}{20} p \binom n2} \big)$。这个证明对哪些$p$成立？与定理比较。
:::

::: exercise exr:hcon-two-uniform {level=3}
设$G$是有$N$个顶点的图，每个顶点的度为$d \ge 1$。它是一个2-一致超图。

1. 在@lem:hcon-container中选取$b$和$r$，先使$r$尽可能大，再使$b$尽可能小。引理给出什么？
2. 用@alg:hcon-graph-container（取$R = \frac34 N$）代替该引理。（@exr:hcon-regular的第1部分会有帮助。）对指纹和容器你得到什么界？
3. 兰兰和本在$k = 2$和@alg:hcon-graph-container的引理第一轮证明中有什么主要区别？@sec:hcon-graphs的引理证明中，哪一部分没有对应内容？
:::

::: exercise exr:hcon-k2t {level=3}
设$t \ge 2$已固定。证明$[n]$上不含子图$K_{2,t}$的图至多有$2^{C n^{3/2}}$个，其中$C$只依赖于$t$。沿用@thm:hcon-c4-free的证明，并保持相同的记号。由@thm:tur-kst可得$d \le c_0 \sqrt m$，其中常数$c_0$依赖于$t$，并且和前面一样，对大的$m$，只有$d > \sqrt m/\log(m+1)$起作用。令$D = d - 1$。

1. 证明 $t$ 中不属于 $I$ 的成员在 $F_m$ 中没有公共邻居。同时证明 $F_m$ 中的 $\ell \ge 2$ 顶点在 $t - 1$ 中的公共邻居最多。
2. 设$U$是$F_m$的$u \ge 2tm/D$个顶点的集合，且设$w = \lfloor Du/(2m) \rfloor$。对每个$x \in U$，选取$D$个$F_m$中的邻居。对每个顶点$z$，令$U_z$为所有选择$z$的$x \in U$的集合。将$U_z$分成恰好含$w$个元素的块，余下部分少于$w$个元素。证明至少有$\frac{Du}{2w}$个块。
3. 设$\mathcal{H}$是$U$上的$t$-一致超图，其边是块的所有$t$元子集。证明$\mathcal{H}$至少有$\frac{Du}{2t} \binom{w-1}{t-1}$条边，$\Delta_1(\mathcal{H}) \le D \binom{w-1}{t-1}$，并且对$\ell \ge 2$有$\Delta_\ell(\mathcal{H}) \le (t-1) \binom{w-\ell}{t-\ell}$。
4. 反复使用@lem:hcon-container与$r = \lfloor \frac{u}{2t} \rfloor$，直到剩余顶点少于$2tm/D$个。证明在常数$\gamma > 0$和所有较大的$m$下，所有指纹的总元素数至多为$m^{1/2 - \gamma}$。
5. 完成证明。
:::

::: exercise exr:hcon-random-progressions {level=3}
设$0 < \delta \le 1$。本题说明：存在常数$C$，使得若$C n^{-1/2} \le p \le 1$，则当$V_p$是$[n]$的密度为$p$的随机子集时，以趋于 1 的概率，其每个至少含$\delta p n$个成员的部分都含有一个三项等差数列。设$\eta = \frac{\delta}{4}$。

1. 由@cor:rmvl-roth，存在数$M$，使得$[M]$的每个至少含$\frac{\eta}{4} M$个成员的子集都含有一个三项等差数列。设$A \subseteq [n]$至少含$\eta n$个成员。对$d \ge 1$，考察所有等差数列$Q = \{a, a + d, \dots, a + (M-1)d\} \subseteq [n]$。证明当$d \le \frac{\eta n}{4M}$时，其中至少有$\frac{\eta n}{4}$个含$A$的至少$\frac \eta4 M$个成员。
2. 推得对于$n \ge 4M/\eta$，集合$A$中至少包含$c n^2$个三项等差数列，其中$c = \frac{\eta^2}{32 M^3}$。
3. 计算$[n]$中所有三项等差数列组成的超图的度数界，并用@cor:hcon-iterate。
4. 用@lem:hcon-union完成证明。
:::

::: exercise exr:hcon-two-colors {level=3}
证明存在常数$C$，满足：若$C n^{-1/2} \le p \le 1$，则以趋于 1 的概率，对$G(n, p)$的边作任意二染色，都会出现一个三边同色的三角形。对$\varepsilon = \frac{1}{1000}$用@thm:hcon-containers，并设$K$为其常数。

1. 设$W_1$和$W_2$是$[n]$上的图，二者都少于$\varepsilon n^3$个三角形，设$D$是$[n]$中不属于其中任何一个的顶点对之集合。证明对所有充分大的$n$有$\lvert D \rvert \ge \frac{n^2}{60}$。（用两种颜色对$K_6$的边作任意染色，都存在一种颜色的三角形。）
2. 假设对$G(n, p)$存在一种没有单色三角形的染色。那么，两个颜色类的指纹$S_1$和$S_2$，以及它们的容器集合$D$，会得出什么结论？
3. 证明这种染色的概率至多为
$$ e^{-p n^2/60} \sum_{s \le 2 K n^{3/2}} \binom{\binom n2}{s} (3p)^s , $$
且对适当的$C$而言，它趋于 0。
:::

::: exercise exr:hcon-explicit {level=4 source=baloghmorris2018}
设$0 < \varepsilon \le 1$。本题给出@thm:hcon-random-turan中三角形的数$C$：若$C n^{-1/2} \le p \le 1$，其中$C = 3 \cdot 10^9/\varepsilon^4$，则以趋于 1 的概率，$G(n, p)$的每个无三角形子图至多有$\big( \frac12 + \varepsilon \big) p \binom n2$条边。设$N = \binom n2$和$\varepsilon' = \frac{\varepsilon}{100}$。

1. 对$\mathcal{T}_n$取@ex:hcon-triangles的超图，在$E = \varepsilon' n^3$、$r = \lfloor \varepsilon' n^2 \rfloor$和$b = \lceil n^{3/2} \rceil$下使用@cor:hcon-iterate。证明当$n$足够大时，指纹至多有$K n^{3/2}$个元素，其中$K = 100 \cdot 2^{14}/\varepsilon$。
2. 用 @lem:tstb-far 证明对于 $n \ge 6/\varepsilon$ 每个容器至多有 $\big( \frac12 + \frac \varepsilon4 \big) N$ 条边。
3. 设$S$是含$s$条边的指纹，设$P_S$是$G(n, p)$中含有一个指纹为$S$且至少有$\big( \frac12 + \varepsilon \big) p N$条边的无三角形图的概率。假设$s \le \frac{\varepsilon}{4} pN$。证明$P_S \le p^s e^{-\varepsilon^2 p N/20}$。
4. 设$q = K n^{3/2}$。证明当$n \ge 2$且$p \ge C n^{-1/2}$时，$q \le \lambda p N$成立，其中$\lambda = \frac{\varepsilon^3}{400}$。再证明$\sum_{s \le q} \binom Ns p^s \le \big( \frac e\lambda \big)^{\lambda p N}$。
5. 完成证明。
:::

::: exercise exr:hcon-count-sum-free {level=2 compute=true}
设$s(n)$为$[n]$的无和子集个数。

1. 编写一个程序，求出$s(n)$对于$0 \le n \le 24$的值。
2. 看$s(n)/2^{n/2}$。偶数$n$和奇数$n$的值如何变化？
3. 为什么对奇数$n$，$s(n) \ge s(n-1) + 2^{\lfloor n/2 \rfloor}$成立？
:::

::: exercise exr:hcon-lean-path {level=2 lean=true}
用 Lean 和 Mathlib 陈述并证明：5 个顶点的路径图恰有 13 个独立集。使用`SimpleGraph.pathGraph`和`SimpleGraph.IsIndepSet`，并让核考察顶点集的$2^5 = 32$个子集。
:::

## 讨论

- 一个容器被允许包含少量三角形，这使得短名单成为可能。在数学的其他地方，问题在允许微小误差时是否会变得更简单？
- *教一教它。* 和一个小组一起玩@fig:hcon-graph-algorithm中的游戏。一个人隐藏 8-圈的一个独立集。其他人提问顶点，总是问未访问邻居最多的顶点。需要回答多少次“是”，才能使剩下的未访问顶点至多为四个？然后让一个人只记下回答“是”的顶点，让另一组据此找出容器。
- 项目：编写一个程序来计算@alg:hcon-round，并针对$[n]$中的三元组$\{x, y, x+y\}$运行该程序。证明中使用了$\delta = 2^{-k(k+1)}$作为被排除部分的上界。在你的运行中，这部分有多大？证明过程中哪一步损失最大？
