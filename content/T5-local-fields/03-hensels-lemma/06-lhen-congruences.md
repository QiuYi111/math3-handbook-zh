---
title: 同余与解
---

本节中$K$是局部域，素元为$\pi$，剩余域$k$有$q$个元素。我们比较$\mathcal{O}$中多项式的零点与它们模幂$\pi^m$的零点。对于$\mathbb{Z}_p$，这就是$p$进数解与同余之间的关系。

::: definition def:lhen-primitive (原始零点)
一个点$a = (a_1, \dots, a_n) \in \mathcal{O}^n$是原始的，当且仅当$\max \lvert a_i \rvert = 1$，即当某个$a_i$是单位。设$f \in \mathcal{O}[x_1, \dots, x_n]$是一个形式，即次数至少为$1$的齐次多项式。一个**形式的原始零点**是原始点$a$，满足$f(a) = 0$。一个模$\pi^m$的原始零点是满足$f(a) \equiv 0 \pmod{\pi^m}$的原始点。
:::

::: lean def:lhen-primitive
:::

$K^n$中每个非零形式的零点，除以绝对值最大的坐标后，都变为本原的。

::: proposition prop:lhen-compactness (同余决定一切) {lean="none: the proof is long and is left to a later pass"}
设$K$为局部域，设$f_1, f_2, \dots$是$\mathcal{O}[x_1, \dots, x_n]$中的有限个或无限多个多项式。

1. 它们在$\mathcal{O}^n$中有公共零点，当且仅当对每个$m \geq 1$，它们模$\pi^m$有公共零点。
2. 如果它们都是形式，那么它们在$K^n$中有$0$以外的公共零点，当且仅当对每个$m \geq 1$，它们模$\pi^m$有本原公共零点。
:::

::: proof
两个结论中，一个方向由约化得到。对于另一个方向，令$Z_m$是所有满足$f_i(a) \equiv 0 \pmod{\pi^m}$（对所有$i$）的$a \in \mathcal{O}^n$的集合。对每个$i$，该条件只依赖于$a$模$\pi^m$，所以$Z_m$是有限多个模$\pi^m$的剩余类中若干类的并。这些类是闭集，所以$Z_m$是闭的。我们有$Z_1 \supseteq Z_2 \supseteq \cdots$，且由假设知每个$Z_m$都非空。由@thm:lcmp-locally-compact和@thm:tcpt-finite-product，空间$\mathcal{O}^n$是紧致的。所以所有$Z_m$的交非空，其中的点都是公共零点。

第二部分中，将$\mathcal{O}^n$换成所有本原点构成的集合。它是开集$\mathfrak{m}^n$的补集，所以是闭的且紧的。同样的论证得到一个本原公共零点。
:::

该命题并未说明$m$需要多大。反过来，如果模$\pi$的一个解是光滑的，那么有一个就够了。

::: proposition prop:lhen-smooth (光滑零点可提升) {lean="none: the proof needs Hensel's lemma in several unknowns, which Mathlib does not have"}
设$K$为局部域，$f \in \mathcal{O}[x_1, \dots, x_n]$。称$f$模$\pi^m$的零点$a$为光滑的，如果对某个$j$有$\partial f/\partial x_j(a) \not\equiv 0 \pmod \pi$。

1. 每一个模$\pi$的光滑零都是$\mathcal{O}^n$中一个零的约化。
2. 模$\pi^m$的每个光滑零点上恰有$q^{n - 1}$个模$\pi^{m + 1}$的零点，且它们都是光滑的。所以若$N$是模$\pi$的光滑零点数，则模$\pi^m$的光滑零点数为$N q^{(n - 1)(m - 1)}$。
:::

::: proof
1. 选择$j$，使其导数模$\pi$不为$0$，并固定$a$的一个提升的其余坐标。那么$f$是$x_j$的多项式，模$\pi$有单根，而@prop:lhen-newton可将其提升。
2. 设$a \in \mathcal{O}^n$表示模$\pi^m$的零点。它上方的点是$a + \pi^mh$，其中$h$在$\mathcal{O}^n$中，模$\pi$。由于$2m \geq m + 1$，
$$ f(a + \pi^mh) \equiv f(a) + \pi^m\sum_j \frac{\partial f}{\partial x_j}(a)\,h_j \pmod{\pi^{m + 1}} . $$ {#eq:lhen-smooth}
写成$f(a) = \pi^mr$。条件是$k$上的线性方程$\sum_j \partial f/\partial x_j(a)\,h_j \equiv -r \pmod \pi$。它的某个系数不为$0$，所以有$q^{n - 1}$个解。模$\pi$的导数不变，所以新的零点是光滑的。
:::

当$m = 1$时，光滑零点就是概形$\bar f = 0$在$k$上的光滑点（几何意义下）。从模$\pi^{m + 1}$的零点到模$\pi^m$的零点的映射，它们在每个光滑零点上方看起来都一样。

::: example ex:lhen-cubic-curve (模 5、25 和 125 的三次曲线)
设$f(x, y) = y^2 - x^3 - x - 1$，定义在$\mathbb{Z}_5$上。模$5$它有$8$个零点。
$$ (0, \pm1) , \quad (2, \pm1) , \quad (3, \pm1) , \quad (4, \pm2) . $$
在所有这些零点处$\partial f/\partial y = 2y \neq 0$，所以它们都是光滑的。由@prop:lhen-smooth可知，模$25$有$40$个零点，模$125$有$200$个零点。在$(0, 1)$上方，模$25$的零点是$(0, 1)$、$(5, 16)$、$(10, 6)$、$(15, 21)$、$(20, 11)$。$(5s, 1 + 5t)$的方程是$2t \equiv s \pmod 5$，这是所有$25$个提升所构成的方阵中的一条直线（@fig:lhen-smooth）。
:::

::: figure fig:lhen-smooth {fig=t5-lhen-smooth width=0.95}
左：$y^2 = x^3 + x + 1$模$5$的$8$个零点。右：模$25$中位于$(0, 1)$上方的$25$个点。其中五个实心点是模$25$的零点，它们共线。
:::

::: example ex:lhen-node (一个奇点)
方程$y^2 = x^3 + x^2$和$y^2 = x^3 + x^2 + 5$模$5$一致。它们在那里有$4$个零点：三个光滑零点$(3, \pm1)$和$(4, 0)$，以及奇点$(0, 0)$。在$(0, 0)$上方，第一个方程的所有$25$个提升都是模$25$的零点，模$125$共有$225$个零点。第二个方程在$(0, 0)$上方没有零点，因为当$x = 5s$、$y = 5t$时，两边模$25$相差$5$（@fig:lhen-node）。在奇点上方，提升的个数取决于系数的下一位数字。一个模$\pi$的零点在那里得不出任何结论。
:::

::: figure fig:lhen-node {fig=t5-lhen-node width=0.95}
模$25$在奇点$(0, 0)$（模$5$）上方的$25$个点，两个方程具有相同的约化。对于$y^2 = x^3 + x^2$，这些点都是模$25$的零点。对于$y^2 = x^3 + x^2 + 5$，没有点是零点。@prop:lhen-smooth的法则会给出五个。
:::

怎样判断给定的方程在$\mathcal{O}^n$中是否有零点？对一个方程$f = 0$，我们在模$\pi, \pi^2, \dots$下搜索。如果某个$m$没有零点，那么$\mathcal{O}^n$中也没有零点。如果能找到$a$和$j$使$\lvert f(a) \rvert < \lvert \partial f/\partial x_j(a) \rvert^2$成立，那么有零点。若$f$在$\mathcal{O}^n$中没有零点，或者有一个导数为$0$以外的零点，这两种情形必有一种发生。第12章对二次型做这件事，那里只需几位数字就够了。

::: pitfall pit:lhen-primitive-needed (模一个幂的型的零点)
对于次数为$d$的形式，$\pi^r\mathcal{O}^n$中每个点都是模$\pi^{dr}$的零点。所以次数为$d \geq 2$的形式对每个$m \geq 2$都有模$\pi^m$的非零零零点：取$r = m - 1$。形式$x^2 + y^2$在$\mathbb{Z}_3$上有零点$(3, 3)$模$9$，但没有本原零点，而在$\mathbb{Q}_3^2$中它只有零点$(0, 0)$。@prop:lhen-compactness中的“本原”一词是必要的。
:::

::: check chk:lhen-congruences
1. $x^2 + y^2 - 1$模$3$、$9$和$27$各有几个零？
2. 证明$x^2 - 2y^2$模$4$没有本原零点。这对$\mathbb{Q}_2$中的方程$x^2 = 2y^2$意味着什么？
3. 方程 $x^2 = 17$在模 $16$下有 $4$个解。为何@prop:lhen-smooth不适用？
:::
