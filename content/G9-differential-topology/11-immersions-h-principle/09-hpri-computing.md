---
title: 计算
---

本章的证明都是构造性的。这一节构造一条带波纹的曲线，把球面的翻转写成一个公式，并用程序证明该公式没有折痕。

## 一条给定长度的曲线

::: algorithm alg:hpri-corrugate (波纹状结构)
**输入：** 映射$f$，方向$j$，满足$\overline{\gamma_q} = \partial_jf(q)$的回路$\gamma_q$，自然数$N$，点$q = (p, x)$。

**输出：**@eq:hpri-corrugation带$\chi = 1$时的值$f_N(q)$。

1. 设$u$为$N x_j$的小数部分。这是允许的，因为$\Gamma(q, u)$关于$u$的周期为$1$。
2. 用积分法则计算$I_1 = \int_0^u \gamma_q(s) \, ds$和$I_2 = \int_0^1 \gamma_q(s) \, ds$。
3. 返回 $f(q) + \frac{1}{N} (I_1 - u I_2)$。
:::

在第3步中使用了平均值$I_2$而非$\partial_jf(q)$。因此不需要对$f$求导，结果在$x_j$上是连续的，即使$I_2$存在误差。

```go file=examples/G9/immersions/corrugate.go region=corrugate
func Corrugate(f func(float64) complex128, gamma Loops, N int) func(float64) complex128 {
    n := float64(N)
    return func(x float64) complex128 {
        g := func(s float64) complex128 { return gamma(x, s) }
        u := n*x - math.Floor(n*x)
        wave := integral(g, u) - complex(u, 0)*integral(g, 1)
        return f(x) + wave/complex(n, 0)
    }
}
```

@ex:hpri-long-curve中的表来自这个程序。数$\alpha$用二分法求出，因为$J$在$[0, \pi]$上递减。另一个程序用$100$步沿@eq:hpri-wg的同伦走一遍。它从绕两圈的圆走到曲线$e^{2\pi i s} + 2 e^{4\pi i s}$，并累加相邻导数之间的小角度。每一步的转数都是$2$。

## 用公式实现的翻转

下面的公式取自 Bednorz 和 Bednorz [@bednorz2019]。带参数的圆柱、坐标$h$、封闭两端的映射，以及展开过程的第一分量，都出自他们。法向量在@lem:hpri-cylinder中的计算也是他们的。除了一处竖直平移，我们改了三处：用因子$1 + 2az$代替指数函数；参数$a$和$p$一起变化；展开中的高度更简单。

*圆柱。* 去掉两极的球面是圆柱。把$S^2$中的点写成$(\zeta, s)$，其中$\zeta \in \mathbb{C}$、$s \in \mathbb{R}$、$|\zeta|^2 + s^2 = 1$。对$\zeta \neq 0$，令$\varphi$为$\zeta$与$h = 2s/|\zeta|^2$的夹角。由于$h = 2s/(1 - s^2)$从$-\infty$增到$\infty$，$(h, \varphi)$是去掉两极的球面上的坐标。对实数$t$和$p \in [0, 1]$，令$u = e^{i\varphi}$、$\kappa = 1 - p$及
$$ G_{t,p}(h, \varphi) = (w, z), \qquad w = tu + i(hu + p \overline{u}), \qquad z = h \sin 2\varphi - \frac{t}{2} \cos 2\varphi - \kappa h . $$ {#eq:hpri-cylinder}
我们只使用满足$p = 1$、$|t| \leq 3/2$的数对，以及满足$t = 3/2$、$0 \leq p \leq 1$的数对。对固定的$\varphi$，像是直线。所以每个曲面由直线组成，每条直线对应一个$\varphi$。

::: lemma lem:hpri-cylinder (圆柱没有折痕) {lean="none: a computation for one family of maps; it was not formalized"}
对这些数对$(t, p)$，映射$G_{t,p}$是浸入。对$t = 3/2$，有$|w| \geq 1/2$。
:::

::: proof
$w$的导数为$w_h = iu$和$w_\varphi = itu - hu + p\overline{u}$。法向量$G_h \times G_\varphi$的竖直分量是$\overline{w_h} w_\varphi$的虚部，即$h - p \cos 2\varphi$。凡它不为$0$处，映射是浸入。令$h = p \cos 2\varphi$，则$w_\varphi = iu(t - p \sin 2\varphi)$。我们把法向量的水平分量写成复数：
$$ i(z_h w_\varphi - z_\varphi w_h) = -u \bigl( (\sin 2\varphi - \kappa)(t - p \sin 2\varphi) - 2p \cos^2 2\varphi - t \sin 2\varphi \bigr) = u \bigl( p(2 - \sin^2 2\varphi - \kappa \sin 2\varphi) + \kappa t \bigr) . $$
对$p = 1$有$\kappa = 0$，$u$的因子至少为$1$。对$t = 3/2$它至少为$p(1 - \kappa) + \kappa t = p^2 + \frac{3}{2}(1 - p) > 0$。所以法向量永远不是$\mathbf{0}$。

由$w \overline{u} = t + ih + ip\overline{u}^2$得$|w|^2 = (t + p \sin 2\varphi)^2 + (h + p \cos 2\varphi)^2$。对$t = 3/2$，第一项的平方至少为$1/4$。
:::

*封闭两端。* 当$h \to \pm\infty$时，圆柱延伸到无穷。用两个映射把它拉回来。取$a = p/4$，令
$$ C(w, z) = \Bigl( \frac{w}{(p + |w|^2)^{1/4}}, \ \frac{z}{p + |w|^2} \Bigr), \qquad E(w, z) = \Bigl( \frac{(1 + 2az) w}{a^2 + |w|^2}, \ \frac{z(a^2 - |w|^2) + a}{a^2 + |w|^2} \Bigr) . $$ {#eq:hpri-closing}
映射$C$使远处曲面变平，而$E$类似反演：它把无穷远带到点$(0, 0)$。我们令$F_{t,p} = E \circ C \circ G_{t,p}$。在坐标$(\zeta, s)$中，极点处的分母全部抵消。取
$$ \begin{aligned} A &= t|\zeta|^2 + 2is + ip \overline{\zeta}^2, & Z &= 2s \operatorname{Im} \zeta^2 - \tfrac{t}{2} |\zeta|^2 \operatorname{Re} \zeta^2 - 2 \kappa s |\zeta|^2 , \\ S &= p|\zeta|^4 + |A|^2, & D &= \tfrac{p^2}{16} |\zeta|^2 \sqrt{S} + |A|^2 \end{aligned} $$
我们得到
$$ F_{t,p}(\zeta, s) = \frac{1}{D} \Bigl( \Bigl( 1 + \frac{pZ}{2S} \Bigr) S^{1/4} A \zeta, \ \frac{Z}{S} \Bigl( \frac{p^2}{16} |\zeta|^2 \sqrt{S} - |A|^2 \Bigr) + \frac{p}{4} |\zeta|^2 \sqrt{S} \Bigr) . $$ {#eq:hpri-explicit}
验证如下：注意$A\zeta = |\zeta|^3 w$、$Z = |\zeta|^4 z$和$S = |\zeta|^4 (p + |w|^2)$对$(w, z) = G_{t,p}(h, \varphi)$成立。

*展开。* 当$p = 0$或$t = 3/2$时，曲面还不是圆球面。对$\lambda \in [0, 1]$和$\mu = 1 - \lambda$，取$t = 3/2$，并对$p = 0$取$Z$，令
$$ A_\lambda = t(\mu |\zeta|^2 + \lambda) + 2i\mu s, \qquad F^\lambda(\zeta, s) = \Bigl( \frac{A_\lambda \zeta}{|A_\lambda|^{3/2}}, \ -\frac{\mu Z}{|A_0|^2} + \frac{\lambda s}{\sqrt{t}} \Bigr) . $$ {#eq:hpri-unwind}
则$F^0 = F_{3/2, 0}$，$F^1(\zeta, s) = (\zeta, s)/\sqrt{t}$是半径为$\sqrt{2/3}$的球面。

::: proposition prop:hpri-explicit (一个显式翻转) {lean="none: a computation for one family of maps; it was not formalized"}
所有上述参数对对应的映射$F_{t,p}$、所有映射$(t, p)$以及所有映射$F^\lambda$都是光滑浸入$S^2 \to \mathbb{R}^3$，且它们关于参数是光滑依赖的。令$R(w, z) = (iw, z)$，则$F_{-t,1}(\zeta, s) = R \bigl( F_{t,1}(i\zeta, -s) \bigr)$。路径
$$ \iota/\sqrt{t} = F^1 \to F^0 = F_{3/2,0} \to F_{3/2,1} \to F_{-3/2,1} \to -\iota/\sqrt{t} $$
是差一个尺度变换的球面翻转。它的后半段是前半段的逆过程，其中$(\zeta, s)$换成$(i\zeta, -s)$，再对所得值施加$R$。
:::

::: proof
*计划。* 我们在不使用极点的区域证明$C$和$E$是单射浸入。在极点处计算微分。展开过程直接计算即可。

*映射$C$。* 它把$z$乘以$|w|$的一个正函数，并把$|w| = \varrho$变为$\varrho (p + \varrho^2)^{-1/4}$。这个函数的导数是$(p + \varrho^2)^{-5/4} (p + \varrho^2/2)$，在$p > 0$时为正，在$p = 0$且$\varrho > 0$时也为正。所以对$p > 0$，$C$是从$\mathbb{R}^3$到其像的微分同胚。对$p = 0$，它是在$w \neq 0$上的微分同胚；由@lem:hpri-cylinder知$G_{3/2,0}$的值落在这里。

*映射$E$。* 对$a = 0$，它是$(w, z) \mapsto (w/|w|^2, -z)$，是$w \neq 0$上的微分同胚。对$a > 0$，令$\sigma(v) = (2v, 1 - |v|^2)/(1 + |v|^2)$为到$S^2$的球极投影的逆映射。则
$$ E(w, z) = \Bigl( 0, \frac{1}{2a} \Bigr) + \frac{1 + 2az}{2a} \, \sigma \Bigl( \frac{w}{a} \Bigr) . $$
这些是以点$(0, 1/2a)$为中心的极坐标，距离为$(1 + 2az)/2a$，方向为$\sigma(w/a)$。所以$E$在$1 + 2az > 0$上是单射浸入。

*$C \circ G$的值落在这个集合里。* 对$(w, z) = G_{t,p}(h, \varphi)$，我们必须证明$\frac{p}{2} |z| < p + |w|^2$。令$y = |h + p \cos 2\varphi|$，则$|h| \leq y + p$和$|z| \leq (y + p)(1 + \kappa) + \frac{3}{4}$，其中$1 + \kappa = 2 - p$。由于$p(2 - p) \leq 1$，由此得到
$$ \frac{p}{2} |z| \leq \frac{y}{2} + \frac{p}{2} + \frac{3p}{8} \leq y^2 + \frac{1}{16} + \frac{7p}{8} . $$
对$p = 1$，右边小于$1 + y^2 \leq p + |w|^2$。对$t = 3/2$，右边小于$p + y^2 + \frac{1}{4} \leq p + |w|^2$。所以$F_{t,p}$在不含极点的区域是浸入。

*极点。* 在$\zeta = 0$处有$s = \pm 1$、$A = 2is$、$Z = 0$和$S = D = 4$。远离极点时$S = |\zeta|^4 (p + |w|^2)$为正，因为$p > 0$或$|w| \geq \frac{1}{2}$，于是$D > 0$也为正。因此$S$和$D$在整个球面上为正，而@eq:hpri-explicit是光滑的。在极点附近$\zeta$是一个坐标。在$\zeta = 0$处，第一分量的微分是乘以$S^{1/4} A / D = is/\sqrt{2} \neq 0$。所以$F_{t,p}$在极点处是浸入映射。

*展开的过程*。数$A_\lambda$永远不是$0$：在$s = 0$处它为$t$，对于$s \neq 0$，要么是$\mu s \neq 0$，要么是$\mu = 0$和$A_\lambda = t$。在两极处，第一分量的微分是乘以$A_\lambda/|A_\lambda|^{3/2} \neq 0$。对于其他点，将第一分量写成$w = \varrho e^{i(\varphi + \theta)}$，其中$\varrho$以及$A_\lambda$的角度$\theta$仅依赖于$s$。于是有$w_\varphi = iw$和$w_s = (\varrho'/\varrho + i\theta')w$。法向量的竖直分量是$\operatorname{Im}(\overline{w_s} w_\varphi) = \varrho \varrho'$。利用$x = |\zeta|^2 = 1 - s^2$可得
$$ \varrho^4 = \frac{x^2}{t^2 (\mu x + \lambda)^2 + 4\mu^2 (1 - x)} , $$
它对$x$的导数符号与$t^2 \lambda (\mu x + \lambda) + 4\mu^2 - 2\mu^2 x$相同。这在$0 < x \leq 1$时为正。所以$\varrho' \neq 0$，除了赤道$s = 0$之外，有$x' = 0$。

在赤道上$w_s = i\theta' w$，法向量的水平分量是$i(H_s w_\varphi - H_\varphi w_s) = -(H_s - \theta' H_\varphi) w$，其中$H$为高度。那里$\theta' = 2\mu/t$。在柱面坐标系$Z/|A_0|^2 = (h \sin 2\varphi - \frac{t}{2} \cos 2\varphi - h)/(t^2 + h^2)$中，且$dh/ds = 2$在$s = 0$处。所以
$$ H_\varphi = -\frac{\mu}{t} \sin 2\varphi, \qquad H_s = \frac{2\mu}{t^2} (1 - \sin 2\varphi) + \frac{\lambda}{\sqrt{t}}, \qquad H_s - \theta' H_\varphi = \frac{2\mu}{t^2} (1 - \lambda \sin 2\varphi) + \frac{\lambda}{\sqrt{t}} > 0 . $$

*对称性。* 将$(t, \zeta, s)$替换为$(-t, \zeta, s)$一处，将$(t, i\zeta, -s)$替换为另一处，使用$p = 1$。由于$(i\zeta)^2 = -\zeta^2$，得到$A(t; i\zeta, -s) = -A(-t; \zeta, s)$和$Z(t; i\zeta, -s) = Z(-t; \zeta, s)$，且$S$与$D$相等。因此高度相等，且$F_{t,1}(i\zeta, -s)$的第一个分量是$-i$倍于$F_{-t,1}(\zeta, s)$的第一个分量。这就是结论。

*路径。* 每一部分都是正则同伦，且在每个参数中通过@lem:pou-step的步骤平滑连接。最后一部分从$R(F_{3/2,1}(i\zeta, -s)) = F_{-3/2,1}(\zeta, s)$开始，结束于$R(F^1(i\zeta, -s)) = (i \cdot i\zeta, -s)/\sqrt{t} = -(\zeta, s)/\sqrt{t}$。
:::

@fig:hpri-eversion展示了六个阶段。在中间部分，对于$t = 0$，对称性表明$F_{0,1}(\zeta, s) = R(F_{0,1}(i\zeta, -s))$。空间的一次四分之一旋转会将表面映射到自身，并交换红色面与蓝色面。因此，在翻转的中间部分，两个面具有同等权利。

::: figure fig:hpri-eversion {fig=g9-hpri-eversion width=1.0}
@prop:hpri-explicit翻转的六个阶段（剖开图）。第一个球面的外面是红色，里面是蓝色。(a) 圆球面$F^1$。(b) 扭曲的球面$F^0$。(c) $F_{3/2,1}$。(d) $F_{3/4,1}$。(e) 中间阶段$F_{0,1}$。(f) $F_{-3/2,1}$：现在外面大部分是蓝色。
:::

这是$F_{t,p}$的程序。类型`T`可以是数字的一种类型。在证明中，它是一种具有区间的功能类型。该文件还有一个用于$F^\lambda$的第二个函数。

```go file=examples/G9/immersions/eversion.go region=bend
func Bend[T Real[T]](a, b, s, t, p T) [3]T {
    r := a.Sq().Add(b.Sq())
    c, d := a.Sq().Sub(b.Sq()), a.Mul(b).Scale(2) // zeta^2 = c + id
    x := t.Mul(r).Add(p.Mul(d))                   // A = x + iy
    y := s.Scale(2).Add(p.Mul(c))
    z := s.Mul(d).Scale(2).Sub(t.Mul(r).Mul(c).Scale(0.5)).
        Sub(t.Const(1).Sub(p).Mul(s).Mul(r).Scale(2))
    n := x.Sq().Add(y.Sq())
    S := p.Mul(r.Sq()).Add(n)
    root := S.Sqrt()
    e := p.Mul(r).Mul(root).Scale(0.25)
    g := e.Mul(p).Scale(0.25)
    h, i := z.Mul(S.Inv()), g.Add(n).Inv()
    k := i.Mul(root.Sqrt()).Mul(t.Const(1).Add(p.Mul(h).Scale(0.5)))
    return [3]T{
        k.Mul(x.Mul(a).Sub(y.Mul(b))),
        k.Mul(x.Mul(b).Add(y.Mul(a))),
        i.Mul(h.Mul(g.Sub(n)).Add(e)),
    }
}
```

## 折痕检测方法

程序能否在我们计算之前确认@prop:hpri-explicit？它可以查看$d(F_{t,p})_x$的最小奇异值，即单位切向量像的最小长度。@fig:hpri-test显示了每阶段球面上的最小值。但网格存在间隙，折痕可能藏于其中。我们需要一个关于法向量变化速度的上界。

::: figure fig:hpri-test {fig=g9-hpri-test width=1.0}
整个球面上微分的最小奇异值，在翻转过程的前半段。后半段由于对称性具有相同的数值。虚线表示将球面两半相互推挤的映射，它在折痕处达到$0$。
:::

球面是立方体六个面的像：一个坐标为$(v_1, v_2) \in [-1, 1]^2$的面映射到$(\pm 1, v_1, v_2)/\sqrt{1 + v_1^2 + v_2^2}$或到它的排列。在每个面上，定义$n = \partial_1 f \times \partial_2 f$，它是$(v_1, v_2, t)$的函数，其中$t$是该族的参数。该映射是浸入，且满足$n \neq \mathbf{0}$。

::: lemma lem:hpri-clear (无折痕的盒子) {lean="none: Mathlib has the mean value inequality that the proof uses"}
设$B \subset \mathbb{R}^3$为一个中心位于$c$、半边长为$\delta_1, \delta_2, \delta_3$的长方体。设$n \colon B \to \mathbb{R}^3$为$C^1$，设$d \in \mathbb{R}^3$为一个向量。假设
$$ d \cdot n(c) > \sum_{j=1}^3 \delta_j L_j, \qquad L_j \geq \max_B \, \lvert d \cdot \partial_j n \rvert . $$ {#eq:hpri-clear}
则$n$在$B$中无零点。
:::

::: proof
对于$b \in B$，令$g(\tau) = d \cdot n(c + \tau(b - c))$，对于$0 \leq \tau \leq 1$。则$|g'(\tau)| \leq \sum_j |b_j - c_j| L_j \leq \sum_j \delta_j L_j$。所以$d \cdot n(b) = g(1) \geq g(0) - \sum_j \delta_j L_j > 0$。
:::

$L_j$这些数值是单个盒子的利普希茨常数。它们需要函数$f$在整个盒子上的二阶导数，而我们不会手动计算这些二阶导数。如同在@alg:trnv-certificate中，每个数值被一个包含它的区间所替代，且每次运算都会将下界向下取整、上界向上取整。程序同时携带函数值及其导数值，并使用乘积法则和链式法则。因此，浮点数的误差被包含在这些区间内。若测试结果为“清晰”，则精确数值满足不等式@eq:hpri-clear。这假设程序和机器都遵循其规则。

::: algorithm alg:hpri-crease-test (检测折痕)
**输入：** 映射族$f$（$S^2 \to \mathbb{R}^3$），一个时间区间，一个深度。

**输出：** “无折痕”，或一个仍然开着的小盒子。

1. 将立方体的面切分成小块，再乘以时间间隔，得到小盒。
2. 对于中心为$c$的盒子，设$d$为$n(c)$的近似值。计算$d \cdot n(c)$和$d \cdot \partial_j n$在盒子上的区间，并用它们的端点检验@eq:hpri-clear。
3. 如果不等式成立，这个盒子就没问题。否则，沿乘积$\delta_j L_j$最大的那一边把它平分成两半，然后对每一半执行第2步。如果某个界$L_j$是无穷大，就平分最长的一边。
4. 如果盒子切割次数等于其深度且不透明，退回该盒子。如果所有盒子都透明，返回“无折痕”。
:::

```go file=examples/G9/immersions/crease.go region=clear
func (b Box) Clear(f Family) (bool, [3]float64) {
    mid, box := b.normal(f, false), b.normal(f, true)
    var d [3]float64
    for i := range d {
        d[i] = mid[0][i].Lo
    }
    low := dot(d, mid[0]).Lo
    var part [3]float64
    for j := range part {
        s := dot(d, box[j+1])
        part[j] = up(max(-s.Lo, s.Hi) * b.Rad[j])
        low = down(low - part[j])
    }
    return low > 0, part
}
```

通过旋转$(\zeta, s) \mapsto (-\zeta, s)$，将$w$变为$-w$，四个面就足够了。程序证明了翻转前半部分没有折痕。没有任何盒子是敞开的：

| 部分 | 家族 | 参数 | 盒子 |
| --- | --- | --- | ---: |
| 解缠 | $F^\lambda$ | $0 \leq \lambda \leq 1$ | $144142$ |
| 从 $F^0$ 到 $F_{3/2,1}$ | $F_{3/2,p}$ | $0 \leq p \leq 1$ | $1462997$ |
| 中间 | $F_{t,1}$ | $0 \leq t \leq 3/2$ | $5325423$ |

后半部分由@prop:hpri-explicit中的对称性决定。这个测试在繁忙的服务器上运行不到两小时。没有标志`-full`时，测试仅检查每个参数区间的一五十分之一。

“盒子仍然开着”这一答案毫无证明作用：深度可能太小。对于$(x, y, (1 - 2t)z)$族中的@ex:hpri-flat，在每一个深度处测试必须以这种方式结束。当达到深度$24$时，它每次返回一个包含赤道上一点的盒子，且具有$|t - \frac{1}{2}| < 0.0002$。这就是折痕所在之处。

::: pitfall pit:hpri-grid (一个小数不等于零，正数并不能作为证明。)
每阶段网格上的最小奇异值均为正，这并不排除网格点之间存在折痕。另一方面，@fig:hpri-test中的最小$0.11$值较小，并非折痕的迹象。只有像@lem:hpri-clear中那样的变化界限，才能将有限个值转化为证明。
:::

::: check chk:hpri-computing
1. 在@alg:hpri-corrugate中，如果步骤3使用了$\partial_jf(q)$，且$I_2$的数值与之相差$10^{-3}$，会出什么问题？
2. 在赤道上的点$(\zeta, 0)$处，计算$F_{0,1}$，使用$\zeta = 1$和$\zeta = i$。
3. 测验使用靠近$d$的向量$n(c)$。@lem:hpri-clear对另一个$d$来说是错误的吗？为何这个选项是合适的？
:::
