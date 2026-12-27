---
title: 答案与解法
---

## 自我检测

::: answer chk:markov-property
1. $P(2, 3) P(3, 2) P(2, 1) = \frac12 \cdot \frac13 \cdot \frac12 = \frac{1}{12}$.
2. 再有两个晴天，然后有一天不是晴天：$0.7 \cdot 0.7 \cdot 0.3 = 0.147$。
3. 状态为 0、1、2。行分别为 $P(0, 1) = 1$; $P(1, 0) = P(1, 2) = \frac12$; $P(2, 1) = 1$。其余项均为 0。
:::

::: answer chk:markov-n-step
1. $P^2(1, j) = \sum_k P(1, k) P(k, j) = P(2, j)$，因为$P(1, 2) = 1$。所以这一行是$\left(\frac12, 0, \frac12\right)$。
2. $P^2(2, 0) = 0.2 \cdot 0.7 + 0.3 \cdot 0.3 + 0.5 \cdot 0.2 = 0.14 + 0.09 + 0.10 = 0.33$.
3. 由@eq:markov-ck取$m = n$，得$P^{2n}(i, i) = \sum_k P^n(i, k) P^n(k, i)$。所有项非负，因此总和至少等于取$k = j$的那一项。
:::

::: answer chk:markov-classes
1. 当$0 < p < 1$时，状态类为$\{0\}$、$\{1, 2, 3\}$和$\{4\}$。类$\{0\}$和$\{4\}$是闭的；$\{1, 2, 3\}$不是闭的，因为链从 1 转移到 0。
2. 路径$1 \to 2 \to 3 \to 1$说明所有状态相互可达，所以链是不可约的。$P(3, 3) = \frac13 > 0$，所以$d(3) = 1$；由@prop:markov-period-class可知，所有状态的周期都是 1。
3. 有 5 个顶点的环是奇环，所以不是二部图；由@ex:markov-graph-period可知其周期为 1。有 6 个顶点的环是二部图，周期为 2。
:::

::: answer chk:markov-hitting
1. 这些方程是$r_1 = \frac12 r_2 + \frac12$、$r_2 = \frac12 r_1 + \frac12 r_3$、$r_3 = \frac12 r_2$。中间的方程说明$r_1, r_2, r_3$与$r_0 = 1$、$r_4 = 0$构成等差数列，因此$r_1 = \frac34$。关于期望长度，$k_1 = 1 + \frac12 k_2$，$k_3 = 1 + \frac12 k_2$，且$k_2 = 1 + \frac12 (k_1 + k_3) = 2 + \frac12 k_2$，所以$k_2 = 4$。
2. 状态等于当前连续出现的正面次数，$k_0 = 1 + \frac12 k_1 + \frac12 k_0$，$k_1 = 1 + \frac12 k_2 + \frac12 k_0$，$k_2 = 1 + \frac12 k_0$，和$k_3 = 0$。解为$k_0 = 14$。
3. 设$A = \{\text{sunny}\}$。则$k_C = 1 + 0.4 k_C + 0.3 k_R$和$k_R = 1 + 0.3 k_C + 0.5 k_R$。由第二式得$k_R = 2 + 0.6 k_C$，再由第一式得$0.42 k_C = 1.6$，所以为$k_C = \frac{80}{21} \approx 3.81$天。作为检验，回到晴天的平均返回时间是$1 + 0.2 k_C + 0.1 k_R = 1 + \frac{16}{21} + \frac{9}{21} = \frac{46}{21}$，正如@eq:markov-kac所述。
:::

::: answer chk:markov-recurrence
1. $P^{2n}(0, 0) = a_n$，且@lem:markov-central-binomial的上界给出了该结论。$P^4(0, 0) = \binom42 2^{-4} = \frac{6}{16} = \frac38$，见下文$\frac{1}{\sqrt5} \approx 0.447$。
2. 状态 0 和 3 是吸收态，因此是常返态。状态 1 和 2 构成一个不闭的类，因此是暂态。
3. 由@prop:markov-returns-geometric可知，返回的平均次数为$\frac{3/4}{1/4} = 3$。由@thm:recurrence-criterion得$\sum_{n \ge 0} P^n(i, i) = \frac{1}{1 - 3/4} = 4$：时刻 0 的访问加上 3 次返回。
:::

::: answer chk:markov-stationary
1. 这些方程是 $\pi_1 = \frac12 \pi_2 + \frac13 \pi_3$、$\pi_2 = \pi_1 + \frac13 \pi_3$、$\pi_3 = \frac12 \pi_2 + \frac13 \pi_3$。最后一个给出 $\pi_3 = \frac34 \pi_2$，第一个给出 $\pi_1 = \frac34 \pi_2$。因此 $\pi = \frac{1}{10}(3, 4, 3)$，且返回到 1 的平均时间是 $\frac{10}{3}$。
2. $\pi = \left(\frac{b}{a + b}, \frac{a}{a + b}\right)$。检验：$\pi(0) a = \pi(1) b$，所以两个状态之间的流量平衡。
3. $\pi(1) = \frac38$，因此平均返回时间是 $\frac83$。
:::

::: answer chk:markov-convergence
1. $\frac12 (0.3 + 0 + 0.3) = 0.3$，由事件$\{1\}$达成，第一个状态。
2. $\frac12 \sum_j |P(0, j) - \pi(j)|$。第一个状态具有$0.7 - \frac{21}{46} = \frac{11.2}{46}$，且它是唯一具有$P(0, j) > \pi(j)$的状态。由@prop:markov-tv-formula可知，距离为$\frac{11.2}{46} \approx 0.2435$。
3. 6个顶点的环是二部图。把它的顶点染成黑色和白色；相邻顶点的颜色不同。每一步都会翻转每个副本的颜色，因此两个副本始终颜色不同，永远不会处在同一个顶点。
:::

::: answer chk:markov-ergodic
1. 每个顶点的度是2，因此稳态分布是均匀的，每个顶点处的概率为$\frac17$，平均返回时间是7。
2. $P(3, 1) = \frac13 > 0$，但$P(1, 3) = 0$。细致平衡需要$\pi(3) \cdot \frac13 = \pi(1) \cdot 0$，所以$\pi(3) = 0$。但稳态分布是$\frac{1}{10}(3, 4, 3)$，其中$\pi(3) > 0$，而且它是唯一的。
3. 每个方格的度为14，因此平稳律是均匀的，平均返回时间为64步。
:::

## 练习题

::: solution exr:markov-weather-paths
1. $P(S, C) P(C, C) P(C, R) = 0.2 \cdot 0.4 \cdot 0.3 = 0.024$.
2. $P^3(0, 2) = 0.57 \cdot 0.1 + 0.25 \cdot 0.3 + 0.18 \cdot 0.5 = 0.057 + 0.075 + 0.09 = 0.222$.
3. 只保留晴天和多云两个状态。从$(1, 0)$开始，依次乘以只包含这些状态的行：$(0.7, 0.2)$，然后$(0.7 \cdot 0.7 + 0.2 \cdot 0.3, \ 0.7 \cdot 0.2 + 0.2 \cdot 0.4) = (0.55, 0.22)$，然后$(0.451, 0.198)$。概率为$0.451 + 0.198 = 0.649$。
:::

::: solution exr:markov-two-state
1. 对$n = 0$，公式给出1。由@eq:markov-n-step得$P^{n+1}(0, 0) = P^n(0, 0)(1 - a) + (1 - P^n(0, 0)) b = b + (1 - a - b) P^n(0, 0)$。把$n$的公式代入右边：$b + (1 - a - b)\frac{b}{a + b} = \frac{b}{a + b}$，第二项多了一个因子$1 - a - b$。
2. 平稳律是 $\left(\frac{b}{a + b}, \frac{a}{a + b}\right)$。由于 $|1 - a - b| < 1$，$P^n(0, 0) \to \frac{b}{a + b} = \pi(0)$，以速率 $|1 - a - b|^n$。
3. 对$a = b = 1$，链在0和1之间交替。公式仍然成立，给出$P^n(0, 0) = \frac12 (1 + (-1)^n)$，但没有极限：这条链的周期是2。
:::

::: solution exr:markov-doubly-stochastic
对均匀分布$u(i) = \frac{1}{|S|}$，$\sum_i u(i) P(i, j) = \frac{1}{|S|} \sum_i P(i, j) = \frac{1}{|S|}$，因为$j$这一列的和为1。对牌组，设$q(\rho)$为洗牌实现排列$\rho$的概率。从顺序$\sigma$到顺序$\tau$的概率是$q(\rho)$，对应唯一一个把$\sigma$变成$\tau$的排列$\rho$。对固定的$\tau$，每个$\rho$都恰好来自一个$\sigma$，所以$\tau$这一列的和为$\sum_\rho q(\rho) = 1$。这个矩阵是双随机矩阵，均匀分布是平稳分布。
:::

::: solution exr:markov-classes-find
路径$1 \to 2 \to 1$和$3 \to 4 \to 5 \to 3$给出类$\{1, 2\}$和$\{3, 4, 5\}$，6是吸收态。没有箭头从其他状态进入1或2，也没有箭头离开6。闭合类是$\{6\}$。类$\{1, 2\}$不闭合（$2 \to 3$），$\{3, 4, 5\}$也不闭合（$5 \to 6$）。状态1和2的周期是2。返回3、4或5都要绕循环$3 \to 4 \to 5 \to 3$走一圈，所以这些状态的周期是3。
:::

::: solution exr:markov-roulette
这里 $\rho = \frac{19}{18}$。破产概率是 $\frac{\rho^{10} - \rho^{20}}{1 - \rho^{20}} \approx 0.632$，平均投注次数是 $\frac{10}{q - p} - \frac{20}{q - p} \cdot \frac{1 - \rho^{10}}{1 - \rho^{20}} \approx 97.7$，其中 $q - p = \frac{1}{37}$。在公平游戏中，破产概率是 $\frac12$，平均次数为 $10 \cdot 10 = 100$ 次投注。每局投注的微小优势为 $\frac{1}{37}$，使破产概率增加 $0.13$。
:::

::: solution exr:markov-function
已知$Y_0 = a$和$Y_1 = a$，链具有$X_0 = 1$和$X_1 = 2$，因为若$2 \to 3$，就会使$Y_1 = b$。于是$X_2 = 3$和$Y_2 = b$。所以$\mathbb{P}(Y_2 = a \mid Y_1 = a, Y_0 = a) = 0$。已知$Y_0 = b$和$Y_1 = a$，链具有$X_0 = 3$、$X_1 = 1$，所以$X_2 = 2$和$Y_2 = a$：条件概率为1。两个条件的概率都是正的，为$\frac13$。给定过去时，$Y_2$的分布取决于比$Y_1$更多的信息，所以$(Y_n)$不是马尔可夫链。状态$a$看不出链是在1还是在2。
:::

::: solution exr:markov-patterns
1. 状态为 0（无进展）或 1（上次抛出的是正面）。从状态 0 抛出正面则转移到状态 1。从状态 1 抛出正面保持在状态 1，抛出反面则结束等待。因此 $k_0 = 1 + \frac12 k_1 + \frac12 k_0$和$k_1 = 1 + \frac12 k_1$。然后 $k_1 = 2$和$k_0 = 2 + k_1 = 4$。
2. @chk:markov-hitting的方程给出$k_0 = 2 + k_1$、$k_1 = \frac32 + \frac34 k_0$，因此得到$k_0 = \frac72 + \frac34 k_0$和$k_0 = 14$。
3. 每个模式在给定的时间对上出现的概率为$\frac14$，所以在长期来看，平均每4个时间对出现一次。HH的出现可以重叠：连续抛出HHH就含有两个HH。所以HH成簇出现，簇与簇之间的间隔平均比4长。HT的出现不能重叠。在这条链中，在状态1时，HT失败就是抛出正面，这会使过程留在状态1。在状态1时，HH失败就是抛出反面，这会使过程回到状态0。
:::

::: solution exr:markov-reflecting-walk
由@thm:first-step-analysis得$k_N = 0$、$k_0 = 1 + k_1$，以及$k_i = 1 + \frac12 (k_{i-1} + k_{i+1})$对$0 < i < N$成立。序列$N^2 - i^2$满足这些：由$1 + \frac12 (2N^2 - (i - 1)^2 - (i + 1)^2) = 1 + N^2 - i^2 - 1$得$1 + N^2 - 1 = N^2$。这些方程确定了解：$k_0$和第一个方程给出$k_1$，中间各方程由$k_i$和$k_{i-1}$给出每个$k_{i+1}$。所以$k_N$是$k_0$的线性函数，$k_N = 0$确定了$k_0$。解是有限的，所以它是最小解，并且$k_i = N^2 - i^2$。
:::

::: solution exr:markov-period-gcd
返回时间是形如$3a + 5b$的和，其中$a, b \ge 0$、$a + b \ge 1$。3和5的最大公约数是1，所以周期是1。这个集合是$R(i) = \{3, 5, 6, 8, 9, 10, 11, \dots\}$：缺少1、2、4和7，而$8 = 3 + 5$、$9 = 3 \cdot 3$、$10 = 2 \cdot 5$给出三个连续元素，所以每个$n \ge 8$都在集合中。最小的$N$是8。在@exr:markov-large-returns中，$1 = 2 \cdot 3 - 5$给出$p = 6$和$q = 5$，而上界$q^2 = 25$远大于8。对于两个互素的数$a$和$b$，$ab - a - b + 1$的精确值是一个西尔维斯特定理。
:::

::: solution exr:markov-biased-walk
1. 一个$2n$步的返回包含$n$步上行和$n$步下行，因此$P^{2n}(0, 0) = \binom{2n}{n} p^n q^n$。由于$\binom{2n}{n} \le 2^{2n}$，该值至多为$(4pq)^n$。此外$1 - 4pq = (p + q)^2 - 4pq = (p - q)^2 > 0$。
2. 级数$\sum_n (4pq)^n$收敛，因此$\sum_n P^n(0, 0) < \infty$和0是瞬态的。该随机游走是不可约的，所以所有状态都是瞬态的。
3. $X_n$是独立步长之和，其均值为$p - q \ne 0$。由强大数定律，$\frac{X_n}{n} \to p - q$以概率1成立，因此$|X_n| \to \infty$，且该随机游走只访问0有限次。
:::

::: solution exr:markov-king
国王的走法是图上的随机游走，因此由@ex:markov-graph-walk得$\pi(u) = \frac{\deg u}{2|E|}$。棋盘有4个度数为3的角点、24个度数为5的边方格和36个度数为8的内部方格。各点度数之和为$12 + 120 + 288 = 420$。一个角点的概率为$\pi = \frac{3}{420} = \frac{1}{140}$，因此由@eq:markov-kac可知，平均返回时间是140步。
:::

::: solution exr:markov-restart
事件$A$是事件$\{X_0 = i_0, \dots, X_m = i_m\}$的不相交并，每个事件对应路径集合$B$中的一条路径，且满足$i_m = i$。对@eq:markov-path在这些路径上求和：
$$ \mathbb{P}(A \cap \{X_{m+1} = j_1, \dots, X_{m+n} = j_n\}) = \sum_{(i_0, \dots, i_m) \in B} \mu(i_0) P(i_0, i_1) \cdots P(i_{m-1}, i) \cdot P(i, j_1) P(j_1, j_2) \cdots P(j_{n-1}, j_n) . $$
前几个因子的和是$\mathbb{P}(A)$，后几个因子与路径无关。因此左边是$\mathbb{P}(A) \, P(i, j_1) \cdots P(j_{n-1}, j_n)$。除以$\mathbb{P}(A)$，并使用@eq:markov-path计算从$i$出发的链。
:::

::: solution exr:markov-large-returns
根据@def:period后的注记，$A$中有有限多个元素$a_1, \dots, a_r$，它们的最大公约数为1。首先，我们对$r$归纳，寻找满足$c_1 a_1 + \dots + c_r a_r = 1$的整数$c_1, \dots, c_r$。当$r = 1$时，取$a_1 = 1$和$c_1 = 1$。当$r \ge 2$时，设$g$为$a_1, \dots, a_{r-1}$的最大公约数。由归纳法，$g$是$a_1, \dots, a_{r-1}$的整数线性组合。$g$和$a_r$的任一公因数都能整除$a_1, \dots, a_r$的每一项，因此$\gcd(g, a_r) = 1$，再由@thm:bezout得$x g + y a_r = 1$。把$g$的组合式代入这个方程。

现在设$p$为满足$c_k > 0$的项$c_k a_k$之和，设$q$为满足$c_k < 0$的项之和的相反数。则$p - q = 1$，且$p \in A$，因为$A$对加法封闭。若$q = 0$，则$p = 1 \in A$，且每个$n \ge 1$都是若干个1之和，所以$N = 1$适用。否则$q \in A$也成立。设$N = q^2$和$n \ge N$。作除法：$n = aq + b$，其中$0 \le b < q$，所以$a \ge q > b$。于是
$$ n = aq + b(p - q) = (a - b) q + b p , $$
$a - b \ge 1$个$q$与$b \ge 0$个$p$的和。所以$n \in A$。
:::

::: solution exr:markov-mean-time-eq
由尾部公式（@prop:tail-formula）得 $k_i = \sum_{m \ge 1} \mathbb{P}_i(H_A \ge m)$；当 $H_A$ 可以是 $\infty$ 时，该式仍成立，且两边均满足 $\infty$。对于 $i \notin A$、$\mathbb{P}_i(H_A \ge 1) = 1$，第一步的论证给出 $\mathbb{P}_i(H_A \ge m + 1) = \sum_j P(i, j) \mathbb{P}_j(H_A \ge m)$。对于 $j \in A$ 和 $m \ge 1$，最后一个因子为 0，因此仅统计 $j \notin A$。对 $m \ge 1$ 求和：
$$ k_i = 1 + \sum_{m \ge 1} \sum_{j \notin A} P(i, j) \, \mathbb{P}_j(H_A \ge m) = 1 + \sum_{j \notin A} P(i, j) \, k_j . $$
因为所有项都是非负的，所以求和的顺序可以改变。为满足最小性，设$(x_i)$取值于$[0, \infty]$，且满足@eq:markov-time-eq。与第1部分证明中的归纳法相同，可得对每个$n$都有$x_i \ge \sum_{m=1}^{n} \mathbb{P}_i(H_A \ge m)$：对$i \notin A$，
$$ x_i = 1 + \sum_{j \notin A} P(i, j) \, x_j \ge 1 + \sum_{j \notin A} P(i, j) \sum_{m=1}^{n} \mathbb{P}_j(H_A \ge m) = \sum_{m=1}^{n+1} \mathbb{P}_i(H_A \ge m) . $$
设 $n \to \infty$。
:::

::: solution exr:markov-central-binomial
由$\binom{2n}{n} = \binom{2n-2}{n-1} \frac{(2n)(2n-1)}{n^2}$得$a_n = a_{n-1} \frac{2n - 1}{2n}$，以及$a_1 = \frac12$。因此得$a_n = \prod_{k=1}^{n} \frac{2k - 1}{2k}$。对于上界，$(2k - 1)^2 \le (2k - 1)(2k + 1)$给出$\left(\frac{2k - 1}{2k}\right)^2 \le \frac{2k - 1}{2k + 1}$，这些分数乘积除以$k = 1, \dots, n$构成 telescoping 项，结果为$\frac{1}{2n + 1}$。对于下界，$(2k - 1)^2 \ge (2k - 2) \cdot 2k$给出$\left(\frac{2k - 1}{2k}\right)^2 \ge \frac{k - 1}{k}$（关于$k \ge 2$），以及
$$ a_n^2 = \frac14 \prod_{k=2}^{n} \left(\frac{2k - 1}{2k}\right)^2 \ge \frac14 \prod_{k=2}^{n} \frac{k - 1}{k} = \frac{1}{4n} . $$
:::

::: solution exr:markov-geometric-tail
对每个$i$选取$m_i$，使$P^{m_i}(i, k) > 0$。设$m$为所有$m_i$中最大的一个，它至少为1；设$\varepsilon$为所有$P^{m_i}(i, k)$中最小的一个。则对每个$i$都有$\mathbb{P}_i(H_k \le m) \ge \mathbb{P}_i(X_{m_i} = k) \ge \varepsilon$。现在对$t$进行归纳。事件$\{H_k > tm\}$是事件$A_l = \{H_k > tm, X_{tm} = l\}$的不相交并，且每个$A_l$只依赖于$X_0, \dots, X_{tm}$。给定$A_l$时，由@prop:markov-restart，链从$l$重新开始，并且避开$k$至少$m$步的概率至多为$1 - \varepsilon$。因此
$$ \mathbb{P}_i(H_k > (t + 1) m) \le \sum_l \mathbb{P}_i(A_l) (1 - \varepsilon) = \mathbb{P}_i(H_k > tm) (1 - \varepsilon) . $$
由尾部公式，$\mathbb{E}_i[H_k] = \sum_{s \ge 0} \mathbb{P}_i(H_k > s)$。将$s$按$m$分块：满足$tm \le s < (t + 1) m$的块至多贡献$m (1 - \varepsilon)^t$，而几何级数（@prop:ser-geometric）给出上界$\frac{m}{\varepsilon}$。最后，由第一步分析，$\mathbb{E}_k[T_k] = 1 + \sum_j P(k, j) \mathbb{E}_j[H_k] \le 1 + \frac{m}{\varepsilon}$。
:::

::: solution exr:markov-tv-formula
设$B$为一个事件。$B$中在$B^*$之外的点满足$\mu(i) - \nu(i) \le 0$，$B^*$中在$B$之外的点满足$\mu(i) - \nu(i) > 0$。因此
$$ \mu(B) - \nu(B) \le \sum_{i \in B \cap B^*} (\mu(i) - \nu(i)) \le \sum_{i \in B^*} (\mu(i) - \nu(i)) = \mu(B^*) - \nu(B^*) . $$
互换$\mu$和$\nu$的角色，同样的论证给出：对$B^*$的补集$C$，有$\nu(B) - \mu(B) \le \nu(C) - \mu(C)$。两个分布的总质量都为1，因此$\nu(C) - \mu(C) = \mu(B^*) - \nu(B^*)$。这证明了第一个等式，且事件$B^*$达到最大值。对于第二个等式，$\sum_i |\mu(i) - \nu(i)|$等于$B^*$上的$\mu(i) - \nu(i)$之和加上$C$上的$\nu(i) - \mu(i)$之和，而这两个和相等。
:::

::: solution exr:markov-lean
集合`rowStochastic ℝ n`是一个子半群，因此对乘法和幂运算封闭。子半群的一般引理`mul_mem`和`pow_mem`完成了证明：

```lean
open Matrix

example {n : Type*} [Fintype n] [DecidableEq n] (P Q : Matrix n n ℝ)
    (hP : P ∈ rowStochastic ℝ n) (hQ : Q ∈ rowStochastic ℝ n) :
    P * Q ∈ rowStochastic ℝ n :=
  mul_mem hP hQ

example {n : Type*} [Fintype n] [DecidableEq n] (P : Matrix n n ℝ)
    (hP : P ∈ rowStochastic ℝ n) (k : ℕ) :
    P ^ k ∈ rowStochastic ℝ n :=
  pow_mem hP k
```

第二个例子说明$P^k$是转移矩阵，见@eq:markov-n-step之后的内容。Mathlib 对$k$归纳来证明这一点：$P^0$是单位矩阵，它是行随机的；而$P^{k+1} = P^k P$是两个行随机矩阵的乘积，这正是第一个例子。第一个例子的证明是@eq:markov-n-step之后的计算$\sum_j \sum_l P(i, l) Q(l, j) = \sum_l P(i, l) = 1$。
:::

::: solution exr:markov-pagerank-compute
Go 包的测试 `TestPageRankDamping` 得到这些结果。

| $d$ | 步骤 | 页面 0 到 5 的 PageRank 值 |
| --- | --- | ------ |
| $0.5$ | 25 | $0.2389, 0.1532, 0.2502, 0.1220, 0.1138, 0.1220$ |
| $0.85$ | 52 | $0.3347, 0.1747, 0.3381, 0.0526, 0.0473, 0.0526$ |
| $0.99$ | 73 | $0.3949, 0.1978, 0.3951, 0.0042, 0.0038, 0.0042$ |

第3、4和5页不会收到来自第0、1和2页的链接。浏览者只能通过跳跃到达这些页面，之后很快就会沿着链接返回到0和2页。当$d$增大时，跳跃变得越来越少，这些页面所占比例从$0.358$下降到$0.012$。步数随着$d$增加而增长，但增长速度比@exr:markov-pagerank-rate所给出的上界$d^n$要慢：对于这个网络，矩阵$G$的第二大特征值的模大约为$0.71 d$。
:::

::: solution exr:markov-return-compute
使用测试`TestReturnFraction`的种子时，当$d = 1, 2, 3$时，相应的分数分别为$0.9919$、$0.7351$和$0.3388$。其他种子会得到不同的值，偏差约为$0.01$。对于$d = 3$，该分数接近$0.3405$：在空间中的游走若返回，通常返回得很早，首次返回发生在$10^4$步之后的概率很小。对于$d = 2$，它远小于1，因为到时间$n$仍未返回的概率只按$\frac{\pi}{\ln n}$下降。对于$d = 1$，$2m$步的游走未返回的概率为$a_m$（方法见@exr:markov-biased-walk）。取$m = 5000$时，$a_{5000} \approx \frac{1}{\sqrt{5000 \pi}} \approx 0.0080$，而模拟给出$1 - 0.9919 = 0.0081$。
:::

::: solution exr:markov-excursions
对$r$进行归纳。当$r = 1$时，命题为$\mathbb{P}_k(\tau_1 = l_1) = \mathbb{P}_k(T_k = l_1)$，这正是定义。设$m = l_1 + \dots + l_r$，令$A$为事件$\{L_1 = l_1, \dots, L_r = l_r\}$。它只依赖于$X_0, \dots, X_m$，且$A \subset \{X_m = k\}$。若$\mathbb{P}_k(A) > 0$，则由@prop:markov-restart，时刻$m$之后的链就是从$k$开始的链，因此$\mathbb{P}_k(L_{r+1} = l \mid A) = \mathbb{P}_k(T_k = l)$。乘以$\mathbb{P}_k(A)$，再用归纳假设。若$\mathbb{P}_k(A) = 0$，则关于$r + 1$的命题两边都为0。
:::

::: solution exr:markov-coupling-glue
1. $Z_0 = Y_0$，因为$T = 0$意味着$X_0 = Y_0$，所以$Z_0 \sim \nu$。固定这一对过程到时刻$n$为止的一个历史$h$。它决定了是否$T \le n$。若$T \le n$，则$Z_n = X_n$和$Z_{n+1} = X_{n+1}$，在给定$h$时，其分布为$P(X_n, \cdot)$。若$T > n$，则$Z_n = Y_n$和$Z_{n+1} = Y_{n+1}$：如果$T = n + 1$，则$X_{n+1} = Y_{n+1}$仍然成立。给定$h$时，$Y_{n+1}$的分布为$P(Y_n, \cdot)$。因此两种情形下都有$\mathbb{P}(Z_{n+1} = z \mid h) = P(Z_n, z)$。对满足$z_0, \dots, z_n$到$Z$的路径$h$的所有历史求和：$\mathbb{P}(Z_0 = z_0, \dots, Z_{n+1} = z_{n+1}) = \mathbb{P}(Z_0 = z_0, \dots, Z_n = z_n) P(z_n, z_{n+1})$。由归纳法，这等于@eq:markov-path；而由@prop:markov-path，$Z$是从$\nu$出发的链。
2. $(X_n, Z_n)$是$\mu P^n$与$\nu P^n$的耦合，且只有当$n < T$时才有$X_n \ne Z_n$。由@lem:coupling-inequality，$d_{TV}(\mu P^n, \nu P^n) \le \mathbb{P}(T > n)$。
:::

::: solution exr:markov-pagerank-rate
1. 对每个分布$\mu$，都有$\mu U(j) = \sum_i \mu(i) \frac1m = \frac1m$。因此$\mu U = \nu U$，且$\mu G - \nu G = (1 - d)(\mu U - \nu U) + d (\mu - \nu) Q = d (\mu - \nu) Q$。对于没有链接的页面，$G$的行是均匀的，它们符合这一形式，其中$Q$的行是均匀的。
2. $\sum_j \left|\sum_i (\mu(i) - \nu(i)) Q(i, j)\right| \le \sum_j \sum_i |\mu(i) - \nu(i)| Q(i, j) = \sum_i |\mu(i) - \nu(i)|$由三角不等式及$Q$的行和可得。
3. 由第1和第2部分可知，$\sum_j |\mu G(j) - \nu G(j)| \le d \sum_i |\mu(i) - \nu(i)|$。将此式应用$n$次，使用$\nu = \pi$、$\pi G = \pi$：$d_{TV}(\mu G^n, \pi) \le d^n \, d_{TV}(\mu, \pi) \le d^n$。
:::

::: solution exr:markov-tree-reversible
固定一个根$r$，并设$\pi(r) = 1$。对顶点$v \ne r$，令$u$为从$r$到$v$的唯一路径上、位于$v$之前的顶点，并设$\pi(v) = \pi(u) \frac{P(u, v)}{P(v, u)}$，该值为正。由构造可知，对树中的每条边，@eq:markov-detailed-balance成立。若$i \ne j$不是一条边，则$P(i, j) = P(j, i) = 0$，且等式两边均为0。当$i = j$时，等式两边相等。除以$\sum_v \pi(v)$即得一个分布律。它满足细致平衡，因此该链是可逆的。赌徒破产问题和厄伦费斯特链是例子：它们的图是一条路径，而路径是一棵树。
:::

::: solution exr:markov-polya-three
1. $(i - 1, j + 1, k)$与$(i, j, k)$的项之比为$\frac{i}{j + 1}$，若$i \ge j + 2$成立，则该比值大于1。所以，最大的一项中三个数彼此相差不超过1。
2. 先取$n = 3m$。由斯特林公式，$\frac{(3m)!}{(m!)^3} 3^{-3m} \sim \frac{\sqrt{2\pi \cdot 3m}}{(2\pi m)^{3/2}} = \frac{\sqrt3}{2\pi m}$，因此沿$n = 3m$有$n Q_n \to \frac{3\sqrt3}{2\pi}$。对于$n = 3m + 1$，最大项位于$(m + 1, m, m)$，它等于$3m$的项乘以$\frac{3m + 1}{3(m + 1)}$。对于$n = 3m + 2$，最大项位于$(m + 1, m + 1, m)$，它等于$3m$的项乘以$\frac{(3m + 1)(3m + 2)}{9 (m + 1)^2}$。两个因子都趋于1。因此$n Q_n$沿模3的每一类$n$收敛，并且有界：$Q_n \le \frac{c}{n}$。
3. $P^{2n}(0, 0) \le a_n Q_n \le \frac{1}{\sqrt{2n + 1}} \cdot \frac{c}{n} \le \frac{c}{n^{3/2}}$，且$\sum n^{-3/2}$收敛（@prop:p-series）。
4. 在$\mathbb{Z}^4$上，$P^{2n}(0, 0) = \sum_{i+j+k+l=n} \frac{(2n)!}{(i! j! k! l!)^2} 8^{-2n} = a_n \sum \left(\frac{n!}{i! j! k! l!} 4^{-n}\right)^2$。四格情形的分布中最大一项的阶为$n^{-3/2}$，由同样的论证可得$P^{2n}(0, 0) \le c \, n^{-2}$，因此级数收敛。
:::
