---
title: 卡方分布
---

P1 将卡方分布$\chi^2(k)$定义为伽马分布$\operatorname{Gamma}(\frac{k}{2}, \frac12)$（@def:cl-chi-squared）。本节证明它是$k$个标准正态变量平方和的分布。本节还证明了更多结果：标准正态向量在维数为$r$的子空间上的投影的平方长度服从$\chi^2(r)$。

## 平方和

设$V \sim \chi^2(k)$。其密度为
$$ f_k(x) = \frac{1}{2^{k/2} \, \Gamma(k/2)} \, x^{k/2 - 1} e^{-x/2} , \qquad x > 0 . $$ {#eq:sdist-chi-squared-density}

::: proposition prop:sdist-chi-squared-mgf (卡方分布的矩生成函数)
设 $V \sim \chi^2(k)$。则 $M_V(t) = (1 - 2t)^{-k/2}$对 $t < \frac12$成立，且 $\mathbb{E}[V] = k$，$\operatorname{Var}(V) = 2k$。
:::

::: proof
当$t < \frac12$时，令$c = \frac12 - t > 0$。取$a = \frac{k}{2}$，由伽马积分$\int_0^\infty x^{a - 1} e^{-cx} \, dx = \Gamma(a) \, c^{-a}$可得
$$ M_V(t) = \frac{1}{2^{k/2} \, \Gamma(k/2)} \int_0^\infty x^{k/2 - 1} e^{-(1/2 - t)x} \, dx = \frac{(1/2 - t)^{-k/2}}{2^{k/2}} = (1 - 2t)^{-k/2} . $$
在 0 处的导数是 $M_V'(0) = k$ 和 $M_V''(0) = k(k + 2)$。因此 $\mathbb{E}[V] = k$ 和 $\operatorname{Var}(V) = k(k + 2) - k^2 = 2k$。这与伽马分布（@thm:gamma-mean-variance）当 $a = \frac{k}{2}$ 和 $\lambda = \frac12$ 时的期望值 $\frac{a}{\lambda}$ 和方差 $\frac{a}{\lambda^2}$ 相一致。
:::

::: lean prop:sdist-chi-squared-mgf
:::

::: proposition prop:sdist-chi-squared-additive (卡方变量的和)
1. 如果$U \sim \chi^2(k)$和$V \sim \chi^2(m)$相互独立，那么$U + V \sim \chi^2(k + m)$。
2. 如果$Z_1, \ldots, Z_k$相互独立且服从标准正态分布，则$Z_1^2 + \cdots + Z_k^2 \sim \chi^2(k)$。
:::

::: proof
第一部分中，独立随机变量之和的矩生成函数是它们各自矩生成函数的乘积（@thm:mgf-sum-independent），所以对$t < \frac12$有$M_{U+V}(t) = (1 - 2t)^{-k/2}(1 - 2t)^{-m/2} = (1 - 2t)^{-(k+m)/2}$。这正是$\chi^2(k + m)$的矩生成函数，由唯一性定理（@thm:mgf-uniqueness）即可得到该分布。

第二部分中，当$k = 1$时，设$Z$为标准正态变量，其密度为$\varphi$，分布函数为$\Phi$。当$x > 0$时，
$$ \mathbb{P}(Z^2 \le x) = \mathbb{P}(-\sqrt x \le Z \le \sqrt x) = 2\Phi(\sqrt x) - 1 . $$
导数是 $2\varphi(\sqrt x) \cdot \frac{1}{2\sqrt x} = \frac{1}{\sqrt{2\pi}} x^{-1/2} e^{-x/2}$。由于 $\Gamma(\frac12) = \sqrt\pi$，这是 $f_1(x)$ 的 @eq:sdist-chi-squared-density，所以 $Z^2 \sim \chi^2(1)$。各项平方 $Z_1^2, \ldots, Z_k^2$ 作为自变量（@prop:jd-functions-independent）的函数相互独立，由第1部分对 $k$ 归纳可得一般情形。
:::

::: lean prop:sdist-chi-squared-additive
:::

所以$\chi^2(k)$是标准正态向量在$\mathbb{R}^k$中长度平方$\lVert \mathbf{Z} \rVert^2$的分布。数字$k$是自由度，即平方和中独立平方的个数。@fig:sdist-chi-squared画出了各密度。对于$k = 1$，密度在0处为无穷大；对于$k = 2$，它是指数密度$\frac12 e^{-x/2}$；对于$k \ge 3$，它从0上升，在$x = k - 2$处达到峰值。

::: figure fig:sdist-chi-squared {fig=p2-sdist-chi-squared width=1}
$\chi^2(k)$的密度，对应$k = 1, 2, 3, 5, 10$。对于$\chi^2(1)$，密度在0处趋于无穷大；对于$\chi^2(2)$，密度是$\frac12 e^{-x/2}$。对于$k \ge 3$，峰值在$x = k - 2$处，用点标出。均值为$k$，标准差为$\sqrt{2k}$，所以当$k$增大时，分布向右移并变宽。
:::

::: example ex:sdist-darts (距离中心有多远？)
本在靶子上掷飞镖。飞镖落点$(X, Y)$满足$X$和$Y$相互独立且服从$\mathcal{N}(0, \sigma^2)$，其中$\sigma = 3$厘米。到中心的距离平方是$R^2 = X^2 + Y^2$，且$\frac{R^2}{\sigma^2} = (\frac{X}{\sigma})^2 + (\frac{Y}{\sigma})^2 \sim \chi^2(2)$。这是均值为2的指数分布，因此
$$ \mathbb{P}(R > r) = \mathbb{P}\Big(\chi^2(2) > \frac{r^2}{\sigma^2}\Big) = e^{-r^2 / (2\sigma^2)} . $$
飞镖到中心的距离超过$2\sigma = 6$厘米的概率为$e^{-2} \approx 0.135$。包含95%飞镖的圆半径为$r$，满足$e^{-r^2/18} = 0.05$，所以$r = 3\sqrt{2 \ln 20} \approx 7.34$厘米。
:::

## 法向量的投影

::: theorem thm:sdist-projection-chi-squared (投影法向量的平方长度)
设$\mathbf{Z}$是$\mathbb{R}^n$中的标准正态向量，设$P$是投射到维数为$r$的子空间$L$上的投影矩阵，且满足$1 \le r < n$。则

1. $\lVert P\mathbf{Z} \rVert^2 = \mathbf{Z}^{\mathsf T}P\mathbf{Z} \sim \chi^2(r)$ 和 $\lVert (I - P)\mathbf{Z} \rVert^2 \sim \chi^2(n - r)$；
2. $P\mathbf{Z}$和$(I - P)\mathbf{Z}$相互独立，它们的平方长度也相互独立；
3. $r = \operatorname{rank} P = \operatorname{tr} P$.
:::

::: proof
取$\mathbf{u}_1, \ldots, \mathbf{u}_r$作为$L$的一个正交归一基，并将其扩充为$\mathbb{R}^n$的一个正交归一基$\mathbf{u}_1, \ldots, \mathbf{u}_n$（@cor:orth-basis-exists）。令$W_i = \mathbf{u}_i^{\mathsf T}\mathbf{Z}$。由@eq:sdist-coordinates知，$W_1, \ldots, W_n$相互独立且服从标准正态分布。投影保持沿$L$的坐标分量，舍去其余分量：
$$ P\mathbf{Z} = \sum_{i=1}^r W_i \mathbf{u}_i , \qquad (I - P)\mathbf{Z} = \sum_{i=r+1}^n W_i \mathbf{u}_i . $$
$\mathbf{u}_i$是正交归一的，所以$\lVert P\mathbf{Z} \rVert^2 = W_1^2 + \cdots + W_r^2$，这由$\chi^2(r)$经由@prop:sdist-chi-squared-additive得出。同样地，$\lVert (I - P)\mathbf{Z} \rVert^2 = W_{r+1}^2 + \cdots + W_n^2 \sim \chi^2(n - r)$。由于$P$是对称的且$P^2 = P$，也得$\lVert P\mathbf{Z} \rVert^2 = \mathbf{Z}^{\mathsf T}P^{\mathsf T}P\mathbf{Z} = \mathbf{Z}^{\mathsf T}P\mathbf{Z}$。这证明了第1部分。

向量$P\mathbf{Z}$是$(W_1, \ldots, W_r)$的函数，$(I - P)\mathbf{Z}$是$(W_{r+1}, \ldots, W_n)$的函数。这两组独立变量没有共同成员，因此这两个函数是独立的（@prop:jd-functions-independent）。这是第二部分。

第3部分中，$P$的秩等于其像空间$L$的维数$r$（@def:rank）。在基$\mathbf{u}_1, \ldots, \mathbf{u}_n$下，$P$是对角矩阵，有$r$个1和$n - r$个0，相似矩阵具有相同的迹（@prop:similar-trace）。所以$\operatorname{tr} P = r$。
:::

::: lean thm:sdist-projection-chi-squared
:::

## 计算分布函数

我们用$\chi^2_{k,\alpha}$表示$\chi^2(k)$的上点：具有$\mathbb{P}(V > \chi^2_{k,\alpha}) = \alpha$的数。同样，$z_\alpha$是$\mathcal{N}(0, 1)$的上点，具有$1 - \Phi(z_\alpha) = \alpha$。由于$\chi^2(1)$是$Z^2$的规律，因此有$\chi^2_{1,\alpha} = z_{\alpha/2}^2$：例如$\chi^2_{1,0.05} = 1.95996^2 = 3.84146$。对于$k = 2$，其规律是指数型，且$\chi^2_{2,\alpha} = -2\ln\alpha$。其他$k$需要分布函数。

将$t = \frac{u}{2}$代入密度的积分中得到
$$ \mathbb{P}(V \le x) = \frac{1}{\Gamma(k/2)} \int_0^{x/2} t^{k/2 - 1} e^{-t} \, dt = P\Big(\frac{k}{2}, \frac{x}{2}\Big) , $$
其中$P$是正规化不完全伽马函数
$$ P(a, x) = \frac{1}{\Gamma(a)} \int_0^x t^{a - 1} e^{-t} \, dt , \qquad Q(a, x) = 1 - P(a, x) , \qquad a > 0 , \ x \ge 0 . $$ {#eq:sdist-incomplete-gamma}
分部积分得到 $\int_0^x t^{a-1}e^{-t} \, dt = \frac{x^a e^{-x}}{a} + \frac1a \int_0^x t^a e^{-t} \, dt$。在最后一个积分上重复此过程，不断进行，并除以 $\Gamma(a)$：
$$ P(a, x) = \frac{x^a e^{-x}}{\Gamma(a + 1)} \sum_{n=0}^\infty \frac{x^n}{(a + 1)(a + 2) \cdots (a + n)} . $$ {#eq:sdist-gamma-series}
两个项的比值是$\frac{x}{a + n}$，因此该级数对每一个$x$都收敛。对于$x < a + 1$，20到40项可达到完整的float64精度。当$x$较大时，$P$接近1，而$Q = 1 - P$会失去其相对精度。此时，Legendre的连分数[@olver2026, §8.9]可直接给出$Q$：
$$ Q(a, x) = \frac{x^a e^{-x}}{\Gamma(a)} \cdot \cfrac{1}{x + 1 - a - \cfrac{1 \cdot (1 - a)}{x + 3 - a - \cfrac{2 \cdot (2 - a)}{x + 5 - a - \cdots}}} . $$ {#eq:sdist-gamma-fraction}
它对$x > a + 1$收敛很快。我们用Lentz改进的方法[@press2007, §5.2]自上而下计算。该方法保存相邻收敛项的分子与分母之比$C_n$和$D_n$，所以不需要大数；收敛项不再变化时即停止。

::: algorithm alg:sdist-incomplete-gamma (正则化不完全伽马函数)
$a > 0$ 和 $x \ge 0$。输出：$P(a, x)$ 和 $Q(a, x)$，每项均有较小的相对误差。

1. 若$x = 0$，返回$P = 0$和$Q = 1$。计算前因子$w = \exp(a\ln x - x - \ln\Gamma(a))$。
2. 若$x < a + 1$：令$\tau = \frac1a$、 $s = \tau$。
3. | 对于$n = 1, 2, \ldots$：设定$\tau = \tau \cdot \frac{x}{a + n}$和$s = s + \tau$。当$|\tau| < \varepsilon |s|$时停止。
4. | 返回 $P = sw$ 和 $Q = 1 - P$。
5. 否则：设定$b = x + 1 - a$、$C = 10^{300}$、$D = \frac1b$和$h = D$。
6. | 对于$n = 1, 2, \ldots$：设定$a_n = -n(n - a)$，$b = b + 2$，$D = \frac{1}{a_nD + b}$，$C = b + \frac{a_n}{C}$和$h = hCD$。当$|CD - 1| < \varepsilon$时停止。
7. | 返回 $Q = hw$ 和 $P = 1 - Q$。
:::

公差为$\varepsilon = 10^{-15}$。级数部分用Go语言实现；连分数部分的代码相同，见第5至第7步：

```go file=examples/P2/dist/incgamma.go region=incgamma-series
term := 1 / a // the term n = 0, divided by a for Gamma(a + 1) = a Gamma(a)
sum := term
for n := 1; n < maxIter; n++ {
    term *= x / (a + float64(n))
    sum += term
    if math.Abs(term) < eps*math.Abs(sum) {
        break
    }
}
return sum * gammaFront(a, x)
```

然后 `ChiSquaredCDF(x, k)`返回 $P(\frac k2, \frac x2)$，而 `ChiSquaredSF(x, k)`返回 $Q(\frac k2, \frac x2)$。@sec:sdist-f将这些函数进行反演，得到上侧的点。

::: check chk:sdist-chi-squared
1. 设$Z_1, Z_2, Z_3$相互独立且服从标准正态分布。给出$Z_1^2 + Z_2^2 + Z_3^2$的分布、期望与方差。
2. 设$P$为投影矩阵，将其投影到平面$x_1 + x_2 + x_3 + x_4 = 0$上，空间为$\mathbb{R}^4$。$\mathbf{Z}^{\mathsf T}P\mathbf{Z}$的分布规律是什么？$\operatorname{tr} P$是多少？
3. 求 $\chi^2_{2,0.01}$，并验证 $\chi^2_{1,0.05}$是 $z_{0.025} = 1.96$的平方。
:::
