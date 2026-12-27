---
title: 重心公式
---

拉格朗日形式@eq:itp-lagrange-form对每个点$x$需算$n$个含$n$个因子的乘积，共需$O(n^2)$次运算，且各项很大、正负交替。同一公式稍作改动，每个点只需$O(n)$次运算，可以低成本地增加节点，并且在浮点运算中稳定。它基于一个多项式。

## 节点多项式与权重

::: definition def:itp-node-polynomial (节点多项式与重心权重)
节点$x_0, \dots, x_n$的**节点多项式**为
$$ \ell(x) = (x - x_0)(x - x_1) \cdots (x - x_n) . $$
重心权重是这些数：
$$ w_j = \frac{1}{\prod_{k \ne j} (x_j - x_k)} = \frac{1}{\ell'(x_j)} \qquad (j = 0, \dots, n) . $$ {#eq:itp-weights}
:::

::: lean def:itp-node-polynomial
:::

节点多项式的次数为$n + 1$，且恰在节点处为零。$w_j$的两种形式一致，因为$\ell'(x_j)$是$\ell$中除去$x - x_j$以外的各因子在$x_j$处的乘积。由于$\ell(x)/(x - x_j) = \prod_{k \ne j} (x - x_k)$，拉格朗日基为
$$ \ell_j(x) = \ell(x) \frac{w_j}{x - x_j} \qquad (x \ne x_j) . $$ {#eq:itp-lj-from-ell}

::: example ex:itp-weights (三个节点的权重)
对于节点$0, 1, 3$：$w_0 = 1/((0 - 1)(0 - 3)) = 1/3$，$w_1 = 1/((1 - 0)(1 - 3)) = -1/2$，$w_2 = 1/((3 - 0)(3 - 1)) = 1/6$。
:::

## 两种重心坐标形式

::: proposition prop:itp-barycentric (重心公式)
设$p \in \mathcal{P}_n$在节点$x_0, \dots, x_n$处插值$f_0, \dots, f_n$。当$x$不是节点时，
$$ p(x) = \ell(x) \sum_{j = 0}^{n} \frac{w_j}{x - x_j} f_j \qquad \text{and} \qquad p(x) = \frac{\displaystyle \sum_{j = 0}^{n} \frac{w_j}{x - x_j} f_j}{\displaystyle \sum_{j = 0}^{n} \frac{w_j}{x - x_j}} . $$ {#eq:itp-bary}
:::

::: proof
第一种形式是@eq:itp-lagrange-form，包含@eq:itp-lj-from-ell。将其应用于常数$1$，该常数就是其自身的插值：$1 = \ell(x) \sum_j w_j/(x - x_j)$。将第一种形式除以这个结果，$\ell(x)$得以约去。
:::

::: lean prop:itp-barycentric
:::

第一种形式是修正的拉格朗日公式，第二种是**重心公式**，称为重心公式，是因为$p(x)$是$f_j$的加权平均，且权重之和为1。在第二种形式中，权重以商的形式出现，所以所有$w_j$的公因子都会约去。权重的计算一次性花费$O(n^2)$次运算，之后每个$p$值的计算约需$5n$次运算。加入新节点$x_{n + 1}$花费$O(n)$：将每个$w_j$除以$x_j - x_{n + 1}$，再计算$w_{n + 1}$。

```go file=examples/C1/interp/interp.go region=weights
w := make([]float64, len(x))
for j := range x {
    p := 1.0
    for k := range x {
        if k != j {
            p *= x[j] - x[k]
        }
    }
    w[j] = 1 / p
}
return w
```

```go file=examples/C1/interp/interp.go region=barycentric
num, den := 0.0, 0.0
for j := range x {
    d := t - x[j]
    if d == 0 {
        return f[j] // t is a node
    }
    num += w[j] / d * f[j]
    den += w[j] / d
}
return num / den
```

测试`d == 0`返回节点处的数据。在节点附近，该公式无需特别处理：分子中的大项$w_j f_j/(x - x_j)$与分母中的大项$w_j/(x - x_j)$具有相同的舍入误差，它们在商中相互抵消。

::: example ex:itp-bary-eval (手算重心公式)
取@ex:itp-weights的节点$0, 1, 3$、值$1, 3, 1$和$x = 2$。商$w_j/(x - x_j)$为$\frac{1}{6}$、$-\frac{1}{2}$和$-\frac{1}{6}$，其和为$-\frac{1}{2}$。分子为$\frac{1}{6} - \frac{3}{2} - \frac{1}{6} = -\frac{3}{2}$，所以$p(2) = 3$。确实，$p(x) = 1 + 3x - x^2$。
:::

反例：当权重与@eq:itp-weights中的权重不成比例时，@eq:itp-bary的第二种形式在节点上仍取值为$f_j$，但它是有理函数，不是多项式。取节点$0, 1, 3$、权重$1, -1, 1$和数据$f = 1$时，它给出$1$；取数据$f_j = x_j$时，它给出$2x^2/(x^2 - 2x + 3)$，而不是$x$。Berrut 和 Trefethen [@berrut2004] 描述了这类有理插值函数。

## 等间距节点

::: proposition prop:itp-weights-equispaced (等间距节点的权重)
对于节点 $x_j = a + jh$，$j = 0, \dots, n$，
$$ w_j = \frac{(-1)^{n - j}}{h^{n} \, n!} \binom{n}{j} . $$
:::

::: proof
$\prod_{k \ne j} (x_j - x_k) = h^{n} \prod_{k < j} (j - k) \prod_{k > j} (j - k) = h^{n} \, j! \, (-1)^{n - j} (n - j)!$.
:::

::: lean prop:itp-weights-equispaced
:::

公因式$1/(h^n n!)$在第二种形式中被约去，所以权重$(-1)^j \binom{n}{j}$也被约去。它们的大小从$1$到约$2^n/\sqrt{n}$。@sec:itp-runge表明，这种大小差异正是等间距节点失效的原因。

## 稳定性

N. Higham 证明了这两种形式在浮点运算中都是稳定的 [@higham2004]。第一种形式是后向稳定的：计算出的值是数据 $f_j (1 + \delta_j)$ 的精确插值，其中 $\lvert \delta_j \rvert$ 至多是 $n u$ 的一个小倍数。第二种形式是前向稳定的：其误差至多为 $n u \Lambda_n \max_j \lvert f_j \rvert$ 的量级，其中 $\Lambda_n$ 是@sec:itp-runge的勒贝格常数。在切比雪夫点上$\Lambda_n$很小，因此对于实际使用的每一个次数，第二种形式都是准确的。

::: pitfall pit:itp-weight-overflow
当$n$很大时，@eq:itp-weights的权重可能发生溢出或下溢：在$[0, 1]$中若有1000个节点，每个乘积都有999个小于1的因子。将区间缩放到长度约为4，或使用@prop:itp-weights-equispaced和@sec:itp-runge中的闭式表达；此时只有权重的比值重要。
:::

::: check chk:itp-barycentric
1. 求 $\ell$ 和节点 $-1, 1$ 的权重，并写出 @eq:itp-bary的第二种形式。它是过这两个点的直线吗？
2. 第二种形式求一个值需要多少次运算？添加一个节点需要多少次运算？
3. 为什么第二种形式可以用$(-1)^j \binom{n}{j}$代替@prop:itp-weights-equispaced中的权重？
:::
