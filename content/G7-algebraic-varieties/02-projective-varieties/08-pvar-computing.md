---
title: 点的计数
---

## 有限域上的点

在有限域上，我们可以数出每个代数簇的点的个数。设$\mathbb{F}_q$是有$q$个元素的域。它不是代数闭域，所以那些需要零点的定理，例如@thm:pvar-nullstellensatz，在它上面不成立。射影空间的定义和线性代数则仍然成立。

::: proposition prop:pvar-count-space (射影空间的点)
$\mathbb{P}^n(\mathbb{F}_q)$有
$$ 1 + q + q^2 + \dots + q^n = \frac{q^{n + 1} - 1}{q - 1} $$ {#eq:pvar-count-space}
个点。特别地，一条直线有$q + 1$个点，一个平面有$q^2 + q + 1$个点。
:::

::: proof
我们用两种方法计数。首先，$\mathbb{F}_q^{n + 1}$中有$q^{n + 1} - 1$个非零向量。每个点$[a]$有$q - 1$个坐标向量$\lambda a$，其中$\lambda \ne 0$。这给出右边的商。

其次，由@eq:pvar-cells，射影空间是维数分别为$n, n - 1, \dots, 0$的若干仿射空间的不交并。维数为$m$的那一片中的点是$[0 : \dots : 0 : 1 : a_1 : \dots : a_m]$，其中$a_i$在$\mathbb{F}_q$中，这样的点有$q^m$个。这给出左边的和。
:::

::: lean prop:pvar-count-space
:::

对于$q = 2$，平面有$7$个点。它也有$7$条直线，因为一条直线由其方程的系数$[a : b : c]$决定，系数可差一个倍数。每条直线上有$3$个点，且每个点上都有三条直线经过（@fig:pvar-fano）。

::: figure fig:pvar-fano {fig=g7-pvar-fano width=0.5}
$\mathbb{P}^2(\mathbb{F}_2)$的七个点和七条直线。标签$110$表示$[1 : 1 : 0]$。每条直线上三个向量的和是$0$。其中一条直线画成一个圆。
:::

这个图称为*法诺平面*。圆是直线$x + y + z = 0$。

## 圆锥曲线上的点

一条二次曲线在$\mathbb{F}_q$上有多少个点？二次曲线$xz = y^2$有$q + 1$个点，因为@prop:pvar-conic-line在每个域上都成立。@thm:pvar-quadrics不能把这个数推广到$\mathbb{F}_q$上其他秩为$3$的二次曲线，因为它的证明用到了平方根。

::: proposition prop:pvar-count-conic (秩为3的圆锥曲线的点) {lean="none: Mathlib has the number of solutions of quadratic equations over finite fields only through Gauss sums, not the q + 1 points of a conic in P^2"}
设$q$为奇数，设$Q(x, y, z)$是定义在$\mathbb{F}_q$上、次数为$2$、秩为$3$的形式。则二次曲线$Q = 0$在$\mathbb{P}^2(\mathbb{F}_q)$中恰好有$q + 1$个点。
:::

::: proof
*存在一个点。* 对称矩阵的对角形式在每个特征不为$2$的域上都存在（A2，@thm:form-orthogonal-basis）。所以设$Q = ax^2 + by^2 + cz^2$，其中$a, b, c \ne 0$。我们找一个满足$z = 1$的零点，也就是找一个解满足$ax^2 = -c - by^2$。$\mathbb{F}_q$中的平方是$0$和$q - 1$个非零元素的一半，所以共有$(q + 1)/2$个。于是$ax^2$取$(q + 1)/2$个值，$-c - by^2$取$(q + 1)/2$个值。合起来，这是在$q$个元素的集合中取$q + 1$个值。所以这两边有共同的值。

*经过该点的直线。* 变换坐标系，使该点变为 $p = [1 : 0 : 0]$。则 $Q$ 中不含项 $x^2$，且
$$ Q = x\,\ell(y, z) + g(y, z) $$ {#eq:pvar-through-point}
其中$\ell$是一次形式，$g$是次数为$2$的形式。如果$\ell = 0$，则$Q$不含$x$，且它的秩至多为$2$。所以$\ell \ne 0$。对每个$[b : c] \in \mathbb{P}^1(\mathbb{F}_q)$，取经过$p$和$[0 : b : c]$的直线。这就是经过$p$的$q + 1$条直线。这条直线上除$p$外的点是$[t : b : c]$，其中$t \in \mathbb{F}_q$。如果$\ell(b, c) \ne 0$，恰有一个$t$满足$t\,\ell(b, c) + g(b, c) = 0$。这对$q$条直线成立。

对于最后一条直线，$\ell(b, c) = 0$，它只当$g(b, c) = 0$时才包含二次曲线的另一个点。但这时$\ell$和$g$有公共零点$[b : c]$，所以$\ell$整除$g$。因此$Q = \ell \cdot (x + m)$，其中$m$是一次形式，秩至多为$2$。所以最后一条直线不含第二个点，二次曲线有$1 + q$个点。
:::

证明中的最后一条直线是经过$p$的切线。秩更低的形式有别的点数。

- 秩 $1$：一条双线，有 $q + 1$ 个点。
- 秩 $2$，在 $\mathbb{F}_q$ 上的分解：两条直线有一个公共点，因此有 $2(q + 1) - 1 = 2q + 1$ 个点。
- 秩$2$，在$\mathbb{F}_q$上不分解：在良好的坐标下为$Q = a(y^2 - ez^2)$，其中$e$不是平方。唯一的点是$[1 : 0 : 0]$。

@exr:pvar-conics-f5找出每种情况对$q = 5$各出现多少次。

## 两个程序

第一个程序由关于六个系数的五个线性方程，求出@prop:pvar-five-points的二次曲线。根据克莱姆法则，矩阵中大小为$5$的余子式带上交替的符号，就是一个解。五个方程线性无关，当且仅当这些余子式不全为$0$。

::: algorithm alg:pvar-conic (过五个点的圆锥曲线)
输入：$\mathbb{P}^2$中五个坐标为整数的点。输出：在点处取值为零的形式为$Q$的$x^2, xy, y^2, xz, yz, z^2$的系数，或回答$Q$不唯一。

1. 对每个点，写出以$(x^2, xy, y^2, xz, yz, z^2)$为对应行的矩阵。
2. 对$j = 0, \dots, 5$，令$q_j$为去掉第$j$列后的行列式乘以$(-1)^j$。列从$0$开始编号。
3. 如果所有$q_j$都是$0$，则该形式不唯一。否则，除以最大公约数。
:::

```go file=examples/G7/projective/projective.go region=conic
g := 0
for j := range q { // the minor without the column j, with its sign
    var rows [][]int
    for _, p := range pts {
        rows = append(rows, without(monomials(p), j))
    }
    q[j] = det(rows)
    if j%2 == 1 {
        q[j] = -q[j]
    }
    g = gcd(g, q[j])
}
if g == 0 {
    return q, false // the five conditions are dependent
}
for j := range q {
    q[j] /= g
}
```

对于@ex:pvar-five-points的点，程序返回$3xy + yz - 4xz$，至多相差符号。由@prop:pvar-five-points可知，该形式不唯一，当且仅当五个不同的点中有四个共线时成立。

第二个程序计算点的个数。它让每个点只被取一次：采用第一个非零分量为$1$的坐标向量，正如@prop:pvar-count-space的第二种计数那样。

::: algorithm alg:pvar-count ($\mathbb{F}_p$上的点)
输入：一个数$n$，一个素数$p$，以及一个系数为整数、含$n + 1$个变量的形式$f$。输出：$f$在$\mathbb{P}^n(\mathbb{F}_p)$中的零点个数。

1. 对每个位置$i = 0, \dots, n$，取这样的向量$(0, \dots, 0, 1, *, \dots, *)$：它的第$i$个分量是$1$。
2. 遍历第$i$个位置之后各分量的$p^{n - i}$种取法，数出其中满足$f \equiv 0 \pmod p$的个数。
:::

用$f = 0$时，该算法计算整个空间。表格的前两行与两个命题一致。

| $p$ | $3$ | $5$ | $7$ | $11$ |
|---|---|---|---|---|
| $\mathbb{P}^2(\mathbb{F}_p)$点 | $13$ | $31$ | $57$ | $133$ |
| $xz = y^2$点 | $4$ | $6$ | $8$ | $12$ |
| $3xy + yz - 4xz = 0$点 | $7$ | $6$ | $8$ | $12$ |

在最后一行，有一个数字不同：对于$p = 3$，二次曲线有$7$个点，而不是$4$个。这里的秩是$2$：$3xy + yz - 4xz \equiv z(y - x) \pmod 3$是一对直线，有$2 \cdot 3 + 1 = 7$个点。

::: check chk:pvar-computing
1. $\mathbb{P}^3(\mathbb{F}_2)$有多少个点，一个平面内有多少个点？
2. $xz = y^2$在$\mathbb{F}_7$上、位于$x \ne 0$这一块中的点有多少个？
3. 在$\mathbb{F}_3$上，平面中的$x^2 + y^2 = 0$有多少个点？$x^2 - y^2 = 0$又有多少个点？
:::
