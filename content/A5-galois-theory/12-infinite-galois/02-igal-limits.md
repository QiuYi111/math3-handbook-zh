---
title: 逆极限与投射有限群
---

投射有限整数是由有限群$\mathbb{Z}/n$以及它们之间的约化映射构造出来的。同样的构造适用于任何由相容映射连接的群族。本节给出一般构造方法及其最初的例子，即$p$进整数。

## 逆系统

有向集是带有偏序的集合$I$，其中任意两个元素都有上界。按整除关系排序的正整数构成一个有向集：$m$和$n$都整除$\operatorname{lcm}(m, n)$。按通常顺序排列的正整数构成另一个有向集。

::: definition def:igal-inverse-limit (逆极限)
设$I$为有向集。$I$上的群逆系是一族群$G_i$（$i \in I$），对每一对$i \leq j$有一个同态$\pi_{ij} \colon G_j \to G_i$。对$i \leq j \leq k$，这些映射必须满足$\pi_{ii} = \mathrm{id}$和$\pi_{ij}\pi_{jk} = \pi_{ik}$。它的**逆极限**是子群
$$ \varprojlim G_i = \Big\{ (g_i)_{i \in I} \in \prod_{i \in I} G_i : \pi_{ij}(g_j) = g_i \text{ for all } i \leq j \Big\} $$
（来自乘积）。映射$\pi_i \colon \varprojlim G_i \to G_i$取第$i$个分量。
:::

::: lean def:igal-inverse-limit
:::

条件$\pi_{ij}(g_j) = g_i$对乘积和逆元封闭，因为每个$\pi_{ij}$都是同态。所以逆极限是子群。带有环同态的环逆系，其逆极限以同样方式构成环。

::: definition def:igal-profinite-group (投射有限群)
**投射有限群**是形如$\varprojlim G_i$的群，其中$G_i$是有限群的逆系，并带有映射$\pi_i$的核。
:::

::: lean def:igal-profinite-group
:::

这些核很重要，因为它们决定群的结构。若两个元素在许多$G_i$中一致，即它们的商落在某个小核中，就说它们很接近。@sec:igal-krull把这一点变成拓扑。

有两个现成的例子。群$\mathbb{Z}/n$连同约化映射$\mathbb{Z}/n \to \mathbb{Z}/m$（当$m \mid n$时）给出$\widehat{\mathbb{Z}} = \varprojlim \mathbb{Z}/n$。这些都是环，所以$\widehat{\mathbb{Z}}$是环。每个有限群$G$都是投射有限的：取$I = \{1\}$和$G_1 = G$。

## p进整数

固定一个素数$p$，并像往常一样把指数$k \geq 1$排成序。环$\mathbb{Z}/p^k$连同约化映射$\mathbb{Z}/p^{k+1} \to \mathbb{Z}/p^k$给出$p$-进整数环$\mathbb{Z}_p = \varprojlim \mathbb{Z}/p^k$。它的一个元素就是一个序列$(x_1, x_2, \dots)$，其中$x_k \in \mathbb{Z}/p^k$且$x_{k+1} \equiv x_k \pmod{p^k}$。在 N3 中，同一个环是$\mathbb{Q}_p$的闭单位球，而这个序列是$(x \bmod p^k)_k$。

对于$p = 2$，选项构成一棵二叉树（@fig:igal-tree）。$\mathbb{Z}/2^k$中的每一个元素有两个分支指向$\mathbb{Z}/2^{k+1}$，即$x$和$x + 2^k$。$\mathbb{Z}_2$中的一个元素是树中从根节点出发的一条路径。

::: figure fig:igal-tree {fig=a5-igal-tree width=0.95}
逆系统$\mathbb{Z}/2 \leftarrow \mathbb{Z}/4 \leftarrow \mathbb{Z}/8 \leftarrow \mathbb{Z}/16$以树的形式呈现。每个模$2^{k+1}$的剩余类与它的模$2^k$约化值相连。路径$1, 3, 7, 15, \dots$是2进整数$-1$，路径$1, 3, 3, 11, \dots$是$1/3$。
:::

::: example ex:igal-two-adic (两个 2 进整数)
整数$-1$就是路径$(1, 3, 7, 15, \dots)$，其中$x_k = 2^k - 1$。数$1/3$也是一个 2-进整数。在每一层上，3 都是奇数，所以它在模$2^k$下有逆元：
$$ 3 \cdot 1 \equiv 1 \pmod 2,\quad 3 \cdot 3 \equiv 1 \pmod 4 \text{ and} \pmod 8,\quad 3 \cdot 11 \equiv 1 \pmod{16} \text{ and} \pmod{32},\quad 3 \cdot 43 \equiv 1 \pmod{64} . $$
这些逆元是相容的，因为模$2^{k+1}$的逆元约化为模$2^k$的逆元。因此$1/3 = (1, 3, 3, 11, 11, 43, \dots)$，并且在$\mathbb{Z}_2$中$3 \cdot (1/3) = 1$。整数 2 没有逆元，因为$2x \equiv 1 \pmod 2$无解。
:::

同样的论证表明，$x \in \mathbb{Z}_p$是单位当且仅当$x_1 \neq 0$。因此单位群是$\mathbb{Z}_p^\times = \varprojlim (\mathbb{Z}/p^k)^\times$，它是一个投射有限群。函数`Inverses`计算$1/a$的各层。

```go file=examples/A5/profinite/profinite.go region=units
// Order returns the multiplicative order of a modulo m, for gcd(a, m) = 1.
func Order(a, m int) int {
    x := Mod(a, m)
    for k := 1; ; k++ {
        if x == 1%m {
            return k
        }
        x = x * Mod(a, m) % m
    }
}

// Inverses returns the inverses of a modulo p, p^2, ..., p^k. They form a
// compatible family, the p-adic integer 1/a.
func Inverses(a, p, k int) []int {
    var out []int
    q := 1
    for j := 1; j <= k; j++ {
        q *= p
        for x := 1; x < q; x++ {
            if Mod(a*x, q) == 1 {
                out = append(out, x)
                break
            }
        }
    }
    return out
}
```

## 极限可以有多大

在@fig:igal-tree的树中，一条路径就是一列二进制数字$b_1, b_2, \dots$，其中$x_k = b_1 + 2b_2 + \dots + 2^{k-1}b_k$。每一列数字都给出一条路径。因此$\mathbb{Z}_2$与所有 0-1 序列的集合一一对应。由康托尔对角线论证（@thm:cantor-diagonal），$\mathbb{Z}_2$是不可数的。整数对应于那些数字最终全为 0 或全为 1 的路径。

::: proposition prop:igal-zhat-product (作为乘积的Profine整数) {lean="none: the statement compares the profinite integers with a product of p-adic integers, which is left to a later pass"}
把所有素数$\ell$都考虑在内，把$(a_n)_n \in \widehat{\mathbb{Z}}$映到族$\big((a_{\ell^k})_{k \geq 1}\big)_{\ell}$的映射是环同构。
$$ \widehat{\mathbb{Z}} \to \prod_{\ell \text{ prime}} \mathbb{Z}_\ell . $$
特别地，$\widehat{\mathbb{Z}}$是不可数的，而它的子群$\mathbb{Z}$是可数的。
:::

::: proof
这个映射是环同态，因为运算逐层进行。它是单射：若对所有素数幂都有$a_{\ell^k} = 0$，就写$n = \ell_1^{k_1}\cdots\ell_r^{k_r}$。相容性给出模每个$\ell_i^{k_i}$的$a_n \equiv 0$，因此由中国剩余定理（@cor:rcrt-f1）得$a_n = 0$。

它是满射。给定每个$\ell$的一个$x^{(\ell)} \in \mathbb{Z}_\ell$，令$a_n$为这样的类：对每个恰好整除$n$的素数幂$\ell^{k}$，满足$a_n \equiv x^{(\ell)}_{k} \pmod{\ell^{k}}$。若$m \mid n$，则$a_n \bmod m$满足定义$a_m$的那些条件。因此该族相容，并且映到给定的族。最后一个结论来自不可数因子$\mathbb{Z}_2$。
:::

在这个同构下，@ex:igal-not-power中的族$e$是$(0, 1, 1, 1, \dots)$：在$\mathbb{Z}_2$中为零，在每个奇$\ell$对应的$\mathbb{Z}_\ell$中为一。这解释了$e^2 = e$，并且再次说明$e$不是整数。在每个因子中，弗罗贝尼乌斯映射都是$(1, 1, 1, \dots)$。

::: check chk:igal-limits
1. 把 3-进整数$-1$写成模$3, 9, 27$的余数序列$(x_1, x_2, x_3)$。
2. 在$\mathbb{Z}_2$中找出$1/5$到第$2^4$层的值。
3. $\mathbb{Z}_2 \times \mathbb{Z}_3 \times \mathbb{Z}_5 \times \cdots$中哪个元素对应整数 6？
:::
