---
title: 递推与瞬时性
---

一条链从$i$出发，可能必然回到$i$，也可能有正概率永远离开。本节通过检验数值$P^n(i, i)$来区分这两种情形。它还回答了乔治·波利亚提出的问题：在格点上的随机游走是否会回到起点？

## 回到一个状态

对于一个状态$i$，返回时间是
$$ T_i = \min\{n \ge 1 : X_n = i\} , $$
若链从未返回，则使用$T_i = \infty$。注意$n \ge 1$：时间0不计入，与第4节中的击中时间不同。设$f_i = \mathbb{P}_i(T_i < \infty)$为返回概率。

::: definition def:recurrent-state (递归状态与瞬态状态)
一个状态$i$是**复发的**，如果$f_i = 1$，因此从$i$开始的链最终以概率1返回到$i$。它被称为**瞬态的**，如果$f_i < 1$。
:::

::: lean def:recurrent-state
:::

一个复发状态会被反复访问。一个瞬态状态仅被有限次访问。

::: proposition prop:markov-returns-geometric (返回的次数) {lean="none: this library has only the mean number of returns, not its geometric law"}
设 $R_i$ 为满足 $X_n = i$ 的次数 $n \ge 1$。则对每个 $k \ge 0$ 有 $\mathbb{P}_i(R_i \ge k) = f_i^k$。所以若 $i$ 是常返的，则以概率 1 有 $R_i = \infty$。若 $i$ 是暂态的，则以概率 1 有 $R_i$ 有限，且 $\mathbb{P}_i(R_i = k) = f_i^k (1 - f_i)$：返回次数服从几何分布，均值为 $\frac{f_i}{1 - f_i}$。
:::

::: proof
对 $k$ 作归纳；$k = 0$ 的情形是显然的。设 $A_m$ 为第 $k$ 次回到 $i$ 发生在时刻 $m$ 的事件。它只依赖于 $X_0, \dots, X_m$，且 $A_m \subset \{X_m = i\}$。在已知 $A_m$ 且 $\mathbb{P}_i(A_m) > 0$ 的条件下，由 @prop:markov-restart，时刻 $m$ 之后的链就是从 $i$ 出发的链。因此它再返回一次的概率为 $f_i$，且
$$ \mathbb{P}_i(R_i \ge k + 1) = \sum_m \mathbb{P}_i(A_m) \, f_i = \mathbb{P}_i(R_i \ge k) \, f_i = f_i^{k+1} . $$
事件 $\{R_i = \infty\}$ 是事件 $\{R_i \ge k\}$ 的交，且关于 $k$ 递减。由概率的连续性，$\mathbb{P}_i(R_i = \infty) = \lim f_i^k$，它在 $f_i = 1$ 时为 1，在 $f_i < 1$ 时为 0。当 $f_i < 1$ 时，$R_i$ 的分布和均值由 $\mathbb{P}_i(R_i = k) = f_i^k - f_i^{k+1}$ 和尾和公式（@prop:tail-formula）推出：$\mathbb{E}_i[R_i] = \sum_{k \ge 1} f_i^k = \frac{f_i}{1 - f_i}$。
:::

返回概率$f_i$很难直接计算。数值$P^n(i, i)$更容易得到，下个定理将两者联系起来。

::: theorem thm:recurrence-criterion (递推准则)
一个状态$i$是常返的当且仅当
$$ \sum_{n=0}^{\infty} P^n(i, i) = \infty . $$
如果$i$是瞬态的，那么该和为$\frac{1}{1 - f_i}$。
:::

::: proof
写出$u_n = P^n(i, i)$和$g_m = \mathbb{P}_i(T_i = m)$对于$m \ge 1$，所以得到$u_0 = 1$和$\sum_m g_m = f_i$。对于$n \ge 1$，将事件$\{X_n = i\}$按首次返回的时间$m \le n$分割。给定$T_i = m$，链在时间$m$重新开始于$i$，由@prop:markov-restart可知，因此在时间$n$处于$i$的概率为$u_{n-m}$。因此
$$ u_n = \sum_{m=1}^{n} g_m \, u_{n-m} \qquad (n \ge 1) . $$ {#eq:markov-renewal}
设 $U_N = \sum_{n=0}^{N} u_n$。把 @eq:markov-renewal 对 $n = 1, \dots, N$ 求和，并合并 $m$ 相同的项：
$$ U_N - 1 = \sum_{m=1}^{N} g_m \, U_{N-m} . $$ {#eq:markov-renewal-sum}
每个$U_{N-m}$至多为$U_N$，所以$U_N - 1 \le f_i U_N$。

若$f_i < 1$，则对每个$N$有$U_N \le \frac{1}{1 - f_i}$。因此该级数收敛，且$i$是瞬态的，其和为有限值。

若 $f_i = 1$，假设级数收敛，其和为 $U$。固定 $M$，在 @eq:markov-renewal-sum 中只保留满足 $m \le M$ 的项，对 $N \ge M$：$U_N - 1 \ge \sum_{m=1}^{M} g_m U_{N-M}$。令 $N \to \infty$：$U - 1 \ge \left(\sum_{m=1}^{M} g_m\right) U$。令 $M \to \infty$：$U - 1 \ge f_i U = U$。这是矛盾的，所以级数发散。

在暂态情形下求精确和：在 @eq:markov-renewal-sum 中令 $N \to \infty$。右边趋于 $f_i U$：它至多为 $f_i U$，并且对每个固定的 $M$ 至少为 $\sum_{m \le M} g_m U_{N - M}$。所以 $U - 1 = f_i U$。
:::

::: lean thm:recurrence-criterion
:::

由期望的线性性质（@thm:linearity-expectation），$U_N$表示在时间$0, 1, \dots, N$时访问$i$的平均次数。因此该准则说明：当访问次数的平均值为无穷大时，$i$是常返的。

常返性在同一个类内共享，就像周期一样。

::: proposition prop:markov-recurrence-class (常返性是类的性质)
若 $i \leftrightarrow j$ 且 $i$ 是常返的，则 $j$ 也是常返的。不闭合的类是暂态的。有限的闭类是常返的。特别地，有限不可约链的每个状态都是常返的。
:::

::: proof
取 $a, b$与$P^a(j, i) > 0$及$P^b(i, j) > 0$。由@eq:markov-ck-lower知，$P^{a+n+b}(j, j) \ge P^a(j, i) \, P^n(i, i) \, P^b(i, j)$。在$n$上求和：$P^m(j, j)$的和至少是正数常量$P^a(j, i) P^b(i, j)$乘以$\sum_n P^n(i, i) = \infty$。

设$C$是一个不闭合的类：存在$i \in C$和$j \notin C$，满足$P(i, j) > 0$。则$j$无法到达$i$，否则将有$i \leftrightarrow j$。从$i$出发的链在第一步以概率$P(i, j)$到达$j$，此后再不会访问$i$。所以$1 - f_i \ge P(i, j) > 0$。

设$C$为一个有限闭类且$i \in C$。从$i$出发的链始终在$C$中，因此对每个$n$有$\sum_{j \in C} P^n(i, j) = 1$，且$\sum_{j \in C} \sum_n P^n(i, j) = \infty$。级数的有限和为无穷仅当其中一个级数为无穷，所以存在某个$j \in C$使得$\sum_n P^n(i, j) = \infty$。取$a$与$P^a(j, i) > 0$，由于$C$是一个类，该取值存在。由@eq:markov-ck-lower、$P^{a+n}(j, j) \ge P^a(j, i) P^n(i, j)$，并在$n$上求和可得$\sum_m P^m(j, j) = \infty$。因此$j$是常返的，而$i$由第一部分可知也是常返的。
:::

::: lean prop:markov-recurrence-class
:::

在链@ex:markov-classes中，状态1和2是暂态的，状态3、4和5是常返的。在赌徒破产问题中，状态$1, \dots, N - 1$是暂态的。有限链的暂态状态最终会被永远离开：链仅在暂态状态中花费有限多步，之后便进入一个闭类。

## 波利亚定理

1921年，波利亚问过简单随机游走在格点$\mathbb{Z}^d$是否会回到起点[@polya1921]。在$\mathbb{Z}^d$上，游走会移动到其中一个$2d$邻居，每个邻居的概率为$\frac{1}{2d}$。答案取决于$d$。

::: theorem thm:polya-recurrence (波利亚定理) {lean="none: this library has only the recurrence in dimensions 1 and 2, not the transience in dimension 3"}
在$\mathbb{Z}^d$上的简单随机游走，在$d = 1$和$d = 2$时是常返的，在$d = 3$时是暂态的。
:::

该游走是不可约的，因此由@prop:markov-recurrence-class，只需研究状态 0。该游走的周期为 2，所以对奇数$n$有$P^n(0, 0) = 0$。我们需要知道$P^{2n}(0, 0)$的大小。

::: lemma lem:markov-central-binomial (二项式中的中间项)
对于$n \ge 1$，设$a_n = \binom{2n}{n} 4^{-n}$。则
$$ \frac{1}{2 \sqrt n} \le a_n \le \frac{1}{\sqrt{2n + 1}} . $$
:::

::: proof
证明留待@exr:markov-central-binomial。
:::

::: lean lem:markov-central-binomial
:::

斯特林公式（@thm:stirling）给出了精确的渐近式：$a_n \sim \frac{1}{\sqrt{\pi n}}$。引理中的上下界足以完成证明。

::: proof
一维情形。走$2n$步后，当游走分别有$n$步和$n$步向上、向下时，它回到 0。因此$P^{2n}(0, 0) = \binom{2n}{n} 2^{-2n} = a_n \ge \frac{1}{2 \sqrt n}$。级数$\sum \frac{1}{\sqrt n}$发散（@prop:p-series），所以由比较法（@thm:comparison-test）有$\sum_n P^{2n}(0, 0) = \infty$，且由@thm:recurrence-criterion可知 0 是常返的。

二维情形。将平面旋转$45°$：对于位置$(x, y)$，令$u = x + y$，$v = x - y$。四步$(1, 0)$、$(-1, 0)$、$(0, 1)$、$(0, -1)$分别使$(u, v)$改变为$(1, 1)$、$(-1, -1)$、$(1, -1)$、$(-1, 1)$，每步的概率为$\frac14$。因此$u$和$v$的步长分别以概率$\frac12$取$\pm 1$，且二者相互独立：四种符号组合中的每一种概率都是$\frac14 = \frac12 \cdot \frac12$。所以$u_n$和$v_n$是$\mathbb{Z}$上的两个独立简单随机游走。当且仅当$u = v = 0$时，游走位于$(0, 0)$，因此
$$ P^{2n}(0, 0) = a_n^2 \ge \frac{1}{4n} . $$
调和级数发散，因此 0 是常返的。

三维情形（简述）。走$2n$步后，当游走在第一轴的每个方向上有$i$步、在第二轴的每个方向上有$j$步、在第三轴的每个方向上有$k$步时，它回到 0。这里$i + j + k = n$。用多项系数计算这些路径的数目：
$$ P^{2n}(0, 0) = \sum_{i + j + k = n} \frac{(2n)!}{(i! \, j! \, k!)^2} \, 6^{-2n} = a_n \sum_{i + j + k = n} \left( \frac{n!}{i! \, j! \, k!} 3^{-n} \right)^2 . $$
$q_{ijk} = \frac{n!}{i! j! k!} 3^{-n}$这些数是某个概率分布的取值，表示把$n$个球抛入 3 个盒子时的计数，因此它们之和为 1。于是它们的平方和不超过其最大值$Q_n$。由斯特林公式，最大值接近$i = j = k = \frac{n}{3}$，且对某个常数$c$有$Q_n \le \frac{c}{n}$。所以$P^{2n}(0, 0) \le a_n \frac{c}{n} \le \frac{c}{n^{3/2}}$，级数由@prop:p-series收敛。因此 0 是暂态的。
:::

$d = 3$的简略证明遗漏了一个估计，即对$Q_n$的界；@exr:markov-polya-three补全了它。$d \ge 4$维也是暂态的。在这些维数中，只观察使其坐标移动的那些步，前三个坐标构成$\mathbb{Z}^3$上的游走。整个游走只有在这些坐标为 0 时才位于原点，而这些坐标只在有限多步中为 0。

角谷静夫用一句话概括了这个结果：醉汉能找到回家的路，但醉鸟可能永远迷失。@fig:random-walk-2d-3d展示了平面上的游走和空间中的游走。

::: figure fig:random-walk-2d-3d {fig=p1-random-walk-2d-3d width=1}
从圆点出发的 5000 步简单随机游走（a）在平面上，（b）在空间中。平面上的游走 5 次回到起点。空间中的游走从未回到起点。在平面上，平均返回次数以$\frac{1}{\pi} \ln n$的速度增长，无界。在空间中，平均返回次数趋于$\frac{f}{1 - f} \approx 0.516$，返回概率为$f \approx 0.3405$。
:::

空间中的返回概率是$f \approx 0.3405$。乔治·沃森于 1939 年在他关于格点和的工作中将其表示为一个积分 [@watson1939]。由@prop:markov-returns-geometric，平均返回次数为$\frac{f}{1 - f} \approx 0.516$。Go 包中的函数`ReturnFraction`在$d$维中运行$10^4$次随机游走，每次$10^4$步，并统计返回的游走数。它在$d = 1$时得到$0.9919$，在$d = 2$时得到$0.7351$，在$d = 3$时得到$0.3388$。

## 正常返与零常返

常返状态会再次被访问，但返回的平均时间可以是无穷大。

::: definition def:positive-recurrent (正常返与零常返)
常返状态$i$，若$\mathbb{E}_i[T_i] < \infty$则称为**正常返**，若$\mathbb{E}_i[T_i] = \infty$则称为[零常返]{.idx}。
:::

::: lean def:positive-recurrent
:::

::: example ex:markov-walk-null (直线上的随机游走是零常返的。)
设$(X_n)$为在$\mathbb{Z}$上的简单随机游走。从 0 出发，第一步到达$\pm 1$，由对称性也有$\mathbb{E}_0[T_0] = 1 + \mathbb{E}_1[H_{\{0\}}]$。固定$N \ge 2$。从 1 出发的游走击中 0 之前，一定先击中集合$\{0, N\}$，所以到达$H_{\{0\}} \ge H_{\{0, N\}}$。到达$\{0, N\}$的击中时间是公平赌徒破产问题的长度，由@prop:gamblers-ruin，其平均值为$1 \cdot (N - 1)$。因此对每个$N$都有$\mathbb{E}_1[H_{\{0\}}] \ge N - 1$，且$\mathbb{E}_0[T_0] = \infty$。该游走一定会返回，但平均等待时间是无穷大。
:::

第 6 节表明，在有限不可约链中，每个状态都是正常返的，且对平稳分布$\pi$有$\mathbb{E}_i[T_i] = \frac{1}{\pi(i)}$。

::: pitfall pit:markov-recurrent-mean
「常返」是指链以概率 1 返回。这并不意味着链很快就会返回，甚至不意味着平均返回时间是有限的。在$\mathbb{Z}$上的随机游走一定会回到 0，但$\mathbb{E}_0[T_0] = \infty$，且在 1000 步内仍未返回的概率是$0.0252$。有限长度的模拟永远不能证明常返：它只能展示到停止时刻为止发生的返回。
:::

::: check chk:markov-recurrence
1. 用@lem:markov-central-binomial证明在$\mathbb{Z}$上的游走满足$P^{2n}(0, 0) \le \frac{1}{\sqrt{2n + 1}}$，并计算$P^{4}(0, 0)$。
2. 具有$N = 3$的赌徒破产问题中，哪些状态是常返的？
3. 一个状态$i$有$f_i = \frac34$。返回到$i$的平均次数是多少？$\sum_n P^n(i, i)$是多少？
:::
