---
title: 超平面与插值
---

本节用对偶性完成两个具体任务。第一个是把线性方程组的解集描述为若干线性泛函的核的交。第二个是让一个多项式取给定的值，并对它积分。两者都归结为一个事实：$V^{*}$的一个基在$V$中有对偶基。

## 超平面

N2 把通过$\mathbb{R}^n$原点的超平面定义为满足$a \neq 0$的方程$a \cdot x = 0$的解集。用本章的语言来说，它是某个非零线性泛函的核。这个描述在每个向量空间中都可以用。

::: proposition prop:dual-hyperplane (超平面是线性泛函的核)
设$H$是$V$的子空间。则$H$是某个非零泛函的核，当且仅当$H$的余维数为1。两个非零泛函具有相同的核，当且仅当其中一个为另一个的非零倍数。
:::

::: proof
若$\varphi \neq 0$，则$V / \ker \varphi \cong F$，正如@sec:dual-functionals所示，因此$\ker \varphi$的余维数为1。反之，若$V/H$的维数为1，选取一个同构映射$\lambda \colon V/H \to F$。借助商映射$q \colon V \to V/H$，函数$\varphi = \lambda \circ q$非零，其核为$H$。

设$\varphi$和$\psi$非零且具有相同的核$H$，选取$v$满足$\varphi(v) \neq 0$。则$v \notin H$，且$V = H + Fv$，因为$H$的余维数为1。函数$\psi - \frac{\psi(v)}{\varphi(v)} \varphi$在$H$和$v$上为零，因此它恒为零。这里$\psi(v) \neq 0$，因为$v \notin \ker \psi$。
:::

::: lean prop:dual-hyperplane
:::

现在在维数为$n$的空间$V$上取$m$个线性泛函$\varphi_1, \dots, \varphi_m$。齐次方程组的解集为
$$ \varphi_1(v) = 0, \quad \dots, \quad \varphi_m(v) = 0 $$
它是这些核的交，也就是$\varphi_i$的张成空间$U$的公共零点集$Z(U)$。根据@prop:dual-annihilator-match的证明，它的维数是$n - \dim U$。用文字说：每个与前面方程无关的方程，都把维数减少1。是前面方程线性组合的方程，不减少维数。这又是秩-零化度定理，从方程的角度来看。

::: example ex:dual-two-planes (两个平面相交于一条直线)
在$\mathbb{R}^3$中取$\varphi_1 = x - z$和$\varphi_2 = y - z$。它们线性无关，因此方程组$\varphi_1 = \varphi_2 = 0$的解集维数为$3 - 2 = 1$。它是由$(1, 1, 1)$张成的直线，这条直线在两个核中。加入方程$x - y = 0$没有改变任何东西，因为$x - y = \varphi_1 - \varphi_2$。@fig:dual-hyperplanes-meet画出了这两个平面及其交线。
:::

::: figure fig:dual-hyperplanes-meet {fig=a2-dual-hyperplanes-meet width=0.55}
$\varphi_1 = x - z$与$\varphi_2 = y - z$的核是经过$\mathbb{R}^3$原点的两个平面。它们相交于由$(1, 1, 1)$张成的直线，即两个方程的解集。
:::

直线$Z(U)$是$U$的零化子，该平面是$\varphi_1$与$\varphi_2$张成的泛函空间。由于$x - z = (x - y) + (y - z)$，这个$U$就是@ex:dual-annihilator-line的零化子$L^0$，确实有$Z(L^0) = L$。

## 拉格朗日插值作为对偶基

设$\mathcal{P}_n$是$F$上次数不超过$n$的多项式空间，它的维数为$n + 1$。固定$F$中$n + 1$个不同的节点$t_0, \dots, t_n$。求值映射$\operatorname{ev}_{t_0}, \dots, \operatorname{ev}_{t_n}$是$\mathcal{P}_n$上的$n + 1$个线性泛函。如果它们构成$\mathcal{P}_n^{*}$的一个基，那么由@thm:dual-double-dual可知，它们恰好是$\mathcal{P}_n$的某个唯一基的对偶基：这些多项式$l_0, \dots, l_n$满足$l_i(t_j) = \delta_{ij}$。这样的多项式很容易写出：
$$ l_i(x) = \prod_{k \neq i} \frac{x - t_k}{t_i - t_k} . $$ {#eq:dual-lagrange}
这个乘积有$n$个一次因式，因此$l_i$属于$\mathcal{P}_n$。在$x = t_i$处，每个因式的值都是1。在另一个节点$t_j$处，满足$k = j$的那个因式为0。

::: definition def:dual-lagrange-basis (拉格朗日基函数)
$l_0, \dots, l_n$的@eq:dual-lagrange构成$\mathcal{P}_n$在节点$t_0, \dots, t_n$处的**拉格朗日基**。
:::

::: lean def:dual-lagrange-basis
:::

::: proposition prop:dual-lagrange (拉格朗日插值法)
设$t_0, \dots, t_n$是$F$中互不相同的元素。多项式$l_0, \dots, l_n$构成$\mathcal{P}_n$的一组基，求值映射$\operatorname{ev}_{t_0}, \dots, \operatorname{ev}_{t_n}$构成它的对偶基。因此，对$\mathcal{P}_n$中的每个$p$和$\mathcal{P}_n$上的每个线性泛函$\Lambda$，
$$ p = \sum_{i=0}^{n} p(t_i) \, l_i , \qquad \Lambda = \sum_{i=0}^{n} \Lambda(l_i) \, \operatorname{ev}_{t_i} . $$ {#eq:dual-lagrange-expansions}
:::

::: proof
$l_i$线性无关：如果$\sum_i c_i l_i = 0$，在$t_j$处求值，得到$c_j = 0$。它们是$n + 1$维空间中的$n + 1$个线性无关向量，因此构成一组基。等式$\operatorname{ev}_{t_j}(l_i) = l_i(t_j) = \delta_{ij}$说明这些求值构成对偶基。这两个公式是对这组基和对偶基的@eq:dual-expansions。
:::

::: lean prop:dual-lagrange
:::

@eq:dual-lagrange-expansions的第一个公式是 S17 的插值定理（@thm:rft-interpolation），现在对任意域都成立。给定值$y_0, \dots, y_n$，多项式$\sum_i y_i l_i$是$\mathcal{P}_n$中在节点处取这些值的唯一多项式。这里的证明不需要用根来论证唯一性：唯一性就是求值映射的线性无关性。@fig:dual-lagrange-basis展示了节点为0、1、2、3时的拉格朗日基。

::: figure fig:dual-lagrange-basis {fig=a2-dual-lagrange-basis width=0.85}
兰兰为节点 0、1、2、3 构造的$\mathcal{P}_3$的拉格朗日基。三次多项式$l_i$在节点$i$处取值为1，在其余三个节点处取值为0。例如$l_0 = 1 - \frac{11}{6} x + x^2 - \frac{1}{6} x^3$。
:::

该程序通过展开乘积@eq:dual-lagrange来计算每个$l_i$的系数，此过程适用于第一章所述的任一域。每个$l_i$约需$n^2$次域运算。

::: algorithm alg:dual-lagrange (拉格朗日基函数与数值积分权重)
1. 对于$i = 0, \dots, n$
2. | 置$p = 1$和$d = 1$
3. | 对每个$k \neq i$
4. | | 将$p$替换为$p \cdot (x - t_k)$，并将$d$替换为$d \cdot (t_i - t_k)$
5. | 置$l_i = p / d$
6. | 置权重$w_i = \Lambda(l_i)$，使线性泛函$\Lambda$在求值映射下写成
7. 返回 $l_0, \dots, l_n$ 和 $w_0, \dots, w_n$
:::

```go file=examples/A2/dual/dual.go region=lagrange
for i := 0; i < n; i++ {
    p := []E{f.One()} // the product of (x - t_k) over k != i
    den := f.One()    // the product of (t_i - t_k) over k != i
    for k := 0; k < n; k++ {
        if k == i {
            continue
        }
        q := make([]E, len(p)+1)
        for j := range q {
            q[j] = f.Zero()
        }
        for j, c := range p { // q = p * (x - t_k)
            q[j+1] = f.Add(q[j+1], c)
            q[j] = f.Add(q[j], f.Neg(f.Mul(t[k], c)))
        }
        p = q
        den = f.Mul(den, f.Add(t[i], f.Neg(t[k])))
    }
    inv := f.Inv(den) // nonzero, since the nodes are distinct
    for j := range p {
        p[j] = f.Mul(inv, p[j])
    }
    l[i] = p
}
```

## 数值积分规则

第二个公式@eq:dual-lagrange-expansions说明，$\mathcal{P}_n$上的每一个泛函都是节点处取值的组合。取$\Lambda$为$[a, b]$上的实系数多项式积分，则
$$ \int_a^b p(x) \, dx = \sum_{i=0}^{n} w_i \, p(t_i) , \qquad w_i = \int_a^b l_i(x) \, dx , $$ {#eq:dual-quadrature}
对每一个次数不超过$n$的$p$都成立。这种形式的公式称为求积公式。权重$w_i$是积分在求值映射的对偶基中的坐标，因此它们存在且唯一。

::: example ex:dual-simpson (辛普森法则)
取$[a, b] = [0, 1]$和节点$0, \frac12, 1$。那么$l_0 = 2(x - \frac12)(x - 1)$、$l_1 = -4x(x - 1)$和$l_2 = 2x(x - \frac12)$。它们的积分是
$$ w_0 = 2 \Big( \frac13 - \frac34 + \frac12 \Big) = \frac16 , \qquad w_1 = -4 \Big( \frac13 - \frac12 \Big) = \frac23 , \qquad w_2 = \frac16 , $$
最后由对称性可知。所以
$$ \int_0^1 p(x) \, dx = \frac{p(0) + 4p(\frac12) + p(1)}{6} $$
对每一个次数不超过2的$p$都成立。这就是 N1 的辛普森法则。@fig:dual-simpson表明它在三次多项式上也是精确的。
:::

这个法则在三次多项式上也是精确的，对偶性可以清楚地说明原因。三次多项式$c(x) = x(x - \frac12)(x - 1)$在三个节点处都为0，因此该法则对它给出0。它的积分也是$\frac14 - \frac12 + \frac14 = 0$。次数不超过2的多项式与$c$一起张成$\mathcal{P}_3$，而且法则两边都是线性的。因此，该法则在$\mathcal{P}_3$上是精确的。它在$x^4$上失效：法则给出$\frac{0 + 4/16 + 1}{6} = \frac{5}{24}$，而积分是$\frac15$。

::: figure fig:dual-simpson {fig=a2-dual-simpson width=0.8}
一个立方函数$g = \frac12 + 3x - 6x^2 + \frac72 x^3$和一条抛物线$p$在$g$处与之相吻合，于$0$、$\frac12$和$1$处相交。差值$g - p$是$x(x - \frac12)(x - 1)$的倍数，其在$[0, 1]$上的积分等于0。因此，阴影部分在$g$下的面积等于在$p$下的面积，辛普森法则对两者都成立。
:::

图中对一条三次多项式展示了这一点。Go 程序包的测试检查权重$\frac16, \frac23, \frac16$、在$1, x, x^2, x^3$上的精确性，以及在$x^4$处取值$\frac{5}{24}$，全部用精确的有理数运算。

::: pitfall pit:dual-equal-nodes (更多的节点并不总是有帮助。)
对任意$n + 1$个不同的节点，@eq:dual-quadrature在$\mathcal{P}_n$上都是精确的。人们很容易想取很多等距节点。当$n$很大时，有些权重会变成很大的负数，此时$p(t_i)$中的舍入误差就会被乘以很大的数。实际使用的法则会在许多小区间上少取节点，或者精心选择节点，比如某道三级练习中的高斯求积法则。
:::

::: check chk:dual-interpolation
1. 求节点 0 和 1 的拉格朗日基函数 $\mathcal{P}_1$，并用该基表示 $p(x) = 3 + 5x$。
2. 将函数$p \mapsto p(2)$在$\mathcal{P}_1$上的表达式表示为$\operatorname{ev}_0$与$\operatorname{ev}_1$的组合。
3. 求使规则$\int_0^1 p = w_0 p(0) + w_1 p(1)$在$\mathcal{P}_1$上精确的权重。它属于N1中的哪个规则？
:::
