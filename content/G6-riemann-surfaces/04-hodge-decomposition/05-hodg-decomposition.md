---
title: 霍奇分解
---

由@prop:hodg-smooth-parts知，@eq:hodg-three-spaces中有有限范数的光滑形式的三个部分都是光滑形式。还差一步：闭包$E$中的光滑元素是$X$上某个函数$f$的$df$。

## 恰当形式

::: lemma lem:hodg-exact (E 中的光滑元素是恰当的) {lean="none: the proof needs the square integrable forms and the periods of closed forms on a surface, which Mathlib does not have"}
设$X$为黎曼曲面（紧致与否均可），设$e \in E$为$X$上的光滑形式。则$e = dF$，其中$F$是$X$上的光滑函数。
:::

::: proof
取$f_n \in C^\infty_c(X)$，使得$\| df_n - e \| \to 0$。由@prop:hodg-smooth-parts，形式$e$是闭的。用坐标图正方形$S_i$覆盖$X$，并由庞加莱引理（@thm:drc-poincare-lemma）取$S_i$上的光滑函数$F_i$，使得$dF_i = e$。我们可以让每个$S_i$都落在一个更大的坐标图正方形内，而$F_i$就在该正方形上定义。

*正方形上的估计。* 设$S$为平面中边长为$s$的正方形，设$g$在$\bar S$上光滑，其平均值为$c$。则
$$ \int_S |g - c|^2 \, dA \le s^2 \int_S (|g_x|^2 + |g_y|^2) \, dA . $$ {#eq:hodg-poincare}
对$S$中的$(x, y)$和$(x', y')$，先沿$(t, y)$从第一点走到第二点，再沿$(x', t)$走。由积分的柯西-施瓦茨不等式
$$ |g(x, y) - g(x', y')|^2 \le 2 s \int |g_x(t, y)|^2 \, dt + 2 s \int |g_y(x', t)|^2 \, dt . $$
对两个点进行积分。在右边，两个积分都带有因子$2 s \cdot s^3$。在左边，积分是$2 s^2 \int_S |g - c|^2 \, dA$，因为$g - c$的交叉项积分得到$0$。这就是@eq:hodg-poincare。

*常数。* 对$S_i$上的$g = f_n - F_i$应用@eq:hodg-poincare。右边趋于$0$，因为由@thm:hodg-weyl的证明中的第5步有$\int_{S_i} (df_n - e) \wedge \star \overline{(df_n - e)} \le \| df_n - e \|^2$。所以存在常数$c_{n, i}$，使得
$$ \int_{S_i} |f_n - F_i - c_{n, i}|^2 \, dA \to 0 \qquad (n \to \infty) . $$ {#eq:hodg-local-constants}
设$W$是一个小圆盘，其闭包包含在$S_i \cap S_j$中。在那里，两个坐标图的面积相差一个有界因子。在$W$上，$F_i - F_j$是常数$k_W$，因为$d(F_i - F_j) = 0$。由@eq:hodg-local-constants，对$i$和$j$，常数$F_i + c_{n, i} - F_j - c_{n, j} = k_W + c_{n, i} - c_{n, j}$趋于$0$。因此有$c_{n, i} - c_{n, j} \to - k_W$。左边与$W$无关，所以$F_i - F_j$在整个$S_i \cap S_j$上是同一个常数。

*粘合。* 固定一个下标$0$。由于$X$连通，每个$S_i$都通过一串彼此相邻的正方形与$S_0$相连。所以$c_{n, i} - c_{n, 0}$收敛到一个数$c_i$。在$S_i \cap S_j$上得到$F_i + c_i - F_j - c_j = \lim (F_i + c_{n, i} - F_j - c_{n, j}) = 0$。因此各函数$F_i + c_i$拼接成$X$上的光滑函数$F$，且满足$dF = e$。
:::

## 定理

::: theorem thm:hodg-decomposition (霍奇分解) {lean="none: the proof needs the lemma of Weyl and the square integrable forms on a surface, which Mathlib does not have"}
设$X$为一个黎曼曲面，设$\mathcal{H}(X)$为在$X$上定义的、具有有限范数的调和微分形式的空间。

1. $L^2(X) = E \oplus E^\star \oplus \mathcal{H}(X)$，具有三个正交的闭子空间。
2. 对$X$上每个满足$\| \omega \| < \infty$的光滑$1$-形式$\omega$，存在$X$上的光滑函数$f$和$g$，以及$h \in \mathcal{H}(X)$，使得
$$ \omega = h + df + \star dg , \qquad df \in E , \quad \star dg \in E^\star . $$ {#eq:hodg-decomposition}
形式$h$、$df$和$\star dg$是唯一的，且$\| \omega \|^2 = \| h \|^2 + \| df \|^2 + \| \star dg \|^2$。
3. 在第二部分中，$\omega$是闭形式当且仅当$\star dg = 0$，而$\star \omega$是闭形式当且仅当$df = 0$。
:::

::: proof
1. 这正是@eq:hodg-three-spaces与@thm:hodg-weyl结合所得的结果。
2. 设$e$、$e^\star$和$h$为$\omega$的三个部分。由@prop:hodg-smooth-parts取$U = X$，知$e$和$e^\star$光滑。由@lem:hodg-exact得$e = df$。形式$\star e^\star$是$E$中的光滑元素，所以$\star e^\star = - dg$，其中$g$光滑，且$e^\star = - \star \star e^\star = \star dg$。这些部分唯一且相互正交。
3. 若$\star dg = 0$，则$\omega = h + df$是闭形式。若$\omega$是闭形式，则它由@eq:hodg-by-parts与$E^\star$正交，所以它的部分$\star dg$为$0$。对第二个命题，把它应用于$\star \omega = \star h - dg + \star df$。
:::

在紧致曲面上，每个光滑形式都有有限范数，且$C^\infty_c(X)$是所有光滑函数的空间。所有光滑$1$-形式的分解@eq:hodg-decomposition就是**紧致曲面上的霍奇分解**。

::: proposition prop:hodg-closed-split (闭形式) {lean="none: the proof uses the Hodge decomposition on a surface, which Mathlib does not have"}
设$X$为紧致黎曼曲面，$\omega$为$X$上的闭$1$-形式。恰有一个调和微分$h$，使得$\omega - h$是恰当的。在所有使$f$光滑的形式$\omega + df$中，$h$的范数最小。
:::

::: proof
*存在性。* 由@thm:hodg-decomposition，$\omega = h + df$。

*唯一性。* 若$\omega - h$和$\omega - h'$都是恰当的，则调和微分$h - h'$具有形式$dF$，其中$F$光滑。于是$d \star dF = 0$，所以$F$在紧致曲面$X$上调和，并由@lem:hodg-harmonic-constant知它是常数。因此$h = h'$。

*范数。* 每个$\omega + df_1$都是带$df_2 \in E$的$h + df_2$，所以其范数平方为$\| h \|^2 + \| df_2 \|^2 \ge \| h \|^2$。
:::

紧致性对唯一性是必要的。在单位圆盘$\mathbb{D}$上，形式$dz$是调和的，其范数为$\sqrt{2 \pi}$，且是恰当的。因此，恰当的调和形式不必是$0$，而$dz$不在空间$E$中，该空间是$\mathbb{D}$的。

## 维数

::: theorem thm:hodg-dimension (调和微分与亏格) {lean="none: the proof needs the Hodge decomposition and the genus of a surface, which Mathlib does not have"}
设$X$为一个亏格为$g$的紧黎曼面。

1. 每类$H^1(X; \mathbb{C})$中恰好包含一个调和微分，且$\dim_{\mathbb{C}} \mathcal{H}(X) = 2g$。
2. $\mathcal{H}(X) = \Omega(X) \oplus \overline{\Omega(X)}$，这是一个正交和；以及$\dim_{\mathbb{C}} \Omega(X) = g$。
3. 每个同态 $H_1(X, \mathbb{Z}) \to \mathbb{C}$ 都恰好给出一个形式 $\alpha + \bar\beta$ 的周期，其中$\alpha, \beta \in \Omega(X)$。
:::

::: proof
1. 第一个命题是@prop:hodg-closed-split。所以$\mathcal{H}(X) \to H^1(X; \mathbb{C})$是同构。右边的复维数等于$H^1(X)$的实维数。由德拉姆定理（@thm:drc-de-rham）可知，这等于$H_1(X, \mathbb{Z})$的秩，由@eq:rsurf-euler-genus可得此秩为$2g$。
2. 由@prop:hodg-harmonic-split可知，每个调和微分都能以唯一的方式表示为$\alpha + \bar\beta$。由@prop:sdf-orthogonal可知，这两部分正交。共轭把$\Omega(X)$映到$\overline{\Omega(X)}$，并把基映成基。因此这两个空间有相同的维数$d$，于是$2d = 2g$。
3. 由德拉姆定理，每个同态都是某个闭形式的周期映射；由@thm:sdf-period-map可知，这个闭形式的上同调类是唯一的。由第1部分可知，该类中恰好包含一个调和微分；第2部分给出$\alpha$和$\beta$。
:::

G4 不证明德拉姆定理。我们只用它来确定$H^1(X)$的维数，以及闭形式在给定周期下的存在性；在存在性证明的其他地方都不使用它。

所以$X$的拓扑决定了全纯微分的个数。亏格$0$给出$\Omega(\mathbb{P}^1) = 0$，而环面有$\Omega = \mathbb{C} \, dz$。曲面$X_{a, b}$的@ex:hodg-l-shape有一个不是$dz$倍数的全纯微分。在超椭圆曲面上，$g$个微分$x^k \, dx/y$、$0 \le k \le g - 1$构成一组基，因为它们是线性无关的（@prop:sdf-hyperelliptic-differentials）。对于$y^2 = x^5 - 1$，它们是$dx/y$和$x \, dx/y$。

::: corollary cor:hodg-dbar (当一个形式是 ∂̄f 时) {lean="none: the proof needs the Hodge decomposition and the Dolbeault operators on a surface, which Mathlib does not have"}
设$X$是紧黎曼曲面，$\eta$是$X$上类型为$(0, 1)$的光滑形式。则存在$X$上的光滑函数$f$使$\eta = \bar\partial f$成立，当且仅当$\int_X \eta \wedge \omega = 0$对所有$\omega \in \Omega(X)$成立。
:::

::: proof
对于$\omega \in \Omega(X)$和光滑$f$，$\bar\partial f \wedge \omega = df \wedge \omega = d(f \omega)$，因为$\partial f \wedge \omega = 0$和$d\omega = 0$。所以$\int_X \bar\partial f \wedge \omega = 0$由斯托克斯定理得出。

反过来，取$\eta = h + df_1 + \star df_2$中类型为$(0, 1)$的部分。其中$h$的部分为$\bar\theta$，这里$\theta \in \Omega(X)$；而$\star$把$df_2$的$\bar\partial f_2$部分乘以$i$。所以$\eta = \bar\theta + \bar\partial (f_1 + i f_2)$。如果$\int_X \eta \wedge \theta = 0$，那么由第一部分可得$\int_X \bar\theta \wedge \theta = 0$。但由@thm:sdf-positivity可知$i \int_X \theta \wedge \bar\theta = \| \theta \|^2$，所以$\theta = 0$。
:::

所以，类型为$(0, 1)$的形式模掉$\bar\partial f$构成一个维数为$g$的空间。第六章把这一计数用于黎曼-罗赫定理。

## 一个离散模型

同样的代数也适用于由正方形拼成的曲面。设$N_0$、$N_1$和$N_2$分别为顶点数、边数和正方形数，每条边都有一个方向。离散函数在每个顶点上取值，离散$1$-形式在每条边上取值。令$d_0$把函数$f$映到它沿边的差分$f(\text{end}) - f(\text{start})$，令$d_1$把$1$-形式映到它绕正方形的带符号求和。则$d_1 d_0 = 0$。取$\mathbb{R}^{N_1}$的通常内积时，子空间$\operatorname{im} d_0$和$\operatorname{im} d_1^{\mathsf T}$正交，而同时与二者正交的是$\ker d_1 \cap \ker d_0^{\mathsf T}$，即离散调和形式。所以

$$ \mathbb{R}^{N_1} = \operatorname{im} d_0 \oplus \operatorname{im} d_1^{\mathsf T} \oplus (\ker d_1 \cap \ker d_0^{\mathsf T}) . $$ {#eq:hodg-discrete}

在紧连通定向曲面上，$\ker d_0$和$\ker d_1^{\mathsf T}$都是常数。因此这两个空间的秩分别为$N_0 - 1$和$N_2 - 1$，调和形式的维数为$N_1 - (N_0 - 1) - (N_2 - 1) = 2 - \chi = 2g$。

::: algorithm alg:hodg-discrete-hodge (离散调和 1-形式)
输入：由正方形拼成的曲面，给定每个正方形的四条有向边和每条边的两个端点。输出：离散调和$1$-形式空间的维数。

1. 构建大小为$N_1 \times N_0$的矩阵$d_0$和大小为$N_2 \times N_1$的矩阵$d_1$，并验证$d_1 d_0 = 0$。
2. 将$d_1$叠在$d_0^{\mathsf T}$上，得到有$N_1$列的矩阵$M$。
3. 用精确分数消元，计算$M$的秩$r$。返回$N_1 - r$。
:::

::: lean alg:hodg-discrete-hodge
:::

```go file=examples/G6/harmonic/harmonic.go region=hodge
// HarmonicDim returns the dimension of the space of the discrete harmonic
// 1-forms: the number of edges minus the rank of d_1 stacked on the
// transpose of d_0.
func HarmonicDim(s Surface) (int, error) {
    m := make([][]*big.Rat, len(s.Squares)+s.Vertices)
    for i := range m {
        m[i] = make([]*big.Rat, len(s.Edges))
        for e := range m[i] {
            m[i][e] = new(big.Rat)
        }
    }
    add := func(row, e int, v int64) {
        m[row][e].Add(m[row][e], big.NewRat(v, 1))
    }
    for i, sq := range s.Squares {
        sum := make([]int, s.Vertices) // d_0^T applied to row i of d_1
        for _, k := range sq {
            e, sign := k, 1
            if k < 0 {
                e, sign = ^k, -1
            }
            add(i, e, int64(sign))
            sum[s.Edges[e][1]] += sign
            sum[s.Edges[e][0]] -= sign
        }
        for _, v := range sum {
            if v != 0 {
                return 0, fmt.Errorf("harmonic: the sides of square %d do not close up", i)
            }
        }
    }
    for e, ends := range s.Edges {
        add(len(s.Squares)+ends[1], e, 1)
        add(len(s.Squares)+ends[0], e, -1)
    }
    return len(s.Edges) - rank(m), nil
}
```

在环面的$n \times n$网格上，$N_0 = N_2 = n^2$，$N_1 = 2n^2$，所以维数为$2n^2 - 2(n^2 - 1) = 2$。在@ex:hodg-l-shape的曲面$X_{1, 1}$上，每个单位正方形被切成$k^2$个小正方形，$N_1 = 6k^2$，$N_2 = 3k^2$，$N_0 = 3k^2 - 2$。维数为$6k^2 - (3k^2 - 3) - (3k^2 - 1) = 4$。程序包的检验确认了这两点。

::: check chk:hodg-decomposition
1. 在正方形环面上求$\omega = (1 + \cos 2 \pi x) \, dx + 2 \, dy$所在类中的调和微分，并求其范数。
2. 用$dz$证明@thm:hodg-dimension的第一部分对非紧致曲面$\mathbb{D}$不成立。$\mathbb{P}^1$的三部分分别是什么？
3. 在由立方体六个正方形粘合而成的球面上，计算离散调和$1$-形式的维数。
:::
