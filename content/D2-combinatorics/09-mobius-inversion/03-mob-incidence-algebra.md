---
title: 关联代数
---

在有限偏序集中，定义一个关于两个变量的函数，当第一个变量不小于第二个变量时其值为0，这样的函数对应一个包含大量零的方阵。若将元素按顺序列出，使得每个元素位于所有在其下方的元素之后，则该矩阵为上三角矩阵。两个这样的矩阵相乘后仍具有这种形式，且乘积中的求和运算在区间内进行。本节将这些观察结果转化为一个代数结构。

## 区间上的函数

::: definition def:mob-incidence-algebra (关联代数)
设$P$是局部有限偏序集。**关联代数**$I(P)$是函数$f$的集合，其中每个函数给$P$中的每一对$s \le t$指定一个有理数$f(s, t)$。两个函数逐值相加，它们的卷积是
$$ (f g)(s, t) = \sum_{s \le u \le t} f(s, u) \, g(u, t) . $$ {#eq:mob-convolution}
:::

::: lean def:mob-incidence-algebra
:::

@eq:mob-convolution的求和区间为$[s, t]$，该区间是有限的，因此$f g$仍属于$I(P)$。卷积是结合的：$(f g) h$和$f (g h)$均在$(s, t)$处给出$f(s, u) g(u, v) h(v, t)$关于配对$s \le u \le v \le t$的和。卷积对求和具有分配性，但一般情况下不满足交换律。函数
$$ \delta(s, t) = \begin{cases} 1 & \text{if } s = t, \\ 0 & \text{if } s < t \end{cases} $$
对每个$f$都满足$\delta f = f \delta = f$，所以它是$I(P)$的单位元。

对于有限偏序集，把元素排列为$s_1, \dots, s_N$，使$s_i < s_j$推出$i < j$。这样的排列存在：先取一个极小元，再取剩余元素中的极小元，依此类推。于是函数$f \in I(P)$是$N \times N$矩阵，当$s_i \le s_j$时对应项为$f(s_i, s_j)$，否则为0。该矩阵是上三角矩阵，由@eq:mob-convolution可知，卷积就是A1中的矩阵乘积。因此$I(P)$是由具有固定零位置模式的上三角矩阵构成的代数。

## zeta函数

::: definition def:mob-zeta (zeta 函数)
设局部有限偏序集为$P$。它的**zeta函数**是函数$\zeta \in I(P)$，对所有$s \le t$都有$\zeta(s, t) = 1$。
:::

::: lean def:mob-zeta
:::

$\zeta$的矩阵在序允许的位置都是1。它的幂计算链的个数。从$s$到$t$的长度为$k$的多重链是序列$s = u_0 \le u_1 \le \dots \le u_k = t$，其中允许重复。

::: proposition prop:mob-zeta-powers (ζ函数的幂) {lean="none: this library has only the square of the zeta function, not the general powers"}
设$s \le t$在局部有限偏序集中，且$k \ge 1$。

1. $\zeta^k(s, t)$是多重链$s = u_0 \le u_1 \le \dots \le u_k = t$的个数。特别地，$\zeta^2(s, t)$是$[s, t]$中元素的个数。
2. $(\zeta - \delta)^k(s, t)$是链$s = u_0 < u_1 < \dots < u_k = t$的个数。
:::

::: proof
由@eq:mob-convolution及对$k$的归纳，$f^k(s, t)$是$f(u_0, u_1) f(u_1, u_2) \cdots f(u_{k-1}, u_k)$在从$s$到$t$的长度为$k$的多重链上的和。对于$f = \zeta$，每一项均为1。对于$f = \zeta - \delta$，当所有步骤都是严格的时，每一项为1，否则为0。长度为2的多重链$s \le u \le t$是$u \in [s, t]$的一种选择。
:::

## 可逆函数

::: theorem thm:mob-incidence-inverse (可逆函数) {lean="none: this library has only the inverse of the zeta function, not the criterion for a general function"}
设$P$是局部有限偏序集，且$f \in I(P)$。则$f$在$I(P)$中有逆元，当且仅当对每个$s \in P$都有$f(s, s) \ne 0$。逆元$g$是唯一的，满足$f g = g f = \delta$，它的值由$g(s, s) = 1/f(s, s)$和
$$ g(s, t) = -\frac{1}{f(s, s)} \sum_{s < u \le t} f(s, u) \, g(u, t) \quad \text{for } s < t . $$ {#eq:mob-inverse}
:::

::: proof
如果 $f g = \delta$，那么 $f(s, s) g(s, s) = (f g)(s, s) = 1$，因此 $f(s, s) \ne 0$。

现在对所有$s$设$f(s, s) \ne 0$。对$[s, t]$的元素个数作归纳，用@eq:mob-inverse定义$g(s, t)$。右边只用到满足$[u, t] \subset [s, t]$的$g(u, t)$，而这些值已经定义好了。等式@eq:mob-inverse表明，对$s < t$有$(f g)(s, t) = 0$；而$g(s, s) = 1/f(s, s)$表明$(f g)(s, s) = 1$。因此$f g = \delta$。同样地，对左边作递推，可得到满足$h f = \delta$的$h$。于是$h = h (f g) = (h f) g = g$，所以$g$是双边逆元。如果$g'$是另一个逆元，则$g' = g' (f g) = (g' f) g = g$。
:::

对于有限偏序集，该定理是A1中一个事实的全新视角：上三角矩阵可逆当且仅当其对角线元素没有零，且其逆矩阵仍是上三角矩阵。新的观点在于，逆矩阵具有相同的零位置模式，因此它位于$I(P)$中，并且该公式对无限偏序集也成立。

::: example ex:mob-zeta-d12 (12 的因数的 ζ 矩阵)
把 12 的约数列成$1, 2, 3, 4, 6, 12$。然后$\zeta$就是@fig:mob-incidence-matrix中左边的矩阵。右边是它的逆矩阵，可以依据$f = \zeta$从@eq:mob-inverse逐行求出。下一节给它命名。
:::

::: figure fig:mob-incidence-matrix {fig=d2-mob-incidence-matrix width=1.0}
12 的因数上的 ζ 函数及其逆，写成$6 \times 6$矩阵，行和列都按$1, 2, 3, 4, 6, 12$的顺序排列。不在区间里的元素为 0，留空。逆矩阵中彩色的元素是$\mu(1, d)$的值，也就是经典的莫比乌斯数$1, -1, -1, 0, 1, 0$。
:::

::: check chk:mob-incidence
1. 计算$\zeta^2(1, 12)$和$(\zeta - \delta)^2(1, 12)$在$D_{12}$中的值，并列出第二个数所计数的链。
2. 设$P$为链$C_n$。$\zeta^k(0, n)$是多少？
3. 在链$C_n$上，令$f(i, i) = 1$、$f(i, i + 1) = -1$和$f(i, j) = 0$为$j \ge i + 2$。验证$\zeta f = \delta$。
:::
