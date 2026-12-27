---
title: 用计算机证明性质 (T)
---

群环中一个方程证明了性质 (T)，计算机可以寻找它的解。

## 群环中的一个方程

设$S$是$G$的有限对称生成集，且$1 \notin S$。群环$\mathbb{R}[G]$由具有实系数的有限和$\xi = \sum_g \xi_g\,g$组成。设$\xi^* = \sum_g \xi_g\,g^{-1}$，则$(\xi\eta)^* = \eta^*\xi^*$。*平方和*是形如$\xi_1^*\xi_1 + \dots + \xi_n^*\xi_n$的元素。$S$的*拉普拉斯元素*是
$$ \Delta = |S| - \sum_{s \in S} s = \frac12 \sum_{s \in S} (1 - s)^*(1 - s) , $$ {#eq:kazh-laplace}
因为$(1 - s)^*(1 - s) = 2 - s - s^{-1}$。本节中我们不除以$|S|$，所以$\Delta$是第三章算子的$|S|$倍。

一个酉表示$\pi$为每个$\xi$给出一个算子$\pi(\xi) = \sum_g \xi_g\,\pi(g)$。那么$\pi(\xi^*)$是$\pi(\xi)$的伴随算子，且$\langle \pi(\xi^*\xi)v, v \rangle = \|\pi(\xi)v\|^2 \geq 0$。因此平方和得到一个正算子。

::: proposition prop:kazh-ozawa (由平方和得到性质 (T))
设$\varepsilon > 0$。若$\Delta^2 - \varepsilon\Delta$是$\mathbb{R}[G]$中的平方和，则$\big( S, \sqrt{2\varepsilon/|S|} \big)$是$G$的 Kazhdan 对。
:::

::: proof
设$\pi$是一个酉表示，且$T = \pi(\Delta)$。由@eq:kazh-laplace
$$ \langle Tv, v \rangle = \frac12 \sum_{s \in S} \|\pi(s)v - v\|^2 . $$
所以$T$是一个正算子，其核是固定向量的空间。假设给出$\|Tv\|^2 - \varepsilon\langle Tv, v \rangle \geq 0$对所有$v$成立。若没有向量$\neq 0$是固定的，则$\ker T = 0$，而@lem:kazh-gap说明
$$ \varepsilon\|v\|^2 \leq \langle Tv, v \rangle \leq \frac{|S|}{2} \max_{s \in S} \|\pi(s)v - v\|^2 \qquad \text{for all } v . $$
所以存在某个$s \in S$使$v$移动至少$\sqrt{2\varepsilon/|S|}\,\|v\|$。
:::

Ozawa 证明了逆命题：每个具有性质 (T) 的群都存在这样的方程。若$\varepsilon$是有理数且小于$\Delta$在所有表示中的间隔，那么甚至存在平方和$\sum r_i\,\xi_i^*\xi_i$，其中$r_i > 0$，且$\xi_i$的系数是有理数[@ozawa2016]。所以性质 (T) 总有一个只含有限多个数的证明。

::: example ex:kazh-integers-squares (整数群没有方程)
设$G = \mathbb{Z}$和$S = \{ 1, -1 \}$。在特征$k \mapsto e^{ik\theta}$下，元素$\Delta$是数$x = 2 - 2\cos\theta$，而$\Delta^2 - \varepsilon\Delta$是$x^2 - \varepsilon x$。对$0 < x < \varepsilon$，这是负数（@fig:kazh-squares），但平方和在每个特征下都是$\geq 0$。所以对任何$\varepsilon > 0$都不存在方程。
:::

::: figure fig:kazh-squares {fig=g17-kazh-squares width=0.85}
$\Delta^2 - \varepsilon\Delta$在$\mathbb{Z}$的特征处取值为$\varepsilon = 1$。在$0 < |\theta| < \frac\pi3$时为负。对于更小的$\varepsilon$，负的部分会变小，但不会消失。
:::

对于群@ex:kazh-seven，@thm:kazh-zuk证明中的计算可以在群环中进行，不需要搜索。把$\lambda_1$换成$\lambda = \frac{28}{53} < \lambda_1$，就说明$\Delta^2 - \frac32\Delta$是平方和，且系数是精确分数。

## 从近似数到证明

我们怎样找到这样的方程？取一个有限集$E \subseteq G$，例如球$B(2)$。由元素$\xi_i$作成的平方和，其系数只在$E$上，就是这些元素
$$ \sum_{g, h \in E} P_{gh}\,g^{-1}h \qquad \text{with a positive semidefinite matrix } P . $$
所以我们要找一个矩阵$P \geq 0$和一个大的$\varepsilon$，使得对每个$x \in G$，满足$g^{-1}h = x$的$P_{gh}$之和等于$x$在$\Delta^2 - \varepsilon\Delta$中的系数。在线性方程和条件$P \geq 0$下，让一个线性函数尽可能大，是一个*半定规划*问题。求解软件给出浮点数，方程只在很小的误差内成立。下面的结果把这个误差变成对$\varepsilon$的微小损失。

::: proposition prop:kazh-rounding (允许有误差)
设$b \in \mathbb{R}[G]$满足$b = b^*$和$\sum_g b_g = 0$，并设$R = \sum_g |b_g|\,|g|_S^2$。则$b + R\Delta$是平方和。

所以若$\Delta^2 - \varepsilon\Delta = \sum_i \xi_i^*\xi_i + b$，则$\Delta^2 - (\varepsilon - R)\Delta$是平方和。
:::

::: proof
*一个元素。*设$g = s_1 \cdots s_n$，其中$n = |g|_S$和$s_j \in S$。令$a_j = s_1 \cdots s_{j-1}(1 - s_j)$。所有$a_j$的和为$1 - g$，且$a_j^*a_j = (1 - s_j)^*(1 - s_j)$。恒等式
$$ n \sum_j a_j^*a_j - \Big( \sum_j a_j \Big)^* \Big( \sum_j a_j \Big) = \sum_{i < j} (a_i - a_j)^*(a_i - a_j) $$
说明$n \sum_j (1 - s_j)^*(1 - s_j) - (1 - g)^*(1 - g)$是平方和。对于每一个$s \in S$，元素$2\Delta - (1 - s)^*(1 - s)$由@eq:kazh-laplace是平方和。因此$2n^2\Delta - (1 - g)^*(1 - g)$也是平方和。

*所有元素。*因为$b = b^*$且$b_g$的和为$0$，
$$ b = \frac12 \sum_g b_g(g + g^{-1} - 2) = -\frac12 \sum_g b_g(1 - g)^*(1 - g) . $$
我们加上$\frac12\sum_g |b_g|(1 - g)^*(1 - g)$，得到平方和。由第一步，$R\Delta$减去这最后一个平方和也是平方和。第二个结论立刻成立。
:::

所以计算机证明分两部分。搜索可能不精确，不需要任何人相信它。检验是有限次分数计算：把$\xi_i$四舍五入，精确计算$b$和$R$。若$\varepsilon - R > 0$，则该群具有性质 (T)。对有限群不需要半定规划，因为只要$\varepsilon$不超过$\Delta$的最小正特征值，$\Delta^2 - \varepsilon\Delta$就在群环中有平方根。

::: algorithm alg:kazh-squares (带四舍五入的平方和)
输入：有限群及其$S$，一个小于$\Delta$的最小正特征值的有理数$\varepsilon$，一个分母$D$。输出：系数为有理数的元素$\xi = \xi^*$和一个数$\varepsilon'$，使得$\Delta^2 - \varepsilon'\Delta$是$\xi^*\xi$加一个平方和。

1. 用浮点数计算乘以$\Delta^2 - \varepsilon\Delta$的矩阵的特征值和特征向量。特征值的平方根给出群环中的近似平方根$q$。
2. 将$\frac12(q_g + q_{g^{-1}})$四舍五入为$\frac1D$的倍数$\xi_g$。改变$\xi_1$，使$\xi_g$的和为$0$。
3. 用精确分数计算$b = \Delta^2 - \varepsilon\Delta - \xi^2$和$R = \sum_g |b_g||g|_S^2$。
4. 返回$\xi$和$\varepsilon' = \varepsilon - R$。
:::

在第 3 步中，$b_g$的和为$0$，因为$\Delta$和$\xi$的系数之和为$0$。在@exr:kazh-frobenius中使用有$21$个元素的群的算法。

```go file=examples/G17/property_t/squares.go region=squares
// Certificate takes a floating point candidate q for the square root of
// D^2 - eps D, where D is the Laplacian. It rounds q to an element r with
// denominator d, and returns r and a number e such that D^2 - e D is a sum of
// squares. All steps after the rounding are exact.
func (g *Group) Certificate(eps *big.Rat, q []float64, d int64) (Element, *big.Rat) {
    r, sum := g.zero(), new(big.Rat)
    for x, y := range g.Inv {
        r[x] = big.NewRat(int64(math.Round((q[x]+q[y])/2*float64(d))), d)
        sum.Add(sum, r[x])
    }
    r[0].Sub(r[0], sum) // now the sum of the coefficients is 0

    lap, minus := g.Laplacian(), big.NewRat(-1, 1)
    c := Combine(g.Product(lap, lap), new(big.Rat).Neg(eps), lap)
    b := Combine(c, minus, g.Product(r, r)) // the residual
    loss := new(big.Rat)
    for x := range b {
        n := big.NewRat(int64(g.Len[x]*g.Len[x]), 1)
        loss.Add(loss, n.Mul(n, new(big.Rat).Abs(b[x])))
    }
    return r, new(big.Rat).Sub(eps, loss)
}
```

## 计算机得到了什么

Netzer 和 Thom 最先使用这个方法。他们找到了$SL(3, \mathbb{Z})$的方程，其中对$12$个初等矩阵及其逆取$\varepsilon = \frac16$[@netzerthom2015]。Kaluba 和 Nowak 把它改进为$\varepsilon = 0.5405$[@kalubanowak2018]。

接着出现了没有其他已知证明的群，即自由群自同构群$\operatorname{Aut}(F_n)$。

- 对$n = 5$，Kaluba、Nowak 和 Ozawa 用计算机证明了$\operatorname{Aut}(F_5)$具有性质 (T)[@kalubanowakozawa2019]。
- 对$n \geq 6$，Kaluba、Kielak 和 Nowak 证明了它[@kalubakielaknowak2021]。计算机找到的一个方程，给出了所有这些$n$的方程。
- 对$n = 4$，Nitsche 有一篇预印本，给出了计算机证明[@nitsche2020]。对所有大的$n$，他后来给出了不用计算机的证明[@nitsche2026]。
- 对$n = 2$和$n = 3$，该群不具有这个性质。对$n = 2$，它有商群$GL(2, \mathbb{Z})$，其中包含指数为$2$的$SL(2, \mathbb{Z})$。对$n = 3$，它有一个有限指数的子群，并有一个满同态到$\mathbb{Z}$[@grunewaldlubotzky2009]。

最后一行用到：性质 (T) 传给有限指数的子群（@exr:kazh-index）。

::: check chk:kazh-computer
1. 对$G = \mathbb{Z}/2$和$S = \{ s \}$计算$\Delta^2$。对哪些$\varepsilon$，$\Delta^2 - \varepsilon\Delta$是平方和？
2. 为什么在@prop:kazh-rounding中误差$b$的系数之和必须是$0$？
3. 误差满足$|b_g| \leq 10^{-6}$，并且在有$10000$个元素的球$B(4)$外为$0$。最多损失多少$\varepsilon$？
:::
