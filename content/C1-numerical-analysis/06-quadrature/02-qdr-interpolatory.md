---
title: 插值型求积公式
---

N1 通过对穿过$f$各值的直线和抛物线求积分，得到了梯形法则和辛普森法则。这个想法可以推广到任意多个点：把$f$替换为它的插值多项式，再精确地积分该多项式。

## 求积公式及其精确度

设$I(f) = \int_a^b f(x) \, dx$。$n$个节点的求积公式是如下形式的公式
$$ Q_n(f) = \sum_{j = 1}^{n} w_j \, f(x_j) $$ {#eq:qdr-rule}
其中节点$x_j \in [a, b]$互不相同，权重$w_j$为实数。其误差为$E(f) = I(f) - Q_n(f)$。$I$和$Q_n$都关于$f$是线性的，所以$E$也是线性的。

::: definition def:qdr-degree-exactness (精确度)
如果$Q_n(f) = I(f)$，就称公式$Q_n$对$f$精确成立。$Q_n$的**精确度**是满足以下条件的最大$d$：$Q_n$对所有次数不超过$d$的多项式都精确成立。
:::

::: lean def:qdr-degree-exactness
:::

由线性性，精确度至少为$d$当且仅当$Q_n$对$1, x, \dots, x^{d}$精确成立。梯形法则$\frac{b - a}{2}(f(a) + f(b))$对$1$和$x$精确成立，但对$x^{2}$不精确，所以它的精确度为1。正如N1所示（@eq:num-simpson-panel），辛普森法则的精确度为3。反例：公式$f(0) + f(1)$在$[0, 1]$上，对$f = 1$给出$2$，所以它没有精确度。

给定节点后，使精确度尽可能高的权重来自插值。设$\ell_j$为这些节点的拉格朗日基多项式，满足$\ell_j(x_i) = \delta_{ij}$，并设$p = \sum_j f(x_j) \ell_j$为次数不超过$n - 1$的插值多项式。则
$$ \int_a^b p(x) \, dx = \sum_{j = 1}^{n} f(x_j) \int_a^b \ell_j(x) \, dx . $$
权重取$w_j = \int_a^b \ell_j$的公式，就是这些节点的插值型求积公式。

::: proposition prop:qdr-interpolatory (插值型求积公式)
一个含$n$个互不相同节点的求积公式，精确度至少为$n - 1$，当且仅当它的权重为$w_j = \int_a^b \ell_j(x) \, dx$。
:::

::: proof
若精确度至少为$n - 1$，则对该公式作用以$\ell_j$，它的次数为$n - 1$：$\int_a^b \ell_j = Q_n(\ell_j) = \sum_i w_i \ell_j(x_i) = w_j$。反过来，设$w_j = \int \ell_j$，并设$q$的次数不超过$n - 1$。则$q = \sum_j q(x_j) \ell_j$，因为两边在$n$个节点处都与$q$插值相等，所以$Q_n(q) = \sum_j q(x_j) \int \ell_j = \int q$。
:::

::: lean prop:qdr-interpolatory
:::

插值型求积公式的误差由插值误差得到，@thm:itp-error：如果$f \in C^{n}[a, b]$且$\lvert f^{(n)} \rvert \le M_n$，则
$$ \lvert E(f) \rvert = \Bigl\lvert \int_a^b (f - p) \Bigr\rvert \le \frac{M_n}{n!} \int_a^b \lvert \ell(x) \rvert \, dx , $$ {#eq:qdr-interpolatory-error}
其中$\ell(x) = \prod_j (x - x_j)$是@def:itp-node-polynomial给出的节点多项式。@sec:qdr-peano给出了更尖锐的常数。

## 牛顿-柯特斯公式

::: definition def:qdr-newton-cotes (牛顿-柯特斯公式)
设$n \ge 1$且$h = (b - a)/n$。含$n + 1$个节点的闭**牛顿-柯特斯公式**，是以等距节点$a + jh$，$j = 0, \dots, n$为节点的插值型求积公式。含$n - 1$个节点的开牛顿-柯特斯公式，是以内部节点$a + jh$，$j = 1, \dots, n - 1$为节点的插值型求积公式。
:::

::: lean def:qdr-newton-cotes
:::

做代换$x = a + th$可知，闭公式的权重为$h \alpha_j$，其中数$\alpha_j$只依赖于$n$。它们满足矩方程$\sum_{j = 0}^{n} \alpha_j \, j^{k} = n^{k + 1}/(k + 1)$，其中$k = 0, \dots, n$。Go 程序用`math/big`建立这些方程的精确有理数形式，并用消元法求解，所以权重以分数形式给出：

```go file=examples/C1/quad/quad.go region=newton-cotes
m := n + 1
A := make([][]*big.Rat, m) // the rows k = 0, ..., n of the system, with the right side in column m
for k := range A {
    A[k] = make([]*big.Rat, m+1)
    for j := 0; j < m; j++ {
        A[k][j] = new(big.Rat).SetInt(new(big.Int).Exp(big.NewInt(int64(j)), big.NewInt(int64(k)), nil))
    }
    nk := new(big.Int).Exp(big.NewInt(int64(n)), big.NewInt(int64(k+1)), nil)
    A[k][m] = new(big.Rat).SetFrac(nk, big.NewInt(int64(k+1)))
}
```

前几个公式是：

| $n$ | $\alpha_0, \dots, \alpha_n$ | 名称 | 精确度 |
| --- | --- | --- | --- |
| 1 | $\frac{1}{2}, \frac{1}{2}$ | 梯形 | 1 |
| 2 | $\frac{1}{3}, \frac{4}{3}, \frac{1}{3}$ | 辛普森 | 3 |
| 3 | $\frac{3}{8}, \frac{9}{8}, \frac{9}{8}, \frac{3}{8}$ | 辛普森的$\frac{3}{8}$公式 | 3 |
| 4 | $\frac{14}{45}, \frac{64}{45}, \frac{8}{15}, \frac{64}{45}, \frac{14}{45}$ | 布尔 | 5 |

次数对于奇数$n$为$n$，对于偶数$n + 1$为$n$。该规则关于$[a, b]$的中点$c$对称，因此对于偶数$n$，它对奇函数$(x - c)^{n + 1}$给出0，与积分结果一致。具有三个节点的辛普森法则的次数与具有四个节点的$\frac{3}{8}$法则相同，因此采用偶数规则。最简单的开区间法则为中点法则$(b - a) f(\frac{a + b}{2})$，其形式为$n = 2$。

## 负权重

@fig:qdr-newton-cotes-weights给出了$n = 2, \dots, 12$时的权重。在$n = 7$以内，权重都是正的。当$n = 8$时，有三个权重为负，即$\alpha_2 = \alpha_6 = -\frac{3712}{14175}$和$\alpha_4 = -\frac{3632}{2835}$；从$n = 10$起，权重正负交替，且不断增大。

::: figure fig:qdr-newton-cotes-weights {fig=c1-qdr-newton-cotes-weights width=0.95}
闭牛顿－柯特斯公式在$[0, 1]$上的权重$\alpha_j/n$，其中$n = 2$到$12$，以条形画在节点$j/n$处；每一行的权重之和为1。负权重用强调色标出。负权重首次出现在$n = 8$时；在$n = 12$时，最大的权重约为$\pm 1.4$，所以它们的绝对值之和为$7.5$。
:::

为什么负权重有害？如果每个值$f(x_j)$都带有误差$\varepsilon_j$，且$\lvert \varepsilon_j \rvert \le \varepsilon$（来自舍入或测量），则该公式的结果改变$\sum_j w_j \varepsilon_j$，它最大可达$\varepsilon \sum_j \lvert w_j \rvert$。权重为正时，$\sum_j \lvert w_j \rvert = \sum_j w_j = b - a$，这是可能的最小值。当$n = 12$时，这个因子为$7.5 (b - a)$，并随$n$呈指数增长[@davis1984]。同一个和在光滑$f$的误差中也会出现：如果$q$是任意次数不超过该公式精确度$d$的多项式，则
$$ \lvert E(f) \rvert = \lvert E(f - q) \rvert \le \Bigl( b - a + \sum_j \lvert w_j \rvert \Bigr) \max_{[a, b]} \lvert f - q \rvert . $$ {#eq:qdr-lebesgue-bound}
权重大时，好的多项式逼近并不能保证误差小。对$[-1, 1]$上的龙格函数$1/(1 + 25 x^{2})$，闭牛顿－柯特斯公式在$n = 2, 4, 8, 12, 16, 20$时得到的差值$Q - I$依次为$0.81$、$-0.075$、$-0.25$、$-0.61$、$-1.8$和$-5.9$。这些公式会发散，如同第三章中等距插值多项式一样。

解决办法是保持精确度低，并使用多个小区间。N1 的复合公式，即梯形法则$T_n$和辛普森法则$S_n$，在$n$个小区间上各用一个低精确度公式。它们的权重都是正的，误差分别按$h^{2}$和$h^{4}$减小。@sec:qdr-euler-maclaurin说明了如何在不增加新权重的情况下提高梯形公式的阶数。@sec:qdr-gauss说明了如何通过移动节点，在保持所有权重为正的同时提高单个公式的精确度。

::: pitfall pit:qdr-high-order-newton-cotes
对于$n = 10$，牛顿–柯特斯权重表看似在辛普森法则的基础上有所进步，因为它的次数达到11。但在实际应用中，该法则会放大舍入误差和数据误差；对于龙格函数这类函数，它并不收敛。应使用低次复合法则，或使用所有高斯–克伦肖–柯蒂斯法则，它们的权重全为正。
:::

::: check chk:qdr-interpolatory
1. 利用矩方程求闭合法则（$n = 3$）的权重$\alpha_0, \alpha_1, \alpha_2, \alpha_3$。
2. 证明：对每一个次数至少为 0 的规则，都有 $\sum_j w_j = b - a$。
3. $f$的取值带有至多为$10^{-10}$的误差。请估计由此产生的误差：对于$[0, 1]$上$n = 12$的闭合法则，以及辛普森法则。
:::
