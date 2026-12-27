---
title: 不变内积
---

在$\mathbb{C}$和$\mathbb{R}$上，马斯克定理有第二种证明。它对内积作平均，而不是对投影作平均，并且能给出更多结论：有限群的每个表示都有一个**不变内积**。

::: theorem thm:msk-invariant-inner-product (不变内积)
设$V$是有限群$G$在$\mathbb{C}$上的有限维表示，且$\langle \cdot , \cdot \rangle$是$V$（A2，@def:cip-hermitian-inner-product）上的任意内积，则
$$ \langle u, v \rangle_G = \frac{1}{|G|}\sum_{g \in G} \langle \rho(g)u, \rho(g)v \rangle $$ {#eq:msk-invariant-inner-product}
是$V$上的内积，且对所有$h \in G$和$u, v \in V$，都有$\langle \rho(h)u, \rho(h)v \rangle_G = \langle u, v \rangle_G$。
:::

::: proof
每一项关于$v$都是线性的，并且共轭对称，因此平均值也是这样。若$v \neq 0$，则每个$\rho(g)v$都不等于$0$，所以每一项$\langle \rho(g)v, \rho(g)v \rangle$都为正，从而$\langle v, v \rangle_G > 0$。对于$h \in G$，
$$ \langle \rho(h)u, \rho(h)v \rangle_G = \frac{1}{|G|}\sum_{g \in G} \langle \rho(gh)u, \rho(gh)v \rangle = \langle u, v \rangle_G , $$
因为当$g$遍历群时，$gh$也遍历$G$。
:::

::: lean thm:msk-invariant-inner-product
:::

同样的证明在$\mathbb{R}$上得到一个不变的实内积。

::: definition def:msk-unitary (酉表示)
$G$的一个**酉表示**是复内积空间$V$上的表示$\rho$，其中每个$\rho(g)$都是酉算子（A2，@def:cip-unitary），所以$\langle \rho(g)u, \rho(g)v \rangle = \langle u, v \rangle$。当对每个$g$都有$\rho(g)^*\rho(g) = I$时，矩阵表示是酉表示。
:::

::: lean def:msk-unitary
:::

由@thm:msk-invariant-inner-product，$\mathbb{C}$上的每个表示对$\langle \cdot , \cdot \rangle_G$都是酉表示。在关于$\langle \cdot , \cdot \rangle_G$标准正交的基下，矩阵是酉矩阵，这由A2，@thm:cip-unitary-equivalent可知。Gram-Schmidt（A2，@alg:cip-gram-schmidt）可以找到这样的基。所以有限群在$\mathbb{C}$上的每个矩阵表示都等价于一个酉表示。

::: corollary cor:msk-unitary-complement (正交补)
设$V$为一个酉表示，$W$为一个子表示。则正交补$W^{\perp}$是一个子表示，且$V = W \oplus W^{\perp}$。
:::

::: proof
设$u \in W^{\perp}$、$w \in W$和$g \in G$。则$\rho(g)^{-1}w \in W$，所以$\langle w, \rho(g)u \rangle = \langle \rho(g)^{-1}w, u \rangle = 0$，这里用到$\rho(g)^{-1}$是酉算子。因此$\rho(g)u \in W^{\perp}$。等式$V = W \oplus W^{\perp}$在每个内积空间中都成立。
:::

::: lean cor:msk-unitary-complement
:::

## 把三角形变为酉表示

三角形在基$v_1, v_2$下的整数矩阵不是正交矩阵。矩阵$\rho(r) = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$把$(0, 1)$送到$(-1, -1)$，这是一个更长的向量。对六个矩阵的$\rho(g)^{\mathsf{T}}\rho(g)$取平均，就得到$\langle \cdot , \cdot \rangle_G$关于标准内积$u^*v$的矩阵：
$$ H = \frac{1}{6}\sum_{g} \rho(g)^{\mathsf{T}}\rho(g) = \begin{pmatrix} 4/3 & -2/3 \\ -2/3 & 4/3 \end{pmatrix}, \qquad \langle u, v \rangle_G = u^* H v . $$
@fig:msk-ellipse画出了单位圆，$\rho(r)$会移动它，还画出了椭圆$x^{\mathsf{T}}Hx = 4/3$，所有六个矩阵都保持这个椭圆不变。

::: figure fig:msk-ellipse {fig=a8-msk-ellipse width=0.95}
三角形所在平面在$v_1, v_2$坐标下的图示。左：单位圆，以及它在$\rho(r)$下的像（虚线）。右：椭圆$x^{\mathsf{T}}Hx = 4/3$，所有六个矩阵都保持它不变。
:::

为了得到酉矩阵，把$H = LL^*$写成$L$为下三角的分解$L = \begin{pmatrix} 2/\sqrt{3} & 0 \\ -1/\sqrt{3} & 1 \end{pmatrix}$，并令$P = L^*$。则$u^*Hv = (Pu)^*(Pv)$，所以$P$把$\langle \cdot , \cdot \rangle_G$变成标准内积，并且$U(g) = P\rho(g)P^{-1}$是酉矩阵。对于旋转$r$，这给出
$$ U(r) = \begin{pmatrix} -1/2 & -\sqrt{3}/2 \\ \sqrt{3}/2 & -1/2 \end{pmatrix} , $$
绕$120^\circ$的旋转。

## 特征值

::: proposition prop:msk-diagonalizable (可对角化，其特征根为单位根)
设$\rho$是$G$在$\mathbb{C}$上的表示，且$g \in G$的阶为$n$。则$\rho(g)$可对角化，其特征值是$n$次单位根。
:::

::: proof
由于$\rho(g)^n = \rho(g^n) = I$，$\rho(g)$的最小多项式整除$x^n - 1$。这个多项式在$\mathbb{C}$中有$n$个互异根$e^{2\pi i j/n}$。所以最小多项式分裂成互异的一次因子，由A2，@thm:minp-diagonalizable，$\rho(g)$可对角化。每个特征值都是最小多项式的根，因此是$n$次单位根。
:::

::: lean prop:msk-diagonalizable
:::

@fig:msk-eigen展示了$S_4$在$\mathbb{C}^4$上的$24$个置换矩阵的特征值，每种循环类型画一格。每个迹都是不动点的个数：例如一个$3$-循环的迹为$1 + 1 + \omega + \omega^2 = 1$。剪切矩阵$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$不可对角化，所以在$\mathbb{C}$上，它不是任何有限群的$\rho(g)$。

::: figure fig:msk-eigen {fig=a8-msk-eigen width=0.95}
$S_4$的置换矩阵在单位圆上的特征值，分别对应恒等置换、对换、双对换、$3$-循环和$4$-循环。小数字表示重数。所有特征值都是单位根。
:::

## 酉技巧

@thm:msk-invariant-inner-product的证明只需要一种对$G$作平均的方法，而且这种平均在平移$h$后不变。对于紧群（如圆群或$SU(2)$），起这个作用的是不变积分。Weyl在1925年用它证明了这类群的连续表示完全可约。然后他转向$SL_2(\mathbb{C})$和其他复群，这些群的全纯表示由它们在紧子群上的限制决定。这种过渡就是**酉技巧**。@exr:msk-weyl-compact讨论圆群。

## 计算酉形式

::: algorithm alg:msk-unitarize (酉形式)
输入：对每个$g \in G$，给出$\mathbb{C}$上的矩阵$\rho(g)$。输出：$H$、一个可逆矩阵$P$，以及酉矩阵$U(g) = P\rho(g)P^{-1}$。

1. 令$H = \frac{1}{|G|}\sum_g \rho(g)^*\rho(g)$。
2. 分解$H = LL^*$，使$L$为下三角矩阵且对角元为正。
3. 令$P = L^*$，返回$H$、$P$和$U(g) = P\rho(g)P^{-1}$。
:::

矩阵$H$是Hermitian且正定的，这由@thm:msk-invariant-inner-product可知，所以第2步是A1中@thm:cholesky的Cholesky分解。那里的证明针对实对称矩阵，对各处取共轭后同样适用于Hermitian矩阵。不变性给出$\rho(g)^*H\rho(g) = H$，进而得到$U(g)^*U(g) = P^{-*}\rho(g)^*H\rho(g)P^{-1} = P^{-*}HP^{-1} = I$。代价是$|G|$个矩阵乘积、一次分解和另外$2|G|$个乘积。

```go file=examples/A8/maschke/maschke.go region=unitarize
H = make(CMat, n)
for i := range H {
    H[i] = make([]complex128, n)
}
for _, M := range mats {
    MM := cmul(Adjoint(M), M)
    for i := range H {
        for j := range H[i] {
            H[i][j] += MM[i][j] / complex(float64(len(mats)), 0)
        }
    }
}
L := make(CMat, n) // Cholesky: H = L L*, L lower triangular
for i := range L {
    L[i] = make([]complex128, n)
}
for j := 0; j < n; j++ {
    s := H[j][j]
    for k := 0; k < j; k++ {
        s -= L[j][k] * cmplx.Conj(L[j][k])
    }
    L[j][j] = complex(math.Sqrt(real(s)), 0)
    for i := j + 1; i < n; i++ {
        t := H[i][j]
        for k := 0; k < j; k++ {
            t -= L[i][k] * cmplx.Conj(L[j][k])
        }
        L[i][j] = t / L[j][j]
    }
}
P = Adjoint(L)
Pinv := upperInverse(P)
for _, M := range mats {
    U = append(U, cmul(cmul(P, M), Pinv))
}
```

该测试在三角形的六个矩阵上运行这个算法。它求出$H$（精度到$10^{-12}$，结果如上），检查$U(g)^*U(g) = I$是否在$10^{-12}$内，并验证$U(r)$是旋转$120^\circ$。

::: check chk:msk-unitary
1. 设$C_2 = \{1, g\}$通过$\rho(g) = \begin{pmatrix} 1 & 1 \\ 0 & -1 \end{pmatrix}$作用于$\mathbb{C}^2$。求$H = \frac{1}{2}(I + \rho(g)^*\rho(g))$。
2. 如果 $g$ 的阶为 $6$，那么 $\rho(g)$ 可以有哪些特征值？
3. 在$\mathbb{R}$上，为什么正交表示中不会出现剪切矩阵$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$等于$\rho(g)$的情况？
:::
