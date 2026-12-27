---
title: 巴拿赫-阿劳戈卢定理
---

G1在第9.4节承诺，本卷将用吉洪诺夫定理证明下一个定理，即**巴拿赫-阿劳戈卢定理**。证明把$X^*$的闭单位球作为闭子集放入一组紧区间的乘积中，$X$的每个向量对应一个区间。

::: theorem thm:wtop-alaoglu (巴拿赫-阿劳戈卢定理)
设$X$为赋范空间。对偶空间的闭单位球$\overline{B}_{X^*}$在弱*拓扑下是紧的。
:::

::: proof
对每个$x \in X$，令$I_x = [-\lVert x \rVert, \lVert x \rVert]$，并令
$$ P = \prod_{x \in X} I_x , $$
并赋予其积拓扑（@def:spq-product）。$P$中的点$p$是$X$上的函数，对每个$x$满足$|p(x)| \le \lVert x \rVert$。每个$I_x$都是紧的，所以由@thm:tych-tychonoff可知$P$是紧的。

第一步：球位于$P$中。每个$f \in \overline{B}_{X^*}$都满足$|f(x)| \le \lVert x \rVert$，所以$f$是$P$中的点。设$\iota$为$\overline{B}_{X^*}$到$P$的包含映射。弱*拓扑是映射$f \mapsto f(x)$的初始拓扑，积拓扑是投影$p \mapsto p(x)$的初始拓扑。这些映射在$\overline{B}_{X^*}$上一致，所以$\iota$是从$\overline{B}_{X^*}$（带弱*拓扑）到其像$\iota(\overline{B}_{X^*})$（带$P$的子空间拓扑）的同胚。

第二步：像是闭集。点$p \in P$属于像，当且仅当$p$是线性的，因为这时由$|p(x)| \le \lVert x \rVert$可推出$p \in \overline{B}_{X^*}$。所以像是下列集合的交集：
$$ \{ p \in P : p(x + y) = p(x) + p(y) \} , \qquad \{ p \in P : p(t x) = t \, p(x) \} , $$
上述式子对所有$x, y \in X$和$t \in \mathbb{R}$成立。投影$p \mapsto p(x)$是连续的，所以每个集合都是两个到$\mathbb{R}$的连续映射取值相等的集合，因而是闭集。

第三步：像集是紧致的。紧致空间的闭子集仍是紧致的（@thm:tcpt-closed-subset），所以$\iota(\overline{B}_{X^*})$是紧致的。其同胚像$\overline{B}_{X^*}$也是紧致的。
:::

::: lean thm:wtop-alaoglu
:::

对复数标量，同样的证明也成立，只需用$\mathbb{C}$中的圆盘$\{ |z| \le \lVert x \rVert \}$代替区间。@fig:wtop-alaoglu展示了$X = \mathbb{R}^2$中三个向量情形下的第一步。

::: figure fig:wtop-alaoglu {fig=n7-wtop-alaoglu width=0.6}
欧几里得平面的对偶球，经$f \mapsto (f(e_1), f(e_2), f(e_1 + e_2))$映射到三个区间乘积$[-1, 1] \times [-1, 1] \times [-\sqrt2, \sqrt2]$。像是一个平坦的椭圆盘。它位于平面$p_3 = p_1 + p_2$中，这是第2步的一个线性条件。
:::

该定理有一个简短形式：每个有界弱*闭的$X^*$子集都是弱*紧的。这样的集合位于某个球$r \overline{B}_{X^*}$中，该球是$\overline{B}_{X^*}$在弱*同胚$f \mapsto r f$下的像，因而是弱*紧的。它的闭子集是紧的。所以紧豪斯多夫空间$K$上的Radon概率测度构成$C(K)^*$的弱*紧子集。这些测度正是满足$\nu(1) = 1$且对每个$u \ge 0$都满足$\nu(u) \ge 0$的$\nu \in \overline{B}_{C(K)^*}$，而这些条件定义了一个弱*闭集。

## 可分空间与序列

由@thm:fil-compact-nets可知，紧性保证每个网都有收敛的子网，但并不总能给出收敛的子列。在$\ell^\infty$上，令$e_n^*(x) = x_n$，这是范数为$1$的泛函。对任意子列$(e_{n_k}^*)$，若序列$x$满足$x_{n_k} = (-1)^k$，其余项为$0$，则$e_{n_k}^*(x) = (-1)^k$，而它不收敛。所以紧集$\overline{B}_{(\ell^\infty)^*}$中的序列$(e_n^*)$没有弱*收敛的子列。可数稠密集能消除这个问题。

::: proposition prop:wtop-sequential (可分空间)
设$X$为可分的赋范空间，设$(x_k)$为$\overline{B}_X$中的稠密序列。

1. 函数$d(f, g) = \sum_k 2^{-k} |f(x_k) - g(x_k)|$是$\overline{B}_{X^*}$上的度量，其拓扑就是弱*拓扑。
2. $X^*$中的每个有界序列都有弱*收敛的子列。
:::

::: lean prop:wtop-sequential
:::

@exr:wtop-sequential要求给出证明。第2部分也可以直接用对角线法证明。设$(f_n)$有界。数列$f_n(x_1)$有界，所以有子列在$x_1$处收敛。它的一个子列在$x_2$处收敛，依此类推。对角线序列在每个$x_k$处收敛；再由范数的界可知，它在每个$x \in X$处收敛。

空间$\ell^\infty$不是可分的（@prop:bsp-ellinfty-nonseparable），所以上面的例子并不违背该命题。

## 不变测度

设$K$是紧度量空间，$\tau \colon K \to K$是连续映射。若$K$上的Radon概率测度$\mu$对每个$u \in C(K)$都满足$\int u \circ \tau \, d\mu = \int u \, d\mu$，则称它在$\tau$下不变。圆周的旋转以勒贝格测度为不变测度。对每个连续映射，下一个命题都用弱*极限找到不变测度。

::: proposition prop:wtop-invariant-measure (不变测度)
设$K$为紧度量空间，设$\tau \colon K \to K$为连续映射。存在$K$上的Radon概率测度，该测度在$\tau$作用下不变。
:::

::: proof
取$x_0 \in K$，令$\mu_n = \frac1n \sum_{j=0}^{n-1} \delta_{\tau^j x_0}$为轨道的经验测度。每个$\mu_n$都是正泛函，且$\mu_n(1) = 1$，所以它属于$\overline{B}_{C(K)^*}$。由@cor:sw-separable可知$C(K)$是可分的。由@prop:wtop-sequential可知，有子列$\mu_{n_k}$弱*收敛于某个$\mu \in C(K)^*$。若$u \ge 0$，则$\mu(u) = \lim_k \mu_{n_k}(u) \ge 0$，且$\mu(1) = 1$。所以$\mu$是正泛函，由@thm:rmk-dual可知它是Radon概率测度。对$u \in C(K)$，该和式相消：
$$ \Big| \int u \circ \tau \, d\mu_n - \int u \, d\mu_n \Big| = \frac1n \big| u(\tau^n x_0) - u(x_0) \big| \le \frac{2 \lVert u \rVert_\infty}{n} . $$
沿该子列，左边趋于$\big| \int u \circ \tau \, d\mu - \int u \, d\mu \big|$，右边趋于$0$。
:::

::: lean prop:wtop-invariant-measure
:::

对$[0, 1)$上模$1$的旋转$\tau x = x + \theta$，其两端粘合成为一个圆，可以计算它的经验测度。下一个算法用函数$\cos(2 \pi k x)$与这些经验测度配对。

::: algorithm alg:wtop-empirical (旋转的经验测度)
1. 给定$\theta$、起点$x_0$、点的个数$n$和最大频率$m$
2. 对$j = 0, \dots, n - 1$，令$x_{j+1} = x_j + \theta$减去其整数部分
3. 对于$k = 1, \dots, m$，返回$c_k = \frac1n \sum_{j=0}^{n-1} \cos(2 \pi k x_j)$，$\cos(2 \pi k x)$相对于$\mu_n$的积分
:::

```go file=examples/N7/weak/weak.go region=empirical
c := make([]float64, m)
x := x0
for j := 0; j < n; j++ {
    for k := 1; k <= m; k++ {
        c[k-1] += math.Cos(2 * math.Pi * float64(k) * x)
    }
    x += theta
    x -= math.Floor(x)
}
for k := range c {
    c[k] /= float64(n)
}
```

对于$x_0 = 0$，和是比值为$e^{2 \pi i k \theta}$的几何级数的实部。所以
$$ |c_k| \le \frac{1}{n \, |\sin(\pi k \theta)|} $$ {#eq:wtop-geometric}
若$k \theta$不是整数。对无理数$\theta$，每个$c_k$都趋于$0 = \int_0^1 \cos(2 \pi k x) \, dx$。@exr:wtop-empirical-compute用它来确定弱*极限。

::: check chk:wtop-alaoglu
1. 令 $X = \mathbb{R}$。描述 $\overline{B}_{X^*}$ 以及 @thm:wtop-alaoglu 证明中仅针对向量 $x = 1$ 和 $x = 2$ 的集合 $P$。
2. $\ell^1 = c_0^*$的闭单位球在弱*拓扑下是否紧？在范数下是否紧？
3. 设 $\tau x = x^2$在 $K = [0, 1]$上。求两个不同的不变概率测度。
:::
