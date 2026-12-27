---
title: 五边形数定理
---

乘积$(q; q)_\infty = (1 - q)(1 - q^2)(1 - q^3) \cdots$是$p(n)$的生成函数的倒数。欧拉把前面的因子乘出来，发现
$$ (q; q)_\infty = 1 - q - q^2 + q^5 + q^7 - q^{12} - q^{15} + q^{22} + q^{26} - \dots . $$
大多数系数为 0，其余为 $\pm 1$，且符号成对出现。本节给这些指数命名，并用 F. 富兰克林的对合证明这一规律，从而完成 @exr:gf-pentagonal。

## 五边形数

::: definition def:ptid-pentagonal-number (五边形数)
对于一个整数$k \ge 1$，索引为$k$的**五边形数**是$k(3k - 1)/2$。对于每一个整数$k$，数$k(3k - 1)/2$是广义五边形数。
:::

::: lean def:ptid-pentagonal-number
:::

五边形数是$1, 5, 12, 22, 35, \dots$。它们数的是@fig:ptid-pentagonal-numbers中一层套一层的五边形里的点数。下标为$k$的五边形每边有$k$个点，比前一个五边形多$3k - 2$个点，所以总数为$1 + 4 + 7 + \dots + (3k - 2) = k(3k - 1)/2$。当$k = -j$且$j \ge 1$时，公式给出$j(3j + 1)/2$，所以广义五边形数是
$$ 0, 1, 2, 5, 7, 12, 15, 22, 26, 35, 40, \dots , $$
$k = 0, 1, -1, 2, -2, 3, -3, \dots$处的值。两个不同的整数$k$和$j$不会得到相同的值：由$k(3k - 1) = j(3j - 1)$得$(k - j)(3k + 3j - 1) = 0$，且$3k + 3j - 1 \ne 0$。

::: figure fig:ptid-pentagonal-numbers {fig=d2-ptid-pentagonal-numbers width=0.7}
五边形数$1, 5, 12, 22$可以用一层套一层的点阵五边形表示。所有五边形共用一个顶点，以及从这个顶点出发的两条边。下标为$k$的五边形每边有$k$个点，新增的点都涂了色。各层分别增加$1, 4, 7$个和$10$个点。
:::

::: theorem thm:ptid-pentagonal (欧拉五边形数定理)
作为$q$的形式幂级数，
$$ \prod_{j \ge 1} (1 - q^j) = \sum_{k = -\infty}^{\infty} (-1)^k q^{k(3k-1)/2} = 1 + \sum_{k \ge 1} (-1)^k \bigl( q^{k(3k-1)/2} + q^{k(3k+1)/2} \bigr) . $$ {#eq:ptid-pentagonal}
:::

::: lean thm:ptid-pentagonal
:::

这就是**五边形数定理**。若$n = k(3k - 1)/2$，其中$k$是整数，则$(q; q)_\infty$中$q^n$的系数是$(-1)^k$；对其余的$n$，系数是 0。因为广义五边形数互不相同，所以这样的$k$最多只有一个。在@eq:ptid-pentagonal的右端，只有满足$|k| \le n$的项会影响$q^n$的系数，所以这个和是形式幂级数。

## 乘积写成带符号的和

展开乘积。$(1 - q)(1 - q^2) \cdots$中的每一项从有限个因子里选出$-q^j$，其余因子取 1。选出的指数构成一个各部分互不相同的划分$\lambda$，该项是$(-1)^{\ell(\lambda)} q^{|\lambda|}$，其中$\ell(\lambda)$是部分的个数。所以
$$ (q; q)_\infty = \sum_{\lambda \text{ with distinct parts}} (-1)^{\ell(\lambda)} q^{|\lambda|} . $$ {#eq:ptid-signed-distinct}
$q^n$的系数是集合$D_n$（把$n$划分为互不相同的部分的所有划分）上的带符号和，符号是$(-1)^{\ell(\lambda)}$。它等于把$n$划分为偶数个互不相同部分的划分数，减去划分为奇数个的划分数。由@thm:invol-signed-sum，我们可用变号对合（@def:invol-sign-reversing）计算这样的和：这个和等于不动点的带符号计数。

当$n = 7$时，集合$D_7$有五个元素：$7$和$6 + 1$，$5 + 2$和$4 + 2 + 1$，以及$4 + 3$。前四个两两配对，每对两边的部分个数相差 1。最后剩下一个，符号是$+1$。确实，$7$是广义五边形数，对应$k = -2$。富兰克林映射对每个$n$都给出这样的配对。

## 富兰克林对合

设$\lambda = (\lambda_1 > \lambda_2 > \dots > \lambda_r)$的各部分互不相同，且$r \ge 1$。它的底是最小的部分$s = \lambda_r$，即 Ferrers 图的最下面一行。它的斜坡是从最上面开始连续的最长一串部分：$t$是满足$\lambda_i = \lambda_1 - i + 1$的最大数，其中$i \le t$。斜坡是前$t$行最右一格连成的斜线，如@fig:ptid-franklin所示。**富兰克林对合**$\varphi$把一种情形变成另一种。

- 移动 A：当$s \le t$时，去掉底行，并给最大的$s$个部分各添一格。
- 移动 B：当$s > t$时，从最大的$t$个部分各去掉最后一格，并新增一个最小部分$t$。

两种情形下移动都会失败。若$t = r$且$s = r$，移动 A 需要底行以外有$s$行，但实际上只有$r - 1$行。若$t = r$且$s = r + 1$，移动 B 会产生新的最小部分$t$，它等于旧底行减 1，也就是$r$，于是会有两个部分相等。在这两种情形下，我们规定$\varphi(\lambda) = \lambda$，并规定$\varphi(\varnothing) = \varnothing$。

::: figure fig:ptid-franklin {fig=d2-ptid-franklin width=0.9}
富兰克林对合作用在 21 的两个划分上。左图中，$7 + 6 + 5 + 3$的底为$s = 3$，已填充；斜坡为$t = 3$，用线段标出。因为$s \le t$，移动 A 把底放到斜坡上，得到$8 + 7 + 6$。右图中，$8 + 7 + 6$满足$s = 6 > t = 3$，移动 B 去掉斜坡，把它作为新的底。移动的格子都涂了色。
:::


两种例外情形画在@fig:ptid-franklin-exceptions中。第一种里，$r$个部分是连续的，最小的是$r$，所以$\lambda = (2r - 1) + (2r - 2) + \dots + r$，是$r(3r - 1)/2$的一个划分。第二种里，$\lambda = 2r + (2r - 1) + \dots + (r + 1)$，是$r(3r + 1)/2$的一个划分。两者的符号都是$(-1)^r$。

::: figure fig:ptid-franklin-exceptions {fig=d2-ptid-franklin-exceptions width=0.7}
两种移动都失败的三个部分的划分只有两个：12 的$5 + 4 + 3$和 15 的$6 + 5 + 4$。斜坡穿过所有行，在最后一格与涂色的底行相接。第一种满足$s = t = r$；第二种满足$s = t + 1$和$t = r$。
:::

::: proposition prop:ptid-franklin-involution (富兰克林对合) {lean="none: a long case analysis on `Nat.Partition`"}
对每个$n \ge 0$，映射$\varphi$是$D_n$上的变号对合。它唯一的不动点：当$n = k(3k - 1)/2$且$k \ge 1$时是$(2k - 1) + \dots + k$，当$n = k(3k + 1)/2$且$k \ge 1$时是划分$2k + \dots + (k + 1)$，当$n = 0$时是$\varnothing$。对其余的$n$，它没有不动点。
:::

::: proof
设$\lambda \in D_n$，满足$s \le t$但不满足$s = t = r$，并设$\mu$是移动 A 的结果。则$s \le r - 1$：若$t < r$成立；若$t = r$，它成立是因为$s \ne r$。所以得到新格的$s$行不含底行。$\mu$的各部分是$\lambda_1 + 1, \dots, \lambda_s + 1, \lambda_{s+1}, \dots, \lambda_{r-1}$。它们互不相同，和为$n$，且$\mu$比$\lambda$少一个部分。

$\mu$的斜坡是$s$。因为$s \le t$，它的前$s$个部分是连续的。若$s < r - 1$，下一个部分是$\lambda_{s+1} \le \lambda_s - 1 = \mu_s - 2$，连续就到此为止。$\mu$的底至少是$\lambda_{r-1} > \lambda_r = s$，所以移动 B 适用于$\mu$，除非$\mu$是第二种例外。那需要$s = r - 1$且底为$r$，但此时底为$\lambda_{r-1} + 1 \ge s + 2 = r + 1$。对$\mu$做移动 B，就是从最大的$s$个部分各去掉一格，再添上部分$s$，得到的正是$\lambda$。所以此时$\varphi(\varphi(\lambda)) = \lambda$。@exr:ptid-franklin-full用同样的方法检查移动 B 的情形。

每种移动都使部分个数改变 1，所以$\varphi$在不计不动点时改变符号。不动点是$\varnothing$和上面的两种例外。对给定的$n$，最多只有一个存在，因为广义五边形数互不相同。
:::

::: proof (五边形数定理的证明)
由@eq:ptid-signed-distinct，$(q; q)_\infty$中$q^n$的系数是$D_n$的带符号和。由@prop:ptid-franklin-involution和@thm:invol-signed-sum，它等于$\varphi$的不动点的带符号计数。当$n = k(3k - 1)/2$或当$n = k(3k + 1)/2$且$k \ge 1$时，这个数为$(-1)^k$；当$n = 0$时，它是 1。在每种情形下，它都是@eq:ptid-pentagonal右端$q^n$的系数。
:::

函数`Franklin`（在`examples/D2/partitions`中）计算底和斜坡，并执行两种移动之一。如果是不动点，第二个结果`false`会报告这一点。

```go file=examples/D2/partitions/partitions.go region=franklin
r := len(lam)
if r == 0 {
    return lam, false
}
s := lam[r-1] // the smallest part
t := 1        // the slope: lam[0], ..., lam[t-1] are consecutive
for t < r && lam[t] == lam[t-1]-1 {
    t++
}
mu := slices.Clone(lam)
switch {
case s <= t && !(t == r && s == r):
    mu = mu[:r-1] // remove the smallest part
    for i := 0; i < s; i++ {
        mu[i]++ // and put one cell on each of the s largest parts
    }
case s > t && !(t == r && s == r+1):
    for i := 0; i < t; i++ {
        mu[i]-- // remove the slope
    }
    mu = append(mu, t) // and make it a new smallest part
default:
    return lam, false
}
```

这些检验对每个$n \le 40$把`Franklin`用于所有各部分互不相同的划分。它们验证$\varphi(\varphi(\lambda)) = \lambda$，验证在不计不动点时部分个数改变 1，并验证不动点正是命题中的那些划分。它们还把带符号的和与乘积的系数相比较。

富兰克林对合是@thm:invol-signed-sum的范例。带符号的因子乘积变成集合上的带符号和，对合抵消掉大多数项，少数不动点给出稀疏的公式。下一节把这一公式变成快速计算$p(n)$的方法。

::: check chk:ptid-pentagonal
1. 列出不超过 40 的广义五边形数，并在@eq:ptid-pentagonal中注明每个数的符号。
2. 将$\varphi$应用于$9 + 8 + 7 + 2$，并将结果应用$\varphi$。
3. 22 的哪个划分在$\varphi$下保持不变？它的符号是什么？
:::
