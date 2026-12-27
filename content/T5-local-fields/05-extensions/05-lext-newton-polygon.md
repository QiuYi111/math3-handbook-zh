---
title: 牛顿多边形
---

设$K$为一个非阿基米德赋值域，其赋值为$v$，并设
$$ g(x) = a_0 + a_1x + \dots + a_nx^n \in K[x] , \qquad a_0 \neq 0 , \quad a_n \neq 0 . $$ {#eq:lext-polynomial}
$g(x)$的根的大小，可从其系数的大小看出。

::: definition def:lext-newton-polygon (牛顿多边形)
$g(x)$的**牛顿多边形**是点$(i, v(a_i))$（其中$a_i \neq 0$）的凸包的下边界。它是$[0, n]$上满足$h(i) \leq v(a_i)$（对所有$i$）的最大凸函数$h$的图像。它的*边*是图像中最大的线段。一条边有*斜率*和*长度*，长度是它在水平轴上投影的长度。
:::

::: lean def:lext-newton-polygon
:::

斜率从左到右逐渐增大，各边的长度之和为$n$。各边的端点称为*顶点*。每个顶点都是点$(i, v(a_i))$之一。

::: theorem thm:lext-newton-polygon (边与根) {lean="none: the proof needs the slopes of the Newton polygon, which Mathlib does not have"}
设$L$是$K$的扩张，其中$g(x)$是若干一次因式的乘积，其绝对值扩展了$K$的绝对值。若$g(x)$的牛顿多边形有一条斜率为$-m$、长度为$l$的边，则在$L$中，$g(x)$恰好有$l$个根的赋值为$m$，且计入重数。所有根的赋值均为此种类型。
:::

::: proof
除以$a_n$会使多边形上下平移，因此可设$a_n = 1$。设$\alpha_1, \dots, \alpha_n$为$v(\alpha_1) \leq \dots \leq v(\alpha_n)$的根，令
$$ s_i = v(\alpha_1) + \dots + v(\alpha_i) , \qquad s_0 = 0 . $$
系数$a_{n - i}$等于（差一个符号）所有由$i$个不同根构成的乘积之和。每个这样的乘积的赋值至少为$s_i$，所以$v(a_{n - i}) \geq s_i$。若$i = n$或$v(\alpha_i) < v(\alpha_{i + 1})$，则恰好有一个乘积的赋值等于$s_i$，其他乘积的赋值都更大。于是此时$v(a_{n - i}) = s_i$。这对$i = 0$也成立。

设$h$为$[0, n]$上的函数，满足$h(n - i) = s_i$，且在相邻整数之间是线性的。它在$n - i$与$n - i + 1$之间的斜率为$-v(\alpha_i)$。这些斜率从左到右递增，所以$h$是凸函数。所有点$(i, v(a_i))$都在$h$的图像上或其上方，并且在两端及每个斜率发生变化的点处恰在图像上。因此$h$的图像就是牛顿多边形。满足$v(\alpha_i) = m$的$i$的个数，等于斜率为$-m$的边的长度。
:::

该定理不需要域是完备的。若$K$是完备的，多边形还能说明$g(x)$在$K$上如何分解。

::: corollary cor:lext-slopes (每个斜率对应一个因式) {lean="none: the proof needs the theorem on sides and roots, which this library has not stated yet"}
设$K$完备，且$g(x)$的多边形各边的斜率为$-m_1, \dots, -m_r$，长度为$l_1, \dots, l_r$。则$g = a_n g_1 \cdots g_r$，其中首一多项式$g_j \in K[x]$的次数为$l_j$，且$g_j(x)$的所有根的赋值都是$m_j$。特别地，不可约多项式的多边形只有一条边。
:::

::: proof
将$g(x)$在$K$上分解为不可约多项式。一个不可约因式的根彼此共轭，所以赋值相同（@cor:lext-conjugates）。令$g_j(x)$为所有根具有赋值$m_j$的首一不可约因式的乘积，并计入重数。由定理，其次数为$l_j$。
:::

::: example ex:lext-polygon-cubic (两种大小的根)
令$g(x) = x^3 + 2x^2 + 2x + 8$在$\mathbb{Q}_2$上。这些点是$(0, 3)$、$(1, 1)$、$(2, 1)$和$(3, 0)$。在@fig:lext-newton-polygon中，多边形的顶点是$(0, 3)$、$(1, 1)$和$(3, 0)$，而点$(2, 1)$在其上方。因此，一个根的赋值为$2$，两个根的赋值为$\frac12$。由推论，第一个根属于$\mathbb{Q}_2$。另外两个根是$\mathbb{Q}_2$上一个二次多项式的根。该多项式不可约，因为$\mathbb{Q}_2$中没有元素的赋值为$\frac12$，它给出的扩张满足$e = 2$。
:::

::: figure fig:lext-newton-polygon {fig=t5-lext-newton-polygon width=0.75}
$x^3 + 2x^2 + 2x + 8$在$\mathbb{Q}_2$上的牛顿多边形。斜率为$-2$的边长度为$1$，对应一个赋值为$2$的根。斜率为$-\frac12$的边长度为$2$，对应两个赋值为$\frac12$的根。点$(2, 1)$在多边形上方。
:::

::: pitfall pit:lext-one-side (只有一条边并不意味着不可约)
$x^2 - 1$在$\mathbb{Q}_p$上的多边形只有一条斜率$0$的边，而该多项式是可约的。多边形只能反映根的赋值。下一个命题还会考察根的剩余类。
:::

::: corollary cor:lext-product (积的多边形) {lean="none: the statement uses the sides of a Newton polygon, which Mathlib does not have"}
设$g, h \in K[x]$且$g(0)h(0) \neq 0$。$g(x)h(x)$的牛顿多边形的各边，就是这两个多边形的各边按斜率顺序排列。斜率相同的两条边合并为一条边。
:::

::: proof
$K$的绝对值可以推广到一个域$L$，在这个域中$g(x)h(x)$可分解为一次因式的乘积：取$K$（@cor:lext-conjugates）的代数闭包的完备化。 $g(x)h(x)$的根是$g(x)$的根和$h(x)$的根。根据该定理，斜率为$-m$的边的长度等于估值为$m$的根的个数，这些个数相加即为总长。
:::

这是杜马定理@dumas1906。它对不完备的域$K$成立，因此对带有素数$p$的$\mathbb{Q}$也成立。它说的是：多项式的因式分解会把它的多边形切成若干部分。每一部分的端点都有整数坐标。所以，两端点之间没有整数坐标点的边不能被切开，它的长度等于用到这条边的因式的最低次数。我们可以同时用不止一个素数。

::: example ex:lext-two-primes (两个素数一起)
我们证明$g(x) = x^5 + 6x^2 + 12x + 36$在$\mathbb{Q}$上不可约。

- 对于$p = 2$，点分别为$(0, 2)$、$(1, 2)$、$(2, 1)$、$(5, 0)$。这个多边形有一条斜率为$-\frac12$、长度为$2$的边，以及一条斜率为$-\frac13$、长度为$3$的边。这两条边都不能被切开。因此，$g(x)$在$\mathbb{Q}$上的每个因式的次数都是$2$、$3$或$5$。
- 对于$p = 3$，点分别为$(0, 2)$、$(1, 1)$、$(2, 1)$、$(5, 0)$。这个多边形有一条斜率为$-1$、长度为$1$的边，以及一条斜率为$-\frac14$、长度为$4$的边。因此，$\mathbb{Q}$上的每个因式的次数都是$1$、$4$或$5$。

只有次数$5$能同时符合两个素数。在$\mathbb{Q}_2$上和$\mathbb{Q}_3$上，这个多项式都可约，依据是@cor:lext-slopes。所以任何一个素数都不能单独决定。
:::

## 剩余多项式

设$K$的赋值是离散的，且$v = v_K$，并设$S$是一条斜率为$-m$、左端点为$(i_0, v(a_{i_0}))$、长度为$l$的边。我们把$m = \frac he$写成最简分数，并用$e \geq 1$。在$S$中，横坐标$i_0 + i$为整数、纵坐标也是整数的点，恰好是满足$e \mid i$的点，即$e \mid l$的点。$S$的*剩余多项式*为
$$ r(y) = \sum_{j = 0}^{l/e} \overline{\pi^{jh - v(a_{i_0})}a_{i_0 + je}} \; y^j \in k[y] . $$ {#eq:lext-residual}
$\pi^{jh - v(a_{i_0})}a_{i_0 + je}$的类不等于$0$当且仅当$a_{i_0 + je}$对应的点位于$S$上。因此，$r(y)$的次数为$l/e$，并且$r(0) \neq 0$。

::: proposition prop:lext-residual (同一边上的根) {lean="none: the statement uses the sides of a Newton polygon, which Mathlib does not have"}
设$K$完备且带有离散赋值，并设$\alpha_1, \dots, \alpha_l$是$g(x)$的根，其赋值为$m = \frac he$。设$\beta_i \in \bar k$是$\alpha_i^e/\pi^h$在$\bar K$的剩余域中的类。

1. 我们有$\prod_{i = 1}^{l}(y - \beta_i) = c\,r(y)^e$，其中$c \in k^\times$是常数。
2. 设$r_1(y)$是$r(y)$的一个不可约因式，次数为$d$，并且只整除$r(y)$一次。那么，使得$\beta_i$是$r_1(y)$的根的$ed$个根$\alpha_i$，是关于$K$的$g(x)$的同一个不可约因式的根。这个因式给出$K$的一个扩张，其分歧指数为$e$，剩余次数为$d$。
:::

::: proof
1. 设$\rho \in \bar K$，其中$\rho^e = \pi^h$，所以$v(\rho) = m$。$g(\rho z)$中$z^{i_0 + i}$的系数是$a_{i_0 + i}\rho^{i_0 + i}$。它的赋值是$v(a_{i_0 + i}) + (i_0 + i)m$。这个赋值至少是$M = v(a_{i_0}) + i_0m$，并且恰好只在$S$上的点处取等号。于是我们把$g(\rho z)$除以$a_{i_0}\rho^{i_0}$后再约化，得到
$$ z^{i_0} \cdot c_1 \cdot r(z^e) , \qquad c_1 \in k^\times , $$
因为$\rho^{je} = \pi^{jh}$。这个多项式不为$0$的根，正是$\alpha_1/\rho, \dots, \alpha_l/\rho$的类，且计入重数。事实上，$g(\rho z)$是一个常数乘以一个乘积，其中$g(x)$的每个根$\alpha$对应一个因子。若$v(\alpha) \geq m$，就取因子$z - \alpha/\rho$；若$v(\alpha) < m$，就取因子$1 - z\rho/\alpha$。对于$v(\alpha) > m$，该因子化为$z$；对于$v(\alpha) < m$，它化为$1$。$\alpha_i/\rho$的类的$e$次幂是$\beta_i$。若$r(y) = c_2\prod_j(y - \gamma_j)$，则$r(z^e) = c_2\prod_j(z^e - \gamma_j)$。对每个$j$，$z^e - \gamma_j$的$e$个根的$e$次幂是$\gamma_j$。所以每个$\gamma_j$在$\beta_i$中出现$e$次。
2. 由第1部分可知，共有$ed$个这样的根（计重数）。$\bar K$在$K$上的自同构保持根$\alpha_i$的赋值，并以$\beta_i$上的自同构改变类$k$。$g(x)$的不可约因子的一个根若属于$r_1(y)$，则它的所有根都属于$\alpha$设$ed$为这$E = K(\alpha)$个根之一，且$E$的值群包含$\frac he$，满足$\gcd(h, e) = 1$，因此$e$整除$e(E/K)$。$E$的剩余类域包含$r_1(y)$的一个根，因此$d$整除$f(E/K)$。故$[E : K] \geq ed$。$\alpha$的最小多项式至多有我们集合中的$ed$个根，因此$[E : K] = ed$, $e(E/K) = e$和$f(E/K) = d$.
:::

若$e = 1$且$h = 0$，第二部分就是$\bar g(x)$的简单因式的亨泽尔引理。剩余多项式把这个结论推广到其他边。奥尔在1928年用这些多项式找数域中$p$上的素理想[@ore1928]。

::: example ex:lext-three-slopes (三条斜率)
设$g(x) = x^5 + x^4 + x^3 + 2x + 16$在$\mathbb{Q}_2$上。@fig:lext-slopes给出了顶点为$(0, 4)$、$(1, 1)$、$(3, 0)$、$(5, 0)$的多边形。剩余多项式是$1 + y$、$1 + y$和$1 + y + y^2$，这三个在$\mathbb{F}_2$上都不可约。所以$g = g_1g_2g_3$，其中各因式都是不可约的。

- 因子$g_1(x)$的次数为$1$，在$\mathbb{Q}_2$中有一个赋值为$3$的根。
- 因式$g_2(x)$的次数为$2$，得到的域满足$e = 2$和$f = 1$。
- 因式$g_3(x)$的次数为$2$，得到的域满足$e = 1$和$f = 2$。
:::

::: figure fig:lext-slopes {fig=t5-lext-slopes width=0.95}
$x^5 + x^4 + x^3 + 2x + 16$在$\mathbb{Q}_2$上的牛顿多边形。三条边的斜率分别为$-3$、$-\frac12$和$0$，长度分别为$1$、$2$和$2$。每条边属于$\mathbb{Q}_2$上的一个不可约因式，表格给出了该域的$e$和$f$。
:::

这个多边形很容易计算，因为点按横坐标从小到大排列。

::: algorithm alg:lext-newton-polygon (牛顿多边形)
输入：一个多项式$g \in \mathbb{Z}[x]$，其中$g(0) \neq 0$，以及一个素数$p$。输出：$g(x)$在$\mathbb{Q}_p$上的牛顿多边形的各条边，从左到右。

1. 按横坐标从小到大的顺序取满足$a_i \neq 0$的点$(i, v_p(a_i))$，并维护一个点的列表，它记录目前所见的点构成的凸包的顶点。
2. 对于新点$c$，设$a$、$b$是列表中的最后两个点。只要$b$不在从$a$到$c$的线段上或其上方，就从列表中删去$b$。然后加入$c$。
3. 列表中相邻的两个点是一条边的两端。

```go file=examples/T5/newton/newton.go region=polygon
// Polygon returns the sides of the Newton polygon of g over Q_p, from left to
// right. The coefficient of x^i is g[i], and the first and the last are not 0.
func Polygon(g []*big.Int, p int64) []Side {
    type point struct{ i, v int }
    var hull []point
    for i, a := range g {
        if a.Sign() == 0 {
            continue
        }
        c := point{i, Valuation(a, p)}
        for len(hull) >= 2 {
            a, b := hull[len(hull)-2], hull[len(hull)-1]
            if (b.v-a.v)*(c.i-a.i) < (c.v-a.v)*(b.i-a.i) {
                break // b is below the segment from a to c
            }
            hull = hull[:len(hull)-1]
        }
        hull = append(hull, c)
    }
    var sides []Side
    for j := 1; j < len(hull); j++ {
        a, b := hull[j-1], hull[j]
        d := gcd(a.v-b.v, b.i-a.i)
        sides = append(sides, Side{a.i, a.v, b.i - a.i, (a.v - b.v) / d, (b.i - a.i) / d})
    }
    return sides
}
```
:::

每个点进入列表一次，最多离开一次。所以在估值已知后，算法至多做$2(n + 1)$次比较。第2步的检验比较两个斜率，并且只用整数运算。

::: check chk:lext-newton-polygon
1. 求$x^4 + 2x^3 + 4x + 4$在$\mathbb{Q}_2$上的根的赋值。
2. 设$g(x) = x^n + \dots + a_0$的系数在$\mathcal{O}_K$中，带离散赋值$v = v_K$，且$v(a_0) = 1$。在一种情况下，这个多边形只有一条斜率为$-\frac1n$的边。是哪一种情况？
3. 求$x^2 - 5$在$\mathbb{Q}_2$上对应于它唯一一条边的剩余多项式。@prop:lext-residual说明了什么？在作代换$x = 2z + 1$之后，它又说明了什么？
:::
