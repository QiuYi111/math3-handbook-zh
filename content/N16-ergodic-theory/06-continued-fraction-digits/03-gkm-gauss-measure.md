---
title: 高斯测度
---

勒贝格测度不是不变的：集合$\{ x : a_1(x) = 1 \}$的长度是$\frac12$，但它的原像长度是$\sum_k m(I(k, 1)) = \sum_k \frac{1}{(k + 1)(2k + 1)} = 0.386$。

::: definition def:gkm-gauss-measure (高斯测度)
**高斯测度**是$[0, 1)$上具有$\mu$的概率测度。
$$ \mu(E) = \frac{1}{\log 2} \int_E \frac{dx}{1 + x} . $$ {#eq:gkm-gauss-measure}
:::

区间$(a, b)$的测度是$\mu((a, b)) = \log_2 \frac{1 + b}{1 + a}$。密度介于$\frac{1}{2 \log 2} = 0.7213$和$\frac{1}{\log 2} = 1.4427$之间，所以
$$ \frac{1}{2 \log 2} \, m(E) \le \mu(E) \le \frac{1}{\log 2} \, m(E) $$ {#eq:gkm-compare}
对每个博雷尔集$E$都成立。所以$m$和$\mu$的零测集相同。

::: theorem thm:gkm-gauss-measure (高斯测度的不变性)
映射$G$保持高斯测度不变，所以$([0, 1), \mu, G)$是一个系统。
:::

::: proof
@ex:mps-gauss验证了$\mathcal{L}\rho = \rho$，其中$\rho$是$\mu$的密度。下面用区间给出证明。形如$[0, t)$、满足$0 < t \le 1$的集合构成一个π系统，并且生成博雷尔集，所以由@prop:mps-pi-system可知，只需检验这些集合。除去有理数后，集合$G^{-1}[0, t)$是区间$(\frac{1}{k + t}, \frac1k)$的并集，其中$k \ge 1$。所以
$$ \mu(G^{-1}[0, t)) = \sum_{k \ge 1} \log_2 \frac{1 + \frac1k}{1 + \frac{1}{k + t}} = \sum_{k \ge 1} \Big( \log_2 \frac{k + 1}{k + 1 + t} - \log_2 \frac{k}{k + t} \Big) . $$
这个和式逐项相消后等于$\log_2(1 + t) = \mu([0, t))$，因为$\log_2 \frac{K + 1}{K + 1 + t} \to 0$。
:::

在@fig:gkm-map中，$E$的原像的高斯测度相加等于$E$的测度。

::: figure fig:gkm-map {fig=n16-gkm-map width=0.75}
$G$的前几条分支，纵轴为$E = [0.4, 0.7]$，横轴为其原像。我们有$\mu(E) = 0.2801$，前三个原像的测度分别为$0.1102$、$0.0479$和$0.0268$。
:::

## 密度从何而来

证明检验了密度，但并未说明如何求得它。映射$G$忽略了首位数字。我们将在第二个坐标$y$中保留被忽略的数字：当$x$变为$Gx$时，那么$y$获得新的首位数字$a_1(x)$。

::: proposition prop:gkm-extension (高斯映射的自然延拓)
在$X \times X$上，令
$$ \widehat{G}(x, y) = \Big( Gx, \ \frac{1}{a_1(x) + y} \Big) , \qquad \widehat\mu(E) = \frac{1}{\log 2} \iint_E \frac{dx \, dy}{(1 + xy)^2} . $$ {#eq:gkm-extension}

1. 映射$\widehat{G}$是从$X \times X$到自身的单射，并保持概率$\widehat\mu$。
2. 第一个坐标把$\widehat\mu$映为$\mu$。
3. 系统$(X \times X, \widehat\mu, \widehat{G})$与$(X, \mu, G)$的自然扩展是同构的。
:::

::: proof
1. 每个点$(u, v) \in X \times X$恰有一个原像：$a_1(x)$必须是$k = a_1(v)$，然后$y = \frac1v - k$和$x = \frac{1}{k + u}$。在带状区域$a_1(x) = k$上，有$u = \frac1x - k$和$v = \frac{1}{k + y}$。所以雅可比行列式的绝对值为$x^{-2} (k + y)^{-2}$，且$1 + uv = \frac{1/x + y}{k + y} = \frac{1 + xy}{x (k + y)}$。因此$(1 + uv)^{-2} \, du \, dv = (1 + xy)^{-2} \, dx \, dy$。由变量替换公式（@thm:cvar-change-of-variables），$\widehat{G}$在每个带状区域上保持测度$\widehat\mu$。这些带状区域的像互不相交，并且覆盖了$X \times X$。
2. 对$0 < x < 1$，有$\int_0^1 \frac{dy}{(1 + xy)^2} = \frac1x \big( 1 - \frac{1}{1 + x} \big) = \frac{1}{1 + x}$。所以这个像的密度是$\mu$的密度，且$\widehat\mu$是一个概率。
3. @thm:mps-natural-extension的自然扩张中的一个点是$X$中的历史$(x_0, x_1, \dots)$，满足$G x_{i+1} = x_i$。把$(x, y)$映为$\widehat{G}^{-i}(x, y)$的第一个坐标构成的历史。由$y = [0; b_1, b_2, \dots]$，得到$x_0 = x$和$x_i = [0; b_i, \dots, b_1, a_1, a_2, \dots]$。所以这个映射是一一的，并且是满射，因为可以从历史中读出$b_i = a_1(x_i)$。这个映射可测，它的逆也可测，因为$y$是数$[0; a_1(x_1), \dots, a_1(x_n)]$的极限。它把$\widehat{G}$映为自然扩张的映射。对每个$n$，坐标$x_n$服从分布$\mu$（由1和2）。由@thm:mps-natural-extension的第1部分可知，这样的概率只有一个。
:::

密度$(1 + xy)^{-2}$关于$x$和$y$对称。所以从右向左读数字时，这些数字服从相同的分布。

由@fig:gkm-extension可知，$\widehat{G}$的作用类似@prop:mps-baker中的面包师映射，只是带状区域有无穷多条。

::: figure fig:gkm-extension {fig=n16-gkm-extension width=0.95}
左：方形，上面画有$\widehat\mu$的密度取常数的曲线，以及带状区域$a_1(x) = 1, 2, 3$。右：它们在$\widehat{G}$下的像，即带状区域$a_1(y) = 1, 2, 3$。一条带与它的像测度相同。
:::

@eq:gkm-matrix中的因子是对称的。所以转置乘积（其行向量为$(p_{n-1}, q_{n-1})$和$(p_n, q_n)$）就是数字按相反顺序排列时的乘积。它的第二列给出
$$ \frac{q_{n-1}}{q_n} = [0; a_n, a_{n-1}, \dots, a_1] . $$ {#eq:gkm-reverse}
如果我们把$\widehat{G}$的公式也用于$y = 0$，那么$\widehat{G}^n(x, 0) = \big( G^n x, \frac{q_{n-1}(x)}{q_n(x)} \big)$（见@exr:gkm-pair-law）。

::: check chk:gkm-gauss-measure
1. 对等级为$1$的区间$I(k)$计算$\mu(I(k))$。
2. 计算 $\mu(I(1, 2))$，并与长度 $\frac{1}{12}$进行比较。
3. $\widehat{G}$把$X \times X$中带状区域$a_1(x) = 1$内的哪个点映到自身？
:::
