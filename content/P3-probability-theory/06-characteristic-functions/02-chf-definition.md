---
title: 特征函数
---

一枚硬币以概率$0.3$显示$1$，否则显示$0$，由此给出$\mathbb{E}[e^{itX}] = 0.7 + 0.3 e^{it}$。当$t$取遍$[0, 2\pi]$时，这个点绕以$0.7$为圆心、半径为$0.3$的圆运行一周。它在$t = 0$和$t = 2\pi$处与单位圆相切，并在$t = \pi$处模长最小，为$0.4$。样本也显示出同样的情形：取种子$10$，投掷$10^5$次时，$e^{itx_j}$的平均值与$0.7 + 0.3 e^{it}$之差不超过$0.0006$，对一切$t \in [-5, 5]$成立。

## 定义及基本性质

::: definition def:chf-characteristic (特征函数)
随机变量$X$的**特征函数**定义为其分布$\mu$所对应的函数$\varphi_X : \mathbb{R} \to \mathbb{C}$，
$$ \varphi_X(t) = \mathbb{E}\big[e^{itX}\big] = \mathbb{E}[\cos tX] + i \, \mathbb{E}[\sin tX] = \int_{\mathbb{R}} e^{itx} \, d\mu(x) . $$
我们也把它记作$\varphi_\mu$，因为它只依赖于分布。
:::

::: proposition prop:chf-basic (基本性质)
设$\varphi$为$X$的特征函数。则：

1. $\varphi(0) = 1$ 和 $\lvert \varphi(t) \rvert \le 1$ 对每个 $t$；
2. $\varphi(-t) = \overline{\varphi(t)}$，这是$-X$在$t$处的特征函数；
3. $\varphi$在$\mathbb{R}$上是一致连续的；
4. 对任意实数$a$和$b$，有$\varphi_{aX + b}(t) = e^{itb} \varphi_X(at)$。
:::

::: proof
1. $e^{i0X} = 1$，而$\lvert \varphi(t) \rvert \le \mathbb{E}\lvert e^{itX} \rvert = 1$由@lem:chf-modulus得到。
2. 由@lem:chf-complex-exp，可得$\overline{e^{itX}} = e^{-itX} = e^{it(-X)}$，并且期望与共轭可交换。
3. 对于实数 $t$ 和 $h$，
$$ \lvert \varphi(t + h) - \varphi(t) \rvert = \big\lvert \mathbb{E}\big[e^{itX} (e^{ihX} - 1)\big] \big\rvert \le \mathbb{E}\lvert e^{ihX} - 1 \rvert . $$
右边与$t$无关。当$h \to 0$时，在每一点都有$e^{ihX} - 1 \to 0$，且$\lvert e^{ihX} - 1 \rvert \le 2$。对有界收敛定理（@cor:mct-bounded）应用于$\lvert e^{ihX} - 1 \rvert$，沿任意序列$h_n \to 0$，右边趋于$0$。
4. $e^{it(aX + b)} = e^{itb} e^{i(at)X}$，且$e^{itb}$是常数。
:::

第4部分表明：平移使$\varphi$乘以一个模长为$1$的因子，缩放则拉伸变量$t$。第2部分表明：当$X$和$-X$同分布时，$\varphi$是实数。

## 一张表格

::: proposition prop:chf-table (常见分布的特征函数)
下面给出七种分布的特征函数：

| 分布 | $\varphi(t)$ |
| --- | --- |
| 伯努利（$p$）：$\mathbb{P}(X = 1) = p = 1 - \mathbb{P}(X = 0)$ | $1 - p + p e^{it}$ |
| 二项分布（$n$，$p$） | $(1 - p + p e^{it})^n$ |
| 泊松（$\lambda$） | $\exp\big(\lambda (e^{it} - 1)\big)$ |
| 在$[-1, 1]$上均匀分布 | $\sin t / t$，在$t = 0$处取值为$1$ |
| 参数为$\lambda$的指数分布 | $\lambda / (\lambda - it)$ |
| 标准正态分布 | $e^{-t^2/2}$ |
| 标准柯西分布 | $e^{-\lvert t \rvert}$ |
:::

::: proof
伯努利分布给出$(1 - p) e^{0} + p e^{it}$。二项分布是$n$个独立伯努利变量之和的分布，因此由下面的@prop:chf-sum得到它的$n$次方。对于泊松分布，由@eq:chf-exp-series和@lem:chf-complex-exp，
$$ \varphi(t) = \sum_{k=0}^{\infty} e^{-\lambda} \frac{\lambda^k}{k!} e^{itk} = e^{-\lambda} \sum_{k=0}^{\infty} \frac{(\lambda e^{it})^k}{k!} = e^{-\lambda} e^{\lambda e^{it}} = e^{\lambda(e^{it} - 1)} . $$
对于均匀分布和$t \ne 0$，@lem:chf-complex-exp的导数法则给出
$$ \varphi(t) = \frac12 \int_{-1}^{1} e^{itx} \, dx = \frac{e^{it} - e^{-it}}{2it} = \frac{\sin t}{t} . $$
对于指数分布，令$z = it - \lambda$。当$x \to \infty$时，$\lvert e^{zx} \rvert = e^{-\lambda x} \to 0$，于是
$$ \varphi(t) = \int_0^\infty \lambda e^{-\lambda x} e^{itx} \, dx = \lambda \Big[ \frac{e^{zx}}{z} \Big]_0^\infty = \frac{-\lambda}{z} = \frac{\lambda}{\lambda - it} . $$

对于密度为$\phi(x) = e^{-x^2/2}/\sqrt{2\pi}$的标准正态分布，虚部$\int \sin(tx) \phi(x) \, dx$为$0$，因为被积函数是奇函数。所以$\varphi(t) = \int \cos(tx) \phi(x) \, dx$。函数$\cos(tx) \phi(x)$在$t$中的导数为$-x \sin(tx) \phi(x)$，其大小至多为$\lvert x \rvert \phi(x)$，是一个可积函数。由@thm:mct-parameter-derivative，
$$ \varphi'(t) = -\int x \sin(tx) \, \phi(x) \, dx = \int \sin(tx) \, \phi'(x) \, dx = -t \int \cos(tx) \, \phi(x) \, dx = -t \varphi(t) . $$
第二步使用了$\phi'(x) = -x \phi(x)$，第三步对$[-R, R]$分部积分，并令$R \to \infty$：边界项$\pm \sin(tR) \phi(R)$趋于$0$。所以$\big(\varphi(t) e^{t^2/2}\big)' = (\varphi'(t) + t \varphi(t)) e^{t^2/2} = 0$，且$\varphi(t) e^{t^2/2} = \varphi(0) = 1$。

柯西情形需要用到反演公式，而@ex:chf-laplace-cauchy给出了证明。
:::

利用@prop:chf-basic，由表格可得到更多分布的特征函数。正态分布$N(m, s^2)$是$m + sZ$的分布，所以它的特征函数是$e^{itm - s^2 t^2/2}$。在$[a, b]$上的均匀分布满足$(e^{itb} - e^{ita}) / (it(b - a))$。

@fig:chf-table展示了两个普遍成立的事实。第一，密度越光滑，$\varphi$衰减得越快：均匀密度有跳跃，$\sin t / t$按$1/t$的速度衰减；而正态密度是光滑的，$e^{-t^2/2}$迅速衰减。第二，取值在整数上的分布对每个整数$k$都满足$e^{2\pi i k} = 1$，所以$\varphi(t + 2\pi) = \varphi(t)$。它的特征函数永远不会趋于$0$，而伯努利曲线和泊松曲线在$t = 2\pi$处回到模$1$。

::: figure fig:chf-table {fig=p3-chf-table width=1.0 panels=2}
六个分布的特征函数。（a）三个对称分布，其特征函数为实数：区间$[-1, 1]$上的均匀分布、标准正态分布和标准柯西分布。（b）伯努利分布（参数为$p = 0.3$）、泊松分布（参数为$\lambda = 2$）和指数分布（均值为$1$）的模为$\lvert \varphi(t) \rvert$。
:::

## 独立变量的和

特征函数的主要用途来自以下事实，这一点与矩生成函数在@thm:mgf-sum-independent中的情况相同。

::: proposition prop:chf-sum (和乘以特征函数)
如果$X$和$Y$相互独立，那么$\varphi_{X+Y} = \varphi_X \varphi_Y$。对于相互独立的$X_1, \ldots, X_n$，$X_1 + \cdots + X_n$的特征函数等于各$\varphi_{X_k}$的乘积。
:::

::: proof
首先设$Z = g(X)$和$W = h(Y)$为有界复随机变量，其对应的博雷尔函数分别为$g$和$h$。记$Z = U + iV$和$W = U' + iV'$。则$ZW = UU' - VV' + i(UV' + VU')$。每一乘积将$X$的一个有界函数与$Y$的一个有界函数配对，因此由@prop:indep-mean-product可知其期望等于期望的乘积。合并各项得$\mathbb{E}[ZW] = \mathbb{E}[Z] \, \mathbb{E}[W]$。将$Z = e^{itX}$和$W = e^{itY}$代入此式，因为$e^{it(X+Y)} = e^{itX} e^{itY}$由@lem:chf-complex-exp得出。对于$n$变量，使用归纳法：$X_1 + \cdots + X_{n-1}$与$X_n$相互独立，由@thm:indep-grouping可知。
:::

所以，均值为$\lambda$和$\kappa$的独立泊松变量之和具有特征函数$e^{(\lambda + \kappa)(e^{it} - 1)}$。一旦我们得知$\varphi$决定了分布（@thm:chf-uniqueness），这就证明了该和服从均值为$\lambda + \kappa$的泊松分布。

## 通过模拟检查表格

::: algorithm alg:chf-empirical (经验特征函数)
给定一个样本 $x_1, \ldots, x_n$ 和一个实数 $t$，返回点的均值 $e^{itx_j}$，计算方式为 $\cos tx_j$ 的均值加上 $i$ 乘以 $\sin tx_j$ 的均值。

```go file=examples/P3/charfn/charfn.go region=empirical
var c, s float64
for _, x := range xs {
    c += math.Cos(t * x)
    s += math.Sin(t * x)
}
n := float64(len(xs))
return complex(c/n, s/n)
```
:::

根据强大数定律，对实部和虚部应用该定律，经验特征函数几乎必然地趋近于 $\varphi(t)$，对每个 $t$。其误差的标准差至多为 $1/\sqrt{n}$，因为 $\operatorname{Var}(\cos tX) + \operatorname{Var}(\sin tX) \le \mathbb{E}\lvert e^{itX} \rvert^2 = 1$。

::: example ex:chf-table-check (样品对应的表格)
对于每条@prop:chf-table的戈程序绘制$10^5$个值，种子为$10$到$16$，并在$501$个$[-5, 5]$点上找出经验特征函数与精确特征函数之间的最大差距。表格还列出了$\varphi(1)$。

| 法则 | 最大间隙 | $\varphi(1)$ |
| --- | --- | --- |
| 伯努利（$0.3$） | $0.0006$ | $0.8621 + 0.2524i$ |
| 二项式（$10$，$0.3$） | $0.0044$ | $-0.3275 + 0.0988i$ |
| 泊松（$2$） | $0.0035$ | $-0.0446 + 0.3963i$ |
| 在$[-1, 1]$上一致 | $0.0041$ | $0.8415$ |
| 指数，均值 $1$ | $0.0043$ | $0.5 + 0.5i$ |
| 标准正态分布 | $0.0034$ | $0.6065$ |
| 标准柯西分布 | $0.0063$ | $0.3679$ |

其他的空隙是$1/\sqrt{10^5} = 0.0032$的一步到两步。伯努利空隙最小，因为它的经验特征函数是$1 - \hat p + \hat p e^{it}$，仅包含一个随机数$\hat p$，即一的比例。
:::

::: check chk:chf-definition
1. 设$X$服从泊松分布，其均值为$2$。求$X + 1$及$3X$的特征函数。
2. $\cos t$是特征函数吗？$\cos^2 t$是吗？求其分布律。
3. 设$X$为标准正态分布。求$2X - 1$的特征函数及其在$t = \pi$处的值。
:::
