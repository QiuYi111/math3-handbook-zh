---
title: 本章小结
---

- 线性规划是在多面体上最小化一个线性成本。松弛变量、剩余变量和拆分变量将每个线性规划都化为标准形式：“最小化$\langle c, x \rangle$，满足$Ax = b$，$x \ge 0$”（@def:lpsx-linear-program，@def:lpsx-standard-form，@def:lpsx-transportation）。
- 基是由$m$个线性无关的列组成的列表。基本可行解是可行集的极点。每个多面体都等于一个有界多面体加上一个有限生成锥，且有限最优值在某个基本可行解处取得（@def:lpsx-basic-solution，@def:lpsx-basic-feasible，@prop:lpsx-bfs-extreme，@lem:lpsx-cone-generated，@thm:lpsx-minkowski-weyl，@thm:lpsx-fundamental）。
- 单纯形法从一个基移动到相邻的基。检验数检验最优性并选出进基变量，比值检验选出离基变量，或证明成本无界。没有退化时，该方法会终止（@def:lpsx-reduced-cost，@prop:lpsx-cost-identity，@prop:lpsx-optimality-test，@prop:lpsx-ratio-test，@prop:lpsx-unbounded，@def:lpsx-tableau，@prop:lpsx-pivot，@alg:lpsx-tableau，@thm:lpsx-simplex-finite）。
- 在退化顶点处，一次主元变换可能使点保持不动，而 Dantzig 规则可能循环，如 Beale 的例子所示。Bland 的最小下标规则永不循环（@def:lpsx-degenerate，@prop:lpsx-beale-cycles，@def:lpsx-bland，@thm:lpsx-bland）。
- 第一阶段最小化人工变量之和。它能找到一个基本可行解，删除冗余行，或给出 Farkas 不可行性证书。每个线性规划要么不可行，要么无界，要么有一个最优基本可行解（@prop:lpsx-phase-one，@alg:lpsx-two-phase，@cor:lpsx-three-outcomes）。
- 线性规划的对偶也是一个线性规划。弱对偶性只需一行证明，而对偶定理不需要任何条件。互补松弛性刻画了最优解对，最优对偶解从最后一个单纯形表中读出，其各分量是约束的影子价格（@def:lpsx-dual，@prop:lpsx-weak-duality，@thm:lpsx-duality，@prop:lpsx-complementary-slackness，@prop:lpsx-four-cases，@prop:lpsx-shadow-prices）。
- 矩阵博弈的极小极大定理可由对偶性推出，线性规划可计算出博弈值和最优策略。运输问题的对偶问题在工厂和市场处各有一个价格。在 Klee-Minty 立方体上，Dantzig 规则会访问全部$2^n$个顶点，但在随机问题上，该方法只需少量主元变换（@def:lpsx-matrix-game，@thm:lpsx-minimax，@alg:lpsx-game，@prop:lpsx-transport-dual，@prop:lpsx-klee-minty）。
- 修正单纯形法用基矩阵的因式分解代替单纯形表，在每次主元变换时更新它，并保持其稀疏性（@alg:lpsx-revised）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A_B$ | 基$B$各列构成的$m \times m$矩阵 | @sec:lpsx-geometry |
| $x_B$ | 基变量，$x_B = A_B^{-1} b$ | @sec:lpsx-geometry |
| $\bar c_j$ | 变量$x_j$的检验数，$\bar c_j = c_j - \langle A_j, y \rangle$ | @sec:lpsx-simplex |
