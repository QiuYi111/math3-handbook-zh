---
title: 由置换特征标得到特征标表
---

@sec:symr-characters 中的定理给不可约特征标命名，但还没有算出它们。本节说明 $\xi^\lambda$ 就是 $\chi^\lambda$ 加上在支配序中更高的那些划分的特征标。然后用格拉姆-施密特过程求出特征标表。

::: proposition prop:symr-triangular (置换特征标构成三角阵) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
设 $\lambda$ 是 $n$ 的一个划分。则
$$ \xi^\lambda = \chi^\lambda + \sum_{\mu \triangleright \lambda} m_{\lambda\mu}\chi^\mu $$
其中 $m_{\lambda\mu} \ge 0$ 都是整数。
:::

::: proof
设 $\chi^\mu$ 是 $\xi^\lambda$ 的一个组成因子。它也是 $\varepsilon\xi^{\mu'}$ 的一个组成因子，所以 $\langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle \ge 1$，由 @thm:symr-unique-common 得 $\mu \trianglerighteq \lambda$。由同一定理，组成因子 $\chi^\lambda$ 出现一次。
:::

对于 $S_4$，由重数得到 $\xi^{(3, 1)} = \chi^{(4)} + \chi^{(3, 1)}$、$\xi^{(2, 2)} = \chi^{(4)} + \chi^{(3, 1)} + \chi^{(2, 2)}$ 和 $\xi^{(2, 1, 1)} = \chi^{(4)} + 2\chi^{(3, 1)} + \chi^{(2, 2)} + \chi^{(2, 1, 1)}$。第 9 章通过填充图来计算 $m_{\lambda\mu}$。

## 置换特征标的内积

内积 $\langle \xi^\lambda, \xi^\mu \rangle$ 可由 @lem:symr-double-cosets 推出。

::: proposition prop:symr-gram (置换特征标的内积) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
设$\lambda$和$\mu$是$n$的划分。则$\langle \xi^\lambda, \xi^\mu \rangle$是行和为$\lambda_1, \lambda_2, \dots$、列和为$\mu_1, \mu_2, \dots$的非负整数矩阵的个数。
:::

::: proof
由 @cor:mck-intertwining 取 $H = S_\lambda$、$K = S_\mu$ 和 $\psi = \varphi = 1$，内积是 $\sum_s \langle 1, 1 \rangle_{K_s}$，求和遍历 $K \backslash S_n / H$。每一项都是 $1$，所以它等于双陪集的个数。由 @lem:symr-double-cosets 可知，这就是矩阵的个数。
:::

例如，$\langle \xi^{(3, 2)}, \xi^{(3, 2)} \rangle = 3$ 可由行和为 $(3, 0), (0, 2)$、行和为 $(2, 1), (1, 1)$ 以及行和为 $(1, 2), (2, 0)$ 的矩阵得到。@fig:symr-gram 列出了 $n = 5$ 的全部内积。最后一行是 $\langle \xi^{(1^5)}, \xi^\mu \rangle = \xi^\mu(1)$，因为 $\xi^{(1^5)}$ 是正则特征标。

::: figure fig:symr-gram {fig=a8-symr-gram width=0.95}
$5$ 的七个划分的内积矩阵 $\langle \xi^\lambda, \xi^\mu \rangle$，按 $(5), (4, 1), \dots, (1^5)$ 的顺序排列。每个元素计算行和为 $\lambda$、列和为 $\mu$ 的非负整数矩阵的个数。这个矩阵是对称的，元素从左上角的 $1$ 递增到右下角的 $120$。
:::

## 格拉姆-施密特过程

按字典序递减排列 $n$ 的划分。由 @sec:symr-dominance，若 $\mu \triangleright \lambda$，则 $\mu$ 排在 $\lambda$ 之前。由 @prop:symr-triangular，$\xi^\lambda - \chi^\lambda$ 是排在 $\lambda$ 之前的那些 $\chi^\mu$ 的线性组合，并且 $\chi^\lambda$ 与它们都正交。所以
$$ \chi^\lambda = \xi^\lambda - \sum_{\mu \text{ before } \lambda}\langle \xi^\lambda, \chi^\mu \rangle\chi^\mu . $$ {#eq:symr-gram-schmidt}
这就是对 $\xi^\lambda$ 按此顺序做格拉姆-施密特过程，只是每一步都不除以范数。由 @thm:symr-irreducibles 可知，每个新向量的范数都是 $1$。

::: algorithm alg:symr-gram-schmidt (用格拉姆-施密特过程求 $S_n$ 的特征标)
输入：整数 $n \ge 1$。输出：$S_n$ 的各共轭类上的特征标 $\chi^\lambda$。

1. 用 @alg:symr-classes 列出 $n$ 的共轭类和划分。
2. 对每个划分 $\lambda$，按字典序递减的顺序，用 @alg:symr-young-character 在共轭类上计算 $\xi^\lambda$。
3. 对每个目前已求出的 $\chi^\mu$，按 @sec:symr-opening 的内积减去 $\langle \xi^\lambda, \chi^\mu \rangle\chi^\mu$。所得结果就是 $\chi^\lambda$。
:::

```go file=examples/A8/symmetric/symmetric.go region=gram-schmidt
var chi [][]*big.Rat
for _, lam := range parts {
    v := YoungChar(cl, lam)
    for _, w := range chi {
        a := Inner(cl, v, w)
        for c := range v {
            v[c].Sub(v[c], new(big.Rat).Mul(a, w[c]))
        }
    }
    chi = append(chi, v)
}
```

程序包使用精确分数运算。它的测试检验：当 $n \le 7$ 时，结果是标准正交的，取整数值，满足 $\chi^{\lambda'} = \varepsilon\chi^\lambda$，并且各次数 (degree) 的平方和等于 $n!$。

## S_5 的表格

取 $1$、$(1\ 2)$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$、$(1\ 2\ 3)(4\ 5)$、$(1\ 2\ 3\ 4)$ 和 $(1\ 2\ 3\ 4\ 5)$ 所在的共轭类，大小分别为 $1, 10, 15, 20, 20, 30, 24$。计算把循环放入各行的方式数，得到
$$ \xi^{(4, 1)} = 5, 3, 1, 2, 0, 1, 0, \qquad \xi^{(3, 2)} = 10, 4, 2, 1, 1, 0, 0, \qquad \xi^{(3, 1, 1)} = 20, 6, 0, 2, 0, 0, 0 . $$
首先 $\chi^{(5)} = \xi^{(5)} = 1$。接着 $\langle \xi^{(4, 1)}, 1 \rangle = 1$，所以 $\chi^{(4, 1)} = 4, 2, 0, 1, -1, 0, -1$。然后 $\xi^{(3, 2)}$ 与 $\chi^{(5)}$ 和 $\chi^{(4, 1)}$ 的内积分别是 $1$ 和 $1$，所以
$$ \chi^{(3, 2)} = \xi^{(3, 2)} - \xi^{(4, 1)} = 5, 1, 1, -1, 1, -1, 0 . $$
特征标 $\xi^{(3, 1, 1)}$ 与目前得到的三个特征标的内积分别是 $1$、$2$ 和 $1$，所以
$$ \chi^{(3, 1, 1)} = 6, 0, -2, 0, 0, 0, 1 . $$
由 @prop:symr-conjugate 可知，其余三行是 $\varepsilon\chi^{(3, 2)}$、$\varepsilon\chi^{(4, 1)}$ 和 $\varepsilon$。@fig:symr-s5-table 给出了整张表。各次数为 $1, 4, 5, 6, 5, 4, 1$，并且 $1 + 16 + 25 + 36 + 25 + 16 + 1 = 120$。

::: figure fig:symr-s5-table {fig=a8-symr-s5-table width=0.95}
$S_5$ 的特征标表。每一行对应一个划分，每一列对应一个共轭类，$1$ 所在的类排在最前面。正数项用一种颜色着色，负数项用另一种颜色着色，数值越大颜色越深。$\lambda$ 与 $\lambda'$ 对应的两行在三个奇共轭类上符号相反，而 $(3, 1, 1)$ 对应的行在这些位置为 $0$。
:::

行 $\chi^{(3, 1, 1)}$ 限制到 $A_5$ 上后，是两个次数为 $3$ 的特征标之和（@cor:mck-index-two）；而根据 @prop:chor-sym-alt，$\chi^{(3, 1, 1)}$ 是 $\chi^{(4, 1)}$ 的外平方。

::: corollary cor:symr-rational ($S_n$ 的特征标都取整数值) {lean="none: the proof needs the action of a Galois group on the values of characters, which is long and left to a later pass"}
$S_n$ 的每个特征标都取整数值。
:::

::: proof
由@prop:symr-triangular可知，按递减的字典序排列划分，则多重性矩阵$\langle \xi^\lambda, \chi^\mu \rangle$是以整数为元素、对角线上为$1$的下三角矩阵。它的逆矩阵仍具有这种形式。因此，每个$\chi^\lambda$都是$\xi^\mu$的整系数线性组合。$\xi^\mu$是固定的 tabloid 的数量，所以取整数值，$\chi^\lambda$也是如此。每个特征都是不可约特征的和。
:::

::: check chk:symr-tables
1. 找出所有行和为$(2, 2)$、列和为$(2, 1, 1)$的非负整数矩阵，并与$\langle \xi^{(2, 2)}, \xi^{(2, 1, 1)} \rangle$比较。
2. 由上列数值计算 $\langle \xi^{(3, 1, 1)}, \chi^{(4, 1)} \rangle$。
3. 不经过 Gram-Schmidt 正交化过程，在$(1\ 2)$处求$\chi^{(2, 2, 1)}$。
:::
