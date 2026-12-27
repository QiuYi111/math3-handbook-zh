---
title: 字符串与编码
---

长度为 $n$ 的字母表 $\Sigma$ 的词是一个包含 $n$ 个字母的列表 $u = u_1 u_2 \dots u_n$，这些字母来自 $\Sigma$。字母表可以是英语的 26 个字母，也可以是 DNA 的四种碱基 A、C、G 和 T，或是二进制的两个比特 0 和 1。拼写检查器会寻找与打字错误最接近的字典词。消息接收方会寻找与带噪声的词最接近的码词。两者都需要定义词之间的距离。

## 汉明距离

::: definition def:ms-hamming-distance (汉明距离)
设$\Sigma^n$是字母表$\Sigma$上长度为$n$的词的集合。$\Sigma^n$中两个词$u$和$v$的**汉明距离**是它们不同位置的数量：
$$ d_H(u, v) = \#\{ i : 1 \le i \le n, \ u_i \ne v_i \} . $$
:::

::: lean def:ms-hamming-distance
:::

例如 $d_H(\mathtt{karolin}, \mathtt{kathrin}) = 3$，因为两个词在第 3、4 和 5 个位置不同，且 $d_H(\mathtt{1011101}, \mathtt{1001001}) = 2$。汉明距离是定义在 $\Sigma^n$ 上的一个度量。它至少为 0，当且仅当两个词在每个位置都相同时才为 0。它具有对称性。对于三角不等式，取三个词 $u$、$v$ 和 $w$。如果 $u_i \ne w_i$ 在某个位置 $i$，则 $u_i \ne v_i$ 或 $v_i \ne w_i$，否则将导致 $u_i = v_i = w_i$。因此，$u$ 和 $w$ 不同的位置集合包含在两个集合的并集中：即$u$ 和 $v$ 不同的位置，以及$v$ 和 $w$ 不同的位置。计数可得 $d_H(u, w) \le d_H(u, v) + d_H(v, w)$。

对于比特，可以画图表示。$\{0, 1\}^n$中的一个词是立方体$[0, 1]^n$的一个顶点，而$d_H(u, v)$是立方体上从$u$到$v$的路径所需的最少边数（@fig:ms-hamming-cube）。每条边只改变一位，所以从$u$到$v$的路径至少需要$d_H(u, v)$条边；把所有不同的位逐个改变，就得到恰好有这么多条边的路径。对于比特，$d_H(u, v) = \sum_i |u_i - v_i|$也是两个顶点在$\mathbb{R}^n$中的出租车距离$d_1$。

::: figure fig:ms-hamming-cube {fig=n3-ms-hamming-cube width=0.55}
$\{0, 1\}^3$的八个词是立方体的八个顶点；每个词的坐标就是它的字母。两个词只在一处不同时，它们之间有一条边。填色的顶点是与$\mathtt{000}$距离不超过 1 的词，三条粗边组成的路径说明了$d_H(\mathtt{000}, \mathtt{111}) = 3$。
:::

## 编辑距离

汉明距离只比较长度相同的词，而且一个缺失的字母会被算作很多处错误。词$\mathtt{abcdef}$和$\mathtt{bcdefa}$在六个位置上全都不同，尽管两次编辑就能把第一个词变成第二个词：先删除第一个字母，再把它加到末尾。任意长度字符串之间的距离计算的是所需的编辑次数。

对字符串的一次编辑是以下三种操作之一：在某个位置插入一个字母，删除一个字母，或把一个字母替换为另一个字母。令$\Sigma^*$为$\Sigma$上所有有限字符串构成的集合，其中包含空串。

::: definition def:ms-edit-distance (编辑距离)
**编辑距离** $d_E(s, t)$ 是$\Sigma^*$中两个字符串 $s$ 和 $t$ 之间把 $s$ 变为 $t$ 所需的最少编辑次数。
:::

某些编辑操作总是足够：删除$s$中的所有字母，然后插入$t$中的字母。因此$d_E(s, t)$是一个有限数，至多等于两个字符串长度之和。编辑距离也称为莱文斯坦距离，因其首次研究而得名[@levenshtein1966]。

::: theorem thm:ms-edit-distance (编辑距离是一个度量。)
编辑距离是$\Sigma^*$上的一个度量。对于两个长度分别为$m$和$n$的字符串$s$和$t$，
$$ |m - n| \le d_E(s, t) \le \max(m, n) , $$
并且对于$m = n$也成立$d_E(s, t) \le d_H(s, t)$。
:::

::: proof
不经过编辑，$s$不会变成$s$，所以$d_E(s, s) = 0$。若$s \ne t$，则至少需要一次编辑，所以$d_E(s, t) \ge 1$。对于对称性，每种编辑都能由一种编辑撤销：插入由删除撤销，删除由插入撤销，替换由替换撤销。所以，从$s$到$t$的$k$次编辑序列，按相反顺序撤销后，就是从$t$到$s$的$k$次编辑序列。对于三角不等式，先把从$r$到$s$的最短编辑序列和从$s$到$t$的最短编辑序列接起来。这是从$r$到$t$的$d_E(r, s) + d_E(s, t)$次编辑序列，而最短序列不会比它更长。

每次编辑最多改变长度1，因此得到下界。对于上界，设$m \le n$：将$s$中与$t$的前$m$个字母不同的字母替换，然后插入$t$的后$n - m$个字母。此过程最多需要$m + (n - m) = n$次编辑。对于$m = n$，替换不同字母需$d_H(s, t)$次编辑。
:::

## 计算编辑距离

尝试所有编辑列表需要很长时间。一个记录两个字符串开头距离的表格效果更好。设$s = a_1 \dots a_m$和$t = b_1 \dots b_n$，并设$D(i, j)$为从$s$的前$i$个字母到$t$的前$j$个字母的编辑距离。则$D(i, 0) = i$和$D(0, j) = j$成立，因为只有删除或只有插入才能起作用。对于$i, j \ge 1$，
$$ D(i, j) = \min \big( D(i - 1, j - 1) + [a_i \ne b_j], \ D(i - 1, j) + 1, \ D(i, j - 1) + 1 \big) , $$ {#eq:ms-edit-recursion}
其中$[a_i \ne b_j]$在字母不同时为1，相同时为0。

::: proposition prop:ms-edit-recursion (编辑距离的递推关系)
这些数$D(i, j)$满足@eq:ms-edit-recursion。
:::

::: proof
记$s_i$和$t_j$分别为$s$的前$i$个字母和$t$的前$j$个字母。右边至少是$D(i, j)$。要得到第一项，先在字母$a_i$前面把$s_{i-1}$变成$t_{j-1}$，若二者不同，再把$a_i$替换为$b_j$。要得到第二项，删除$a_i$，再把$s_{i-1}$变成$t_j$。要得到第三项，把$s_i$变成$t_{j-1}$，并在末尾插入$b_j$。

再看另一个不等式。从$s_i$到$t_j$取一条最短的编辑序列，并跟踪最后一个字母$a_i$在过程中的变化。有以下三种情况。如果$a_i$在某一步被删除，就去掉这次删除以及所有替换该字母的操作。剩下的操作把$s_{i-1}$变成$t_j$，且编辑次数至少少1次，所以$D(i, j) \ge D(i - 1, j) + 1$。如果$a_i$保留下来，成为$t_j$的最后一个字母，那么其他字母的编辑把$s_{i-1}$变成$t_{j-1}$；如果$a_i \ne b_j$，序列中还至少替换$a_i$一次；所以$D(i, j) \ge D(i - 1, j - 1) + [a_i \ne b_j]$。如果$a_i$保留下来，但不是最后一个字母，那么$b_j$是后来插入的、排在它后面的字母。去掉那次插入以及所有替换该字母的操作，就把$s_i$变成$t_{j-1}$，所以$D(i, j) \ge D(i, j - 1) + 1$。每种情况下，$D(i, j)$都至少等于右边。
:::

这个递推关系逐行填满表格，每一项由前面三个项得出。这是 Wagner 和 Fischer 的方法[@wagner1974]，是动态规划的一个实例。

::: algorithm alg:ms-edit-distance (通过表格计算编辑距离)
1. 给定字符串$s = a_1 \dots a_m$和$t = b_1 \dots b_n$
2. 对于$i = 0, \dots, m$，设定$D(i, 0) = i$；对于$j = 0, \dots, n$，设定$D(0, j) = j$
3. 对于$i = 1, \dots, m$
4. | 对于$j = 1, \dots, n$
5. | | 由@eq:ms-edit-recursion确定$D(i, j)$
6. 返回 $D(m, n)$
:::

表格有$(m + 1)(n + 1)$项，每一项需要固定步数，所以工作量与$mn$成正比。Go 函数按这个算法实现。它把字符串$s$和$t$读成 rune 切片`a`和`b`，rune 是 Go 的“字母”，因此`a[i-1]`对应$a_i$：

```go file=examples/N3/editdist/editdist.go region=table
// D[i][j] is the distance from the first i letters of a
// to the first j letters of b.
D := make([][]int, m+1)
for i := range D {
    D[i] = make([]int, n+1)
    D[i][0] = i // delete i letters
}
for j := 0; j <= n; j++ {
    D[0][j] = j // insert j letters
}
for i := 1; i <= m; i++ {
    for j := 1; j <= n; j++ {
        sub := D[i-1][j-1]
        if a[i-1] != b[j-1] {
            sub++ // substitute the last letter
        }
        del := D[i-1][j] + 1 // delete the last letter of a
        ins := D[i][j-1] + 1 // insert the last letter of b
        D[i][j] = min(sub, del, ins)
    }
}
return D[m][n]
```

该包的测试检查已知值，例如$d_E(\mathtt{kitten}, \mathtt{sitting}) = 3$。对于字母表$\{\mathtt{a}, \mathtt{b}, \mathtt{c}\}$上数千个随机字符串，测试还检查度量的三条规则以及@thm:ms-edit-distance中的上下界。

::: example ex:ms-edit-table (从缺陷到草坪)
$s = \mathtt{flaw}$和$t = \mathtt{lawn}$的表格中，每一行对应$s$的一个开头，每一列对应$t$的一个开头：

| | $\varnothing$ | l | a | w | n |
| --- | --- | --- | --- | --- | --- |
| $\varnothing$ | 0 | 1 | 2 | 3 | 4 |
| f | 1 | 1 | 2 | 3 | 4 |
| l | 2 | 1 | 2 | 3 | 4 |
| a | 3 | 2 | 1 | 2 | 3 |
| w | 4 | 3 | 2 | 1 | 2 |

例如，第 a 行、第 a 列的项是$D(2, 1) + 0 = 1$，因为两个字母相同：只需删除一次，就把$\mathtt{fl}$变成$\mathtt{l}$，并保留$\mathtt{a}$。最后一项是$d_E(\mathtt{flaw}, \mathtt{lawn}) = 2$：删除$\mathtt{f}$，再插入一个$\mathtt{n}$。这两个词的编辑距离是 4，因为它们在每个位置上都不同。
:::

## 纠错码

一条带噪声的线路会发送由$\{0, 1\}^n$组成的字词，有时会翻转一位。为了检测和纠正这些翻转，发送方只使用部分字词，即码字，接收方则将接收到的每个字词替换为最接近的码字。长度为$n$的二进制码是包含至少两个字词的集合$C \subseteq \{0, 1\}^n$，其最小距离是不同两个码字之间的最小汉明距离。

::: proposition prop:ms-code-corrects (纠错码)
设$C$是二进制码，最小距离至少为$2e + 1$。如果发送码字$c$，且最多翻转$e$位，那么$c$是离收到的词最近的唯一码字。
:::

::: proof
设$r$是收到的词，所以$d_H(c, r) \le e$。对其余每个码字$c'$，由三角不等式得
$$ d_H(c', r) \ge d_H(c', c) - d_H(c, r) \ge (2e + 1) - e = e + 1 > d_H(c, r) . $$
:::

::: lean prop:ms-code-corrects
:::

该证明仅使用三角不等式，因此在每个度量空间中都成立。一个好的码需要较大的最小距离和较多的码字，下一定理表明这两个目标相互竞争。

::: theorem thm:ms-packing-bound (球填充界)
设$C$为长度为$n$的二进制码，其最小距离至少为$2e + 1$。则
$$ |C| \cdot \sum_{i=0}^{e} \binom{n}{i} \le 2^n . $$
:::

::: proof
对于每个码字$c$，令$S_c$为满足$d_H(c, u) \le e$的单词$u$构成的集合。与$c$距离为$i$的单词在$i$个位置上与它不同，而每一组$i$个位置恰好给出这样一个单词。因此，$S_c$有$\sum_{i=0}^{e} \binom{n}{i}$个单词。不同码字对应的集合$S_c$互不相交：若有单词$u$属于$S_c \cap S_{c'}$，就会得到$d_H(c, c') \le d_H(c, u) + d_H(u, c') \le 2e$。因此，这些集合合起来包含$\{0, 1\}^n$的$|C| \sum_{i \le e} \binom{n}{i}$个不同单词，而该集合共有$2^n$个单词。
:::

对于一个错误，$e = 1$，其界限为$|C|(n + 1) \le 2^n$，因此$|C| \le 16$适用于$n = 7$。达到该界限的码称为完美码：集合$S_c$则覆盖所有词，且每个接收到的词恰好距离某个码字为$e$。汉明发现了一个包含16个长度为7的词的完美码[@hamming1950]，并进行了@exr:ms-hamming-perfect次验证。

::: check chk:ms-hamming
1. 计算 $d_H(\mathtt{10110}, \mathtt{01100})$ 和 $d_E(\mathtt{10110}, \mathtt{01100})$。
2. 用@alg:ms-edit-distance表计算$d_E(\mathtt{abc}, \mathtt{ca})$。
3. 球填充界对长度为 5、能纠正一个错误的码给出什么结论？找出一个包含 2 个字词的这样的码。
:::

## A1 的汉明码 {#sec:ms-hamming-link link=A1}

A1 在二元域上把汉明码构造为零空间，见@alg:hamming，并证明它的最小距离是 3。所以球填充界取等号，$16 \cdot (1 + 7) = 2^7$。A1 中的校验子直接指出被翻转的比特，所以接收方不必把收到的词与全部 16 个码字逐一比较，就能找到最近的码字。
