---
title: 一种观点：从p进数看特征p
---

$W$从特征$p$通向特征$0$。也有反向的路径。设$\mathcal{O}$是$\mathbb{C}_p$（@def:lext-complex）的赋值环，满足$\lvert p \rvert = \frac1p$。域$\mathbb{C}_p$是代数闭的（@thm:lext-complex），所以$\mathcal{O}$中每个元素在$\mathcal{O}$中都有$p$次根。设$R$为所有序列的集合
$$ x = (x^{(0)}, x^{(1)}, x^{(2)}, \ldots) , \qquad x^{(m)} \in \mathcal{O} , \quad (x^{(m + 1)})^p = x^{(m)} . $$ {#eq:lwit-tilt}
所以$x$是元素$x^{(0)}$，即选取了一个$p$次根、这个根的$p$次根，依此类推。

::: proposition prop:lwit-tilt (一个来自$\mathbb{C}_p$的完美环) {lean="none: Mathlib has the tilt of a ring with its valuation, but not its identification with the ring of the book for the complex p-adic numbers"}
运算如下
$$ (xy)^{(m)} = x^{(m)}y^{(m)} , \qquad (x + y)^{(m)} = \lim_{j \to \infty} (x^{(m + j)} + y^{(m + j)})^{p^j} $$ {#eq:lwit-tilt-sum}
$R$是一个整环且是特征为$p$的完美环。函数$\lvert x \rvert = \lvert x^{(0)} \rvert$满足$\lvert xy \rvert = \lvert x \rvert\lvert y \rvert$和$\lvert x + y \rvert \leq \max(\lvert x \rvert, \lvert y \rvert)$。映射$R \to \mathcal{O}/p\mathcal{O}$、$x \mapsto x^{(0)} + p\mathcal{O}$是一个满射环同态。
:::

::: proof
设$R'$是$\mathcal{O}/p\mathcal{O}$中满足$z_{m + 1}^p = z_m$的序列$(z_0, z_1, \ldots)$的集合。$\mathcal{O}/p\mathcal{O}$的弗罗贝尼乌斯映射是环同态，所以$R'$是逐分量运算的环，且$pR' = 0$。$p$次幂映射把$(z_0, z_1, \ldots)$映到$(z_0^p, z_0, z_1, \ldots)$。它是双射，所以$R'$是完美环。

模$p$的约化是映射$R \to R'$，我们证明它是双射。设$(z_m) \in R'$，并设$b_m \in \mathcal{O}$是$z_m$的任一提升。则$b_{m + 1}^p \equiv b_m$模$p$。由@lem:lwit-congruence，序列$b_{m + j}^{p^j}$（$j = 0, 1, \ldots$）是柯西序列，其极限$x^{(m)}$与提升的选取无关。有$(x^{(m + 1)})^p = x^{(m)}$和$x^{(m)} \equiv b_m$模$p$。所以$x \in R$是一个原像。它是唯一的：若$x'$是另一个原像，取$b_m = x'^{(m)}$，则该序列是常数序列。

我们将$R'$的环结构转移到$R$。对$x$与$y$的和，元素$x^{(m)} + y^{(m)}$是提升，由此得到@eq:lwit-tilt-sum。对乘积，提升$x^{(m)}y^{(m)}$本身就是$R$中的元素。$\lvert x \rvert$的规则来自$\mathbb{C}_p$中的规则，因为$\lvert x^{(j)} + y^{(j)} \rvert^{p^j} \leq \max(\lvert x \rvert, \lvert y \rvert)$。若$xy = 0$，则$x^{(0)} = 0$或$y^{(0)} = 0$，于是该序列的所有项都是$0$。最后的映射是到$z_0$的投影，它是满射，因为$p$次根存在。
:::

::: example ex:lwit-tilt-elements (R 中的两个元素)
选取根并填入$p^\flat = (p, p^{1/p}, p^{1/p^2}, \ldots)$。这个环的元素$R$的特征为$p$，其绝对值为$\frac1p$。因此$p^\flat$是代替数字$p$的变量。

选取单位根并令$\varepsilon = (1, \zeta_p, \zeta_{p^2}, \ldots)$。在$\mathbb{C}_p$中第一项是$1$，但在$R$中$\varepsilon \neq 1$。设$p$为奇数。由@eq:lwit-tilt-sum，$(\varepsilon - 1)^{(0)}$是$(\zeta_{p^j} - 1)^{p^j}$的极限。我们有$\lvert \zeta_{p^j} - 1 \rvert = p^{-1/(p^{j - 1}(p - 1))}$，所以$\lvert \varepsilon - 1 \rvert = p^{-p/(p - 1)}$。
:::

现在两种方式相遇了。环$R$是完美的，所以可以构造$W(R)$。在@thm:lwit-universal中取$A = R$、$B = \mathcal{O}$、$J = p\mathcal{O}$以及命题中的映射$h: R \to \mathcal{O}/p\mathcal{O}$。映射$\tau$是$x \mapsto x^{(0)}$，因为它是乘法的，并且提升$h$。所以存在唯一的$h$上的环同态$\theta$，且
$$ \theta: W(R) \to \mathcal{O} , \qquad \theta\Big( \sum_{i \geq 0} [x_i]\,p^i \Big) = \sum_{i \geq 0} x_i^{(0)}p^i . $$ {#eq:lwit-theta}
这就是*丰泰纳$\theta$映射*。它是满射，因为$h$是满射，且可以逐个修正一次$p$的幂。元素$[p^\flat] - p$在核中。它生成核[@fontaine1982；@farguesfontaine2018]。我们不证明这一点。在$W(R)$中，字母$p$与变量$[p^\flat]$不同，而$\theta$使它们相等。

该构造不需要整个$\mathbb{C}_p$。设$K$是特征为$0$的域，关于一个满足$\lvert p \rvert < 1$的非阿基米德绝对值完备。若该绝对值不离散，且$p$次幂映射在$\mathcal{O}_K/p\mathcal{O}_K$上是满射，则称它为*完美oid域*。同样的序列（现在取值于$K$）给出特征为$p$的完美完备域$K^\flat$，称为$K$的*倾斜*。两个事实说明了它的用处，我们不加证明地陈述 [@scholze2012]：$K$与$K^\flat$的有限扩张彼此对应，次数相同。特别地，域$\mathbb{Q}_p(p^{1/p}, p^{1/p^2}, \ldots)$与域$\mathbb{F}_p((t))$的绝对伽罗瓦群同构。第二个事实是丰泰纳–温滕贝格尔的定理。$\mathbb{Q}_p$的有限扩张都不是完美oid域，因为它的绝对值是离散的。在$\mathbb{Z}_p$中，序列@eq:lwit-tilt的首项只是特希米勒代表元，所以这些序列构成小子域$\mathbb{F}_p$。这些域和环的理论见 T14。

::: check chk:lwit-view
1. 在$R$中计算$(1 + 1)^{(0)}$。$x \mapsto x^{(0)}$是可加的吗？
2. $R$中哪个元素是$p^\flat$的$p$次根？
3. $\theta$是否是单射的？
:::
