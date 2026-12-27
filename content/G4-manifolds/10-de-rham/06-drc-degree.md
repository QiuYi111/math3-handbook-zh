---
title: 映射的度
---

映射$z \mapsto z^2$把单位圆绕自身转两圈。它把角度形式拉回为原来的一半的两倍：$F^*d\theta = 2 \, d\theta$。所以$\int_{S^1} F^*d\theta = 2 \int_{S^1} d\theta$。正则值有两个原像，并且在两个原像处映射都保持转向方向。@fig:drc-degree展示了这两种计数。本节用积分定义映射的度，并证明它等于原像的有符号计数。

::: figure fig:drc-degree {fig=g4-drc-degree width=1.0}
度为$2$的圆映射。（a）映射$F \colon S^1 \to S^1$的提升$\theta \mapsto f(\theta)$的图像，其中$f(2\pi) = f(0) + 4\pi$。在正则值的水平$q$和$q + 2\pi$处的水平线与图像相交四次，其中三次向上（$+1$），一次向下（$-1$）。（b）同一个映射画在圆上，标出$q$的四个原像及其符号，它们加起来等于$2$。
:::

## 用积分求度

设$M$和$N$是维数为$n \ge 1$的紧致连通定向流形，没有边界，并设$F \colon M \to N$光滑。由@thm:drc-top-cohomology可知，积分把$H^n(M)$和$H^n(N)$同构到$\mathbb{R}$。于是$F^* \colon H^n(N) \to H^n(M)$是线性映射$\mathbb{R} \to \mathbb{R}$，也就是乘以一个数。

::: definition def:drc-degree (度) {lean="none: the definition uses the integral of a form over a manifold, which this library has not defined yet"}
上面光滑映射$F \colon M \to N$的**度**$\deg F$是满足下式的实数
$$ \int_M F^*\omega = \deg F \int_N \omega \quad \text{for each } n\text{-form } \omega \text{ on } N . $$ {#eq:drc-degree}
:::

该定义用了@thm:drc-top-cohomology的第1部分，其中包含我们未证明的一步。当$M = N = S^n$时，这一步由@thm:drc-spheres成立，所以反点映射、毛球定理和代数基本定理都不依赖它。由定义可得三个性质。第一，$\deg(G \circ F) = \deg G \cdot \deg F$。第二，微分同胚若保持定向，度为$1$；若反转定向，度为$-1$，依据是@thm:stk-integral-well-defined。第三，光滑同伦的映射度相同，依据是@thm:drc-homotopy-invariance。

## 有符号计数

::: proposition prop:drc-degree-count (用计数表示度) {lean="none: the statement uses the degree of a smooth map, which this library has not defined yet"}
设$q \in N$是$F$的正则值。那么$F^{-1}(q)$是有限集，且
$$ \deg F = \sum_{p \in F^{-1}(q)} \operatorname{sign} \det dF_p , $$ {#eq:drc-degree-count}
其中，若$dF_p$把正基映为正基，则符号为$+1$，否则为$-1$。特别地，$\deg F$是整数；若$F$不是满射，则$\deg F = 0$。
:::

::: proof
在每个$p \in F^{-1}(q)$处，映射$dF_p$是同构，所以由反函数定理，$F$在$p$附近是微分同胚。因此原像是离散的；又因为它是紧致空间$M$中的闭集，所以是有限集。令$F^{-1}(q) = \{p_1, \dots, p_m\}$。如@lem:pou-stack所述，存在连通开集$V \ni q$，满足$F^{-1}(V) = U_1 \sqcup \dots \sqcup U_m$，其中$F$把每个$U_i$微分同胚地映到$V$上。缩小$V$，使每个$F|_{U_i}$保持或反转定向，符号为$\epsilon_i$的$\det dF_{p_i}$。取一个$n$形式$\omega$，其支集在$V$中，且$\int_N \omega = 1$，即一个截断函数乘以某个坐标图上的正形式。那么$F^*\omega$的支集在$F^{-1}(V)$中，且由@thm:stk-integral-well-defined
$$ \int_M F^*\omega = \sum_{i=1}^m \int_{U_i} (F|_{U_i})^*\omega = \sum_{i=1}^m \epsilon_i \int_V \omega = \sum_{i=1}^m \epsilon_i . $$
如果$F$不是满射，则像外的一点是正则值，且没有原像。
:::

由萨德定理（@thm:pou-sard）可知存在正则值。因此每个光滑映射都有一个整数度，且和式@eq:drc-degree-count与正则值的选取无关。模$2$的计数就是第4章中模$2$的度（@def:pou-mod2-degree）：$\deg_2 F \equiv \deg F \pmod 2$。度保留了模$2$计数所丢失的符号。

对于从$S^1$到自身的映射$F$，若有提升$f \colon \mathbb{R} \to \mathbb{R}$，则$F^*d\theta = f'(\theta) \, d\theta$，且$\deg F = \frac{1}{2\pi}(f(2\pi) - f(0))$。这是N10中圆映射的度。在$S^2$上，用从北极出发的立体投影坐标图，把映射写成复变量的函数。映射$z \mapsto z^n$满足$\infty \mapsto \infty$，对每个值$w \ne 0$有$n$个原像。它的实导数是乘以$n z^{n-1}$，行列式为$|n z^{n-1}|^2 > 0$。所以它的度是$n$。映射$z \mapsto \bar{z}^n$的度是$-n$。

::: algorithm alg:drc-degree (用原像计数求$S^2$上映射的度)
输入：从$S^2$到自身的光滑映射$F$，写成立体投影坐标图中$z$的函数；一个正则值$w$，它在北极处没有原像。

1. 在$\mathbb{R}^2$中用牛顿法解$F(z) = w$，从半径从$0.03$到$40$的圆上的一组网格点出发。
2. 保留收敛的解；若两个解相差不超过$10^{-7}$，就把它们算作同一个。
3. 在每个解处用中心差分计算$\det dF$，并加上它的符号。

输出：符号之和，由@eq:drc-degree-count它等于$\deg F$，以及原像的列表。
:::

```go file=examples/G4/cohomology/cohomology.go region=degree
// Degree is the degree of a smooth map of S^2 to itself, given in the stereographic chart from the north pole as a
// map F of the complex plane. The value w must be regular, with no preimage at the pole. Newton's method runs from
// a polar grid of starting points; solutions closer than 1e-7 count once. Each solution adds the sign of det dF.
func Degree(F func(complex128) complex128, w complex128) (int, []complex128) {
    var roots []complex128
    for r := 0.03; r < 40; r *= 1.25 {
        for k := 0; k < 36; k++ {
            start := cmplx.Rect(r, 2*math.Pi*(float64(k)+0.5)/36)
            z, ok := newton(F, w, start)
            if ok && !near(roots, z) {
                roots = append(roots, z)
            }
        }
    }
    deg := 0
    for _, z := range roots {
        if JacobianDet(F, z) > 0 {
            deg++
        } else {
            deg--
        }
    }
    return deg, roots
}
```

$F$的两侧使用同一个坐标图，所以它自身的符号相互抵消，而$\det dF$在该坐标图中的符号就是它在@eq:drc-degree-count中的符号。测试检查$z^n$和$\bar{z}^n$，其中$n \le 6$，即一个三次多项式；还检查度为$3$的映射$z^2 + 1/z$，以及反点映射，即坐标图中的$z \mapsto -1/\bar{z}$。原则上牛顿法可能漏掉解，所以此法只是检验，不是证明。

## 反点映射与毛球定理

::: proposition prop:drc-antipodal (反点映射) {lean="none: the statement uses the degree of a smooth map, which this library has not defined yet"}
$S^n$的反点映射$a(x) = -x$的度是$(-1)^{n+1}$。
:::

::: proof
改变坐标$x^i$符号的反射$r_i$是$S^n$的微分同胚，且反转定向。取满足$q^i > 0$的正则值$q$及其唯一的原像$r_i(q)$。所以$\deg r_i = -1$。由于$a = r_1 \circ \dots \circ r_{n+1}$，由乘积法则可得$\deg a = (-1)^{n+1}$。
:::

::: proposition prop:drc-hairy-ball (毛球定理) {lean="none: Mathlib has no hairy ball theorem"}
球面$S^n$上有无零点的向量场，当且仅当$n$是奇数。
:::

::: proof
当$n = 2m - 1$是奇数时，$X(x) = (-x^2, x^1, -x^4, x^3, \dots, -x^{2m}, x^{2m-1})$与$S^n$相切，因为$x \cdot X(x) = 0$，且$|X(x)| = 1$。反之，设$X$是$S^n$上无零点的向量场，令$v(x) = X(x)/|X(x)|$为垂直于$x$的单位向量。那么
$$ H(x, t) = \cos(\pi t) \, x + \sin(\pi t) \, v(x) $$
满足$|H(x, t)| = 1$，因此它是$S^n$中从恒等映射到对径映射的光滑同伦。所以$\deg a = \deg \mathrm{id} = 1$，且由@prop:drc-antipodal得$(-1)^{n+1} = 1$。所以$n$是奇数。
:::

当$n = 2$时，这是**偶数维球面的毛球定理**的第一个情形：每个$S^2$上的向量场都有零点。@fig:drc-hairy-ball展示了一个只有一个零点的向量场，以及如果存在无零点向量场会给出的同伦。这个证明不用指数理论，这与 G3（@thm:ggb-hairy-ball）的证明不同。

::: figure fig:drc-hairy-ball {fig=g4-drc-hairy-ball width=1.0}
毛球定理。（a）平面上的常向量场在北极立体投影逆映射映到$S^2$上的像。它的流线是过北极的圆，它只在北极处为零，指数为$2$。（b）在$S^1$上，单位向量场$v(x)$没有零点，弧$t \mapsto \cos(\pi t) \, x + \sin(\pi t) \, v(x)$把每个点带到它的反点。在$S^2$上，这样的同伦会使度为$-1$的反点映射同伦于恒等映射。
:::

## 两个应用

::: proposition prop:drc-fundamental-algebra (代数基本定理)
每个满足$n \ge 1$的复多项式$p(z) = z^n + c_{n-1} z^{n-1} + \dots + c_0$都有一个根。
:::

::: proof
对$t \in \mathbb{R}$，令$p_t(z) = z^n + t(c_{n-1} z^{n-1} + \dots + c_0)$，其中$p_t(\infty) = \infty$。在$u = 1/z$这一坐标卡中，$\infty$两侧附近$p_t$为$u \mapsto u^n / (1 + t c_{n-1} u + \dots + t c_0 u^n)$，它在$(u, t)$中$u = 0$附近是光滑的。所以$(z, t) \mapsto p_t(z)$是$S^2$上映射的一个光滑同伦，从$z^n$到$p$，并且$\deg p = n \ge 1$。若$p$没有根，它的值域就缺少$0$，由@prop:drc-degree-count可知它的度为$0$。
:::

::: lean prop:drc-fundamental-algebra
:::

第二个应用是高斯映射。设$M \subset \mathbb{R}^{n+1}$是带有外法向量$N \colon M \to S^n$（@thm:stk-jordan-brouwer）的紧致连通超曲面。$N$把$S^n$的体积形式拉回，得到高斯-克罗内克曲率$K$乘以$M$的体积形式。所以@eq:drc-degree给出
$$ \int_M K \, dV = \deg N \cdot \operatorname{Vol}(S^n) . $$ {#eq:drc-gauss-map}
总曲率是球面体积的整数倍。对于$\mathbb{R}^3$中的曲面，@sec:drc-link-g3确定了这个整数。

::: check chk:drc-degree
1. 用提升求$z \mapsto z^2 \bar{z}^3$在$S^1$上的度。
2. 证明度为$2$的映射$S^n \to S^n$是满射，并给出一个度为$0$的满射。
3. 用@eq:drc-gauss-map求单位球面$S^2 \subset \mathbb{R}^3$的$\deg N$。
:::
