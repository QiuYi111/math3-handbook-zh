---
title: 返回的时间
---

本节中$(X, \mathcal{B}, \mu, T)$是一个系统和$\mu(A) > 0$。

## 返回时间与诱导映射

::: definition def:prc-return-time (返回时间与诱导变换)
**返回到集合的时间** $A$ 是定义在 $X$ 上的函数$r_A(x) = \min \{ n \ge 1 : T^n x \in A \}$，若不存在这样的$n$，则取$r_A(x) = \infty$。设$\mu_A(E) = \mu(A \cap E) / \mu(A)$ 是 $A$ 上的概率测度。在$A$ 上，定义 $T$ 的**诱导变换**：对满足$r_A(x) < \infty$ 的$A$ 中每个点$x$，令$T_A x = T^{r_A(x)} x$。
:::

集合$\{r_A \le n\}$是$T^{-1}A \cup \dots \cup T^{-n}A$，所以$r_A$是可测的。由@thm:prc-poincare可知，$A$中返回无限多次的点组成一个集合，它在$A$中具有满测度，且$T_A$将这个集合映到自身。

$T_A$是否保持测度$\mu_A$？若$T$可逆，则$A$的各部分$\{r_A = n\}$在$T^n$作用下的像互不相交，并且覆盖了$A$，至多相差一个零测集。没有逆映射时，这些像可能重叠。因此我们先对点进入$A$之前进行计数。对于$n \ge 0$和$C \subseteq A$令
$$ E_n(C) = \{ x : T^n x \in C , \; T^j x \notin A \text{ for } 0 \le j < n \} , \qquad E_n = E_n(A) . $$ {#eq:prc-entry-sets}
所以$E_n$是那些在时间$n$最先进入$A$的点的集合，其中时间$0$是计时的。集合$E_0 = A, E_1, E_2, \dots$两两不相交，且$E_0(C) = C$。

::: lemma lem:prc-entry (进入前一步)
对于$n \ge 0$和$C \subseteq A$，集合$T^{-1}E_n(C)$是$E_{n+1}(C)$与$\{ x \in A : r_A(x) = n + 1, \; T_A x \in C \}$的不相交并集。因此
$$ \mu(E_n(C)) = \mu(E_{n+1}(C)) + \mu( \{ x \in A : r_A(x) = n + 1, \; T_A x \in C \} ) . $$ {#eq:prc-entry}
:::

::: proof
点$Tx$在$E_n(C)$中当且仅当$T^{n+1} x \in C$且$T^j x \notin A$对$1 \le j \le n$成立。若$x \notin A$，则这意味着$x \in E_{n+1}(C)$。若$x \in A$，则说明$x$首次回到$A$的时间为$n + 1$，位于$C$点。由于$T$始终保持$\mu$，即使$\mu(X) = \infty$，该式成立。
:::

::: proposition prop:prc-induced (诱导变换保持测度)
设$(X, \mathcal{B}, \mu, T)$为一个系统且$\mu(A) > 0$。则$\mu_A(T_A^{-1} C) = \mu_A(C)$对每个$C \subseteq A$成立。
:::

::: proof
加@eq:prc-entry到$n = 0, 1, \dots, N - 1$。这得到
$$ \mu(C) = \mu(E_N(C)) + \mu( \{ x \in A : r_A(x) \le N, \; T_A x \in C \} ) . $$ {#eq:prc-entry-sum}
集合$E_N$彼此不相交，且测得空间的总测度为$1$，因此$\mu(E_N(C)) \le \mu(E_N) \to 0$。由测度的连续性，最后一项趋于$\mu(T_A^{-1}C)$。
:::

## Kac的定理

::: theorem thm:prc-kac (卡茨)
设$(X, \mathcal{B}, \mu, T)$为一个系统且$\mu(A) > 0$。则
$$ \int_A r_A \, d\mu = \mu\Big( \bigcup_{n \ge 0} T^{-n}A \Big) , $$ {#eq:prc-kac}
进入$A$的点所构成集合的测度。如果该系统是遍历的，则积分等于$1$，对于测度$\mu_A$，$r_A$的平均值为$1/\mu(A)$。
:::

这是**卡茨的返回时间定理**。对于一个可逆的$T$，它有一个图示。在每一个$x \in A$上，放置一列$r_A(x)$层，每层上有$x, Tx, \dots, T^{r_A(x) - 1}x$个点（@fig:prc-kac）。除了零测集外，这些柱状结构恰好包含每个曾经进入$A$的点一次。

::: figure fig:prc-kac {fig=n16-prc-kac width=0.85}
$A = [0, 0.1)$列对应旋转角度$\frac{\sqrt5 - 1}{2}$。该映射每一步上升一层，从顶层回到$A$。所有楼层的总面积为$1$。
:::

::: proof
取$C = A$代入@eq:prc-entry，并将$n = m, m + 1, \dots$的方程相加。由于$\mu(E_N) \to 0$以及$A$上的几乎每一个点都会返回，
$$ \mu(E_m) = \sum_{n \ge m} \mu( A \cap \{r_A = n + 1\} ) = \mu( A \cap \{r_A > m\} ) , \qquad m \ge 0 . $$ {#eq:prc-kac-tail}
左右两边之和除以$m \ge 0$等于$\bigcup_m E_m = \bigcup_m T^{-m}A$的测度。在$A$上成立$r_A = \sum_{m \ge 0} 1_{\{r_A > m\}}$，因此右边之和为$\int_A r_A \, d\mu$（@prop:mct-series）。对于一个遍历系统，该并集的测度为$1$，依据@thm:mps-ergodic-forms。
:::

## 两个例子

::: example ex:prc-golden (黄金旋转)
设$\alpha = \frac{\sqrt5 - 1}{2} = 0.6180\dots$，$Tx = x + \alpha \bmod 1$，$A = [0, 0.1)$。在$\alpha, 2\alpha, \dots, 13\alpha$这些数中，只有$5\alpha = 3 + 0.0902$、$8\alpha = 5 - 0.0557$、$13\alpha = 8 + 0.0344$距离某个整数不超过$0.1$。所以当$x < 0.0098$时$r_A = 5$，当$x \ge 0.0557$时$r_A = 8$，在这两种情形之间时$r_A = 13$，其中$x + 0.0344 < 0.1$。这三部分在$A$中所占比例分别是$0.0983$、$0.4427$、$0.4590$。平均值约为$5 \cdot 0.0983 + 8 \cdot 0.4427 + 13 \cdot 0.4590 = 10 = 1 / m(A)$（四舍五入）。这正是卡茨定理，因为该旋转是遍历的（@thm:mps-rotation）。映射$T_A$把三个区间按相反的顺序排列（@fig:prc-golden）。
:::

::: figure fig:prc-golden {fig=n16-prc-golden width=0.9}
黄金旋转在$A = [0, 0.1)$上诱导的变换。上栏：$A$中返回次数为$5$、$13$和$8$的部分。下栏：它们在$T_A$下的像。
:::

::: example ex:prc-coin (抛硬币中的两个词)
设$T$为公平硬币抛掷序列的平移，设$A$为一个三字母词的圆柱体。该系统是遍历的（@prop:mps-bernoulli-ergodic）且$\mu(A) = \frac18$。所以在出现词$000$之后，平均需等待$8$次抛掷才能遇到下一个$000$，在出现$001$之后也需等待$8$次抛掷才能遇到下一个$001$。

若一开始还没有出现任何字符，平均要抛多少次才能凑出这个词？这个平均值是有限的，因为每连续抛三次就得到该词，其概率为$\frac18$。对$000$，设$e_j$是当最后$j$次抛掷结果为$0$时，还需继续抛掷的次数的平均值。则$e_0 = 1 + \frac12 e_1 + \frac12 e_0$、$e_1 = 1 + \frac12 e_2 + \frac12 e_0$、$e_2 = 1 + \frac12 e_0$，所以$e_0 = 14$。对$001$，连续出现第三个零时进展不会倒退，所以最后一个方程变成$e_2 = 1 + \frac12 e_2$，于是$e_0 = 8$。
:::

为什么$14$和$8$不同？$000$这样的词会成群出现：下一次抛掷以概率$\frac12$又凑出一个$000$，为了平衡这一点，其余等待时间就很长。若从随机时刻开始，很可能正处在一个长间隔里。@exr:prc-waiting把这一点说得很精确：$r_A$在$X$上的平均值是$\frac12 \int_A r_A (r_A + 1) \, d\mu$。

卡茨定理并未给出返回时间的分布。对于$000$，返回时间$1, 2, \dots, 8$具有相应的概率。
$$ \tfrac12, \; 0, \; 0, \; \tfrac{1}{16}, \; \tfrac{1}{32}, \; \tfrac{1}{32}, \; \tfrac{1}{32}, \; \tfrac{7}{256} , $$ {#eq:prc-law}
如@alg:prc-returns所计算的（@fig:prc-geometric）。

::: figure fig:prc-geometric {fig=n16-prc-geometric width=1.0}
返回词$000$的返回时间$r$的分布规律。（a）各概率；虚线是均值为$8$的指数分布的密度$\frac18 e^{-t/8}$。（b）尾部概率$P(r > n)$；虚线为$e^{-t/8}$。
:::

::: pitfall pit:prc-kac (是哪个平均值？)
平均值$1/\mu(A)$取自$A$上的所有点。它不是从$X$中随机一点出发的平均等待时间。此外，几乎每一个点必须进入$A$。对于$A$上的恒等映射$r_A = 1$。
:::

现在来看气体。假设每个$100$分子以概率$\frac12$处于左半部分，且彼此独立。所有分子都在左半部分的集合$A$具有测度$2^{-100}$。如果系统是遍历的，则平均返回时间是$2^{100} = 1.27 \cdot 10^{30}$步。每秒走一步，则这相当于$4 \cdot 10^{22}$年。

::: check chk:prc-return
1. 设$T$为角度是$\frac14$的旋转，并设$A = [0, \frac18)$。求$r_A$在$A$上的值，即求@eq:prc-kac中的积分，并求出最终会进入$A$的所有点组成的集合。
2. 从还没有抛掷的状态开始，词$00$和词$01$中，哪个的平均等待时间更长？哪个的平均返回时间更长？
3. 该系统是遍历的，且在$A$上$r_A \le 1/\mu(A)$。证明$r_A$在$A$上几乎处处为常数。
:::
