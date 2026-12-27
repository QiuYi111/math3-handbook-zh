---
title: 计算秩与简单情形
---

## 在素域上的秩

该方法把集合问题转化为求秩，而秩容易计算。在$\mathbb{F}_p$中进行计算没有舍入误差，所有数都保持在$p$以下。本节的代码放在包`linalg`里。

::: algorithm alg:ldim-rank (模素数的秩)
*输入：*素数$p$，以及元素属于$\mathbb{F}_p$的$m \times n$矩阵$A$。

1. 令$r = 0$。前$r$行已经处理完毕。
2. 对每一列$c = 1, \dots, n$：找一行$i > r$，满足$A_{ic} \ne 0$。如果找不到，就看下一列。
3. 否则交换第$i$行和第$r + 1$行，并把$r$加1。对每个满足$i > r$的行，减去第$r$行的$A_{ic} A_{rc}^{-1}$倍。

*输出：*数$r$，即$A$在$\mathbb{F}_p$上的秩。
:::

*为什么这是对的。*这些步骤不会改变行张成的空间。处理完第$c$列后，第$r$行以下的每一行在第$1, \dots, c$列中全为零。最后，这些行全是零。前$r$行的首个非零元位于不同的列，所以它们线性无关。在$\mathbb{F}_p$中，运算次数至多是$m n \min(m, n)$的常数倍，且每处理完一行只需一个逆元。由费马小定理，$x$的逆是$x^{p-2}$。

```go file=examples/D7/linalg/linalg.go region=rank
r := 0 // the rows a[0], ..., a[r-1] are finished
for c := 0; c < len(a[0]) && r < len(a); c++ {
    i := r
    for i < len(a) && a[i][c] == 0 {
        i++
    }
    if i == len(a) {
        continue // no pivot in column c
    }
    a[r], a[i] = a[i], a[r]
    inv := power(a[r][c], p-2, p)
    for i := r + 1; i < len(a); i++ {
        f := a[i][c] * inv % p
        for j := c; j < len(a[i]); j++ {
            a[i][j] = (a[i][j] + (p-f)*a[r][j]) % p
        }
    }
    r++
}
```

对于$p = 2$，一行至多64个元素，正好占一个机器字，减去一行只需一次运算`^`。程序为每个可能的最高位保存一个字。新得到的字会不断化简，直到为0，或其最高位还没有被用过。

```go file=examples/D7/linalg/linalg.go region=ranktwo
var pivot [64]uint64 // pivot[b] is 0 or a word with highest bit b
r := 0
for _, w := range words {
    for w != 0 {
        b := bits.Len64(w) - 1
        if pivot[b] == 0 {
            pivot[b] = w
            r++
            break
        }
        w ^= pivot[b]
    }
}
```

::: example ex:ldim-rank-j (一个矩阵，多种秩)
设$A = J - I$为$n \times n$矩阵，对角线为0，其余位置为1。在$\mathbb{Q}$上，它的行列式是$(-1)^{n-1} (n - 1)$，所以当$n \ge 2$时秩为$n$。模整除$n - 1$的素数$p$，所有行之和为0，秩为$n - 1$。所以，对偶数$n$，在$\mathbb{F}_2$上的秩是$n$；对奇数$n$，秩是$n - 1$。在$\mathbb{F}_p$上的秩从不会大于在$\mathbb{Q}$上的秩，因为一个整数行列式若模$p$不为0，它本身就不为0。所以，模$p$计算一次，就得到有理数域上秩的一个可靠下界。@thm:ldim-frankl-wilson的证明也是这么做的。
:::

## 小$n$时的最大族

要检验一个上界，我们需要知道最大族本身。构造一个图，顶点是所有允许的集合，如果规则允许两个集合同时出现，就连接这两个集合。这样，一个集合族就是一个团，我们要找最大的团。函数`MaxClique`逐个尝试这些顶点。如果剩下的候选顶点太少，无法超过目前找到的最大团，它就提前停止。

```go file=examples/D7/linalg/linalg.go region=clique
var grow func(clique, cand uint64)
grow = func(clique, cand uint64) {
    if bits.OnesCount64(clique) > bits.OnesCount64(best) {
        best = clique
    }
    // each round takes one vertex v: first all cliques with v, then v leaves cand
    for cand != 0 && bits.OnesCount64(clique)+bits.OnesCount64(cand) > bits.OnesCount64(best) {
        v := bits.TrailingZeros64(cand)
        grow(clique|1<<v, cand&adj[v])
        cand &^= 1 << v
    }
}
```

奇偶性规则共有四种形式。下表给出了程序找到的$n \le 6$的最大俱乐部数。这里每个俱乐部都互不相同。

| 大小 | 交集 | $n = 1$ | 2 | 3 | 4 | 5 | 6 | 值 |
|---|---|---|---|---|---|---|---|---|
| 奇数 | 偶数 | 1 | 2 | 3 | 4 | 5 | 6 | $n$ |
| 偶数 | 偶数 | 1 | 2 | 2 | 4 | 4 | 8 | $2^{\lfloor n/2 \rfloor}$ |
| 奇数 | 奇数 | 1 | 1 | 2 | 2 | 4 | 4 | $2^{\lfloor (n-1)/2 \rfloor}$ |
| 偶数 | 奇数 | 1 | 1 | 3 | 3 | 5 | 5 | $2 \lceil n/2 \rceil - 1$ |

前两行分别是@thm:ldim-oddtown和@thm:ldim-eventown。第三行是@exr:ldim-odd-odd。对于最后一行，给每个偶数大小的俱乐部加一名新成员。这样得到$n + 1$人时的奇数规则 clubs，所以这样的俱乐部至多有$n + 1$个。表格表明，这个简单的上界并不精确。最后一行我们只给出数值，不证明。

## 本章的数字

@thm:ldim-ramsey中的图$G_2$有56个顶点，所以每个邻域集合都能用一个机器字表示。程序在不到一秒内找到一个7个顶点的最大团和一个8个顶点的最大独立集。对于$p = 3$，有$2\,220\,075$个顶点，用这种方法搜索最大团是毫无希望的。定理不用搜索就给出了351这个上界。

从$p = 19$起，@eq:ldim-parts中的数$\binom{4p-1}{2p-1}$超过64位。Go 语言的包`math/big`能精确计算它们，所以舍入不会改变1562和1326的比较结果。

```go file=examples/D7/linalg/linalg.go region=parts
all := new(big.Int).Binomial(4*p-1, 2*p-1)
part := new(big.Int).Binomial(4*p-1, p-1)
m, rest := new(big.Int).DivMod(all, part, new(big.Int))
if rest.Sign() > 0 {
    m.Add(m, big.NewInt(1))
}
```

最后一个函数检验弱饱和性。它反复添加每一条能补出$K_r$的边，直到不再变化为止。步骤的顺序无关紧要：现在允许的边以后也允许，因为图只会增长。所以，无论按什么顺序添加，最终的图都相同。

```go file=examples/D7/linalg/linalg.go region=close
for again := true; again; {
    again = false
    for u := range g {
        for v := range u {
            if g[u]>>v&1 == 0 && hasClique(g, g[u]&g[v], r-2) {
                g[u] |= 1 << v
                g[v] |= 1 << u
                again = true
            }
        }
    }
}
```

然后，程序遍历具有给定边数的所有图，对$r = 3, 4, 5$和$n \le 6$验证了@cor:ldim-weak-saturation。对于$r = 4$和$n = 7$，在试完所有至多10条边的$2^{20}$个图后，程序也找到了11条边。

::: check chk:ldim-computing
1. $J - I$在$n = 7$时，分别在$\mathbb{F}_2$、$\mathbb{F}_3$和$\mathbb{F}_5$上的秩是多少？
2. 为何模$p$的秩能证明整数向量线性无关，却不能证明它们线性相关？
3. 在补全一个图的函数中，为什么需要$r - 2$个两两相邻的公共邻居？
:::
