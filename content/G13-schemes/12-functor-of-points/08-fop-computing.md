---
title: 机器计数
---

## 子空间

$\mathbb{F}_p^n$的子空间，恰好是一个没有零行的简化行阶梯形矩阵的行空间。这样得到格拉斯曼簇中所有点的一份不重复的列表。

::: algorithm alg:fop-grassmannian (格拉斯曼流形的点)
*输入：* 素数$p$，以及$0 \le r \le n$。*输出：* 对每个$W \in \operatorname{Gr}(r, n)(\mathbb{F}_p)$，输出一个$r \times n$矩阵，其行空间为$W$。

1. 遍历列的集合$j_1 < \dots < j_r$。这些列是主元列。
2. 在主元列中放入单位矩阵。若$j > j_i$且$j$不是主元列，则条目$(i, j)$是自由的。其余条目都是$0$。
3. 遍历所有自由项的取值。
:::

*为什么正确。* 第1至第3步得到的矩阵，都是秩为$r$的简化行阶梯形矩阵。每个$r$维子空间恰好对应其中一个。程序在`examples/G13/functors/`中像遍历一个数的各位数字一样遍历自由项。

```go file=examples/G13/functors/functors.go region=subspaces
// Subspaces yields one reduced echelon matrix for each subspace of dimension r of F_p^n.
func Subspaces(p, r, n int) iter.Seq[[][]int] {
    return func(yield func([][]int) bool) {
        for _, pivots := range subsets(r, n) {
            m := make([][]int, r)
            var free []*int
            for i, c := range pivots {
                m[i] = make([]int, n)
                m[i][c] = 1
                for j := c + 1; j < n; j++ {
                    if !slices.Contains(pivots, j) {
                        free = append(free, &m[i][j])
                    }
                }
            }
            for more := true; more; more = next(free, p) {
                if !yield(m) {
                    return
                }
            }
        }
    }
}

// next adds 1 to the number with the given digits in base p. It returns false when all digits are 0 again.
func next(digits []*int, p int) bool {
    for _, d := range digits {
        if *d = (*d + 1) % p; *d != 0 {
            return true
        }
    }
    return false
}
```

它在$\mathbb{F}_2^4$中找到$35$个平面，在$\mathbb{F}_3^4$中找到$130$个，在$\mathbb{F}_5^4$中找到$806$个。六组主元把$\operatorname{Gr}(2, 4)$分成若干块，各块依次有$p^4, p^3, p^2, p^2, p, 1$个点，所以总数为
$$ (p^2 + 1)(p^2 + p + 1) . $$ {#eq:fop-count-gr24}

在$\mathbb{Z}/p^e$上会怎样？这些概形是光滑的，相对维数为$d = r(n - r)$。在每个坐标图中，每个模$p$的点有$p^{(e - 1)d}$个提升。所以，$\operatorname{Gr}(2, 4)$在$\mathbb{Z}/4$中取值的点有$35 \cdot 2^4 = 560$个。

## 可逆矩阵

::: algorithm alg:fop-units (一般线性群的点)
*输入：* $n \ge 1$和$m \ge 2$。*输出：* $\operatorname{GL}_n(\mathbb{Z}/m)$的元素个数。

1. 遍历所有$m^{n^2}$矩阵，其元素为$0, \dots, m - 1$。
2. 计算行列式；若$\gcd(\det, m) = 1$，则计入该矩阵。
:::

*为什么正确。* 矩阵可逆，当且仅当它的行列式是单位元。这个计数可以和一个公式作比较。矩阵模$m$可逆，当且仅当它模每个整除$m$的素数$p$都可逆。在$\mathbb{F}_p$上，我们依次选取各列，得到$\prod_{i = 0}^{n - 1}(p^n - p^i)$个矩阵。然后中国剩余定理给出
$$ |\operatorname{GL}_n(\mathbb{Z}/m)| = m^{n^2}\prod_{p \mid m}\ \prod_{i = 1}^n\bigl(1 - p^{-i}\bigr) . $$ {#eq:fop-count-gl}
当$n = 2$、$m = 2, 3, 4$时，算法和公式都给出$6, 48, 96$。测试对所有$m \le 12$比较二者，还对$n = 3$和$m \le 4$作了比较。

::: check chk:fop-computing
1. 列出$r = 1$、$n = 3$、$p = 2$的全部七个简化矩阵。
2. $\operatorname{Gr}(1, 2)$在$\mathbb{Z}/9$上有多少个点？
3. 用@eq:fop-count-gl计算$|\operatorname{GL}_2(\mathbb{Z}/8)|$，并解释模$|\operatorname{GL}_2(\mathbb{Z}/4)|$的商。
:::
