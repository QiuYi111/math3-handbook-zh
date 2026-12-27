---
title: Murnaghan-Nakayama 规则
---

钩长公式给出$\chi^\lambda(1)$。在其他类上，$\chi^\lambda$的值来自一条规则：每次去掉一个循环，并从图中去掉一条方格带。

## 边界带

设$\nu \subseteq \lambda$，其中$\nu$的图包含在$\lambda$的图中。斜图$\lambda/\nu$是$\lambda$中不属于$\nu$的方格组成的集合。两个方格共边时称为相邻。

::: definition def:ytab-border-strip (边界带)
若斜图$\gamma = \lambda/\nu$具有以下性质，就称它是$\lambda$的**边界带**：它非空；任意两个方格都可由$\gamma$中相邻方格组成的链连接；它不含$2 \times 2$的方格块。其大小$|\gamma|$是方格数，其高度$\operatorname{ht}(\gamma)$是行数减$1$。
:::

::: lean def:ytab-border-strip
:::

边界带也叫钩边。它沿着$\lambda$的右下边缘延伸，去掉后剩下图$\nu$。@fig:ytab-border-strips画出$(4, 3, 2, 1)$的大小为$3$的三条边界带。

::: figure fig:ytab-border-strips {fig=a8-ytab-border-strips width=0.95}
$(4, 3, 2, 1)$的大小为$3$的三条边界带（涂色）。去掉它们后，分别剩下$(2, 2, 2, 1)$、$(4, 1, 1, 1)$和$(4, 3)$。每条带覆盖两行，所以高度都是$1$。
:::

大小为$1$的边界带就是角格，高度为$0$。图$\lambda$本身是边界带，当且仅当它不含$2 \times 2$的方格块，即$\lambda = (n - k, 1^k)$是一个钩。此时它的高度为$k$。

## 规则

::: theorem thm:ytab-murnaghan-nakayama (Murnaghan-Nakayama 法则) {lean="none: Mathlib does not have the Murnaghan-Nakayama rule, and its proof is long and left to a later pass"}
设$\lambda$是$n$的一个划分，设$\sigma \in S_n$的循环长度依次为$\rho_1, \dots, \rho_l$，顺序任意。设$\sigma'$是$n - \rho_1$个数的一个排列，其循环长度为$\rho_2, \dots, \rho_l$。则
$$ \chi^\lambda(\sigma) = \sum_\gamma (-1)^{\operatorname{ht}(\gamma)}\,\chi^{\lambda \setminus \gamma}(\sigma') , $$ {#eq:ytab-murnaghan-nakayama}
其中$\gamma$遍历$\lambda$中大小为$\rho_1$的边界带，$\lambda \setminus \gamma$是去掉它后剩下的图，且$\chi^\emptyset = 1$。
:::

我们叙述这条法则而不加证明。@exr:ytab-mn-proof根据 Frobenius 公式给出一个证明，@exr:ytab-n-cycle-mn则利用本法则证明只有一个循环的情形。这就是 **Murnaghan-Nakayama 法则**。当$\rho_1 = 1$时，带就是角格，本法则就是@thm:ytab-branching在$\sigma \in S_{n - 1}$处的分支法则。

反复使用本法则，得到关于一列列条带的和，@fig:ytab-mn把它画成一棵树。从根到空图的每条路径贡献其符号的乘积。取$\lambda = (3, 3)$和循环类型$(2, 2, 2)$。$(3, 3)$中大小为$2$的两条边界带分别去掉后剩下$(3, 1)$，高度为$0$，以及$(2, 2)$，高度为$1$。于是$\chi^{(3, 1)}$在$(2, 2)$处的值为$-1$，$\chi^{(2, 2)}$在$(2, 2)$处的值为$1 + 1 = 2$。所以
$$ \chi^{(3, 3)}\big((1\ 2)(3\ 4)(5\ 6)\big) = -1 - 2 = -3 , $$
表中$S_6$所对应的@alg:symr-gram-schmidt在@exr:symr-s6-table中计算出的值。

::: figure fig:ytab-mn {fig=a8-ytab-mn width=0.95}
兰兰关于循环类型$(2, 2, 2)$的Murnaghan-Nakayama法则树形图$\chi^{(3, 3)}$。每条边移除一个边界条带，其大小为$2$，并携带符号$(-1)^{\operatorname{ht}}$。通往空图的三条路径分别给出$-1$、$-1$和$-1$，因此值为$-3$。
:::

## 一个 n-循环上的值

::: proposition prop:ytab-n-cycle (在$n$-循环上的特征值) {lean="none: the proof rests on the Murnaghan-Nakayama rule, which is left to a later pass"}
设$c \in S_n$是一个$n$-循环。若对某个$k$有$\lambda = (n - k, 1^k)$，则$\chi^\lambda(c) = (-1)^k$；否则$\chi^\lambda(c) = 0$。
:::

::: proof
形状为$\mu$的表格只有在每一行都是$c$的循环的并集时才被$c$固定，所以当$\mu = (n)$时$\xi^\mu(c) = 1$，否则$0$。由@thm:ytab-young-rule，
$$ \sum_\lambda K_{\lambda\mu}\,\chi^\lambda(c) = \xi^\mu(c) \qquad (\mu \vdash n) . $$
Kostka 矩阵是单位上三角矩阵，因此可逆，这些方程决定了$\chi^\lambda(c)$。所以只需验证所声称的值满足这些方程。设$\mu$有$l$个部分。在$(n - k, 1^k)$中内容为$\mu$、由$K$计数的填充里，$1$填满第一行的开头。它们下方第一列是$k$个互不相同的$\{2, \dots, l\}$中的元素，按递增顺序排列；其余数字按递增顺序填入第一行。每选一次这$k$个数，就得到一种填充，所以$K_{(n - k, 1^k)\mu} = \binom{l - 1}{k}$。于是
$$ \sum_k (-1)^k\binom{l - 1}{k} = (1 - 1)^{l - 1} , $$
当$l = 1$时，即$\mu = (n)$时，它为$1$；否则为$0$。
:::

例如，$\chi^{(3, 2)}$在一个$5$-循环处为零。法则也给出同样结果，因为$(3, 2)$含有一个$2 \times 2$的方格块，所以没有大小为$5$的边界带。

## 计算特征标表

在程序中，把有$k$个部分的划分存为$k$个数$\lambda_i + k - i$组成的集合。这些数互不相同，由它们可以恢复出图。去掉一条大小为$r$的边界带，就是把其中一个数减去$r$，得到不在集合中且至少为$0$的位置。其高度是集合中严格位于新旧位置之间的元素个数。@exr:ytab-mn-proof要求证明这些事实。

::: algorithm alg:ytab-mn (用 Murnaghan-Nakayama 法则计算特征标)
输入：一个划分$\lambda$和一个同大小的循环类型$\rho$。输出：$\chi^\lambda$在类$\rho$处的值。

1. 若$\rho$为空，则当$\lambda$为空时返回$1$，否则返回$0$。若内存中已有$\lambda$和$\rho$的值，就返回它。
2. 对于集合$\lambda$中的每个数$b$，若$b - \rho_1 \ge 0$不在该集合中，则将$b$替换为$b - \rho_1$，计算高度，并在$(\rho_2, \dots)$处加上新图的有符号值。
3. 把和存入内存并返回。
:::

```go file=examples/A8/young/young.go region=mn
r := rho[0]
var chi int64
for i, b := range beta {
    if b-r < 0 || used[b-r] {
        continue
    }
    height := 0
    for _, c := range beta {
        if b-r < c && c < b {
            height++
        }
    }
    nb := append([]int(nil), beta...)
    nb[i] = b - r
    sort.Sort(sort.Reverse(sort.IntSlice(nb)))
    var nu Partition
    for j, c := range nb {
        if p := c - (k - 1 - j); p > 0 {
            nu = append(nu, p)
        }
    }
    term := Char(nu, rho[1:])
    if height%2 == 1 {
        term = -term
    }
    chi += term
}
```

内存保存较小图的值，树的许多分支共用这些值。测试检查本法则是否对所有$n \le 7$给出@alg:symr-gram-schmidt的表，其中包括@exr:symr-s6-table的$S_6$表。它还检查@prop:ytab-n-cycle在$n \le 9$时是否成立。

::: check chk:ytab-mn
1. 求$(3, 2)$中大小为$2$的边界带及其高度。
2. 按法则计算$\chi^{(3, 2)}$在循环类型$(2, 2, 1)$处的值。
3. 用@prop:ytab-n-cycle求$\chi^{(2, 1, 1)}$和$\chi^{(2, 2)}$在一个$4$-循环处的值。
:::
