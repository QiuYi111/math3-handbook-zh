---
title: Erdős–Szekeres 定理
---

取序列$4, 7, 2, 9, 5, 1, 8, 3, 10, 6$。它有一个长度为 4 的递增子序列$4, 7, 9, 10$：这些项在原序列中保持先后顺序，但可以跳过一些项。它还有一个长度为 3 的递减子序列$7, 5, 3$。本节的定理指出：任意长度为 10 的互异数列，都有一个长度为 4 的递增子序列或一个长度为 4 的递减子序列。一般来说，序列足够长时，秩序必然会出现。

如果$a_1 < a_2 < \dots < a_N$，序列$a_1, \dots, a_N$称为*递增*；如果$a_1 > a_2 > \dots > a_N$，则称为*递减*。子序列形如$a_{i_1}, a_{i_2}, \dots, a_{i_k}$，其中$i_1 < i_2 < \dots < i_k$；它的长度是$k$。

::: theorem thm:erdos-szekeres (Erdős–Szekeres 定理)
设$r, s \ge 1$为整数。任意一个由$rs + 1$个互异的实数构成的序列，要么包含一个长度为$r + 1$的递增子序列，要么包含一个长度为$s + 1$的递减子序列。
:::

::: lean thm:erdos-szekeres
:::

这是** Erdős-Szekeres 定理**。下面的简短证明出自 Seidenberg [@seidenberg1959]。它为每一项赋予一个标签，这些标签就是鸽子。

::: proof
设$a_1, \dots, a_N$为序列，具有$N = rs + 1$。对每个位置$i$，令$u_i$为以$a_i$结尾的最长递增子序列的长度，令$d_i$为以$a_i$结尾的最长递减子序列的长度。给位置$i$标注标签$(u_i, d_i)$。

没有两个位置具有相同的标签。考虑位置$i < j$。若$a_i < a_j$，则在以$a_i$结尾的最长递增子序列后添加$a_j$；这得到一个长度为$u_i + 1$的递增子序列，以$a_j$结尾，因此$u_j > u_i$。若$a_i > a_j$，用递减子序列的相同论证可得$d_j > d_i$。由于数字互不相同，两种情况必居其一，故标签不同。

现在假设不存在长度为$r + 1$的递增子序列，也不存在长度为$s + 1$的递减子序列。那么对所有$i$都有$1 \le u_i \le r$和$1 \le d_i \le s$，所以所有标签都落在由$rs$对组成的集合中。共有$rs + 1$个位置，它们的标签互不相同，这与@thm:pigeonhole矛盾。
:::

@fig:erdos-szekeres-labels展示了上面那个序列的标签，其中$r = s = 3$。这个证明比定理本身给出了更多内容：每个位置的标签$(u_i, d_i)$都可以根据它左边的标签计算出来，所以这个证明同时也是一个能找出子序列的算法。

::: figure fig:erdos-szekeres-labels {fig=d1-erdos-szekeres-labels width=0.85}
序列$4, 7, 2, 9, 5, 1, 8, 3, 10, 6$以点$(i, a_i)$表示，每个点带有标签$(u_i, d_i)$。十个标签各不相同。其中九个位于$\{1, 2, 3\}^2$内，因此第十个标签$(4, 1)$在第10项处必须位于外部。标记的递增子序列$4, 7, 9, 10$的长度为$u = 4$。
:::

$rs + 1$的界限是紧的。将$rs$个数写成$r$组，每组含$s$个数，使每组递减，并让每一组位于前一组之上。对于$r = 3$和$s = 2$，这会得到
$$ 2, 1, \ 4, 3, \ 6, 5 . $$
一个递增子序列最多从每个块中取一项，因此其长度最多为 $r$。一个递减子序列停留在一个块内，因此其长度最多为 $s$。函数 `Extremal` 在 `examples/D1/lis` 中构建这个序列，测试对其所有 $r, s \le 3$ 进行验证。

::: corollary cor:pig-monotone-sqrt (长度约为平方根的单调子列)
每一个由$N$个互异的实数构成的数列，都包含一个长度至少为$\lceil \sqrt{N} \rceil$的单调子数列。
:::

::: proof
设 $r = \lceil \sqrt{N} \rceil - 1$。则 $r < \sqrt{N}$，因此 $r^2 + 1 \le N$。将 @thm:erdos-szekeres 适用于前 $r^2 + 1$ 项，其中 $s = r$：存在一个长度为 $r + 1 = \lceil \sqrt{N} \rceil$ 的单调子列。
:::

::: lean cor:pig-monotone-sqrt
:::

## 耐心排序

**最长递增子序列** 是一个序列中长度最大的递增子序列。可能存在多个，但它们的长度都相同。塞登伯格标签法能在时间 $O(N^2)$ 内找到一个：每个 $u_i$ 需要检查其左边的所有位置。一种纸牌游戏的效率更高。

从左到右将各项依次放到一行的堆中。每一项放入最左边的那堆，该堆顶部至少等于该项的值；若没有这样的堆，则该项创建一个新的堆放在最右边。当项$x$被放到堆$j > 0$时，它同时记录当前堆$j - 1$的顶部作为其*后向链接*。

::: algorithm alg:patience-sorting (耐心排序)
输入：一个数列$a_1, \dots, a_N$。

1. 从没有堆开始。
2. 对于$i$从1到$N$：
3. 找出最左边堆$\quad$，其顶部高度至少为$a_i$，通过在顶部高度上进行二分查找$j$。
4. $\quad$如果没有这样的堆，就在最右边新建一个堆$j$
5. $\quad$把$a_i$放到堆$j$上；如果$j > 0$，把$a_i$链接到堆$j - 1$的顶部
6. 从最后一堆的顶部开始，沿着后向链接前进，并以逆序输出各项。
:::

::: lean alg:patience-sorting
:::

对于$3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5, 8, 9, 7$，游戏以六堆结束，从左到右的顶部为$1, 2, 3, 5, 7, 9$，后向链接提供$1, 2, 3, 5, 8, 9$。

::: proposition prop:patience-sorting (耐心排序是正确的)
@alg:patience-sorting输出一个递增子序列，并且它的长度（即堆的个数）就是最长递增子序列的长度。它运行所需的时间为$O(N \log N)$。
:::

::: proof
首先，每一步中堆顶从左到右都是递增的，因此可以使用二分查找。一开始这一点成立。如果$a_i$放到堆$j$上，堆$j - 1$的堆顶小于$a_i$，而堆$j$原来的堆顶至少等于$a_i$，所以顺序保持不变。右边新建的堆得到的是比所有堆顶都大的项。

设$L$为最终的堆数。每堆从底向上读取，构成一个不增的子序列，因为每堆新增的项至多等于原堆顶的值。因此，任何递增子序列在每堆中至多包含一项，其长度至多为$L$。

当$a_i$放到堆$j > 0$上时，它的后向链接指向堆$j - 1$中某项更早且小于$a_i$的项。从最后一堆的顶部开始，沿着链接前进。这些链接依次经过堆$L - 1, L - 2, \dots, 0$，每一步都指向一个更早且更小的项。因此，按逆序读出这些项，就得到一个长度为$L$的递增子序列。

$N$步中的每一步都是在至多$N$个堆顶中做二分查找，耗时$O(\log N)$。
:::

::: lean prop:patience-sorting
:::

该程序也用同样的方法处理各堆。切片`tops`保存各个堆顶的位置，`sort.Search`就是二分查找。

```go file=examples/D1/lis/lis.go region=patience
tops := []int{}             // tops[j] is the index of the top entry of pile j
back := make([]int, len(a)) // back[i] is the top of the pile to the left when a[i] was placed
for i, x := range a {
    j := sort.Search(len(tops), func(j int) bool { return a[tops[j]] >= x })
    if j == len(tops) {
        tops = append(tops, i) // x is larger than every top: a new pile
    } else {
        tops[j] = i // x goes on pile j
    }
    back[i] = -1
    if j > 0 {
        back[i] = tops[j-1]
    }
}
out := make([]int, len(tops))
if len(tops) == 0 {
    return out
}
i := tops[len(tops)-1] // the top of the last pile ends a longest subsequence
for k := len(tops) - 1; k >= 0; k-- {
    out[k] = a[i]
    i = back[i]
}
return out
```

堆给出了@thm:erdos-szekeres的第二个证明。取$rs + 1$个互不相同的数并分发它们。如果至少有$r + 1$堆，则存在一个长度为$r + 1$的递增子序列。否则，$rs + 1$个数分布在至多$r$堆中，由@thm:pigeonhole-general可知，某堆中至少有$\lceil (rs + 1)/r \rceil = s + 1$个数。从下往上读，该堆构成一个长度为$s + 1$的递减子序列，因为这些数互不相同。

## 随机排列

@cor:pig-monotone-sqrt保证存在一个长度为$\sqrt{N}$的单调子序列，而块的例子表明，对所有序列而言，无法给出更好的上界。典型的序列会怎样呢？乌拉姆于1961年提出这个问题，针对的是$1, \dots, N$的一个随机排列，其中所有$N!$种顺序的可能性均等。设$L_N$为该序列最长递增子序列的长度。

@fig:monotone-subsequence显示了60个数字的一个随机排列。其最长递增子序列的长度为15，几乎是定理所保证的8的两倍。这种情况很典型。1977年，Logan和Shepp@logan1977以及Vershik和Kerov@vershik1977证明了$L_N$的平均值约为$2\sqrt{N}$：当$N$增大时，平均值与$\sqrt{N}$之比趋于2。函数`MeanLongest`在`examples/D1/lis`中把随机排列分成若干堆；该函数测试在$N = 100$、$1000$和$10\,000$时，得到的比值在1.5到2之间，因为该比值从下方趋向2，且趋近得很慢。@exr:pig-random-lis证明了这一结论中较容易的一半，即从两侧各给出形如$c\sqrt{N}$的界。

::: figure fig:monotone-subsequence {fig=d1-monotone-subsequence width=0.75}
$1, \dots, 60$的一个随机排列，画成点$(i, \pi(i))$。一条长度为15的最长递增子序列用实线连接，一条长度为13的最长递减子序列用虚线连接。@cor:pig-monotone-sqrt只保证8，而$2\sqrt{60} \approx 15.5$。
:::

::: check chk:pig-monotone
1. 计算序列 $3, 1, 4, 5, 9, 2, 6$的标签 $(u_i, d_i)$，并从中找出最长递增子序列。
2. 将相同的序列分成堆。最后的堆是什么？
3. 写出一个包含9个不同数字且没有长度为4的单调子序列的数列。
:::
