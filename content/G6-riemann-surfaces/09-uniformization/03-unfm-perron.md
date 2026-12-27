---
title: 佩龙方法
---

泊松修正可将亚调和函数提升，并使其在一个圆盘上成为调和函数。佩龙的想法是取一个整体族的上包络，使得在每一个圆盘上都能实现这一步骤。该包络不能再被提升，因而成为调和函数。

## 定理

::: definition def:unfm-perron-family (佩龙家族)
设$W$是黎曼面上的一个连通开子集。黎曼面上的**佩龙族**是指一个非空函数集$\mathcal{F}$，其中每个函数都在$W$上为亚调和函数，且满足

1. 如果 $u, v \in \mathcal{F}$，那么 $\max(u, v) \in \mathcal{F}$；
2. 如果$u \in \mathcal{F}$和$B \subset W$是一个闭合坐标盘，那么$u_B \in \mathcal{F}$。

它的*包络*是在$x$处取值$\sup_{u \in \mathcal{F}} u(x) \in (- \infty, \infty]$的函数$\sup \mathcal{F}$。
:::

::: lean def:unfm-perron-family
:::

::: theorem thm:unfm-perron (佩龙方法) {lean="none: the proof needs the Poisson modification and the principle of Harnack, which Mathlib does not have"}
设$\mathcal{F}$是定义在$W$上的佩隆族。则包络$\sup \mathcal{F}$在$W$上是调和的，或在$W$的每一点处是$\infty$。
:::

::: proof
设$s = \sup \mathcal{F}$，设$B \subset W$为一个闭坐标盘，且设$x_0 \in \operatorname{int} B$。选取$v_n \in \mathcal{F}$满足$v_n(x_0) \to s(x_0)$，并定义
$$ w_n = \big( \max(v_1, \dots, v_n) \big)_B . $$
由@prop:unfm-poisson-modification、$w_n \in \mathcal{F}$、$v_n \leq w_n \leq s$和$w_1 \leq w_2 \leq \cdots$知，且$w_n$在$\operatorname{int} B$上调和。由 Harnack 原理（@thm:harm-harnack-principle）知，$w = \lim w_n$在$\operatorname{int} B$上调和，或在那里为$\infty$。我们有$w \leq s$和$w(x_0) = s(x_0)$。

若$s(x_0) = \infty$，则$w = \infty$在$\operatorname{int} B$上成立，且$s$亦如此。现在设$s(x_0) < \infty$。则$w$是调和的。我们证明$w = s$在$\operatorname{int} B$上成立。设$x_1 \in \operatorname{int} B$，并选取$v_n' \in \mathcal{F}$满足$v_n'(x_1) \to s(x_1)$。取
$$ w_n' = \big( \max(v_1, \dots, v_n, v_1', \dots, v_n') \big)_B , \qquad w' = \lim w_n' . $$
与之前一样，$w_n \leq w_n' \leq s$，所以$w \leq w' \leq s$，且$w'(x_1) = s(x_1)$。在$x_0$处，三者相等且有限。因此$w'$调和，且$w' - w \geq 0$在$x_0$处的值为$0$，是调和的。由@prop:unfm-maximum知它在$\operatorname{int} B$上为$0$，所以$w(x_1) = w'(x_1) = s(x_1)$。

所以在$\operatorname{int} B$上，函数$s$处处调和或为$\infty$。集合$\operatorname{int} B$覆盖$W$。因此$\{ s = \infty \}$和$\{ s < \infty \}$是开集，且其中一个是空集，因为$W$连通。
:::

证明简短，是因为这个族包含许多成员。第二个序列是必需的：函数$w_n$只针对点$x_0$选取，而$w = s$必须在其他点上也成立。

这是*佩龙法*。要找一个具有给定性质的调和函数，可取满足该性质较弱形式的亚调和函数。验证这些函数构成一个佩龙族，将其在一点上加以有界，并研究其在边界上的包络。

## 曲面各部分的势函数

我们先用此方法解决一个边值问题。设$X$是一个非紧致的黎曼面，设$D$是某张坐标图的闭坐标盘$\{ |z| \leq r \}$，其像包含$\{ |z| \leq R \}$，且满足$R > r$。我们寻找一个调和函数，在$\partial D$上满足$1$，并在远处满足$0$。远处的边界必须是良态的，因此我们适当选择它。

::: lemma lem:unfm-domains (边界良好的域) {lean="none: the proof builds an exhaustion of the surface by domains bounded by coordinate discs, a covering construction that Mathlib does not have"}
设$X$为非紧黎曼面，$K \subset X$为紧集。存在连通开集$\Omega \supseteq K$，其闭包紧致，并有与$\Omega$不相交的闭坐标圆盘$B_1, \dots, B_k$，使得$\varnothing \neq \partial \Omega \subseteq \partial B_1 \cup \dots \cup \partial B_k$。
:::

::: proof
用有限多个闭坐标盘覆盖$K$，并用路径连接它们，得到一个连通紧集$K' \supseteq K$。有限多个闭坐标盘的内部覆盖$K'$。令$V$为其并集，是一个开集，其闭包是紧集。集合$\partial V$是紧集，且与$K'$无交，因此存在有限多个闭坐标盘$B_i \subset X \setminus K'$，其内部覆盖$\partial V$。令$\Omega$为开集$O = V \setminus (B_1 \cup \dots \cup B_k)$中包含$K'$的连通分支。

它的闭包是紧致的。由于$X$连通且不紧致，$\Omega \neq X$有一个边界点。设$x \in \partial \Omega$。$\Omega$中的任意一点都不在开集$\operatorname{int} B_i$内，因此对每个$i$都有$x \notin \operatorname{int} B_i$。所以$x \notin \partial V$，且$x \in V$。若$x \in O$，则$O$中包含$x$的连通分支是开集且与$\Omega$相交，因此它是$\Omega$，这与$x \notin \Omega$矛盾。所以$x \in B_i \setminus \operatorname{int} B_i$对某个$i$成立。
:::

::: lemma lem:unfm-potential (圆盘的势函数) {lean="none: the proof uses the method of Perron and the exhaustion by good domains, which Mathlib does not have"}
设$X$、$D$和$R$如上，设$\Omega$如@lem:unfm-domains所述，其中紧集包含$\{ |z| \leq R \}$。存在唯一的连续函数$\omega_\Omega$在$\bar{\Omega} \setminus \operatorname{int} D$上，它在$\Omega \setminus D$上调和，在$\partial D$上为$1$，在$\partial \Omega$上为$0$。在$\Omega \setminus D$上，它的值介于$0$和$1$之间。若$\Omega'$是另一个这样的集合且$\Omega \subseteq \Omega'$，则在$\Omega \setminus D$上$\omega_\Omega \leq \omega_{\Omega'}$。
:::

::: proof
集合$W = \Omega \setminus D$是连通的，因为$\{ |z| < R \}$内的一段路径可以移到环$r < |z| < R$中。设$\mathcal{F}$为$W$上各亚调和函数$v \leq 1$的集合，对每个$y \in \partial \Omega$都有$\limsup_{x \to y} v(x) \leq 0$。它包含$0$。由@prop:unfm-max-subharmonic和@prop:unfm-poisson-modification知它是佩龙族，因为$v_B = v$在紧集$B$外成立，且$v_B \leq 1_B = 1$。因此$\omega = \sup \mathcal{F}$在$W$上调和，且$0 \leq \omega \leq 1$。

*在$\partial D$.* 函数
$$ v(z) = \max \Big( 0, \; 1 - \frac{\log(|z|/r)}{\log(R/r)} \Big) \text{ for } |z| < R , \qquad v = 0 \text{ elsewhere} , $$ {#eq:unfm-inner-barrier}
在$W$上连续。由局部判据可知其为亚调和函数，因为在$|z| = R$处取值为$0$，且附近非负。因此$v \in \mathcal{F}$和$v \leq \omega \leq 1$成立，且当$x$趋近于$\partial D$时，$\omega(x) \to 1$成立。

*在$\partial \Omega$处。* 设$y \in \partial \Omega$在$\partial B_i$上，在坐标图$\zeta$中$B_i = \{ |\zeta| \leq \rho \}$。当$\rho' > \rho$接近$\rho$时，圆盘$\{ |\zeta| \leq \rho' \}$在坐标图内，且不与$D$相交。在$A = \Omega \cap \{ \rho < |\zeta| < \rho' \}$上，函数$b = \log(|\zeta|/\rho) / \log(\rho'/\rho)$调和且为正。$A$的边界点在$\partial \Omega$上，或在$\Omega$中且满足$|\zeta| = \rho'$，其中$b = 1$。所以对$v \in \mathcal{F}$，比较原理给出$A$上的$v \leq b$。于是$A$上的$0 \leq \omega \leq b$，且当$x \to y$时$\omega(x) \to 0$。

唯一性与$\omega_\Omega \leq \omega_{\Omega'}$由$W$上的比较原理得出。函数$\omega$不是常数，因此由@prop:unfm-maximum可知，它在$W$上不取值$0$和$1$。
:::

@fig:unfm-perron显示了平面中圆盘$\Omega$的族，其中$\omega_\Omega$是某个对数的倍数。

::: figure fig:unfm-perron {fig=g6-unfm-perron width=0.85}
在实轴上对$\Omega = \mathbb{D}$和$D = \{ |z| \leq \frac{1}{5} \}$使用佩龙方法。三条虚线是族中的成员，即@eq:unfm-inner-barrier中取$R = 0.35$、$0.5$和$0.7$时的函数。实线是包络$\omega_\Omega = - \log |z| / \log 5$。
:::

现在让$\Omega$增大。由@def:rsurf-riemann-surface知，$X$有可数基，所以它是紧集$K_1 \subset K_2 \subset \cdots$（@lem:pou-compact-exhaustion）的并。先对$K_1 \cup \{ |z| \leq R \}$应用@lem:unfm-domains，再依次对$K_{n + 1} \cup \bar{\Omega}_n$应用。得到集合$\Omega_1 \subset \Omega_2 \subset \cdots$，满足$\bar{\Omega}_n \subset \Omega_{n + 1}$和$\bigcup \Omega_n = X$。我们固定这样的一个*穷竭*。由@lem:unfm-potential知，函数$\omega_{\Omega_n}$递增，且至多为$1$。由坐标圆盘中的 Harnack 原理，它们的极限
$$ \omega = \lim_{n \to \infty} \omega_{\Omega_n} $$ {#eq:unfm-omega}
在$X \setminus D$上调和，且$0 < \omega \leq 1$。由于$\omega_{\Omega_1} \leq \omega \leq 1$，它在$X \setminus \operatorname{int} D$上连续，在$\partial D$上取值为$1$。单调递增的连续函数列，若极限函数连续，则在紧集上一致收敛（@prop:nsp-dini）。所以@eq:unfm-omega中的收敛在$X \setminus \operatorname{int} D$的紧子集上一致。

@thm:unfm-perron的证明和比较原理的证明都没有用到$X$的可数基。所以佩龙方法给出@exr:rsurf-rado所要求的调和函数。设$\mathcal{F}$为$X \setminus D$上各亚调和函数$v \leq r$的集合，对每个$y \in \partial D$都有$\limsup_{x \to y} v(x) \leq \operatorname{Re} z(y)$。它是佩龙族，且包含$-r$，所以其包络$u$调和，且$|u| \leq r$。取$C$满足$C \log(R/r) \geq R + r$。则$\max(-r, \operatorname{Re} z - C \log(|z|/r))$在$|z| < R$上，并延拓为$-r$，属于$\mathcal{F}$。由环$r < |z| < R$上的比较原理，每个$v \in \mathcal{F}$在那里至多为$\operatorname{Re} z + C \log(|z|/r)$。所以$u$在$\partial D$上有边值$\operatorname{Re} z$，且不是常数。

## 网格上的佩龙方法

这个方法也可以作为算法使用。在有界平面区域上取方格网格，外点取值为$0$。对极点在网格点$c$的格林函数，我们要找一个函数$g$，它在除$c$外的每个内点处的值等于四个相邻点的平均。在一个类似$- \log |z|$的极点附近，闭合曲线上的通量为$2 \pi$，所以在网格上四个差$g(c) - g(\text{neighbour})$之和应为$2 \pi$。即，$g(c)$等于其相邻点的平均加上$\frac{\pi}{2}$。

::: algorithm alg:unfm-discrete-perron (格林函数的离散佩龙方法) {lean="none: the proof that the grid iteration converges to the Green function needs a discrete maximum principle, which Mathlib does not have"}
输入：一个偶数$n$，一个判断正方形$[-1, 1]^2$中哪些点属于区域的测试，以及一个容差。区域包含$0$。网格点在区域内且不在正方形边上时，称为内点。输出：步长为$2/n$的网格上格林函数（极点在$0$）的近似值，以及扫描次数。

1. 每个点的初始值为$0$。
2. 按顺序访问内点。把每个值换成四个相邻值的平均，中心点再加$\frac{\pi}{2}$。
3. 重复步骤 2，直到没有值上升超过容差。
:::

```go file=examples/G6/uniformize/uniformize.go region=perron
// Green works on the grid of (n+1) x (n+1) points of the square [-1, 1]^2,
// with the pole at the centre; n must be even. A point is inner if inside
// says so and it is not on the edge of the square. Green returns the values
// and the number of sweeps. No value changes by more than tol in the last one.
func Green(n int, inside func(x, y float64) bool, tol float64) ([][]float64, int) {
    h := 2 / float64(n)
    v := make([][]float64, n+1)
    var inner [][2]int
    for i := range v {
        v[i] = make([]float64, n+1)
        for j := range v[i] {
            if 0 < i && i < n && 0 < j && j < n && inside(float64(i)*h-1, float64(j)*h-1) {
                inner = append(inner, [2]int{i, j})
            }
        }
    }
    for sweep := 1; ; sweep++ {
        move := 0.0
        for _, p := range inner {
            i, j := p[0], p[1]
            m := (v[i-1][j] + v[i+1][j] + v[i][j-1] + v[i][j+1]) / 4
            if i == n/2 && j == n/2 {
                m += math.Pi / 2
            }
            move = max(move, m-v[i][j])
            v[i][j] = m
        }
        if move <= tol {
            return v, sweep
        }
    }
}
```

称网格函数$v$为低函数，如果它在每个内部点上的值都不超过第2步的新值。函数$0$是低函数。一步操作提高低函数的一个值，得到的新函数仍是低函数，因为其他值不会下降。方程组$g$有解。因为若去掉含$\frac{\pi}{2}$的项，解的最大值和最小值都出现在边界点上，所以它等于$0$。具有这一性质的线性方程组总是可解的，而且系数为整数。解$g$的最小值也出现在边界点上，因为在内部点上它至少等于其邻点的平均值。所以$g \geq 0$。若$v \leq g$在一步之前成立，则一步之后$v \leq g$，因为$v$的平均值不超过$g$的平均值。所以各值上升，且一致有界，从而收敛到方程的解，这个解就是$g$。这是上述证明的离散版本。

极限$g$接近小步长情况下的格林函数，但我们尚未证明误差界。对于单位圆盘，我们与$- \log |z|$进行比较。在轴上的$|z| = \frac{1}{2}$处，值应为$\log 2 = 0.6931$。测试发现，对于$n = 20$、$40$和$80$，误差分别为$0.0256$、$0.0147$和$0.0081$。对于$n = 200$及容差$10^{-7}$，程序需要$28594$次扫描，误差为$0.0032$。在这些运行中，误差大致随网格步长减小而降低。圆周穿过网格点之间，因此在错误的位置施加了零边界值，距离最多一个步长。

::: check chk:unfm-perron
1. 设$\mathcal{F}$为$\mathbb{D}$上所有值都不超过$5$的亚调和函数组成的集合。$\sup \mathcal{F}$是什么？
2. 兰兰所考虑的所有在$W$上的亚调和函数的集合是否构成一个佩龙族？它的包络是什么？
3. 求 $\omega_\Omega$在 $\Omega = \{ |z| < \rho \}$ 和 $D = \{ |z| \leq r \}$ 中于 $\mathbb{C}$ 的值，及其当 $\rho \to \infty$ 趋近时的极限。
:::
