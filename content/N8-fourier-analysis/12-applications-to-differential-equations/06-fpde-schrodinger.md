---
title: 自由薛定谔方程
---

在量子力学中，粒子在时刻 $t$由一个复函数 $u(\cdot, t)$描述。除了一个常数因子外，$|u(x, t)|^2$是该粒子在 $x$处被发现的概率密度。在没有力作用且采用合适的单位时，它满足 **自由薛定谔方程**。
$$ i u_t + \Delta u = 0 . $$ {#eq:fpde-schrodinger}
由@sec:fpde-examples中的表格可知，乘数为$h_t(\xi) = e^{-4\pi^2 i t |\xi|^2}$。它是热方程在虚时间$it$处的因子。现在$|h_t| = 1$，而$t$可能为负数。

::: theorem thm:fpde-schrodinger (自由薛定谔方程) {lean="none: Mathlib has no Schrödinger equation for tempered distributions"}
设 $f \in \mathcal{S}'(\mathbb{R}^n)$。

1. 恰好存在一个族$u(t) \in \mathcal{S}'(\mathbb{R}^n)$、$t \in \mathbb{R}$，它在每个区间$[-T, T]$上有界，满足$u'(t) = i \Delta u(t)$和$u(0) = f$。它是$u(t) = T_{h_t} f$。
2. 若$f \in \mathcal{S}(\mathbb{R}^n)$，则$u(t) \in \mathcal{S}(\mathbb{R}^n)$，且$u$是@eq:fpde-schrodinger在$\mathbb{R}^n \times \mathbb{R}$上的解，其各阶导数均存在。
3. 若$f \in H^s(\mathbb{R}^n)$，则$\lVert u(t) \rVert_{H^s} = \lVert f \rVert_{H^s}$对所有$t$成立。特别地，$\lVert u(t) \rVert_2 = \lVert f \rVert_2$对$f \in L^2(\mathbb{R}^n)$成立。
:::

::: proof
$h_t$在$\xi$中的每个导数都是$h_t$乘以关于$t$和$\xi$的多项式。因此$h_t$是缓增的，对所有$|t| \le T$使用相同的常数，且$h_t \psi$关于$t$的导数是$-4\pi^2 i |\xi|^2 h_t \psi$，它在$\mathcal{S}(\mathbb{R}^n)$中。如同@thm:fpde-wave的证明一样，这给出了存在性和第2部分。

为证明唯一性，设$u$是这样的族，$\chi \in \mathcal{S}(\mathbb{R}^n)$且$\varphi_t = h_{-t} \chi$，于是$\varphi_t' = 4\pi^2 i |\xi|^2 \varphi_t$。由@lem:fpde-product，$\hat u(t)(\varphi_t)$的导数为$\hat u(t)(-4\pi^2 i |\xi|^2 \varphi_t + \varphi_t') = 0$。所以$\hat u(t)(h_{-t} \chi) = \hat f(\chi)$，而$\chi = h_t \psi$给出$\hat u(t)(\psi) = \hat f(h_t \psi)$。

第三部分成立是因为$|h_t \hat f| = |\hat f|$在@eq:tdis-sobolev中，且$H^0 = L^2$具有相同的范数。
:::

运算$T_{h_{-t}}$可以撤销$T_{h_t}$。热方程无法像这样被撤销，正如@exr:fpde-backward所示。

## 核与衰减

对于复时间下的热方程$z$，设$\operatorname{Re} z > 0$
$$ g_z(x) = \frac{1}{(4\pi z)^{n/2}} \, e^{-|x|^2/(4z)} , \qquad (4\pi z)^{-n/2} = |4\pi z|^{-n/2} e^{-i n \arg(z)/2} , \quad |\arg z| < \frac\pi2 . $$

::: proposition prop:fpde-dispersion (核与色散界) {lean="none: Mathlib has no Schrödinger kernel and no dispersive bound"}
设$f \in L^1(\mathbb{R}^n)$且$t \ne 0$。方程@thm:fpde-schrodinger的解$u(t)$是函数
$$ u(x, t) = \frac{1}{(4\pi i t)^{n/2}} \int_{\mathbb{R}^n} e^{i|x - y|^2/(4t)} \, f(y) \, dy , \qquad \frac{1}{(4\pi i t)^{n/2}} = \frac{e^{-i\pi n \operatorname{sgn}(t)/4}}{(4\pi|t|)^{n/2}} , $$ {#eq:fpde-schrodinger-kernel}
并且 $|u(x, t)| \le (4\pi|t|)^{-n/2} \, \lVert f \rVert_1$ 对所有 $x$ 成立。
:::

::: proof
计划是求$g_z$在复$z$处的变换，并让$z = \varepsilon + it$趋于$it$。

对于$z > 0$，由@eq:fpde-heat-kernel有$\hat g_z(\xi) = e^{-4\pi^2 z|\xi|^2}$。对固定的$\xi$，两边关于$\operatorname{Re} z > 0$在$z$中都是全纯的，左边由积分号下求导得到。所以两者在该处相等（@thm:cif-identity）。

设 $z = \varepsilon + it$与$\varepsilon > 0$。函数 $g_z * f$的变换为 $e^{-4\pi^2 (\varepsilon + it)|\xi|^2} \hat f(\xi)$。当$\varepsilon \to 0$时，它在每个$\xi$处趋于$h_t \hat f$，且其大小至多为$\lVert f \rVert_1$。因此，由控制收敛定理，它在$\mathcal{S}'(\mathbb{R}^n)$中趋于$h_t \hat f$，并在$\mathcal{S}'(\mathbb{R}^n)$中趋于$g_z * f \to u(t)$。

现在 $|e^{-|x|^2/(4z)}| = e^{-\varepsilon|x|^2/(4|z|^2)} \le 1$，所以 $|g_z| \le (4\pi|z|)^{-n/2} \le (4\pi|t|)^{-n/2}$。因为 $\varepsilon \to 0$，故 $\arg z \to \frac\pi2 \operatorname{sgn}(t)$。由控制收敛定理，$(g_z * f)(x)$对每个 $x$趋近于 @eq:fpde-schrodinger-kernel的右边，且所有这些函数都不超过 $(4\pi|t|)^{-n/2} \lVert f \rVert_1$。因此，$\mathcal{S}'(\mathbb{R}^n)$中的极限也是这个函数。
:::

核的绝对值是常数，所以它不在$L^1(\mathbb{R}^n)$中，@thm:ftr-convolution对它不适用。对于$f \in L^1 \cap L^2$，积分$\int |u|^2$是常数，而$\sup |u|$像$|t|^{-n/2}$一样衰减。所以解必定扩散。不同频率以不同的速度传播，这称为*色散*。

## 一个波包

::: example ex:fpde-packet (高斯波包)
设$n = 1$且$f(x) = e^{2\pi i k x} e^{-\pi x^2}$满足$k \in \mathbb{R}$，于是$\hat f(\xi) = e^{-\pi(\xi - k)^2}$。在$h_t \hat f$的逆变换中令$\xi = k + \eta$和$w = 1 + 4\pi i t$：
$$ u(x, t) = e^{2\pi i k x - 4\pi^2 i k^2 t} \int e^{-\pi w \eta^2 + 2\pi i \eta (x - 4\pi k t)} \, d\eta = e^{2\pi i k x - 4\pi^2 i k^2 t} \, \frac{1}{\sqrt w} \, e^{-\pi(x - 4\pi k t)^2 / w} . $$
这里$\sqrt w$的实部为正，我们用到了$g_z$在$z = \frac{w}{4\pi}$处的变换。由于$|w|^2 = 1 + 16\pi^2 t^2$和$\operatorname{Re} \frac1w = |w|^{-2}$，
$$ |u(x, t)|^2 = \frac{1}{\sqrt{1 + 16\pi^2 t^2}} \, \exp\Big( -\frac{2\pi (x - 4\pi k t)^2}{1 + 16\pi^2 t^2} \Big) . $$
中心以速度$4\pi k$移动，宽度乘以因子$\sqrt{1 + 16\pi^2 t^2}$。函数$|u|^2$下的面积始终为$\frac{1}{\sqrt2}$（@fig:fpde-schrodinger）。
:::

::: figure fig:fpde-schrodinger {fig=n8-fpde-schrodinger width=0.9}
波包$|u(x, t)|^2$在$k = 1$时的密度，时间取$t = 0$、$0.1$和$0.25$。中心分别为$0$、$1.257$和$3.142$，高度为$1$、$0.623$和$0.303$。虚线是$u(x, 0)$的实部。
:::

::: algorithm alg:fpde-schrodinger (大区间上的自由薛定谔方程)
1. 输入：按@alg:fpde-heat给出的$[-\frac L2, \frac L2)$上的复样本$f_j$，以及时间$t$
2. $c \leftarrow$$f$的快速变换
3. 对每个频率为$\xi$的$k$：$c_k \leftarrow e^{-4\pi^2 i t \xi^2} c_k$
4. 返回$c$的逆快速变换，并比较其$L^2$范数与$f$的范数
:::

```go file=examples/N8/pde/pde.go region=schrodinger
c := Forward(f)
for k := range c {
    xi := Freq(k, len(c), length)
    c[k] *= cmplx.Exp(complex(0, -4*math.Pi*math.Pi*t*xi*xi))
}
u := Backward(c)
```

在我们的测试中，波包的范数$\big( \frac LN \sum_j |u_j|^2 \big)^{1/2} = 2^{-1/4}$精确到$12$位数字保持不变。

::: check chk:fpde-schrodinger
1. 设$f(x) = e^{2\pi i k x}$是直线上的函数，属于$\mathcal{S}'(\mathbb{R})$。求$u(x, t)$及其速度，并与波包的速度比较。
2. 设$u$是@eq:fpde-schrodinger的解。$\overline{u(x, -t)}$是哪个方程的解？
3. 是否存在某个$f \in \mathcal{S}(\mathbb{R}^n)$及$f \ne 0$，使得相应的解当$t \to \infty$时在$L^2$中趋于$0$？
:::
