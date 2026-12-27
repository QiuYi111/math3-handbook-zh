---
title: 纯超越扩张与吕罗特定理
---

超越度为$n$的最简单扩张是有理函数域$K(t_1, \dots, t_n)$。本节探讨$K(t)$的哪些子域仍形如$K(t)$。吕罗特定理指出，除了$K$本身之外，所有这样的子域都确实如此。

## 纯超越扩张

::: definition def:aclo-pure (纯超越扩张)
一个扩张$L/K$是**纯粹超越扩张**，当且仅当$L = K(B)$对于一组$B$在$K$上代数无关。
:::

::: lean def:aclo-pure
:::

那么$B$是一个超越基，且$L$同构于变量为$x_b$、$b \in B$的有理函数域。由@thm:aclo-degree-invariant，每个扩张$L/K$都是某个纯超越扩张$K \subseteq K(B) \subseteq L$的代数扩张，如@fig:aclo-tower所示。

$K(t)$相对于由一个有理函数生成的子域的次数容易计算。

::: lemma lem:aclo-rational-degree (有理函数的次数)
设$t$关于$K$是超越的，并设$u = f(t)/g(t)$，其中$f, g \in K[t]$互素且$u \notin K$。则$u$关于$K$是超越的，且
$$ [K(t) : K(u)] = \max(\deg f, \deg g) . $$
$t$关于$K(u)$的最小多项式是$f(X) - u\,g(X)$除以其首项系数。
:::

::: proof
设$m = \max(\deg f, \deg g)$和$F(X) = f(X) - u\,g(X)$。则$F(t) = 0$。$F$中$X^m$的系数为$a - ub$，其中$a$和$b$分别是$X^m$在$f$和$g$中的系数，且二者不同时为 0。该系数不为 0，因为$u \notin K$。所以$F$的次数为$m \geq 1$，且$t$关于$K(u)$是代数的。若$u$关于$K$是代数的，则由@thm:fext-algebraic-tower可知$t$也是代数的。因此$u$是超越的，且$K[u]$是多项式环。

最后还需证明$F$在$K(u)$上不可约。将$F$看作$K[u][X] = K[X][u]$中的元素。作为$u$在$K[X]$上的多项式，它是$f(X) - g(X)\,u$，次数为 1，其系数$f$和$g$互素。在$K[X][u]$中的一个因式分解里，有一个因子关于$u$的次数为 0，即一个多项式$h(X)$，它同时整除$f$和$g$。因此$h$是常数，且$F$在$K[u][X]$中不可约。它在$K[u]$上是本原的，因为若其系数有公因式，该公因式将是一个关于$X$的次数为 0 的因子。由@prop:pring-irreducible-over-fraction-field，$F$在$K(u)[X]$中不可约。
:::

::: lean lem:aclo-rational-degree
:::

所以 $[\mathbb{Q}(t) : \mathbb{Q}(t^2)] = 2$，最小多项式为 $X^2 - t^2$。特别地，$K(u) = K(t)$当且仅当 $u = (at + b)/(ct + d)$，且满足 $ad - bc \neq 0$。

## 吕罗特定理

下一个结果是**吕罗特定理**，由吕罗于 1876 年证明 [@luroth1876]。它描述了$K$与$K(t)$之间的每一个域。

::: theorem thm:aclo-luroth (吕罗特定理)
设$t$关于$K$是超越的，且$M$是一个满足$K \subsetneq M \subseteq K(t)$的域。则对某个$u \in M$，有$M = K(u)$。因此$M$关于$K$是纯超越的，超越度为 1。
:::

::: lean thm:aclo-luroth
:::

证明在$t$关于$M$的最小多项式的系数中找到$u$。整个证明分为五步。

::: proof
**第一步：$K(t)/M$是有限的。** 取$v \in M \setminus K$。由@lem:aclo-rational-degree，$[K(t) : K(v)]$是有限的，且$K(v) \subseteq M$。因此$n = [K(t) : M]$是有限的。设
$$ P(X) = X^n + a_{n-1}X^{n-1} + \dots + a_0 \in M[X] $$
是$t$关于$M$的最小多项式。

**第二步：选取$u$。** 有某个$a_j$不属于$K$，否则$t$关于$K$就是代数的。设$u = a_j$，并写$u = f(t)/g(t)$，其中$f, g \in K[t]$互素。设$m = \max(\deg f, \deg g)$。则$K(u) \subseteq M$，所以由@lem:aclo-rational-degree和塔律得$m = [K(t) : K(u)] \geq [K(t) : M] = n$。

**第三步：消去分母。** 将$P$乘以一个多项式$c(t) \in K[t]$，使$Q(t, X) = c(t)P(X)$属于$K[t][X]$，且在其中是本原的。$Q$中$X^n$的系数是$c(t)$，$X^j$的系数是$c(t)f(t)/g(t)$，它们都是$t$的多项式。由于$f$与$g$互素，$g$整除$c$。所以$Q$关于$t$的次数至少为$\deg c \geq \deg g$，也至少为$\deg c - \deg g + \deg f \geq \deg f$。即$\deg_t Q \geq m$。

**第四步：二元多项式。** 设
$$ G(t, X) = f(X)g(t) - f(t)g(X) = g(t)\big(f(X) - u\,g(X)\big) . $$
多项式$f(X) - u\,g(X) \in M[X]$有根$t$，所以$P$在$M[X]$中整除它。因此$Q$在$K(t)[X]$中整除$G = g(t)\bigl(f(X) - u\,g(X)\bigr)$。由在环$K[t]$上的@lem:pring-divides-primitive，有$G = QR$与$R \in K[t][X]$。$G$关于$t$的次数至多为$m$，且$\deg_t Q \geq m$，所以$R$不含$t$：$R \in K[X]$。

**第五步：在$X$中比较次数。** 假设$R$在某个代数闭包$\overline{K}$中有根$\alpha$。那么$G(t, \alpha) = f(\alpha)g(t) - f(t)g(\alpha) = 0$。若$g(\alpha) \neq 0$，则$u = f(t)/g(t) = f(\alpha)/g(\alpha)$是常数，与$u \notin K$矛盾。若$g(\alpha) = 0$，则$f(\alpha) = 0$也成立，与$\gcd(f, g) = 1$矛盾。因此$R$是非零常数，且$G$和$Q$关于$X$的次数相同。由@lem:aclo-rational-degree的证明中的计算，$G$关于$X$的次数为$m$，而$Q$关于$X$的次数为$n$。所以$m = n$，且$[K(t) : K(u)] = [K(t) : M]$。由于$K(u) \subseteq M$，塔律给出$M = K(u)$。
:::

::: example ex:aclo-luroth (Q(t) 子域的生成元)
1. $M = \mathbb{Q}(t^2, t^3)$包含$t = t^3/t^2$，所以$M = \mathbb{Q}(t)$。
2. $M = \mathbb{Q}(t^4, t^6)$包含$t^2 = t^6/t^4$，且$t^4$和$t^6$都是$t^2$的幂。所以$M = \mathbb{Q}(t^2)$，它在$\mathbb{Q}(t)$中的指数为 2。
3. $M = \mathbb{Q}(t + 1/t, t^2 + 1/t^2)$等于$\mathbb{Q}(t + 1/t)$，因为$t^2 + 1/t^2 = (t + 1/t)^2 - 2$。证明将生成元作为系数找出：$t$关于$M$的最小多项式是$X^2 - (t + 1/t)X + 1$。
4. 有理函数域$M$由满足$h(t) = h(-t)$的函数组成，其扩张次数为$[\mathbb{Q}(t) : M] = 2$，因为$t \mapsto -t$是阶为2的自同构，其不动域为$M$（@thm:ftgt-artin）。$t$关于$M$的最小多项式是$X^2 - t^2$，所以$M = \mathbb{Q}(t^2)$。
:::

## 圆的参数化

由多项式方程$h(x, y) = 0$给出的曲线有函数域：当$h$不可约时，它就是$K[x, y]/(h)$的分式域。对于圆$x^2 + y^2 = 1$，函数域是$K(x, y)$，其中$x$是超越元，且$y^2 = 1 - x^2$，超越度为1。

::: proposition prop:aclo-circle (圆是理性的)
设$K$为特征不为2的域，设$K(x, y)$为圆$x^2 + y^2 = 1$的函数域。设$t = y/(1 + x)$。则$K(x, y) = K(t)$，$t$关于$K$是超越元，且
$$ x = \frac{1 - t^2}{1 + t^2} , \qquad y = \frac{2t}{1 + t^2} . $$
:::

::: proof
元素$t$属于$K(x, y)$；注意$1 + x \neq 0$，因为$x$是超越元。由$y = t(1 + x)$和$y^2 = 1 - x^2 = (1 - x)(1 + x)$可得$t^2(1 + x)^2 = (1 - x)(1 + x)$，除以$1 + x$得到$t^2(1 + x) = 1 - x$。因此$x(1 + t^2) = 1 - t^2$。若$1 + t^2$为0，则左边为0，右边为$1 - t^2 = 2 \neq 0$。所以$1 + t^2 \neq 0$，且$x = (1 - t^2)/(1 + t^2)$，然后得到$y = t(1 + x) = 2t/(1 + t^2)$。因此$x, y \in K(t)$，且$K(x, y) = K(t)$。该域的超越度为1，所以$t$是超越元。
:::

::: lean prop:aclo-circle
:::

@fig:aclo-circle展示了其中三条直线及它们给出的有理点。

::: figure fig:aclo-circle {fig=a5-aclo-circle width=0.8}
过点$(-1, 0)$且斜率为$t$的直线与圆$x^2 + y^2 = 1$另有一个交点$((1 - t^2)/(1 + t^2), 2t/(1 + t^2))$。斜率分别为$t = 1/2$、$2/3$和$3/4$的直线给出有理点$(3/5, 4/5)$、$(5/13, 12/13)$和$(7/25, 24/25)$。
:::

几何上，$t$是经过$(-1, 0)$和$(x, y)$的直线的斜率，如@fig:aclo-circle所示。有理斜率对应一个有理点，而除$(-1, 0)$外的有理点对应一个有理斜率。消去分母后，$t = q/p$得到毕达哥拉斯三元组$(p^2 - q^2, 2pq, p^2 + q^2)$。

锥面$x^2 + y^2 = z^2$也是同样有理的，其超越度为2（@exr:aclo-cone）。曲线$y^2 = x^3 - x$则不是：它的函数域超越度为1，但不是纯粹超越的。这类曲线是T4中的椭圆曲线。

::: check chk:aclo-luroth
1. 计算$[\mathbb{Q}(t) : \mathbb{Q}(u)]$，其中$u = t^3/(t + 1)$和$u = (2t + 1)/(t - 3)$。
2. 求$u$，使得$\mathbb{Q}(t^6, t^4 + t^2) = \mathbb{Q}(u)$。
3. 求圆上对应$t = 1/3$的点，以及该点给出的勾股数组。
:::
