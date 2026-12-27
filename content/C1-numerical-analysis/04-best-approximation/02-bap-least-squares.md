---
title: 最小二乘法与正交多项式
---

在2-范数下，用$p(x) = c_0 + c_1 x + \dots + c_{n - 1} x^{n - 1}$拟合$[0, 1]$上的$f$。由@prop:bap-unique-2-norm可知，误差必须与每个$x^{i}$正交，这就给出了A1的正规方程（@def:normal-equations）：
$$ \sum_{j = 0}^{n - 1} \Bigl( \int_0^1 x^{i + j} \, dx \Bigr) c_j = \int_0^1 x^{i} f(x) \, dx \qquad (i = 0, \dots, n - 1) . $$ {#eq:bap-normal}
这个矩阵有个著名的名称。

::: definition def:bap-hilbert (希尔伯特矩阵)
阶数为$n$的**希尔伯特矩阵**是$n \times n$矩阵$H_n$，其元素为$(H_n)_{ij} = 1/(i + j + 1)$，$i, j = 0, \dots, n - 1$。它是$[0, 1]$上单项式的格拉姆矩阵$\int_0^1 x^{i} x^{j} \, dx$。
:::

::: lean def:bap-hilbert
:::

$H_n$是对称正定的，因为对$c \ne 0$有$c^{\mathsf T} H_n c = \int_0^1 p(x)^2 \, dx > 0$。但它的条件数增长很快，如@fig:bap-hilbert所示。当$n = 12$时，它超过$10^{16}$，所以在双精度下，11次的正规方程可能丢失全部有效数字。原因是$x^{10}$和$x^{11}$在2-范数下几乎平行：两者之间的夹角约为$0.045$弧度，小于3度。

::: figure fig:bap-hilbert {fig=c1-bap-hilbert width=0.75}
希尔伯特矩阵相对于$n$的条件数$\kappa_2(H_n)$，以10的幂为尺度。当$n = 2$时它为$19.3$，当$n = 10$时它为$1.6 \cdot 10^{13}$，并在$n = 12$时超过$1/u \approx 10^{16}$（虚线）。每增加一行，条件数就乘以25到34之间的因子。
:::

解决办法是换用更好的基。如果基是正交的，正规方程的矩阵是对角阵，每个系数就是一个内积。

## 正交多项式

设$w$为定义在$(a, b)$上的权函数：在$(a, b)$上连续且为正，并且对所有$k$，$\int_a^b \lvert x \rvert^{k} w(x) \, dx$有限。它定义了内积
$$ \langle f, g \rangle = \int_a^b f(x) g(x) w(x) \, dx . $$ {#eq:bap-weighted}

::: definition def:bap-orthogonal-polynomials (正交多项式)
若多项式序列$p_0, p_1, p_2, \dots$满足$\deg p_k = k$，且对$j \ne k$有$\langle p_j, p_k \rangle = 0$，则它是关于权$w$的**正交多项式**序列。如果每个$p_k$的首项系数都是1，则称它是首一的。
:::

::: lean def:bap-orthogonal-polynomials
:::

把Gram-Schmidt过程（@thm:gram-schmidt）用于$1, x, x^2, \dots$，就得到这样的序列。它在每个$p_k$上只差一个因子：次数不超过$k$且与$\mathcal{P}_{k - 1}$正交的多项式构成维数为1的空间。由于$p_0, \dots, p_n$是$\mathcal{P}_n$的正交基，加权2-范数下次数不超过$n$的最佳逼近是
$$ p^*(x) = \sum_{k = 0}^{n} \frac{\langle f, p_k \rangle}{\langle p_k, p_k \rangle} \, p_k(x) . $$ {#eq:bap-ls-orth}
没有矩阵被求解，升阶会增加一项而其他项保持不变。

Gram-Schmidt需要$O(n^2)$个内积，并且在浮点运算中可能丢失正交性。还有一条短得多的途径。

::: theorem thm:bap-three-term (三项递推关系) {lean="none: Mathlib has no orthogonal polynomials for a general weight"}
关于权$w$的首一正交多项式满足$p_0 = 1$、$p_1 = x - \alpha_0$以及**三项递推**：
$$ p_{k + 1}(x) = (x - \alpha_k) \, p_k(x) - \beta_k \, p_{k - 1}(x) \qquad (k \ge 1) , $$ {#eq:bap-three-term}
其中
$$ \alpha_k = \frac{\langle x p_k, p_k \rangle}{\langle p_k, p_k \rangle} , \qquad \beta_k = \frac{\langle p_k, p_k \rangle}{\langle p_{k - 1}, p_{k - 1} \rangle} > 0 . $$
:::

::: proof
多项式$x p_k - p_{k + 1}$的次数至多为$k$，所以它是$\sum_{j \le k} c_j p_j$形式的组合，其中$c_j = \langle x p_k - p_{k + 1}, p_j \rangle/\langle p_j, p_j \rangle = \langle p_k, x p_j \rangle/\langle p_j, p_j \rangle$。这里用到了$\langle p_{k + 1}, p_j \rangle = 0$和$\langle x p_k, p_j \rangle = \langle p_k, x p_j \rangle$，后者成立是因为$x$是实数。当$j \le k - 2$时，多项式$x p_j$的次数小于$k$，所以它与$p_k$和$c_j = 0$都正交。当$j = k$时，得到$c_k = \alpha_k$。当$j = k - 1$时，有$x p_{k - 1} = p_k + q$，其中$\deg q < k$，所以$c_{k - 1} = \langle p_k, p_k \rangle/\langle p_{k - 1}, p_{k - 1} \rangle = \beta_k$。情形$k = 0$相同，只是不需要$p_{-1}$。
:::

因此每个新多项式只需两个内积，而在一点处计算$p_0(x), \dots, p_n(x)$需要$O(n)$次运算。一个反例说明递推依赖于对称性$\langle x f, g \rangle = \langle f, x g \rangle$。对于内积$\langle f, g \rangle + f'(0) g'(0)$，乘以$x$不是对称的，因此正交多项式需要用到前面所有的项。

## 勒让德多项式

在$[-1, 1]$上取$w = 1$时，按$P_k(1) = 1$归一化的正交多项式是**勒让德多项式**。它们满足$P_0 = 1$、$P_1 = x$以及
$$ (k + 1) P_{k + 1}(x) = (2k + 1) \, x P_k(x) - k P_{k - 1}(x) , $$ {#eq:bap-legendre}
一个练习从@thm:bap-three-term推出这一点。因此$P_2 = \frac{1}{2}(3x^2 - 1)$且$P_3 = \frac{1}{2}(5x^3 - 3x)$，并且$\langle P_k, P_k \rangle = 2/(2k + 1)$。@fig:bap-legendre展示了前六个。

::: figure fig:bap-legendre {fig=c1-bap-legendre width=0.75}
勒让德多项式$P_0, \dots, P_5$在$[-1, 1]$上，其中$P_5$用强调色标出。它们都在$x = 1$处取$1$，且$P_k$在区间内部有$k$个零点。
:::

Go函数用递推计算它们：

```go file=examples/C1/approx/approx.go region=legendre
p := make([]float64, n+1)
p[0] = 1
if n > 0 {
    p[1] = x
}
for k := 1; k < n; k++ {
    p[k+1] = (float64(2*k+1)*x*p[k] - float64(k)*p[k-1]) / float64(k+1)
}
return p
```

在$[-1, 1]$上拟合$e^{x}$时，@eq:bap-ls-orth连同$\langle e^{x}, 1 \rangle = e - e^{-1}$和$\langle e^{x}, x \rangle = 2 e^{-1}$又得到@sec:bap-normed中的直线$\sinh 1 + (3/e) x$。用勒让德基时，30次的最小二乘拟合并不比1次拟合难，而单项式基在11次时就失效了。

## 零点

$P_k$在@fig:bap-legendre中的零点是实数、单根且位于区间内。这对每一个权函数都成立，第六章将这些零点作为高斯求积的节点。

::: proposition prop:bap-zeros-real (正交多项式的零点) {lean="none: Mathlib has no orthogonal polynomials for a general weight"}
当$k \ge 1$时，关于$(a, b)$上的权$w$的正交多项式$p_k$有$k$个互不相同的实零点，都在$(a, b)$内。
:::

::: proof
设$z_1 < \dots < z_m$是$(a, b)$中$p_k$变号的点，并令$q(x) = (x - z_1) \cdots (x - z_m)$，当$m = 0$时取$q = 1$。于是$p_k q$在$(a, b)$上不变号，也不恒为零，所以$\langle p_k, q \rangle \ne 0$。若$m < k$，则$\deg q < k$且$\langle p_k, q \rangle = 0$，这是错的。因此$m \ge k$。又因为$p_k$的次数是$k$，它的零点恰好就是$z_1, \dots, z_k$，而且都是单零点。
:::

::: pitfall pit:bap-monomial-normal
不要用单项式基来建立最小二乘多项式拟合。正规方程@eq:bap-normal在$[0, 1]$上含有希尔伯特矩阵，在其他区间上含有同类的矩阵，条件数同样很差。请改用正交基，或者对离散点集使用第7章的QR分解。
:::

::: check chk:bap-least-squares
1. 写出$[0, 1]$上$f(x) = x^2$的最佳直线的正规方程，并求解。
2. 求$[0, 1]$上关于$w = 1$的首一正交多项式$p_0$、$p_1$、$p_2$。
3. 验证由@eq:bap-legendre得到的$P_2$在$[-1, 1]$上与$1$正交。
:::
