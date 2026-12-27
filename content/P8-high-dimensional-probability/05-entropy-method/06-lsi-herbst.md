---
title: Herbst的论证
---

设$F(\lambda) = \mathbb{E} e^{\lambda Z}$为$Z$的矩生成函数。对于$\lambda \ne 0$，$e^{\lambda Z}$的熵仅包含$F$及其导数：
$$ \operatorname{Ent}(e^{\lambda Z}) = \lambda F'(\lambda) - F(\lambda) \log F(\lambda) = \lambda^2 F(\lambda) \, \frac{d}{d\lambda} \Big( \frac{\log F(\lambda)}{\lambda} \Big) . $$ {#eq:lsi-herbst-identity}
所以熵的上界就是一个关于$\log F$的微分不等式，我们可以对它积分。这就是**Herbst论证**。

::: lemma lem:lsi-herbst (从熵到矩生成函数) {lean="none: planned"}
设$v \ge 0$，并设$F(\lambda) = \mathbb{E} e^{\lambda Z}$对所有$\lambda \in \mathbb{R}$有限，且
$$ \operatorname{Ent}(e^{\lambda Z}) \le \frac{\lambda^2 v}{2} \, \mathbb{E} e^{\lambda Z} \qquad \text{for all } \lambda > 0 . $$ {#eq:lsi-herbst-hypothesis}
则对$\lambda \ge 0$，有$\mathbb{E} e^{\lambda(Z - \mathbb{E}Z)} \le e^{\lambda^2 v/2}$。如果$v > 0$，那么对$t \ge 0$，有$\mathbb{P}(Z - \mathbb{E}Z \ge t) \le e^{-t^2/(2v)}$。
:::

::: proof
对密度为$e^{\lambda Z} / F(\lambda)$的分布，$Z$的矩母函数是$s \mapsto F(\lambda + s)/F(\lambda)$。由@thm:mgf-moments，它在$s = 0$处的导数分别是$F'(\lambda) = \mathbb{E}[Z e^{\lambda Z}]$和$F''(\lambda) = \mathbb{E}[Z^2 e^{\lambda Z}]$。所以@eq:lsi-herbst-identity成立；而假设说明$K(\lambda) = \frac1\lambda \log F(\lambda)$在$\lambda > 0$时满足$K'(\lambda) \le \frac v2$。当$\lambda \to 0$时，$K(\lambda)$趋于$\log F$在$0$处的导数，即$\mathbb{E}Z$。所以$K(\lambda) \le \mathbb{E}Z + \frac{v\lambda}{2}$，这就是矩母函数的界。由@thm:chernoff-bound，概率至多为$e^{\lambda^2v/2 - \lambda t}$。取$\lambda = t/v$。
:::

@fig:lsi-herbst展示了高斯空间中三个函数的$K(\lambda)$，其中用$Z - \mathbb{E}Z$代替$Z$。

::: figure fig:lsi-herbst {fig=p8-lsi-herbst width=0.8 panels=1}
$K(\lambda) = \frac1\lambda \log \mathbb{E} e^{\lambda(Z - \mathbb{E}Z)}$是高斯向量$Z$的三个$1$-Lipschitz函数的函数。虚线：单个坐标，它恰好达到界$\frac\lambda2$。实线：单个坐标的绝对值。点线：$10$个坐标中的最大者。
:::

::: theorem thm:lsi-herbst (高斯集中现象的最优常数) {lean="none: rests on thm:lsi-gauss"}
设$f : \mathbb{R}^n \to \mathbb{R}$为$L$-Lipschitz，且满足$L > 0$。则对所有$\lambda \in \mathbb{R}$有$\mathbb{E} e^{\lambda(f(g) - \mathbb{E}f(g))} \le e^{\lambda^2L^2/2}$，且对$t \ge 0$成立。
$$ \mathbb{P}\big( f(g) - \mathbb{E} f(g) \ge t \big) \le e^{-t^2/(2L^2)} . $$ {#eq:lsi-herbst}
对$\mathbb{P}(f(g) - \mathbb{E}f(g) \le -t)$也有同样的界。
:::

::: proof
首先设$f$也连续可微，于是$\lvert \nabla f \rvert \le L$。我们有$\lvert f(x) \rvert \le \lvert f(0) \rvert + L \lvert x_1 \rvert + \cdots + L \lvert x_n \rvert$，所以$\mathbb{E} e^{\lambda f(g)}$对所有$\lambda$有限，并且$e^{\lambda f(g)/2}$平方可积。对函数$e^{\lambda f/2}$使用@thm:lsi-gauss。它的梯度是$\frac\lambda2 e^{\lambda f/2} \nabla f$，于是
$$ \operatorname{Ent}\big( e^{\lambda f(g)} \big) \le 2 \cdot \frac{\lambda^2}{4} \, \mathbb{E}\big[ \lvert \nabla f(g) \rvert^2 e^{\lambda f(g)} \big] \le \frac{\lambda^2 L^2}{2} \, \mathbb{E} e^{\lambda f(g)} . $$
@lem:lsi-herbst取$v = L^2$，给出$\lambda \ge 0$的两个方向的界。函数$-f$给出另一个符号的方向。

对一般的$f$，取@lem:cms-smoothing的光滑函数$f_\delta$。它们是$L$-Lipschitz的，并且处处有$\lvert f_\delta - f \rvert \le \delta L \sqrt n$。所以，对$f_\delta(g)$的矩母函数的界当$\delta \to 0$时给出对$f(g)$的界。尾部界按@lem:lsi-herbst得到。
:::

@thm:cms-gauss中的指数是$\frac{2}{\pi^2} t^2/L^2$，约为$\frac{2}{\pi^2} = 0.203$。常数$\frac12$是最优的。对$f(x) = x_1$，矩母函数的界取等号。如果标准正态变量$g_1$的尾部都至多为$e^{-at^2}$，其中$a > \frac12$，那么$\mathbb{E} e^{g_1^2/2}$会有限，实际上它是无穷大。

## 有界差分

我们用过的方法分三步：单个坐标的熵不等式@thm:lsi-tensorization，以及Herbst论证。它称为**熵方法**。它对没有导数的随机变量也适用。

::: theorem thm:lsi-bounded-differences (有界差分不等式) {lean="none: rests on thm:lsi-tensorization"}
设$f$可测，并且对所有只在坐标$i$上不同的$x$、$y$，有$\lvert f(x) - f(y) \rvert \le c_i$，其中$\sum c_i^2 > 0$。则对所有$t \ge 0$，
$$ \mathbb{P}\big( f(X) - \mathbb{E} f(X) \ge t \big) \le \exp\Big( - \frac{2t^2}{\sum_{i=1}^n c_i^2} \Big) . $$ {#eq:lsi-bounded-differences}
:::

::: proof
设随机变量$U$取值于一个长度为$\ell$的区间，并设$\psi(\lambda) = \log \mathbb{E} e^{\lambda U}$。由@eq:lsi-herbst-identity
$$ \frac{\operatorname{Ent}(e^{\lambda U})}{\mathbb{E} e^{\lambda U}} = \lambda \psi'(\lambda) - \psi(\lambda) = \int_0^\lambda s \, \psi''(s) \, ds . $$
由@lem:lsi-herbst的证明中$F'$和$F''$的公式，$\psi''(s)$是$U$在密度为$e^{sU} / \mathbb{E}e^{sU}$的分布下的方差。它至多为$\ell^2/4$，因为$U$到区间中点的距离至多为$\ell/2$。所以对$\lambda > 0$，这个商至多为$\lambda^2 \ell^2 / 8$。

函数$f$有界，因为$\lvert f(x) - f(y) \rvert \le \sum c_i$。令$Z = f(X)$。固定$X_j$，对$j \ne i$，$Z$的取值都在一个长度为$c_i$的区间内。所以$\operatorname{Ent}^{(i)}(e^{\lambda Z}) \le \frac18 \lambda^2 c_i^2 \, \mathbb{E}^{(i)} e^{\lambda Z}$。取平均，对$i$求和。由@thm:lsi-tensorization，@lem:lsi-herbst的假设在$v = \frac14 \sum c_i^2$时成立。
:::

@prop:mart-azuma给出这个界时，指数是$\frac{t^2}{2 \sum c_i^2}$，比这里大四倍。对$n$个随机符号的和，$c_i = 2$，指数是$\frac{t^2}{2n}$。当$t = s \sqrt n$时，这是$\frac{s^2}{2}$，即正态分布的指数。由中心极限定理，对所有$n$，常数不可能更大。

::: check chk:lsi-herbst
1. 对$n$个标准正态变量的最大值，@thm:lsi-herbst给出什么？对哪些$t$，单侧尾部的界小于$0.01$？
2. 在@lem:lsi-herbst中，如果不知道@eq:lsi-herbst-hypothesis，而只知道有限的$F$，为什么还不够？
:::
