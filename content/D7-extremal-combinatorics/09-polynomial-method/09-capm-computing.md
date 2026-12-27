---
title: 计算
---

## 带对称性的搜索

怎样用程序求出$c(3)$？空间$\mathbb{F}_3^3$有27个点，而$2^{27}$个子集太多，逐一检查太慢。两个办法让搜索变快：当一个分支达不到纪录时就停止；利用空间的对称性。

设$A$是$\mathbb{F}_3^n$中的一个最大帽。我们断言$A$不在超平面$H$内，其中$H$由方程$a \cdot x = b$给出，且$a \ne 0$成立。假设它在，令$v \notin H$。过$v$和$A$上一点的直线不包含于$H$，因此至多有一个点在$H$内。于是$A \cup \{v\}$是一个更大的帽，矛盾。故$A$包含$n + 1$个点$v_0, \dots, v_n$，使得$v_1 - v_0, \dots, v_n - v_0$构成一组基。一个平移和一个可逆线性变换将$v_0$映射到0，将其余点映射到单位点$e_1, \dots, e_n$。因此存在一个最大大小的帽包含$0, e_1, \dots, e_n$。

::: algorithm alg:capm-search (最大帽集)
输入：维数$n \ge 1$。程序保存一个帽$S$和一个自由点集$R$。自由点与$S$中任意两点都不在同一条直线上，而且我们还没有决定是否取它。

1. 从$S = \{0, e_1, \dots, e_n\}$开始，令$R$为其余所有与$S$中任意两点都不共线的点。纪录为空。
2. 如果$\lvert S \rvert + \lvert R \rvert$小于当前纪录的规模，就停止这个分支。
3. 如果$R = \emptyset$，就把$S$与纪录比较，保留较大的那个，并停止这个分支。
4. 取一点$r \in R$。在第一个分支中，把$r$放入$S$，并从$R$中删去点$r$以及对所有$s \in S$的删去点$-r - s$。在第二个分支中，只从$R$中删去$r$。两个分支都转到第2步。
:::

这个搜索是正确的。每个包含起始集合的帽都会被找到：对帽中的每个点$r$走第一个分支，对每个其他自由点走第二个分支。在第2步停止的分支中，没有和纪录一样大的帽。程序把$R$存为一个机器字的比特。点是数$0, \dots, 3^n - 1$，坐标是三进制数字。表`third`记录了所有直线的第三点。

```go file=examples/D7/capsets/capsets.go region=search
var set []int
var try func(free uint32)
add := func(free uint32, p int) uint32 { // put p into the set, return the points that stay free
    free &^= 1 << p
    for _, a := range set {
        free &^= 1 << third[a][p]
    }
    set = append(set, p)
    return free
}
try = func(free uint32) {
    calls++
    if len(set)+bits.OnesCount32(free) < len(best) {
        return // not even all free points would reach the record
    }
    if free == 0 {
        if len(set) > len(best) {
            best, count = append([]int(nil), set...), 0
        }
        count++
        return
    }
    p := bits.TrailingZeros32(free)
    try(add(free, p)) // the sets with p
    set = set[:len(set)-1]
    try(free &^ (1 << p)) // the sets without p
}
free := add(uint32(1<<Pow(n)-1), 0)
for i := range n {
    free = add(free, Pow(i)) // the unit point with the coordinate i equal to 1
}
try(free)
```

| 维数 | 最大大小 | 含$0, e_1, \dots, e_n$的最大帽 | `try`的调用次数 |
| --- | --- | --- | --- |
| 1 | 2 | 1 | 1 |
| 2 | 4 | 3 | 7 |
| 3 | 9 | 18 | 633 |

在三维情况下，其中一个有9个点的帽是$000$、$100$、$010$、$001$、$110$、$101$、$211$、$221$、$212$，其中$abc$代表点$(a, b, c)$。在四维情况下，这种简单搜索过于缓慢。

::: pitfall pit:capm-record (计数需要严格检验)
在第2步中，只有当$\lvert S \rvert + \lvert R \rvert$小于纪录时才停止分支。如果相等时也停止，仍然能找到最大帽，而且更快。但这样程序看不到其他同样大小的帽，第三列的数值就会出错。
:::

## 三维中最多是九

这个程序给出的值可以手工检验。证明是在平面中数点对。

::: proposition prop:capm-small-caps (低维)
$c(1) = 2$，$c(2) = 4$和$c(3) = 9$。
:::

::: proof
前两个值来自@sec:capm-opening。三维中含9个点的帽在上面的列表中，@exr:capm-bowl中还有一个。假设$A \subseteq \mathbb{F}_3^3$是含10个点的帽。

对$\mathbb{F}_3^3$中的每个$a \ne 0$，三个平面$a \cdot x = 0, 1, 2$相互平行并覆盖整个空间。向量$a$和$-a$给出同样的三个平面，所以这样的类共有$\frac{27 - 1}{2} = 13$个。每个平面至多包含$A$中的4个点，因为$c(2) = 4$。因此，一类的三个平面共包含$A$中的$4, 4, 2$个或$4, 3, 3$个点。平面内$A$中两点对的数量，第一种情形为$6 + 6 + 1 = 13$，第二种情形为$6 + 3 + 3 = 12$。

现在设$x \ne y$是$A$中的两个点。它们位于$a$类的同一个平面内，当且仅当$a \cdot (x - y) = 0$。这个方程有$9 - 1$个解$a \ne 0$，所以这种情况出现在4个类中。设$s$是第一类类的个数。则
$$ 4 \binom{10}{2} = 13 s + 12 (13 - s) , \qquad \text{so} \qquad 180 = 156 + s \quad \text{and} \quad s = 24 . $$
但一共只有13个类。所以不存在含10个点的cap。
:::

对三点三元组用同样的方法，得到$c(4) = 20$（@exr:capm-dimension-four）。

## 这些数$M(n)$

每一次数的单项式个数是$(1 + t + \dots + t^d)^n$的系数，$d = 2$表示帽子。该程序以整数任意大小的方式将$n$乘以$1 + t + \dots + t^d$。

```go file=examples/D7/capsets/capsets.go region=degrees
coef := []*big.Int{big.NewInt(1)}
for range n { // multiply by 1 + x + ... + x^d
    next := make([]*big.Int, len(coef)+d)
    for i := range next {
        next[i] = new(big.Int)
    }
    for i, c := range coef {
        for j := 0; j <= d; j++ {
            next[i+j].Add(next[i+j], c)
        }
    }
    coef = next
}
```

| $n$ | 10 | 20 | 50 | 100 | 200 | 500 |
| --- | --- | --- | --- | --- | --- | --- |
| $M(n)^{1/n}$ | 2.3526 | 2.5441 | 2.6489 | 2.6882 | 2.7195 | 2.7384 |
| $3M(n)/3^n$ | 0.264 | 0.111 | 0.00595 | $5.15 \cdot 10^{-5}$ | $8.95 \cdot 10^{-9}$ | $4.62 \cdot 10^{-20}$ |

根缓慢地接近底数$2.7551$。所以对于给定的$n$，精确值$M(n)$比$2.7552^n$好得多。当$n = 10$时，它是$5193$，而$2.7552^{10}$约为$25\,200$。

## 随机生成的cap

简单的随机选择会得到什么？我们按随机顺序遍历所有点，选取每个不与先前已选的两点共线的点。结果是一个不能再添加任何点的cap。在每个维度上做1000次随机排序，得到的点数如下：

| 维度 | 最小值 | 平均值 | 最大值 | $c(n)$ |
| --- | --- | --- | --- | --- |
| 2 | 4 | 4 | 4 | 4 |
| 3 | 8 | 8.29 | 9 | 9 |
| 4 | 16 | 17.21 | 18 | 20 |
| 5 | 33 | 35.64 | 39 | 45 |

在四维中，1000个顺序没有一个达到@fig:capm-opening的20个点。大的cap有一种随机选择找不到的结构。程序的结果在同一个包中检验：

```go file=examples/D7/capsets/capsets.go region=product
ab := make([]int, 0, len(a)*len(b))
for _, x := range a {
    for _, y := range b {
        ab = append(ab, x+Pow(m)*y) // the coordinates of x, then those of y
    }
}
```

这些测试检验三个含12、112和112个点的@sec:capm-constructions能否拼合在一起，以及维数为12的$m = 2$个乘积的并集有$2688$个点且不含直线。

::: check chk:capm-computing
1. 在二维中，以$0, e_1, e_2$为起点后，哪些点是自由的？为什么恰好有三个包含起点集合的最大cap？
2. 平面中含4个点的cap共54个。这如何从表中的3推出？
3. @prop:capm-small-caps的计数证明对含9个点的cap是否导出矛盾？
:::
