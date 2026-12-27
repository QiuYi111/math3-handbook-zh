---
title: 计算
---

## 找到向日葵

在确定含有向日葵的族中，我们如何找到一朵向日葵？D4（@alg:kkc-sunflower）中的搜索尝试所有配对作为起点，总能得到正确答案，但它的耗时按成员数的$r$次方增长。Erdős 和 Rado 的证明对大家族给出了一种快速方法。

::: algorithm alg:sunf-find (大家族中的向日葵)
输入：一个有限的$w$集族$\mathcal{F}$和一个数$r \ge 2$。初始令$K = \emptyset$。

1. 如果$\mathcal{F}$为空或$\mathcal{F} = \{\emptyset\}$，则停止且无结果。
2. 遍历$\mathcal{F}$一次，收集两两不相交的成员：若某成员与之前选取的所有成员都不相交，就选取它。令$U$为所选成员的并集。
3. 如果选取了至少$r$个成员，就把$K$加到其中$r$个成员上。它们是以$K$为核的向日葵。停止。
4. 找出一个在每个成员中出现次数最多的点$x \in U$。把$\mathcal{F}$替换为$\{x\}$的连接，把$x$放入$K$。回到第1步。
:::

第3步的结果是正确的：这些集合是$K$的连接中两两不相交的成员，因此加上$K$后，它们构成原族中的一朵向日葵。每一轮都使成员的大小减少1，所以最多有$w + 1$轮。每轮需要一遍找出不相交的成员，再用一遍统计$U$中至多$(r-1)w$个点的出现次数。把集合表示为机器字、且有$m$个成员时，耗时至多为$r w^2 m$阶。

::: proposition prop:sunf-find (当搜索成功时)
如果$\lvert \mathcal{F} \rvert > w! \, (r-1)^w$，那么@alg:sunf-find能找到一朵有$r$个花瓣的向日葵。
:::

::: proof
我们对$w$作归纳。当$w = 0$时，不存在含有多于一个成员的族。设$w \ge 1$，并假设第2步最多取出$r - 1$个成员。那么$1 \le \lvert U \rvert \le (r-1) w$。$\mathcal{F}$中的每个成员都与$U$相交，否则第2步会把它取出。所以某个$x \in U$至少出现在$\frac{\lvert \mathcal{F} \rvert}{(r-1)w} > (w-1)! \, (r-1)^{w-1}$个成员中。$\{x\}$的连接是$(w-1)$-均匀的，并且有这么多的成员。由归纳法，搜索能在其中找到一朵向日葵。
:::

该程序将内核保存在变量`kernel`中，并在每一轮中缩小家族`fam`。

```go file=examples/D7/sunflowers/sunflowers.go region=find
kernel := Set(0)
for len(fam) > 0 {
    var flower []Set // pairwise disjoint members, none can be added
    var union Set
    for _, a := range fam {
        if a&union == 0 {
            flower, union = append(flower, a), union|a
        }
    }
    if len(flower) >= r {
        for i := range flower {
            flower[i] |= kernel
        }
        return flower[:r]
    }
    if union == 0 { // the family is {empty set}
        return nil
    }
    x, best := Set(0), 0
    for u := union; u != 0; u &= u - 1 { // the most popular point of the union
        p, count := u&-u, 0
        for _, a := range fam {
            if a&p != 0 {
                count++
            }
        }
        if count > best {
            x, best = p, count
        }
    }
    var link []Set
    for _, a := range fam {
        if a&x != 0 {
            link = append(link, a&^x)
        }
    }
    fam, kernel = link, kernel|x
}
```

在一次测试中，我们从$[8]$的56个三元组中随机选取$3! \cdot 2^3 + 1 = 49$个，重复200次，程序每次都能找到三个花瓣，这是必然的。

::: pitfall pit:sunf-greedy (没有结果并不意味着没有向日葵)
设$r = 3$，并按此顺序把配对$23$、$12$、$34$、$56$依次交给程序。它只选取$23$和$56$，不选其他配对。然后它转到点2或3的连接，该连接只有两个成员，不足以形成三个花瓣。因此程序无结果而终止。但$12$、$34$、$56$两两不相交。只有@prop:sunf-find的界能给出保证。对小族，请用完全搜索。
:::

## 最大的族

对较小的底集，程序可以找出不含向日葵的最大族。它依次判断每个集合是否属于该族。如果新加入的集合形成了一朵向日葵，或者剩余集合无法达到当前最佳记录，程序就回退。

```go file=examples/D7/sunflowers/sunflowers.go region=largest
var fam []Set
var try func(rest []Set)
try = func(rest []Set) {
    if len(fam)+len(rest) < len(best) {
        return // not even all other sets would reach the record
    }
    if len(rest) == 0 {
        if len(fam) > len(best) {
            best, count = slices.Clone(fam), 0
        }
        count++
        return
    }
    if !closes(fam, rest[0], r) {
        fam = append(fam, rest[0])
        try(rest[1:])
        fam = fam[:len(fam)-1]
    }
    try(rest[1:])
}
try(pool)
```

函数`closes(fam, a, r)`判断`a`是否与`fam`中的$r - 1$个集合构成向日葵。该程序还统计最大族的个数。对于三个花瓣，它给出：

| 成员 | $n = 3$ | $n = 4$ | $n = 5$ | $n = 6$ | $n = 7$ |
| --- | --- | --- | --- | --- | --- |
| $[n]$中的配对数 | 3 | 4 | 5 | 6 | 6 |
| $[n]$中的三元组 | 1 | 4 | 6 | 练习题 | |
| 所有$[n]$的子集 | 5 | 8 | | | |

当$n = 4$和$n = 5$时，经过所有点的一个圈最好；当$n = 6$和$n = 7$时，两个三角形最好。所需时间增长很快，因为族的数目随集合的数目呈指数增长。

## 并集封闭族

有 2479 个包含$\emptyset$和非空集合的$[4]$子集族，它们是并集封闭的。程序测试了所有这些族。在每个族中，都有某个点的频率至少为$\frac 12$，正如猜想所说。不含$\emptyset$的族在加入$\emptyset$后仍是并集封闭的，而这只会降低频率。

下一张表针对$[12]$的 8 个随机子集的闭包：即它们中一个或多个的所有并集。每个点独立地以概率$p$属于这 8 个集合中的每一个。对每个$p$，随机取 1000 个闭包，不含等于$\{\emptyset\}$的。这里“上端”指闭包中的最大频率。

| $p$ | 成员的平均数 | 上端的平均值 | 最小的上端 |
| --- | --- | --- | --- |
| 0.05 | 12.8 | 0.557 | 0.500 |
| 0.10 | 35.6 | 0.676 | 0.500 |
| 0.20 | 64.5 | 0.806 | 0.500 |
| 0.30 | 64.7 | 0.877 | 0.675 |
| 0.50 | 40.5 | 0.938 | 0.828 |

随机闭包的结果远高于$\frac 12$，除非这 8 个集合几乎互不相交。这类实验无法判定该猜想。

::: check chk:sunf-computing
1. 针对族$12$、$13$、$14$、$25$，在$r = 3$时手动运行@alg:sunf-find。它选择哪个$x$？
2. 如果已选集合与所有剩余集合的总数少于当前记录，程序`Largest`就停止这一分支。为什么当它们数量相等时不停止？
3. 8个集合的闭包至多能有多少个成员？为什么当$p = 0.5$时表中的平均值小得多？
:::
