---
title: 坐标图的标架与克里斯托费尔符号
---

空间中的曲线有 Frenet 标架，第一章的 Frenet 方程给出标架向量在标架自身中的导数。曲面的坐标图也有标架。在坐标图$\mathbf{x}$的每一点，向量$\mathbf{x}_u$、$\mathbf{x}_v$和坐标图的法向量$\mathbf{N}$构成$\mathbb{R}^3$的一个基。我们在这个基中写出这三个向量的导数。本章所有坐标图都是光滑的，因此我们可以求任意阶导数，并利用@thm:schwarz交换求导顺序。

## 标架的导数

$\mathbf{N}$的导数是切向的，因为$\langle \mathbf{N}, \mathbf{N} \rangle = 1$，而@eq:gmap-weingarten在基$\mathbf{x}_u$、$\mathbf{x}_v$下给出了它们。$\mathbf{x}_u$和$\mathbf{x}_v$的导数是二阶导数$\mathbf{x}_{uu}$、$\mathbf{x}_{uv} = \mathbf{x}_{vu}$和$\mathbf{x}_{vv}$。它们具有法向分量和切向分量。法向分量分别为$e$、$f$、$g$，由@eq:gmap-efg得到，因为$\langle \mathbf{N}, \mathbf{x}_u \rangle = \langle \mathbf{N}, \mathbf{x}_v \rangle = 0$。我们给切向分量的系数命名。

::: definition def:egr-christoffel (克里斯托费尔符号)
设$\mathbf{x} \colon U \to S$为坐标图，其法向量为$\mathbf{N}$。$\mathbf{x}$的**克里斯托费尔符号**是$U$上的六个函数$\Gamma^k_{ij}$，其中$k = 1, 2$，$ij = 11, 12, 22$，它们满足
$$ \begin{aligned} \mathbf{x}_{uu} &= \Gamma^1_{11}\,\mathbf{x}_u + \Gamma^2_{11}\,\mathbf{x}_v + e\,\mathbf{N} , \\ \mathbf{x}_{uv} &= \Gamma^1_{12}\,\mathbf{x}_u + \Gamma^2_{12}\,\mathbf{x}_v + f\,\mathbf{N} , \\ \mathbf{x}_{vv} &= \Gamma^1_{22}\,\mathbf{x}_u + \Gamma^2_{22}\,\mathbf{x}_v + g\,\mathbf{N} . \end{aligned} $$ {#eq:egr-frame}
由于$\mathbf{x}_{vu} = \mathbf{x}_{uv}$，我们也记$\Gamma^k_{21} = \Gamma^k_{12}$。
:::

::: lean def:egr-christoffel
:::

下标$1$表示$u$，下标$2$表示$v$。因此，$\Gamma^k_{ij}$是第$i$个基向量沿第$j$个方向的导数中，第$k$个基向量分量的系数。将@eq:egr-frame和@eq:gmap-weingarten合在一起，就给出了整个标架的导数。它们就是[高斯-魏因加滕方程]{.idx}，作用相当于 Frenet 方程。@fig:egr-frame显示了沿一条坐标曲线的标架。

::: figure fig:egr-frame {fig=g3-egr-frame width=1.0}
托勒斯坐标图在坐标曲线$v = 0.6$上五个点处的标架：框架$\mathbf{x}_u$（蓝色）、$\mathbf{x}_v$（橙色）和$\mathbf{N}$（绿色）（左图）。沿曲线移动时标架转动，其向量长度也发生变化。右图：$\mathbf{x}_{uu}$在标架中的三个分量$\Gamma^1_{11} = 0$、$\Gamma^2_{11} = (A + R\cos v)\sin v/R$和$e$作为$v$的函数，其中$A = 2$，$R = 0.8$。它们不依赖于$u$，因为托勒斯是旋转曲面，所以沿左图曲线它们是常数。圆点标记的是$v = 0.6$。
:::

## 来自第一基本形式的符号

高斯-魏因加滕方程看起来像是外蕴数据。系数$e$、$f$、$g$和$a_{ij}$依赖于法向量。克里斯托费尔符号则不依赖：它们由$E$、$F$、$G$及其一阶导数确定。

::: proposition prop:egr-christoffel-formulas (由 E、F、G 得到克里斯托费尔符号)
一个坐标图的克里斯托费尔符号是三个线性方程组的解。
$$ \begin{aligned} E\,\Gamma^1_{11} + F\,\Gamma^2_{11} &= \tfrac12 E_u , & F\,\Gamma^1_{11} + G\,\Gamma^2_{11} &= F_u - \tfrac12 E_v , \\ E\,\Gamma^1_{12} + F\,\Gamma^2_{12} &= \tfrac12 E_v , & F\,\Gamma^1_{12} + G\,\Gamma^2_{12} &= \tfrac12 G_u , \\ E\,\Gamma^1_{22} + F\,\Gamma^2_{22} &= F_v - \tfrac12 G_u , & F\,\Gamma^1_{22} + G\,\Gamma^2_{22} &= \tfrac12 G_v . \end{aligned} $$ {#eq:egr-christoffel-systems}
每个系统都有@eq:ffm-matrix的矩阵$M$，因此它有且仅有一个解。如果$F = 0$，则
$$ \Gamma^1_{11} = \frac{E_u}{2E} , \quad \Gamma^2_{11} = -\frac{E_v}{2G} , \quad \Gamma^1_{12} = \frac{E_v}{2E} , \quad \Gamma^2_{12} = \frac{G_u}{2G} , \quad \Gamma^1_{22} = -\frac{G_u}{2E} , \quad \Gamma^2_{22} = \frac{G_v}{2G} . $$ {#eq:egr-christoffel-orthogonal}
:::

::: proof
将@eq:egr-frame的每一行分别与$\mathbf{x}_u$和$\mathbf{x}_v$取内积。法向项消失，剩下@eq:egr-christoffel-systems的左边。右边需要二阶导数与$\mathbf{x}_u$和$\mathbf{x}_v$的六个乘积。$E = \langle \mathbf{x}_u, \mathbf{x}_u \rangle$和$G = \langle \mathbf{x}_v, \mathbf{x}_v \rangle$的导数给出
$$ \langle \mathbf{x}_{uu}, \mathbf{x}_u \rangle = \tfrac12 E_u , \quad \langle \mathbf{x}_{uv}, \mathbf{x}_u \rangle = \tfrac12 E_v , \quad \langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle = \tfrac12 G_u , \quad \langle \mathbf{x}_{vv}, \mathbf{x}_v \rangle = \tfrac12 G_v . $$
$F = \langle \mathbf{x}_u, \mathbf{x}_v \rangle$的导数得到$F_u = \langle \mathbf{x}_{uu}, \mathbf{x}_v \rangle + \langle \mathbf{x}_u, \mathbf{x}_{uv} \rangle$和$F_v = \langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle + \langle \mathbf{x}_u, \mathbf{x}_{vv} \rangle$。所以
$$ \langle \mathbf{x}_{uu}, \mathbf{x}_v \rangle = F_u - \tfrac12 E_v , \qquad \langle \mathbf{x}_{vv}, \mathbf{x}_u \rangle = F_v - \tfrac12 G_u . $$ {#eq:egr-second-products}
这得到@eq:egr-christoffel-systems。每个方程组的行列式是$EG - F^2 > 0$。当$F = 0$时，每个方程组分解为两个仅含一个未知数的方程，其解为@eq:egr-christoffel-orthogonal。
:::

::: lean prop:egr-christoffel-formulas
:::

::: example ex:egr-polar (极坐标中的平面)
坐标图$\mathbf{x}(r, \theta) = (r\cos\theta, r\sin\theta, 0)$（其中$r > 0$）满足$E = 1$、$F = 0$、$G = r^2$。由@eq:egr-christoffel-orthogonal可知，唯一不为零的符号是
$$ \Gamma^1_{22} = -r , \qquad \Gamma^2_{12} = \frac1r . $$
我们可以直接看到：$\mathbf{x}_{\theta\theta} = -(r\cos\theta, r\sin\theta, 0) = -r\,\mathbf{x}_r$和$\mathbf{x}_{r\theta} = (-\sin\theta, \cos\theta, 0) = \frac1r\,\mathbf{x}_\theta$。因此，平坦曲面的克里斯托费尔符号不必为零。它们既取决于曲面，也取决于坐标。
:::

::: example ex:egr-revolution (旋转曲面)
对于@prop:gcv-revolution的坐标图$\mathbf{x}(u, v) = (\varphi(v)\cos u, \varphi(v)\sin u, \psi(v))$，有$E = \varphi^2$、$F = 0$、$G = 1$。所以$E_u = 0$和$E_v = 2\varphi\varphi'$，由@eq:egr-christoffel-orthogonal给出
$$ \Gamma^1_{12} = \frac{\varphi'}{\varphi} , \qquad \Gamma^2_{11} = -\varphi\varphi' , $$
其余四个符号为零。对于环面，$\varphi(v) = A + R\cos v$是角度$v$的函数，而该角度不是弧长。于是$G = R^2$，第二个符号是$-\varphi\varphi'/R^2$。
:::

局部等距映射$\boldsymbol{\varphi}$把坐标图$\mathbf{x}$映到坐标图$\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$，两者的$E$、$F$、$G$相同（@thm:ffm-isometry-criterion）。由@prop:egr-christoffel-formulas可知，两个坐标图的克里斯托费尔符号也相同。生活在曲面上、只能测量长度的虫子可以计算出这些符号。第8章说明了它们对虫子的意义：它们给出曲线加速度的切向部分。

## 计算符号

该命题给出一个算法，只需三个函数$E$、$F$、$G$，不需要映到空间中的映射。

::: algorithm alg:egr-christoffel (从度量出发的克里斯托费尔符号)
输入：$U$上的函数$E$、$F$、$G$，一点$(u, v)$和一个步长$h$。

1. 用步长$h$的中心差分，计算$E$、$F$、$G$在$(u, v)$处的六个一阶导数。
2. 对每个$ij = 11, 12, 22$，写出@eq:egr-christoffel-systems的右边，并用克莱姆法则解以$M$为矩阵的方程组。
3. 返回六个符号。
:::

::: lean alg:egr-christoffel
:::

```go file=examples/G3/surface/intrinsic.go region=christoffel
// Christoffel returns the symbols Gamma^k_ij at (u, v) as gam[k][i][j], where the index 0 stands for u and
// 1 for v. For each pair i, j it solves the two equations E Gamma^1 + F Gamma^2 = a, F Gamma^1 + G Gamma^2 = b,
// whose right sides a, b are the derivatives of E, F, G, found by central differences with the step h.
func Christoffel(m Metric, u, v, h float64) (gam [2][2][2]float64) {
    s := sample(m, u, v, h)
    E, F, G := s[1][1][0], s[1][1][1], s[1][1][2]
    Eu, Fu, Gu := s.du(0, h), s.du(1, h), s.du(2, h)
    Ev, Fv, Gv := s.dv(0, h), s.dv(1, h), s.dv(2, h)
    rhs := [2][2][2]float64{
        {{Eu / 2, Fu - Ev/2}, {Ev / 2, Gu / 2}},
        {{Ev / 2, Gu / 2}, {Fv - Gu/2, Gv / 2}},
    }
    det := E*G - F*F
    for i := 0; i < 2; i++ {
        for j := 0; j < 2; j++ {
            a, b := rhs[i][j][0], rhs[i][j][1]
            gam[0][i][j] = (G*a - F*b) / det
            gam[1][i][j] = (E*b - F*a) / det
        }
    }
    return gam
}
```

`Metric`是一个 Go 函数类型，它在一点返回$E$、$F$、$G$。函数`Induced`把坐标图转换为@alg:ffm-coefficients所计算的度量。测试以$10^{-7}$为误差限检查@ex:egr-polar的极坐标平面。在环面上，测试还检查@eq:egr-frame：向量$\mathbf{x}_{uu} - \Gamma^1_{11}\mathbf{x}_u - \Gamma^2_{11}\mathbf{x}_v$垂直于曲面。

::: check chk:egr-christoffel
1. 求平面的坐标系$(u, v, 0)$及圆柱面的坐标系$(\cos u, \sin u, v)$的克里斯托费尔符号。
2. 坐标图满足$E = G = \lambda(u, v)$和$F = 0$。用$\lambda$及其导数写出它的六个克里斯托费尔符号。
:::
