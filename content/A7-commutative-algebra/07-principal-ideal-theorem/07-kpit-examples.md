---
title: 例子
---

## 扭曲三次曲线

我们回到@sec:kpit-opening中的曲线。设$k$为一个域，$R = k[x, y, z, w]$，且$\varphi : R \to k[s, t]$是同态，满足
$$ \varphi(x) = s^3 , \quad \varphi(y) = s^2 t , \quad \varphi(z) = s t^2 , \quad \varphi(w) = t^3 . $$
设$\mathfrak{P}$为其核。对于无限域$k$，它由在扭三次曲面上方锥上消失的多项式组成。

::: proposition prop:kpit-twisted-cubic (扭三次曲线)
1. $\mathfrak{P} = (xz - y^2, xw - yz, yw - z^2)$，且$\mathfrak{P}$是素理想。
2. $\operatorname{ht}(\mathfrak{P}) = 2$.
3. $\mathfrak{P}$无法由两个元素生成。
:::

::: proof
1. 设$I$为@eq:kpit-minors的三个余子式生成的理想。每个余子式都属于$\mathfrak{P}$。模$I$，我们可以把$y^2$换成$xz$，把$yz$换成$xw$，把$z^2$换成$yw$。每一步都降低单项式中$y$和$z$的总次数，因此每个多项式模$I$都同余于若干单项式的组合。
$$ x^i w^j , \qquad x^i y w^j , \qquad x^i z w^j . $$
它们的像$s^{3i} t^{3j}$、$s^{3i + 2} t^{3j + 1}$和$s^{3i + 1} t^{3j + 2}$是互不相同的单项式，因为$s$模$3$的指数决定了类型，随后$i$和$j$也就确定了。因此$\mathfrak{P}$中的组合为零，于是$\mathfrak{P} = I$。环$R/\mathfrak{P}$同构于整环$k[s, t]$的一个子环，所以$\mathfrak{P}$是素理想。
2. 环$B = k[s^3, s^2 t, s t^2, t^3] \cong R/\mathfrak{P}$包含一个二元多项式环$k[s^3, t^3]$，且$s$和$t$都在它上是整的。因此$B$在$k[s^3, t^3]$上是整的，并由@cor:intx-dimension和@cor:nlst-polynomial-dimension可得$\dim B = 2$。由@eq:nlst-height-dim，$\operatorname{ht}(\mathfrak{P}) = 4 - 2 = 2$。
3. 设$\mathfrak{m} = (x, y, z, w)$。理想$\mathfrak{P}$不包含次数低于$2$的非零齐次多项式，其次数为$2$的齐次多项式是三个余子式的线性组合，且这三个余子式线性无关。$\mathfrak{m}\mathfrak{P}$中的每个元素只含次数为$3$及以上的项。因此，取次数为$2$的部分把$\mathfrak{P}/\mathfrak{m}\mathfrak{P}$映到一个维数为$3$的空间上。若$\mathfrak{P} = (g_1, g_2)$，则$g_1$和$g_2$的类张成$\mathfrak{P}/\mathfrak{m}\mathfrak{P}$，这是不可能的。
:::

::: lean prop:kpit-twisted-cubic
:::

一个由线性形式组成的$2 \times n$矩阵，其余子式都是二次型，一个简短的程序可以列出它们。

::: algorithm alg:kpit-minors ($2 \times n$矩阵的$2 \times 2$阶余子式)
输入：两个由线性形式组成的行$a_1, \dots, a_n$和$b_1, \dots, b_n$，以它们的系数向量给出。输出：对$p < q$给出的二次型$a_p b_q - a_q b_p$。

1. 对每一对$p < q$，展开$a_p b_q$并减去$a_q b_p$，收集每个乘积$x_i x_j$的系数（其中$i \le j$）。
:::

```go file=examples/A7/height/height.go region=minors
mul := func(f, g []int64, sign int64, out Quadric) { // add sign * f * g to out
    for i, c := range f {
        for j, d := range g {
            key := [2]int{min(i, j), max(i, j)}
            out[key] += sign * c * d
        }
    }
}
var minors []Quadric
for p := range a {
    for q := p + 1; q < len(a); q++ {
        m := Quadric{}
        mul(a[p], b[q], 1, m)
        mul(a[q], b[p], -1, m)
        minors = append(minors, m)
    }
}
```

`examples/A7/height/height_test.go`中的测试能恢复@eq:kpit-minors的三个余子式，顺序为$xz - y^2$、$xw - yz$、$yw - z^2$。

因此，高度定理对$\mathfrak{P}$本身并不成立：高度是$2$，极小生成元个数是$3$。在根式意义下，两个方程就足够了。设$k$为代数闭域。多项式$y^2 - xz$和$z^3 - 2yzw + xw^2$属于$\mathfrak{P}$，如$\varphi$所示。反过来，设$(x, y, z, w)$为公共零点。两者都是齐次多项式，所以若$w \neq 0$，可缩放至$w = 1$。于是第二个方程给出$x = 2yz - z^3$，第一个方程给出$(y - z^2)^2 = 0$。因此该点是$(z^3, z^2, z, 1)$，是三个余子式的零点。对于$w = 0$，得到$z = y = 0$，这仍是余子式的零点。由@thm:nlst-strong，
$$ \operatorname{rad}(y^2 - xz, \ z^3 - 2yzw + xw^2) = \mathfrak{P} . $$
兰兰和本所研究的两个二次曲面@fig:kpit-opening作用较小：根据同一定理以及@sec:kpit-opening的计算，$(xz - y^2, yw - z^2)$的极小素理想为$\mathfrak{P}$和$(y, z)$。

::: example ex:kpit-converse-cubic (扭曲三次曲线的逆命题)
在任意域上，@sec:kpit-converse中逆命题的证明表明，这两个素理想都是极小的。多项式$xz - y^2$不可约，因为它关于$x$的次数为$1$，且系数$z$与$-y^2$互素。因此，$(xz - y^2)$是一个高度为$1$的素理想。该素理想中次数为$2$的齐次式都是$xz - y^2$的常数倍，所以$yw - z^2$不在其中。根据该证明，每一个在$(xz - y^2, yw - z^2)$上极小的素理想都有高度$2$。素理想$\mathfrak{P}$包含这个理想，且高度为$2$，所以它是该理想上的极小素理想。对$(y, z)$同样如此。因此$\mathfrak{P}$是两个元素上的极小素理想，但它不是这两个元素所生成理想的根。
:::

## 无限维的诺特环

由@cor:kpit-local-finite可知，Noether环的每一个局部环都有有限维数。该环本身未必如此。 Nagata给出了以下例子[@nagata1962]。

设$k$为一个域，$A = k[x_1, x_2, x_3, \dots]$，含可数多个变量。把这些变量分成块，块的大小依次为$1, 2, 3, \dots$，令$\mathfrak{p}_i$为由第$i$块生成的理想：
$$ \mathfrak{p}_1 = (x_1) , \quad \mathfrak{p}_2 = (x_2, x_3) , \quad \mathfrak{p}_3 = (x_4, x_5, x_6) , \quad \dots $$
每个$\mathfrak{p}_i$都是素理想，且$S = A \setminus \bigcup_i \mathfrak{p}_i$对乘法封闭。环$S^{-1}A$是诺特环。它的极大理想是理想$\mathfrak{p}_i S^{-1}A$，而$\mathfrak{p}_i S^{-1}A$的高度为$i$。因此$\dim S^{-1}A = \infty$（@fig:kpit-nagata）。@exr:kpit-nagata证明了这些事实。

::: figure fig:kpit-nagata {fig=a7-kpit-nagata width=0.9}
Nagata 的例子。变量被分成块，块的大小为$1, 2, 3, 4$，依此类推。在第$i$块上方，有一条长度为$i$的素理想链，它结束于由该块生成的极大理想。每条链都是有限的，但它们的长度无界。
:::

::: check chk:kpit-examples
1. 如证明中那样，将单项式$x y^2 w$对余子式作模约简，并比较二者在$\varphi$下的像。
2. 在 Nagata 的环中，给出一条长度为 $3$的素理想链，以 $\mathfrak{p}_3 S^{-1}A$结束。
:::
