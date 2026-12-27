---
title: 群上的调和函数
---

对于可解群，我们知道一个到$\mathbb{Z}$的同态。对于任意具有多项式增长的无穷群，我们尚不知晓这样的同态，必须去寻找它。克莱纳的想法是先考察一个更大的函数类@kleiner2010。同态$f \colon G \to \mathbb{R}$满足$f(xs) + f(xs^{-1}) = 2f(x)$。因此$f(x)$是$x$在邻居处取值的平均值。我们仅保留这一性质。

从现在起，左右有区别。$x$的邻点是$xs$，位于右侧。群按$(g \cdot f)(x) = f(g^{-1}x)$从左侧作用于函数。

::: definition def:grow-harmonic (在群上的调和函数)
设$S$是$G$的有限对称生成集。关于$S$的**群$G$上的调和函数**$f \colon G \to \mathbb{R}$是满足下列条件的函数：
$$ f(x) = \frac{1}{|S|} \sum_{s \in S} f(xs) \qquad \text{for all } x \in G . $$ {#eq:grow-harmonic}
:::

函数$f$在常数$L$下是利普希茨连续的，如果对所有$x \in G$和$s \in S$都有$|f(xs) - f(x)| \leq L$。则沿测地线有$|f(x) - f(y)| \leq L \, d(x, y)$。我们记$\operatorname{Lip}(f)$为这样的$L$的最小值，且
$$ |\nabla f|^2(x) = \sum_{s \in S} |f(xs) - f(x)|^2 . $$ {#eq:grow-gradient}
若$f$是调和的，则$g \cdot f$也是调和的，且$\operatorname{Lip}(g \cdot f) = \operatorname{Lip}(f)$。原因是$g^{-1}(xs) = (g^{-1}x)s$。因此$G$通过线性映射作用于调和利普希茨函数空间。

::: lemma lem:grow-maximum (最大原理)
1. 一个具有最大值的调和函数是常数。因此，一个取有限个值的调和函数是常数。
2. 设$G$是无限群，且$n \geq 1$。若$f \colon B(n) \to \mathbb{R}$对所有$x \in B(n - 1)$都满足@eq:grow-harmonic，则$f$在$n$的长度处取到最大值。
:::

::: proof
设$f(x) = m$为最大值。数$f(xs) \leq m$的平均值是$m$，因此它们都等于$m$。在第1部分中，我们从$x$出发，沿边走到每一个元素。在第2部分中，只要仍在$B(n - 1)$内，就做同样的操作。存在一条从$x$到$B(n - 1)$外某元素的路径。该路径上第一个不在$B(n - 1)$中的元素长度为$n$，且$f$在此处的值为$m$。
:::

::: example ex:grow-harmonic (平面与海森堡群)
在这两个群中都取$S = \{ x^{\pm 1}, y^{\pm 1} \}$。

在$\mathbb{Z}^2$上，函数$1$、$p$、$q$、$pq$和$p^2 - q^2$关于$(p, q)$是调和的（@fig:grow-harmonic）。前三个是利普希茨函数，后两个不是。除了组合$\alpha + \beta p + \gamma q$之外，没有其他利普希茨函数。确实，对于调和函数$f$，差值$u(p, q) = f(p + 1, q) - f(p, q)$也是调和的，因为$\mathbb{Z}^2$是阿贝尔群。如果$f$是利普希茨函数，则$u$是有界的，而$\mathbb{Z}^2$上的有界调和函数是常数（@exr:grow-bounded-harmonic）。反过来也是如此。因此，调和利普希茨函数构成一个维度为$3$的空间。

在$H(\mathbb{Z})$上，$(p, q, r)$的四个邻点是$(p \pm 1, q, r)$和$(p, q \pm 1, r \pm p)$。因此，函数$p$、$q$和$r$是调和的。但$r$不是利普希茨连续的，因为它沿一条边变化了$p$。
:::

::: figure fig:grow-harmonic {fig=g17-grow-harmonic width=1.0}
在$\mathbb{Z}^2$上的调和函数。（a）$pq$的值。在$(2, 1)$处，值$2$是其周围四个值$3$、$1$、$4$和$0$的平均值。（b）在$B(10)$上定义、分别在$q > 0$、$q = 0$、$q < 0$的球面上取值$1$、$0$、$-1$的调和函数，由@alg:grow-harmonic计算得出。蓝色表示正值，红色表示负值，点越大，模越大。
:::

## 平均算子

设$\ell^2(G)$为函数$f \colon G \to \mathbb{C}$的希尔伯特空间，满足$\|f\|^2 = \sum |f(x)|^2 < \infty$。对于$g \in G$，定义$(\rho(g)f)(x) = f(xg)$。这是一个酉算子，$\rho(gh) = \rho(g)\rho(h)$，$\rho(g)$的伴随算子是$\rho(g^{-1})$。设
$$ A = \frac{1}{|S|} \sum_{s \in S} \rho(s) , \qquad \Delta = 1 - A . $$
由于$S$具有对称性，$A$和$\Delta$是自伴的。由$\|\rho(s)f - f\|^2 = 2\|f\|^2 - 2 \operatorname{Re} \langle f, \rho(s)f \rangle$可得
$$ \langle f, \Delta f \rangle = \frac{1}{2|S|} \sum_{s \in S} \| \rho(s)f - f \|^2 \geq 0 . $$ {#eq:grow-energy}
所以$\Delta$是正数。若函数满足$\Delta f = 0$，则称为调和函数。但在$\ell^2(G)$中这并未带来新内容。

::: lemma lem:grow-laplacian (算子$\Delta$)
设$G$是无限群。

1. $\Delta$在$\ell^2(G)$上是单射的。
2. 若$G$具有亚指数增长，则对每个$\epsilon > 0$，存在$f \in \ell^2(G)$使得$\|f\| = 1$且$\langle f, \Delta f \rangle < \epsilon$。
:::

::: proof
*1.* 若$\Delta f = 0$，则由@eq:grow-energy可知，对所有$s \in S$都有$\rho(s)f = f$。因此$f$是常数，而无限群上的常数函数属于$\ell^2(G)$当且仅当它为$0$。

*2.* 设$1_{B(n)}$是这样一个函数：它在$B(n)$上取值为$1$，在别处取值为$0$。它的范数平方是$b(n)$。函数$\rho(s)1_{B(n)}$属于集合$B(n)s^{-1}$，该集合包含在$B(n + 1)$中，也有$b(n)$个元素。所以至多有$b(n + 1) - b(n)$个元素在$B(n)s^{-1}$中但不在$B(n)$中，同样至多有这么多元素在$B(n)$中但不在$B(n)s^{-1}$中。由@eq:grow-energy，函数$f = b(n)^{-1/2} \, 1_{B(n)}$具有
$$ \langle f, \Delta f \rangle \leq \frac{1}{2|S|} \cdot |S| \cdot \frac{2(b(n + 1) - b(n))}{b(n)} = \frac{b(n + 1)}{b(n)} - 1 . $$
如果这对所有$n$至少成立$\epsilon$，那么$b(n) \geq (1 + \epsilon)^n$，且$G$将呈现指数增长。
:::

## 存在性

第二部分的函数在范数意义下几乎调和，但它们很平坦。我们需要斜率不小的函数。$\Delta$的平方根起到平衡作用，因为$\|\sqrt\Delta f\|^2 = \langle f, \Delta f \rangle$是斜率的平方和，相差的因子是$\frac{1}{2|S|}$（@eq:grow-energy）。

::: theorem thm:grow-harmonic-exists (存在调和利普希茨函数)
设$G$是无限、有限生成的亚指数增长群，$S$是有限对称生成集。则存在一个非常数的调和利普希茨函数$F \colon G \to \mathbb{R}$。
:::

::: proof
*第一步：斜率为$1$、且$\Delta f$很小的函数。* 由@prop:gelf-square-root，在$\ell^2(G)$上存在正算子$R$，满足$R^2 = \Delta$。因此$\|Rf\|^2 = \langle f, \Delta f \rangle$。若$Rf = 0$，则$\Delta f = 0$，且$f = 0$。所以$R$是自伴的单射，由@prop:sptr-kernel-range知其值域稠密。我们断言，对每个$k \geq 1$，都存在$f_k$，使得
$$ \| R f_k \| = 1 , \qquad \| \Delta f_k \| \leq \frac1k . $$ {#eq:grow-sequence}
假设对某个$k$不存在。对值域中的$h = Rf \neq 0$，这表明$\|Rh\| = \|\Delta f\| > \frac1k \|h\|$。值域稠密，且$R$连续，所以对所有$h \in \ell^2(G)$都有$\|Rh\| \geq \frac1k \|h\|$。于是对所有$h$都有$\langle h, \Delta h \rangle = \|Rh\|^2 \geq k^{-2} \|h\|^2$，这与@lem:grow-laplacian的第2部分矛盾。

*第二步：在$G$上的函数。* 由@eq:grow-energy，对$s \in S$中的$\| \rho(s) f_k - f_k \|^2$求和，结果为$2|S| \cdot \|Rf_k\|^2 = 2|S|$。因此对每个$k$，其中至少有一个不小于$2$。总有一个$s_0 \in S$对无限多个$k$出现，我们只保留这些$k$。设$v_k$是$\rho(s_0) f_k - f_k$方向上的单位向量，且
$$ F_k(g) = \operatorname{Re} \langle v_k, \rho(g) f_k - f_k \rangle \qquad \text{for } g \in G . $$
这时$F_k(1) = 0$，且$F_k(s_0) = \| \rho(s_0) f_k - f_k \| \geq \sqrt2$。对$s \in S$，我们有
$$ F_k(gs) - F_k(g) = \operatorname{Re} \langle v_k, \rho(g) (\rho(s) f_k - f_k) \rangle . $$
由于$\rho(g)$是酉的，所以这个数的模不超过$\| \rho(s) f_k - f_k \| \leq \sqrt{2|S|}$。对$s$取平均，结果是$-\operatorname{Re} \langle v_k, \rho(g) \Delta f_k \rangle$，其模不超过$\| \Delta f_k \| \leq \frac1k$。

*第三步：取极限。* 对每个$g$，数$F_k(g)$以$\sqrt{2|S|} \, |g|$为界。设$g_1, g_2, \dots$是$G$中元素的一个列表。选取$F_k$的一个子列在$g_1$处收敛，再选取它的一个子列在$g_2$处收敛，如此继续。对角序列在每个$g$处收敛到一个数$F(g)$。第二步中的三个事实都可以取极限。因此$\operatorname{Lip}(F) \leq \sqrt{2|S|}$成立，$F$是调和的，$F(1) = 0$且$F(s_0) \geq \sqrt2$。
:::

下一节说明这样的函数很少。

## 球内的调和函数

在球上，我们可以进行计算。令$G$为无限集，并任取半径为$n$的球面上的函数值。在$B(n)$上，恰好存在一个函数，它在这些点上取这些值，并且在$B(n - 1)$的点上是调和的。为说明这一点，令$E(f)$为$|f(xs) - f(x)|^2$在所有$x \in B(n - 1)$和$s \in S$上的和，其中$B(n - 1)$内部的边对每个方向各计一半。$E$是内部各点上函数值的二次函数，它在所有偏导数为$0$处取最小值。这正是@eq:grow-harmonic。最小值是存在的，而两个解的差在球面上取值为$0$，由@lem:grow-maximum可知该差为$0$。

::: algorithm alg:grow-harmonic (调和延拓)
*输入：*无限群中$B(n)$的元素及其相邻元，以及$|x| = n$上的值$f(x)$。*输出：*在$B(n)$上取这些值的调和函数。

1. 为$|x| < n$选取初始值。对这些$x$计算$r(x) = \sum_s (f(xs) - f(x))$，并令$p = r$。
2. 当$\|r\|$大于给定界限时，将$f$沿方向$p$移到使$E$最小的位置，并计算新的$r$。然后按共轭梯度法则取新的方向$p$。
:::

步骤2的一轮大约需要$|S| \, b(n - 1)$次运算。

```go file=examples/G17/growth/harmonic.go region=harmonic
// Extend changes f[0], ..., f[m-1] so that f is harmonic at these points.
// The other values stay. next[x] has the places of the points xs. It makes
// the sum of the squares (f(xs) - f(x))^2 least by conjugate gradients.
func Extend(next [][]int, m int, f []float64, eps float64) {
    slope := func(f []float64) []float64 {
        r := make([]float64, m)
        for x := range r {
            for _, y := range next[x] {
                r[x] += f[y] - f[x]
            }
        }
        return r
    }
    r := slope(f)
    p := make([]float64, len(f)) // the direction of a step, 0 on the sphere
    copy(p, r)
    for size := dot(r, r); size > eps*eps; {
        q := slope(p)
        step := -size / dot(q, p[:m])
        for x := range r {
            f[x] += step * p[x]
            r[x] += step * q[x]
        }
        last := size
        size = dot(r, r)
        for x := range r {
            p[x] = r[x] + size/last*p[x]
        }
    }
}
```

::: check chk:grow-harmonic
1. $p^2 + q^2$在$\mathbb{Z}^2$上是调和的吗？$p^3 - 3pq^2$呢？
2. 一个有限群有哪些调和函数？
3. 设$u$在$G$和$g \in G$上是调和的。$x \mapsto u(xg)$总是调和的吗？
:::
