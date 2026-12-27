---
title: 计算这个映射
---

@sec:rmt-proof中的证明把黎曼映射看作某个极值问题的解，但没有说明如何求这个极值映射。柯比把这一证明变成了构造方法：不断重复@prop:rmt-onto中的开平方步骤，每次都取离基点最近的边界点。本节介绍他的迭代，证明它收敛，并在正方形上运行它。

## 迭代

设$U \ne \mathbb{C}$单连通，$a \in U$。从单射$F_0 \colon U \to \mathbb{D}$开始，满足$F_0(a) = 0$，例如@prop:rmt-nonempty给出的映射。对有界区域，平移和缩放就够了：$F_0(z) = (z - a)/\rho$，其中$\rho > \sup_{z \in U} |z - a|$。每一步都把区域$U_n = F_n(U) \subseteq \mathbb{D}$换成区域$U_{n+1}$，从$0$看，新区域更“圆”。

::: algorithm alg:rmt-koebe (柯比迭代)
1. 给定单射$F_0 \colon U \to \mathbb{D}$且$F_0(a) = 0$，以及步数$N$
2. 对于$n = 0, 1, \dots, N - 1$
3. | 设$U_n = F_n(U)$，$r_n$为$0$到$\mathbb{D} \setminus U_n$的距离，且$c_n \notin U_n$是具有$|c_n| = r_n$的点
4. | 设$s_n$是$\varphi_{c_n}$在$U_n$上的平方根，且$w_n = s_n(0)$
5. | 令$F_{n+1} = \varphi_{w_n} \circ s_n \circ F_n$
6. 返回 $F_N$、$r_N$ 和 $|F_N'(a)|$
:::

点$c_n$存在，因为$\mathbb{D} \setminus U_n$在$\mathbb{D}$中闭且非空（若$U_n = \mathbb{D}$，即可停止）。平方根$s_n$由@prop:rmt-square-root存在：映射$\varphi_{c_n}$在$U_n$上是单射且没有零点，因为它的唯一零点$c_n$不在$U_n$中。

::: lemma lem:rmt-koebe-step (一步) {lean="none: needs the square root branches of the iteration of Koebe, which are not in the module"}
步骤映射$T_n = \varphi_{w_n} \circ s_n$在$U_n$上是单射的，将$U_n$映射到$\mathbb{D}$，保持$0$不变，并
$$ |T_n'(0)| = \frac{1 + r_n}{2 \sqrt{r_n}} = 1 + \frac{(1 - \sqrt{r_n})^2}{2 \sqrt{r_n}}. $$ {#eq:rmt-koebe-step}
:::

::: proof
前三个结论的证明与@prop:rmt-onto的证明相同，只需把$f$换成$U_n$上的恒等映射，把$c$换成$c_n$。该证明还把恒等映射写成$Q \circ T_n$，其中$|Q'(0)| = \frac{2 \sqrt{|c|}}{1 + |c|}$（@eq:rmt-koebe-derivative）。因此$|T_n'(0)| = 1/|Q'(0)|$，这正是第一个表达式。第二个是恒等式$1 + r = 2 \sqrt{r} + (1 - \sqrt{r})^2$。
:::

所以每一步都把$a$处的导数乘以一个大于$1$的因子；只有当$r_n$接近$1$时，这个因子才接近$1$。施瓦茨引理在每一步都给出所需导数的上下界。

::: proposition prop:rmt-koebe-bracket (导数的上下界) {lean="none: rests on lem:rmt-koebe-step"}
设$f$是$U$的黎曼映射，以$a$为基点。则对任意$n$
$$ |F_n'(a)| \le f'(a) \le \frac{|F_n'(a)|}{r_n}. $$ {#eq:rmt-koebe-bracket}
:::

::: proof
映射$F_n \circ f^{-1}$把$\mathbb{D}$映入$\mathbb{D}$，并把$0$映到$0$。由施瓦茨引理（@thm:conf-schwarz-lemma），它在$0$处的导数$F_n'(a)/f'(a)$的模至多为$1$。这就是左边的不等式。圆盘$D(0, r_n)$位于$U_n$内，所以$z \mapsto f(F_n^{-1}(r_n z))$把$\mathbb{D}$映入$\mathbb{D}$，并把$0$映到$0$。它在$0$处的导数是$r_n f'(a) / F_n'(a)$，由施瓦茨引理得到右边的不等式。
:::

::: theorem thm:rmt-koebe-converges (柯比迭代的收敛性) {lean="none: rests on prop:rmt-koebe-bracket"}
在@alg:rmt-koebe中，$r_n \to 1$。设$\theta_n$是$F_n'(a)$的一个辐角。则在$U$上，$e^{-i\theta_n} F_n \to f$局部一致成立，其中$f$是以$a$为基点的黎曼映射。
:::

::: proof
由@lem:rmt-koebe-step和链式法则，
$$ |F_n'(a)| = |F_0'(a)| \prod_{k=0}^{n-1} \left( 1 + \frac{(1 - \sqrt{r_k})^2}{2 \sqrt{r_k}} \right). $$
部分积递增，且由@eq:rmt-koebe-bracket，至多为$f'(a) / |F_0'(a)|$。所以乘积收敛，其因子趋于$1$。由于$2 \sqrt{r_k} \le 2$，得到$(1 - \sqrt{r_k})^2 \to 0$，因此$r_k \to 1$。

于是@eq:rmt-koebe-bracket两边趋于同一个极限，所以$|F_n'(a)| \to f'(a)$。令$G_n = e^{-i\theta_n} F_n$。这些映射属于@eq:rmt-family的族$\mathcal{S}_a$，且$G_n'(a) = |F_n'(a)| \to f'(a)$。由@prop:rmt-extremal，$\mathcal{S}_a$中某个映射达到$|g'(a)|$的最大值$M$。由@prop:rmt-onto，它是满射；再由@thm:rmt-uniqueness，经旋转后它等于$f$。因此$M = f'(a)$。

假设$G_n$不局部一致收敛于$f$。则存在紧集$K \subseteq U$、数$\varepsilon > 0$和一个子列，使得$\sup_K |G_n - f| \ge \varepsilon$。由蒙特尔定理，这个子列有一个进一步子列局部一致收敛到某个$g$。于是$g'(a) = M > 0$，所以$g$不是常数，且由@thm:rmt-injective-limit得$g \in \mathcal{S}_a$。因此$g$是极值映射，由@prop:rmt-onto它是满射，又由@thm:rmt-uniqueness得$g = f$，因为$g'(a) > 0$。这与子列的选取矛盾。
:::

证明显示了收敛性，但未给出收敛速率。和 $\sum_k (1 - \sqrt{r_k})^2$ 是有限的，这使得 $1 - r_n$ 可以像 $1/n$ 那样递减。下面的实验表明，它确实大约以这个速度递减，因此迭代过程较慢。

## 一个离散版本

程序无法保存区域$U_n$，但可以保存它的边界。设$U$是若尔当曲线$\gamma$的内部，于是由@thm:rmt-caratheodory，$U_n$是曲线$F_n \circ \gamma$的内部。程序保存样本点$\gamma(t_j)$及其在$F_n$下的像，并取离$0$最近的像点为$c_n$。

开平方需要小心。映射$\varphi_{c_n}$把边界映成一条经过$0$的闭曲线，因为$\varphi_{c_n}(c_n) = 0$。沿这条曲线从$c_n$绕到$c_n$，可以连续地选择辐角，取其一半作为平方根的辐角。这样就在边界上确定了$s_n$，至多差一个符号。程序选取使像曲线绕点$w_n = \sqrt{-c_n}$的符号，因为$s_n(0)$必须在像的内部。然后施加$\varphi_{w_n}$，并把导数乘以$(1 + r_n)/(2 w_n)$，这个数的模为@eq:rmt-koebe-step。

```go file=examples/N5/riemannmap/riemannmap.go region=koebe
// Step does one step of the iteration.
func (k *Koebe) Step() {
    n := len(k.ts)
    jc, r := 0, math.Inf(1)
    for j := 0; j < n; j++ {
        if a := cmplx.Abs(k.current(j)); a < r {
            jc, r = j, a
        }
    }
    c := k.current(jc)
    // Square root along the boundary arc from c back to c, with a
    // continuous argument; the point c itself goes to 0.
    s := make([]complex128, n)
    theta := 0.0
    var prev complex128
    for i := 1; i < n; i++ {
        j := (jc + i) % n
        z := moebius(c, k.current(j))
        if i == 1 {
            theta = cmplx.Phase(z)
        } else {
            theta += cmplx.Phase(z / prev)
        }
        prev = z
        s[j] = cmplx.Rect(math.Sqrt(cmplx.Abs(z)), theta/2)
    }
    // Of the two branches keep the one whose image contains sqrt(-c).
    w := cmplx.Sqrt(-c)
    if math.Abs(winding(s, w)) < 0.5 {
        for j := range s {
            s[j] = -s[j]
        }
    }
    for j := 0; j < n; j++ {
        k.hist[j] = append(k.hist[j], moebius(w, s[j]))
    }
    k.cs = append(k.cs, c)
    k.ws = append(k.ws, w)
    k.deriv *= complex(1+r, 0) / (2 * w)
    k.refine()
}
```

每一步都把边界点拉向单位圆，但快慢不同：靠近$c_n$的点会散开。方法`refine`在相邻两个像相距太远时插入新参数$t$，并重复此前所有步骤来计算它们的像。@eq:rmt-koebe-bracket的界来自`Bounds`，其中$r_n$是样本像模长的最小值。

@fig:rmt-koebe-iteration展示正方形$Q = \{ |\operatorname{Re} z| < \frac12, |\operatorname{Im} z| < \frac12 \}$上$F_0(z) = z$的迭代。经过$40$步后，边界的像接近单位圆，但离$0$最近的点距离仍为$0.88$。

::: figure fig:rmt-koebe-iteration {fig=n5-rmt-koebe-iteration width=1}
正方形$Q$上的柯比迭代，$F_0(z) = z$。左图是正方形及其边界在$1$步和$2$步后的像；右图是$5$步、$20$步和$40$步后的像。当$n = 0, 1, 2, 5, 20, 40$时，曲线到$0$的距离$r_n$依次为$0.5$、$0.510$、$0.533$、$0.645$、$0.802$和$0.878$。
:::

## 正方形

正方形$Q$上以$0$为基点的黎曼映射有已知的闭式表达。由施瓦茨–克里斯托费尔公式的圆盘形式（@exr:conf-lemniscate），它的反函数是
$$ G(z) = A \int_0^z \frac{dt}{\sqrt{1 + t^4}}, \qquad A = \frac{1}{\sqrt{2} K}, \qquad K = \int_0^1 \frac{dt}{\sqrt{1 - t^4}} = \frac{\Gamma(\frac14)^2}{4 \sqrt{2 \pi}}. $$ {#eq:rmt-square}
在弧$t = e^{i\theta}$上，$|\theta| < \frac{\pi}{4}$，有$1 + t^4 = 2 \cos(2\theta) \, e^{2i\theta}$，所以$dG = \frac{A i \, d\theta}{\sqrt{2 \cos 2\theta}}$。因此$G$把这条弧映成一条竖直线段，再由对称性$G(iz) = i G(z)$，映成正方形的边界。@fig:rmt-square展示了$G$如何移动极坐标网格。黎曼映射在$0$处的导数为$f'(0) = 1/G'(0) = \sqrt{2} K = 1.854075$。

::: figure fig:rmt-square {fig=n5-rmt-square width=1}
正方形$Q$上的黎曼映射，由@eq:rmt-square计算得到。左图是圆$|z| = 0.25, 0.5, 0.75, 0.9$和圆盘内的十六条半径；右图是它们在$G$下的像。指向$e^{i\pi/4} i^k$的半径映到对角线上，并终止于顶点。
:::

表格比较了离散迭代与该值。它从$400$个样本开始，不断加密，直到相邻的像之间距离至多为$0.02$。

| 步骤 | 样本数 | $r_n$ | 下界 | 上界 |
| --- | --- | --- | --- | --- |
| $50$ | $686$ | $0.892$ | $1.6995$ | $1.9052$ |
| $100$ | $766$ | $0.943$ | $1.7695$ | $1.8775$ |
| $200$ | $786$ | $0.969$ | $1.8094$ | $1.8666$ |
| $400$ | $788$ | $0.984$ | $1.8312$ | $1.8602$ |

当步数加倍时，值$1 - r_n$减半，符合速率$1/n$。这些界只在采样误差范围内得到验证。程序在样本处测量$r_n$，这会略微高估真实距离。经过$800$步后，这一误差显现出来：上界$1.8536$低于真实值$1.8541$。对于半径为$\frac12$的圆盘，以及关于$0.2$半径为$\frac12$的圆盘，`riemannmap_test.go`中的测试都发现了相同的行为。

存在更快速的方法。对于多边形，数值施瓦茨-克里斯托费尔方法先求出预顶点，再高精度地计算@eq:rmt-square或其类似量。一种几何方法利用圆的填充。瑟斯顿提出用两个相切圆图案之间的映射来近似黎曼映射。罗丁和沙利文证明，当圆变小时，这些映射收敛到黎曼映射[@rodinsullivan1987]。

::: check chk:rmt-computing
在@alg:rmt-koebe中，一步满足$r_n = 0.64$。在这一步中，$|F_n'(a)|$以什么因子增长？
:::

