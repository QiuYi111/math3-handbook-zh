---
title: 练习
---

::: exercise exr:szrl-three-densities {level=1}
设$G$的顶点为$1, \dots, 8$，且当$i - j$模 8 同余于$1$、$-1$或$4$时，$i$和$j$相邻。令$A = \{1, 2, 3, 4\}$，$B = \{5, 6, 7, 8\}$。求$d(V, V)$、$d(A, B)$和$d(\{1, 4\}, \{5, 8\})$。对于哪些$\varepsilon$，最后一个对是反对$(A, B)$的$\varepsilon$-正则性的见证？
:::

::: exercise exr:szrl-complement {level=1}
1. 设$A$和$B$不相交，且$(A, B)$在$G$中是$\varepsilon$-正则的。证明$(A, B)$在$G$的补图中是$\varepsilon$-正则的，密度为$1 - d(A, B)$。
2. 用一个只有 2 个顶点的图，说明对$(V, V)$而言这一命题不成立。
:::

::: exercise exr:szrl-single-vertices {level=1}
设$G$有$n$个顶点和$m$条边。求划分成单个顶点时的能量，并由此得出：每种划分的能量都不超过$\frac{2m}{n^2}$。对 4 圈，求三种划分的能量：只有一个部分；两个部分各为一对相对顶点；单个顶点划分。
:::

::: exercise exr:szrl-sparse-pair {level=1}
设 $0 < \varepsilon \le 1$。证明满足 $d(A, B) \le \varepsilon^3$ 的一对 $(A, B)$ 是 $\varepsilon$-正则的。再证明$d(A, B) \ge 1 - \varepsilon^3$的情形也是如此。
:::

::: exercise exr:szrl-slicing-constants {level=2}
设$A$和$B$彼此不相交，且都与$\lvert A \rvert = \lvert B \rvert$不相交，并设$A_0 \subseteq A$和$B_0 \subseteq B$各有$\rho \lvert A \rvert$个顶点。把$A_0$的每个顶点都与$B_0$的每个顶点相连。$A$与$B$之间没有其他边。

1. 设$\varepsilon = \frac{1}{4}$和$\rho = \frac{1}{8}$成立。证明$(A, B)$是$\varepsilon$-正则的。
2. 设$A' \supseteq A_0$和$B' \supseteq B_0$各自包含$A$和$B$的一半顶点。求$d(A', B')$，并证明$(A', B')$不是$\frac{1}{4}$-正则的。将这一结果与@lem:szrl-slicing比较。
3. 设$\varepsilon = s^{-2}$，其中$s \ge 2$是整数；并设$\alpha$是有理数，满足$\varepsilon \le \alpha \le 1$。求一个$\varepsilon$-正则对，并求它的若干部分，这些部分所占比例为$\alpha$，但它们不构成$\frac{\varepsilon^{3/2}}{\alpha}$-正则对。
:::

::: exercise exr:szrl-random-pair {level=2}
设$A$和$B$是不相交的集合，各有$k$个顶点，并设$0 \le p \le 1$。以概率$p$把每个$a \in A$与每个$b \in B$相连，所有选择相互独立。设$0 < \varepsilon \le 1$。

1. 证明$(A, B)$是$\varepsilon$-正则的概率至少为$1 - 2 \cdot 4^k e^{-\varepsilon^4 k^2 / 2}$。
2. 设$\varepsilon = 0.1$。证明$k = 28\,000$个顶点就足以使概率至少为$0.99$。
:::

::: exercise exr:szrl-variance {level=2}
设$\mathcal{P}$是图$G$的顶点集的一个划分，该图有$n$个顶点和$m$条边。独立地选取顶点$u$和$v$，每个顶点被选中的概率为$\frac{1}{n}$。若$u \in V_i$且$v \in V_j$，则令$Z_{\mathcal{P}} = d(V_i, V_j)$。

1. 证明$\mathbb{E}[Z_{\mathcal{P}}] = d(V, V)$和$q(\mathcal{P}) = d(V, V)^2 + \operatorname{Var}(Z_{\mathcal{P}})$。
2. 设$\mathcal{Q}$细化$\mathcal{P}$。证明$\operatorname{Var}(Z_{\mathcal{Q}}) = \operatorname{Var}(Z_{\mathcal{P}}) + \mathbb{E}\big[ (Z_{\mathcal{Q}} - Z_{\mathcal{P}})^2 \big]$。
3. 何时$q(\mathcal{P}) = \frac{2m}{n^2}$成立？在这种情况下，描述图$G$。
:::

::: exercise exr:szrl-unequal-parts {level=2}
设$G$有$n$个顶点，并设$\mathcal{P}$由一个含$n - k + 1$个顶点的部分$W$和$k - 1$个孤立顶点组成，其中$2 \le k \le n$。

1. 证明对每个$\varepsilon > 0$，在$k^2$个有序部分对中，至多有$2k - 1$个不是$\varepsilon$-正则的。因此，当$k \ge \frac{2}{\varepsilon}$时，对任意图$G$，这样的有序对至多有$\varepsilon k^2$个。
2. 设$n \ge 40$是偶数，设$G$由两个不相交的$K_{n/2}$的副本组成，并设$k - 1 \le \frac{n}{4}$。证明$\mathcal{P}$不是@def:szrl-regular-partition意义下的$\frac{1}{3}$-正则对。
:::

::: exercise exr:szrl-sparse-graphs {level=2}
设$0 < \varepsilon \le 1$，并设$G$有$n$个顶点和$m$条边。

1. 证明：若$2m \le \varepsilon^3 n^2$，则只有一个部分的划分是$\varepsilon$-正则的。由此得出，这对所有满足$m \le n^{1.9}$和$n \ge \left( \frac{2}{\varepsilon^3} \right)^{10}$的图都成立。
2. 设$m \le n^{1.9}$，并固定$k$和$\delta > 0$。证明：当$n$充分大时，任意分成$k$个部分的均衡划分，其约化图中都没有边，无论$\varepsilon$取何值。关于这样的图，正则性引理告诉了我们什么？
:::

::: exercise exr:szrl-four-cycles {level=2}
设$G$有$n$个顶点和$m$条边，并设$d = \frac{2m}{n^2}$。

1. 用柯西-施瓦茨不等式证明$\hom(C_4, G) \ge d^4 n^4$，不要用特征值。
2. 由此得出$G$为图$d^4 n^4 - 2n^3$的标记4-圈数给出下界。
3. 一个有100个顶点和2500条边的图，根据第2部分，必须有多少个4-圈？$K_{50,50}$有多少个4-圈？
:::

::: exercise exr:szrl-paley-17 {level=2}
1. 列出模17的非零平方数。求佩利图$P(17)$中各顶点的度数和公共邻居的个数，并由此计算$\hom(C_4, P(17))$。
2. 求特征值及其重数，并由此用这些特征值算出同一个数。
3. 对每个素数 $n \equiv 1 \pmod 4$ 都有 $\hom(C_4, P(n)) = \left( \frac{n-1}{2} \right)^4 + \frac{(n-1)(n^2 + 6n + 1)}{16}$。
4. $P(17)$有多少个三角形？与性质(b)中的数$\frac{1}{6} \cdot \frac{17^3}{8}$相比较。
:::

::: exercise exr:szrl-wrong-eigenvalues {level=2}
1. 设$n$为偶数，令$G_n$由两个不相交的$K_{n/2}$的副本组成。证明$2e(G_n) = \frac{1}{2} n^2 + o(n^2)$。直接验证@thm:szrl-quasirandom中的性质(a)、(c)、(d)和(e)是否对$p = \frac{1}{2}$成立。
2. 设$n$能被3整除，令$T_n$是完全3部图，各部分的大小为$\frac{n}{3}$。求它的特征值。证明$\lambda_2 = o(n)$，但图$T_n$在密度$\frac{2}{3}$下不是准随机的。性质(e)的哪一部分不成立？
:::

::: exercise exr:szrl-compute-energy {level=2 compute=true}
使用`examples/D7/regularity`中的`Hidden`、`Energy`和`Greedy`。

1. 取四个隐藏组，每组60个顶点，随机种子为7，概率分别按行$(0.8, 0.2, 0.5, 0.1)$、$(0.2, 0.7, 0.1, 0.6)$、$(0.5, 0.1, 0.3, 0.9)$和$(0.1, 0.6, 0.9, 0.2)$选取。从一个部分开始，以$\eta = 0.02$运行六步`Greedy`。将所得能量与隐藏组的能量进行比较。
2. 对一组有240个顶点、概率为$0.5$、种子为7的情形做同样的处理。如何从能量看出这个图没有隐藏的组？
:::

::: exercise exr:szrl-lean-energy {level=2 lean=true}
在 Mathlib 中，`P : Finpartition (univ : Finset V)`是一个有限类型的划分，`P.parts`是它的各部分构成的集合，而`G.edgeDensity A B`是作为有理数的$d(A, B)$。

1. Mathlib 中的`P.energy G`与@def:szrl-energy有何不同？证明它不超过1。
2. 定义@def:szrl-energy的能量，并证明：若`V`非空，则能量不超过1。
:::

::: exercise exr:szrl-several-graphs {level=3}
设$G_1, \dots, G_r$是同一顶点集$V$上的图。设$0 < \varepsilon \le 1$。

1. 证明存在一个与这些图无关的数$M(\varepsilon, r)$，以及将$V$划分成至多$M(\varepsilon, r)$个部分的划分，使得对每个$G_t$它都是$\varepsilon$-正则的。（把$r$个能量相加。）步数如何依赖于$r$？
2. 一个学生对每个图应用@thm:szrl-regularity，并取这$r$个划分的公共加细。证明这样做可能失败：对所有充分大的偶数$n$，都存在一个有$n$个顶点的图，使得$\{V\}$是$\frac{1}{4}$-正则的，但把顶点两两配成对的划分却不是。（取一个随机图。）
:::

::: exercise exr:szrl-equitable-refinement {level=3}
设$0 < \varepsilon \le 1$和$m_0 \ge 1$。证明存在$M = M(\varepsilon, m_0)$，具有如下性质：设$G$是一个有$n \ge M$个顶点的图，设$\mathcal{A}$是$V$的一个至多含$m_0$个部分的划分。那么存在一个含$k \le M$个部分的均衡划分，其中至多有$\varepsilon k^2$个有序部分对不是$\varepsilon$-正则的。此外，它的部分中除至多$\varepsilon k$个以外，其余都包含在$\mathcal{A}$的某些部分之内。

1. 找出一个恰有$k_0 = m_0 \lceil \frac{1}{\varepsilon} \rceil$个部分的均衡划分，其中不到$m_0$个部分不包含在$\mathcal{A}$的某些部分之内。
2. 在@thm:szrl-equitable的证明的每一步中，把$\mathcal{Q}$换成它与$\mathcal{A}$的公共加细。能量和部分个数会发生什么变化？
3. 选取数$k_s$，完成证明。
:::

::: exercise exr:szrl-half-graph-count {level=3}
设$H_n$是半图。

1. 设$k \ge 1$和$n \ge 8k$。证明：把$H_n$的$2n$个顶点均衡地分成$k$个部分时，非$\frac{1}{16}$-正则的有序部分对多于$\frac{k}{9}$个。（使用@prop:szrl-half-graph的证明中的集合$I$和$J$。同一个部分对$(P, Q)$中至多能有多少个$x$？）
2. 设$k$为偶数，且$n$能被$\frac{k}{2}$整除。将顶点集均衡地分成$k$个部分，使得对每个$\varepsilon > 0$，至多有$k$个有序部分对不是正则的。
3. 当$n$充分大时，半图的一个$\varepsilon$-正则划分最多需要多少个部分？与@prop:szrl-tower比较。
:::

::: exercise exr:szrl-bipartite {level=3}
设$0 \le p \le 1$。对每个$n$，令$G_n$是二部图，其两侧为$A_n$和$B_n$，各含$n$个顶点，并设$e(A_n, B_n) = pn^2 + o(n^2)$。对$u, v \in A_n$，令$c(u, v) = \lvert N(u) \cap N(v) \rvert$。证明以下性质等价。

(a) 在所有$X \subseteq A_n$和$Y \subseteq B_n$上，$\big\lvert e(X, Y) - p \lvert X \rvert \lvert Y \rvert \big\rvert$的最大值是$o(n^2)$。

(b) $\sum_{u, v \in A_n} c(u, v)^2 \le p^4 n^4 + o(n^4)$.

(c) $\sum_{u, v \in A_n} \lvert c(u, v) - p^2 n \rvert = o(n^3)$.

(d) 对每个$\varepsilon > 0$，当$n$充分大时，对$(A_n, B_n)$是$\varepsilon$-正则的。

（对于从(c)到(d)的推导，使用@prop:szrl-codegree-test。）
:::

::: exercise exr:szrl-common-neighbors {level=4 source=alonduke1994}
设$A$和$B$是非空顶点集，满足$a = \lvert A \rvert$、$b = \lvert B \rvert$和$d = d(A, B)$，且对$u, v \in A$有$c(u, v) = \lvert N(u) \cap N(v) \cap B \rvert$。设$0 < \varepsilon \le 1$和$\theta = \frac{\varepsilon^5}{16}$。公共邻居在$\varepsilon$的幂次误差内决定正则性@alonduke1994：

1. 证明$\sum_{u, v \in A} \big( c(u, v) - d^2 b \big) \ge 0$。
2. 假设对$a^2$个有序对$(u, v)$中除至多$\theta a^2$个以外的所有有序对，都有$c(u, v) \le (d^2 + \theta) b$。证明$\sigma(A, B) \le 4 \theta a^2 b$，并由此得出$(A, B)$是$\varepsilon$-正则的。
3. 现在设$(A, B)$是$\gamma$-正则的，且满足$0 < \gamma \le 1$。证明：对除至多$4 \gamma a^2$个以外的所有有序对$(u, v)$，都有$\lvert c(u, v) - d^2 b \rvert \le 2 \gamma b$。（固定一个度数为典型值的$u$，并单独处理$\lvert N(u) \cap B \rvert < \gamma b$的情形。）
4. 可得，有序对（$(u, v)$且$c(u, v) > (d^2 + \theta) b$）的数量表明，要么$(A, B)$是$\varepsilon$-正则的，要么它不是$\frac{\varepsilon^5}{64}$-正则的。
:::

## 谈谈它

- 向一位不懂图论的朋友解释：正则性引理对于一幅关于对角线对称的大型黑白图说了什么。
- 能量、4圈的个数以及$\lVert f \rVert^2$（即@prop:szrl-rectangles的数量）都是平方和。平方项显示了什么，而仅把这些数相加显示不出什么？
- *教学演示* 在黑板上画出8个顶点配上8个顶点的半图的矩阵。让学生把行和列先切成两段，再切成四段，然后标出不是均匀灰色的块。换一种划分方式能避开这些块吗？
- 项目：选取一个有几百个顶点的真实网络。对不同的$\eta$值运行`Greedy`，并画出能量随步数的变化。与边数相同的随机图进行比较。这些部分有含义吗？
