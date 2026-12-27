---
title: 卡特兰对象与循环引理
---

D1 已经在四类对象中见到了卡特兰数：二叉树、Dyck 路径、括号化和多边形三角剖分。它用两种方法证明了公式$C_n = \frac{1}{n+1}\binom{2n}{n}$：一次用生成函数，一次用反射原理。本节再增加两类：平面树和非交叉划分，并用明确的映射把它们和前面的对象联系起来。然后证明德沃列茨基–莫茨金的循环引理，由此得到公式的第三个证明和投票定理的第二个证明。

## 三类对象

::: definition def:invol-dyck-path (Dyck 路径)
半长为$n$的 **Dyck 路径**是由字母$U$和$D$组成的词，其中每种字母各出现$n$次，并且每个前缀中字母$U$的个数不少于字母$D$的个数。作为平面上的路径，它使用步$U = (1, 1)$和$D = (1, -1)$，从$(0, 0)$走到$(2n, 0)$，且从不低于水平轴。
:::

::: lean def:invol-dyck-path
:::

这就是@sec:catalan-numbers中的定义。长度为$2n$时，我们称其半长为$n$，这样下标就与$C_n$对应。由@prop:gf-dyck-count可知，半长为$n$的 Dyck 路径有$C_n$条。

::: definition def:invol-plane-tree (平面树)
**平面树**是带根的树，其中每个顶点的子节点按从左到右的顺序排列。等价地，平面树由一个根，以及一个有限的平面树列表$(T_1, \dots, T_k)$组成，其中$k \ge 0$，这些子树按顺序是根的各子节点的子树。
:::

::: lean def:invol-plane-tree
:::

D1 称这些树为有序树。平面树不是二叉树。平面树的每个顶点可以有任意多个孩子，只有一个孩子时，这也不是左孩子或右孩子。没有边的平面树有 1 棵，有 1 条边的有 1 棵，有 2 条边的有 2 棵（一条路径，以及一个有两个孩子的根），有 3 条边的有 5 棵。

::: definition def:invol-noncrossing-partition (非交叉划分)
将$[n]$划分为若干块的划分称为**非交叉划分**，当且仅当不存在$a < b < c < d$使得$a$和$c$在同一个块中，而$b$和$d$在另一个块中。
:::

::: lean def:invol-noncrossing-partition
:::

把点$1, \dots, n$按顺序放在圆上，并把每个块画成以其所有点为顶点的多边形。于是该划分是非交叉的，当且仅当这些多边形两两不相交。在$[4]$的 15 个划分中，只有$\{1, 3\}, \{2, 4\}$是交叉的，其余 14 个画在@fig:invol-noncrossing中。克雷瓦拉斯 [@kreweras1972] 最早把非交叉划分作为一类对象来研究。

::: figure fig:invol-noncrossing {fig=d2-invol-noncrossing width=1.0}
$[4]$的 14 个非交叉划分，其中各点从顶部开始按顺时针依次为$1, 2, 3, 4$。含两个点的块画成线段，更大的块画成阴影多边形。第一行是一个或两个块的划分，第二行是三个或四个块的划分。每个划分下方是在@thm:invol-catalan-bijections的映射下对应的 Dyck 路径。
:::

## 双射

@fig:invol-catalan-family给出$n = 3$时每一类对象的一个例子，并用下个定理中的映射把它们连起来。

::: figure fig:invol-catalan-family {fig=d2-invol-catalan-family width=1.0}
Dyck 路径$UUDUDD$以及其他四类对象中与它对应的对象。分别是：该路径作为轮廓对应的平面树；由首次返回得到的二叉树；再由该二叉树得到的五边形三角剖分。第五个是$[3]$的非交叉划分$\{1, 3\}, \{2\}$。
:::

::: theorem thm:invol-catalan-bijections (卡特兰对象之间的双射) {lean="none: this library has only the bijection of part 2, not the other three"}
设$n \ge 0$。下面每个映射都是双射，并且每一类都有$C_n$个对象。

1. 从有$n$条边的平面树到半长为$n$的 Dyck 路径的[轮廓]{.idx}映射。从根开始绕树行走，先沿最左边的子树向下走；每走一步远离根就写$U$，每返回一步就写$D$。
2. 从半长为$n$的 Dyck 路径到有$n$个节点的二叉树的映射$U P_1 D P_2 \mapsto (L, R)$。这里$P_1$在首次返回处结束，而$L$和$R$分别是$P_1$和$P_2$对应的二叉树。
3. 对于$n \ge 1$，从有$n$个节点的二叉树到顶点为$0, 1, \dots, n + 1$的凸多边形三角剖分的映射。根映射到三角形$0, k, n + 1$，其中$k = \lvert L \rvert + 1$；左子树$L$映射到多边形$0, \dots, k$的三角剖分，右子树$R$映射到$k, \dots, n + 1$的三角剖分。
4. 从$[n]$的非交叉划分到半长为$n$的 Dyck 路径的映射。依次对$i = 1, 2, \dots, n$，如果$i$是含有$b$个元素的块中的最小元素，就写$U^b$，然后写$D$。
:::

::: proof
映射 2 和映射 3 就是@prop:gf-dyck-count和@prop:gf-triangulations中的分解，把它们当作映射来看。D1 已经证明，这种分解是唯一的，而且指定各部分的每一种选择都对应一个对象，因此这两个映射是双射。

映射 1。这次行走沿每条边向下、向上各走一次，因此词中每种字母都有$n$个。走过一个前缀后，行走位于某个顶点，而$U$的个数减去$D$的个数就是这个顶点的深度，它从不为负。因此这个词是 Dyck 路径。反过来，从根开始逐个读取 Dyck 路径的字母。遇到$U$，就在当前顶点的其他子节点右边添加一个新的子节点，并走到它那里。遇到$D$，就走到父节点。前缀条件说明$D$永远不会要求走根节点的父节点。这样就按行走顺序逐个重建子节点，从而重建整棵树，因此两个映射互为逆映射。

映射 4。元素$1, \dots, i$所在的块，其最小元素都不超过$i$，因此到第$i$个$D$为止，写下的字母$U$至少有$i$个。所以这个词是 Dyck 路径。为了求映射的逆，我们需要一个事实。如果第$i$步后，一个块的最小元素不超过$i$，并且有元素大于$i$，就称它是开放的。如果$i$不是它所在块$B$的最小元素，那么$B$就是第$i - 1$步后最小元素最大的开放块。事实上，设$B'$是满足$\min B < \min B' < i$的开放块，设$d \in B'$满足$d > i$。于是$\min B < \min B' < i < d$，且$\min B$和$i$在$B$中，$\min B'$和$d$在$B'$中：这就产生了交叉。

因此，下面的读法给出映射的逆。维护一个开放块的栈，并记录每个块还剩多少个元素。对于第$i$个字母$D$，令$b$为它前面字母$U$的个数。如果$b > 0$，那么$i$会开启一个新块，含$b$个元素；若$b > 1$，该块入栈顶。如果$b = 0$，那么$i$归入栈顶的块；该块满时就出栈。前缀条件保证需要时栈不为空。这种读法只把$i$放进栈顶的块，因此不会产生交叉。事实上，如果$a < a' < i < d$，其中$a, i \in B$，并且$a', d \in B'$，那么在$i$到来时，$B'$在栈中位于$B$之上，因为$d$还没有出现。因此每个 Dyck 路径恰好来自一个非交叉划分。

现在这四类对象都和 Dyck 路径一样多；由@prop:gf-dyck-count可知，这个数是$C_n$。
:::

@fig:invol-plane-tree-dyck给出了有 5 条边的树的映射 1。每条边对应一对匹配的字母：它的字母$U$，以及回到同一高度的字母$D$。

::: figure fig:invol-plane-tree-dyck {fig=d2-invol-plane-tree-dyck width=0.9}
有 5 条边的平面树及其轮廓$UUDUDDUUDD$。每条边标有它对应的两步的编号，即向下的一步和返回的一步，并标有这两步在路径中的颜色。
:::

函数`DyckToNC`在`examples/D2/involution`中是地图4的堆栈读取。其测试检查所有$n \le 10$，验证平面树、Dyck路径与非交叉划分之间的映射互为逆映射。对于$n \le 9$，它还将非交叉划分与遍历所有$[n]$的划分进行比较。

## 循环引理

第三个卡塔兰公式证明是按旋转来计数单词的。设$x = (x_1, \dots, x_N)$为一组整数，即步长。它的[部分和]{.idx}是$s_j = x_1 + \dots + x_j$，其中$s_0 = 0$。$x$的[旋转]{.idx}由$r$得到，对于$0 \le r < N$，是$(x_{r+1}, \dots, x_N, x_1, \dots, x_r)$。若其所有部分和$s_1, \dots, s_N$均为正，则称该旋转为“好旋转”。**循环引理**对好旋转进行计数。

::: theorem thm:invol-cycle-lemma (循环引理) {lean="none: a long combinatorial proof on rotations"}
设$x_1, \dots, x_N$为整数，对每个$i$满足$x_i \le 1$，且总和$k = x_1 + \dots + x_N \ge 1$。则$x$的$N$个旋转中，恰好有$k$个是好旋转。
:::

::: proof
令$x$对所有整数$j$按$x_{j+N} = x_j$周期延拓。将部分和延拓到所有整数$j$，使$s_j - s_{j-1} = x_j$且$s_0 = 0$。则$s_{j+N} = s_j + k$。按$r$旋转后，其部分和为$s_{r+1} - s_r, \dots, s_{r+N} - s_r$。由于$s_{j+N} > s_j$，按$r$的旋转是好旋转，当且仅当
$$ s_j > s_r \qquad \text{for every integer } j > r . $$ {#eq:invol-good-index}
称满足@eq:invol-good-index的任意整数$r$为好指标。则$r$是好指标，当且仅当$r + N$是好指标。

当$j \to \infty$时，和$s_j$趋于$+\infty$；当$j \to -\infty$时，趋于$-\infty$。因此，对每个整数$v$，集合$\{ j : s_j \le v \}$非空，并且有最大元素$r(v)$。于是$s_{r(v)} \le v < s_{r(v)+1} \le s_{r(v)} + 1$，因为每一步至多为 1。所以$s_{r(v)} = v$，并且$r(v)$是好指标，因为其后的每个和都超过$v$。反过来，好指标$r$是满足$s_j \le s_r$的最大$j$，所以$r = r(s_r)$。因此$v \mapsto r(v)$是从整数到好指标的递增双射。由于$s_{j+N} = s_j + k$，我们有$r(v + k) = r(v) + N$。所以在$N$个指标$0, 1, \dots, N - 1$中，恰好有$k$个好指标，其值为$r(v)$，对应$k$个连续的整数$v$。
:::

这个引理可追溯到 Dvoretzky 和 Motzkin [@dvoretzky1947]，Raney 于1960年在一篇关于幂级数反演的论文中证明了其一种形式 [@raney1960]。@fig:invol-cycle-lemma展示了步长为 $\pm 1$ 且满足 $N = 7$ 和 $k = 1$ 的情形。

::: figure fig:invol-cycle-lemma {fig=d2-invol-cycle-lemma width=1.0}
$UDDUUDU$的七个旋转，其中$U = +1$，$D = -1$。每条路径都从灰色轴线出发，结束于高度 1。只有彩色的旋转$UUDUUDD$在出发后始终位于轴线上方，正如$k = 1$时的循环引理所预测的。
:::

这个证明给出一个算法。指标$r$是好指标，当且仅当$s_r$小于其后的所有和。对于$0 \le r < N$，由周期性，只需考察到$s_{2N}$为止的后续和。

::: algorithm alg:invol-cycle-lemma (好的旋转)
1. 输入：整数$x_1, \dots, x_N$，每个至多为 1，且总和为正
2. 用$s_0 = 0$和$s_j = s_{j-1} + x_{((j-1) \bmod N) + 1}$计算$s_0, s_1, \dots, s_{2N}$
3. $\mu \leftarrow s_{2N}$
4. 对于$r = 2N - 1, 2N - 2, \dots, 0$：
5. | 若$r < N$且$s_r < \mu$：把$r$记为好的
6. | $\mu \leftarrow \min(\mu, s_r)$
7. 返回记录的$r$
:::

循环执行$2N$次，每次工作量固定，所以算法用时$O(N)$。Go 函数`GoodShifts`实现了这个算法。它的测试检查$k$的计数：对所有由$a \le 9$个字母$+1$和$b < a$个字母$-1$组成的词，以及一个含其他步长的词。

```go file=examples/D2/involution/involution.go region=cycle-lemma
s := make([]int, 2*n+1) // s[j] = x[0] + ... + x[j-1], over two periods
for j := 0; j < 2*n; j++ {
    s[j+1] = s[j] + x[j%n]
}
min := s[2*n] // the least partial sum after the current place
var good []int
for r := 2*n - 1; r >= 0; r-- {
    if r < n && s[r] < min {
        good = append(good, r)
    }
    if s[r] < min {
        min = s[r]
    }
}
```

## 两个推论

::: corollary cor:invol-catalan-third-proof (卡塔兰公式的第三种证明)
对于$n \ge 0$，半长度为$n$的Dyck路径的数量是
$$ C_n = \frac{1}{2n + 1} \binom{2n + 1}{n} = \frac{1}{n + 1} \binom{2n}{n} . $$
:::

::: proof
设$W$为包含$n + 1$个字母$U = +1$和$n$个字母$D = -1$的词的集合，所以$\lvert W \rvert = \binom{2n+1}{n}$，且每个词的总和为 1。统计满足$(w, r)$、$w \in W$、$0 \le r \le 2n$且$w$按$r$旋转后为好旋转的词对。根据$k = 1$时的循环引理，每个$w$恰好对应一个这样的$r$，所以共有$\binom{2n+1}{n}$对。另一方面，好词$g$恰好是一个词的$r$次旋转，即对$g$做$2n + 1 - r$次旋转；共有$2n + 1$个$r$取值。所以好词的个数是$\binom{2n+1}{n}/(2n + 1)$。

好词以$U$开头，其余部分的高度始终至少为 1，最后回到高度 1。因此，好词就是形如$UP$的词，其中$P$是半长度为$n$的 Dyck 路径。最后，$\frac{1}{2n+1}\binom{2n+1}{n} = \frac{(2n)!}{n!\,(n+1)!} = \frac{1}{n+1}\binom{2n}{n}$。
:::

::: lean cor:invol-catalan-third-proof
:::

用$a$个字母$+1$和$b$个字母$-1$做同样的计数，再次得到 D1 的投票定理。

::: corollary cor:invol-ballot (用循环引理证明投票定理) {lean="none: rests on the cycle lemma"}
设$a > b \ge 0$。在由$a$个字母$+1$与$b$个字母$-1$组成的$\binom{a+b}{a}$个词中，恰好有$\frac{a - b}{a + b}\binom{a+b}{a}$个词的所有部分和都为正。
:::

::: proof
每个词的总和为$k = a - b \ge 1$。像上一个证明那样，统计词对$(w, r)$。每个词$w$恰好有$a - b$个好旋转，这样得到$(a - b)\binom{a+b}{a}$对。每个好词来自$a + b$对，每一对对应一个$r$。相除即可。
:::

这就是@thm:ballot：所有部分和都为正的词，表示一种计票顺序，其中候选者$A$在每轮投票后都领先。D1 的证明使用了反射原理。循环引理用旋转代替反射。它适用于$\pm 1$以外的步长，只要每一步至多为 1。第 12 章利用这一点来统计子节点数任意的树。

::: check chk:invol-catalan
1. 用栈读取法找出$[4]$的非交叉划分，使它的 Dyck 路径为$UUDUDDUD$。
2. 找出$DUUDUDU$的良好旋转，以及去掉其首字母后轮廓为该旋转的平面树。
:::
