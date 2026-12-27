---
title: 练习
---

::: exercise exr:zara-four {level=1}
1. 写出一个有 4 行、4 列、9 个 1 且不含矩形的矩阵。
2. 证明该类矩阵的每一列中，有 3、2、2、2 个 1，且顺序不定。
3. 证明所有这样的矩阵在行和列重新排列后都相同。
:::

::: exercise exr:zara-thirteen {level=1}
1. @thm:zara-kst-matrix为$z(13, 13; 2, 2)$提供了怎样的上界？它与@thm:zara-reiman的界限相比如何？
2. @thm:zara-kst-matrix为$z(13, 13; 3, 3)$提供了怎样的上界？
:::

::: exercise exr:zara-squares-seven {level=1}
1. 列出模 7 的非零平方数和非二次剩余。
2. 在含49个元素的域$\mathbb{F}_7[\sqrt 3]$中，计算$(2 + \sqrt 3)(1 + 2 \sqrt 3)$以及$2 + \sqrt 3$的逆元。用范数检验这个乘积。
3. 假设在@sec:zara-norm-graph的构造中，对于$p = 7$，取$d = 2$。找出两个都不为零、但乘积为零的元素。
:::

::: exercise exr:zara-norm-nine {level=1}
在$\mathbb{F}_3[\sqrt 2]$中运算。

1. 计算$1 + 2 \sqrt 2$的范数和逆元。
2. 计算$1 + \sqrt 2$的各次幂，直到八次幂。会出现哪些元素？
:::

::: exercise exr:zara-six {level=2}
证明$z(6, 6; 2, 2) = 16$。对于下界，从费诺平面中删去一个点和一个直线。
:::

::: exercise exr:zara-order-three {level=2}
1. 在阶为$q$的射影平面上，每个点恰好位于$q + 1$条线上，且两条不同的直线恰有一个交点。
2. 取点$0, 1, \dots, 12$，并对每个$i$取集合$\{i, i + 1, i + 3, i + 9\}$，数按模13计算。证明这13个集合是阶为3的射影平面的直线。它的关联矩阵有多少个1？
3. 推导出 $z(12, 12; 2, 2) \ge 45$。
:::

::: exercise exr:zara-k23 {level=2}
1. 设$G$是一个不含$K_{2,3}$的图，有$n \ge 1$个顶点。数每个顶点的邻点对，并证明$e(G) \le \frac{n}{4} \left( 1 + \sqrt{8n - 7} \right)$。
2. 车图以4×4棋盘的16个格子作为顶点。若两个格子在同一行或同一列，则它们相邻。证明该图与$K_4$达到界限。
:::

::: exercise exr:zara-paths {level=2}
设$k \ge 1$。证明一个有$n$个顶点、不包含$k$条边的路径的图，至多有$\frac{(k - 1) n}{2}$条边。证明如果$k$整除$n$，则对某个图等号成立。对$n$用归纳法；在一个度数较大的连通图中，把最长路径闭合成一个环。
:::

::: exercise exr:zara-trees {level=2}
设$T$是一棵有$k \ge 2$条边的树。

1. 证明：每一个顶点度数至少为$k$的图都包含$T$。
2. 由此得出，对每个$n \ge 1$，都有$\operatorname{ex}(n, T) < (k - 1) n$。
3. 证明在第1部分中，度数至少为$k - 1$是不够的。
:::

::: exercise exr:zara-loops {level=2}
设$p$是奇素数。如果$N(A + A) = a^2$，我们就说范数图的顶点$(A, a)$有一个环。

1. 证明恰好有$p^2 - 1$个顶点带有环。
2. 推导出范数图有 $\frac{1}{2} (p^2 - 1)(p^3 - p^2 - 1)$ 条边。验证 $p = 3$ 和 $p = 7$ 在 @ex:zara-norm-three 中的数值。
:::

::: exercise exr:zara-eight-cycle {level=2}
设 $k \ge 2$，设 $p$ 为一个素数。

1. 设$z \ne w$在$\mathbb{F}_p$中，且$s, t \in \mathbb{F}_p$不等于0。证明$0$、$t \, \gamma(z)$、$t \, \gamma(z) + s \, \gamma(w)$和$s \, \gamma(w)$是$W_k(p)$中一个环$C_8$上的点。
2. 设$k \ge 4$。证明$W_k(p)$中的每个$C_8$都来自这样一个平行四边形：把原来的0换成任意一点$x$后，它是这个平行四边形的一个角。由此得出，$W_k(p)$恰好有$\frac{1}{8} p^{k+1} (p - 1)^3$个长度为8的环。
:::

::: exercise exr:zara-rhombus {level=2}
1. 证明：单位距离图中的四元环一定是菱形：它的四个点$a, b, c, d$按这个顺序满足$a + c = b + d$。
2. 设$v_1, \dots, v_k$是平面中长度为1的向量，使得$2^k$个和$\sum_{i \in S} v_i$（其中$S \subseteq \{1, \dots, k\}$）互不相同。为什么这样的向量一定存在？证明这$n = 2^k$个和中，至少有$\frac{1}{2} n \log_2 n$对的距离为1。
:::

::: exercise exr:zara-forest {level=3}
设$H$是一个有$h$个顶点且至少有两条边的森林。

1. 证明对每个$n \ge 1$，都有$\lfloor n/2 \rfloor \le \operatorname{ex}(n, H) < (h - 2) n$。
2. 设$s \ge 2$，并设$H$由$s$条互不相交的边组成。证明$n \to \infty$时$\operatorname{ex}(n, H)/n \to s - 1$。
3. 设$H$是一个有$s \ge 2$条边的星形图。求$\operatorname{ex}(n, H)/n$的极限，并与第2部分进行比较。
:::

::: exercise exr:zara-unit-four-thirds {level=3}
1. 设$P$是平面上的$n$个点，其中有$U$对点的距离为1。以$P$中每个点为圆心画半径为1的圆。按照@exr:altr-unit-circles的做法，但保留所有常数。证明存在一个有$n$个顶点、至少$U - n$条边、交叉数至多为$n^2$的图。
2. 由@thm:altr-crossing-lemma推得$U \le 5 n^{4/3}$。
3. 在$\mathbb{R}^4$中取点$\frac{1}{\sqrt 2} (\cos \alpha, \sin \alpha, 0, 0)$和$\frac{1}{\sqrt 2} (0, 0, \cos \beta, \sin \beta)$。证明对每个$n \ge 1$，$\mathbb{R}^4$中的某$n$个点之间至少有$\lfloor n^2/4 \rfloor$对距离为1。
:::

::: exercise exr:zara-theta {level=3}
证明对任意的 $n \ge 1$ 都成立 $\operatorname{ex}(n, \theta_{3,3}) < 30 \, n^{4/3}$。按照 @thm:zara-bondy-simonovits 的证明方法，使用二部图 $G'$ 中的层次 $V_0 = \{x\}$、$V_1$、$V_2$、$V_3$，且该图中不含 $\theta_{3,3}$，所有顶点的度都大于 $\delta = 15 \, n^{1/3}$。

1. 证明$V_1$与$V_2$之间的边数少于 $3 (\lvert V_1 \rvert + \lvert V_2 \rvert)$。寻找一个一端为 $x$ 的 theta 图。
2. 给$V_2$中每个顶点在$V_1$中指定一个邻居作为其父节点。证明$V_3$中某顶点在$V_2$中的邻居至多有两个不同的父节点。
3. 证明在$V_2$与$V_3$之间少于$6 (\lvert V_2 \rvert + \lvert V_3 \rvert)$条边。
4. 完成证明。
:::

::: exercise exr:zara-girth-deletion {level=3}
设 $k \ge 2$。

1. 设 $0 < b < 1$，且 $p = n^{b - 1}$。比较 $G(n, p)$ 的平均边数与其长度为 $2k$ 的圈的平均个数，随着 $n \to \infty$。对哪些 $b$，当 $n$ 很大时，第二个数小于第一个数？解释为什么给出 @eq:zara-deletion 的方法不能给出一个围长大于 $2k$、边数为常数倍的 $n^{1 + 1/k}$ 的图。
2. 证明：一个有 $n \ge 1$ 个顶点、围长大于 $2k$ 的图，边数少于 $n^{1 + 1/k} + n$。
:::

::: exercise exr:zara-equality-graph {level=4 source=furedi1996a}
设图 $G$ 有 $n$ 个顶点，且不含 $C_4$，则 Reiman 界为 $e(G) \le \frac{n}{4} (1 + \sqrt{4n - 3})$。

1. 假设等式成立。证明$G$中任意两个顶点有且仅有一个公共邻居，且所有顶点的度数都相等。
2. 由@thm:srg-friendship推出$n = 3$和$G = K_3$。
3. 设 $q \ge 2$ 是一个不是完全平方数的整数，设 $M$ 是阶为 $q$ 的射影平面的对称关联矩阵。计算 $M^2$，并用迹证明 $M$ 的对角线上恰好有 $q + 1$ 个 1。
4. $M$ 给出的是 $q^2 + q + 1$ 个顶点上的什么不含 $C_4$ 的图？它有多少条边？
:::

::: exercise exr:zara-triples {level=2 compute=true}
编写一个程序，构造 $p = 5$ 的范数图，并按共同邻居的个数统计顶点三元组。通过统计“一个顶点和它的三个邻居”的对来检验结果。然后把条件 $N(A + B) = ab$ 换成 $N(A - B) = ab$。哪些数发生了变化？
:::

::: exercise exr:zara-lean {level=2 lean=true}
1. 在 Lean 中证明：一个 3×3、元素为 0 和 1 的矩阵，若不含矩形，则至多有 6 个 1。并证明 6 可以达到。
2. 思考：第 1 部分的证明是对所有矩形求条件之和。同样的求和对 $n$ 行 $n$ 列的矩阵会得到什么？这是一个好的上界吗？
:::

## 讨论

1. 一位朋友说：“7×7 表格的上界是在数点对，所以最好的表格一定来自几何。”对于 $n = 7$，这句话哪一部分是对的？对于 $n = 8$，哪里出了问题？
2. 范数图和图 $W_k(p)$ 都使用素数 $p$。在这两个证明中，我们在哪里用到了“模 $p$ 的每个非零数都有逆元”？
3. 偶圈的界是对从一个顶点出发的各层来证。用一幅图解释为什么短圈是难点，以及一个带弦的长圈如何消除这个难点。
4. 关于旧猜想的新结果，有时在审稿人读过之前就以预印本的形式出现了。你在自己的工作中会怎样使用这样的结果？
