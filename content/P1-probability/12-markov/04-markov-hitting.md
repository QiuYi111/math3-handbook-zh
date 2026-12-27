---
title: 命中概率与第一步分析
---

链条会走向哪里？需要多长时间？一位赌徒想知道破产的概率以及游戏的持续时间。这些问题都涉及链首次进入某组状态的时刻。本节通过一个想法来回答：考察第一步，然后利用链重新开始的事实。

::: definition def:hitting-probability (命中时间与命中概率)
设$A$为一组状态。$A$的击中时间是
$$ H_A = \min\{n \ge 0 : X_n \in A\} , $$
若链从未进入$A$，则有$H_A = \infty$。对每个状态$i$，从$i$到达$A$的**命中概率**为$h_i = \mathbb{P}_i(H_A < \infty)$，平均命中时间为$k_i = \mathbb{E}_i[H_A]$，这是一个位于$[0, \infty]$中的数。
:::

::: lean def:hitting-probability
:::

若$i \in A$，则$H_A = 0$，所以$h_i = 1$且$k_i = 0$。当$h_i < 1$时，均值$k_i$为$\infty$，因为$H_A = \infty$以正概率发生。当$h_i = 1$时，它也可能为$\infty$。

## 第一步方程

::: theorem thm:first-step-analysis (第一步分析)
设$A$为一组状态。

1. 命中概率满足
$$ h_i = 1 \quad (i \in A) , \qquad h_i = \sum_{j \in S} P(i, j) \, h_j \quad (i \notin A) . $$ {#eq:markov-hit-eq}
此外，$(h_i)$是这些方程的最小非负解：任何满足@eq:markov-hit-eq的数列$(x_i)$（各$x_i \ge 0$）都对每个$i$满足$x_i \ge h_i$。
2. 平均击中时间满足
$$ k_i = 0 \quad (i \in A) , \qquad k_i = 1 + \sum_{j \notin A} P(i, j) \, k_j \quad (i \notin A) , $$ {#eq:markov-time-eq}
且$(k_i)$是取值于$[0, \infty]$的最小解。
:::

::: proof
第1部分，方程。设$i \notin A$。则$H_A \ge 1$，并且$H_A < \infty$当且仅当链$X_1, X_2, \dots$进入$A$。按$X_1$的取值，用全概率公式（@thm:total-probability）展开。在给定$X_1 = j$的条件下，由@prop:markov-restart，时刻1之后的链就是从$j$重新开始的链。所以
$$ h_i = \sum_j \mathbb{P}_i(X_1 = j) \, \mathbb{P}_i(H_A < \infty \mid X_1 = j) = \sum_j P(i, j) \, h_j . $$
含有$P(i, j) = 0$的项为0，且仅在$P(i, j) > 0$处需要条件概率。

第1部分，最小性。设$(x_i)$为一个非负解。我们通过对$n$的归纳，证明对每个$n \ge 0$和每个$i$都有$x_i \ge \mathbb{P}_i(H_A \le n)$。当$n = 0$时，$\mathbb{P}_i(H_A \le 0)$在$i \in A$时为1，其余为0；且当$A$时$x_i = 1$成立，在$x_i \ge 0$时成立。假设命题对$n$成立。当$i \in A$时，两边都为1。当$i \notin A$时，上面的第一步论证给出$\mathbb{P}_i(H_A \le n + 1) = \sum_j P(i, j) \mathbb{P}_j(H_A \le n)$，所以
$$ x_i = \sum_j P(i, j) \, x_j \ge \sum_j P(i, j) \, \mathbb{P}_j(H_A \le n) = \mathbb{P}_i(H_A \le n + 1) . $$
事件$\{H_A \le n\}$随$n$增大而增加，其并集为$\{H_A < \infty\}$。由概率的连续性（@thm:continuity-of-probability）可知，$\mathbb{P}_i(H_A \le n) \to h_i$，因此$x_i \ge h_i$。

第2部分使用尾部公式（@prop:tail-formula）和同样的第一步论证。留作@exr:markov-mean-time-eq。
:::

::: lean thm:first-step-analysis
:::

这种方法称为**第一步分析**。当方程有多个解时，最小性很重要。这种情况发生在链从某些状态永远无法避开$A$时。

::: example ex:markov-hitting (击中吸收态)
在@ex:markov-classes的链中，设$A = \{5\}$。方程@eq:markov-hit-eq为
$$ h_1 = \tfrac12 h_2 + \tfrac12 h_3 , \quad h_2 = \tfrac13 h_1 + \tfrac13 h_2 + \tfrac13 h_5 , \quad h_3 = h_4 , \quad h_4 = \tfrac12 h_3 + \tfrac12 h_4 , \quad h_5 = 1 . $$
方程3和方程4的方程组对$h_3 = h_4 = c$成立，其中每个$c$属于$[0, 1]$。最小解为$c = 0$，这是正确的：从$\{3, 4\}$出发，链永远不会离开其闭类。当$h_3 = 0$时，前两个方程给出$h_1 = \frac12 h_2$和$\frac23 h_2 = \frac13 h_1 + \frac13$。所以$h_2 = \frac23$且$h_1 = \frac13$，与@fig:classes一致。从1出发的链以概率$\frac23$最终到达$\{3, 4\}$。
:::

## 赌徒破产问题

取第1节中的赌徒：她有$i$个单位，每局以概率$p$赢、以概率$q = 1 - p$输，在0或$N$处停止。设$r_i$为破产概率，即从$i$击中$\{0\}$的概率；设$k_i$为游戏的平均局数，即对$\{0, N\}$的平均击中时间。

::: proposition prop:gamblers-ruin (赌徒破产问题)
设 $\rho = q / p$。对于 $0 \le i \le N$，
$$ r_i = \begin{cases} \dfrac{\rho^i - \rho^N}{1 - \rho^N} , & p \ne \frac12 , \\[2ex] 1 - \dfrac{i}{N} , & p = \frac12 , \end{cases} \qquad k_i = \begin{cases} \dfrac{i}{q - p} - \dfrac{N}{q - p} \cdot \dfrac{1 - \rho^i}{1 - \rho^N} , & p \ne \frac12 , \\[2ex] i (N - i) , & p = \frac12 . \end{cases} $$
:::

::: proof
由@thm:first-step-analysis、$r_0 = 1$、$r_N = 0$和$r_i = p \, r_{i+1} + q \, r_{i-1}$得$0 < i < N$。这是二阶线性递推关系$p \, r_{i+1} - r_i + q \, r_{i-1} = 0$（@def:linear-recurrence）。其特征多项式$p x^2 - x + q = (x - 1)(p x - q)$的根为1和$\rho$。对于$p \ne \frac12$，根互异，由@thm:distinct-roots-solution得$r_i = a + b \rho^i$。条件$a + b = 1$和$a + b \rho^N = 0$给出$b = \frac{1}{1 - \rho^N}$和$a = -\frac{\rho^N}{1 - \rho^N}$。对于$p = \frac12$，根1为二重根，由@thm:repeated-roots-solution得$r_i = a + b i$，因此$a = 1$和$b = -\frac1N$。在两种情况下，两个边界值确定了$a$和$b$，所以具有边界值$r_0 = 1$和$r_N = 0$的递推关系仅有唯一解。击中概率是该解，因此就是这个解。

对于$k_i$，@eq:markov-time-eq与$A = \{0, N\}$相乘得到$k_0 = k_N = 0$和$k_i = 1 + p \, k_{i+1} + q \, k_{i-1}$，适用于$0 < i < N$。这个递推关系是非齐次的（@thm:inhomogeneous-solution）。对于$p \ne \frac12$，序列$\frac{i}{q - p}$是一个解：$p \frac{i + 1}{q - p} + q \frac{i - 1}{q - p} + 1 = \frac{i - (q - p)}{q - p} + 1 = \frac{i}{q - p}$。对于$p = \frac12$，序列$-i^2$是一个解：$-\frac12 (i + 1)^2 - \frac12 (i - 1)^2 + 1 = -i^2$。加上第一部分中齐次递推关系的通解，并拟合在0和$N$处的值；这样就得到了公式。这些公式是有限且非负的。真正的均值$k_i$是最小解，因此它们是有限的，并且是具有相同边界值的递推关系的一个有限解。该解是唯一的，所以$k_i$由这些公式给出。
:::

::: lean prop:gamblers-ruin
:::

游戏以概率1结束，因为$k_i < \infty$。因此，赌徒达到$N$的概率是$1 - r_i$。在从$i = 5$开始的公平游戏中，若初始资金为$N = 10$，则破产的概率为$\frac12$，游戏平均持续$5 \cdot 5 = 25$局。@fig:gamblers-ruin展示了微小偏差如何改变这一结果。当为$p = 0.45$时，接近公平游戏，从5单位起始的破产概率上升至$0.7317$。每局游戏平均使赌徒损失$q - p = 0.1$个单位，经过约23局后，累计损失达到该数值。

::: figure fig:gamblers-ruin {fig=p1-gamblers-ruin width=1}
兰兰与目标$N = 10$的赌徒破产问题，胜率分别为$p = \frac12$、$0.45$和$0.4$。（a）从起点$i$出发的破产概率为$r_i$。由$i = 5$可知，$0.5$、$0.7317$和$0.8836$。（b）游戏的期望时长$k_i$。由$i = 5$可知，分别为25、23.2和19.2局。这些数值来自公式@prop:gamblers-ruin。
:::

Go 包中的测试 `TestRuin` 从 $i = 5$ 出发，进行 $10^5$ 次游戏，且 $N = 10$。对于 $p = \frac12$，破产比例为 $0.4991$，平均长度为 $24.88$。对于 $p = 0.45$，比例为 $0.7310$，精确值为 $0.7317$；平均长度为 $23.16$，精确值为 $23.17$。

现在让赌场有无限多的钱：固定 $i$，令 $N \to \infty$。在 $\{0, 1, 2, \dots\}$ 上的随机游走从 0 开始，并在到达 $N$ 之前先回到 0，这类事件随 $N$ 增大而变大。它们的并集就是最终到达 0 的事件，因为随机游走到达 $N$ 至少要 $N - i$ 步。由概率的连续性，破产概率是 $r_i$ 的极限：
$$ \lim_{N \to \infty} r_i = \begin{cases} 1 , & p \le \frac12 , \\ \rho^i = \left(\frac{q}{p}\right)^i , & p > \frac12 . \end{cases} $$
当 $p < \frac12$ 时，$\rho > 1$，且 $\frac{\rho^i - \rho^N}{1 - \rho^N} \to 1$。在公平游戏中，面对有无限多钱的对手，赌徒以概率 1 破产，尽管每一步游戏都是公平的。若 $p = 0.6$ 且 $i = 5$，则以概率 $1 - (2/3)^5 \approx 0.868$ 永远不会破产。

::: pitfall pit:markov-hit-not-unique
单靠一步方程本身无法确定击中概率。在 @ex:markov-hitting 中，对闭类 $\{3, 4\}$ 的方程，每个常数 $h_3 = h_4 = c$ 都是解。另一种情况是 $\{0, 1, 2, \dots\}$ 上的随机游走，其中 $p > \frac12$：对 $A = \{0\}$，常数 $h_i = 1$ 满足 @eq:markov-hit-eq，$h_i = \rho^i$ 也满足。真正的答案是极小的非负解 $\rho^i$。始终要检查问题需要哪个解。
:::

::: check chk:markov-hitting
1. 在具有$p = \frac12$和$N = 4$的赌徒破产问题中，从第一步方程求出$r_1$和$k_2$，无需使用公式。
2. 抛一枚公平硬币，直到出现三个连续的正面为止。写出表示期望抛掷次数的首步方程。
3. 在天气链中，求从多云日到首次晴天的日数的平均值。
:::
