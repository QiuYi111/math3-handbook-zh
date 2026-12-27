---
title: 集合系统的计算
---

$[n]$的一个子集，若其元素个数$n \le 63$不超过一个机器字的位数，则位编号$x - 1$为1当且仅当$x$属于该集合。交、并、差运算均为单操作，共序即为数字顺序。本节代码位于包`setsystems`中。

## 下一个集合

怎样不做$2^n$个字的检验，就按共序列出所有$k$元集？一个集合之后，是那个在大元素上改变最少的集合。

::: algorithm alg:sset-colex (共序中的下一个集合)
*输入：*非空有限正整数集$A$。

1. 设$x$是$A$的最小元素，设$y \ge x$是使$x, x + 1, \dots, y$都在$A$中的最大数。
2. 把$x, \dots, y$从$A$中移除，并添加$y + 1$。
3. ）加上$y - x$个最小的正整数。

$A$中的集合在具有$\lvert A \rvert$个元素的集合中。
:::

*为什么这是对的。* 设$B$是输出。它与$A$大小相同，且$A < B$，因为它们最后在$y + 1 \in B$处不同。设$A < C < B$，其中集合$C$与它们大小相同。在$y + 1$以上，集合$A$和$B$相同，所以$C$在那里有相同的元素。如果$y + 1 \notin C$，那么$C$的其他位置必须从$[y]$中取。但$A$在那里已经有$y - x + 1$个$[y]$中的最大数，所以$C \le A$。如果$y + 1 \in C$，那么$C$在$[y]$中有$y - x$个元素。集合$B$取其中最小的那些，所以$B \le C$。两种情况都不可能。

在机器字上，这三步只需几次运算。把最低位`low`加到字上，进位会穿过块$x, \dots, y$，这就是第2步。改变的位`s ^ up`是$y - x + 2$位，从$x$到$y + 1$。右移两位再除以`low`，会在低位留下$y - x$个1，这就是第3步。

```go file=examples/D7/setsystems/setsystems.go region=next
low := s & -s               // the smallest member x
up := s + low               // the block x, ..., y goes away, and y+1 comes in
rest := (s ^ up) >> 2 / low // as many ones as the block has, less one, at the bottom
next := up | rest
```

::: example ex:sset-next (三步)
要找出$345$之后的集合，取它的块$3, 4, 5$，于是$x = 3$，$y = 5$。去掉这个块，加上6，再加上两个数$1, 2$。结果是$126$。下一个块是$1, 2$：得到$3$和一个小数，于是$136$。对$136$，块只有$1$，下一个集合是$236$。
:::

集合的位置是@eq:sset-place中的和。这个函数从0开始给位置编号，所以这个值就是排在它前面的集合个数。

```go file=examples/D7/setsystems/setsystems.go region=place
place := 0
for i, b := range s.Elems() {
    place += Binom(b-1, i+1)
}
```

## 影子、下移和链

影子将每个成员中的每个元素各移除一次。然后它对列表进行排序并去掉重复的集合。对于$m$个大小为$k$的集合，这需要$O(km)$步，以及对$km$个词进行一次排序。

```go file=examples/D7/setsystems/setsystems.go region=shadow
var out []Set
for _, s := range family {
    for t := s; t != 0; t &= t - 1 {
        out = append(out, s&^(t&-t))
    }
}
slices.Sort(out)
out = slices.Compact(out)
```

平移$S_{ij}$需要一个成员表`in`。单个成员`s`的规则是一条@def:sset-shift。

```go file=examples/D7/setsystems/setsystems.go region=shift
if t := s&^Of(j) | Of(i); s&Of(j) != 0 && s&Of(i) == 0 && !in[t] {
    s = t
}
```

::: pitfall pit:sset-shift-code (与旧族对照)
表格`in`保存平移前的族成员情况。你也可以在遍历成员时修改它。对一次平移而言，这没有影响，因为两个成员不会移到同一个集合。但对涉及多个对$(i, j)$的循环，每次平移后都必须重新制作表格。若使用旧表格，两个成员可能变得相同，族就会失去一个集合。
:::

@thm:sset-symmetric-chains的归纳是对元素的一个循环。对于$n = 12$，它生成4096个子集中的924条链。

## 所有相交族

对于较小的$n$，计算机可以找出由$k$元集合组成的每个极大相交族。这里的*极大*是指不能再添加其他$k$元集合。如果两个$k$元集合相交，就将它们连接。于是我们需要这个图的所有极大完全子图。函数`MaximalIntersecting`使用 Bron 和 Kerbosch 算法来完成这项任务。它扩展一个已选集合列表，同时保留仍可添加的集合和已经尝试过的集合。下表给出了对每个$n$和$k$，$[n]$中由$k$元集合组成的相交族的最大大小。

| $n$ | $k$ | 最大大小 | 具有此大小的族数 | 其中的星形族 |
|---|---|---|---|---|
| 4 | 2 | 3 | 8 | 4 |
| 5 | 2 | 4 | 5 | 5 |
| 6 | 2 | 5 | 6 | 6 |
| 6 | 3 | 10 | 1024 | 6 |
| 7 | 3 | 15 | 7 | 7 |

具有$n > 2k$的行与@thm:sset-ekr中等号成立的情况一致。对于$n = 7$和$k = 3$，程序还列出了没有公共元素的最大族。正如@thm:sset-hilton-milner所述，最大的有13个成员，共有175个。其中，140个具有形式$\mathcal{M}$，35个具有@ex:sset-hm-numbers的第二种形式。最小的最大族有7个成员。共有30个，每个都由费诺平面的直线构成。

::: check chk:sset-computing
1. 将@alg:sset-colex应用于集合$\{1, 2, 5, 6\}$。
2. 为什么程序列出前$m$个集合时不需要界限$n$，但一个64位的字却有上限？
3. 为什么对于$n = 7$和$k = 3$，存在形式为$\mathcal{M}$的$7 \cdot \binom{6}{3} = 140$个族？
:::
