---
title: 基本单位与调节子
---

## 基本单位组

狄利克雷定理给出了$\Lambda_K$的一组基。用单位来说，它叙述如下。

::: corollary cor:unth-fundamental (基本单位存在)
存在$K$的单位$\varepsilon_1, \dots, \varepsilon_r$，使得$K$的每个单位$u$都有唯一的形式
$$ u = \zeta\,\varepsilon_1^{k_1}\cdots\varepsilon_r^{k_r}, \qquad \zeta \in \mu_K, \quad k_1, \dots, k_r \in \mathbb{Z} . $$
单位$\varepsilon_1, \dots, \varepsilon_r$具有这一性质，当且仅当$\operatorname{Log}_K(\varepsilon_1), \dots, \operatorname{Log}_K(\varepsilon_r)$生成$\Lambda_K$。
:::

::: lean cor:unth-fundamental
:::

证明见@exr:unth-fundamental。这样的单位构成$K$的一组 **基本单位组**。当$r = 1$且域有实嵌入时，恰有四种选择：$\pm\varepsilon$和$\pm\varepsilon^{-1}$。固定一个实嵌入，把大于$1$的那个称为 *基本单位*。它是大于$1$的最小单位。当$r \geq 2$时，有无穷多组：若$\varepsilon_1, \varepsilon_2$是一组，则$\varepsilon_1\varepsilon_2^k, \varepsilon_2$也是一组。

所以我们寻找一个所有组共有的数。对于格，这个数是基本胞腔的体积（@prop:geon-bases）。这里格位于$H$中，而不是$\mathbb{R}^r$中，所以舍去一个坐标。下面的命题说，舍去哪一个都不影响。

::: proposition prop:unth-regulator (所有组共有的一个数)
设$r \geq 1$，设$\varepsilon_1, \dots, \varepsilon_r$为$K$的单位，设$M$是$r \times (r + 1)$矩阵，其各行分别为$\operatorname{Log}_K(\varepsilon_1), \dots, \operatorname{Log}_K(\varepsilon_r)$。

1. 删去$M$的任意一列，剩下的$r \times r$矩阵的行列式绝对值与删去哪一列无关。
2. 对于一组基本单位，这个数是正的，并且对所有组都相同。
3. 它等于欧几里得空间$H$中$\operatorname{Log}_K(\varepsilon_1), \dots, \operatorname{Log}_K(\varepsilon_r)$的基本胞腔体积的$1/\sqrt{r+1}$倍。
:::

::: lean prop:unth-regulator
:::

证明见@exr:unth-regulator。第 1 部分只用到每一行元素之和为$0$。@fig:unth-regulator证明第 2 部分。

::: definition def:unth-regulator (调节子)
数域$K$的**调节子**写作$R_K$，它是@prop:unth-regulator的第2部分中的数在取一组基本单位系时的值。当$r = 0$时，我们规定$R_K = 1$。
:::

::: lean def:unth-regulator
:::

::: figure fig:unth-regulator {fig=t2-unth-regulator width=0.72}
由$a^3 + a^2 - 2a - 1 = 0$确定的域在平面中前两个坐标上的秩为$2$的单位格。两个胞腔分别属于组$a, 1 + a$和组$a, a(1 + a)$。它们形状不同，面积相同，这个面积就是调节子$0.525\ldots$。
:::

调节子衡量单位的大小。对于实二次域，它是$\log\varepsilon$，例如对$\mathbb{Q}(\sqrt2)$来说是$0.881\ldots$。它也衡量子群。若$\eta_1, \dots, \eta_r$是单位，且它们对数（删去一列）的行列式为$D \neq 0$，则这些单位连同$\mu_K$生成$\mathcal{O}_K^{\times}$的一个子群，其指数为有限数
$$ [\mathcal{O}_K^{\times} : \mu_K\langle\eta_1, \dots, \eta_r\rangle] = \frac{\lvert D\rvert}{R_K} . $$ {#eq:unth-index}
@exr:unth-finite-index要求证明这一点。所以$R_K$的下界给出指数的上界。这是证明单位是基本单位的常用方法。

::: algorithm alg:unth-regulator (单位组的行列式)
输入：一个$\mathbb{Z}[x]$中的首一不可约多项式$f$及其根$a$，以及$r$个$\mathbb{Q}(a)$中的单位，用$a$的多项式表示。输出：@prop:unth-regulator的行列式绝对值，以浮点数表示。当这些单位是基本单位时，结果为$R_K$；当它们线性相关时，结果在舍入误差内为$0$。

```go file=examples/T2/units/units.go region=regulator
// Log returns the logarithmic embedding of the element u(a) of Q(a), where a
// is a root of f. The real embeddings come first.
func Log(f, u []int64) []float64 {
    var v []float64
    re, im := Roots(f)
    for _, x := range re {
        v = append(v, math.Log(cmplx.Abs(eval(u, complex(x, 0)))))
    }
    for _, z := range im {
        v = append(v, 2*math.Log(cmplx.Abs(eval(u, z))))
    }
    return v
}

// Regulator returns the absolute value of the determinant of the logarithms
// of r units, without the last coordinate. Here r is the unit rank.
func Regulator(f []int64, units ...[]int64) float64 {
    r, d := len(units), 1.0
    m := make([][]float64, r)
    for i, u := range units {
        m[i] = Log(f, u)
    }
    for c := range r { // elimination with the largest pivot
        p := c
        for i := c; i < r; i++ {
            if math.Abs(m[i][c]) > math.Abs(m[p][c]) {
                p = i
            }
        }
        m[c], m[p] = m[p], m[c]
        if m[c][c] == 0 {
            return 0
        }
        d *= m[c][c]
        for i := c + 1; i < r; i++ {
            q := m[i][c] / m[c][c]
            for j := c; j < r; j++ {
                m[i][j] -= q * m[c][j]
            }
        }
    }
    return math.Abs(d)
}
```
:::

::: lean alg:unth-regulator
:::

程序舍去最后一个嵌入。它先取$f$的实根$a_1, \dots, a_{r_1}$，再从每对复根中取一个根。

## 有两个基本单位的三次域

::: example ex:unth-real-cubic (判别式为 49 的域)
设$a$是$f = x^3 + x^2 - 2x - 1$的根且$K = \mathbb{Q}(a)$。根是$a_1 = 1.246\ldots$、$a_2 = -0.445\ldots$和$a_3 = -1.801\ldots$。$f$的判别式为$49$，所以$\mathcal{O}_K = \mathbb{Z}[a]$，或者指数为$7$；在第二种情形下$d_K$将是$1$，这与@thm:geon-ramified-prime矛盾。所以$d_K = 49$。

单位$a$和$1 + a$的对数为
$$ \begin{aligned} \operatorname{Log}_K(a) &= (0.220\ldots, -0.809\ldots, 0.588\ldots), \\ \operatorname{Log}_K(1 + a) &= (0.809\ldots, -0.588\ldots, -0.220\ldots) . \end{aligned} $$
相同的数出现，这并非偶然。数$a^2 - 2$又是$f$的一个根，因此$\sigma(a) = a^2 - 2$定义了$K$的一个自同构$\sigma$。它循环地置换根，$a_1 \mapsto a_2 \mapsto a_3 \mapsto a_1$。由$(1 + a)(a^2 - 2) = a^3 + a^2 - 2a - 2 = -1$可得
$$ 1 + a = -1/\sigma(a), \qquad \operatorname{Log}_K(1 + a) = -\operatorname{Log}_K(\sigma(a)) . $$
删去第三列的行列式是 $(0.220\ldots)(-0.588\ldots) + (0.809\ldots)^2 = 0.525\ldots$。如果 $a$ 和 $1 + a$ 是基本的，则它是 $R_K$。
:::

它们是基本单位，对称性给出了证明。自同构$\sigma$循环置换$\operatorname{Log}_K$的三个坐标。在平面$H$上，这相当于一个旋转$\rho$，角度为$120^\circ$。因此，单位格点具有三重对称性，而@fig:unth-lattice展示了这一点。

::: figure fig:unth-lattice {fig=t2-unth-lattice width=0.72}
判别式为$49$的三次域的单位格点，位于平面$H$上。绕$120^\circ$旋转会把它映到自身。六个最短向量是$\pm a$、$\pm(1 + a)$、$\pm a(1 + a)^{-1}$及其逆元。阴影单元的面积为$\sqrt3R_K$，其中$R_K = 0.525\ldots$。
:::

::: proposition prop:unth-real-cubic (单位$a$和$1 + a$是基本单位。) {lean="none: the proof that the two units are fundamental needs the bound of Artin and explicit numerics, which Mathlib does not have"}
域$K$（见@ex:unth-real-cubic）的每个单位都是$\pm a^k(1 + a)^l$，其中$k, l \in \mathbb{Z}$。因此$R_K = 0.525\ldots$。
:::

::: proof
设$v$是$\Lambda_K$的一个最短非零向量。向量$v$和$\rho v$生成一个格$\Lambda' \subseteq \Lambda_K$，它将$H$划分成边长为$\lvert v\rvert$的等边三角形。$H$的每一点到其所在三角形的某个顶点的距离都不超过$\lvert v\rvert/\sqrt3 < \lvert v\rvert$。如果$\Lambda_K$中有一个向量不在$\Lambda'$中，那么它与这样的一个顶点的差是$\Lambda_K$的一个非零向量，且比$v$短。因此$\Lambda_K = \Lambda'$，且其单元的面积为$\frac{\sqrt3}2\lvert v\rvert^2$。

现在设$w = \operatorname{Log}_K(a)$。向量$\operatorname{Log}_K(a)$和$\operatorname{Log}_K(1 + a) = -\operatorname{Log}_K(\sigma(a))$生成由$w$及其旋转构成的格，其单元的面积为$\frac{\sqrt3}2\lvert w\rvert^2$。由@prop:geon-index可知，它在$\Lambda_K$中的指数是$m = \lvert w\rvert^2/\lvert v\rvert^2$。上面的对数给出$\lvert w\rvert^2 = 1.050\ldots$。假设$m \geq 2$。则对某个单位$\eta$，有$v = \operatorname{Log}_K(\eta)$，其中$\lvert v\rvert^2 \leq 0.526$。

由于$v \neq 0$，$\eta$不等于$\pm1$。因此$\eta$不是有理数，且次数为$3$。$\mathbb{Z}[\eta]$的判别式是$d_K$（@thm:nrmd-index）的正倍数，因此至少为$49$。我们证明这个值太小了。设$\eta_1, \eta_2, \eta_3$为共轭，并设$l_i = \log\lvert\eta_i\rvert$。两个共轭同号，不妨设为$\eta_1$和$\eta_2$。那么
$$ \lvert\eta_1 - \eta_2\rvert = 2e^{(l_1+l_2)/2}\Bigl\lvert\sinh\frac{l_1-l_2}2\Bigr\rvert, \qquad \lvert\eta_i - \eta_3\rvert \leq 2e^{(l_i+l_3)/2}\cosh\frac{l_i-l_3}2 \quad (i = 1, 2) . $$
三个指数的乘积是$e^{l_1+l_2+l_3} = 1$。此外$(l_i - l_j)^2 \leq 2(l_i^2 + l_j^2) \leq 2\lvert v\rvert^2$，所以$\frac12\lvert l_i - l_j\rvert \leq t$，其中$t = \sqrt{0.526/2} = 0.512\ldots$。因此
$$ 49 \leq \prod_{i<j}(\eta_i - \eta_j)^2 \leq 64\sinh^2t\,\cosh^4t = 30.4\ldots , $$
产生矛盾。所以$m = 1$，且$\operatorname{Log}_K(a)$、$\operatorname{Log}_K(1 + a)$生成$\Lambda_K$。剩下的部分由@cor:unth-fundamental可得，因为$\mu_K = \{1, -1\}$。
:::

::: check chk:unth-regulator
1. 求$\mathbb{Q}(\sqrt3)$的调节数，其基本单位是$2 + \sqrt3$。群$\{\pm(7 + 4\sqrt3)^k\}$在单位群中的指数是多少？
2. 设$\varepsilon_1, \varepsilon_2$为基本单位。对于哪些整数$k, l$，$\varepsilon_1^k\varepsilon_2, \varepsilon_1^l\varepsilon_2$构成一组基本单位？
3. 计算$\operatorname{Log}_K(a)$、$\operatorname{Log}_K(1 + a)$在@ex:unth-real-cubic中的行列式，删去第一列。
:::
