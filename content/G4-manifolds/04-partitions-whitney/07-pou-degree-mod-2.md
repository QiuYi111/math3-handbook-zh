---
title: 模2度数与布劳威尔定理
---

圆周映射$z \mapsto z^3$用复数记号表示时，把圆周覆盖三次。每个点都有三个原像，邻近映射的每个正则值也有奇数个原像。本节说明，原像个数的奇偶性是光滑同伦的不变量。利用这一不变量，可以证明球面的恒等映射不与常值映射同伦，并且每个把闭球连续映射到自身的映射都有不动点。

## 一维紧致流形

奇偶性论证依赖一个关于曲线的事实：紧致曲线的端点数为偶数。

::: proposition prop:pou-one-manifolds (紧致一维流形) {lean="none: the proof is long and is left to a later pass"}
每个紧致连通、带边的光滑$1$维流形都微分同胚于圆$S^1$或区间$[0, 1]$。因此，每个紧致、带边的光滑$1$维流形的边界都有偶数个点。
:::

::: proof
我们分三步给出证明概要；详见[@milnor1965, 附录]。

1. 如@sec:pou-uses所示，用单位分解在每条切线上取一个内积，使其光滑地依赖于点。于是每个点都有按弧长给定的参数化，即一个映射$\gamma$，其定义域是一个满足$\lVert \gamma' \rVert = 1$的区间，而且是到某个开集上的微分同胚。
2. 两条按弧长给定的参数化，若它们的像相交，就可以比较。用参数表示，它们一致的集合是一个或两个区间，并且在每个区间上，两个参数只差一个平移或反射。如果是一个区间，两条参数化就合并为一条定义在更长区间上的参数化。如果是两个区间，像集的并就是一个圆。
3. 取一条不能延拓的弧长参数化。如果没有出现圆，那么由紧致性可知，它的长度有限，而且两端分别收敛到流形的边界点。所以该流形是一条弧，有两个边界点。

第二个结论随之成立，因为紧致流形只有有限多个连通分支，而每个分支有$0$个或$2$个边界点。
:::

## 原像计数

从现在起，$M$和$N$是同维数为$n$的光滑流形，其中$M$紧致且没有边界，$F \colon M \to N$光滑。

::: lemma lem:pou-stack (记录片叠放) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
设$y$是$F$的正则值。则$F^{-1}(y)$是有限集，记为$\{ p_1, \dots, p_k \}$，并且$y$有开邻域$V$，使得$F^{-1}(V)$是互不相交的开集$U_1, \dots, U_k$的并，每个开集都被$F$微分同胚地映到$V$上。特别地，$V$的每个点都是正则值，恰有$k$个原像。
:::

::: proof
在每个$p \in F^{-1}(y)$处，微分$dF_p$是满射，所以它是维数为$n$的空间之间的同构。由反函数定理（@thm:tgt-inverse-function），$F$把$p$的开邻域微分同胚地映到$y$的开邻域上。特别地，在$p$附近，$p$是$F^{-1}(y)$中唯一的点。因此，$F^{-1}(y)$是紧空间$M$中由孤立点组成的闭子集，所以是有限集。取$p_i$的这些两两不相交的邻域$U'_i$，它们分别映到$V_i$上。集合$F(M \setminus \bigcup_i U'_i)$是紧的，且不包含$y$。令$V$为$V_i$与这个紧集补集的交，并令$U_i = U'_i \cap F^{-1}(V)$。
:::

所以，在正则值上，数值$\# F^{-1}(y)$是局部常数。它在临界值处会改变。对于圆圈$S^1$的高度$(x, y) \mapsto y$，在临界值$\pm 1$与$0$之间，其原像的个数是$2$；在这些值之外，则不是。因此，在每个临界值处，该数值会跳跃$2$。奇偶性不会改变，下一节将说明原因。

::: lemma lem:pou-homotopy-count (奇偶性的同伦不变性) {lean="none: the proof needs the classification of compact 1-manifolds, which this library has not stated yet"}
设$F, G \colon M \to N$光滑同伦，并设$y$是二者的正则值。则$\# F^{-1}(y) \equiv \# G^{-1}(y) \pmod 2$。
:::

::: proof
取一个光滑同伦$H \colon M \times \mathbb{R} \to N$，从$F$到$G$，并满足：当$t \le 1/3$时等于$F$，当$t \ge 2/3$时等于$G$，如@sec:pou-transversality所示。由@lem:pou-stack可知，$y$有邻域$V$，其中的点都是$F$和$G$的公共正则值，并且在该邻域上两个原像个数都保持不变。由@thm:pou-sard可知，$V$中有$H$的正则值$z$。所以可以把$y$换成$z$，并假设$y$也是$H$的正则值。

于是$H^{-1}(y)$是$M \times \mathbb{R}$中的嵌入子流形，维数为$1$（@thm:sie-regular-level-set），而且是闭集。当$t < 1/3$时，它是集合$F^{-1}(y) \times (-\infty, 1/3)$，即有限条竖直线的并；当$t > 2/3$时，它是$G^{-1}(y) \times (2/3, \infty)$。所以部分$W = H^{-1}(y) \cap \big( M \times [0, 1] \big)$是紧致的$1$维带边流形，其边界是
$$ \partial W = \big( F^{-1}(y) \times \{ 0 \} \big) \cup \big( G^{-1}(y) \times \{ 1 \} \big) . $$
由@prop:pou-one-manifolds可知，此集合的点数为偶数。
:::

证明把原像配对：每条弧$W$连接其中两个原像，或者在底部连接两个，或者在顶部连接两个，或者一端各连接一个。弧折返的地方就是原像个数发生变化的地方，变化量为$2$。

要比较一个映射的两个正则值，我们可以用微分同胚将其中一个移动到另一个。

::: lemma lem:pou-homogeneity (齐性) {lean="none: this library has not stated it yet"}
设$N$为一个连通的光滑流形且$y, z \in N$。则存在一个微分同胚$\phi \colon N \to N$，它在光滑意义下同伦于恒等映射，且满足$\phi(y) = z$。
:::

::: proof
称$y$和$z$相关，当且仅当存在这样的$\phi$。这是等价关系，由微分同胚的复合与求逆可得。我们证明每一类都是开集；那么每一类也是闭集，因为它是其他类的补集，且由于$N$连通，所以只有一个类。

设 $y \in N$，取以 $y$为中心的坐标图，其像包含球 $B_3$。设 $\beta = b_{1,2}$为 @eq:pou-bump-rn的截断函数，$L$为 $\lVert \nabla \beta \rVert$的一个上界。对于 $\lVert \mathbf{v} \rVert < \min(1, 1/L)$和 $s \in [0, 1]$，设 $\phi_s(\mathbf{x}) = \mathbf{x} + s \beta(\mathbf{x}) \mathbf{v}$。则 $\phi_s$在 $B_2$外恒为恒等映射，且 $\phi_1(\mathbf{0}) = \mathbf{v}$。

每个$\phi_s$都是单射：若$\phi_s(\mathbf{x}) = \phi_s(\mathbf{x}')$，则$\lVert \mathbf{x} - \mathbf{x}' \rVert = s \lvert \beta(\mathbf{x}) - \beta(\mathbf{x}') \rvert \lVert \mathbf{v} \rVert \le L \lVert \mathbf{v} \rVert \lVert \mathbf{x} - \mathbf{x}' \rVert$，这迫使$\mathbf{x} = \mathbf{x}'$。其雅可比行列式为$1 + s \nabla\beta(\mathbf{x}) \cdot \mathbf{v} > 0$，因此它是局部微分同胚。它将$B_2$映射到$B_2$，因为$\beta(\mathbf{x}) \le L(2 - \lVert \mathbf{x} \rVert)$，且$B_2$的像在连通集$B_2$中既开又闭。所以$\phi_s$是$\mathbb{R}^n$上的微分同胚。通过坐标图移到$N$，再用恒等映射延拓，$\phi_1$是$N$上的微分同胚，将$y$映射到坐标为$\mathbf{v}$的点。映射$(p, t) \mapsto \phi_{h(t)}(p)$，以$h$为@eq:pou-step中的步长，是从恒等映射到$\phi_1$的光滑同伦。因此$y$附近的所有点都与$y$相关。
:::

## 模 2 的次数

::: theorem thm:pou-mod2-degree (模 2 的次数是良定义的) {lean="none: the proof needs Sard's theorem for manifolds, which Mathlib does not have"}
设$M$为无边界的紧致光滑$n$维流形，$N$为连通的光滑$n$维流形，且$F \colon M \to N$为光滑映射。则$\# F^{-1}(y)$在$F$的所有正则值$y$处的奇偶性相同。若$G$与$F$在光滑意义下同伦，则$G$给出相同的奇偶性。
:::

::: proof
设$y$和$z$是$F$的正则值。取$\phi$如@lem:pou-homogeneity中所示，且满足$\phi(y) = z$。若$K$是从$N$的恒等映射到$\phi$的光滑同伦，则$(p, t) \mapsto K\big( F(p), t \big)$是从$F$到$\phi \circ F$的光滑同伦。$z$在$\phi \circ F$下的原像为$F^{-1}(y)$，且$z$是$\phi \circ F$的正则值，因为$\phi$是微分同胚。由@lem:pou-homotopy-count应用于$F$和$\phi \circ F$在值$z$处，
$$ \# F^{-1}(z) \equiv \# (\phi \circ F)^{-1}(z) = \# F^{-1}(y) \pmod 2 . $$
对于第二个命题，取一个对$F$和$G$都正则的值$y$；由@thm:pou-sard可知这样的值存在，因为两个测度为零集合的并集仍具有测度为零。然后@lem:pou-homotopy-count适用。
:::

::: definition def:pou-mod2-degree (模 2 的次数) {lean="none: this library has no degree modulo 2 yet"}
在@thm:pou-mod2-degree的情形中，$F$的**模 2 次数**是满足$\deg_2 F \equiv \# F^{-1}(y) \pmod 2$的数$\deg_2 F \in \{ 0, 1 \}$，其中$y$是$F$的任意正则值。
:::

一些例子，带有$n \ge 1$：

1. 对于紧致且连通的$M$，$M$的恒等映射有$\deg_2 = 1$：每个点都是正则值，且只有一个原像。
2. 常值映射 $F = c$具有 $\deg_2 F = 0$：每个点 $y \ne c$都是正则值且没有原像。
3. $z \mapsto z^k$的映射$S^1$具有$\deg_2 = k \bmod 2$：每个点有$\lvert k \rvert$个原像，全部关于$k \ne 0$正则。
4. 商映射 $S^2 \to \mathbb{R}P^2$具有 $\deg_2 = 0$：每个点有两个原像。

由例 1 和例 2 可知，正维紧连通流形的恒等映射不能光滑同伦于常值映射。

对于映射$F \colon S^1 \to S^1$，计数可以进一步细化。在正则点$p$处，微分$dF_p$要么保持要么反转圆圈的方向；相应地计数为$+1$或$-1$。$F^{-1}(y)$的有符号计数不依赖于正则值$y$，它是整数度，即$F$绕自身旋转的次数。第10章对任意维数的定向流形上的映射定义了该概念。@fig:pou-degree展示了一个度为$1$且存在折点的映射。

::: figure fig:pou-degree {fig=g4-pou-degree width=1.0}
一个度数为$1$的映射$F \colon S^1 \to S^1$，它折叠回两次，画作$\theta \in [0, 2\pi]$上的角$F(\theta) = \theta + 1.6 \sin 2\theta$。 $F$的值始终落在$[0, 2\pi]$中。 (a) 带有两条正则值水平线$y_1 = 3$和$y_2 = 1.5$的图像。原像已标出，$F$递增处为实心，递减处为空心。 (b) 定义域圆周上的同一组原像，并标出$F'$的符号：$y_1$有一个$1$原像，$y_2$有$3$个，两者均为奇数，且两个带符号计数均为$1$。
:::

::: algorithm alg:pou-degree (圆的映射的度数)
输入：给定角度的$S^1$的光滑映射$F$，一个值$y$，以及采样点数$m$。

1. 对于$i = 0, \dots, m$，令$\theta_i = 2\pi i/m$和$d_i = F(\theta_i) - y$，化为区间$(-\pi, \pi]$。
2. 对于每个$i < m$，当$d_i$和$d_{i+1}$符号相反且$\lvert d_{i+1} - d_i \rvert < \pi$成立时，在$[\theta_i, \theta_{i+1}]$中计数一个前像，若$d_{i+1} > d_i$则符号为$+1$，否则符号为$-1$。
3. 报告原像的个数以及符号之和。

输出：数$\# F^{-1}(y)$、它的奇偶性$\deg_2 F$，以及整数度数。
:::

条件$\lvert d_{i+1} - d_i \rvert < \pi$跳过了约化差从$\pi$到$-\pi$的跃变，这一跃变不是原像。当$m$足够大时，每个正则值的每个原像恰好被计数一次。软件包`examples/G4/whitney`在映射@fig:pou-degree上对许多值$y$运行该算法，它的测试检查计数是否为奇数，以及带符号的计数是否全为$1$。

```go file=examples/G4/whitney/degree.go region=degree
// Reduce returns the angle x reduced to the interval (-pi, pi].
func Reduce(x float64) float64 {
    x = math.Mod(x+math.Pi, 2*math.Pi)
    if x <= 0 {
        x += 2 * math.Pi
    }
    return x - math.Pi
}

// Count counts the preimages of the value y under a map f of the circle, given on angles, from m samples. A
// preimage is a sign change of d(t) = f(t) - y reduced to (-pi, pi], with no jump across pi. It returns the number
// of preimages and the sum of their signs, +1 where f increases and -1 where it decreases.
func Count(f func(float64) float64, y float64, m int) (count, signed int) {
    prev := Reduce(f(0) - y)
    for i := 1; i <= m; i++ {
        t := 2 * math.Pi * float64(i) / float64(m)
        d := Reduce(f(t) - y)
        if math.Abs(d-prev) < math.Pi && ((prev < 0 && d >= 0) || (prev >= 0 && d < 0)) {
            count++
            if d > prev {
                signed++
            } else {
                signed--
            }
        }
        prev = d
    }
    return count, signed
}

// Folded is the map of the circle with the lift F(t) = t + 1.6 sin 2t, of degree 1 with two folds.
func Folded(t float64) float64 { return t + 1.6*math.Sin(2*t) }

// Power returns the map z -> z^k of the circle, on angles t -> kt.
func Power(k int) func(float64) float64 {
    return func(t float64) float64 { return float64(k) * t }
}
```

## 收缩与布劳威尔定理

设$\bar{B}^n$是$\mathbb{R}^n$中的闭单位球，它是边界为$S^{n-1}$的光滑流形（@ex:smf-closed-ball）。$\bar{B}^n$上的映射在每一点附近都能延拓为光滑映射时就是光滑的，如第 1 章所述。

::: proposition prop:pou-no-retraction (球上没有收缩) {lean="none: the proof needs the theorem that the degree modulo 2 is well defined, which this library has not stated yet"}
不存在光滑映射 $r \colon \bar{B}^n \to S^{n-1}$ 满足 $r(\mathbf{x}) = \mathbf{x}$ 对所有 $\mathbf{x} \in S^{n-1}$。
:::

将空间映射到其子集上、并固定子集中每个点的映射称为**收缩**。该命题说明，球面不是球的光滑收缩核。

::: proof
对于$n = 1$，球$[-1, 1]$是连通的，而$S^0 = \{ \pm 1 \}$不连通，因此甚至不存在从球到$S^0$的连续映射。设$n \ge 2$，并假设$r$存在。设
$$ H(\mathbf{x}, t) = r\big( h(t) \mathbf{x} \big) , \qquad \mathbf{x} \in S^{n-1}, \ t \in \mathbb{R} , $$
其中$h$取@eq:pou-step的步长。它是光滑的，因为$h(t)\mathbf{x}$位于球内，且$r$在此处光滑。$H(\mathbf{x}, 0) = r(\mathbf{0})$是常值映射，且$H(\mathbf{x}, 1) = r(\mathbf{x}) = \mathbf{x}$。所以$S^{n-1}$的恒等映射光滑同伦于常值映射。但恒等映射的$\deg_2$是$1$，而常值映射的$\deg_2$是$0$，这由@thm:pou-mod2-degree可得，因为$S^{n-1}$是紧致的、连通的，且维数为$n - 1 \ge 1$。
:::

::: theorem thm:pou-brouwer (布劳威尔不动点定理) {lean="none: Mathlib has no Brouwer fixed point theorem"}
每一个连续映射$f \colon \bar{B}^n \to \bar{B}^n$都有一个不动点。
:::

这是**布劳威尔不动点定理**[@brouwer1911]。证明把一个没有不动点的映射转化为一个收缩，如@fig:pou-retraction所示。

::: figure fig:pou-retraction {fig=g4-pou-retraction width=0.6}
@thm:pou-brouwer证明中的收缩。若对每个$\mathbf{x}$都有$g(\mathbf{x}) \ne \mathbf{x}$，则从$g(\mathbf{x})$出发、经过$\mathbf{x}$的射线与圆交于一点$r(\mathbf{x})$。图中画出了三个点$\mathbf{x}$及其射线；圆上的点$\mathbf{x}$的像是它自身$r(\mathbf{x})$。
:::

::: proof
首先设$g \colon \bar{B}^n \to \bar{B}^n$为光滑的，并且假设$g(\mathbf{x}) \ne \mathbf{x}$对所有$\mathbf{x}$成立。设$\mathbf{u} = \mathbf{x} - g(\mathbf{x})$，并设$r(\mathbf{x}) = \mathbf{x} + t \mathbf{u}$，其中$t \ge 0$满足$\lVert \mathbf{x} + t\mathbf{u} \rVert^2 = 1$：
$$ t(\mathbf{x}) = \frac{-\mathbf{x} \cdot \mathbf{u} + \sqrt{(\mathbf{x} \cdot \mathbf{u})^2 + \lVert \mathbf{u} \rVert^2 \big( 1 - \lVert \mathbf{x} \rVert^2 \big)}}{\lVert \mathbf{u} \rVert^2} . $$
根号下的项在$\bar{B}^n$上为正。它只可能在$\lVert \mathbf{x} \rVert = 1$且$\mathbf{x} \cdot \mathbf{u} = 0$处变为零，即$\mathbf{x} \cdot g(\mathbf{x}) = 1$；结合$\lVert g(\mathbf{x}) \rVert \le 1$，这迫使$g(\mathbf{x}) = \mathbf{x}$成立。所以由上述公式，$r$在$\bar{B}^n$的邻域内光滑。当$\lVert \mathbf{x} \rVert = 1$时，有$\mathbf{x} \cdot \mathbf{u} = 1 - \mathbf{x} \cdot g(\mathbf{x}) \ge 0$，所以$t(\mathbf{x}) = 0$和$r(\mathbf{x}) = \mathbf{x}$。这与@prop:pou-no-retraction矛盾。因此，每个光滑的$g$都有不动点。

现在设$f$是连续函数且无不动点。函数$\lVert f(\mathbf{x}) - \mathbf{x} \rVert$在紧集$\bar{B}^n$上连续且为正，因此至少存在某个$\varepsilon \in (0, 1)$。根据Stone-Weierstrass定理（@thm:sw-stone-weierstrass），存在一个映射$P$，其分量为多项式，且在$\bar{B}^n$上满足$\lVert P - f \rVert < \varepsilon/3$。那么$g = P/(1 + \varepsilon/3)$是光滑的，将$\bar{B}^n$映射到$\bar{B}^n$，并满足$\lVert g - f \rVert < 2\varepsilon/3$。因此对所有$\mathbf{x}$有$\lVert g(\mathbf{x}) - \mathbf{x} \rVert > \varepsilon/3$，与第一部分矛盾。
:::

同样的论证结合惠特尼近似定理（@prop:pou-approximation），可得@prop:pou-no-retraction的连续形式，以及例 1 和例 2 的连续形式。

::: corollary cor:pou-sphere-identity (球面的恒等映射) {lean="none: the proof needs the theorem that the degree modulo 2 is well defined, which this library has not stated yet"}
对于$n \ge 1$，$S^n$的恒等映射不同伦于常值映射。
:::

::: proof
由@prop:pou-approximation的第2部分可知，两个光滑映射之间的同伦将给出一个光滑同伦。则它们的度数模$2$相同，但恒等映射的度数为$\deg_2 = 1$，常值映射的度数为$\deg_2 = 0$。
:::

::: check chk:pou-degree-mod-2
1. 计算 $\deg_2$ 的反自同构映射 $\mathbf{x} \mapsto -\mathbf{x}$ 的 $S^n$。
2. 求$S^1$上的映射$\theta \mapsto 2\theta$在值$\pi$处的所有原像，并验证原像的个数是偶数。
3. $\bar{B}^2$上的映射$f(\mathbf{x}) = -\mathbf{x}$有不动点吗？把$\bar{B}^2$旋转角度$\alpha$的旋转有不动点吗？
:::
