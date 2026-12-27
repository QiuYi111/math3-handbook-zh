---
title: 计算因数
---

对于$SL(n, \mathbb{R})$，我们找出两个坐标上的旋转因子。这种旋转保持列的长度，因此不会增大舍入误差。

::: algorithm alg:ncss-factor (三个因式分解)
**输入：** $g \in SL(n, \mathbb{R})$。**输出：** $g = kan$、$g = k_1Dk_2$，其中$D$在$\overline{A^+}$中；以及$g = kp$，其中$p$为正。

1. 设$r = g$且$q = 1$。对于每个$j = 1, \dots, n - 1$和每个$i = j + 1, \dots, n$，将$r$和$q$左乘坐标$j$和$i$的旋转，使$r_{ij} = 0$和$r_{jj} \ge 0$。最后$k = q^T$，$a$是$r$的对角线，且$n = a^{-1}r$。
2. 设$h = g$且$v = 1$。当$h$有两列不正交时，将这些两坐标的旋转右乘到$h$和$v$上，使这两列正交。
3. 对$h$的列以及$v$的列按同样方式排序，使$h$的列长递减。这些长度就是$D$的对角线。令$k_1$为$h$，其各列长度为$1$，并令$k_2 = v^T$。若$\det k_2 = -1$，则改变$k_1$第一列和$k_2$第一行的符号。
4. 设$k = k_1k_2$，$p = k_2^TDk_2$。
:::

第一步是正确的，因为$qg = r$在每一步都成立，而且原来为零的元素保持为零。最后一项$r_{nn}$为正，因为$\det g = 1$。在第二步中，每一步都有$h = gv$。一次旋转会使不同列之间内积平方和减小，减小量等于被消去乘积的平方。在较小的容差下，测试中几轮就够了。

```go file=examples/G12/decompositions/factor.go region=iwasawa
func Iwasawa(g Matrix) (k Matrix, a []float64, n Matrix) {
    n, q := Mul(g, Identity(len(g))), Identity(len(g)) // always qg = n
    for j := range n {
        for i := j + 1; i < len(n); i++ {
            if s := math.Hypot(n[j][j], n[i][j]); s > 0 {
                cos, sin := n[j][j]/s, n[i][j]/s
                rotate(n[j], n[i], cos, sin)
                rotate(q[j], q[i], cos, sin)
                n[i][j] = 0
            }
        }
        a = append(a, n[j][j])
        for l := range n[j] {
            n[j][l] /= a[j]
        }
    }
    return Transpose(q), a, n
}
```

同一文件中的函数`KAK`执行第2步和第3步。测试重复了@ex:ncss-three中的数值。它们还将$SL(4, \mathbb{R})$上的$1000$个随机矩阵分解，再将各因子相乘。所有元素一致到$10^{-10}$。

@thm:ncss-bruhat的排列是另一种输出。当元素从$0$变为$10^{-16}$时，排列就会跳变，因此不允许舍入。

::: algorithm alg:ncss-bruhat (矩阵的排列)
**输入：** 行列式为$1$的有理矩阵$g$。**输出：** 满足$g \in BwB$的排列$w$。

1. 通过精确消元，计算$g$左下角的秩$r_{ij}$。
2. 对每一列$j$，令$w(j)$为满足@eq:ncss-corners的行$i$。
:::

这就是文件`bruhat.go`中的函数`Permutation`。测试检查：将上三角矩阵从两侧乘到$g$上时，$w$不变。

*限制根。* 对$H \in \mathfrak{a}$，$\operatorname{ad} H$在正交基下的矩阵是对称的。其特征值是数值$\alpha(H)$，重数为$m_\alpha$，再加上$0$。如果所有$\alpha(H)$互不相同，一个$H$就够了。对$\mathfrak{su}(3, 2)$和$t = (1, 4)$，程序求出正特征值$1, 4, 3, 5$，重数为$2$，以及$2, 8$，重数为$1$。这些是$t_1$、$t_2$、$t_2 - t_1$、$t_1 + t_2$、$2t_1$和$2t_2$。

::: check chk:ncss-computing
1. $\operatorname{ad} H$在$\mathfrak{su}(3, 2)$中对$t = (1, 2)$有哪些特征值？为什么这个$H$不显示根？
2. 当$\varepsilon \to 0$时，矩阵$\begin{pmatrix} 1 & 0 \\ \varepsilon & 1 \end{pmatrix}$收敛到$1$。$w$会怎样？因子$k, a, n$会怎样？
:::
