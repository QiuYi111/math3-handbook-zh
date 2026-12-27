---
title: 该方法
---

本节一般地陈述该方法，并将其应用于公式和$K_n$的着色。

## 一般步骤

设$\Omega = \Omega_1 \times \dots \times \Omega_n$是有限概率空间的乘积空间，其中$n \ge 1$，并取乘积概率，因此坐标$\omega_1, \dots, \omega_n$相互独立。对取值$a_1, \dots, a_j$，令$A(a_1, \dots, a_j)$为事件$\{\omega_1 = a_1, \dots, \omega_j = a_j\}$，并规定$A() = \Omega$。

::: definition def:drnd-conditional-method (条件期望法) {lean="none: an algorithm on probability spaces; algorithms are not modeled"}
设 $X \colon \Omega \to \mathbb{R}$ 是定义在有限概率空间乘积 $\Omega = \Omega_1 \times \dots \times \Omega_n$ 上的随机变量。**条件期望法**依次选择 $a_1 \in \Omega_1, \dots, a_n \in \Omega_n$。在第 $j$ 步，它在满足 $\mathbb{P}(\omega_j = a) > 0$ 的值 $a$ 中选择一个使
$$ \mathbb{E}[X \mid A(a_1, \dots, a_{j-1}, a)] , $$
它返回点 $(a_1, \dots, a_n)$。为使 $X$ 尽可能小，它取使该平均值最小的值。
:::

每个事件$A(a_1, \dots, a_j)$的方法具有正概率$\prod_{i \le j} \mathbb{P}(\omega_i = a_i)$，因此条件期望存在（@def:conditional-expectation-value）。令$M_j = \mathbb{E}[X \mid A(a_1, \dots, a_j)]$，使得$M_0 = \mathbb{E} X$。写出$A = A(a_1, \dots, a_{j-1})$。由独立性$\mathbb{P}(A \cap \{\omega_j = a\}) = \mathbb{P}(A) \, \mathbb{P}(\omega_j = a)$，按$\omega_j$的取值将$\mathbb{E}[X \mid A]$拆分。
$$ M_{j-1} = \sum_{a \colon \mathbb{P}(\omega_j = a) > 0} \mathbb{P}(\omega_j = a) \, \mathbb{E}[X \mid A \cap \{\omega_j = a\}] . $$ {#eq:drnd-average}
这些权重之和为 1，因此最大的条件均值至少为$M_{j-1}$。故$M_0 \le M_1 \le \dots \le M_n$。最后一个事件就是单点$\omega^* = (a_1, \dots, a_n)$，所以$M_n = X(\omega^*)$，并且
$$ X(\omega^*) \ge \mathbb{E} X . $$ {#eq:drnd-end}
同样地，取最小值的做法给出$X(\omega^*) \le \mathbb{E} X$。若$X$统计坏事件数，且$\mathbb{E} X < 1$，则它最终到达一个满足$X = 0$的点。@fig:drnd-tree展示了一个小公式上的方法。

::: figure fig:drnd-tree {fig=d4-drnd-tree width=1}
公式的子句为$x_1 \lor x_2 \lor x_3$、$\neg x_1 \lor x_2$、$\neg x_2 \lor \neg x_3$和$\neg x_1 \lor x_3$，其部分赋值树如下。每个节点显示：在给定从根到该节点的路径上各变量取值时，满足子句数$X$的条件均值；左子节点把下一个变量设为 1。根节点为$\mathbb{E} X = 25/8$。该方法沿着粗路径$x_1 = 0$、$x_2 = 1$、$x_3 = 0$前进，依次经过均值$7/2$、$7/2$和 4，最终满足全部 4 个子句。
:::

该方法至多计算$\sum_j \lvert \Omega_j \rvert$个条件均值。如果每个条件均值的计算时间都是多项式时间，那么该方法的时间也是多项式时间。@fig:drnd-tree把它展示为沿部分赋值树向下走的过程。

## 大切口

::: theorem thm:drnd-max-cut (线性时间的大割) {lean="none: the statement is about an algorithm and its running time, which are not modeled"}
设图$G$有$n$个顶点和$m$条边。@alg:drnd-max-cut在时间$O(n + m)$内为$G$找到一个至少有$m/2$条边的割。
:::

::: algorithm alg:drnd-max-cut (用条件期望找大割)
1. 对$j = 1, \dots, n$：令$a$和$b$分别为在$i < j$的邻居$v_i$$v_j$中，位于 0 侧和位于 1 侧的个数
2. 若$a > b$，把$v_j$放在 1 侧，否则放在 0 侧
3. 返回各顶点所在的侧
:::

::: proof
设$X$是随机割的大小。由@eq:drnd-cut-mean可知，把$v_j$放在 1 侧比放在 0 侧使条件均值大$a - b$。因此该算法就是@def:drnd-conditional-method法，由@eq:drnd-end可知，它最终得到一个至少有$\mathbb{E} X = m/2$条边的割。第 1 步对每个邻居列表只读一遍，所以时间为$O(n + m)$。
:::

`examples/D4/derandom`中的函数`MaxCut`就是该算法。它的顶点为$0, \dots, n - 1$，主循环的内容如下：

```go file=examples/D4/derandom/derandom.go region=max-cut
side := make([]int, n)
for v := 0; v < n; v++ {
    var count [2]int
    for _, u := range adj[v] {
        if u < v {
            count[side[u]]++
        }
    }
    if count[0] > count[1] {
        side[v] = 1
    }
}
```

该测试在少于 30 个顶点的 1000 个随机图上运行，并检查割至少有$m/2$条边。

## 满足大多数子句

与第 5 章一样，$k$-SAT 公式有布尔变量$x_1, \dots, x_n$和若干子句，每个子句是$k$个文字的“或”，这些文字涉及$k$个不同的变量；文字为$x_i$或$\neg x_i$。均匀随机赋值违反一个子句的概率为$2^{-k}$，因此平均满足$(1 - 2^{-k}) m$个子句。

::: theorem thm:drnd-max-sat (一个公式的大多数子句) {lean="none: the statement is about an algorithm and its running time, which are not modeled"}
设$k \ge 1$，设$\varphi$是一个含$n$个变量和$m$个子句的$k$-SAT 公式。@alg:drnd-max-sat在时间$O(k n m)$内找到一个赋值，使其至少满足$\varphi$中的$(1 - 2^{-k}) m$个子句。
:::

::: algorithm alg:drnd-max-sat (用条件期望满足大多数子句)
1. 对于$j = 1, \dots, n$：设$w_+ = w_- = 0$
2. 对每个子句$C$，如果它在$x_j$上有一个文字，而在$x_1, \dots, x_{j-1}$上没有一个真文字，就取这个子句。设$u$是它在$x_{j+1}, \dots, x_n$上的文字个数。若$C$成立，就把$2^{-u}$加到$w_+$上$x_j$；若$C$成立，就把它加到$w_-$上$\neg x_j$
3. 若$w_+ \ge w_-$，设$x_j$为真，否则为假
4. 返回该赋值
:::

::: proof
设这些值是独立的公平比特，令$X$为满足的子句数。固定$x_1, \dots, x_j$的值。一个在固定文字中没有真文字、在自由变量上有$u$个文字的子句$C$，恰在这$u$个文字全为假时不满足。因此
$$ \mathbb{P}(C \text{ satisfied} \mid x_1, \dots, x_j) = \begin{cases} 1 & \text{if a fixed literal of } C \text{ is true,} \\ 0 & \text{if all literals of } C \text{ are fixed and false,} \\ 1 - 2^{-u} & \text{otherwise.} \end{cases} $$ {#eq:drnd-clause-mean}
$X$的条件均值是这些数的和。$x_j$的值只影响步骤2中涉及相应子句的项。取一个这样的子句$C$，其自由文字数为$u$。当$x_j$在$C$中的文字为真时，@eq:drnd-clause-mean给出1；为假时，给出$1 - 2^{-u}$。因此取真值使条件均值增加$w_+ - w_-$，步骤3就是该方法。由@eq:drnd-end，该赋值至少满足$(1 - 2^{-k}) m$个子句。步骤2对每个$j$读取一次$km$个文字，因此时间为$O(knm)$。
:::

若$m < 2^k$，则$(1 - 2^{-k}) m > m - 1$，所以该赋值满足所有子句。对于不同长度的子句，该证明给出至少$\sum_C (1 - 2^{-\lvert C \rvert})$个满足的子句。函数`MaxSat`把权重保持为整数，乘以最长子句长度$L$对应的$2^L$。@fig:drnd-maxsat在随机公式上展示了它。

::: figure fig:drnd-maxsat {fig=d4-drnd-maxsat width=1}
在$r = 1, \dots, 10$时，3-SAT随机公式中@alg:drnd-max-sat满足的子句比例，变量数为$n = 50$，子句数为$m = 50r$。每个子句含3个互不相同的随机变量，每个变量以概率$1/2$被取反（种子2026）。圆点表示20个公式的平均值，竖条表示范围。虚线为$7/8$，即随机赋值的平均值。200个比例全部高于它；最低的是$0.924$，出现在$m = 500$。
:::

在@fig:drnd-maxsat中，该比例随$m/n$增大而趋近$7/8$，但始终远高于它。

## 含少量单色团的着色

第一章计算了$K_n$的随机着色中单色$K_k$的平均个数（@eq:fmm-ramsey-mean）。该方法可达到这个数。

::: proposition prop:drnd-ramsey-coloring (用条件期望给$K_n$着色) {lean="none: the statement is about an algorithm and its running time, which are not modeled"}
设$2 \le k \le n$。存在一个算法，能在$O\big( k^3 \binom{n}{k} \big)$的时间内把$K_n$的边染成红色和蓝色，使单色$K_k$至多有$\binom{n}{k} 2^{1 - \binom{k}{2}}$个。对固定的$k$，该时间为$O(n^k)$。
:::

::: proof
用独立的公平硬币把边$e_1, \dots, e_N$（$N = \binom{n}{2}$）染成红色或蓝色，令$X$为$k$个顶点中$\binom{k}{2}$条边同色的顶点集个数。则$\mathbb{E} X = \binom{n}{k} 2^{1 - \binom{k}{2}}$由@eq:fmm-ramsey-mean得到，并应用该方法中使目标最小化的形式。固定$e_1, \dots, e_j$的颜色。对一个$k$元集$S$，设$r$和$b$为其内部红边和蓝边的条数，且$f = \binom{k}{2} - r - b$。则
$$ \mathbb{P}(S \text{ monochromatic} \mid e_1, \dots, e_j) = \begin{cases} 0 & \text{if } r > 0 \text{ and } b > 0, \\ 2^{-f} & \text{if exactly one of } r, b \text{ is positive,} \\ 2^{1-f} & \text{if } r = b = 0 . \end{cases} $$ {#eq:drnd-clique-mean}
$e_{j+1}$ 的颜色仅在包含边的集合中改变。对于每一个 $k$ 集合，保持 $r$ 和 $b$。在包含 $e_{j+1}$ 的集合上，先在红色和蓝色 $e_{j+1}$ 后分别求和 @eq:drnd-clique-mean，然后取和较小的颜色。这就是方法，因此到 @eq:drnd-end 时，染色中最多有 $\mathbb{E} X$ 个单色的 $K_k$。总共，集合被访问了 $N \binom{n-2}{k-2} = \binom{k}{2} \binom{n}{k}$ 次，每次耗时 $O(k)$，因此总时间是 $O(k^3 \binom{n}{k})$。
:::

通俗地说，一条红边提高了目前已全红的顶点集成为单色的机会，同时使目前已全蓝的顶点集不再可能成为单色。所以这条边会染成红色，除非按$2^{-f}$加权后，全红集超过全蓝集。

若$\binom{n}{k} 2^{1 - \binom{k}{2}} < 1$，则该着色不含单色$K_k$，并说明$R(k, k) > n$。当$n$接近$2^{k/2}$时，时间为约$n^k = 2^{k^2/2}$；目前还不知道有关于$n$的多项式时间的此类着色构造。@fig:drnd-ramsey展示了$k = 4$时的计数。

::: figure fig:drnd-ramsey {fig=d4-drnd-ramsey width=1}
对$n = 4, \dots, 24$，按@prop:drnd-ramsey-coloring所述方法给$K_n$的边染色（边按字典序处理，平局时取红色）后，所得单色$K_4$的个数。曲线是界$\binom{n}{4}/32$。对$n \le 10$，该方法找不到单色$K_4$。在$n = 17$处找到23个，而界为$74.375$；在$n = 24$处找到180个，而界为$332.0625$。
:::

在@fig:drnd-ramsey中，该着色的结果远低于界。然而，由$R(4, 4) = 18$可知，对$n \le 17$存在不含单色$K_4$的着色，而该方法在$11 \le n \le 17$时找不到它。

::: check chk:drnd-conditional
1. 在@fig:drnd-tree中，验证根均值$25/8$是其两个子节点均值$11/4$和$7/2$的平均值。
2. 一个2-SAT公式有3个子句。@alg:drnd-max-sat至少满足几个？
3. 在@prop:drnd-ramsey-coloring中取$k = 3$和$n = 4$时，界是多少？该算法保证什么？
:::
