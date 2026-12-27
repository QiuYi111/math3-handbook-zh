---
title: 光滑的单位分解
---

G1用连续函数构造了单位分解，先对正规空间的有限覆盖（@thm:ury-partition），然后对仿紧空间（@thm:metz-partition）。在光滑流形上，我们希望这些函数是光滑的，这样它们乘以光滑对象后仍保持光滑。本节证明每个光滑流形对每个开覆盖都有光滑的单位分解。

## 定义

设$(U_\alpha)_{\alpha \in A}$是光滑流形$M$的一个开覆盖。索引集$A$可能是无限的，甚至是不可数的。若一个$M$的子集族满足：$M$中的每一点都有一个邻域，该邻域仅与该族中的有限多个成员相交（@def:metz-locally-finite），则称此族为局部有限的。

::: definition def:pou-partition (光滑的单位分解)
设$(U_\alpha)_{\alpha \in A}$是光滑流形$M$的一个开覆盖。从属于$(U_\alpha)$的**光滑单位分解**是一族光滑函数$(\psi_\alpha)_{\alpha \in A}$，其中$\psi_\alpha \colon M \to [0, 1]$满足：

1. 对每个 $\alpha$， $\operatorname{supp} \psi_\alpha \subseteq U_\alpha$；
2. 支撑族$(\operatorname{supp} \psi_\alpha)$是局部有限的；
3. 对每个 $p \in M$， $\sum_{\alpha \in A} \psi_\alpha(p) = 1$。
:::

::: lean def:pou-partition
:::

由条件2可知，每个点$p$都有一个邻域$W$，在此邻域上除有限多个$\psi_\alpha$外，其余均消失。因此，条件3中的和在$W$上是有限和，无需考虑收敛性。更一般地，对于$U_\alpha$上的任意光滑函数$f_\alpha$，其和$\sum_\alpha \psi_\alpha f_\alpha$（其中每一项在$U_\alpha$之外设为$0$）是在$W$上的有限个光滑函数之和。因此，它在$M$上是光滑的。这就是单位分解的粘合方式。

条件1要求支撑集（它是闭集）位于$U_\alpha$之内。仅要求$\psi_\alpha = 0$在$U_\alpha$之外是不够的。函数$\psi_\alpha f_\alpha$必须在$U_\alpha$边缘附近光滑，而在那里$f_\alpha$可能发散。

## 紧致穷竭

存在性的证明需要一种将$M$分割成可数多个紧致部分的方法。这正是@def:smf-smooth-manifold的豪斯多夫与第二可数条件发挥作用的地方。

::: lemma lem:pou-compact-exhaustion (紧致穷竭)
每个拓扑流形$M$都有紧致集$K_1, K_2, \dots$，使得对每个$j$，$K_j \subseteq \operatorname{int} K_{j+1}$，且$\bigcup_j K_j = M$。
:::

::: proof
每个点 $p$ 都有一个坐标卡 $(U, \varphi)$，以及一个以 $\varphi(p)$ 为中心、满足 $\bar{B} \subseteq \varphi(U)$ 的球 $B$。集合 $\varphi^{-1}(\bar{B})$ 是紧的，并且由于 $M$ 是 Hausdorff 的，它是闭的。所以具有紧闭包的这些开集构成拓扑的一组基。可数基中的每个开集都是这类集合的并。因此，由第二可数性，我们可以选出可数多个具有紧闭包的开集 $V_1, V_2, \dots$ 覆盖 $M$（可数基中每个落在某个这样的集合里的成员就取作某个 $V_i$）。

设 $K_1 = \bar{V}_1$。假定 $K_j$ 构造完成。它紧致，并被 $V_i$ 覆盖，因此 $K_j \subseteq V_1 \cup \dots \cup V_m$ 对某个 $m$ 成立，我们可以取 $m \ge j + 1$。设 $K_{j+1} = \bar{V}_1 \cup \dots \cup \bar{V}_m$。它紧致，其内部包含 $V_1 \cup \dots \cup V_m \supseteq K_j$，且包含 $V_{j+1}$。所以 $K_j$ 的并集包含每一个 $V_i$，且它是 $M$。
:::

::: lean lem:pou-compact-exhaustion
:::

在 $\mathbb{R}^n$ 上，闭球 $K_j = \bar{B}_j$ 构成紧穷竭。在紧流形上，我们可以对所有 $j$ 取 $K_j = M$。G1 的长直线（ @prop:metz-long-line ）没有紧穷竭，因为它其中的每个紧集都位于某个可数个初始线段内。

## 存在性

::: theorem thm:pou-partition-exists (光滑的单位分解的存在性)
设$M$为光滑流形，$(U_\alpha)_{\alpha \in A}$是$M$的开覆盖。则存在从属于$(U_\alpha)$的光滑单位分解$(\psi_\alpha)_{\alpha \in A}$。
:::

::: proof
取由@lem:pou-compact-exhaustion给出的紧致穷竭$(K_j)$，并设$K_0 = K_{-1} = \varnothing$。对于$j \ge 0$，令
$$ A_j = K_{j+1} \setminus \operatorname{int} K_j , \qquad W_j = \operatorname{int} K_{j+2} \setminus K_{j-1} . $$
环$A_j$是紧致的（作为$K_{j+1}$的闭子集），且位于开集$W_j$内。这些环覆盖了$M$：对于$p \in M$，取满足$p \in K_{j+1}$的最小$j$；则$p \notin K_j$，因此$p \in A_j$。

固定$j$。对每个$p \in A_j$，选取一个指标$\alpha(p)$，使得$p \in U_{\alpha(p)}$。由@lem:tgt-bump，存在一个光滑的$\beta_p \colon M \to [0, 1]$，它在$p$的一个开邻域$V_p$上取值为$1$，其支包含于$U_{\alpha(p)} \cap W_j$的一个紧子集。集合$V_p$覆盖紧集$A_j$，因此其中有限个就能覆盖它。对所有$j$取相应的函数，并把它们编号为$\beta_1, \beta_2, \dots$，其中函数$\beta_k$的指标为$\alpha(k)$。

$\beta_k$的支持是局部有限的。点$p$位于开集$\operatorname{int} K_{i+1}$中，对于某个$i$。第$j$阶段的函数其支持包含在$W_j \subseteq M \setminus K_{j-1}$中，当$j - 1 \ge i + 1$时，它避开$\operatorname{int} K_{i+1}$。因此，只有第$j \le i + 1$阶段与$p$的邻域相交，且每个阶段仅有有限个函数。

所以$\beta = \sum_k \beta_k$是在$M$上的光滑函数。它处处为正：每个$p$都位于某个环$A_j$中，因此位于某个$V_q$中，其中$\beta_q = 1$。令
$$ \psi_\alpha = \frac{1}{\beta} \sum_{k \, : \, \alpha(k) = \alpha} \beta_k , $$
当没有$k$满足$\alpha(k) = \alpha$时，这个和等于$0$。每个$\psi_\alpha$都是光滑的，取值在$[0, 1]$中，并且$\sum_\alpha \psi_\alpha = \beta/\beta = 1$。局部有限族中闭集的并是闭集，因此$\psi_\alpha$的支包含在满足$\alpha(k) = \alpha$的那些$\beta_k$的支的并中，而这个并包含在$U_\alpha$中。最后，$p$的一个只与有限多个$\beta_k$的支相交的邻域，也只与有限多个$\psi_\alpha$的支相交。
:::

::: lean thm:pou-partition-exists
:::

最后一步将按$k$索引的可数族重新组合为按覆盖索引的族。$\beta_k$的支撑是紧致的，但$\psi_\alpha$的支撑未必紧致。对于紧致流形的有限覆盖，该证明给出有限个函数。

该定理还表明，光滑流形是仿紧的：给定一个开覆盖，开集$\{ \psi_\alpha > 0 \}$构成一个局部有限的开加细。这正是第一章中关于具有可数基的流形是仿紧的陈述，而@thm:metz-partition随后给出连续的单位分解。上述证明未使用@thm:metz-partition，因为它需要光滑函数，并直接构造这些函数。

## 圆与球面上的单位分解

在$S^1$上，我们用角度$\theta$表示点，用$d(\theta, c) \in [0, \pi]$表示角度为$\theta$与$c$的两点之间的夹角。设$c_k = 2\pi (k - 1)/3$对$k = 1, 2, 3$成立，并设$U_k$为满足$d(\theta, c_k) < 1.4$的点构成的开弧。由于$1.4 > \pi/3$，这三个弧覆盖了整个圆，如@fig:pou-opening所示。图中单位分解的计算遵循上述证明，每个弧对应一个鼓包函数。

::: algorithm alg:pou-partition (圆上的单位分解)
输入：三个弧的中心$c_1, c_2, c_3$、满足$r > \pi/3$和$w < \pi$的半径$0 < r < R < w$，以及测试点的个数$m$。

1. 对于$k = 1, 2, 3$，令$\beta_k(\theta) = h\big( (R^2 - d(\theta, c_k)^2)/(R^2 - r^2) \big)$，其中$h$是@eq:pou-step中的阶跃函数。
2. 设 $\beta = \beta_1 + \beta_2 + \beta_3$ 和 $\psi_k = \beta_k/\beta$。
3. 在角度$\theta_i = 2\pi i/m$$i = 0, \dots, m - 1$处，计算误差$\max_i \lvert \psi_1 + \psi_2 + \psi_3 - 1 \rvert$，并验证当$d(\theta_i, c_k) \ge R$时$\psi_k(\theta_i) = 0$成立。

输出：三个函数$\psi_k$、总和的最大误差，以及支座校验的结果。
:::

函数$\beta_k$是光滑的：适当选择$\theta$后，$d(\theta, c_k)^2 = (\theta - c_k)^2$在满足$d < R$的角度附近光滑。并且在满足$d \ge R$的角度附近$\beta_k = 0$成立，包括与$c_k$相对的点，在该点$d$不光滑。此外，在$d(\theta, c_k) \le r$处有$\beta_k = 1$；这三个闭弧覆盖整个圆，因为$r > \pi/3$。因此$\beta \ge 1$，且第2步从不用$0$作除数。函数$\psi_k$的支集是闭弧$d(\theta, c_k) \le R$，当$R < 1.4$时它在$U_k$内。程序包`examples/G4/whitney`用$r = 1.1$、$R = 1.3$和$w = 1.4$运行该算法。

```go file=examples/G4/whitney/partition.go region=partition
// Flat is the function g(t) = exp(-1/t) for t > 0 and 0 for t <= 0, smooth with all derivatives 0 at 0.
func Flat(t float64) float64 {
    if t <= 0 {
        return 0
    }
    return math.Exp(-1 / t)
}

// Step is the smooth step h(t) = g(t)/(g(t) + g(1 - t)): 0 for t <= 0, 1 for t >= 1, increasing in between.
func Step(t float64) float64 {
    a, b := Flat(t), Flat(1-t)
    return a / (a + b)
}

// AngleDist returns the angle in [0, pi] between the points of the circle with the angles s and t.
func AngleDist(s, t float64) float64 {
    d := math.Mod(math.Abs(s-t), 2*math.Pi)
    if d > math.Pi {
        d = 2*math.Pi - d
    }
    return d
}

// Arcs is a cover of the circle by open arcs of half-width W about the angles C, with bumps that are 1 within the
// angle R1 of their centre and 0 beyond the angle R2, where R1 < R2 < W.
type Arcs struct {
    C         []float64
    R1, R2, W float64
}

// Bump returns the bump beta_k(t) = h((R2^2 - d^2)/(R2^2 - R1^2)) of the arc k, with d the angle to its centre.
func (a Arcs) Bump(k int, t float64) float64 {
    d := AngleDist(t, a.C[k])
    return Step((a.R2*a.R2 - d*d) / (a.R2*a.R2 - a.R1*a.R1))
}

// Partition returns the values psi_k(t) = beta_k(t) / sum_j beta_j(t) of the partition of unity at the angle t.
func (a Arcs) Partition(t float64) []float64 {
    psi := make([]float64, len(a.C))
    sum := 0.0
    for k := range a.C {
        psi[k] = a.Bump(k, t)
        sum += psi[k]
    }
    for k := range psi {
        psi[k] /= sum
    }
    return psi
}

// Check evaluates the partition at m equally spaced angles. It returns the largest error |sum_k psi_k - 1| and
// whether each psi_k vanishes at the test angles at least R2 away from its centre, so outside its arc.
func (a Arcs) Check(m int) (maxErr float64, supportsOK bool) {
    supportsOK = true
    for i := 0; i < m; i++ {
        t := 2 * math.Pi * float64(i) / float64(m)
        psi := a.Partition(t)
        sum := 0.0
        for k, p := range psi {
            sum += p
            if AngleDist(t, a.C[k]) >= a.R2 && p != 0 {
                supportsOK = false
            }
        }
        maxErr = math.Max(maxErr, math.Abs(sum-1))
    }
    return maxErr, supportsOK
}

// ThreeArcs is the cover of the chapter: centres 0, 2pi/3, 4pi/3, with R1 = 1.1, R2 = 1.3 and W = 1.4.
func ThreeArcs() Arcs {
    return Arcs{C: []float64{0, 2 * math.Pi / 3, 4 * math.Pi / 3}, R1: 1.1, R2: 1.3, W: 1.4}
}
```

在$S^1$上，求和的误差是浮点数的舍入误差，约为$10^{-16}$：恒等式$\sum \psi_k = 1$在第2步的代数中精确成立。

在$S^2$上，第1章的两个球极投影坐标图$\varphi_N$和$\varphi_S$的定义域分别为$U_N = S^2 \setminus \{ N \}$和$U_S = S^2 \setminus \{ S \}$。设
$$ \psi_S(x, y, z) = h(2z + 1) , \qquad \psi_N(x, y, z) = h(-2z) . $$ {#eq:pou-sphere-partition}
由@lem:pou-step，$\psi_S + \psi_N = h(2z + 1) + h\big( 1 - (2z + 1) \big) = 1$。函数$\psi_S$在满足$z \le -1/2$时为$0$，因此它的支集在$U_S$内。函数$\psi_N$在满足$z \ge 0$时为$0$，因此它的支集在$U_N$内。所以$(\psi_N, \psi_S)$是从属于$(U_N, U_S)$的光滑单位分解。@fig:pou-sphere-partition为这两个函数着色。

::: figure fig:pou-sphere-partition {fig=g4-pou-sphere-partition width=1.0}
$S^2$上的单位分解@eq:pou-sphere-partition。(a) 函数$\psi_S(x, y, z) = h(2z + 1)$：取值为$1$处为全色，取值为$0$处为浅色；它在南极$S$附近的帽状区域$z \le -1/2$上为零。(b) 函数$\psi_N = 1 - \psi_S$，它在北半球上为零。两个函数的支集各自避开了北极或南极，因此都在一个球极投影坐标图的定义域内。
:::

现在，$S^2$上的函数$f$是$\psi_N f$与$\psi_S f$之和。第一项位于坐标图$\varphi_N$中，该图能看到它的整个支集；第二项位于坐标图$\varphi_S$中。流形上的许多证明都从这种拆分开始：先在坐标图内证明支集落在其中的函数的情形，再相加。

::: check chk:pou-partitions
1. 在$\mathbb{R}$上给定覆盖$U_1 = (-\infty, 1)$和$U_2 = (-1, \infty)$，用第$h$步写出从属于该覆盖的光滑单位分解。
2. 给出开单位圆盘$\{ \lVert \mathbf{x} \rVert < 1 \}$在$\mathbb{R}^2$中的紧穷竭。
3. 为什么$S^1$上不存在从属于由一条弧$S^1 \setminus \{ (1, 0) \}$和集合$\{ (1, 0) \}$所成覆盖的光滑单位分解？
:::
