---
title: 曲线，以及用机器计算阶数
---

## 曲线上的除子

设$X$是域$k$上的正规曲线，如第6章所述：整、正规、分离、有限型且维数为$1$。其素除子就是闭点。闭点处的局部环是离散赋值环，因此$X$是局部阶乘的，且$\operatorname{Pic}(X) \cong \operatorname{Cl}(X)$成立。若$k$是代数闭的，且$X$是射影的，则这就是 G7（@def:cdiv-class-group）中的类群。

在一般域$k$上，闭点$x$的剩余域是$k$上的有限扩张。除子的*次数*是：
$$ \deg \sum_x n_x x = \sum_x n_x\,[\kappa(x) : k] . $$ {#eq:lbd-degree}
若$X$关于$k$是恰当的，则主除子的次数为$0$。当$k$代数闭时，这就是@cor:cdiv-degree-zero。对$\mathbb{P}^1_k$，其次数为@thm:lbd-class-pn，其中$n = 1$，因为点$V_+(F)$的次数为$\deg F$。一般情形见@stacksproject2026, Tag 02RU，此处不予证明。因此对恰当正规曲线，次数是同态$\operatorname{Pic}(X) \to \mathbb{Z}$。

::: example ex:lbd-elliptic (有理数域上的三次曲线)
设$E$为$k = \mathbb{Q}$上由@ex:lbd-ample-elliptic定义的曲线$y^2 = x^3 - x$，其中无穷远点为$Q$，且$P = (0, 0)$。在$P$处，函数$y$生成极大理想，因为$x(x^2 - 1) = y^2$且$x^2 - 1$是可逆元。因此$v_P(x) = 2$，且
$$ \operatorname{div} x = 2P - 2Q . $$
假设 $P - Q = \operatorname{div} g$。那么 $g$在 $Q$处有一个阶为 $1$的极点，且没有其他极点。在 @ex:lbd-ample-elliptic中我们看到，这样的 $g$不存在。因此，$P - Q$类在 $\operatorname{Cl}(E)$中的阶为 $2$，其度数为 $0$。特别地，$\deg : \operatorname{Cl}(E) \to \mathbb{Z}$不是单射的，与 $\mathbb{P}^1$相反。

函数$x - 2$只有一个零点。它是闭点$R$，满足$x = 2$和$y^2 = 6$，并且$\kappa(R) = \mathbb{Q}(\sqrt{6})$。因此$\operatorname{div}(x - 2) = R - 2Q$，次数为$2 - 2 = 0$。
:::

## 沿一条直线的阶数

对$\mathbb{F}_p$上$\mathbb{A}^2$中的有理函数$f/g$，沿直线$\ell = 0$的阶数等于$f$中因子$\ell$的个数减去$g$中的个数。无需做任何多项式除法即可计算。

::: algorithm alg:lbd-order (沿一条直线的阶数)
*输入：*素数$p$，$\mathbb{F}_p$上关于$x$和$y$的多项式$f \neq 0$，以及满足$(a, b) \neq (0, 0)$的直线$\ell = ax + by + c = 0$。*输出：*$f$沿该直线的阶数。

1. 如果$a = 0$，交换$x$和$y$。
2. 计算 $h(x, y) = f(x - (by + c)/a, y)$。
3. 返回$h$的单项式中$x$的最低次数。
:::

*为何正确。* 该代换是$\mathbb{F}_p[x, y]$的自同构，并把$\ell$映为$ax$。因此$f$沿$\ell = 0$的阶等于$h$沿$x = 0$的阶，即满足$x^n$整除$h$的最大$n$。

```go file=examples/G13/divisors/divisors.go region=order
// Order returns the order of the polynomial f along the line ax + by + c = 0 over F_p, for f and (a, b) not 0.
func Order(f Poly, a, b, c, p int) int {
    x, y := Poly{{1, 0}: 1}, Poly{{0, 1}: 1}
    if a == 0 {
        f, a, b = f.Compose(y, x, p), b, a // exchange x and y
    }
    r := inverse(a, p)
    x[[2]int{0, 1}] = (p - b) * r % p // x becomes x - (by + c)/a
    x[[2]int{0, 0}] = (p - c) * r % p
    n := -1
    for e := range f.Compose(x, y, p) {
        if n < 0 || e[0] < n {
            n = e[0]
        }
    }
    return n
}
```

$\mathbb{P}^2$的无穷远线无需程序：由@thm:lbd-class-pn的证明可知，此处$f/g$的阶为$\deg g - \deg f$。这给出一个检验。若$f$和$g$是一次多项式的乘积，则沿$\mathbb{F}_p$上的$p^2 + p$条直线以及沿无穷远线的阶数之和为$0$。对其他$f$，存在不是直线的素除子，沿直线的阶数之和未必为$0$。

## 由矩阵求类群

::: proposition prop:lbd-class-open (生成元与关系) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
设$X$为诺特整正规概形，$U$为非空开子集且$\operatorname{Cl}(U) = 0$。设$Z_1, \dots, Z_r$为$X \setminus U$中余维为$1$的不可约分支。则$\operatorname{Cl}(X)$是$\bigoplus_i \mathbb{Z}Z_i$对由满足$f \in \mathcal{O}_X(U)^\times$的除子$\operatorname{div} f$所成的子群取商。
:::

::: proof
由@prop:lbd-open，群$\bigoplus_i \mathbb{Z}Z_i$满射到$\operatorname{Cl}(X)$。其元素若对函数域中某个$f$有$\operatorname{div} f$，就位于核中。于是$f$沿每个与$U$相交的素除子的阶为$0$。由@cor:lbd-codim-one，$f$在$U$上是单位。反之，对$U$上的单位$f$，只有$Z_i$出现在$\operatorname{div} f$中。
:::

若有限多个单位$f_1, \dots, f_m$以及除子为$0$的单位生成$\mathcal{O}_X(U)^\times$，则$\operatorname{Cl}(X)$是$\mathbb{Z}^r$对矩阵$(v_{Z_j}(f_i))$的各行所生成子群取商。经过整系数行、列初等变换，可将其化为对角形。

::: algorithm alg:lbd-class-group (除子模主除子)
*输入：*一个数$r$和$\mathbb{Z}^r$中有限多行。*输出：*用这些行对$\mathbb{Z}^r$取商，写成$\mathbb{Z}^s \oplus \mathbb{Z}/d_1 \oplus \mathbb{Z}/d_2 \oplus \cdots$，其中$1 < d_1 \mid d_2 \mid \cdots$。

1. 将绝对值最小的非零元素$d \neq 0$移到首位。
2. 用第一行和第一列的倍数相减，使第一列和第一行中的其余元素尽可能小。若其中有一个不是$0$，回到步骤1。
3. 若$d$不整除某一后续行中的某个元素，则将该行加到第一行，并转到步骤2。
4. 写出$|d|$，然后对去掉第一行和第一列的矩阵继续操作，直到它为$0$或为空。
5. 使$|d| > 1$的数$d_i$的绝对值即为各$s$，而$r$等于$d$减去其个数。
:::

*为何正确。* 行变换不改变子群，列变换改变$\mathbb{Z}^r$的基。每次回到步骤1或2后，最小绝对值在两轮内变小。因此算法终止。所得结果为 Smith 标准形。函数`pivot`执行步骤1至3。

```go file=examples/G13/divisors/divisors.go region=classgroup
// ClassGroup returns the quotient of Z^r by the rows as Z^free + Z/d_1 + Z/d_2 + ..., where 1 < d_1 | d_2 | ...
func ClassGroup(r int, rows [][]int) (free int, d []int) {
    free = r
    for t := 0; t < min(r, len(rows)) && pivot(rows, t); t++ {
        free--
        if rows[t][t] > 1 {
            d = append(d, rows[t][t])
        }
    }
    return free, d
}

// pivot looks at the rows and columns from t on. It makes the entry at (t, t) positive, the rest of its row and
// column 0, and all later entries multiples of it. It returns false if there are only zeros.
func pivot(a [][]int, t int) bool {
    for {
        i0, j0 := -1, -1 // the place of the smallest absolute value that is not 0
        for i := t; i < len(a); i++ {
            for j := t; j < len(a[i]); j++ {
                if a[i][j] != 0 && (i0 < 0 || abs(a[i][j]) < abs(a[i0][j0])) {
                    i0, j0 = i, j
                }
            }
        }
        if i0 < 0 {
            return false
        }
        a[t], a[i0] = a[i0], a[t]
        for _, row := range a {
            row[t], row[j0] = row[j0], row[t]
        }
        if clear(a, t) {
            a[t][t] = abs(a[t][t])
            return true
        }
    }
}
```

::: example ex:lbd-cone-n (锥 uv = w^n)
设$X_n = \operatorname{Spec} k[u, v, w]/(uv - w^n)$且$n \geq 1$。它是整的且正规（@exr:lbd-cone-n）。在$U = D(w)$上有$v = w^n/u$。因此$U = \operatorname{Spec} k[u, u^{-1}, w, w^{-1}]$，是唯一分解整环的谱。其单位是形如$cu^aw^b$的元素，其中$c \in k^\times$。补集$w = 0$有两个分支$L = V(u, w)$和$M = V(v, w)$。在$L$的一般点附近，函数$v$是单位，且$u = w^n/v$。因此
$$ \operatorname{div} u = nL, \qquad \operatorname{div} w = L + M, \qquad \operatorname{div} v = nM . $$ {#eq:lbd-cone-n}
由行$(n, 0)$和$(1, 1)$组成的矩阵给出$\operatorname{Cl}(X_n) = \mathbb{Z}/n$，其中$L$生成，满足$M \sim -L$。对$n = 1$，该概形是平面；对$n = 2$，再次得到@prop:lbd-cone（@fig:lbd-classes表明$n = 3$）。程序对$n = 1, \dots, 12$求得$\mathbb{Z}/n$，对@ex:lbd-projective-cone的射影锥求得$\mathbb{Z}$，其生成元为$L$、$M$、$H$，行向量为$u/z$$w/z$中的$(2, 0, -1)$和$(1, 1, -1)$。
:::

::: figure fig:lbd-classes {fig=g13-lbd-classes width=0.8}
锥$uv = w^3$上的除子$aL + bM$，视为某个格中的点。实心点是主除子，由$\operatorname{div} u = 3L$和$\operatorname{div} w = L + M$生成。阴影平行四边形的面积为$3$。因此共有三个类，$0$、$L$和$2L$代表它们。
:::

::: check chk:lbd-computing
1. 求$\mathbb{P}^1_{\mathbb{F}_2}$的闭点$V_+(x_0^2 + x_0x_1 + x_1^2)$的次数，并求一个以该点为唯一零点、阶数为$1$的函数。
2. 对例题中的曲线$E$，求$y$和$(x - 1)/x$的除子。
3. 对$X = \mathbb{P}^n_k$和$U = D_+(x_0 \cdots x_n)$使用@prop:lbd-class-open。得到哪个矩阵，又是哪个群？
4. @alg:lbd-class-group对行$(2, 4)$和$(6, 8)$返回什么？
:::
