---
title: 类和周期
---

有些状态之间可以互相到达，有些则不能。一个赌徒拥有5个单位时能到达0，但拥有0个单位的赌徒会一直停在0。本节将状态分成若干类，并衡量返回某个状态的节奏。这两个想法都来自转移图。

## 互通类

::: definition def:markov-accessible (可达状态与互通状态)
设$P$是$S$上的转移矩阵。如果对某个$n \ge 0$有$P^n(i, j) > 0$，则称状态$j$从状态$i$[可达]{.idx}，记作$i \to j$。如果$i \to j$且$j \to i$，则称状态$i$与$j$互通，记作$i \leftrightarrow j$。
:::

::: lean def:markov-accessible
:::

由@eq:markov-paths可知，$P^n(i, j) > 0$当且仅当转移图中存在从$i$到$j$的长度为$n$的路径（沿箭头）：一个非负项的和为正，当且仅当其中一项为正。因此，$i \to j$当转移图中存在从$i$到$j$的有向路径时成立。每个状态均可从自身到达，路径长度为0，因为$P^0(i, i) = 1$。

::: proposition prop:markov-communicate-equivalence (互通是一种等价关系)
关系$\leftrightarrow$是定义在$S$上的等价关系（@def:equivalence-relation）。
:::

::: proof
它是自反的，因为$i \to i$。它是对称的，因为$i \leftrightarrow j$的定义对$i$和$j$是对称的。关于传递性，只需证明由$i \to j$和$j \to k$可得$i \to k$。取$m$和$n$，使$P^m(i, j) > 0$和$P^n(j, k) > 0$成立。由@eq:markov-ck，得$P^{m+n}(i, k) = \sum_l P^m(i, l) P^n(l, k) \ge P^m(i, j) P^n(j, k) > 0$，因为求和中的每一项都是非负的。
:::

::: lean prop:markov-communicate-equivalence
:::

这个证明中的不等式在本章会反复用到：对所有状态$i, j, k$和所有$m, n \ge 0$，
$$ P^{m+n}(i, k) \ge P^m(i, j) \, P^n(j, k) . $$ {#eq:markov-ck-lower}
用文字来说：从$i$到$k$走$m + n$步的一种方式，是在第$m$步经过$j$。

::: definition def:communicating-class (互通类)
$\leftrightarrow$（@def:equivalence-class）的等价类是该链的**沟通类**。一个状态集合$C$是**闭类**，当且仅当它是沟通类，并且对所有$i \in C$和$j \notin C$都有$P(i, j) = 0$。状态$i$满足$P(i, i) = 1$是**吸收态**。
:::

::: lean def:communicating-class
:::

一条进入闭类的链永远不会离开该类。一个吸收态$i$单独构成闭类$\{i\}$。在赌徒破产问题中，状态0和$N$是吸收态。状态$1, \dots, N - 1$构成一个类，但它不是闭类：从状态1出发，以概率$q$转移到状态0。

::: definition def:irreducible-chain (不可约链)
如果一条链的所有状态都互通，也就是$S$是一个互通类，那么这条链是**不可约的**。
:::

::: lean def:irreducible-chain
:::

天气链是不可约的，因为其矩阵中的每个元素都是正数。在$\mathbb{Z}$上的简单随机游走是不可约的：它从$i$向右走$j - i$步到达$j > i$。厄恩费斯特链也是不可约的，原因相同。图上的随机游走恰好在图连通时是不可约的（@def:connected），因为它的箭头就是图的边，方向双向。

::: example ex:markov-classes (具有三个类的链)
在状态$1, 2, 3, 4, 5$处，链从1转移到2或3的概率均为$\frac12$；从2转移到1、2或5的概率均为$\frac13$。从3转移到4，从4转移到3或4的概率均为$\frac12$，且5是吸收态。@fig:classes展示了该图。路径$1 \to 2 \to 1$显示了$1 \leftrightarrow 2$，而$3 \to 4 \to 3$显示了$3 \leftrightarrow 4$。没有箭头离开集合$\{3, 4\}$或集合$\{5\}$，因此这些状态都不会到达1或2。状态类为$\{1, 2\}$、$\{3, 4\}$和$\{5\}$。后两个是闭集，第一个不是：从1出发时链进入3，从2出发时进入5。从1或2出发的链会在某个时刻离开$\{1, 2\}$，并永远不再返回。@sec:markov-hitting计算出从1出发最终到达$\{5\}$的概率为$\frac13$，从2出发的概率为$\frac23$。
:::

::: figure fig:classes {fig=p1-classes width=0.85}
这是@ex:markov-classes中的链。方框表示它的三个互通类。闭类$\{3, 4\}$和$\{5\}$用阴影标出：链一旦进入其中一类，就会一直留在那里。类$\{1, 2\}$不是闭类，链最终会离开它，而且不再回来。
:::

类与类之间的箭头构成一个有向图，且没有有向环。假设有一条箭头从类$C$指向类$D$，还有一条路径从$D$回到$C$。那么$C$和$D$中的状态就能互通，$C$和$D$就会成为同一个类。所以，有限链总有一个闭类。从某个类出发，沿着指向其他类的箭头前进；由于类不会重复，经过有限步后，路径会停在一个没有出箭头的类中。

## 一个状态的周期

厄伦费斯特链每步移动一个球。因此，左瓮中的球数每步都会改变奇偶性，链只能在偶数步后回到起点。这种规律就是周期。

::: definition def:period (周期)
设$i$为一个状态，其$P^n(i, i) > 0$对应某个$n \ge 1$，设$R(i) = \{n \ge 1 : P^n(i, i) > 0\}$为可能返回时间的集合。状态$i$的**周期**$d(i)$是$R(i)$的最大公约数：能整除$R(i)$中每个元素的最大的正整数。若$d(i) = 1$成立，则状态$i$为非周期的。若链中所有状态均为非周期的，则该链为**非周期的**。
:::

::: lean def:period
:::

无限个正整数构成的集合，其最大公约数存在，且等于该集合中有限多个元素的最大公约数。列出集合中的元素$a_1 < a_2 < \cdots$，令$g_k$为$a_1, \dots, a_k$的最大公约数（@def:gcd，逐个元素依次加入）。于是$g_{k+1}$整除$g_k$，因此也整除$g_1 \ge g_2 \ge \cdots \ge 1$。不递增的正整数序列从某个$k$起为常数。它的最后一个值整除每个$a_k$，并且是具有这一性质的最大数。

集合$R(i)$对加法封闭：若$m, n \in R(i)$，则由@eq:markov-ck-lower得$P^{m+n}(i, i) \ge P^m(i, i) P^n(i, i) > 0$。若$P(i, i) > 0$，则$1 \in R(i)$且$d(i) = 1$。

::: proposition prop:markov-period-class (周期是类属性)
互相可达的两个状态具有相同的周期。特别地，不可约链的所有状态都具有相同的周期。
:::

::: proof
设$i \leftrightarrow j$，且$i \ne j$。取$a$和$b$，使$P^a(i, j) > 0$且$P^b(j, i) > 0$。由@eq:markov-ck-lower得$P^{a+b}(i, i) \ge P^a(i, j) P^b(j, i) > 0$，故$a + b \in R(i)$。对于$n \in R(j)$，先从$i$走到$j$，再从$j$返回$j$，用$n$步，最后从$j$走到$i$，得到$P^{a+n+b}(i, i) \ge P^a(i, j) P^n(j, j) P^b(j, i) > 0$。所以$d(i)$同时整除$a + b$和$a + n + b$，因而也整除它们的差$n$。于是$d(i)$是$R(j)$的公因数，故$d(i) \le d(j)$。将$i$与$j$互换，用同样的论证得到$d(j) \le d(i)$。
:::

::: lean prop:markov-period-class
:::

::: example ex:markov-ehrenfest-period (厄伦费斯特链的周期为2)
取$M = 3$个球。链从$k$到$k \pm 1$，所以每走一步都会改变$k$的奇偶性，而$R(0)$中只含偶数。$0 \to 1 \to 0$这条路径的概率为$1 \cdot \frac13$，所以$2 \in R(0)$且$d(0) = 2$。由@prop:markov-period-class，四个状态的周期都为2。@fig:periodic-chain画出了返回概率$P^n(0, 0)$。它们在奇数$n$处为0；沿偶数$n$趋近于$\frac14$，但不存在单一极限。
:::

::: figure fig:periodic-chain {fig=p1-periodic-chain width=1}
(a) 有3个球的厄伦费斯特链；状态是左瓮中球的个数。偶数状态加阴影。每走一步，都从偶数状态到奇数状态，或从奇数状态回到偶数状态。(b) 返回概率$P^n(0, 0)$随$n = 0, 1, \dots, 20$变化。在奇数$n$处为0，在$n = 2$处为$\frac13$，沿偶数$n$趋近于$\frac14$处的虚线。所以$P^n(0, 0)$没有极限。
:::

相同的奇偶性论证适用于$\mathbb{Z}$上的简单随机游走，其周期为2。对于连通图上的随机游走，周期为1或2，具体由图本身决定。

::: example ex:markov-graph-period (图上随机游走的周期)
设$G$为至少含一条边的连通图，设$u$为一个顶点。沿一条边往返$u \to v \to u$表明$2 \in R(u)$，所以$d(u)$为1或2。若$G$是二部图（@def:bipartite-graph），每走一步都从一侧到另一侧，所以每条闭路径的长度为偶数，故$d(u) = 2$。若$G$不是二部图，由@thm:bipartite-odd-cycle它有一个长度为奇数$\ell$的环。设$r$为从$u$到这个环的距离。走$r$步到环上，沿环绕$\ell$步，再走$r$步返回：这是一条长度为奇数$2r + \ell$的闭路径。所以$R(u)$既含2又含一个奇数，故$d(u) = 1$。
:::

周期性链可以变成非周期链。$P$的懒惰链的转移矩阵为$\frac12 (P + I)$：每一步以概率$\frac12$留在原地，否则按$P$走一步。这里$I(i, j)$在$i = j$时为1，其余为0。懒惰链的每个状态都满足$P(i, i) \ge \frac12 > 0$，所以懒惰链是非周期的，且它与$P$有相同的类。第7节使用懒惰厄伦费斯特链。

## 非周期链具有正幂。

对于非周期状态，每个足够大的时间都是可能的返回时间。证明使用F1（@thm:bezout）中的贝祖恒等式。

::: lemma lem:markov-aperiodic-power (长返回时间)
设$A$是正整数构成的集合，该集合对加法封闭，且最大公约数为1。则存在一个$N$，使得对每个$n \ge N$都有$n \in A$。
:::

::: proof
证明留作@exr:markov-large-returns。
:::

::: lean lem:markov-aperiodic-power
:::

::: proposition prop:markov-positive-power (正整数幂)
设$P$为有限集合$S$上一个不可约非周期链的转移矩阵。则存在一个$n_0$，对所有状态$i, j$和所有$n \ge n_0$，均有$P^n(i, j) > 0$。
:::

::: proof
对于每个状态$i$，集合$R(i)$在加法下封闭，且最大公因数为1，因此由@lem:markov-aperiodic-power可知，它包含每个$n \ge N_i$。对于每一对$i, j$，选取$m_{ij}$满足$P^{m_{ij}}(i, j) > 0$，由不可约性得出。对于$n \ge N_i + m_{ij}$，@eq:markov-ck-lower给出
$$ P^n(i, j) \ge P^{n - m_{ij}}(i, i) \, P^{m_{ij}}(i, j) > 0 . $$
取$n_0$为有限多个数$N_i + m_{ij}$中的最大值。
:::

::: lean prop:markov-positive-power
:::

该命题对周期链不成立：在厄伦费斯特链中，对每个奇数$n$都有$P^n(0, 0) = 0$。它对可约链也不成立：其中某些$P^n(i, j)$对所有$n$都为0。第7节用它让两条链的两个副本相遇。

::: pitfall pit:markov-period-one-step
周期不是最短返回时间的长度。一个可能返回时间为 4、6、8、10 等的状态，其周期是 2，而不是 4。此外，一个状态可以具有周期 1，即$P(i, i) = 0$：在@ex:markov-three的链中，状态 1 具有$P(1, 1) = 0$，但沿$1 \to 2 \to 1$返回需 2 步，沿$1 \to 2 \to 3 \to 1$返回需 3 步，因此$d(1) = 1$。
:::

::: check chk:markov-classes
1. 求$N = 4$时赌徒破产问题的通信类，并指出哪些类是闭的。
2. 求@ex:markov-three中链的每个状态的周期。该链不可约吗？
3. 5个顶点的环图上有随机游走。它的周期是多少？6个顶点的环图的周期是多少？
:::
