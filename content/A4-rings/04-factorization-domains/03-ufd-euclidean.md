---
title: 欧几里得域
---

F1 用带余除法在$\mathbb{Z}$中证明了唯一分解：除法给出欧几里得算法，算法给出贝祖恒等式，贝祖恒等式再给出欧几里得引理。A2 在$F[x]$中走了同样的路，只是用次数代替了绝对值。本节给两个证明用到的性质命名。

## 定义

::: definition def:ufd-euclidean (欧几里得域)
**欧几里得整环**是带有函数$\delta : R \setminus \{0\} \to \{0, 1, 2, \dots\}$（称为**欧几里得函数**）的整环$R$，且具有以下性质：对$R$中所有满足$b \neq 0$的$a$和$b$，都存在$R$中的$q$和$r$，使得
$$ a = qb + r , \qquad r = 0 \text{ or } \delta(r) < \delta(b) . $$
:::

::: lean def:ufd-euclidean
:::

元素$q$称为商，$r$称为余数。它们不一定唯一，下面的证明也从不要求唯一。

::: example ex:ufd-euclidean (三个欧几里得域)
1. $\mathbb{Z}$，取$\delta(n) = \lvert n \rvert$，由@thm:division-algorithm。
2. 数域$F$上的$F[x]$，取$\delta(f) = \deg f$，由带余除法（@prop:minp-division）。
3. 每个域$F$都是欧几里得整环，取$\delta(a) = 0$：直接除尽，此时$q = ab^{-1}$且$r = 0$。
:::

新的例子是高斯整数环，以范数$N(a + bi) = a^2 + b^2$作为$\delta$。这个范数是$\lvert z \rvert^2$，也就是平面上从$0$到$z$的距离的平方。

::: proposition prop:ufd-gaussian-euclidean (高斯整数构成欧几里得整环)
对$\mathbb{Z}[i]$中满足$b \neq 0$的$a$和$b$，存在$\mathbb{Z}[i]$中的$q$和$r$，使得$a = qb + r$且$N(r) \leq \tfrac12 N(b)$。所以$\mathbb{Z}[i]$是欧几里得整环，以范数作为它的欧几里得函数。
:::

::: proof
计算$\mathbb{C}$中的商$a/b = x + yi$。它的实部和虚部$x$和$y$是有理数。选取整数$m$和$n$，使得$\lvert x - m \rvert \leq \tfrac12$且$\lvert y - n \rvert \leq \tfrac12$，并令$q = m + ni$。则$r = a - qb$属于$\mathbb{Z}[i]$，并且
$$ N(r) = \lvert b \rvert^2 \, \Bigl\lvert \frac ab - q \Bigr\rvert^2 \leq N(b) \Bigl( \frac14 + \frac14 \Bigr) = \frac12 N(b) . $$
:::

::: lean prop:ufd-gaussian-euclidean
:::

用文字描述：$q$是离$a/b$最近的格点，余数是$b$乘以误差。误差落在以$q$为中心、边长为 1 的正方形内，所以它的长度至多为$\sqrt 2 / 2$（@fig:ufd-division-gaussian）。

::: figure fig:ufd-division-gaussian {fig=a4-ufd-division-gaussian width=0.9}
$a = 11 + 3i$除以$b = 1 + 8i$。左图：商$a/b \approx 0.54 - 1.31i$在平面上，以及最近的格点$q = 1 - i$。阴影正方形内的每一个点到$q$的距离最多为$\sqrt 2/2$。右图：余数$r = a - qb = 2 - 4i$位于半径为$\lvert b \rvert / \sqrt 2$的圆盘内，且满足$N(r) = 20 \leq 65/2$。
:::

## 代码中的除法

Go 语言包`examples/A4/gaussint`把高斯整数存为一对`int64`坐标。为了精确计算$a/b$，它乘以共轭：$a/b = a\bar b / N(b)$，于是$a\bar b$是高斯整数$x + yi$。$x/N(b)$和$y/N(b)$的舍入只使用整数运算。

::: algorithm alg:ufd-gaussian-divmod (Z[i] 中的带余除法)
1. 设$n = N(b)$且$x + yi = a \bar b$
2. 设$m$为最接近$x/n$的整数，$k$为最接近$y/n$的整数
3. 令$q = m + ki$且$r = a - qb$
4. 返回$q$和$r$
:::

```go file=examples/A4/gaussint/gaussint.go region=divmod
n := b.Norm()
x := a.Mul(b.Conj())                        // a/b = x/n
q = Int{nearest(x.Re, n), nearest(x.Im, n)} // round each coordinate
r = a.Sub(q.Mul(b))                         // N(r) <= N(b)/2
```

辅助函数`nearest(x, n)`返回$\lfloor (2x + n)/(2n) \rfloor$，即最接近$x/n$的整数。该包的测试对两万组随机数对验证了$a = qb + r$和$2N(r) \leq N(b)$。

## 欧几里得算法

F1 中的欧几里得算法在每个欧几里得整环中都适用。用$b$除$a$，再用余数除$b$，如此继续。余数上的$\delta$值构成严格递减的自然数序列，所以总有一个余数等于$0$。

::: proposition prop:ufd-euclid-gcd (欧几里得域中的欧几里得算法)
设$R$是欧几里得整环，$a$和$b$是$R$中不全为零的元素。那么欧几里得算法最后一个非零余数$d$是$a$和$b$的最大公因数，且存在$R$中的$s$和$t$，使得$sa + tb = d$。
:::

::: proof
@thm:euclid-algorithm的证明可以逐字照搬。若$a = qb + r$，则$a$和$b$的公因数就是$b$和$r$的公因数。所以算法中每一对的公因数都相同，最后一对是$(d, 0)$，它的公因数是$d$的因数。因此$d$是公因数，且每个公因数都整除$d$。至于$s$和$t$，沿着算法归纳可知，每个余数都是$a$乘以某个元素，加上$b$乘以某个元素，如@thm:bezout所示。
:::

::: lean prop:ufd-euclid-gcd
:::

::: example ex:ufd-euclid-gaussian (Z[i] 中的最大公因数)
求$\gcd(11 + 3i, 1 + 8i)$。它们的范数分别是 130 和 65。
$$ \begin{aligned} 11 + 3i &= (1 - i)(1 + 8i) + (2 - 4i), & N(2 - 4i) &= 20, \\ 1 + 8i &= (-1 + i)(2 - 4i) + (-1 + 2i), & N(-1 + 2i) &= 5, \\ 2 - 4i &= (-2)(-1 + 2i) + 0 . \end{aligned} $$
最后一个非零余数是$-1 + 2i$，它在第一象限的相伴元是$-i(-1 + 2i) = 2 + i$。回代得到
$$ (1 - i)(11 + 3i) + (1 + 2i)(1 + 8i) = -1 + 2i . $$
所以$\gcd(11 + 3i, 1 + 8i) = 2 + i$。乘以$-i$就得到$2 + i$的贝祖恒等式。@fig:ufd-euclid-gaussian展示了这些步骤。
:::

::: figure fig:ufd-euclid-gaussian {fig=a4-ufd-euclid-gaussian width=0.9}
平面上对$11 + 3i$和$1 + 8i$做欧几里得算法。图中各点是余数$11 + 3i$、$1 + 8i$、$2 - 4i$和$-1 + 2i$，依次相连。过这些点的圆的半径分别为$\sqrt{130}$、$\sqrt{65}$、$\sqrt{20}$和$\sqrt 5$，所以每做一步，范数都会减小。
:::

::: algorithm alg:ufd-gaussian-gcd (Z[i] 中的扩展欧几里得算法)
1. 令$(r_0, s_0, t_0) = (a, 1, 0)$且$(r_1, s_1, t_1) = (b, 0, 1)$
2. 当$r_1 \neq 0$时
3. | 用@alg:ufd-gaussian-divmod将$r_0$除以$r_1$，得到$q$和$r$
4. | 把$(r_0, r_1)$替换为$(r_1, r)$，把$(s_0, s_1)$替换为$(s_1, s_0 - qs_1)$，把$(t_0, t_1)$替换为$(t_1, t_0 - qt_1)$
5. 把$r_0$、$s_0$和$t_0$同乘以一个单位，使$r_0$移到第一象限
6. 返回$d = r_0$、$s = s_0$和$t = t_0$
:::

```go file=examples/A4/gaussint/gaussint.go region=extgcd
r0, s0, t0 := a, One, Int{}
r1, s1, t1 := b, Int{}, One
for !r1.IsZero() {
    q, r := DivMod(r0, r1) // N(r) < N(r1), so the loop ends
    r0, r1 = r1, r
    s0, s1 = s1, s0.Sub(q.Mul(s1))
    t0, t1 = t1, t0.Sub(q.Mul(t1))
}
```

每轮都有$r_0 = s_0 a + t_0 b$和$r_1 = s_1 a + t_1 b$，所以最后有$sa + tb = d$。由@prop:ufd-gaussian-euclidean可知，余数的范数至多为除数范数的一半。所以循环至多运行约$\log_2 N(b) + 1$次；类似地，F1 中的欧几里得算法至多运行约$2\log_2 b$次（@prop:div-euclid-halving）。

::: check chk:ufd-euclidean
1. 将$7 + 5i$除以$2 + 3i$得余数，并验证余数的范数至多为$13/2$。
2. 求$\mathbb{Z}[i]$中的$\gcd(5, 3 + i)$。
3. $\mathbb{Z}[i]$中除法的余数唯一吗？试试$a = 1$和$b = 2$。
4. 证明：在欧几里得整环中，使$\delta$取值最小的元素$b \neq 0$都是单位。
:::
