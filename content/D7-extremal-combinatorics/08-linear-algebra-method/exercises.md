---
title: 练习
---

::: exercise exr:ldim-four-clubs {level=1}
四个人想在奇数规则下组成四个俱乐部：每个俱乐部的大小都是奇数，任意两个俱乐部的共同成员数都是偶数。找出所有四个俱乐部的列表。如果俱乐部的顺序不重要，这样的列表共有多少个？
:::

::: exercise exr:ldim-size-one {level=1}
1. 为什么集合族$\{1\}, \dots, \{n\}$是奇数规则下的最大族？
2. 对于哪些$n$，它是唯一的最大族？
:::

::: exercise exr:ldim-k5-bicliques {level=1}
1. 把$K_5$分解成四个二部子图，其中一个是$K_{2,2}$。
2. 证明：把$K_5$分解成四个二部子图的任何一种方法，都至少包含三个星。这里，星是指一侧只有一个顶点的二部子图。
:::

::: exercise exr:ldim-pair-points {level=1}
取@ex:ldim-pairs中的10个点$e_i + e_j$，其中$n = 4$。

1. 有多少个其他点到给定点的距离是$\sqrt 2$？有多少个点的距离是2？
2. 连接距离为2的两个点。你会得到哪个有名的图？
3. 现在取芬诺平面七条直线$\{i, j, k\}$上的点$e_i + e_j + e_k$，这些点位于$\mathbb{R}^7$中。会出现哪些距离？
:::

::: exercise exr:ldim-odd-odd {level=2}
设$\mathcal{F}$是$[n]$的若干互不相同的子集组成的集合族，$n \ge 1$，并且所有子集的大小都是奇数，任意两个子集的交集大小也都是奇数。证明$\lvert \mathcal{F} \rvert \le 2^{\lfloor (n-1)/2 \rfloor}$，并且这个上界可以达到。

*提示。*设$v_1, \dots, v_m$是$\mathbb{F}_2$上的关联向量。考察向量$v_i + v_1$，然后把$v_1$加入它们的张成空间。
:::

::: exercise exr:ldim-fano {level=2}
1. 集合$\{i, i + 1, i + 3\}$（$i = 1, \dots, 7$，数在$[7]$中按模7计算）是一个芬诺平面的直线。验证它们在@thm:ldim-fisher中取等号。求出这些集合在$7 \times 7$矩阵$A$中的$\det(A A^{\mathsf T})$和$\lvert \det A \rvert$。
2. 假设$[n]$中有$n$个互不相同的子集，它们的大小都是$k$，任意两个子集恰好有$\lambda$个公共元素，并且$1 \le \lambda < k$。证明：$[n]$中的每个元素都恰好出现在$k$个集合中。
:::

::: exercise exr:ldim-one-distance {level=2}
证明：在$\mathbb{R}^n$中，如果任意两个不同的点距离都相同，那么这样的点最多有$n + 1$个。并证明$n + 1$个点是可能的。

*提示。*把一个点移到0，再计算其余点的内积。
:::

::: exercise exr:ldim-lines {level=2}
1. 给定平面上的$n \ge 3$个点，它们不全在一条直线上。画出所有包含至少两个给定点的直线。用@thm:ldim-fisher证明这样的直线至少有$n$条。
2. 对每个$n \ge 3$，找出一个恰好有$n$条直线的点集。
3. 你用了哪些直线的性质？陈述一个关于有限集的子集族的定理，该定理具有相同的证明。
:::

::: exercise exr:ldim-two-sizes {level=2}
设$f(n, k, L)$是$[n]$的$k$元子集族的最大大小，要求任意两个成员的交集大小都在$L$中。

1. 证明当$n \ge 2$时$f(n, 2, \{0, 1\}) = \binom{n}{2}$，所以这里@thm:ldim-ray-chaudhuri-wilson是精确的。
2. 设$n \ge k \ge 3$。证明$f(n, k, \{k - 2, k - 1\}) \ge \binom{n-k+2}{2}$。
3. 对所有的$n \ge 6$，求$f(n, 3, \{1, 2\})$。
4. 证明$f(7, 3, \{0, 1\}) = 7$。定理给出了什么？
:::

::: exercise exr:ldim-sphere {level=2}
1. 设$X$是$\mathbb{R}^n$中的两距离点集，且所有点都在同一个球面上。证明$\lvert X \rvert \le \frac12 n (n + 3)$。
2. 对$n = 2$举一个取等号的例子。
3. 证明点集@ex:ldim-pairs位于一个球面上。它到边界的距离是多少？
:::

::: exercise exr:ldim-weak-triangles {level=2}
设 $n \ge 3$。

1. 证明：一个具有 $n$ 个顶点的图是弱 $K_3$-饱和的，当且仅当它是连通的。
2. 从一棵树到$K_n$需要多少步，如果每步增加一条边？
3. 现在在每一轮开始时，加入所有允许的边。具有$n$个顶点的路径需要多少轮？
:::

::: exercise exr:ldim-plane {level=2}
1. 设$P, Q, R, S$为平面上的点，使得$PQR$和$QRS$是边长为1的两个等边三角形，且$P \ne S$。距离$PS$是多少？在使用3种颜色进行着色时，若任意距离为1的两点颜色不同，$P$和$S$的颜色会呈现什么样子？
2. 将图形翻转 $P$，使得 $S$移动到距离 $S$为1的点 $S'$。推得 $\chi(\mathbb{R}^2) \ge 4$。
3. 最小的$n$是多少，使得@eq:ldim-chi-prime结合$p = 2$的结果大于4？
:::

::: exercise exr:ldim-cube {level=2 compute=true}
1. 编写一个程序，找出立方体$\{0, 1\}^5$中最多可以有多少个顶点，使得仅出现两种距离。这两种距离是什么？
2. 用语言描述这样一个大小的集合，并证明对这两个距离不存在更大的集合。
3. 将你的数与@thm:ldim-two-distance比较。你得到$\{0, 1\}^4$和$\{0, 1\}^6$的值是多少？
:::

::: exercise exr:ldim-lean {level=2 lean=true}
1. 在 Lean 中证明：任意 $n + 1$ 个 $\mathbb{F}_2^n$ 维向量存在一个非空子族，其向量和为 0。使用 Mathlib 中的 `LinearIndependent.fintype_card_le_finrank`。
2. 推导一个关于俱乐部的命题：在 $n + 1$ 俱乐部中，对于 $n$ 个人，存在至少一个俱乐部，使得每个人恰好参加其中偶数个俱乐部。
:::

::: exercise exr:ldim-nonuniform {level=3}
设$L$为一组$s$个非负整数，设$\mathcal{F} = \{A_1, \dots, A_m\}$为一组互不相同的$[n]$的子集，子集的大小可以任意，且满足$\lvert A_i \cap A_j \rvert \in L$对所有$i \ne j$成立。本题表明$m \le \sum_{i=0}^{s} \binom{n}{i}$。

1. 将集合按$\lvert A_1 \rvert \le \dots \le \lvert A_m \rvert$排序，令$v_i \in \mathbb{R}^n$为关联向量。定义$f_i(x) = \prod_l (v_i \cdot x - l)$，其中$l$遍历$L$中满足$l < \lvert A_i \rvert$的成员。证明$f_i(v_i) \ne 0$，且对$j < i$有$f_i(v_j) = 0$。
2. 证明$f_1, \dots, f_m$作为在$\{0, 1\}^n$上的函数是线性无关的。
3. 证明所有$f_i$位于定义在$\{0, 1\}^n$上的函数空间中，该空间的维数至多为$\sum_{i=0}^{s} \binom{n}{i}$。（在集合$x_i^2 = x_i$上。）
4. 证明该上界对所有 $n \ge s \ge 0$均可达。
:::

::: exercise exr:ldim-raigorodskii {level=3}
设$a > b \ge 0$和$n \ge a + b$。设$V$为$\{-1, 0, 1\}^n$中恰好有$a$个entry为1且有$b$个entry为$-1$的所有向量的集合。设$p$为一个素数，且$\frac12 (a + 3b) < p \le a + b$成立。

1. 证明：在$V$中，当$x \ne y$成立时，$x \cdot y$模$p$同余于$a + b$当且仅当$x \cdot y = a + b - p$成立。那么$x$与$y$之间的距离是多少？
2. 设$X \subseteq V$中没有两个向量距离相等。证明$\lvert X \rvert \le D$，其中$D$是所有满足$y_1^{c_1} \cdots y_n^{c_n}$且$c_i \in \{0, 1, 2\}$$\sum_i c_i \le p - 1$的单项式个数。使用域$\mathbb{F}_p$上的多项式，如@exr:ldim-nonuniform所示。
3. 证明对每个实数$q$，当$0 < q < 1$成立时，有$D \le q^{-(p-1)} (1 + q + q^2)^n$。
4. 取 $a \approx 0.3 n$、$b \approx 0.06 n$、$p \approx 0.24 n$ 和 $q = 0.23$。证明对所有充分大的 $n$，有 $\chi(\mathbb{R}^n) \ge 1.238^n$。
:::

::: exercise exr:ldim-parts {level=3}
设地面集合是若干有限集合的不相交并集$X_1, \dots, X_q$，设$a_1, \dots, a_q$和$b_1, \dots, b_q$为至少等于0的整数。对$i = 1, \dots, m$，设集合$A_i, B_i$，使得对所有$i$和$k$，有$\lvert A_i \cap X_k \rvert = a_k$和$\lvert B_i \cap X_k \rvert = b_k$。假设对所有$i$，有$A_i \cap B_i = \emptyset$，且对所有$i < j$，有$A_i \cap B_j \ne \emptyset$。

1. 证明 $m \le \prod_{k=1}^{q} \binom{a_k + b_k}{a_k}$。为每个 $X_k$做一个行列式，并将它们相乘。
2. 设$M$和$N$为$K_{\mu,\nu}$的边，有$\mu$和$\nu$个顶点，设$1 \le s \le \mu$和$1 \le t \le \nu$。从包含所有这些顶点的子图$G$开始。每一步添加一条缺失的边，连接$M$和$N$，从而在$M$中形成一个包含$s$个顶点的$K_{s,t}$的副本，在$N$中形成一个包含$t$个顶点的副本。假设这样的步骤最终得到$K_{\mu,\nu}$。证明$G$至多缺失$(\mu - s + 1)(\nu - t + 1)$条边，并且这种情况是可能的。
:::

::: exercise exr:ldim-odd-cover {level=3}
设$n \ge 2$，设$(X_1, Y_1), \dots, (X_m, Y_m)$是$K_n$的双部子图，使得$K_n$的每条边恰好出现在其中奇数个这样的子图中。

1. 求矩阵$J - I$在模$\mathbb{F}_2$下的秩，并证明$m \ge \lfloor n/2 \rfloor$。
2. 验证这四个二部图覆盖了$K_8$中的每条边奇数次：$\{3,4,5\}$和$\{6,7,8\}$；$\{1,4,7\}$和$\{2,5,8\}$；$\{1,3,8\}$和$\{2,4,6\}$；$\{1,5,6\}$和$\{2,3,7\}$。哪些边被覆盖了三次？
3. 证明第1部分的界在$n = 3$处无法达到。
:::

::: exercise exr:ldim-mod-six {level=4 source=grolmusz2000}
@thm:ldim-frankl-wilson在模6下不成立。这篇引导性阅读构建了包含$k \equiv 0 \pmod 6$的$k$-集合族，其中任意两个成员的交集大小均不能被6整除。在包含$h$个元素的基集中，这类集合族的成员数量超过$\binom{h}{5}$个。

1. 兰兰证明@thm:ldim-frankl-wilson为何在$p = 6$和$L = \{1, 2, 3, 4, 5\}$中失效？
2. 对于$j \ge 0$成立：当且仅当$8 \mid j$、$\binom j1$、$\binom j2$、$\binom j4$均为偶数，且$9 \mid j$成立当且仅当$\binom j1$和$\binom j3$都能被3整除。
3. 推导出存在一个在71个变量上、具有整数系数且次数不超过8的多项式$Q$，使得对于$x \in \{0, 1\}^{71}$，$Q(x)$能被6整除当且仅当$x = 0$。
4. 对于 $q \ge 2$，令 $[q]^{71}$ 为从 $[q]$ 中选取的、长度为 71 的 $w$ 的单词集合。将 $Q(1 - z_1, \dots, 1 - z_{71})$ 表示为不同变量 $z_i$ 的乘积之和，系数属于 $\{0, \dots, 5\}$，模 6。使用这些项来定义每个单词 $w$ 对应的集合 $S_w$，使得 $\lvert S_w \cap S_{w'} \rvert$ 是该和的值，其中当 $w_i = w'_i$ 成立时取 $z_i = 1$，否则取 $z_i = 0$。
5. 证明当$q$较大时，这就是我们想要的族。然后查阅资料，了解如何选择变量数量以获得更大的族。
:::

## 谈谈它

1. 向朋友解释：在奇数规则下，100 个人为什么最多只能组成 100 个俱乐部。不要用“向量”和“维数”这两个词。你能讲到哪一步？
2. 奇数规则与偶数规则仅差一个词。在证明@thm:ldim-oddtown的过程中，哪一步对偶数规则失效了？又由什么来替代？
3. 一个位于$\mathbb{R}^{1325}$的集合需要超过1326个更小直径的部分。这对你对空间的图像意味着什么？在高维情况下，你仍然信任平面的哪些事实？
4. 小项目：选择一个关于大小与模 3 下交集的规则。用程序找出$n \le 6$的最大家族，猜测一个公式，并用$\mathbb{F}_3$上的向量寻找证明。
