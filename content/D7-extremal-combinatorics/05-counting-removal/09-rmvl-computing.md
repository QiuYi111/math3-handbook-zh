---
title: 计算
---

数$r_3(n)$没有已知的公式。对较小的$n$，搜索可以找到它。最简单的搜索查看$\{1, \dots, n\}$的所有$2^n$个子集，它对大约到$n = 30$时有用。较小的$n$的值帮助我们更早停止。

我们按此顺序计算$r_3(1), r_3(2), \dots$。由于$r_3(m)$是$r_3(m - 1)$或$r_3(m - 1) + 1$，对每个$m$只有一问：是否存在一个包含$r_3(m - 1) + 1$个元素的集合？这样的集合必须包含$m$。

::: algorithm alg:rmvl-progression-free (不含等差数列的最大集合)
输入：整数$N \ge 1$。输出：$r_3(0), \dots, r_3(N)$以及对应的最大集合。

1. 设 $r_3(0) = 0$
2. 对$m = 1, \dots, N$：令$w = r_3(m - 1) + 1$，并调用$\text{search}(\{m\}, m - 1)$。如果它返回一个集合，则$r_3(m) = w$，否则$r_3(m) = w - 1$

函数$\text{search}(S, j)$寻找一个包含$w$个元素的集合，该集合由$S$及一些不超过$j$的数构成：

1. 如果 $\lvert S \rvert = w$，则返回 $S$
2. 如果$\lvert S \rvert + r_3(j) < w$，则什么也不返回
3. 如果不存在满足$j + d \in S$和$j + 2d \in S$的$d > 0$，且$\text{search}(S \cup \{j\}, j - 1)$返回一个集合，则返回这个集合
4. 返回$\text{search}(S, j - 1)$的结果
:::

算法是正确的。数字按递减顺序加入，所以新数$j$只能是等差数列的最小项，步骤3检验这一点。不超过$j$、还要加入的数之间没有等差数列，所以它们至多有$r_3(j)$个。因此步骤2只停止不可能成功的搜索。搜索会结束：当$j = 0$时，步骤1或步骤2适用，因为$r_3(0) = 0$。

```go file=examples/D7/removal/removal.go region=progression
best := []uint64{0}
for m := 1; m <= n; m++ {
    want := bits.OnesCount64(best[m-1]) + 1
    var search func(set uint64, size, j int) uint64
    search = func(set uint64, size, j int) uint64 {
        if size == want {
            return set
        } else if size+bits.OnesCount64(best[j]) < want {
            return 0 // the numbers 1, ..., j cannot add enough
        }
        if !startsProgression(set, j) {
            if s := search(set|1<<(j-1), size+1, j-1); s != 0 {
                return s
            }
        }
        return search(set, size, j-1)
    }
    if s := search(1<<(m-1), 1, m-1); s != 0 {
        best = append(best, s)
    } else {
        best = append(best, best[m-1])
    }
}
```

一个集合是一个64位的字，其中第$i - 1$位代表数$i$。函数`startsProgression`是步骤3中的检验。程序求出这些值。测试把其中前20个值遍历所有子集得到的搜索结果进行比较。

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $r_3(n)$ | 1 | 2 | 2 | 3 | 4 | 4 | 4 | 4 | 5 | 5 | 6 | 6 |

| $n$ | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $r_3(n)$ | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 9 | 9 | 9 | 9 | 10 |

::: example ex:rmvl-ternary (值背后的集合)
对$n = 5$，集合$\{1, 2, 4, 5\}$有4个元素；对$n = 14$，程序找到有8个元素的$\{1, 2, 4, 5, 10, 11, 13, 14\}$。这些数是$1 + x$，其中$x$在三进制下只含数字0和1。在这样的集合中，$x + y = 2z$推出$x = y$：数$2z$在三进制下只含数字0和2，而$x + y$相加不进位。所以不超过$\frac{3^k + 1}{2}$的数中有$2^k$个这样的集合成员。对$n = 9$，最优集合$\{1, 2, 6, 8, 9\}$不是这种形式；而对大的$n$，Behrend 集合要大得多。
:::

## 三元组系统

模奇数$m$、不含模$m$等差数列的剩余类集合$A$，在$3m$个点上给出$m \lvert A \rvert$个三元组（@prop:rmvl-construction）。程序生成三元组的列表。

```go file=examples/D7/removal/removal.go region=triples
var t []Triple
for x := 0; x < m; x++ {
    for _, a := range set {
        t = append(t, Triple{x, m + (x+a)%m, 2*m + (x+2*a)%m})
    }
}
return t
```

函数`SixPoints`考察所有选三个三元组的方式，并计算它们覆盖的点数。对@ex:rmvl-mod-nine的36个三元组，共有$\binom{36}{3} = 7140$种选择。表格列出模$m$的最大集合以及它们给出的系统。所有这些系统都通过了检验。

| $m$ | $3m$ 个点 | 模$m$的最大集合 | 三元组 | 三元组数除以$(3m)^2$ |
| --- | --- | --- | --- | --- |
| 3 | 9 | $\{0, 1\}$ | 6 | 0.074 |
| 5 | 15 | $\{0, 1\}$ | 10 | 0.044 |
| 7 | 21 | $\{0, 1, 3\}$ | 21 | 0.048 |
| 9 | 27 | $\{0, 1, 3, 4\}$ | 36 | 0.049 |
| 11 | 33 | $\{0, 1, 3, 4\}$ | 44 | 0.040 |
| 13 | 39 | $\{0, 1, 3, 4\}$ | 52 | 0.034 |
| 15 | 45 | $\{0, 1, 3, 4\}$ | 60 | 0.030 |
| 17 | 51 | $\{0, 1, 3, 7, 8\}$ | 85 | 0.033 |
| 19 | 57 | $\{0, 1, 3, 12, 14, 15\}$ | 114 | 0.035 |

由@thm:rmvl-ruzsa-szemeredi，最后一列趋于0，但没人能从表格中看出这一点。这个数下降很慢，而且不是每一步都下降。直接搜索给出小$n$时的$f(n; 6, 3)$：对$n = 3, \dots, 9$，这些值是$1, 2, 2, 2, 3, 4, 6$。对$n = 9$，用$m = 3$的构造是最优的。

## 检验

@alg:rmvl-tester的检验只需几行代码。图由函数`Adj`给出，该函数回答两个顶点是否相邻，因此程序无需存储图。

```go file=examples/D7/removal/removal.go region=accept
v := make([]int, q)
for i := range v {
    v[i] = rnd.Intn(g.N)
}
for i := range v {
    for j := range v[:i] {
        for k := range v[:j] {
            if g.Adj(v[i], v[j]) && g.Adj(v[j], v[k]) && g.Adj(v[i], v[k]) {
                return false
            }
        }
    }
}
return true
```

对于 @ex:rmvl-test 的图，若使用 $n = 10^6$ 进行测试，所需的不同点对最多为 55 对，当 $q = 11$ 时，而图中大约有 $2.9 \cdot 10^{11}$ 条边。

::: check chk:rmvl-computing
1. 手动对$m = 5$运行@alg:rmvl-progression-free：搜索在找到一个集合之前会查看哪些集合？
2. 为什么$\{1, \dots, m\}$中大小为$r_3(m - 1) + 1$的集合一定包含$m$？
3. 表格中$m = 17$的值是5。这给出$f(51; 6, 3)$的哪个下界？
:::
