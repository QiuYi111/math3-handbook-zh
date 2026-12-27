---
title: 牛顿形式与差商
---

测量表一次增加一个值。当新节点$x_{n + 1}$处的值$f_{n + 1}$到来时，插值多项式$p_{n + 1}$与$p_n$之差是一个在$x_0, \dots, x_n$处为零的多项式，所以
$$ p_{n + 1}(x) = p_n(x) + c \, (x - x_0) \cdots (x - x_n) $$
其中只有一个数 $c$。牛顿形式利用这样的修正项来构造$p_n$，而这些数$c$就是差商。

## 差商

::: definition def:itp-divided-difference (差商)
设$x_0, \dots, x_k$互不相同，且$f$在这些点上有定义。**差商**$f[x_0, \dots, x_k]$是在$x_0, \dots, x_k$处插值$f$的多项式$p \in \mathcal{P}_k$中$x^{k}$的系数。
:::

::: lean def:itp-divided-difference
:::

所以 $f[x_0] = f(x_0)$，而 $f[x_0, x_1] = (f(x_1) - f(x_0))/(x_1 - x_0)$是弦的斜率。插值函数不依赖于节点的顺序，因此 $f[x_0, \dots, x_k]$也不依赖于节点的顺序。

::: proposition prop:itp-divided-symmetric (对称性与递推)
差商$f[x_0, \dots, x_k]$是$x_0, \dots, x_k$的对称函数，且对于$k \ge 1$
$$ f[x_0, \dots, x_k] = \frac{f[x_1, \dots, x_k] - f[x_0, \dots, x_{k - 1}]}{x_k - x_0} . $$ {#eq:itp-divided-rec}
:::

::: proof
对称性如上所述。让$q_0$在$x_0, \dots, x_{k - 1}$和$q_1$处插值$f$和$x_1, \dots, x_k$，两者均在$\mathcal{P}_{k - 1}$中。该多项式
$$ q(x) = \frac{(x - x_0) q_1(x) - (x - x_k) q_0(x)}{x_k - x_0} $$
属于$\mathcal{P}_k$。它在$x_0$处取值为$f(x_0)$，在$x_k$处取值为$f(x_k)$；在$x_i$处，当$0 < i < k$时，它取值为$\bigl( (x_i - x_0) - (x_i - x_k) \bigr) f(x_i)/(x_k - x_0) = f(x_i)$。因此$q$是在$x_0, \dots, x_k$处的插值多项式，其$x^k$项的系数是@eq:itp-divided-rec的右边。
:::

::: lean prop:itp-divided-symmetric
:::

## 牛顿形式

::: proposition prop:itp-newton (牛顿形式) {lean="none: Mathlib has Lagrange interpolation, but not divided differences"}
在互异节点$x_0, \dots, x_n$处插值$f$的多项式$p_n \in \mathcal{P}_n$是
$$ p_n(x) = \sum_{k = 0}^{n} f[x_0, \dots, x_k] \prod_{i = 0}^{k - 1} (x - x_i) . $$ {#eq:itp-newton}
这个表达式是$p_n$的**牛顿形式**。
:::

::: proof
当$k \ge 1$时，差$p_k - p_{k - 1}$属于$\mathcal{P}_k$，并且在$x_0, \dots, x_{k - 1}$处为零。因此它是$c_k \prod_{i < k} (x - x_i)$。比较$x^{k}$的系数可得$c_k = f[x_0, \dots, x_k]$。将这些差加到$p_0 = f(x_0)$上。
:::

递推式@eq:itp-divided-rec按列填入三角表，如@fig:itp-divided-table所示。其上边缘给出@eq:itp-newton的系数。

::: example ex:itp-table (差商表)
对于节点$0, 1, 3, 4$和值$1, 3, 1, 5$，一阶差分为$2, -1, 4$。然后$f[0, 1, 3] = (-1 - 2)/3 = -1$，$f[1, 3, 4] = (4 + 1)/3 = 5/3$和$f[0, 1, 3, 4] = (5/3 + 1)/4 = 2/3$。所以
$$ p(x) = 1 + 2x - x(x - 1) + \tfrac{2}{3} x(x - 1)(x - 3) , $$
确实有$p(4) = 1 + 8 - 12 + 8 = 5$。
:::

::: figure fig:itp-divided-table {fig=c1-itp-divided-table width=0.9}
@ex:itp-table的差商表。每一项由其左边两项通过@eq:itp-divided-rec得到。顶边$1, 2, -1, \frac{2}{3}$（用颜色标出）给出牛顿形式的系数。
:::

程序只保留一列。它从底部覆盖$c_i$，所以当$c_i$需要时，$c_{i - 1}$仍保存旧值。建表需要$n(n + 1)/2$次除法。然后用嵌套乘法求牛顿形式的值，就像霍纳法（@def:flp-horner）求单项式形式的值一样，需要$n$次乘法。

```go file=examples/C1/interp/interp.go region=divided
c := append([]float64(nil), f...)
n := len(x) - 1
for k := 1; k <= n; k++ { // column k of the table
    for i := n; i >= k; i-- {
        c[i] = (c[i] - c[i-1]) / (x[i] - x[i-k]) // f[x_(i-k), ..., x_i]
    }
}
return c
```

```go file=examples/C1/interp/interp.go region=newton-eval
n := len(c) - 1
p := c[n]
for k := n - 1; k >= 0; k-- {
    p = p*(t-x[k]) + c[k]
}
return p
```

该软件包的测试检验：在13个切比雪夫点上，该值与重心公式的结果相差约$10^{-13}$。新增一个节点会给表增加一行，代价是$O(n)$次运算。

## 差商与导数

::: theorem thm:itp-divided-mean (差商与导数) {lean="none: Mathlib has no divided differences, and the proof needs Rolle's theorem n times"}
设$f \in C^{n}[a, b]$，设$x_0, \dots, x_n$为$[a, b]$上的两个不同点。则存在一个$\xi$，位于最小节点与最大节点之间，且满足
$$ f[x_0, \dots, x_n] = \frac{f^{(n)}(\xi)}{n!} . $$
:::

::: proof
函数$g = f - p_n$在$n + 1$个节点处为零。根据罗尔定理（@thm:rolle），$g'$在$n$个点处为零，其中每个点都严格位于一对相邻节点之间。再应用罗尔定理$n - 1$次，得到一个$\xi$，满足$g^{(n)}(\xi) = 0$。由于$p_n^{(n)}$是常数$n! \, f[x_0, \dots, x_n]$，结论成立。
:::

当$n = 1$时，这就是中值定理。一个反例说明$\xi$依赖于节点：取$f(x) = x^3$和节点$0, 1, 2$，得到$f[0, 1] = 1$、$f[1, 2] = 7$和$f[0, 1, 2] = 3$。当$\xi = 1$时，这等于$f''(\xi)/2 = 3\xi$，但不等于$f''(0)/2 = 0$。

## 重节点

设 $f \in C^{n}$。由@thm:itp-divided-mean，当节点$x_0, \dots, x_k$全都趋近于同一点$z$时，$f[x_0, \dots, x_k]$趋近于$f^{(k)}(z)/k!$。因此，我们用连续性来定义重节点的差商：
$$ f[\underbrace{z, \dots, z}_{k + 1}] = \frac{f^{(k)}(z)}{k!} , $$ {#eq:itp-confluent}
当一个条目的首节点与末节点不同时，使用@eq:itp-divided-rec。特别地，$f[z, z] = f'(z)$。@sec:itp-hermite使用这些重节点差商。

::: pitfall pit:itp-newton-order
牛顿形式的系数属于节点的一个特定顺序。请按表中节点的顺序计算@eq:itp-newton。节点很多时，顺序也会影响舍入误差。按递增顺序排列的等距节点会产生较大的系数；重心公式可以避开这个问题。
:::

::: check chk:itp-newton
1. 计算在$f(x) = 1/x$下的$f[1, 2, 4]$。
2. 写出节点 $0, 1, 2$ 和对应值 $1, 2, 5$ 的牛顿形式。
3. 对于$f \in \mathcal{P}_{n - 1}$，$f[x_0, \dots, x_n]$是什么？
:::
