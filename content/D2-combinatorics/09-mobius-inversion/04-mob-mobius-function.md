---
title: 莫比乌斯函数
---

ζ 函数在对角线上的值是 1，所以@thm:mob-incidence-inverse保证它有逆。这个逆就是莫比乌斯函数。它能把对某点下方元素的求和反演回去，并且对偏序集的乘积具有乘法性质。用乘积法则，我们可以求出它在布尔格上的值，容斥原理也随之得出。

## 递推

::: definition def:mob-mobius (莫比乌斯函数)
设$P$为局部有限的偏序集。**偏序集$P$的莫比乌斯函数**是其 ζ 函数在$I(P)$中的逆$\mu = \zeta^{-1}$。
:::

::: lean def:mob-mobius
:::

::: proposition prop:mob-recursion ($\mu$的递推公式)
设$P$为局部有限的偏序集。则对每个$s$，有$\mu(s, s) = 1$；而对$s < t$，
$$ \mu(s, t) = -\sum_{s \le u < t} \mu(s, u) = -\sum_{s < u \le t} \mu(u, t) . $$ {#eq:mob-recursion}
特别地，当$t$覆盖$s$时，有$\mu(s, t) = -1$。
:::

::: proof
方程$\mu \zeta = \delta$说明，$\sum_{s \le u \le t} \mu(s, u)$在$s = t$时等于 1，在$s < t$时等于 0。把$u = t$这一项移到另一边，就得到第一种形式。方程$\zeta \mu = \delta$同样给出第二种形式。如果$t$覆盖$s$，第一个和式就只有一项$\mu(s, s) = 1$。
:::

::: lean prop:mob-recursion
:::

第一种形式确定$s$的值，并逐步向上经过它上方的元素。每个值$\mu(s, t)$都等于在$t$下方已求出的各值之和的相反数，如@fig:mob-recursion所示。值$\mu(s, t)$只取决于作为偏序集的区间$[s, t]$，因为递推始终不会离开这个区间。所以，两个同构区间的两端$\mu$值相同。

::: figure fig:mob-recursion {fig=d2-mob-recursion width=0.8}
六元偏序集上的值$\mu(\hat{0}, t)$，自下而上分三步求出。每个值等于$t$下方彩色区域中各值之和的相反数。原子$a, b, c$的值是$-1$。元素$d$在$a$和$b$之上，其值是$-(1 - 1 - 1) = 1$。顶端元素的值是$-(1 - 3 + 1) = 1$。
:::

在链$C_n$上，区间$[i, j]$是含$j - i + 1$个元素的链。递推依次给出$\mu(i, i) = 1$、$\mu(i, i + 1) = -1$，然后对$j \ge i + 2$得到$\mu(i, j) = -(1 - 1) = 0$。在数$0, 1, 2, \dots$上，$\zeta$的逆就是做差：若$g(n) = \sum_{k \le n} f(k)$，则$f(n) = g(n) - g(n - 1)$。

对于有限偏序集，这个递推就是一个算法。它的循环遍历$u$时，只访问列表中排在$t$之前的元素；这张列表把每个元素都排在它下方的元素之后。

::: algorithm alg:mob-mobius (有限偏序集的莫比乌斯函数)
1. 输入：一个以$s_1, \dots, s_N$为元素的偏序集，列出的顺序满足：若$s_i < s_j$，则$i < j$
2. 对于$i = 1, \dots, N$：
3. | $\mu(s_i, s_i) \gets 1$
4. | 对于满足$s_i < s_j$的$j = i + 1, \dots, N$：
5. | | 令$\mu(s_i, s_j) \gets -\sum \mu(s_i, s_k)$，其中求和遍历满足$i \le k < j$且$s_i \le s_k \le s_j$的所有$k$
6. 返回各值$\mu(s_i, s_j)$
:::

这个算法最多需要$N^3$次比较和加法。在`examples/D2/poset`中，偏序集由关系$s \le t$的矩阵表示，各元素按这样的顺序列出；主循环做如下操作：

```go file=examples/D2/poset/poset.go region=mobius
for s := 0; s < p.N; s++ {
    mu[s][s] = 1
    for t := s + 1; t < p.N; t++ {
        if !p.Leq[s][t] {
            continue
        }
        var sum int64
        for u := s; u < t; u++ {
            if p.Leq[s][u] && p.Leq[u][t] {
                sum += mu[s][u]
            }
        }
        mu[s][t] = -sum
    }
}
```

## 莫比乌斯反演

一个定义在偏序集元素上的函数$f$，把$f$在每个点下方的元素上求和，得到一个新函数$g$。如果已知$g$，就可以莫比乌斯函数还原出$f$。

::: theorem thm:mob-inversion-below (从下方的莫比乌斯反演) {lean="none: this library has only one direction, for posets with a least element"}
设$P$为一个偏序集，其中每个集合$\{s : s \le t\}$都是有限集，且设$f, g : P \to \mathbb{Q}$。则
$$ g(t) = \sum_{s \le t} f(s) \text{ for all } t \in P \quad \text{if and only if} \quad f(t) = \sum_{s \le t} g(s) \, \mu(s, t) \text{ for all } t \in P . $$ {#eq:mob-inversion-below}
:::

::: proof
给定函数$h : P \to \mathbb{Q}$和$\alpha \in I(P)$，令$h \alpha$为函数$t \mapsto \sum_{s \le t} h(s) \, \alpha(s, t)$。这个和是有限的。对$\alpha, \beta \in I(P)$，$(h \alpha) \beta$和$h (\alpha \beta)$在$t$处都给出$h(s) \, \alpha(s, u) \, \beta(u, t)$关于$s \le u \le t$的和，所以二者相等。另外，$h \delta = h$。

@eq:mob-inversion-below的左边是$g = f \zeta$，右边是$f = g \mu$。如果$g = f \zeta$，则$g \mu = f (\zeta \mu) = f \delta = f$。如果$f = g \mu$，则$f \zeta = g (\mu \zeta) = g$。
:::

::: theorem thm:mob-inversion-above (从上方的莫比乌斯反演) {lean="none: this library has only one direction, for posets with a greatest element"}
设$P$为一个偏序集，其中每个集合$\{t : t \ge s\}$都是有限集，且设$f, g : P \to \mathbb{Q}$。则
$$ g(s) = \sum_{t \ge s} f(t) \text{ for all } s \in P \quad \text{if and only if} \quad f(s) = \sum_{t \ge s} \mu(s, t) \, g(t) \text{ for all } s \in P . $$ {#eq:mob-inversion-above}
:::

::: proof
设$\alpha h$为函数$s \mapsto \sum_{t \ge s} \alpha(s, t) \, h(t)$。同前面一样，$\beta (\alpha h) = (\beta \alpha) h$。左边是$g = \zeta f$，右边是$f = \mu g$；两边可用$\mu \zeta = \zeta \mu = \delta$互相推出。
:::

两个定理合起来就是**偏序集上的莫比乌斯反演**。在有限偏序集中，两个有限性条件都成立。在数$0, 1, 2, \dots$上取链的$\mu$，@eq:mob-inversion-below说的是：和$g(n) = f(0) + \dots + f(n)$的差分为$f(n) = g(n) - g(n - 1)$。

## 乘积

::: theorem thm:mob-product (乘积定理)
设$P$和$Q$为局部有限偏序集。$P \times Q$的莫比乌斯函数是
$$ \mu_{P \times Q}\bigl( (s, s'), (t, t') \bigr) = \mu_P(s, t) \, \mu_Q(s', t') . $$
:::

::: proof
设$\nu$为右边的函数。由@eq:mob-recursion的第一种形式，只需证明：当$(s, s') = (t, t')$时，$\nu((s, s'), (u, u'))$在$(u, u') \in [(s, s'), (t, t')]$上的和为 1，否则为 0。该区间是$[s, t] \times [s', t']$，所以这个和为
$$ \Bigl( \sum_{s \le u \le t} \mu_P(s, u) \Bigr) \Bigl( \sum_{s' \le u' \le t'} \mu_Q(s', u') \Bigr) = \delta(s, t) \, \delta(s', t') , $$
当$s = t$且$s' = t'$时，它恰好等于 1。
:::

::: lean thm:mob-product
:::

由归纳法，该定理对多个偏序集的乘积也成立。知道$\mu$在链上的取值，就能得到每个链乘积上的$\mu$。@fig:mob-product显示了在$C_3 \times C_2$上的取值。

::: figure fig:mob-product {fig=d2-mob-product width=0.55}
用网格表示乘积$C_3 \times C_2$，各点的值为$\mu((0, 0), (i, j)) = \mu(0, i) \, \mu(0, j)$。只有正方形$[(0, 0), (1, 1)]$的四个彩色点取值不为 0，正负号像棋盘一样交替。这个网格也是除数格$D_{72}$，其中$72 = 2^3 \cdot 3^2$。
:::

## 布尔格与容斥原理

::: theorem thm:mob-boolean ($B_n$的莫比乌斯函数)
对于有限集的子集$S \subseteq T$，有$\mu(S, T) = (-1)^{\lvert T \setminus S \rvert}$。
:::

::: proof
由@ex:mob-divisors-product可知，布尔格$B_n$是$n$个$C_1$的乘积，而$S$是它的零一向量。在每一坐标中，$\mu_{C_1}$为1当且仅当两个集合相等，$-1$为1当$T$包含该元素而$S$不包含。由@thm:mob-product知，$\mu(S, T)$是这些$n$个数的乘积。
:::

::: lean thm:mob-boolean
:::

::: proposition prop:mob-inclusion-exclusion (莫比乌斯反演的容斥原理)
设$A_1, \dots, A_n$是有限集$U$的子集。对每个$J \subseteq [n]$，令$A_J$为满足$i \in J$的$A_i$的交，并约定$A_\varnothing = U$。则
$$ \Bigl\lvert U \setminus \bigcup_{i=1}^{n} A_i \Bigr\rvert = \sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \, \lvert A_J \rvert . $$
:::

::: proof
对每个$x \in U$，令$M(x)$为满足$x \in A_i$的$i$组成的集合。对每个$J \subseteq [n]$，令$f(J)$为满足$M(x) = J$的$x$的个数。一个元素$x$属于$A_J$当且仅当$J \subseteq M(x)$，所以$g(J) = \lvert A_J \rvert$就是$f(K)$在$K \supseteq J$上的和。在$B_n$中由@thm:mob-inversion-above和@thm:mob-boolean可得，
$$ f(J) = \sum_{K \supseteq J} (-1)^{\lvert K \setminus J \rvert} \, \lvert A_K \rvert . $$
对于$J = \varnothing$，左边计算了不属于任何$A_i$的元素个数。
:::

::: lean prop:mob-inclusion-exclusion
:::

这就是 D1 中的@thm:inclusion-exclusion。证明还给出了更多信息：恰好具有$J$中那些性质的元素有多少个。取$B_N$的形式，在$g(T) = \sum_{S \subseteq T} f(S)$中令$f(S) = a_{\lvert S \rvert}$，并令$g(T) = b_{\lvert T \rvert}$。然后由@thm:mob-inversion-below和@thm:mob-boolean得到第一章的二项反演：若对$n \le N$有$b_n = \sum_k \binom{n}{k} a_k$，则对$n \le N$有$a_n = \sum_k (-1)^{n-k} \binom{n}{k} b_k$。

::: check chk:mob-mobius
1. 用@eq:mob-recursion计算具有$\hat{0}$、三个原子和$\hat{1}$的偏序集的$\mu(\hat{0}, \hat{1})$。
2. 用@thm:mob-product求$C_1 \times C_1 \times C_1$中的$\mu((0, 0, 0), (1, 1, 1))$，并与@thm:mob-boolean比较。
3. 定义在$[3]$的子集上的函数满足$g(J) = \sum_{K \subseteq J} f(K)$和$g(J) = 2^{\lvert J \rvert}$。用@thm:mob-inversion-below求$f(\{1, 2, 3\})$。
:::
