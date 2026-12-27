---
title: 计算Δ-系统与丢失的基数
---

本章有两部分可以交给程序完成。Δ-系统引理的证明是一种也适用于有限族的方法。此外，@prop:pcar-collapse是一条规则，说明坍缩会去掉$M$中哪些基数，以及其余基数会得到哪些新名称。这些程序在`examples/F9/chains`中。

## 查找程序

@thm:pcar-delta-system证明的最后几步使用三种选择：一个界$\gamma$，一个根$R$，位于$\gamma$之下，然后是那些从$\gamma$开始的部分互不相交的集合。在有限族中，我们没有福多引理来提供$\gamma$。我们逐一尝试所有可能。

::: algorithm alg:pcar-delta (寻找Δ-系统)
输入：一个由有限个自然数集合组成的有限族$(A_i)_{i < n}$。输出：一个下标集合$J$和一个集合$R$，使得$(A_i)_{i \in J}$是一个根为$R$的Δ-系统。

1. 按$A_i$中的最大元素对下标排序。
2. 对每个$\gamma$，从$0$到该族中最大数加一：
   1. 把集合$A_i$分组，使同一组内的阴影部分$R$相同，即$A_i \cap \gamma$相同；
   2. 每组中按顺序遍历集合，若$A_i \setminus \gamma$与已经选取的集合$A_j \setminus \gamma$都没有公共点，则选取$A_i$；
3. 输出找到的最大集合及其$R$。
:::

输出是一个Δ-系统。如果$A_i$和$A_j$是在同一组中被选中的，那么$A_i \cap A_j \cap \gamma = R$，并且$A_i$和$A_j$从$\gamma$起没有公共点。所以$A_i \cap A_j = R$。在程序中，`lower`和`upper`是一个集合的两部分。

```go file=examples/F9/chains/delta.go region=find
for gamma := 0; gamma <= top+1; gamma++ {
    groups := map[string]*System{} // one system for each root below gamma
    used := map[string]map[int]bool{}
    for _, i := range order { // by the largest element
        lower, upper := split(family[i], gamma)
        key := fmt.Sprint(lower)
        if groups[key] == nil {
            groups[key], used[key] = &System{Root: lower}, map[int]bool{}
        }
        if meets(upper, used[key]) {
            continue
        }
        for _, x := range upper {
            used[key][x] = true
        }
        groups[key].Members = append(groups[key].Members, i)
    }
    best = larger(best, groups)
}
```

::: example ex:pcar-finder (八个集合)
取集合$\{0, 2, 5\}$、$\{1, 3, 5\}$、$\{0, 2, 6\}$、$\{0, 4, 7\}$、$\{0, 2, 8\}$、$\{1, 2, 9\}$、$\{0, 2, 6, 11\}$和$\{0, 2, 10\}$。对于$\gamma = 3$，组$R = \{0, 2\}$有五个集合，它们的上部是$\{5\}$、$\{6\}$、$\{8\}$、$\{10\}$和$\{6, 11\}$。前四个被选中，而$\{6, 11\}$没有被选中，因为它包含$6$。没有其他$\gamma$给出更多结果。结果是$\{0, 2, 5\}$、$\{0, 2, 6\}$、$\{0, 2, 8\}$、$\{0, 2, 10\}$，根为$\{0, 2\}$。
:::

查找程序并不总能给出最大的Δ-系统。它只找出以集合的第一个元素为根的Δ-系统。在无穷情形下，这种限制没有妨碍，因为福多引理会找出这类大型系统。对于小族，可以进行穷举搜索。下一个表比较了两种方法，所用的是随机数生成器生成的不同三元子集列表中的前$n$个集合，这些子集取自$\{0, \dots, 19\}$。

| $n$ | 找到的成员数 | 最大Δ-系统的成员数 |
| --- | --- | --- |
| 10 | 4 | 4 |
| 20 | 4 | 6 |
| 40 | 5 | 6 |
| 80 | 6 | 9 |

这些数字增长很慢。这是引理的有限情形：一个族需要有很多成员，才会出现给定大小的Δ-系统。对于无穷$\theta$，这个族与Δ-系统可以大小相同。

## 基数表

设$M$中成立GCH。程序把基数$\aleph_{\omega \cdot a + b}$存储为自然数对$(a, b)$。对于坍缩$\operatorname{Fn}(\aleph_k, \lambda, \aleph_k)$，它按@eq:pcar-gch-collapse计算$\rho = \lambda^{<\aleph_k}$。在此范围内，奇异基数是满足$a \ge 1$的$\aleph_{\omega \cdot a}$，其共尾数为$\omega$。

```go file=examples/F9/chains/cardinals.go region=collapse
singular := lambda.Limit > 0 && lambda.Finite == 0
if singular && k > 0 { // cf(lambda) = omega < aleph_k
    return Gap{k, lambda.Next()}
}
return Gap{k, lambda}
```

$\aleph_k$以上直到$\rho$的基数都被去掉。缺口之后的第一个基数变成$\aleph_{k + 1}$，下一个变成$\aleph_{k + 2}$，依此类推。如果$\rho = \aleph_b$且$b$有限，那么从$\aleph_\omega$起的名称不变：极限吸收了这一平移，就像$1 + \omega = \omega$那样。

| $M$的基数 | $\aleph_0$ | $\aleph_1$ | $\aleph_2$ | $\aleph_3$ | $\aleph_4$ | $\aleph_\omega$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 2}$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\operatorname{Fn}(\omega, \omega_1)$ | $\aleph_0$ | 丢失 | $\aleph_1$ | $\aleph_2$ | $\aleph_3$ | $\aleph_\omega$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 2}$ |
| $\operatorname{Fn}(\omega_1, \omega_3, \omega_1)$ | $\aleph_0$ | $\aleph_1$ | 丢失 | 丢失 | $\aleph_2$ | $\aleph_\omega$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 2}$ |
| $\operatorname{Fn}(\omega, \omega_\omega)$ | $\aleph_0$ | 丢失 | 丢失 | 丢失 | 丢失 | 丢失 | $\aleph_1$ | $\aleph_2$ |
| $\operatorname{Fn}(\omega_1, \omega_\omega, \omega_1)$ | $\aleph_0$ | $\aleph_1$ | 丢失 | 丢失 | 丢失 | 丢失 | 丢失 | $\aleph_2$ |

每个格子都写着基数在$M[G]$中的名称，或标明它已丢失。第一行是@ex:pcar-collapse-omega-one，其他行是@ex:pcar-collapse-table。对于$\operatorname{Fn}(\omega_3 \times \omega_1, 2, \omega_1)$在@ex:pcar-lost的模型上，程序以从$\aleph_1$到$2^{\aleph_0} = \aleph_2$的缺口为输入。它去掉$\aleph_2$，并把$\aleph_3$改名为$\aleph_2$。

::: check chk:pcar-computing
1. 在$\{0, 1\}$、$\{0, 2\}$、$\{1, 2\}$、$\{0, 3\}$上手动运行@alg:pcar-delta。哪个$\gamma$给出最大的系统？
2. 在$\{0, 9\}$、$\{1, 9\}$、$\{2, 9\}$组成的族中，给出一个查找程序漏掉的含三个成员的Δ-系统，或证明它找到了一个。
3. 把$\operatorname{Fn}(\omega_2, \omega_{\omega + 1}, \omega_2)$这一行加进表中。
:::
