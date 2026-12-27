---
title: Weierstrass–Enneper 公式
---

极小曲面在等温坐标下的坐标函数是调和函数，而平面上的调和函数是复函数的实部。本节把这一点变成一种方法：两个具有复系数的多项式$f$和$g$给出一个极小曲面。悬链面与螺旋面族中的每个曲面，都可以由同一个曲面经过一个复相位的旋转得到。

## 三个复变导数

把平面上的点$(u, v)$与$z = u + iv \in \mathbb{C}$等同。对于坐标图$\mathbf{x} = (x_1, x_2, x_3)$，令
$$ \phi_k = \frac{\partial x_k}{\partial u} - i\,\frac{\partial x_k}{\partial v} , \qquad k = 1, 2, 3 . $$ {#eq:msf-phi}
则$\sum_k \phi_k^2 = \lVert \mathbf{x}_u \rVert^2 - \lVert \mathbf{x}_v \rVert^2 - 2i\langle \mathbf{x}_u, \mathbf{x}_v \rangle = E - G - 2iF$和$\sum_k \lvert \phi_k \rvert^2 = E + G$。所以
$$ \mathbf{x} \text{ is isothermal} \iff \phi_1^2 + \phi_2^2 + \phi_3^2 = 0 , \qquad \text{and then } \lambda^2 = \tfrac12 \big( \lvert \phi_1 \rvert^2 + \lvert \phi_2 \rvert^2 + \lvert \phi_3 \rvert^2 \big) . $$ {#eq:msf-isotropic}

$z$的多项式是调和函数最简单的来源。设$P(z) = \sum_n c_n z^n$，其中$c_n \in \mathbb{C}$，令$P'$为其逐项求导得到的导数。在变量$u$和$v$下，链式法则给出$\partial_u z^n = n z^{n-1}$和$\partial_v z^n = i n z^{n-1}$，所以
$$ \partial_u P = P' , \qquad \partial_v P = iP' , \qquad \Delta P = P'' + i^2 P'' = 0 . $$ {#eq:msf-polynomial}
记$P = A + iB$，其中$A$和$B$为实数。则$A$和$B$是调和函数，前两个等式表明$A_u + iB_u = P'$和$A_v + iB_v = iP'$。所以$A_u = \operatorname{Re} P'$和$A_v = -\operatorname{Im} P'$，即
$$ \frac{\partial A}{\partial u} - i \frac{\partial A}{\partial v} = P' . $$
所以对于$\mathbf{x} = \operatorname{Re}(P_1, P_2, P_3)$，@eq:msf-phi中的数$\phi_k$是$P_k'$。

## 公式

::: definition def:msf-weierstrass-data (Weierstrass 数据)
**Weierstrass 数据**是两个具有复系数的多项式$f$和$g$，满足$f \ne 0$。其曲面是$\mathbf{x} = \operatorname{Re}(\Phi_1, \Phi_2, \Phi_3)$，其中$\Phi_k$是多项式，对$\Phi_k(0) = 0$和$\Phi_k' = \phi_k$满足
$$ \phi_1 = \tfrac12 f \, (1 - g^2) , \qquad \phi_2 = \tfrac{i}{2} f \, (1 + g^2) , \qquad \phi_3 = f g . $$ {#eq:msf-weierstrass}
:::

::: lean def:msf-weierstrass-data
:::

::: theorem thm:msf-weierstrass (Weierstrass–Enneper 公式) {lean="none: this library has only the first fundamental form at one point, not that the surface is minimal and not its normal"}
设$(f, g)$是 Weierstrass 数据，其曲面为$\mathbf{x}$。则
$$ E = G = \lambda^2 = \tfrac14 \lvert f \rvert^2 \big( 1 + \lvert g \rvert^2 \big)^2 , \qquad F = 0 . $$
所以$\mathbf{x}$恰在满足$f(z) \ne 0$的点处是正则的。在那里它是极小的，其单位法向量为
$$ N = \frac{1}{1 + \lvert g \rvert^2} \big( 2\operatorname{Re} g, \ 2\operatorname{Im} g, \ \lvert g \rvert^2 - 1 \big) . $$ {#eq:msf-normal}
:::

::: proof
由@eq:msf-polynomial，对于$\mathbf{x}$，@eq:msf-phi中的$\phi_k$就是@eq:msf-weierstrass中对应的量。它们的平方和为
$$ \tfrac14 f^2 \big( (1 - g^2)^2 - (1 + g^2)^2 \big) + f^2 g^2 = \tfrac14 f^2 \cdot (-4g^2) + f^2 g^2 = 0 . $$
所以由@eq:msf-isotropic，$\mathbf{x}$是等温的，其中
$$ 2\lambda^2 = \tfrac14 \lvert f \rvert^2 \big( \lvert 1 - g^2 \rvert^2 + \lvert 1 + g^2 \rvert^2 \big) + \lvert f \rvert^2 \lvert g \rvert^2 = \tfrac12 \lvert f \rvert^2 \big( 1 + \lvert g \rvert^4 \big) + \lvert f \rvert^2 \lvert g \rvert^2 , $$
因为$\lvert 1 - w \rvert^2 + \lvert 1 + w \rvert^2 = 2 + 2\lvert w \rvert^2$。这是$\lambda^2$的公式，恰好在$0$处，其中$f = 0$。$\mathbf{x}$的坐标是多项式的实部，因此是调和的，且$\mathbf{x}$由@thm:msf-harmonic最小化。

对于法映射，设 $\mathbf{n} = (2\operatorname{Re} g, 2\operatorname{Im} g, \lvert g \rvert^2 - 1)$，并令 $\phi = (\phi_1, \phi_2, \phi_3)$。利用 $\operatorname{Re} g + i\operatorname{Im} g = g$ 和 $\operatorname{Re} g - i\operatorname{Im} g = \bar g$，
$$ \sum_k n_k \phi_k = f \big( (1 - g^2)\operatorname{Re} g + i(1 + g^2)\operatorname{Im} g + (\lvert g \rvert^2 - 1) g \big) = f \big( g - g^2 \bar g + \lvert g \rvert^2 g - g \big) = 0 . $$
这个和的实部和虚部分别是 $\langle \mathbf{n}, \mathbf{x}_u \rangle$ 和 $-\langle \mathbf{n}, \mathbf{x}_v \rangle$。所以 $\mathbf{n}$ 是曲面的法向量，且 $\lVert \mathbf{n} \rVert = 1 + \lvert g \rvert^2$。关于符号，$\mathbf{x}_u \times \mathbf{x}_v$ 的第三个坐标是
$$ \operatorname{Re}\phi_2 \operatorname{Im}\phi_1 - \operatorname{Re}\phi_1 \operatorname{Im}\phi_2 = \operatorname{Im}\big( \phi_1 \bar\phi_2 \big) = \tfrac14 \lvert f \rvert^2 \big( \lvert g \rvert^4 - 1 \big) = \lambda^2 \, \frac{\lvert g \rvert^2 - 1}{1 + \lvert g \rvert^2} , $$
即 $\lambda^2 \mathbf{n}/\lVert \mathbf{n} \rVert$ 的第三个坐标。这确定了在 $\lvert g \rvert \ne 1$ 处叉积的符号。如果 $g$ 不是常数，这些点是稠密的，由连续性可知符号处处成立。如果 $g$ 是常数，曲面位于一个平面内，直接计算 $\mathbf{x}_u \times \mathbf{x}_v$ 即可确定符号。
:::

由 @eq:rsf-stereo-inverse 可知，法向量 @eq:msf-normal 就是单位球面上立体投影 @eq:rsf-stereo 为 $g(z)$ 的点。所以 $g$ 是在立体投影坐标图中表示的高斯映射，而 $f$ 确定了曲面的大小。

::: example ex:msf-enneper-data (由 $f = 1$、$g = z$ 给出的恩内珀曲面)
对于 $f = 1$ 和 $g = z$，导数 $\phi = \big( \frac12(1 - z^2), \frac{i}{2}(1 + z^2), z \big)$ 满足
$$ \Phi_1 = \tfrac12 \Big( z - \frac{z^3}{3} \Big) , \qquad \Phi_2 = \tfrac{i}{2} \Big( z + \frac{z^3}{3} \Big) , \qquad \Phi_3 = \tfrac12 z^2 . $$
利用 $z^3 = u^3 - 3uv^2 + i(3u^2 v - v^3)$，实部为
$$ \mathbf{x}(u, v) = \tfrac12 \Big( u - \frac{u^3}{3} + uv^2, \ -v + \frac{v^3}{3} - u^2 v, \ u^2 - v^2 \Big) . $$
这是 @def:msf-enneper 在点 $(u, -v)$ 处的映射的 1/2。所以数据 $(1, z)$ 给出的是缩小一半的恩内珀曲面，且 $\lambda = \frac12(1 + u^2 + v^2)$。我们根据这些公式绘制了 @fig:msf-enneper。
:::

## 算法

包 `minimal` 计算由多项式数据给出的曲面。它把多项式存为复系数列表，构造 @eq:msf-weierstrass 中的乘积，再逐项积分。

::: algorithm alg:msf-weierstrass (由多项式数据构造的最小曲面)
输入：多项式 $f$ 和 $g$ 的系数，一点 $(u, v)$ 和一个角度 $t$。

1. 按 @eq:msf-weierstrass 构造多项式 $\phi_1$、$\phi_2$、$\phi_3$。
2. 在每一式中把 $c_n z^n$ 换成 $c_n z^{n+1}/(n + 1)$，得到 $\Phi_1$、$\Phi_2$、$\Phi_3$。
3. 对 $k = 1, 2, 3$ 返回 $\operatorname{Re}\big( e^{it} \Phi_k(u + iv) \big)$，其中每个多项式都用霍纳法求值。
:::

::: lean alg:msf-weierstrass
:::

```go file=examples/G3/minimal/minimal.go region=weierstrass
// Weierstrass returns the antiderivatives Phi_1, Phi_2, Phi_3 with Phi_k(0) = 0 of
// phi_1 = f(1 - g^2)/2, phi_2 = i f(1 + g^2)/2 and phi_3 = f g, for polynomial data f and g.
func Weierstrass(f, g Poly) [3]Poly {
    one := Poly{1}
    g2 := g.Mul(g)
    phi := [3]Poly{
        f.Mul(Add(0.5, one, -0.5, g2)),
        f.Mul(Add(0.5i, one, 0.5i, g2)),
        f.Mul(g),
    }
    var out [3]Poly
    for k, p := range phi {
        q := make(Poly, len(p)+1)
        for j, c := range p {
            q[j+1] = c / complex(float64(j+1), 0)
        }
        out[k] = q
    }
    return out
}

// Patch returns the surface x(u, v) = Re(e^{it} Phi(u + iv)) of the associate family of the data with the
// antiderivatives Phi. The value t = 0 gives the surface of the data.
func Patch(phi [3]Poly, t float64) surface.Patch {
    rot := cmplx.Exp(complex(0, t))
    return func(u, v float64) Vec {
        z := complex(u, v)
        var x Vec
        for k := range phi {
            x[k] = real(rot * phi[k].Eval(z))
        }
        return x
    }
}
```

测试对数据 $(1, z)$ 将结果与 @def:msf-enneper 对照。对数据 $f = 1 + z^2$ 和 $g = z^2$，它们在正方形 $[-0.8, 0.8]^2$ 上用步长 $10^{-4}$ 的中心差分计算 $H$，其中 $t = 0$、$0.4$、$\pi/2$、$2$。 $\lvert H \rvert$ 的最大值是 $1.6 \cdot 10^{-7}$，即差分的误差大小；$E$、$F$、$G$ 与 @thm:msf-weierstrass 一致到 $10^{-7}$。

## 关联家族

在角 $t$ 下，@alg:msf-weierstrass 中的每个 $\phi_k$ 都乘以 $e^{it}$。这保持 @eq:msf-isotropic 的两个和不变，因此得到具有相同 $\lambda$ 的新极小曲面。取 $t = \pi/2$ 时的曲面是[共轭曲面]{.idx}，整个族称为**关联族**。每个极小曲面都有这样的族，不限于多项式数据。

::: proposition prop:msf-associate-family (关联家族) {lean="none: this library has only that the first fundamental form stays the same at one point, not the existence of the conjugate chart"}
设 $\mathbf{x} \colon B \to \mathbb{R}^3$ 是具有等温坐标的极小坐标图，定义在开圆盘 $B$ 上。则存在定义在 $B$ 上的极小坐标图 $\mathbf{x}^*$，按 @eq:msf-phi 的记号满足 $\phi^* = i\phi$，且除平移外唯一。对每个 $t$，映射
$$ \mathbf{x}_t = \cos t \, \mathbf{x} + \sin t \, \mathbf{x}^* $$
是极小且等温的，具有与$\mathbf{x}$相同的$\lambda$，且具有相同的单位法向量$N(u, v)$。因此，映射$\mathbf{x}(u, v) \mapsto \mathbf{x}_t(u, v)$是局部等距映射。
:::

::: proof
由 @thm:msf-harmonic 可知，每个坐标 $x_k$ 都是调和的，所以 $B$ 上的场 $(\partial_v x_k, -\partial_u x_k)$ 是闭的：$\partial_v \partial_v x_k = \partial_u(-\partial_u x_k)$。由 @thm:poincare-lemma 可知，它有势函数 $x^*_k$，除常数外唯一，满足 $\partial_u x^*_k = \partial_v x_k$ 和 $\partial_v x^*_k = -\partial_u x_k$。于是
$$ \phi^*_k = \partial_v x_k + i\,\partial_u x_k = i\big( \partial_u x_k - i\,\partial_v x_k \big) = i\phi_k , $$
且 $\Delta x^*_k = \partial_u\partial_v x_k - \partial_v\partial_u x_k = 0$。映射 $\mathbf{x}_t$ 具有 $\phi_t = (\cos t + i\sin t)\phi = e^{it}\phi$ 和调和坐标。@eq:msf-isotropic 的两个和对 $\phi_t$ 和 $\phi$ 都相同，所以 $\mathbf{x}_t$ 是等温的，具有相同的 $\lambda$，并由 @thm:msf-harmonic 可知它是极小的。

对于法向量，写出 $\phi = \mathbf{a} + i\mathbf{b}$，其中 $\mathbf{a} = \mathbf{x}_u$ 和 $\mathbf{b} = -\mathbf{x}_v$ 是实向量。把叉积按同一公式推广到复向量，得到 $\phi \times \bar\phi = -2i \, \mathbf{a} \times \mathbf{b}$，所以
$$ \mathbf{x}_u \times \mathbf{x}_v = -\mathbf{a} \times \mathbf{b} = -\tfrac{i}{2} \, \phi \times \bar\phi . $$
对于 $\phi_t = e^{it}\phi$，因子 $e^{it} e^{-it} = 1$ 抵消，所以 $\mathbf{x}_{t,u} \times \mathbf{x}_{t,v} = \mathbf{x}_u \times \mathbf{x}_v$。最后一条结论由 @thm:ffm-isometry-criterion 得出。
:::

对多项式数据，共轭曲面对应的数据是 $(if, g)$，而 $\mathbf{x}_t$ 是对应数据 $(e^{it} f, g)$ 的曲面。对于悬链面 $\mathbf{c}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$，按 @eq:msf-phi 算出的数值是
$$ \phi^{\mathbf c} = \big( -\cosh v\sin u - i\sinh v\cos u , \ \cosh v\cos u - i\sinh v\sin u , \ -i \big) . $$
螺旋面 $\mathbf{h}(u, v) = (\sinh v\sin u, -\sinh v\cos u, u)$ 的 $\phi^{\mathbf h} = (\sinh v\cos u - i\cosh v\sin u, \ \sinh v\sin u + i\cosh v\cos u, \ 1)$ 逐项比较可得 $\phi^{\mathbf h} = i\phi^{\mathbf c}$。所以螺旋面是悬链面的共轭曲面，而 @eq:ffm-family 是它的关联族。它见 @fig:msf-associate。

::: figure fig:msf-associate {fig=g3-msf-associate width=1.0}
关联族 $\mathbf{x}_t = \cos t\,\mathbf{c} + \sin t\,\mathbf{h}$ 从悬链面（$t = 0$）过渡到螺旋面（$t = \pi/2$），其中 $0 \le u \le 2\pi$，$\lvert v \rvert \le 1$。每个曲面上都画有同一条曲线 $v = 0.6$。它在所有曲面上长度相同，沿它的法向量也相同。
:::

::: check chk:msf-weierstrass
1. 求数据$f = 2$、$g = 0$的表面。
2. 求问题1中曲面的共轭曲面。
3. 证明 $\phi = (1, i, 0)$ 满足 @eq:msf-isotropic，并求具有这些 $\phi_k$ 的坐标图。
:::
