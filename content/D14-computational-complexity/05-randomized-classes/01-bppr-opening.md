---
title: 检查乘积
---

一个程序把两个矩阵$A$和$B$相乘，这两个矩阵都有$n$行$n$列。它说乘积是$C$。你要怎样检验它说得对不对？可以再乘一遍。用通常的方法需要$n^3$次数的乘法，当$n = 1000$时这是$10^9$。

1979年，R. Freivalds 提出了一个用硬币的检验方法 [@freivalds1979]。抛掷$n$枚硬币，得到一个向量$r$，它的分量取$0$或$1$。先计算$Br$，再计算$A(Br)$，然后计算$Cr$。若$A(Br) = Cr$，就回答“是”；否则回答“否”。这个检验从不计算$AB$。

::: proposition prop:bppr-freivalds (Freivalds 检验) {lean="none: Mathlib has no model of the cost; the bound for the error is not in Mathlib"}
设$A$、$B$、$C$都是$n \times n$的整数矩阵，且$r \in \{0, 1\}^n$是均匀分布的。

1. 如果 $AB = C$，则 $A(Br) = Cr$ 对每个 $r$ 成立。
2. 如果 $AB \neq C$，那么 $\Pr[A(Br) \neq Cr] \geq \frac12$。
3. 这个检验最多做$3n^2$次数的乘法。
:::

::: proof
第1部分成立，因为$A(Br) = (AB)r$。对于第3部分，矩阵与向量相乘的三个乘积，每个需要$n^2$次乘法。

对于第2部分，设$D = AB - C$，并设$D_{ij} \neq 0$。矩阵$A(Br) - Cr = Dr$中第$i$个位置的分量是
$$ (Dr)_i = D_{ij} r_j + \sum_{l \neq j} D_{il} r_l . $$
最后抛硬币$r_j$。其他硬币都落下后，右边的和就固定了。$r_j$的两个取值使$(Dr)_i$得到两个不同的值，所以其中至多一个等于$0$。因此，$(Dr)_i \neq 0$的概率至少为$\frac12$。
:::

当$n = 1000$时，这是三百万次乘法，而不是$10^9$次。第2部分对每个错误的$C$都成立，对对手选好的错误也成立，因为硬币是在$C$确定之后才落下的。

::: example ex:bppr-freivalds (一个错误的元素)
设
$$ A = \begin{pmatrix} 1 & 2 & 0 \\ 0 & 1 & 3 \\ 2 & 0 & 1 \end{pmatrix}, \quad B = \begin{pmatrix} 1 & 0 & 2 \\ 3 & 1 & 0 \\ 0 & 4 & 1 \end{pmatrix}, \quad AB = \begin{pmatrix} 7 & 2 & 2 \\ 3 & 13 & 3 \\ 2 & 4 & 5 \end{pmatrix} . $$
设$C$是把矩阵$AB$中的那个$4$换成$5$得到的矩阵。那么$D = AB - C$中恰有一个元素不等于$0$，就是第$3$行第$2$列的$-1$。所以$Dr = (0, 0, -r_2)$。这个检验对满足$r_2 = 1$的四个向量（@fig:bppr-freivalds）都能正好找出错误。命题中的上界$\frac12$不能改小。
:::

::: figure fig:bppr-freivalds {fig=d14-bppr-freivalds width=0.95}
八个向量$r \in \{0, 1\}^3$是立方体的顶点。左图是$C$的矩阵@ex:bppr-freivalds：四个实心顶点能找出错误，四个空心顶点找不出来。右图是一个矩阵，错误在$1$的第$3$行、第$1$列和第$2$列：这里八个顶点中有六个能找出错误。
:::

第二幅图说明，错误变多不一定就更有用。当错误为$D_{31} = 1$和$D_{32} = 1$时，向量$r$能在$r_1 + r_2 \neq 0$时找出它们。八个向量中有六个满足这一点。

这是写成程序的检验。函数`Agree`是对一个向量进行检验，函数`Freivalds`重复运行这个检验。

```go file=examples/D14/random/random.go region=freivalds
// Agree says if A(Br) = Cr. If AB = C, then it is true for each vector r.
func Agree(a, b, c Matrix, r []int64) bool {
    left, right := a.Apply(b.Apply(r)), c.Apply(r)
    for i := range left {
        if left[i] != right[i] {
            return false
        }
    }
    return true
}

// Freivalds makes k tests with random vectors of zeros and ones.
func Freivalds(a, b, c Matrix, k int, rng *rand.Rand) bool {
    r := make([]int64, len(a))
    for range k {
        for j := range r {
            r[j] = rng.Int64N(2)
        }
        if !Agree(a, b, c, r) {
            return false
        }
    }
    return true
}
```

如果$C$是错的，那么$k$个独立向量全都漏掉这个错误的概率至多为$2^{-k}$。当$k = 30$时，这个概率小于$10^{-9}$。当$n = 1000$时，这$30$次检验共做$90$百万次乘法，仍然远少于$10^9$。

这个检验回答“否”时总是正确的，回答“是”时可能出错。其他检验在两边都可能出错。下一节会确定模型和这些类。

::: check chk:bppr-opening
1. 设$D = AB - C$的每个位置上的元素都是$1$，且$n = 3$。八个向量中有多少个找不出错误？
2. 如果$r$是预先固定的向量，而$C$是后来才选定的，为什么第2部分的证明会失效？
3. 设$r$的元素在$\{0, 1, \dots, 9\}$中服从均匀分布。第2部分得到怎样的上界？
:::
