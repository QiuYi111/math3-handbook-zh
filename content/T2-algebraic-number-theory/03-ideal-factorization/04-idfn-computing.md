---
title: 理想的运算
---

两组生成元可以生成同一个理想，如$(3, 1 + \sqrt{-26}) = (3, 2 - \sqrt{-26})$所示。程序需要每个理想有一种统一的形式。A6给出了$\mathbb{Z}^n$中子群的这种形式，而由@cor:nfld-ideal-rank可知，理想就是这样的子群。

## 每个理想对应一个矩阵

固定$K$的一个整数基$\omega_1, \dots, \omega_n$，使$\omega_1 = 1$。这样的基存在，因为群$\mathcal{O}_K/\mathbb{Z}$除$0$外没有有限阶元素。我们按顺序$\omega_n, \dots, \omega_1$写元素的坐标，所以$1$的坐标排在最后。于是，非零理想$\mathfrak{a}$的一组基给出一个$n \times n$整数矩阵，其各行对应基元素。$\mathfrak{a}$的所有基给出的矩阵具有相同的行张成。由A6，@thm:pidm-hermite，它们有同一个埃尔米特标准形。

::: definition def:idfn-hermite (理想的埃尔米特标准形) {lean="none: Mathlib has no Hermite normal form of integer matrices"}
理想$\mathfrak{a} \neq 0$关于整数基$1 = \omega_1, \dots, \omega_n$的**埃尔米特标准形**，是$\mathfrak{a}$的一组基在坐标$\omega_n, \dots, \omega_1$下的矩阵的埃尔米特标准形。
:::

这是一个对角元为正的上三角矩阵，对角元$h$上方的元素都在$\{0, \dots, h - 1\}$中。两个理想相等，当且仅当它们的矩阵相等。由@prop:idfn-norm-determinant可知，范数是对角元的乘积。最后一行对应一个有理整数，即$\mathfrak{a}$中的最小正整数。@fig:idfn-hermite给出了一个范数为$9$的例子。

::: figure fig:idfn-hermite {fig=t2-idfn-hermite width=0.8}
理想$(2 + \sqrt{-5})$关于$\mathbb{Z}[\sqrt{-5}]$有两组基。左图：$\gamma = 2 + \sqrt{-5}$和$\gamma\sqrt{-5} = -5 + 2\sqrt{-5}$。右图：埃尔米特标准形的基$2 + \sqrt{-5}, 9$。两个基本区域的面积都是环的基本区域面积的$9$倍。
:::

在二次域中，我们可以列出所有这些矩阵。设$\omega$为$\sqrt d$或$(1 + \sqrt d)/2$，使得$1, \omega$是@ex:nfld-quadratic的整数基。

::: proposition prop:idfn-quadratic-ideals (二次域中的理想) {lean="none: the description of the ideals of a quadratic field by three integers needs the Hermite normal form and a norm computation, and Mathlib has neither"}
设$K$是一个二次域，具有整数基$1, \omega$。$\mathcal{O}_K$中的非零理想是以下这些群：
$$ c\,\bigl(\mathbb{Z}a + \mathbb{Z}(b + \omega)\bigr), \qquad a, c \geq 1, \quad 0 \leq b < a, \quad a \mid \operatorname{N}(b + \omega) , $$ {#eq:idfn-quadratic-ideal}
每个群对应一个三元组$(a, b, c)$。其范数为$ac^2$。
:::

::: proof
设$\omega^2 = t\omega - m$，其中$t$和$m$是整数。设某理想的埃尔米特标准形的两行是$c, b_1$和$0, a_1$。则$a_1\omega$和$\omega(b_1 + c\omega) = (b_1 + ct)\omega - cm$都属于该理想。理想中$\omega$的系数都是$c$的倍数。因此$c \mid a_1$且$c \mid b_1$，该理想形如@eq:idfn-quadratic-ideal，其中$a_1 = ca$、$b_1 = cb$，且$0 \leq b < a$。于是$\mathbb{Z}a + \mathbb{Z}(b + \omega)$也是一个理想。它包含$b + \omega$与其共轭的乘积，这个乘积是整数$\operatorname{N}(b + \omega)$。其中整数都是$a$的倍数，所以$a \mid \operatorname{N}(b + \omega)$。

反之，假设四个条件成立，并令$\delta = b + \omega$。群$\mathbb{Z}a + \mathbb{Z}\delta$包含$a\delta$和$\delta^2 = \operatorname{Tr}(\delta)\delta - \operatorname{N}(\delta)$。所以它对乘以$\delta$封闭，也对乘以$\omega = \delta - b$封闭。因此它是理想。以$c, cb$和$0, ca$为行的矩阵处于赫尔米特标准形，所以它确定三元组，且该矩阵的行列式为$ac^2$。
:::

::: example ex:idfn-norm-six (范数为 2、3 和 6 的理想)
在$\mathbb{Z}[\sqrt{-5}]$中，条件是$a \mid b^2 + 5$，而$ac^2 \in \{2, 3, 6\}$迫使$c = 1$。对$a = 2$，只有$b = 1$可行；对$a = 3$，有$b = 1, 2$；对$a = 6$，有$b = 1, 5$。因此我们得到范数为$2$的$\mathfrak{p}_2$、范数为$3$的$\mathfrak{p}_3$和$\mathfrak{p}_3'$，以及两个范数为$6$的理想。它们是$\mathbb{Z}6 + \mathbb{Z}(1 + \sqrt{-5}) = (1 + \sqrt{-5})$和$\mathbb{Z}6 + \mathbb{Z}(5 + \sqrt{-5}) = (1 - \sqrt{-5})$。环作为群有$12$个指数为$6$的子群（A4，@prop:snf-sublattice-count），其中只有两个是理想。@fig:idfn-ideals显示了$\mathfrak{p}_2$、$\mathfrak{p}_3$以及它们的乘积$(1 + \sqrt{-5})$。
:::

::: figure fig:idfn-ideals {fig=t2-idfn-ideals width=1.0}
$\mathbb{Z}[\sqrt{-5}]$的三个理想作为子格，其范数分别为$2$、$3$和$6$。阴影单元属于基$b + \sqrt{-5}, a$。第三个理想是前两个理想的乘积。
:::

## 和、积、交集、商

其他运算就是行变换。若$\mathfrak{a}$和$\mathfrak{b}$的基分别为$\alpha_i$和$\beta_j$，则$\mathfrak{a} + \mathfrak{b}$由所有$\alpha_i$和$\beta_j$张成，而$\mathfrak{a}\mathfrak{b}$由$n^2$的所有乘积$\alpha_i\beta_j$张成。A6，@alg:pidm-hermite，把这些行组成的矩阵化为赫尔米特标准形。

::: algorithm alg:idfn-ideal (理想之和、积与范数) {lean="none: the algorithm works on Hermite normal forms of ideals, which Mathlib does not have"}
输入：$\mathcal{O}_K$ 中处于赫尔米特标准形的非零理想 $\mathfrak{a}$ 和 $\mathfrak{b}$。输出：处于赫尔米特标准形的 $\mathfrak{a} + \mathfrak{b}$ 和 $\mathfrak{a}\mathfrak{b}$，以及 $\operatorname{N}\mathfrak{a}$。

```go file=examples/T2/ideals/ideals.go region=arithmetic
// Sum returns a + b, the ideal that a and b generate.
func (r Ring) Sum(a, b Ideal) Ideal {
    return echelon(slices.Concat(clone(a), clone(b)), r.N())
}

// Prod returns the product ab. It is spanned by the products of basis elements.
func (r Ring) Prod(a, b Ideal) Ideal {
    var rows []Elem
    for _, x := range a {
        for _, y := range b {
            rows = append(rows, r.Mul(x, y))
        }
    }
    return echelon(rows, r.N())
}

// Norm returns the norm of a, the product of the diagonal entries.
func (a Ideal) Norm() int64 {
    m := int64(1)
    for i := range a {
        m *= a[i][i]
    }
    return m
}
```
:::

程序把坐标按$\omega_1, \dots, \omega_n$的顺序存储，所以它的矩阵就是上面的矩阵，但行和列的顺序颠倒了。基元素的乘积采用环的乘法，如@alg:nfld-arithmetic所示。

对于交集，为$\mathfrak{a}$的每一个基元素$x$写一行长度为$2n$的行$(x, x)$，为$\mathfrak{b}$的每一个基元素$y$写一行$(y, 0)$。在这些$2n$行张成的空间中，一个向量$(0, z)$从第二半部分获得$z \in \mathfrak{a}$，而$z \in \mathfrak{b}$是因为第一半部分消失。每一个$z \in \mathfrak{a} \cap \mathfrak{b}$都会出现。在赫尔米特标准型中，第一半部分为$0$的行构成这些向量的一个基，因此给出$\mathfrak{a} \cap \mathfrak{b}$。对积分基中的行$(x\beta_j, x)$对应于$x$，以及在$\mathfrak{a}$基中的行$(y, 0)$对应于$y$使用同样的技巧，可得到具有$x\beta_j \in \mathfrak{a}$的$x$。所有$j$合并起来就得到商$(\mathfrak{a} : \mathfrak{b}) = \{x \in \mathcal{O}_K : x\mathfrak{b} \subseteq \mathfrak{a}\}$。当$\mathfrak{b}$整除$\mathfrak{a}$时，它就是$\mathfrak{a}\mathfrak{b}^{-1}$。该软件包的测试将这些程序与规则进行比较。
$$ \operatorname{N}(\mathfrak{a}\mathfrak{b}) = \operatorname{N}\mathfrak{a}\operatorname{N}\mathfrak{b}, \qquad (\mathfrak{a} + \mathfrak{b})(\mathfrak{a} \cap \mathfrak{b}) = \mathfrak{a}\mathfrak{b}, \qquad (\mathfrak{a}\mathfrak{b} : \mathfrak{b}) = \mathfrak{a} $$
四个环的随机理想。

## 两个生成元与指定的剩余值

由A7、@prop:dede-two-generators可知，每个非零理想$\mathfrak{a}$都有两个生成元，且第一个生成元可以是$\mathfrak{a}$中的任意非零元素。一个很好的选择是$\mathfrak{a}$，即矩阵中显示的最小正整数。在二次域中，@eq:idfn-quadratic-ideal立即给出第二个生成元，即$\mathfrak{a} = (ca, c(b + \omega))$。

由A7、@prop:dede-crt，中国剩余定理对理想也成立。对$K$中不同的素理想$\mathfrak{p}_1, \dots, \mathfrak{p}_r$，我们可以规定一个元素，使其模每个$\mathfrak{p}_i$的幂都有指定的剩余。对两个互素理想来计算它时，先找出满足$u + v = 1$的$u \in \mathfrak{a}$和$v \in \mathfrak{b}$。求出$\mathfrak{a} + \mathfrak{b} = (1)$的约化过程会给出它们。于是$rv + su$模$\mathfrak{a}$同余于$r$，模$\mathfrak{b}$同余于$s$。

::: example ex:idfn-crt (一次两个余数)
求满足$x \equiv 1 \pmod{\mathfrak{p}_3}$和$x \equiv 2 \pmod{\mathfrak{p}_3'}$的$x \in \mathbb{Z}[\sqrt{-5}]$。数$u = 2 - \sqrt{-5} = 3 - (1 + \sqrt{-5})$属于$\mathfrak{p}_3$，数$v = -1 + \sqrt{-5}$属于$\mathfrak{p}_3'$，且$u + v = 1$。所以$x = 1 \cdot v + 2 \cdot u = 3 - \sqrt{-5}$同时满足这两个条件。其他解与它相差$\mathfrak{p}_3 \cap \mathfrak{p}_3' = (3)$的元素，其中最短的是$-\sqrt{-5}$。
:::

::: check chk:idfn-computing
1. 求$(3)$及$\mathbb{Z}[\sqrt{-5}]$中$\mathfrak{p}_7 = (7, 3 + \sqrt{-5})$的赫尔米特标准形。
2. 列出$\mathbb{Z}[\sqrt{-5}]$中范数为$4$的理想，用@prop:idfn-quadratic-ideals。
3. 设$\theta = \sqrt[3]{2}$。求$\mathbb{Z}[\theta]$中理想$(\theta)$关于基$1, \theta, \theta^2$的赫尔米特标准形。
:::
