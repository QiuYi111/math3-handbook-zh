---
title: 有限域上的子空间
---

$\binom{4}{2}_q$在$q = 2$处的值为 35，即$\mathbb{F}_2^4$中过原点的平面数。本节证明一个一般事实：在$q = p$处，高斯二项式系数计数的是域$\mathbb{F}_p$上的子空间。我们给出两个证明。第一个证明对基进行两次计数。第二个证明按约化阶梯形（简化行阶梯形）对子空间分类，这些矩阵的自由元素就是@sec:qan-partitions-in-box的格子。

## 含 p 个元素的域

设$p$为质数。模$p$的整数，记作$0, 1, \dots, p - 1$，其加法与乘法都按模$p$进行，构成@def:field意义下的一个域$\mathbb{F}_p$。唯一用到质数性质的是求逆这一条：每个满足$1 \le a \le p - 1$的$a$都有$\gcd(a, p) = 1$，因此由@prop:inverse-mod-n可知，它在模$p$下可逆。A1 研究了$\mathbb{F}_2$，并说明了消元、秩和基的结论在任意域上都成立，且证明方法相同。

$\mathbb{F}_p$中$n$元列向量构成的空间$\mathbb{F}_p^n$有$p^n$个向量。维数为$k$的子空间$U$有一组基$\mathbf{u}_1, \dots, \mathbf{u}_k$，并且$U$中每个向量都是$c_1 \mathbf{u}_1 + \dots + c_k \mathbf{u}_k$，且系数的取法唯一（@prop:unique-combination）。每个系数都有$p$种取法，所以
$$ |U| = p^{\dim U} . $$ {#eq:qan-subspace-size}
一维子空间是直线$\{c \mathbf{v} : c \in \mathbb{F}_p\}$，其中$\mathbf{v} \ne \mathbf{0}$。每条直线含有$p - 1$个非零向量，每个非零向量恰在一条直线上，所以$\mathbb{F}_p^n$有$(p^n - 1)/(p - 1) = [n]_p$条直线。

## 有序基

::: theorem thm:qan-gl-order (有序基)
设$0 \le k \le n$。序列$(\mathbf{v}_1, \dots, \mathbf{v}_k)$是$\mathbb{F}_p^n$中线性无关向量的序列，其个数为
$$ (p^n - 1)(p^n - p) \cdots (p^n - p^{k-1}) . $$ {#eq:qan-independent}
对于$k = n$而言，这些都是$\mathbb{F}_p^n$的有序基，其数量等于$\mathbb{F}_p$上可逆$n \times n$矩阵的个数：
$$ |\mathrm{GL}_n(\mathbb{F}_p)| = \prod_{i=0}^{n-1} (p^n - p^i) = p^{\binom{n}{2}} (p - 1)^n \, [n]_p! . $$ {#eq:qan-gl-order}
:::

::: proof
逐个选取向量。向量$\mathbf{v}_1$可以是任意非零向量，有$p^n - 1$种取法。设$\mathbf{v}_1, \dots, \mathbf{v}_i$线性无关。它们的张成空间维数为$i$，由@eq:qan-subspace-size可知它含$p^i$个向量。加上$\mathbf{v}_{i+1}$后，序列仍线性无关，当且仅当$\mathbf{v}_{i+1}$不在张成空间内：若在外，就用@prop:add-vector；若在内，它就是其余向量的线性组合。所以无论前面怎么选，$\mathbf{v}_{i+1}$都有$p^n - p^i$种取法。把$i = 0, \dots, k - 1$各步的取法数相乘。

方阵可逆当且仅当它的列向量构成一组基，所以可逆矩阵与有序基逐列对应。对于@eq:qan-gl-order的最后一种形式，写出$p^n - p^i = p^i (p - 1) [n - i]_p$，并对$i$求和：幂次$p^i$给出$p^{0 + 1 + \dots + (n - 1)}$，因子$[n - i]_p$给出$[n]_p!$。
:::

::: lean thm:qan-gl-order
:::

当$n = 2$时，定理给出$(p^2 - 1)(p^2 - p)$个可逆矩阵，即$p = 2$时为$6$，$p = 3$时为$48$。域$F$上全体$n \times n$可逆矩阵，连同矩阵乘法，构成 A3 中的一般线性群$\mathrm{GL}_n(F)$。

## 计数子空间

::: theorem thm:qan-subspace-count ($\mathbb{F}_p$上的子空间) {lean="none: needs the count of subspaces by ordered bases with `GL_k`, long"}
对于$0 \le k \le n$，$\mathbb{F}_p^n$中维数为$k$的子空间的个数为$\binom{n}{k}_p$，即高斯二项式系数在$q = p$处的值。
:::

::: proof
数一数由$U$的一个$k$维子空间与$U$的一个有序基组成的对$(U, (\mathbf{v}_1, \dots, \mathbf{v}_k))$的个数。每一组$k$个线性无关向量恰好是一个$U$的有序基，这个子空间就是它们的张成空间。所以这样的对的个数是@eq:qan-independent。另一方面，每个$U$的有序基个数都和$\mathbb{F}_p^k$一样多，因为在固定基下，$U$的坐标与$\mathbb{F}_p^k$的坐标一一对应。由@thm:qan-gl-order，这个数是$(p^k - 1)(p^k - p) \cdots (p^k - p^{k-1})$。相除：
$$ \prod_{i=0}^{k-1} \frac{p^n - p^i}{p^k - p^i} = \prod_{i=0}^{k-1} \frac{p^{n-i} - 1}{p^{k-i} - 1} = \frac{[n]_p \, [n - 1]_p \cdots [n - k + 1]_p}{[k]_p \, [k - 1]_p \cdots [1]_p} = \binom{n}{k}_p . $$
最后一步是将分子和分母同时乘以$[n - k]_p!$。
:::

当$p = 2$且$n = 3$时，定理给出$\binom{3}{1}_2 = 7$条直线和$\binom{3}{2}_2 = 7$个平面。@fig:qan-fano是它们的图示。每条直线$\{\mathbf{0}, \mathbf{v}\}$对应一个点，用$\mathbf{v}$标记。每个平面含有三个非零向量，画成经过三个点的一条直线或一个圆。这个图形是[Fano平面]{.idx}。每两个点恰在一条直线上，每两条直线恰交于一点。

::: figure fig:qan-fano {fig=d2-qan-fano width=0.7}
$\mathbb{F}_2^3$的 7 个一维子空间画成点，7 个二维子空间画成 6 条直线和 1 个彩色圆。当一维子空间包含在二维子空间中时，该点就在该直线上。圆是平面$x_1 + x_2 + x_3 = 0$。
:::

## 简化阶梯形与划分

第一个证明用的是除法。第二个证明给每个子空间指定一个矩阵，从而找出$\binom{n}{k}_q$在子空间中的系数。

设$U$是$\mathbb{F}_p^n$中维数为$k$的子空间。把$U$的一组基向量写成$k \times n$矩阵$A$的各行。它的行空间是$U$，秩为$k$。在$\mathbb{F}_p$上进行行化简，把$A$化为约化阶梯形矩阵$R$（@thm:rref-exists）。行变换不改变行空间，所以$R$是$k \times n$的约化阶梯形矩阵，有$k$个主元，行空间是$U$。

矩阵$R$只依赖于$U$。设$R'$是另一个这样的矩阵。把$R$放在$R'$上方，叠成有$2k$行的矩阵$B$。$R'$的每一行都在$U$中，所以是$R$各行的线性组合，可以用行变换把它化为零行。所以$B$的约化阶梯形是$R$在上、$k$个零行在下。交换这两块，再把$R$的各行化为零，则同一个$B$的约化阶梯形也是$R'$在上、零行在下。约化阶梯形唯一（@thm:rref-unique），所以$R' = R$。反之，每个有$k$个主元的$k \times n$约化阶梯形矩阵，都是其行空间对应的矩阵。这给出一个双射
$$ \begin{aligned} &\{\text{subspaces of dimension } k \text{ of } \mathbb{F}_p^n\} \\ &\longleftrightarrow \{k \times n \text{ matrices over } \mathbb{F}_p \text{ in reduced echelon form with } k \text{ pivots}\} . \end{aligned} $$ {#eq:qan-rref-bijection}

现在按主元列$c_1 < c_2 < \dots < c_k$对这些矩阵分类。约化阶梯形固定了大部分元素。第$i$行在第$c_i$列是 1，其左侧为零，其余主元列也为零。第$i$行的其余元素位于$c_i$右侧，所在列都没有主元。这些元素是自由的：任意选取它们，都得到一个主元相同的约化阶梯形矩阵。

::: proposition prop:qan-rref-cells (自由元素构成一个划分) {lean="none: needs reduced echelon forms, not in Mathlib"}
设$1 \le c_1 < \dots < c_k \le n$，并设$\lambda_i$是$k \times n$矩阵第$i$行中自由元素的个数，该矩阵为约化阶梯形，主元列为$c_1, \dots, c_k$。则
$$ \lambda_i = (n - k) - (c_i - i) , $$ {#eq:qan-free-row}
且$\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_k \ge 0$是能放进框$k \times (n - k)$的一个划分。从主元列组到这些划分的映射是双射。
:::

::: proof
有$n - k$列没有主元。在$c_i$左边的列中，有$c_i - 1$列，其中$i - 1$列是主元列$c_1, \dots, c_{i-1}$。所以在$c_i$左边有$c_i - i$列没有主元，其余$(n - k) - (c_i - i)$列在它右边。这就证明了@eq:qan-free-row。因为$c_{i+1} \ge c_i + 1$，数$c_i - i$不随$i$增大而减小，所以$\lambda_i$不增大。每个$\lambda_i$都在$0$与$n - k$之间，所以$\lambda$能放进框里。反之，由$c_i = (n - k) - \lambda_i + i$可从$\lambda$恢复出主元；对框中的每个划分，这样得到的数都递增，且都在$[n]$中。
:::

@fig:qan-rref展示了$k = 2$和$n = 4$时的六个形状。把每个形状的自由元素移到所在行的右端，就填满了$\lambda$的 Ferrers 图。自由元素的个数是$4, 3, 2, 2, 1, 0$，即@fig:qan-opening中框$2 \times 2$内六个划分的大小。

::: figure fig:qan-rref {fig=d2-qan-rref width=1.0}
六个$2 \times 4$的约化阶梯形矩阵，各有 2 个主元，每对主元列对应一个。主元是 1，空白处是 0，彩色星号是自由元素。每个形状下方是在$\mathbb{F}_q$上该形状的矩阵个数。
:::

该命题给出了@thm:qan-subspace-count的第二个证明。由@eq:qan-rref-bijection，子空间的个数等于有$k$个主元的约化阶梯形矩阵的个数。划分为$\lambda$的形状有$|\lambda|$个自由元素，每个有$p$种取值，所以
$$ \#\{\text{subspaces of dimension } k \text{ of } \mathbb{F}_p^n\} = \sum_{\lambda \text{ fits in the box } k \times (n - k)} p^{|\lambda|} = \binom{n}{k}_p , $$
由@thm:qan-partitions-in-box可得。$p^m$的系数是有$m$个自由元素的形状数。所以这些子空间分成若干类，框中每个划分$\lambda$对应一类，而$\lambda$这一类恰有$p^{|\lambda|}$个成员。这些类就是全体$k$维子空间组成的空间的舒伯特胞（Schubert cells）。

## 电脑核对

要核对@thm:qan-subspace-count，可以不用这些理论：列出$k$个向量组成的所有集合，对每个集合做行化简，再收集秩为$k$的不同的约化阶梯形。由@eq:qan-rref-bijection，每个子空间在收集结果中恰好出现一次。

::: algorithm alg:qan-rref-enumerate (按阶梯形式计数子空间)
1. 输入：一个质数$p$和整数$0 \le k \le n$
2. $\mathcal{R} \leftarrow \varnothing$，一组矩阵
3. 对于每个由$\mathbb{F}_p^n$中的$k$个不同的非零向量构成的集合$\{\mathbf{v}_1, \dots, \mathbf{v}_k\}$：
4. |$A \leftarrow$以$\mathbf{v}_1, \dots, \mathbf{v}_k$为行的$k \times n$矩阵
5. | $R \leftarrow$ $A$在$\mathbb{F}_p$上的约化阶梯形
6. | 若$R$有$k$个主元：将$R$加到$\mathcal{R}$
7. 返回 $|\mathcal{R}|$
:::

维数为$k$的每个子空间都有一组由$k$个不同非零向量构成的基，所以都会被找到；而两个向量集合得到同一个$R$，当且仅当它们张成同一个子空间。程序`CountSubspaces`（位于`examples/D2/qbinom`）执行这个算法。它做行化简时，用逆元$a^{p-2}$模$p$去除一个主元，这就是由费马小定理得到的逆元。

```go file=examples/D2/qbinom/qbinom.go region=rref
for c := 0; c < n && r < len(a); c++ {
    piv := -1
    for i := r; i < len(a); i++ {
        if a[i][c] != 0 {
            piv = i
            break
        }
    }
    if piv < 0 {
        continue // no pivot in column c
    }
    a[r], a[piv] = a[piv], a[r]
    inv := inverse(a[r][c], p)
    for j := range a[r] {
        a[r][j] = a[r][j] * inv % p // the pivot becomes 1
    }
    for i := range a {
        if i != r && a[i][c] != 0 {
            f := a[i][c]
            for j := range a[i] {
                a[i][j] = ((a[i][j]-f*a[r][j])%p + p) % p
            }
        }
    }
    r++
}
```

这些检验把$p = 2, 3$和$n \le 4$上的`CountSubspaces`与$\binom{n}{k}_p$进行比较。对于$p = 3$、$n = 4$和$k = 2$，该算法约化了$\binom{80}{2} = 3160$对向量，并找出130个子空间。第二个检验通过列出所有矩阵，来数$\mathbb{F}_p$上可逆矩阵的个数，并把结果与@eq:qan-gl-order进行比较。

本节的证明只用到域的大小$p$和域的运算规则。A5表明，对每个素数幂$q$，都存在一个含$q$个元素的有限域；把$p$换成$q$后，所有结论仍然成立。从这个意义上说，$q$-类比中的变量$q$就是有限域的大小。

::: check chk:qan-subspaces
1. $\mathbb{F}_2$上有多少个可逆的$3 \times 3$矩阵？
2. 求由$(1, 1, 0)$和$(0, 1, 1)$张成的$\mathbb{F}_2^3$中平面的简化行阶梯形及其分块。
3. $\mathbb{F}_3^4$中有多少个二维子空间，其主元列是第1列和第3列？
:::
