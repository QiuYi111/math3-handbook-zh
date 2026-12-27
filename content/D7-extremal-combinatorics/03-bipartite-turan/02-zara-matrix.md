---
title: 矩阵的界
---

一列中的配对数量适用于所有$s$和$t$。我们计算一列中$s$个一的组数。@fig:zara-double-count展示了情况$s = 2$。

::: figure fig:zara-double-count {fig=d7-zara-double-count width=1}
$s = 2$ 的双重计数。 (a) 一个有 4 行 5 列的矩阵。各列中有 3、2、2、2、2 个 1。 (b) 每列中 1 的配对，作为行之间的弧。 (c) 行的配对，以及每个配对出现在多少列中。 (b) 中的总数是 $3 + 1 + 1 + 1 + 1 = 7$，(c) 中的总数是 $2 + 1 + 1 + 1 + 1 + 1 = 7$。配对 12 出现了两次，因此在行 1 和行 2 之间存在一个矩形。
:::

::: theorem thm:zara-kst-matrix (科瓦里、索斯和塔尔án)
对所有整数$m, n, s, t \ge 1$
$$ z(m, n; s, t) \le (t - 1)^{1/s} \, m \, n^{1 - 1/s} + (s - 1) \, n . $$ {#eq:zara-kst}
:::

这是**Kővári-Sós-Turán定理**的矩阵形式[@kovari1954]。证明分为两步。首先我们计算由一列及其$s$个1组成的数对。然后我们利用$s$次幂的和在所有项相等时最小。

::: proof
取一个不含$s$的$t$块全1的矩阵，设$c_j$为第$j$列中的1的个数。统计满足$(S, j)$的配对，其中$S$是$s$行组成的集合，且第$j$列在$S$的所有行中都含有1。第$j$列参与了$\binom{c_j}{s}$个配对。集合$S$最多参与$t - 1$个配对，因为$t$列会形成一个块。所以
$$ \sum_{j=1}^{n} \binom{c_j}{s} \le (t - 1) \binom{m}{s} \le \frac{(t - 1) \, m^s}{s!} . $$ {#eq:zara-count}
设 $y_j = \max(c_j - s + 1, 0)$。若 $c_j \ge s$，则 $c_j (c_j - 1) \cdots (c_j - s + 1)$ 的每一个 $s$ 因子至少为 $y_j$。若 $c_j < s$，则 $y_j = 0$。因此在两种情况下均有 $\binom{c_j}{s} \ge y_j^s/s!$，而 @eq:zara-count 得到 $\sum_j y_j^s \le (t - 1) \, m^s$。

设$\bar y$为$n$个数$y_j$的平均值。函数$y \mapsto y^s$在$y \ge 0$上是凸函数，因此$\bar y^s \le \frac{1}{n} \sum_j y_j^s$。故
$$ \bar y \le \left( \frac{(t - 1) \, m^s}{n} \right)^{1/s} = (t - 1)^{1/s} \, m \, n^{-1/s} . $$
最后对每个 $j$ 对应 $c_j \le y_j + s - 1$。因此，1 的个数是 $\sum_j c_j \le n \bar y + (s - 1) n$，且这个值最多不超过 @eq:zara-kst 的右边。
:::

::: example ex:zara-kst-numbers (这个界限有多好？)
对于$s = t = 2$和$m = n$，界限是$n^{3/2} + n$。对于$n = 7$，它是$7 \sqrt 7 + 7 \approx 25.52$，因此允许25个1。事实是21。损失来自步骤$\binom{m}{s} \le m^s/s!$以及数字$y_j$。下一节避免了$s = 2$中的两者。

矩阵的两边扮演不同的角色。对于$m = 3$和$n = 12$，界限给出$3 \sqrt{12} + 12 \approx 22.39$，所以是22。由$z(3, 12; 2, 2) = z(12, 3; 2, 2)$可知，也可用于12行3列的情况。这得到$12 \sqrt 3 + 3 \approx 23.78$，所以是23。由@prop:zara-wide可知，精确值为$12 + 3 = 15$。

对于$s = 1$的界限是$(t - 1) m$，对于$t \le n + 1$则是精确的：每行放入$t - 1$个。
:::

## 它对图像的说明

设$G$是一个顶点为$v_1, \dots, v_n$的图。其邻接矩阵在第$i$行和第$j$列有1，当且仅当$v_i v_j$是一条边。该矩阵是对称的，对角线元素均为零，且共有$2 e(G)$个1。

::: proposition prop:zara-graphs (图与矩阵)
设 $n, s, t \ge 1$。则 $2 \operatorname{ex}(n, K_{s,t}) \le z(n, n; s, t)$ 和 $z(n, n; t, t) \le \operatorname{ex}(2n, K_{t,t})$。
:::

::: proof
设$G$是一个不含$K_{s,t}$的图，有$n$个顶点，并且边数最多。假设其邻接矩阵在集合$S$的行和集合$T$的列中有一个全1的块，其中$\lvert S \rvert = s$和$\lvert T \rvert = t$。对角线为零，因此没有顶点同时属于$S$和$T$。那么集合$S$和$T$中的顶点构成$K_{s,t}$，在$G$中，与$G$的选择矛盾。因此该矩阵至多有$z(n, n; s, t)$个1。对于第二个结论，一个有$z(n, n; t, t)$个1且不含$t$×$t$全1块的矩阵，是一个有$2n$个顶点的二部图，且不含$K_{t,t}$。
:::

由$m = n$，第一个不等式和@thm:zara-kst-matrix恰好给出@thm:tur-kst关于$\operatorname{ex}(n, K_{s,t})$的界限。该定理假设了$s \le t$。对矩阵我们不需要这一假设；但对方阵，我们可以选定哪一侧是$s$。当$s < t$固定且$n$较大时，指数$2 - 1/s$比$2 - 1/t$更优。

::: example ex:zara-seven-graph (七个顶点)
对于$n = 7$和$s = t = 2$，该命题给出$\operatorname{ex}(7, C_4) \le 21/2$，因此至多为10。真实值是9（@exr:esst-c4-quotient）。图的邻接矩阵是一种特殊的矩阵：它是对称的，且对角线上全为0。@exr:zara-equality-graph表明，图只在$n = 3$时才达到矩阵的最佳界限。
:::

每个二部图$H$，若其两部分的大小满足$s \le t$，就是$K_{s,t}$的子图。因此$\operatorname{ex}(n, H) \le \operatorname{ex}(n, K_{s,t}) \le c \, n^{2 - 1/s}$，其中常数$c$依赖于$s$和$t$。由@thm:drch-turan-bipartite可知，只要某一部中的每个顶点至多有$r$个邻点，指数$2 - 1/r$就成立。例如，立方图的两部大小都是4，但所有顶点的度都是3，所以它的指数至多为$5/3$，而不是$7/4$。

::: check chk:zara-matrix
1. @thm:zara-kst-matrix对$z(16, 16; 2, 2)$给出什么结果？
2. 在证明的哪一步，我们用到了不存在$s$×$t$的块？
3. 比较$z(100, 100; 2, 3)$和$z(100, 100; 3, 2)$的界限。哪一个更小？$z(100, 100; 3, 2)$最多可以有多大？
:::
