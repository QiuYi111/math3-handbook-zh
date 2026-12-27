---
title: 练习
---

::: exercise exr:kmc-lloyd-hand {level=1}
平面上有六个点：$A = (0, 0)$、$B = (2, 0)$、$C = (0, 2)$、$D = (6, 0)$、$E = (6, 2)$和$F = (8, 2)$。取$k = 2$，从中心$A$和$B$出发运行 Lloyd 算法。给出每次更新后的簇、均值和$W$，并说明算法何时停止。
:::

::: exercise exr:kmc-wcss-hand {level=1}
直线上六个点位于1、2、3、7、8和12。求划分$\{1, 2, 3\}, \{7, 8\}, \{12\}$和$\{1, 2, 3\}, \{7, 8, 12\}$的簇内平方和。用@eq:kmc-pairs验证第二个值。
:::

::: exercise exr:kmc-silhouette-hand {level=1}
直线上的五个点构成簇$\{1, 2, 3\}$和$\{7, 8\}$。求点3和点7的轮廓系数$s(i)$。
:::

::: exercise exr:kmc-mean-gradient {level=2}
给出@prop:kmc-mean的第二种证明。证明$f(c) = \sum_i \lVert y_i - c \rVert^2$的梯度为$2 \sum_i (c - y_i)$，Hessian 矩阵为$2 m I$。由此说明$f$是严格凸函数，唯一临界点是$\bar y$，并由泰勒展开求出$f(c) - f(\bar y)$。
:::

::: exercise exr:kmc-move-point {level=2}
设$A$和$B$为互不相交的点集，分别有$a \ge 2$和$b \ge 1$个点，均值分别为$\bar a$和$\bar b$，并设$x$是$A$中的一点。

1. 用@prop:kmc-ward说明：将$x$从$A$移到$B$会使$W$改变。
$$ \frac{b}{b + 1} \lVert x - \bar b \rVert^2 - \frac{a}{a - 1} \lVert x - \bar a \rVert^2 . $$
2. 设该划分是最佳的。证明当$\lVert x - \bar b \rVert > \lVert x - \bar a \rVert$成立时，有$x \ne \bar a$。因此，每个点严格位于其自身均值的Voronoi胞腔内部，且比@prop:kmc-voronoi所述的情况更严格。
:::

::: exercise exr:kmc-ward-pairs {level=2}
给出@prop:kmc-ward由@eq:kmc-pairs推出的另一种证明。将双和按$A \cup B$拆分为内部成对项$A$、内部成对项$B$以及它们之间的交叉项，并通过@eq:kmc-mean求出最后一部分。
:::

::: exercise exr:kmc-ari-self {level=2}
证明：对将$n \ge 2$个点划分成至少两个簇、且不全为单点簇的每个划分$\mathcal{U}$，都有$\operatorname{ARI}(\mathcal{U}, \mathcal{U}) = 1$。再证明逆命题：若$\operatorname{ARI}(\mathcal{U}, \mathcal{V}) = 1$且@eq:kmc-ari的分母不为0，则$\mathcal{U} = \mathcal{V}$。
:::

::: exercise exr:kmc-lloyd-ties {level=3}
本题是关于@thm:kmc-lloyd-terminates的极限。

1. 证明：步骤数至多为把点划分成至多$k$个簇的划分数$S(n, 1) + \dots + S(n, k)$。
2. 直线上有三个点，位于0、2和3。证明划分$\{0, 2\}, \{3\}$（中心为1和3）在Lloyd算法下是稳定的。证明当$\varepsilon > 0$很小时，$\varphi(1, 3 - \varepsilon) < \varphi(1, 3)$成立，因此这些中心不是$\varphi$的局部极小值。第3部分定理的哪一条假设不成立？
3. 从中心1和$3 - \varepsilon$出发运行Lloyd算法，找出它在哪里停止。
:::

::: exercise exr:kmc-first-centre-median {level=3}
本题对@lem:kmc-first-centre作改动。

1. k-中位数问题使用距离而非平方距离。设$A$为非空点集，$c^*$是具有最小$\sum_{i \in A} \lVert x_i - c \rVert$的点。设$a$从$A$中均匀选取。证明$E \sum_{i \in A} \lVert x_i - x_a \rVert \le 2 \sum_{i \in A} \lVert x_i - c^* \rVert$。
2. 设 $k = 1$。证明 k-means++ 初始化具有 $E \, \varphi(M) = 2 W_1$，且洛伊德算法在一次更新步骤后达到 $W_1$。
:::

::: exercise exr:kmc-single-spacing {level=3}
设$k \ge 2$。将点划分为$e_{il}$个簇时，间距是不同簇中点对之间的最小距离。设各距离互不相同。证明：单链接法给出的$k$个簇，在一切划分为$k$个簇的分法中具有最大间距。再证明：该间距等于最小生成树中第$(k-1)$长边的长度。用@thm:kmc-single-mst。
:::

::: exercise exr:kmc-lance-williams {level=3}
1. 证明@thm:kmc-lance-williams对完全链接和平均链接成立。
2. 重心链接法使用$d(A, B) = \lVert \bar a - \bar b \rVert^2$。证明它满足@eq:kmc-lance-williams，其中$\alpha_A = \frac{a}{a + b}$、$\alpha_B = \frac{b}{a + b}$、$\beta = -\frac{ab}{(a + b)^2}$、$\gamma = 0$。
3. 证明重心链接法的高度可以下降：取三个点，位于边长为1的等边三角形的三个顶点。
:::

::: exercise exr:kmc-plusplus {level=4 source=arthur2007}
证明@thm:kmc-plusplus。固定一个最优划分$\mathcal{A}$，称被某个中心覆盖的$\mathcal{A}$中的簇为“已覆盖”。设目前已有$M$个中心，还有$u > 0$个未覆盖的簇。设$U$为未覆盖簇中各点的下标，$C$为其余点的下标。按$D^2$采样再添加$t \le u$个中心，并称新的中心集为$M'$。对$t$和$u$作归纳，证明
$$ E \, \varphi(M') \le \Bigl( \varphi_C(M) + 8 \sum_{A \subseteq U} W(A) \Bigr) (1 + H_t) + \frac{u - t}{u} \, \varphi_U(M) , $$
其中求和遍历未覆盖的簇$A$和$H_t = 1 + \frac12 + \dots + \frac1t$。然后在第一个中心之后应用该结论，取$t = u = k - 1$，再用@lem:kmc-first-centre。
:::

::: exercise exr:kmc-kleinberg {level=4 source=kleinberg2002}
证明@thm:kmc-kleinberg。先证明：若$f$具有尺度不变性且一致，则划分$\Gamma_0 = f(d_0)$不能是划分$\Gamma_1 = f(d_1)$的真细化。构造一个距离函数，使一致性可同时从$\Gamma_0$和$\Gamma_1$两侧应用。然后用“丰富性”，取单点划分和只有一个簇的划分。
:::

::: exercise exr:kmc-seeding-compute {level=2 compute=true}
使用九组@sec:kmc-plusplus，用包`cluster`中的生成器`NewRng(20261221)`和函数`DiscGroups`。求出$W^*$以及不同组中点之间的最小距离$\Delta$，并检验$\Delta^2 > 2 W^*$。用生成器`NewRng(5)`，从均匀种子出发运行Lloyd算法100次，再从k-means++种子出发运行100次。对每种初始化，打印最终成本与$W^*$之比的平均值和最差值，以及达到$W^*$的运行次数。还要打印Lloyd算法开始前种子成本比值的平均值。
:::

::: exercise exr:kmc-iris-kmeans {level=1 compute=true}
使用$k = 3$，以k-means++为初始种子、用生成器`NewRng(3)`运行20次，取最好的结果，在150朵鸢尾花数据（单位：厘米）上运行k-means。打印簇与物种的对照表、分错的花朵数、调整后的兰德指数和$W$。将$W$与@sec:kmc-hierarchical的层次聚类切分作比较。
:::

::: exercise exr:kmc-raw-penguins {level=2 compute=true}
使用$k = 3$对342只企鹅的原始测量数据运行k-means聚类，不进行标准化，采用生成器`NewRng(1)`进行20次运行，取最佳结果。打印出各聚类与物种的对应表、误分类企鹅的数量、调整后的兰德指数以及每个聚类的平均体质量。从各列的方差角度解释结果。
:::

::: exercise exr:kmc-penguins-two {level=1 compute=true}
使用$k = 2$和生成器`NewRng(1)`，在标准化后的企鹅数据上运行k-means共20次，取最好结果。打印簇与物种的对照表、相对于三个物种分错的鸟数、调整后的兰德指数和轮廓系数。有哪些物种分到了同一个簇里？
:::

::: exercise exr:kmc-lean-midpoint {level=2 lean=true}
在Lean中用Mathlib，对两个数$a$和$b$及其中点$m = (a + b)/2$，证明@prop:kmc-mean背后的恒等式：
$$ (a - c)^2 + (b - c)^2 = (a - m)^2 + (b - m)^2 + 2 (m - c)^2 . $$
因此，中点使到$a$和$b$的平方距离之和最小。策略`ring`可证交换环中的恒等式。

```lean
import Mathlib.Tactic.Ring
import Mathlib.Basic.Real.Basic

theorem kmc_midpoint (a b c : ℝ) :
    (a - c) ^ 2 + (b - c) ^ 2 = (a - (a + b) / 2) ^ 2 + (b - (a + b) / 2) ^ 2 + 2 * ((a + b) / 2 - c) ^ 2 := by
  sorry
```
:::

::: lean exr:kmc-lean-midpoint
:::

## 讨论

- 轮廓法选出两个企鹅簇，间隙统计量选出五个，而物种给出三个。你会向生物学家报告哪一个？又该如何解释另外两个？
- 用原始的企鹅数据进行k-means聚类，发现的是体型质量的群体。这是错误的答案，还是对另一个问题的正确回答？
- 克莱因伯格定理指出，每种聚类方法都会放弃尺度不变性、丰富性或一致性中的某一项。你为企鹅会放弃哪一性质，为环形结构又会放弃哪一性质？
