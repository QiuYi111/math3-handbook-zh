---
title: Radon-Nikodym 定理
---

当密度$g$存在时，如何求$\nu$关于$\mu$的密度？在$x$附近的小区间$I$上，$\nu(I) = \int_I g \, d\mu \approx g(x) \mu(I)$。所以在越来越小的区间上，比值$\nu(I) / \mu(I)$应趋于$g(x)$。@fig:radn-ratios在二进区间$I = (k 2^{-n}, (k + 1) 2^{-n}]$上显示了这一点。

::: figure fig:radn-ratios {fig=n6-radn-ratios width=0.95}
测度$\nu = g \cdot m$在$[0, 1]$上，$g(x) = 1 + 0.8 \sin 2\pi x$。阶梯函数是长度$2^{-n}$的二进区间上的比值$\nu(I) / m(I)$，此时$n = 2$、$4$、$6$。随着$n$增大，它们接近$g$，画成一条细曲线。
:::

::: algorithm alg:radn-dyadic (两个测度的二进制比值)
1. 已知$[0, 1]$上$\nu$的分布函数$F$和$\mu$的分布函数$M$，一个点$x \in (0, 1]$和一个层数$n$
2. 设$k = \lceil 2^n x \rceil - 1$，$s = k 2^{-n}$，$t = (k + 1) 2^{-n}$
3. 返回$(F(t) - F(s)) / (M(t) - M(s))$，即$I = (s, t]$上的比值$\nu(I) / \mu(I)$
:::

```go file=examples/N6/radon/radon.go region=dyadic
// x lies in (k w, (k+1) w], with w = 2^-n
w := math.Ldexp(1, -n)
k := math.Ceil(x/w) - 1
s, t := k*w, (k+1)*w
return (F(t) - F(s)) / (M(t) - M(s))
```

当$\mu = m$且密度连续时，由积分中值定理，比值在每点趋于$g(x)$。当$\mu = m$且密度可积时，比值几乎处处趋于$g(x)$。这是勒贝格微分定理，第 10 章将证明。这里我们走另一条路，证明密度存在。

::: theorem thm:radn-radon-nikodym (Radon-Nikodym 定理)
设$\mu$和$\nu$是$(X, \mathcal{A})$上的 σ-有限测度，且$\nu \ll \mu$。则存在可测函数$g : X \to [0, \infty)$，使得
$$ \nu(A) = \int_A g \, d\mu \qquad (A \in \mathcal{A}) , $$ {#eq:radn-rn}
且这样的函数$\mu$-几乎处处相等。若$\nu$是有符号测度，且$\nu \ll \mu$，则存在关于$\mu$可积的函数$g$，使@eq:radn-rn成立；该函数在$\mu$-几乎处处意义下唯一。
:::

::: proof
先设$\mu$和$\nu$有限，令$\rho = \mu + \nu$。对$f \in L^2(\rho)$，赫尔德不等式（@thm:lsp-holder）给出
$$ \Big| \int f \, d\nu \Big| \le \int |f| \, d\rho \le \rho(X)^{1/2} \Big( \int f^2 \, d\rho \Big)^{1/2} . $$
$\rho$-零集是$\nu$-零集，所以$\Lambda f = \int f \, d\nu$是$L^2(\rho)$上的有界线性泛函。由@prop:lsp-l2-functional，存在$h \in L^2(\rho)$，使对每个$f \in L^2(\rho)$有$\int f \, d\nu = \int f h \, d\rho$。对$f = \mathbf{1}_A$，这就是$0 \le \nu(A) = \int_A h \, d\rho \le \rho(A)$。取$A = \{h < 0\}$和$A = \{h > 1\}$，我们看到这些集合是$\rho$-零集，所以可以令$0 \le h \le 1$。由于$\rho = \mu + \nu$，
$$ \int f (1 - h) \, d\nu = \int f h \, d\mu . $$ {#eq:radn-von-neumann}
这对有界可测的$f \ge 0$成立。对$\min(f, j)$应用@thm:mct-monotone，它对每个可测的$f \ge 0$也成立。

设 $Z = \{h = 1\}$。由 $f = \mathbf{1}_Z$，@eq:radn-von-neumann得 $0 = \int_Z h \, d\mu = \mu(Z)$，所以 $\nu(Z) = 0$也成立。现在取 $f = \mathbf{1}_{A \setminus Z} / (1 - h)$。式子 @eq:radn-von-neumann的左边是 $\nu(A \setminus Z) = \nu(A)$，右边是 $\int_A g \, d\mu$，当 $g = h / (1 - h)$在 $Z$上，$g = 0$在 $Z$上时成立。

在σ-有限情形下，把$X$拆成两两不交的集合$X_k$，每个集合的$\mu$-测度和$\nu$-测度都有限。有限情形在$X_k$上给出$g_k$。由两边的可数可加性可知，$g = \sum_k g_k \mathbf{1}_{X_k}$满足@eq:radn-rn。$\nu$取有符号测度的情形及唯一性见@exr:radn-rn-proof。
:::

这个证明是冯·诺依曼给出的。@fig:radn-von-neumann展示它对$\mu = m$和$\nu = 2x \, dx$在$[0, 1]$上如何应用。这里，$\rho$的密度是$1 + 2x$，表示$\Lambda$的函数是$h = \frac{2x}{1 + 2x}$，并且$g = \frac{h}{1 - h} = 2x$。

::: figure fig:radn-von-neumann {fig=n6-radn-von-neumann width=0.95}
冯·诺依曼对$\mu = m$和$\nu = 2x \, dx$在$[0, 1]$上的证明。左图：$\mu$的密度$1$，$\nu$的密度$2x$，$\rho = \mu + \nu$的密度$1 + 2x$。右图：函数$h = \frac{2x}{1 + 2x}$满足$\int f \, d\nu = \int f h \, d\rho$，取值始终在$0$与$1$之间；还有密度$g = \frac{h}{1 - h} = 2x$。
:::

::: definition def:radn-derivative (拉东–尼科迪姆导数)
@thm:radn-radon-nikodym中的函数$g$是$\nu$关于$\mu$的**拉东–尼科迪姆导数**，记作$\frac{d\nu}{d\mu}$。它在$\mu$几乎处处相等的意义下是唯一的。
:::

::: pitfall pit:radn-counting (测度$\mu$必须是σ-有限的)
设$\kappa$是$[0, 1]$上波莱尔集的计数测度。只有$\emptyset$是$\kappa$-零集，所以$m \ll \kappa$。若$m = g \cdot \kappa$，则对每个$x$都有$0 = m(\{x\}) = g(x)$，于是$m = 0$，这是错的。$[0, 1]$上的计数测度不是σ-有限的。
:::

这些导数遵循该记号的运算规则。

::: proposition prop:radn-chain-rule (链式法则)
设$\lambda$、$\nu$和$\mu$为σ-有限测度，且满足$\lambda \ll \nu \ll \mu$。

1. 对每个非负可测函数$f \ge 0$，有$\int f \, d\nu = \int f \frac{d\nu}{d\mu} \, d\mu$。
2. $\lambda \ll \mu$，且$\frac{d\lambda}{d\mu} = \frac{d\lambda}{d\nu} \frac{d\nu}{d\mu}$$\mu$-几乎处处。
:::

::: proof
第1部分对$\nu = \frac{d\nu}{d\mu} \cdot \mu$而言就是@eq:mct-density。对于第2部分，$\mu$-零集也是$\nu$-零集，从而也是$\lambda$-零集。在第1部分中取$f = \mathbf{1}_A \frac{d\lambda}{d\nu}$，得$\lambda(A) = \int_A \frac{d\lambda}{d\nu} \, d\nu = \int_A \frac{d\lambda}{d\nu} \frac{d\nu}{d\mu} \, d\mu$。@thm:radn-radon-nikodym中的唯一性完成了证明。
:::

::: check chk:radn-theorem
1. 求$\nu(A) = \int_A e^{-x} \, dx$在$[0, \infty)$上关于$\frac{d\nu}{dm}$的导数，并求$\frac{dm}{d\nu}$。
2. 在冯·诺依曼的证明中，为何函数 $\Lambda$ 在由函数类构成的 $L^2(\rho)$ 上是良定义的？
3. 设$\mu$和$\nu$为有限测度，且满足$\nu \le \mu$。证明$0 \le \frac{d\nu}{d\mu} \le 1$几乎处处成立。
:::
