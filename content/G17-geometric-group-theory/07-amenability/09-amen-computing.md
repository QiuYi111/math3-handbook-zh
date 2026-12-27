---
title: 计算
---

这三个数$h(G, S)$、$\|A\|$和$p_{2n}(1)$属于一个无限图。计算机只能处理它的有限部分。我们因此能得知真相的哪一面？

::: proposition prop:amen-finite-bounds (由有限部分得出的界限)
1. 设$\lambda_R$是满足$\|f\| = 1$、且在球$B(R)$外为$0$的函数$f$中$\langle Af, f \rangle$的最大值。则$\lambda_R$随$R$增大而增大，并且$\lambda_R \to \|A\|$。
2. 根$p_{2n}(1)^{1/2n}$随$n$增大而增大，其极限为$\|A\|$。
3. 每一个有限非空集合$F$给出$h(G, S) \leq |\partial F| / |F|$和$\|A\| \geq 1 - |\partial F| / (|S| \, |F|)$。
:::

::: proof
*1.* 球越大，可选的函数就越多。每个具有有限支集的$f$在某个球外为$0$，并且$|\langle Af, f \rangle| \leq \langle A|f|, |f| \rangle$。这些$f$足以确定范数，正如我们在第 7.6 节所见。*2.* 在@thm:amen-return的证明中，$p_{2n}(1)^{1/2n}$是前$n$个商的几何平均，而这些商递增。*3.* 这就是$h$和@eq:amen-indicator的定义。
:::

所以三种方法都给出了$\|A\|$的下界。如果一个群是可服从的，它们可以证明$\|A\|$接近于$1$。它们从不能证明某个群不可服从。为此，我们需要一个处理整个群的论证，例如@thm:amen-two-to-one中的映射。

::: algorithm alg:amen-returns (精确的返回次数)
输入：元素的正规形、生成元$S$和$n$。输出：对于$k \leq n$，长度为$2k$且值为$1$的词的数量$c_{2k}$。

1. 从函数$w_0 = \delta_1$开始。它按数值统计长度为$0$的词的数量。
2. 对于$k = 1, \dots, n$，计算$w_k(y) = \sum_{s \in S} w_{k-1}(ys^{-1})$和$c_{2k} = \sum_x w_k(x)^2$。
:::

第二步是正确的，因为一个长度为$2k$、值为$1$的词，相当于一个值为$x$的词和一个值为$x^{-1}$的词之和，而这两种情况的数量相等。所以我们只需要球$B(n)$，就能得到直到$2n$的返回次数。

```go file=examples/G17/amenable/amenable.go region=returns
// Returns gives, for k = 0, ..., n, the number of words of length 2k over
// gens whose product is 1. It needs len(gens)^n < 2^64. The list gens
// contains the inverse of each of its elements.
func Returns[E comparable](one E, gens []E, mul func(g, s E) E, n int) []*big.Int {
    words := map[E]uint64{one: 1} // the number of words of length k that end at x
    counts := []*big.Int{big.NewInt(1)}
    for k := 1; k <= n; k++ {
        next := map[E]uint64{}
        for x, c := range words {
            for _, s := range gens {
                next[mul(x, s)] += c
            }
        }
        words = next
        sum, sq := new(big.Int), new(big.Int)
        for _, c := range words {
            sq.SetUint64(c)
            sum.Add(sum, sq.Mul(sq, sq))
        }
        counts = append(counts, sum)
    }
    return counts
}
```

::: algorithm alg:amen-ratio (一组集合中的最小比值)
输入：有限非空集合$F_1, \dots, F_m$和生成元。输出：使$|\partial F_i| / |F_i|$最小的$i$，并以分数形式给出这个比值。

1. 对每个$i$，按@eq:amen-count的方式统计满足$x \in F_i$且$xs \notin F_i$的数对$(x, s)$。
2. 精确比较这些分数。
:::

```go file=examples/G17/amenable/amenable.go region=ratio
// Boundary counts the edges of the Cayley graph that leave the finite set f.
func Boundary[E comparable](f map[E]bool, gens []E, mul func(g, s E) E) int {
    edges := 0
    for x := range f {
        for _, s := range gens {
            if !f[mul(x, s)] {
                edges++
            }
        }
    }
    return edges
}

// Least returns the index of a set with the least ratio of boundary to size
// in a family of finite nonempty sets, and this ratio as a fraction.
func Least[E comparable](sets []map[E]bool, gens []E, mul func(g, s E) E) (int, *big.Rat) {
    best, least := -1, new(big.Rat)
    for i, f := range sets {
        r := big.NewRat(int64(Boundary(f, gens, mul)), int64(len(f)))
        if best < 0 || r.Cmp(least) < 0 {
            best, least = i, r
        }
    }
    return best, least
}
```

对于@ex:amen-lamplighter中的集合$F_1, \dots, F_{10}$，程序返回最后一个集合以及比值$\frac15$。在海森堡群中，取由满足$0 \leq p, q < n$且$0 \leq r < n^2$的元素$(p, q, r) = z^ry^qx^p$构成的盒子。生成元$x^{\pm 1}$改变$p$，并且沿这些方向有$2n^3$条边离开盒子。生成元$y$把$q$变为$q + 1$，把$r$变为$r + p$。它从满足$q = n - 1$的$n^3$个元素处离开盒子，并从另外$(n - 1) \sum_p p = \frac12n(n - 1)^2$个元素处离开。用$y^{-1}$，我们从盒子的另一侧数到相同数量的边。合起来
$$ \frac{|\partial F|}{|F|} = \frac{4n^3 + n(n - 1)^2}{n^4} < \frac5n . $$ {#eq:amen-heisenberg}
对于$n = 10$，这是$10000$个元素的$4810$条边。下表给出了由@alg:amen-returns得到的根，以及由在球上迭代$f \mapsto \frac12(f + Af)$得到的界限$\lambda_R$。

| $\lVert A \rVert$的下界 | $\mathbb{Z}^2$ | 海森堡 | $L_2$ | $F_2$ |
| --- | --- | --- | --- | --- |
| $p_{10}(1)$的根 | 0.7555 | 0.6793 | 0.7565 | 0.6726 |
| $p_{20}(1)$的根 | 0.8406 | 0.7672 | 0.8218 | 0.7336 |
| $p_{40}(1)$的根 | 0.9014 | 0.8460 | 0.8741 | 0.7798 |
| $\lambda_5$ | | 0.8623 | | 0.7958 |
| $\lambda_{10}$ | | 0.9604 | | 0.8404 |
| $\lVert A \rVert$ | 1 | 1 | 1 | 0.8660 |

对于相同的半径，球的界限比根的界限更好，因为球选用了最佳值$f$。经过$40$步后，海森堡群的根仍低于$\frac{\sqrt3}{2}$，所以这个数甚至不能排除自由群的范数。界限$\lambda_{10}$可以做到这一点。

::: pitfall
群的关系可以很长。对于前三个返回计数，海森堡群给出$4$、$28$和$232$，$F_2$也是如此，因为它最短的、不由$ss^{-1} = 1$推出的关系长度为$8$。小球无法判定一个群是否可均质。
:::

::: check chk:amen-computing
1. 由@thm:amen-cheeger可知，用$\lambda_{10} = 0.9604$能给出海森堡群的什么$h$界限？$n = 10$的盒子更好吗？
2. 手算$\mathbb{Z}$在@alg:amen-returns下的$c_2$和$c_4$。
3. 一个程序可求得一个群的$p_{2n}(1)^{1/2n} = 0.97$。这个群可能是不可均质的吗？
:::
