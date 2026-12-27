---
title: 坐标中的形式
---

形状算子无需坐标系定义，但我们在局部坐标系中进行计算。本节以$E$、$F$、$G$和$e$、$f$、$g$表示其矩阵。它将主曲率视为二次方程的根，并研究了旋转曲面和环面。

## 魏因加滕方程

在参数图$\mathbf{x}$中，向量$\mathbf{N}_u$和$\mathbf{N}_v$位于切平面内，因此它们是$\mathbf{x}_u$和$\mathbf{x}_v$的线性组合：
$$ \mathbf{N}_u = a_{11}\,\mathbf{x}_u + a_{21}\,\mathbf{x}_v , \qquad \mathbf{N}_v = a_{12}\,\mathbf{x}_u + a_{22}\,\mathbf{x}_v . $$ {#eq:gmap-weingarten}
矩阵$A = (a_{ij})$是$d\mathbf{N}_{\mathbf{p}}$在基$\mathbf{x}_u$、$\mathbf{x}_v$下的矩阵，而$-A$是$W_{\mathbf{p}}$的矩阵。

::: theorem thm:gmap-weingarten (魏因加滕方程)
设$M$为@eq:ffm-matrix的矩阵，$B$为@eq:gmap-matrix的矩阵，则
$$ A = -M^{-1} B , $$
即
$$ a_{11} = \frac{fF - eG}{EG - F^2} , \quad a_{12} = \frac{gF - fG}{EG - F^2} , \quad a_{21} = \frac{eF - fE}{EG - F^2} , \quad a_{22} = \frac{fF - gE}{EG - F^2} . $$
:::

::: proof
将@eq:gmap-weingarten与$\mathbf{x}_u$和$\mathbf{x}_v$取内积，并利用@lem:gmap-second-form-coefficients：
$$ -e = \langle \mathbf{N}_u, \mathbf{x}_u \rangle = a_{11}E + a_{21}F , \qquad -f = \langle \mathbf{N}_u, \mathbf{x}_v \rangle = a_{11}F + a_{21}G , $$
$$ -f = \langle \mathbf{N}_v, \mathbf{x}_u \rangle = a_{12}E + a_{22}F , \qquad -g = \langle \mathbf{N}_v, \mathbf{x}_v \rangle = a_{12}F + a_{22}G . $$
这四个方程表示 $MA = -B$。矩阵 $M$可逆，其逆矩阵为 $M^{-1} = \frac{1}{EG - F^2}\begin{pmatrix} G & -F \\ -F & E \end{pmatrix}$，将 $-M^{-1}B$展开即可得到四个元素。
:::

::: lean thm:gmap-weingarten
:::

矩阵$M^{-1}B$的$W_{\mathbf{p}}$不必是对称的。这个映射仍然是自伴随的，因为坐标之间的内积$M$，正如@thm:gmap-self-adjoint所述。

## 在一个坐标图中，主曲率

一个数$k$是$M^{-1}B$的特征值，当且仅当$\det(M^{-1}B - kI) = 0$，即当且仅当$\det(B - kM) = 0$。展开后，这是一个二次方程。
$$ (EG - F^2)\,k^2 - (eG - 2fF + gE)\,k + (eg - f^2) = 0 . $$ {#eq:gmap-principal-equation}
它的根是 $k_1$ 和 $k_2$，所以由韦达定理
$$ k_1 k_2 = \frac{eg - f^2}{EG - F^2} , \qquad k_1 + k_2 = \frac{eG - 2fF + gE}{EG - F^2} . $$ {#eq:gmap-det-trace}
这些是$W_{\mathbf{p}}$的行列式和迹，第六章将它们作为曲面的两个主要不变量。由于$EG - F^2 > 0$，该点是椭圆型、双曲型或抛物型，取决于$eg - f^2$是正、负还是零，前提是$B \ne 0$。

切向量$\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v \ne \mathbf{0}$在$B\binom{a}{b} = k\,M\binom{a}{b}$成立时为主切向量，对于某个$k$而言。由于$M\binom{a}{b} \ne \mathbf{0}$，当两个向量$M\binom{a}{b}$和$B\binom{a}{b}$平行时，该条件成立，即
$$ (fE - eF)\,a^2 + (gE - eG)\,ab + (gF - fG)\,b^2 = 0 . $$ {#eq:gmap-lines-equation}
当$(a, b) = (u', v')$对每个$t$都满足@eq:gmap-lines-equation时，曲线$t \mapsto \mathbf{x}(u(t), v(t))$是曲率线。同样，当
$$ e\,u'^2 + 2f\,u'v' + g\,v'^2 = 0 . $$ {#eq:gmap-asymptotic-equation}
当$F = f = 0$时，方程@eq:gmap-lines-equation变为$(gE - eG)\,ab = 0$。因此，坐标曲线是曲率线，沿$\mathbf{x}_u$的主曲率为$e/E$，沿$\mathbf{x}_v$的主曲率为$g/G$。

## 旋转曲面与环面

这里$e$、$f$、$g$表示二阶形式的系数，因此我们将@eq:rsf-revolution的轮廓曲线写作$(\varphi(v), \psi(v))$，具有$\varphi > 0$且单位速度，$\varphi'^2 + \psi'^2 = 1$。

::: example ex:gmap-revolution (旋转曲面)
图表$\mathbf{x}(u, v) = (\varphi(v)\cos u, \ \varphi(v)\sin u, \ \psi(v))$有$E = \varphi^2$、$F = 0$、$G = 1$，由@prop:ffm-revolution得出。它的偏导数为$\mathbf{x}_u = (-\varphi\sin u, \varphi\cos u, 0)$和$\mathbf{x}_v = (\varphi'\cos u, \varphi'\sin u, \psi')$，与
$$ \mathbf{x}_u \times \mathbf{x}_v = \varphi\,(\psi'\cos u, \ \psi'\sin u, \ -\varphi') , \qquad \mathbf{N} = (\psi'\cos u, \ \psi'\sin u, \ -\varphi') . $$
由$\mathbf{x}_{uu} = (-\varphi\cos u, -\varphi\sin u, 0)$、$\mathbf{x}_{uv} = (-\varphi'\sin u, \varphi'\cos u, 0)$和$\mathbf{x}_{vv} = (\varphi''\cos u, \varphi''\sin u, \psi'')$可知，
$$ e = -\varphi\,\psi' , \qquad f = 0 , \qquad g = \varphi''\psi' - \varphi'\psi'' . $$
主曲率在纬线方向上为$-\psi'/\varphi$，在经线方向上为$\varphi''\psi' - \varphi'\psi''$。第二个曲率等于轮廓曲线在$xz$平面内的带符号的曲率的负值。
:::

具有$\varphi = A + R\cos v$和$\psi = R\sin v$、$A > R > 0$的环面，其轮廓曲线不是单位速度的，因此我们直接计算。它的参数图法向量为$\mathbf{N} = (\cos v\cos u, \ \cos v\sin u, \ \sin v)$，即外法向量，并且
$$ E = (A + R\cos v)^2 , \quad F = 0 , \quad G = R^2 , \qquad e = -\cos v\,(A + R\cos v) , \quad f = 0 , \quad g = -R . $$ {#eq:gmap-torus}
主曲率沿纬线方向为$-\cos v/(A + R\cos v)$，沿经线方向为$-1/R$。它们的乘积$\cos v / (R(A + R\cos v))$与$\cos v$同号。所以环面的外半部分是椭圆型的，内半部分是双曲型的，顶部和底部的圆$v = \pm\pi/2$是抛物型的，如@fig:gmap-point-types所示。@fig:gmap-asymptotic的渐近曲线满足@eq:gmap-asymptotic-equation，在这里就是$\cos v\,(A + R\cos v)\,u'^2 + R\,v'^2 = 0$。

::: figure fig:gmap-point-types {fig=g3-gmap-point-types width=0.7}
具有$A = 2$和$R = 0.8$的环面。外侧一半呈深色，是椭圆型；内侧一半呈浅色，是双曲型；两者相接的两个圆是抛物型。
:::

## 电脑求主曲率

::: algorithm alg:gmap-principal (在一个坐标图中，主曲率)
输入一个图表$\mathbf{x}$、一个点$(u, v)$和一个步长$h$。

1. 按@alg:ffm-coefficients计算$E$、$F$、$G$，并计算参数图法向量$\mathbf{N}$。
2. 用步长$h$计算$\mathbf{x}_{uu}$、$\mathbf{x}_{uv}$、$\mathbf{x}_{vv}$的中心差分，用@eq:gmap-efg计算$e$、$f$、$g$。
3. 设$m = (eG - 2fF + gE)/(2(EG - F^2))$和$d = (eg - f^2)/(EG - F^2)$，分别为$M^{-1}B$的半迹和行列式。返回$k_{1,2} = m \pm \sqrt{\max(m^2 - d, 0)}$。
4. 对于方向$k_1$，取$B - k_1 M$的较大行$(r, s)$；$(B - k_1M)\binom{a}{b} = \mathbf{0}$的解为$(a, b) = (s, -r)$。在脐点处，两个行都消失，所有方向均为主方向。将$a\,\mathbf{x}_u + b\,\mathbf{x}_v$缩放至长度$1$，并求其与$\mathbf{N}$的叉积。
:::

::: lean alg:gmap-principal
:::

```go file=examples/G3/surface/shape.go region=second
// SecondForm returns the coefficients e = <N, x_uu>, f = <N, x_uv> and g = <N, x_vv> of the second fundamental
// form at (u, v), with the unit normal N = x_u x x_v / |x_u x x_v| and the second partial derivatives by central
// differences with the step h. The errors are of order h^2 plus rounding errors of order 1e-16 / h^2, so h near
// 1e-4 is a good choice.
func SecondForm(x Patch, u, v, h float64) (e, f, g float64) {
    n, _, _ := Normal(x, u, v, h, 0)
    c := x(u, v)
    xuu := x(u+h, v).Add(x(u-h, v)).Sub(c.Scale(2)).Scale(1 / (h * h))
    xvv := x(u, v+h).Add(x(u, v-h)).Sub(c.Scale(2)).Scale(1 / (h * h))
    xuv := x(u+h, v+h).Sub(x(u+h, v-h)).Sub(x(u-h, v+h)).Add(x(u-h, v-h)).Scale(1 / (4 * h * h))
    return n.Dot(xuu), n.Dot(xuv), n.Dot(xvv)
}
```

```go file=examples/G3/surface/shape.go region=principal
// Principal returns the principal curvatures k1 >= k2 of x at (u, v) for the normal x_u x x_v, and unit principal
// directions d1 and d2 in R^3. The curvatures are the eigenvalues of M^{-1}B, where M and B are the matrices of
// the first and the second fundamental form, and a direction for k is a nonzero solution of (B - kM)c = 0. At an
// umbilic, where B = kM, every direction is principal, and d1 is x_u / |x_u|.
func Principal(x Patch, u, v, h float64) (k1, k2 float64, d1, d2 Vec) {
    E, F, G := FirstForm(x, u, v, h)
    e, f, g := SecondForm(x, u, v, h)
    det := E*G - F*F
    H := (e*G - 2*f*F + g*E) / (2 * det) // half the trace of M^{-1}B
    K := (e*g - f*f) / det               // the determinant of M^{-1}B
    r := math.Sqrt(math.Max(H*H-K, 0))
    k1, k2 = H+r, H-r
    xu, xv := Partials(x, u, v, h)
    n, _, _ := Normal(x, u, v, h, 0)
    // The two rows of B - k1 M. Each is orthogonal to the solution c, so c is the row turned by a right angle.
    a1, b1 := e-k1*E, f-k1*F
    a2, b2 := f-k1*F, g-k1*G
    if a2*a2+b2*b2 > a1*a1+b1*b1 {
        a1, b1 = a2, b2
    }
    if a1*a1+b1*b1 < 1e-18*(e*e+f*f+g*g+1) {
        d1 = xu.Scale(1 / xu.Norm())
    } else {
        w := xu.Scale(b1).Sub(xv.Scale(a1))
        d1 = w.Scale(1 / w.Norm())
    }
    return k1, k2, d1, n.Cross(d1)
}
```

项$\max(m^2 - d, 0)$防止小负数在脐点附近因舍入而产生误差，此时$m^2 - d = ((k_1 - k_2)/2)^2$接近$0$。二阶差分的误差来自公式本身为阶$h^2$，来自舍入为阶$10^{-16}/h^2$，因此$h = 10^{-4}$在约$10^{-8}$处达到平衡。该软件包的测试检查单位球面（$k_1 = k_2 = -1$）、半径为$2$的圆柱面（$0$和$-1/2$，其中母线作为第一方向），以及在五个$v$值处的环面（@eq:gmap-torus）、鞍点（$z = xy$）（$\pm 1$）和半轴为$3$、$2$、$1$的椭球面的脐点。所有测试结果均达到$10^{-5}$或更优精度。

::: check chk:gmap-coordinates
1. 用@eq:gmap-principal-equation，由$E$、$F$、$G$及$e$、$f$、$g$求圆柱面$\mathbf{x}(u, v) = (r\cos u, r\sin u, v)$的主曲率。
2. 在环面@eq:gmap-torus上，哪些点处纬线的法曲率等于经线的法曲率？
:::
