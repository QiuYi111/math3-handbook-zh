---
title: 计算
---

## 球的边界

设$S$是一个有限的生成元列表，它包含每个元素的逆元。球$B_n$是至多$n$个$S$中元素相乘得到的所有乘积组成的集合。若$x$的长度为$n$，即$x \in B_n \setminus B_{n-1}$，则$sx$的长度至多为$n + 1$。所以乘以$s$只会把长度为$n$的元素带到$B_n$之外。

::: algorithm alg:flr-ball-growth (球的大小与边界)
*输入：* 群$\Gamma$、列表$S$以及半径$R$。*输出：* 对每个$n \le R$，给出数$\lvert B_n \rvert$；并对每个$s \in S$，给出$\lvert sB_n \setminus B_n \rvert$。

1. 把单位元的长度设为$0$。对$n = 0, \dots, R$执行第2步和第3步。
2. 已赋长度的所有元素的个数是$\lvert B_n \rvert$。
3. 对每个长度为$n$的$x$和每个$s \in S$，计算$y = sx$。若$y$还没有长度，把它赋予长度$n + 1$。若$y$现在的长度是$n + 1$，则把$s$的计数加一。
:::

```go file=examples/N16/groups/groups.go region=growth
// BallGrowth returns the number size[n] of the elements of the ball of
// radius n, for n from 0 to max, and the number out[n][i] of the x in this
// ball for which gens[i] times x is outside. The list gens must contain the
// inverse of each of its elements.
func BallGrowth[G comparable](one G, mul func(a, b G) G, gens []G, max int) (size []int, out [][]int) {
    length := map[G]int{one: 0}
    sphere := []G{one}
    for n := 0; n <= max; n++ {
        size = append(size, len(length))
        count := make([]int, len(gens))
        var next []G
        for _, x := range sphere {
            for i, g := range gens {
                y := mul(g, x)
                d, seen := length[y]
                if !seen {
                    length[y] = n + 1
                    next = append(next, y)
                }
                if !seen || d == n+1 {
                    count[i]++
                }
            }
        }
        out = append(out, count)
        sphere = next
    }
    return size, out
}
```

变化的份额是$2\lvert sB_n \setminus B_n \rvert / \lvert B_n \rvert$，因为$sB_n$和$B_n$大小相同。@fig:flr-shares给出了四个群的例子。在$\mathbb{Z}^2$中，由两个单位向量及其逆向量生成的球有$2n^2 + 2n + 1$个点。对于灯夫群，取$t$、$t^{-1}$和$a$。三种选取给出同一个数：

| 半径 $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 点 | $1$ | $4$ | $10$ | $22$ | $44$ | $84$ | $155$ |
| 份额 | $2$ | $1$ | $\frac45$ | $\frac8{11}$ | $\frac7{11}$ | $\frac{13}{21}$ | $\frac{18}{31}$ |

::: figure fig:flr-shares {fig=n16-flr-shares width=0.8}
四个群的“一步所改变的球的份额”随半径的变化。对$\mathbb{Z}$和$\mathbb{Z}^2$，它趋于$0$。对自由群，它趋于$1$。灯夫群的球不是 Følner 序列，尽管该群是顺从群。
:::

对于灯夫群和半径$12$，份额为$0.5073$。没有任何有限表格能告诉我们一个无限群是顺从的。这里，@eq:flr-lamp-folner中的集合说明了这一点。

## 莱德拉皮耶（Ledrappier）系统的一个点

::: algorithm alg:flr-ledrappier (一个点的方阵)
*输入：* 底行的$n$个比特，以及右列其余部分的$n - 1$个比特。*输出：* 唯一一个$n \times n$方阵，它包含这些比特，且每个小三角形的和为偶数。

1. 对$j = 1, \dots, n - 1$，计算第$j$行：当$i < n - 1$时，把$x_{i,j} = x_{i,j-1} + x_{i+1,j-1}$模$2$取值；其余位置取输入中的$x_{n-1,j}$。
:::

```go file=examples/N16/groups/groups.go region=ledrappier
// Ledrappier returns the only square x[j][i] with 0 <= i, j < n of a point
// of Ledrappier's system that has the row bottom for j = 0 and the entries
// right[j-1] at the end of the rows j = 1, ..., n-1.
func Ledrappier(bottom, right []int) [][]int {
    n := len(bottom)
    x := [][]int{bottom}
    for j := 1; j < n; j++ {
        row := make([]int, n)
        for i := 0; i < n-1; i++ {
            row[i] = x[j-1][i] ^ x[j-1][i+1]
        }
        row[n-1] = right[j-1]
        x = append(x, row)
    }
    return x
}
```

若输入比特相互独立且公平，则方阵服从$\mu$所给出的分布。$x$在位置$(i, 0)$和$(n - 1, j)$处的比特相互独立且公平（@exr:flr-ledrappier-patterns）。这样我们得到了@fig:flr-ledrappier。一个测试检查边长为$65$的方阵中边长为$1, 2, 4, \dots, 64$的三角形。

::: check chk:flr-computing
1. 用手工对灯夫群和$n \le 1$执行第一个算法，并核对表中$1$、$4$和$10$的数值。
2. 为何第一个算法需要列表中每个生成元的逆？
:::
