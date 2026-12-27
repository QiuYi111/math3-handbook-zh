---
title: SU(2) 与 SO(3)
---

把$\mathbb{R}^3$与纯四元数$v = bi + cj + dk$（实部为$0$的四元数）等同起来。对单位四元数$q$，映射$v \mapsto q v \bar{q}$是一个旋转。取$q = i$。则$i \, i \, \bar{i} = i$，而$i \, j \, \bar{i} = -ij i = -k i = -j$和$i \, k \, \bar{i} = -iki = ji = -k$。所以$q = i$给出绕$i$轴旋转$\pi$。对$q = (1 + i)/\sqrt{2}$，同样的计算给出$j \mapsto k$和$k \mapsto -j$，即绕$i$轴旋转$\pi/2$。$q$与$1$的夹角是旋转角的两倍，这个半角是本节的根源。

对于纯四元数$v$和$w$，由乘积法则@eq:lgp-hamilton得
$$ vw = -\, v \cdot w + v \times w , $$ {#eq:lgp-pure-product}
其中点积和叉积都是$\mathbb{R}^3$中的。特别地，$v^2 = -\lVert v \rVert^2$；当$v \perp w$时，$vw = -wv$。四元数$p$是纯的，当且仅当$\bar{p} = -p$，且总有$\overline{pq} = \bar{q} \, \bar{p}$。

::: theorem thm:lgp-su2-so3 (SO(3) 的二重覆盖) {lean="none: the proof is long and is left to a later pass"}
对单位四元数$q \in S^3$，对纯四元数$v$令$\rho(q)(v) = q v \bar{q}$。

1. $\rho(q) \in SO(3)$，且$q \mapsto \rho(q)$是李群同态$\rho \colon S^3 \to SO(3)$。
2. 对纯单位四元数$\mathbf{n}$和$\theta \in \mathbb{R}$，$\rho(q)$是旋转$R(\mathbf{n}, \theta)$，其中$q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2} \, \mathbf{n}$。
3. $\rho$是满射，其核为$\{1, -1\}$。
4. 对纯四元数$w$，有$d\rho_1(w) = 2\hat{w}$。所以$\rho$是局部微分同胚，并诱导从$S^3 / \{\pm 1\} = \mathbb{R}P^3$到$SO(3)$的微分同胚。
:::

::: proof
1. 若$v$是纯的，则$\overline{q v \bar{q}} = q \bar{v} \bar{q} = -q v \bar{q}$，所以$\rho(q)(v)$是纯的，$\rho(q)$是线性的。由$|q v \bar{q}| = |q| \, |v| \, |\bar{q}| = |v|$知$\rho(q)$是正交的。又$\rho(pq)(v) = pq v \bar{q} \bar{p} = \rho(p) \rho(q) (v)$，且$\rho(q)$的各元素是$q$的坐标的二次多项式，所以$\rho$是到$O(3)$的光滑同态。函数$q \mapsto \det \rho(q)$在连通的$S^3$上连续，取值为$\pm 1$，且在$q = 1$处等于$1$。故$\rho(q) \in SO(3)$。
2. 记$c = \cos\frac{\theta}{2}$，$s = \sin\frac{\theta}{2}$。由于$q$与$\mathbf{n}$可交换，$\rho(q)(\mathbf{n}) = q \bar{q} \mathbf{n} = \mathbf{n}$。设$v \perp \mathbf{n}$为纯四元数。则$v \mathbf{n} = -\mathbf{n} v$，所以$v \bar{q} = v(c - s\mathbf{n}) = (c + s\mathbf{n}) v = qv$。因此
$$ \rho(q)(v) = q^2 v = (c^2 - s^2 + 2cs \, \mathbf{n}) v = \cos\theta \, v + \sin\theta \, \mathbf{n} \times v , $$
由@eq:lgp-pure-product以及$\mathbf{n} \cdot v = 0$可得。这是平面$\mathbf{n}^{\perp}$内绕$\mathbf{n}$旋转$\theta$。
3. 每个旋转都是某个$R(\mathbf{n}, \theta)$，由@lem:smf-axis给出，所以由第2部分，$\rho$是满射。若$\rho(q) = I$，则对每个纯四元数$v$有$qv = vq$。取$q = a + bi + cj + dk$，由关系$qi = iq$得$c = d = 0$，由$qj = jq$得$b = 0$。故$q = a = \pm 1$。
4. 对纯四元数$w$，曲线$q(t) = (1 + tw)/|1 + tw|$满足$q(t) = 1 + tw + O(t^2)$，故由@eq:lgp-pure-product得$\rho(q(t))(v) = v + t(wv - vw) + O(t^2) = v + 2t \, w \times v + O(t^2)$。于是$d\rho_1(w) = 2\hat{w}$，它是单射。两个空间维数都是$3$，所以$d\rho_1$是同构。由$\rho \circ L_q = L_{\rho(q)} \circ \rho$，对每个$q$，$d\rho_q$是同构，而由@thm:tgt-inverse-function，$\rho$是局部微分同胚。由第3部分，$\rho(p) = \rho(q)$当且仅当$p = \pm q$。所以$\rho$诱导了从$\mathbb{R}P^3 = S^3/\{\pm 1\}$到$SO(3)$的双射，它是局部微分同胚，因而是微分同胚。
:::

同态$\rho$就是**SO(3) 的二重覆盖**，也叫自旋二重覆盖。在@eq:lgp-quaternion-matrix的矩阵中，它是同态$SU(2) \to SO(3)$；第4部分说明，它的导数把$\mathfrak{su}(2)$的基$X_k$在@sec:lgp-lie-algebra中映到$A_k$。因此那里得到的李代数同构$\mathfrak{su}(2) \cong \mathfrak{so}(3)$，是某个不是同构的群映射的导数。第4部分还给出了@prop:smf-so3-ball的另一个证明（@fig:lgp-su2画出了覆盖）。在半径为$\pi$的球中，当$q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$时，点$\theta \mathbf{n}$为$\rho(q)$。所以这个球是$S^3$的闭上半部分的像，其中实部至少为$0$，边界点成对粘合。

::: figure fig:lgp-su2 {fig=g4-lgp-su2 width=1.0}
二重覆盖$\rho \colon S^3 \to SO(3)$。(a) $S^3$的大圆$q(\theta) = \cos\frac{\theta}{2} + \sin\frac{\theta}{2} k$，画在从点$-i$出发的$S^3$的球极投影中，其中$q$与$-q$用同一颜色标出。二者都映到同一个旋转。(b) 圆上的平方映射：内圆上$q$的角$\frac{\theta}{2}$与外圆上$\rho(q)$的角$\theta$对照。当$\theta$在外圆上转一圈时，内圆的点只走一半，从$1$到$-1$。
:::

旋转$R(\mathbf{n}, \theta)$在$\theta = 2\pi$时回到$I$，但它的提升$q(\theta) = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$到达$-1$。需要$\theta = 4\pi$才能回到$1$。这正是量子力学中自旋的根源：电子的状态存在于$SU(2)$而不是$SO(3)$上。

## 计算覆盖

$q = a + bi + cj + dk$的$\rho(q)$的矩阵，由@eq:lgp-pure-product把$q e_j \bar{q}$对$e_1, e_2, e_3 = i, j, k$展开得到：
$$ \rho(q) = \begin{pmatrix} a^2 + b^2 - c^2 - d^2 & 2(bc - ad) & 2(bd + ac) \\ 2(bc + ad) & a^2 - b^2 + c^2 - d^2 & 2(cd - ab) \\ 2(bd - ac) & 2(cd + ab) & a^2 - b^2 - c^2 + d^2 \end{pmatrix} . $$ {#eq:lgp-rotation-matrix}
各元素都是二次的，所以$q$和$-q$给出同一个矩阵，正如第3部分所说。图形程序因此把旋储存为单位四元数：旋转的乘积只需一次四元数乘积，舍入误差可通过除以$|q|$来消除。

::: algorithm alg:lgp-su2-so3 (单位四元数的旋转)
输入：单位四元数$q = a + bi + cj + dk$。

1. 对$j = 1, 2, 3$，设$e_j$为$i, j, k$中第$j$个。
2. 用两次哈密顿乘法计算$v = q e_j \bar{q}$。
3. 把$v$的$i, j, k$坐标填入第$j$列。

输出：$\rho(q)$的矩阵@eq:lgp-rotation-matrix。
:::

```go file=examples/G4/liegroup/liegroup.go region=su2so3
// Quat is the quaternion a + b i + c j + d k.
type Quat [4]float64

// QMul returns the Hamilton product pq, with i^2 = j^2 = k^2 = ijk = -1.
func QMul(p, q Quat) Quat {
    return Quat{
        p[0]*q[0] - p[1]*q[1] - p[2]*q[2] - p[3]*q[3],
        p[0]*q[1] + p[1]*q[0] + p[2]*q[3] - p[3]*q[2],
        p[0]*q[2] - p[1]*q[3] + p[2]*q[0] + p[3]*q[1],
        p[0]*q[3] + p[1]*q[2] - p[2]*q[1] + p[3]*q[0],
    }
}

// Conj returns the conjugate a - b i - c j - d k.
func Conj(q Quat) Quat { return Quat{q[0], -q[1], -q[2], -q[3]} }

// RotationOf returns the matrix of the map v -> q v q* on the pure quaternions, for a unit quaternion q. Its
// column j is q e_j q*, where e_1, e_2, e_3 are i, j, k.
func RotationOf(q Quat) Mat {
    r := Zero(3)
    for j := 0; j < 3; j++ {
        var e Quat
        e[j+1] = 1
        v := QMul(QMul(q, e), Conj(q))
        for i := 0; i < 3; i++ {
            r[i][j] = v[i+1]
        }
    }
    return r
}
```

测试针对随机的单位四元数，检查`RotationOf(q)`是正交的且行列式为$1$，检查$q$与$-q$给出同一矩阵，并检查$\rho(pq) = \rho(p) \rho(q)$。对于一个轴和一个角，测试还比较`RotationOf`中的$\cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$与@eq:lgp-rodrigues，以浮点数在$\theta\mathbf{n}$处计算，即@thm:lgp-su2-so3的第2部分。

## 不能收缩的环

设$\gamma(t) = R(e_3, t)$（$t \in [0, 2\pi]$），这是$SO(3)$上以$I$为基点的环；再设$\gamma^2$为环$R(e_3, t)$（$t \in [0, 4\pi]$），它绕了两圈。为了比较它们，我们通过$\rho$提升路径。对$g \in SO(3)$，取$q_g$使$\rho(q_g) = g$，并设
$$ V_g = \{ A \in SO(3) : \operatorname{tr}(g^{-1}A) > -1 \} , $$
旋转$g \, R(\mathbf{n}, \theta)$，其中$|\theta| < \pi$。在$V_I$上写出$\rho$的逆。对$A \in V_I$，设$s(A) = a + bi + cj + dk$，其中
$$ a = \tfrac{1}{2}\sqrt{1 + \operatorname{tr} A} , \qquad (b, c, d) = \frac{(A_{32} - A_{23}, \; A_{13} - A_{31}, \; A_{21} - A_{12})}{4a} . $$ {#eq:lgp-section}
由于$\operatorname{tr} A > -1$在$V_I$上，$a > 0$在那里，且$s$是连续的。对于$q = a + bi + cj + dk$在$S^3$中，@eq:lgp-rotation-matrix给出$\operatorname{tr} \rho(q) = 3a^2 - b^2 - c^2 - d^2 = 4a^2 - 1$。其条目也给出$\rho(q)_{32} - \rho(q)_{23} = 4ab$、$\rho(q)_{13} - \rho(q)_{31} = 4ac$和$\rho(q)_{21} - \rho(q)_{12} = 4ad$。所以如果$\rho(q) = A \in V_I$，则$a \ne 0$，且若$a > 0$则$s(A)$是$q$，若$a < 0$则是$-q$。因为$\rho$是满射，$\rho \circ s$是$V_I$上的恒等映射，且$\rho^{-1}(V_I)$是$s(V_I)$与$-s(V_I)$的不交并，其中$a > 0$，且$a < 0$。由于$\rho(q_g q) = g \rho(q)$，原像$\rho^{-1}(V_g)$是$q_g \rho^{-1}(V_I)$，即开集$\pm q_g \, s(V_I)$的不交并。在每个开集上，$\rho$是到$V_g$的连续双射，其连续逆为$A \mapsto \pm q_g \, s(g^{-1}A)$。

::: lemma lem:lgp-lifting (沿二重覆盖提升) {lean="none: this library has not stated it yet"}
设$K$为$[a, b]$或矩形$[a, b] \times [c, d]$，设$f \colon K \to SO(3)$是连续的，设$k_0$为$K$的一个角，且设$\rho(q_0) = f(k_0)$。则存在唯一的连续映射$\tilde{f} \colon K \to S^3$，满足$\rho \circ \tilde{f} = f$和$\tilde{f}(k_0) = q_0$。
:::

::: proof
唯一性：若$\tilde{f}_1$和$\tilde{f}_2$是两个这样的提升，则由@thm:lgp-su2-so3的第 3 部分，在每个$k$处$\tilde{f}_2(k) = \pm \tilde{f}_1(k)$。集合｛$\tilde{f}_2 = \tilde{f}_1$｝与｛$\tilde{f}_2 = -\tilde{f}_1$｝都是闭集，互不相交，并覆盖$K$。由于$K$连通，且前者包含$k_0$，故前者就是整个$K$。存在性：集合$f^{-1}(V_g)$构成紧集$K$的一个开覆盖。它有勒贝格数$\lambda > 0$：$K$中半径小于$\lambda$的每个球都落在某个成员中。否则，就存在$k_m \in K$，使以$k_m$为球心、半径为$1/m$的球不落在任何成员中。其子列收敛到某个$k$，它落在某个成员$f^{-1}(V_g)$的半径为$r$的球内；只要$1/m < r/2$且$|k_m - k| < r/2$，这个球就包含以$k_m$为球心的球。现在把$K$切成直径小于$\lambda$的小区间或小正方形，并从角点$k_0$开始逐行按顺序取用。每块$Q$都有$f(Q) \subseteq V_g$，其中$g$为某个值；它与前面各块的并集相交于一个连通集，而第一块只与空集$k_0$相交。在$Q$上令$\tilde{f} = \pm q_g \, s(g^{-1} f)$，符号的选取使它与较早的提升在相交集的一点处一致。由该连通集上的唯一性，二者在整个相交集上一致，于是各块拼成一个连续提升。
:::

::: proposition prop:lgp-loop (旋转$2\pi$的回路) {lean="none: the proof needs the lemma on lifting through the double cover, which this library has not stated yet"}
1. 闭环$\gamma$在端点保持固定的意义下，不同伦于$I$处的常值闭环。
2. 闭环$\gamma^2$在端点保持固定的意义下，同伦于$I$处的常值闭环。
:::

::: proof
1. 由@thm:lgp-su2-so3，满足$\tilde{\gamma}(0) = 1$的$\gamma$的提升是$\tilde{\gamma}(t) = \cos\frac{t}{2} + \sin\frac{t}{2} k$，且$\tilde{\gamma}(2\pi) = -1$。假设$H \colon [0, 2\pi] \times [0, 1] \to SO(3)$是$\gamma$到常值回路的一个同伦（@def:fsp-homotopy），且在$\{0, 2\pi\}$上保持端点固定，这意味着对所有$u$有$H(0, u) = H(2\pi, u) = I$。用@lem:lgp-lifting提升它，并取$\tilde{H}(0, 0) = 1$。在边$t = 0$上，$H = I$，所以$\tilde{H}(0, u) \in \{\pm 1\}$；由于该边连通，它是常值$1$。在边$u = 0$上，$\tilde{H}$把$\gamma$从$1$提升，所以它是$\tilde{\gamma}$，且$\tilde{H}(2\pi, 0) = -1$。同样地，对所有$u$有$\tilde{H}(2\pi, u) = -1$。在边$u = 1$上，$\tilde{H}$把常值回路从$1$提升，所以由唯一性它是常值$1$，且$\tilde{H}(2\pi, 1) = 1$。这与$\tilde{H}(2\pi, 1) = -1$矛盾。
2. $\gamma^2$从$1$处的提升是$\tilde{\delta}(t) = \cos\frac{t}{2} + \sin\frac{t}{2} k$（$t \in [0, 4\pi]$），它是不过点$i$的闭合大圆。取@sec:smf-examples的一个球极投影坐标卡$\sigma$，再与$\mathbb{R}^4$的一个旋转复合，使$i$移到北极，则把$S^3 \setminus \{i\}$同胚映射到$\mathbb{R}^3$上。在$\mathbb{R}^3$中的直线同伦$G(t, u) = (1 - u)\,\sigma(\tilde{\delta}(t)) + u\,\sigma(1)$把$\sigma \circ \tilde{\delta}$连接到常值映射$\sigma(1)$。它的端点保持不动，因为$\tilde{\delta}(0) = \tilde{\delta}(4\pi) = 1$给出$G(0, u) = G(4\pi, u) = \sigma(1)$。于是$\rho \circ \sigma^{-1} \circ G$就是$SO(3)$中所需的同伦，且两端取值均为$I$。
:::

用G5的语言说，$SO(3)$的基本群有两个元素，其中$\gamma$是非平凡的。带子实验用一根带子演示第2部分。固定带子的一端，把另一端绕带子所在的直线旋转$2\pi$：这种扭转无法通过移动自由端而不旋转它来消除。旋转$4\pi$后，扭转就能消除。带子的截面构成$SO(3)$中从$I$出发的道路，自由端的运动构成一个同伦。@fig:lgp-belt把证明中的同伦画成一根带子。

::: figure fig:lgp-belt {fig=g4-lgp-belt width=1.0}
带子实验。(a) 两根带子，一端固定，另一端绕带子的轴线分别旋转$2\pi$和$4\pi$。在高度$t$处的截面被旋转了$R(e_3, 2\pi t)$或$R(e_3, 4\pi t)$。(b) @prop:lgp-loop的第2部分的同伦的三个阶段，作用于$4\pi$带。在每个阶段，高度$t$处的截面被旋转$\rho \circ \sigma^{-1} \circ G$，且最后阶段带子变平。
:::

::: check chk:lgp-su2-so3
1. 求$q = (1 + j)/\sqrt{2}$对应的旋转$\rho(q)$，并用@eq:lgp-rotation-matrix验证。
2. 哪些单位四元数给出绕$\mathbf{n}$旋转$\pi$的旋转？哪些给出恒等变换？
3. 设$q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$。证明$q = \exp(\frac{\theta}{2}\mathbf{n})$，其中$\exp$是$S^3 = SU(2)$的指数映射，并证明$\rho(\exp(\frac{\theta}{2}\mathbf{n})) = \exp(\theta\hat{\mathbf{n}})$，正如@thm:lgp-homomorphism的第1部分所预测的那样。
:::
