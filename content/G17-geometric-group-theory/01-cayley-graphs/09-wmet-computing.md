---
title: 计算球
---

一台计算机若能判断两个词是否表示同一元素，就可以将元素列入列表。因此，我们为每个元素存储一个标准形式，即一组@sec:wmet-gallery的短整数列表。

::: algorithm alg:wmet-ball (半径为 n 的球)
输入：有限的生成元集$S$、元素的正规形、用于计算乘积$g s^{\pm 1}$的程序，以及$n$。输出：$B(n)$中每个元素的长度。

1. 给$1$求长度$0$。让列表$S_0$只包含$1$。
2. 对$k = 1, \dots, n$，建立一个空列表$S_k$。对$S_{k-1}$中的每个$g$，以及每个$s \in S$，计算$h = gs$和$h = gs^{-1}$。若$h$还没有长度，就给它赋长度$k$，并把它加入$S_k$。
:::

这是在凯莱图上的广度优先搜索。每个长度为$k$的元素都可写成$gs^{\pm 1}$，其中$g$是长度为$k - 1$的某个元素，所以由归纳法知$S_k$是半径为$k$的球面。乘积的个数至多为$2|S| \, b(n - 1)$。

```go file=examples/G17/cayley/cayley.go region=ball
// Ball returns the length of each element of length at most n. The elements
// are normal forms, so equal elements are equal values. The list gens holds
// the generators and their inverses.
func Ball[E comparable](one E, gens []E, mul func(g, s E) E, n int) map[E]int {
    length := map[E]int{one: 0}
    sphere := []E{one}
    for k := 1; k <= n; k++ {
        var next []E
        for _, g := range sphere {
            for _, s := range gens {
                h := mul(g, s)
                if _, seen := length[h]; !seen {
                    length[h] = k
                    next = append(next, h)
                }
            }
        }
        sphere = next
    }
    return length
}
```

对于海森堡群，其正规形为$(p, q, r)$。对于$BS(1, 2)$，其形式为$(k, d)$，程序会写出$d = m/2^j$，并使$j$尽可能小。对于灯工群，其形式是集合$A$，存储在单个词的比特中，以及位置$p$。表格显示了@sec:wmet-gallery生成元的$b(n)$。

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{Z}^2$ | 1 | 5 | 13 | 25 | 41 | 61 | 85 |
| $F_2$ | 1 | 5 | 17 | 53 | 161 | 485 | 1457 |
| $H(\mathbb{Z})$ | 1 | 5 | 17 | 53 | 135 | 299 | 593 |
| $L_2$ | 1 | 4 | 10 | 22 | 44 | 84 | 155 |
| $BS(1, 2)$ | 1 | 5 | 17 | 43 | 93 | 191 | 375 |

直到$n = 3$为止，$H(\mathbb{Z})$和$F_2$的球大小相同。因此，长度为$1$到$6$的任何约化词都是$1$在$H(\mathbb{Z})$中的。长度为$8$的词$yxyx^{-1}y^{-1}xy^{-1}x^{-1}$是$[y, [x, y]]$的约化形式，所以它是$1$。在$n = 4$处，球的大小不同。

$L_2$中点亮了$20$盏灯的元素离原点太远，无法用搜索找到，但@prop:wmet-lamplighter-length能立刻给出它的长度。文件`examples/G17/cayley/lamp.go`包含这个公式，它的测试把这个结果与对长度不超过$11$的所有元素进行搜索的结果作比较。

::: algorithm alg:wmet-lamplighter (灯夫群中的长度)
输入：有限的亮灯集合$A$，以及人的位置$p$。输出：$|(A, p)|$。

1. 计算 $l = \min(A \cup \{ 0, p \})$ 和 $r = \max(A \cup \{ 0, p \})$。
2. 返回 $|A| + (r - l) + \min(r - l - p, \ r - l + p)$。
:::

::: check chk:wmet-computing
1. @alg:wmet-ball为$F_2$和$n = 3$计算多少个乘积？
2. 为什么只用字代替正规形来存储还不够？
3. 用@alg:wmet-lamplighter代替$A = \{ -1, 0, 5 \}$和$p = -2$。
:::
