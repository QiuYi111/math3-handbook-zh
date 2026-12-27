---
title: 集合的和
---

对于集合$A$和$B$在$\mathbb{R}^n$中，设$A + B = \{ a + b : a \in A, \ b \in B \}$。集合$E + B(0, r)$是所有点到$E$的距离小于$r$的点的集合。对于较小的$r$，它为$E$增加了一层厚度$r$，因此其体积知晓周长。

::: example ex:isop-sum (一个正方形和一个圆盘)
设$Q$为闭单位正方形，$B$为半径为$r$的闭圆盘。则$Q + B$由$Q$、四个边长为$1$和$r$的矩形，以及四个圆盘的四分之一组成，见@fig:isop-sum。所以
$$ |Q + B| = 1 + 4r + \pi r^2 . $$ {#eq:isop-square-disc}
第一项是$Q$的面积，$r$的系数是其周长，最后一项是$B$的面积。另一方面$(|Q|^{1/2} + |B|^{1/2})^2 = 1 + 2 \sqrt\pi \, r + \pi r^2$。由于$2 \sqrt\pi = 3.545 < 4$，该和大于此数。数$4$和$3.545$分别是边长为$1$的正方形和圆的周长。
:::

::: figure fig:isop-sum {fig=n20-isop-sum width=0.95}
单位正方形与半径为$r = 0.4$的圆的面积之和。矩形的总面积为$4r$，四个角构成一个面积为$\pi r^2$的圆。
:::

## Brunn-Minkowski 不等式

两个紧集的和是紧集，两个开集的和是开集。对于可测集，其和未必可测。因此我们说一个包含它的可测集。

::: theorem thm:isop-brunn-minkowski (Brunn 与 Minkowski)
设$n \ge 1$，设$A, B \subset \mathbb{R}^n$是可测且非空的，设$C$是可测的，且满足$A + B \subset C$。则
$$ |C|^{1/n} \ge |A|^{1/n} + |B|^{1/n} . $$ {#eq:isop-brunn-minkowski}
:::

这就是**Brunn-Minkowski 不等式**。在$1$维时，它表示$|C| \ge |A| + |B|$。

::: proof
*步骤1：盒子。* 设$A$和$B$为开口盒子，其边$a_i$和$b_i$平行于坐标轴。则$A + B$是一个边为$a_i + b_i$的盒子。由@prop:lag-am-gm
$$ \frac{|A|^{1/n} + |B|^{1/n}}{|A + B|^{1/n}} = \prod_i \Big( \frac{a_i}{a_i + b_i} \Big)^{1/n} + \prod_i \Big( \frac{b_i}{a_i + b_i} \Big)^{1/n} \le \frac1n \sum_i \frac{a_i + b_i}{a_i + b_i} = 1 . $$

*第 2 步：有限个互不相交的开长方体之并。* 我们对$A$和$B$中长方体个数的总和作归纳。可设$A$至少包含两个长方体。两个互不相交的开长方体在某个坐标$i$上有不相交的区间。因此存在实数$c$，使得$A^+ = A \cap \{x_i > c\}$和$A^- = A \cap \{x_i < c\}$都非空，且各自包含的长方体数都少于$A$。令$\theta^\pm = \frac{|A^\pm|}{|A|}$，则$\theta^+ + \theta^- = 1$。我们平移$B$，使得位于同一超平面$\{x_i = c\}$两侧的集合$B^+$和$B^-$满足$|B^\pm| = \theta^\pm |B|$。它们包含的长方体数不超过$B$。集合$A^+ + B^+$和$A^- + B^-$位于$\{x_i = 2c\}$的两侧。所以由归纳假设
$$ |A + B| \ge \sum_\pm \big( |A^\pm|^{1/n} + |B^\pm|^{1/n} \big)^n = \sum_\pm \theta^\pm \big( |A|^{1/n} + |B|^{1/n} \big)^n = \big( |A|^{1/n} + |B|^{1/n} \big)^n . $$

*第 3 步：紧集。* 设$A_j$是所有边长为$2^{-j}$、闭包与$A$相交的开二进制立方体的并，类似地定义$B_j$。则$|A_j| \ge |A|$和$|B_j| \ge |B|$。$A_j + B_j$中每一点的每个坐标，与$A + B$中某一点的距离至多为$2^{1-j}$。这些紧集$A + B$的邻域逐步收缩到它，所以$\limsup_j |A_j + B_j| \le |A + B|$。现在用第 2 步。

*第4步：可测集。* 取非空紧集 $A' \subset A$ 和 $B' \subset B$。则 $|C|^{1/n} \ge |A'|^{1/n} + |B'|^{1/n}$ 由第3步得出。对 $A'$ 和 $B'$ 取上确界，得到结论。
:::

## 作为导数的等周不等式

我们得到@thm:isop-inequality的一个第二证明。设$E$是一个非空有界开集，其边界属于类$C^\infty$。由@eq:isop-brunn-minkowski
$$ |E + B(0, r)| \ge \big( |E|^{1/n} + r \omega_n^{1/n} \big)^n \ge |E| + n r \, \omega_n^{1/n} |E|^{(n-1)/n} . $$ {#eq:isop-minkowski-lower}
对于上界，设 $F = \overline{E}$ 和 $d(x) = d(x, F)$。外法向量 $\nu$ 在紧集 $\partial E$ 上是利普希茨连续的，利普希茨常数为 $C$。点 $x$ 满足 $d(x) = t > 0$，其最近点为 $y \in \partial E$。向量 $x - y$ 在点 $y$ 处垂直于 $\partial E$，且指向 $E$ 外侧，因此 $x = y + t \nu(y)$。故 $\{d = t\}$ 是映射 $\partial E$ 的像中的点，该映射的利普希茨常数为 $1 + Ct$。所以 $\mathcal{H}^{n-1}(\{d = t\}) \le (1 + Ct)^{n-1} P(E)$。由 @prop:arco-tubes
$$ |E + B(0, r)| \le |F| + \int_0^r \mathcal{H}^{n-1}(\{d = t\}) \, dt \le |E| + r (1 + Cr)^{n-1} P(E) . $$
两边减去$|E|$，除以$r$，并令$r \to 0$。得到$P(E) \ge n \omega_n^{1/n} |E|^{(n-1)/n}$。对于可测集$E$，若$|E|$和$P(E)$有限，使用@cor:fper-smooth-sets中的集合。

这个证明很短。它几乎没有说明取等号的集合是什么样的。

## 函数的形式

对于$0 < \lambda < 1$，集合$(1 - \lambda) A$和$\lambda B$的体积分别为$(1 - \lambda)^n |A|$和$\lambda^n |B|$。因此@eq:isop-brunn-minkowski给出关于包含$(1 - \lambda) A + \lambda B$的可测集$C$的表达式$|C|^{1/n} \ge (1 - \lambda) |A|^{1/n} + \lambda |B|^{1/n}$。由均值的加权不等式可知右边至少为$|A|^{(1 - \lambda)/n} |B|^{\lambda/n}$。在较弱的形式$|C| \ge |A|^{1 - \lambda} |B|^\lambda$中，维度已消失。该形式也有函数版本。

::: theorem thm:isop-prekopa-leindler (普雷科帕与莱因德尔)
设$n \ge 1$和$0 < \lambda < 1$。设$f, g, h \colon \mathbb{R}^n \to [0, \infty]$是可测的，且
$$ h \big( (1 - \lambda) x + \lambda y \big) \ge f(x)^{1 - \lambda} g(y)^\lambda \qquad \text{for all } x, y \in \mathbb{R}^n , $$ {#eq:isop-pl-condition}
其中$0 \cdot \infty = 0$。然后
$$ \int h \, dx \ge \Big( \int f \, dx \Big)^{1 - \lambda} \Big( \int g \, dx \Big)^\lambda . $$ {#eq:isop-prekopa-leindler}
:::

这就是**Prékopa-Leindler 不等式**。函数$1_A$、$1_B$和$1_C$给出$|C| \ge |A|^{1 - \lambda} |B|^\lambda$。

::: proof
*一维情形。* 若$f = 0$或$g = 0$处处成立，则右边为$0$。否则把$f$和$g$换为$\min(f, m)$和$\min(g, m)$。条件仍然成立；由单调收敛，只需处理这些函数。现在把$f$和$g$分别除以它们的上确界$\alpha$和$\beta$，把$h$除以$\alpha^{1 - \lambda} \beta^\lambda$。条件和结论都不变。所以设$\sup f = \sup g = 1$。对$0 < t < 1$，集合$\{f > t\}$和$\{g > t\}$都非空，并且由@eq:isop-pl-condition
$$ (1 - \lambda) \{f > t\} + \lambda \{g > t\} \subset \{h > t\} . $$
我们在$1$维中使用@thm:isop-brunn-minkowski，并对$t$积分。层饼公式给出
$$ \int h \ge \int_0^1 |\{h > t\}| \, dt \ge (1 - \lambda) \int f + \lambda \int g \ge \Big( \int f \Big)^{1 - \lambda} \Big( \int g \Big)^\lambda . $$

*$n \ge 2$ 维。* 我们在零测集上把$f$和$g$改为更小的 Borel 函数，把$h$改为更大的函数。条件仍然成立。记$x = (y, s)$，其中$y \in \mathbb{R}^{n-1}$，$s \in \mathbb{R}$。令$f_1(y) = \int f(y, s) \, ds$，并用同样的方式定义$g_1$和$h_1$。由 Tonelli 定理，它们是 Borel 函数。令$y = (1 - \lambda) y_0 + \lambda y_1$。函数$f(y_0, \cdot)$、$g(y_1, \cdot)$和$h(y, \cdot)$满足$1$维中的条件，所以$h_1(y) \ge f_1(y_0)^{1 - \lambda} g_1(y_1)^\lambda$。这正是$n - 1$维中$f_1, g_1, h_1$的条件，归纳可得结论。
:::

一个函数$f \ge 0$在所有$\lambda$上满足$f((1 - \lambda) x + \lambda y) \ge f(x)^{1 - \lambda} f(y)^\lambda$，称为*对数凹函数*。归纳步骤表明，对数凹函数在某些变量上的积分是其余变量的对数凹函数。

::: check chk:isop-brunn-minkowski
1. 求单位正方形$A$及边长为$b$的正方形$B$在同一位置时的$|A + B|$，并与@eq:isop-brunn-minkowski比较。
2. 为什么$A$和$B$在@thm:isop-brunn-minkowski中不能为空？
3. 在证明的第 2 步中，哪里用到了$B \cap \{x_i > c\}$的体积随$B$的位置连续变化？
:::
