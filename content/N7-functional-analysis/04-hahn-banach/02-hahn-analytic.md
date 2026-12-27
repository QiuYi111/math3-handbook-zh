---
title: 解析形式
---

延拓的范数由不等式 $F(x) \le \lVert f \rVert \lVert x \rVert$ 控制。右边关于 $x$ 不是线性的，但保留了线性函数的两个性质：次可加性，以及对正数的齐次性。哈恩和巴拿赫发现，这两个性质正是证明所需要的全部条件。N3 的注记预告了哈恩–巴拿赫定理，本节证明其中的第一个。

## 次线性泛函

::: definition def:hahn-sublinear (次线性泛函)
设 $X$ 为实向量空间。$X$ 上的**次线性泛函**是映射 $p \colon X \to \mathbb{R}$，满足
$$ p(x + y) \le p(x) + p(y) \quad \text{and} \quad p(t x) = t \, p(x) $$
对所有 $x, y \in X$ 和所有实数 $t \ge 0$。
:::

::: lean def:hahn-sublinear
:::

$X$ 上的半范数是映射 $p \colon X \to [0, \infty)$，满足 $p(x + y) \le p(x) + p(y)$ 和 $p(t x) = |t| \, p(x)$。它像范数，但允许 $p(x) = 0$（$x \ne 0$）。每个半范数都是次线性的，因此每个范数都是次线性的。每个线性泛函都是次线性的。在 $\mathbb{R}^n$ 上，映射 $p(x) = \max(x_1, \dots, x_n)$ 是次线性的，并且取负值。在 $\ell^\infty$ 上，映射 $p(x) = \limsup_k x_k$ 是次线性的，因为和的上极限不超过上极限的和。两个次线性泛函之和仍是次线性的，它们的最大值也是次线性的。

每个次线性 $p$ 都满足 $p(0) = 0$（由 $t = 0$ 得到）。由 $0 = p(x - x) \le p(x) + p(-x)$ 得 $-p(-x) \le p(x)$。满足 $F \le p$ 的线性 $F$ 也满足 $F(x) = -F(-x) \ge -p(-x)$。所以
$$ -p(-x) \le F(x) \le p(x) \quad \text{for all } x . $$
对于范数，这说明 $|F(x)| \le \lVert x \rVert$。次线性 $p$ 在 $\mathbb{R}^2$ 上的图像是以原点为顶点的凸锥。满足 $F \le p$ 的线性 $F$ 的图像是过原点的平面，这个平面位于凸锥下方，如图 @fig:hahn-sublinear 所示。

::: figure fig:hahn-sublinear {fig=n7-hahn-sublinear width=0.6}
次线性泛函 $p(x, y) = \lVert (x, y) \rVert_2$ 的图像是一个锥，线性泛函 $F(x, y) = 0.5 x + 0.3 y$ 的图像是一个平面。该平面位于锥的下方，因为 $F(x, y) \le \sqrt{0.34} \, \lVert (x, y) \rVert_2$ 成立，两个图像只在原点相交。
:::

## 延拓的一步

证明每次给 $f$ 增加一个维度来延拓。下一个命题找出一步所能取到的全部值。

::: proposition prop:hahn-one-step (一步)
设 $p$ 是实向量空间 $X$ 上的次线性泛函，$M$ 是它的子空间，$f$ 是 $M$ 上的线性泛函，且在 $M$ 上有 $f \le p$。设 $x_0 \in X$ 且 $x_0 \notin M$，令
$$ a = \sup_{y \in M} \big( f(y) - p(y - x_0) \big) , \qquad b = \inf_{z \in M} \big( p(z + x_0) - f(z) \big) . $$
则 $a$ 和 $b$ 是满足 $a \le b$ 的实数。对实数 $c$，$M + \mathbb{R} x_0$ 上的泛函 $F(m + t x_0) = f(m) + t c$ 满足 $F \le p$，当且仅当 $a \le c \le b$。
:::

::: proof
设 $y, z \in M$。则
$$ f(y) + f(z) = f(y + z) \le p(y + z) = p\big( (y - x_0) + (z + x_0) \big) \le p(y - x_0) + p(z + x_0) . $$
所以 $f(y) - p(y - x_0) \le p(z + x_0) - f(z)$。左边与 $z$ 无关，右边与 $y$ 无关。对 $y$ 取上确界，对 $z$ 取下确界。每一边都被另一边的某个实数值界住，所以 $a$ 和 $b$ 都是实数，且 $a \le b$。

$M + \mathbb{R} x_0$ 中的每个向量都可唯一写成 $m + t x_0$（其中 $m \in M$），因为 $x_0 \notin M$。所以 $F$ 定义明确且是线性的。条件 $F \le p$ 是说，对所有 $m \in M$ 和所有实数 $t$ 都有 $f(m) + t c \le p(m + t x_0)$。当 $t = 0$ 时，这就是 $M$ 上的 $f \le p$，显然成立。当 $t > 0$ 时，除以 $t$ 并令 $z = m/t$。条件变为对一切 $z \in M$ 有 $f(z) + c \le p(z + x_0)$，即 $c \le b$。当 $t < 0$ 时，除以 $s = -t > 0$ 并令 $y = m/s$。条件变为对一切 $y \in M$ 有 $f(y) - c \le p(y - x_0)$，即 $c \ge a$。所以 $F \le p$ 当且仅当 $a \le c \le b$。
:::

::: lean prop:hahn-one-step
:::

对开头的例子，取 $X = \mathbb{R}^2$、$M$ 为第一坐标轴、$f(t, 0) = t$、$x_0 = (0, 1)$，以及范数 $p$。取 $z = y = (t, 0)$ 时，两个界是
$$ b = \inf_t \big( p(t, 1) - t \big) , \qquad a = \sup_t \big( t - p(t, -1) \big) . $$
对 $\lVert \cdot \rVert_1$，得到 $p(t, 1) - t = |t| + 1 - t \ge 1$，当 $t \ge 0$ 时取等号，所以 $b = 1$；同理 $a = -1$。对 $\lVert \cdot \rVert_2$，得到 $\sqrt{t^2 + 1} - t > 0$，当 $t \to \infty$ 时极限为 $0$，所以 $b = 0$。同理 $a = 0$。@fig:hahn-one-step 画出了两条曲线。

::: figure fig:hahn-one-step {fig=n7-hahn-one-step width=0.95}
上曲线是 $p(t, 1) - t$，下曲线是 $t - p(t, -1)$；前者对应 $\lVert \cdot \rVert_1$，后者对应 $\lVert \cdot \rVert_2$。$c$ 的可取值对所有 $t$ 都位于下曲线之上、上曲线之下。对 $\lVert \cdot \rVert_1$，它们构成带 $[-1, 1]$。对 $\lVert \cdot \rVert_2$，两条曲线从两侧趋于 $0$，只剩下 $c = 0$。
:::

## 计算一步

在$\mathbb{R}^n$中，形如$p(x) = \max_j \langle u_j, x \rangle$的次线性泛函，若所含向量$u_1, \dots, u_r$有限，就称为多面体泛函。范数$\lVert \cdot \rVert_1$和$\lVert \cdot \rVert_\infty$都是多面体的。例如，$\lVert x \rVert_1$在$\mathbb{R}^2$上就是$\pm x_1 \pm x_2$的最大值。对于多面体泛函$p$和直线$M = \mathbb{R} m$，@prop:hahn-one-step的区间有有限表达式。

设 $f(t m) = t \varphi$。设 $a_j = \langle u_j, m \rangle - \varphi$ 和 $b_j = \langle u_j, x_0 \rangle$。则
$$ p(t m + x_0) - t \varphi = \max_j (a_j t + b_j) , \qquad t \varphi - p(t m - x_0) = - \max_j (a_j t - b_j) . $$
所以区间两端都是函数的最小值，$g(t) = \max_j (a_j t + \beta_j)$在$\beta_j = b_j$处取值为$b$，在$\beta_j = -b_j$处取值为$-a$。条件$f \le p$对$M$成立，意味着$t \varphi \le \max_j \langle u_j, m \rangle t$对所有实数$t$都成立。因此存在某个$a_j \ge 0$和某个$a_k \le 0$。

函数$g$是凸且分段线性的，其最大斜率为$\ge 0$，最小斜率为$\le 0$。因此它有下界，并在某点$t_*$处取得最小值。在$t_*$处，取到值$g(t_*)$的各段中包含一条斜率为$\ge 0$的段和一条斜率为$\le 0$的段，否则若对$t$作微小移动，则会降低$g$。若其中一段斜率为$0$，则$g(t_*) = \beta_j$成立。否则，一条上升段$j$与一条下降段$k$在$t_*$处相交，且$g(t_*)$为它们的公共值。
$$ v_{jk} = \frac{a_j \beta_k - a_k \beta_j}{a_j - a_k} . $$
反之，对每个$g \ge \beta_j$满足$j$且$a_j = 0$，以及对每一对满足$g \ge v_{jk}$且$a_j > 0 > a_k$，因为两部分的最大值在它们相交处最小。所以$\min g$是这些数中的最大值。

::: algorithm alg:hahn-one-step (多面体次线性泛函的一步)
1. 给定$\mathbb{R}^n$中的向量$u_1, \dots, u_r$、向量$m \ne 0$、满足$\min_j \langle u_j, m \rangle \le \varphi \le \max_j \langle u_j, m \rangle$的数$\varphi$，以及$x_0 \notin \mathbb{R} m$
2. 令$a_j = \langle u_j, m \rangle - \varphi$和$b_j = \langle u_j, x_0 \rangle$对每个$j$成立
3. 对于数字$\beta_j$，设$\mu(\beta)$为$\beta_j$中与$a_j = 0$搭配的最大值，以及$v_{jk}$中与$a_j > 0 > a_k$搭配的最大值。
4. 返回区间 $[-\mu(-b), \mu(b)]$
:::

```go file=examples/N7/hahnbanach/hahnbanach.go region=infmax
best := math.Inf(-1)
for j := range a {
    if a[j] == 0 {
        best = math.Max(best, b[j])
    }
    for k := range a {
        if a[j] > 0 && a[k] < 0 {
            // the value where the rising piece j meets the falling piece k
            best = math.Max(best, (a[j]*b[k]-a[k]*b[j])/(a[j]-a[k]))
        }
    }
}
return best
```

```go file=examples/N7/hahnbanach/hahnbanach.go region=onestep
a := make([]float64, len(u))
b := make([]float64, len(u))
nb := make([]float64, len(u))
for j, uj := range u {
    var um, ux float64
    for i := range uj {
        um += uj[i] * m[i]
        ux += uj[i] * x0[i]
    }
    a[j], b[j], nb[j] = um-phi, ux, -ux
}
hi = infMax(a, b)   // inf over t of p(t m + x0) - t phi
lo = -infMax(a, nb) // sup over t of t phi - p(t m - x0)
return lo, hi
```

对于开头$\lVert \cdot \rVert_1$的例子，四个向量$(\pm 1, \pm 1)$、$m = (1, 0)$、$\varphi = 1$和$x_0 = (0, 1)$给出区间$[-1, 1]$。对于$\lVert \cdot \rVert_\infty$，四个向量$(\pm 1, 0)$和$(0, \pm 1)$给出$[0, 0]$。两者都与@ex:hahn-plane一致。该程序对每一对片段只用一次，因此大约需要$r^2$步。

## 定理

一步延拓永远不会失败，因为它的区间永远不会为空。一般地，要到达整个$X$，需要无限多步，而佐恩引理（@thm:fld-zorn）把这些步骤组合起来。

::: theorem thm:hahn-dominated (Hahn-Banach 定理)
设$p$是实向量空间$X$上的次线性泛函，$M$是$X$的子空间，$f$是$M$上的线性泛函，且在$M$上满足$f \le p$。则存在$X$上的线性泛函$F$，使得在$M$上$F = f$，且在$X$上$F \le p$。
:::

::: proof
设$\mathcal{P}$是由所有对$(N, g)$组成的集合，其中$N$是满足$M \subseteq N$的子空间，$g$是$N$上的线性泛函，在$M$上满足$g = f$，在$N$上满足$g \le p$。当$N \subseteq N'$且$g' = g$在$N$上成立时，记作$(N, g) \preceq (N', g')$。这是$\mathcal{P}$上的偏序，并且$(M, f) \in \mathcal{P}$。

设$\mathcal{C}$是$\mathcal{P}$中的一个链。若$\mathcal{C}$为空，则$(M, f)$是上界。否则，设$N_1$为$\mathcal{C}$中各对的子空间$N$的并集。由于链是全序的，$N_1$中任意两个向量都属于链中的同一个子空间$N$。因此$N_1$是子空间。对于$x \in N_1$，对链中任意满足$x \in N$的对$(N, g)$，令$g_1(x) = g(x)$。这样的两个对是可比较的，所以它们给出相同的值。同样，$g_1$是线性的，在$M$上$g_1 = f$，且$g_1 \le p$。所以$(N_1, g_1) \in \mathcal{P}$是$\mathcal{C}$的上界。

由佐恩引理，$\mathcal{P}$有极大元$(N, g)$。假设$N \ne X$，取$x_0 \in X$满足$x_0 \notin N$。@prop:hahn-one-step把$g$延拓到$N + \mathbb{R} x_0$，且在$p$之下。这给出$\mathcal{P}$中更大的元素，与极大性矛盾。所以$N = X$，则$F = g$就是我们需要的泛函。
:::

::: lean thm:hahn-dominated
:::

@thm:hahn-dominated是其分析形式的**Hahn-Banach定理**。证明并未给出$F$的公式，且一般情况下$F$并不唯一。

## 可分空间

当$X$是可分的赋范空间时，可数多步就够了，不需要佐恩引理。

::: proposition prop:hahn-separable-case (可分空间)
设$X$为可分的赋范空间，设$M$为子空间，且设$f \in M^*$。则存在一个$F \in X^*$，在$M$上满足$F = f$，且满足$\lVert F \rVert = \lVert f \rVert$。该证明不使用选择公理的任何形式。
:::

::: proof
设$p(x) = \lVert f \rVert \lVert x \rVert$。则$p$是次线性的，且在$M$上$f \le p$。设$(x_n)_{n \ge 1}$是$X$中的稠密序列。设$M_0 = M$和$f_0 = f$，并设$M_n = M_{n-1} + \mathbb{R} x_n$。若$x_n \in M_{n-1}$，则设$f_n = f_{n-1}$。否则，设$f_n$为@prop:hahn-one-step的延拓，满足$c = b$，即区间的上端点。则$f_n \le p$在$M_n$上成立，且$f_n = f_{n-1}$在$M_{n-1}$上成立。

子空间$M_n$的并$D$是子空间，$f_n$在$D$上定义一个线性泛函$F_0$，满足$F_0 \le p$。所以$|F_0(x)| \le \lVert f \rVert \lVert x \rVert$在$D$上成立。子空间$D$包含每个$x_n$，所以在$X$中稠密。由第 4.1 节，$F_0$有延拓$F \in X^*$，满足$\lVert F \rVert = \lVert F_0 \rVert \le \lVert f \rVert$。又$\lVert F \rVert \ge \lVert f \rVert$，因为$F$延拓了$f$。每一步都使用一条规则，而不是作选择，所以不需要选择公理的任何形式。
:::

::: lean prop:hahn-separable-case
:::

## 复空间

在复向量空间中，复线性泛函由它的实部确定。基于这一思想，Bohnenblust 和 Sobczyk 把该定理推广到了复空间 [@bohnenblustsobczyk1938]。此处$p$必须是半范数，使得对所有复数$\lambda$，都有$p(\lambda x) = |\lambda| p(x)$。

::: theorem thm:hahn-complex (复Hahn-Banach定理)
设$X$是复向量空间，$p$是$X$上的半范数，$M$是子空间，$f$是$M$上的复线性泛函，且在$M$上满足$|f| \le p$。则存在$X$上的复线性泛函$F$，使得在$M$上$F = f$，且在$X$上$|F| \le p$。
:::

::: proof
把$X$和$M$看作实向量空间。实部$u = \operatorname{Re} f$在$M$上是实线性的，且$u \le |f| \le p$。由@thm:hahn-dominated，存在$X$上的实线性$U$，使得在$M$上$U = u$，且$U \le p$。设
$$ F(x) = U(x) - i \, U(i x) . $$

映射$F$是可加的，且关于实数是齐次的，因为$U$是。又有$F(i x) = U(i x) - i U(-x) = i \big( U(x) - i U(i x) \big) = i F(x)$。所以$F$是复线性的。对于$x \in M$，$f(x)$的虚部是$\operatorname{Im} f(x) = - \operatorname{Re} \big( i f(x) \big) = - u(i x)$。所以$f(x) = u(x) - i u(i x) = F(x)$。

设 $x \in X$，并将 $F(x) = |F(x)| e^{i \theta}$ 写成实数 $\theta$。则 $F(e^{-i \theta} x) = |F(x)|$ 为实数，因此等于其实部 $U(e^{-i \theta} x)$。故
$$ |F(x)| = U(e^{-i \theta} x) \le p(e^{-i \theta} x) = p(x) . $$
:::

::: lean thm:hahn-complex
:::

接下来各节的所有结果都有复数形式，证明相同，只需用本定理代替@thm:hahn-dominated。我们仍只考虑实数标量。

::: check chk:hahn-analytic
1. 下列哪些映射在$\mathbb{R}^2$上是次线性的：$|x| + 2|y|$、$\max(x, 0)$、$x^2 + y^2$、$|x - y| - x$？
2. 设$p(x, y) = \max(x, y)$在$\mathbb{R}^2$上，设$M$为第一条轴，且设$f(t, 0) = \varphi t$。对于哪些$\varphi$，$f \le p$在$M$上？对于$\varphi = \frac12$和$x_0 = (0, 1)$，求@prop:hahn-one-step的区间。
3. 在证明@thm:hahn-dominated时，我们在哪里用到了$\mathcal{C}$是链？
:::
